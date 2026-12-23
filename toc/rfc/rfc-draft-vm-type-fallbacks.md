# Meta
[meta]: #meta
- Name: Fallback VM Types in BOSH
- Start Date: 2026-12-10
- Author(s): [@s4heid](https://github.com/s4heid)
- Status: Draft <!-- Acceptable values: Draft, Approved, On Hold, Superseded -->
- RFC Pull Request: [community#1727](https://github.com/cloudfoundry/community/pull/1727)
- Related RFCs:
- Affected Component(s): bosh, bosh-cli, bosh-cpi-ruby, bosh-cpi-go, docs-bosh, bosh-azure-cpi-release, bosh-aws-cpi-release, bosh-google-cpi-release, bosh-openstack-cpi-release

## Summary

This RFC proposes cross-IaaS support for **fallback VM types** in BOSH. Operators MAY configure an ordered `fallbacks` list on any `vm_type` in cloud config, using named references to other `vm_types`, inline `cloud_properties` overrides, or a mix of both. When a CPI reports capacity exhaustion during `create_vm` via a backward-compatible optional `reason` field (`"insufficient_capacity"`) on `Bosh::Clouds::VMCreationFailed`, the Director tries the configured fallbacks in order, persists the provisioned properties, avoids recreating healthy fallback VMs on later deploys, and surfaces fallback state to operators.

## Problem

When a temporary zonal SKU-level capacity shortage prevents VM creation, BOSH currently has no way to fall back to an alternative VM type.

Each cloud-config `vm_type` maps to a single fixed `cloud_properties` hash. In `CreateVmStep`, the Director only retries `Bosh::Clouds::VMCreationFailed` with the exact same `cloud_properties` (when `ok_to_retry` is `true`, up to `max_vm_create_tries`). As a result, a shortage of a single VM SKU blocks `bosh deploy`, stemcell upgrades, `bosh recreate`, compilation VMs, and BOSH Resurrector auto-healing. Today, operators must manually edit cloud config to switch VM types, redeploy (often recreating healthy VMs across unaffected availability zones), and manually revert once capacity becomes available again.

## Proposal

### Cloud Config Schema

Each entry in cloud config's `vm_types` MAY specify an optional `fallbacks` array:

* `fallbacks` [Array, optional]: Ordered list of fallback candidates attempted when VM creation with the primary `vm_type` fails due to insufficient capacity. Defaults to `[]`.
* Each element MUST be either:
  1. **A named `vm_type` reference** (`String`): The name of another `vm_type` in the consolidated cloud config.
  2. **An inline fallback override** (`Hash`): A map containing a required, non-empty `cloud_properties` hash shallow-merged over the parent `vm_type`'s `cloud_properties`.

#### Examples

Named references and inline overrides MAY be combined in the same `fallbacks` list, with the same structure across IaaSs:

```yaml
# Azure: combining a named vm_type reference and an inline override
vm_types:
- name: large
  cloud_properties:
    instance_type: Standard_D8s_v5
    ephemeral_disk:
      size: 51200
    capacity_reservation_group: d8s-v5-crg
  fallbacks:
  - large-v4                           # Named reference: replaces vm_type cloud_properties cleanly
  - cloud_properties:                  # Inline override: merged over parent vm_type
      instance_type: Standard_D8as_v5
      capacity_reservation_group: ~    # Clears parent property

- name: large-v4
  cloud_properties:
    instance_type: Standard_D8s_v4
    ephemeral_disk:
      size: 51200
```

Because `fallbacks` lives in cloud config, existing deployments (such as `cf-deployment`) can adopt it via ops files without modifying deployment manifests:

```yaml
- type: replace
  path: /vm_types/name=large/fallbacks?
  value:
  - large-v4
  - cloud_properties:
      instance_type: Standard_D8as_v5
```

Keys set to `null` (`~`) in an inline override remove the inherited key from the merged `vm_type` hash.

#### Validation Rules

During cloud-config parsing (`CloudManifestParser`, on the consolidated cloud config):

1. Every named reference MUST resolve to an existing `vm_type`.
2. A `vm_type` MUST NOT reference itself.
3. Duplicate named references within the same `fallbacks` list MUST be rejected.
4. Inline fallback hashes MUST contain a non-empty `cloud_properties` hash and MUST NOT contain unrecognized keys.
5. Named references are **non-transitive (single-level)**: if `A` falls back to `B` and `B` has `fallbacks: [C]`, an instance using `A` evaluates only `[A, B]`.

---

### CPI RPC Contract

To let the Director distinguish capacity shortages from configuration, auth, or network errors across IaaSs, this RFC adds one optional field to the `error` object in the [CPI RPC response contract](https://bosh.io/docs/cpi-api-rpc/#response):

* `reason` (`String`, optional): Machine-readable error classification.

When `create_vm` fails due to IaaS capacity exhaustion, CPIs MUST return `type: "Bosh::Clouds::VMCreationFailed"` with `reason: "insufficient_capacity"`:

```json
{
  "result": null,
  "error": {
    "type": "Bosh::Clouds::VMCreationFailed",
    "message": "AllocationFailed: Allocation failed. Unable to allocate Standard_D8s_v5 in zone 2.",
    "ok_to_retry": false,
    "reason": "insufficient_capacity"
  },
  "log": "..."
}
```

* CPIs SHOULD set `ok_to_retry: false` and skip redundant internal same-SKU retries for known capacity errors so the Director moves to the next candidate promptly (for example, Azure CPI currently retries failed async VM provisioning twice on the same size).
* If a CPI returns `ok_to_retry: true` with `reason: "insufficient_capacity"`, the Director retries that candidate up to `max_vm_create_tries` before advancing.
* Any error without `reason: "insufficient_capacity"` MUST NOT trigger fallback.

#### Compatibility

`Bosh::Clouds::ExternalCpi` validates responses with a non-strict Membrane record schema (unknown keys are ignored), so adding an optional `reason` key supports staggered upgrades:

| Director | CPI | Behavior |
| --- | --- | --- |
| Old | New (emits `reason`) | `reason` is ignored; behavior is unchanged. |
| New | Old (omits `reason`) | `reason` is `nil`; fallback never triggers (fail-safe). |
| New | New (emits `reason`) | Capacity-triggered fallback is active. |

#### Representative CPI Mappings

Each CPI classifies its own provider capacity errors without operator configuration:

| CPI | Representative Capacity Errors |
| --- | --- |
| `bosh-azure-cpi-release` | `AllocationFailed`, `ZonalAllocationFailed`, `SkuNotAvailable`, `OverconstrainedAllocationRequest` |
| `bosh-aws-cpi-release` | `InsufficientInstanceCapacity` |
| `bosh-google-cpi-release` | `ZONE_RESOURCE_POOL_EXHAUSTED`, `RESOURCE_POOL_EXHAUSTED` |
| `bosh-openstack-cpi-release` | Scheduler `NoValidHost` / `"No valid host was found"` capacity failures |
| `bosh-vsphere-cpi-release` | ? |

`bosh-cpi-ruby` and `bosh-cpi-go` SHOULD accept an optional `reason` field on `VMCreationFailed` / RPC error responses.

---

### Director Execution and Lifecycle

In `CreateVmStep`, the Director builds the ordered candidate list `[primary, *fallbacks]` for the instance's `(az, vm_type, vm_extensions)` and evaluates each candidate in order:

1. Interpolate versioned variables for the candidate's `cloud_properties` and call `cloud.create_vm(...)`, preserving the existing `ok_to_retry` retry loop per candidate.
2. On success, proceed with metadata update, agent readiness, disk attachment, settings persistence, and spec application.
3. On `Bosh::Clouds::VMCreationFailed` with `reason == "insufficient_capacity"`, if another candidate remains, emit a task warning and BOSH event and advance to the next candidate.
4. On any other `create_vm` error, or on any post-`create_vm` failure (such as agent timeout or disk attachment), abort immediately without falling back.
5. If all candidates fail with `insufficient_capacity`, raise `Bosh::Clouds::VMCreationFailed` with a summary of each attempted candidate and its error.

Because BOSH provisions VMs through `VmCreator` and `CreateVmStep`, this applies automatically to `bosh deploy`, `bosh recreate`, `create-swap-delete`, Resurrector and `bosh cloud-check`, errands, and `compilation.vm_type`.

---

### State Persistence, Change Detection, and Re-promotion

This RFC uses **accept-any-candidate convergence** so VMs provisioned on a fallback are not recreated on every subsequent deploy:

1. **Persist actual provisioned state**: Store the provisioned effective `cloud_properties` on both `instances.cloud_properties` and `vms.cloud_properties_json`, and record the active fallback identity (primary, named `vm_type`, or inline fallback index) while keeping `spec['vm_type']['name']` as the configured logical `vm_type`.
2. **Fallback-aware diffing (`Instance#cloud_properties_changed?`)**: Interpolate all desired candidates `[primary, *fallbacks]`. If `@model.cloud_properties_hash` matches any desired candidate, return `false`. If it matches none (for example, the active fallback was removed, an AZ or `vm_extension` changed, an inherited parent property changed, or a referenced variable rotated), return `true` and recreate.
3. **Create-swap-delete reuse (`InstancePlan#vm_matches_plan?`)**: Apply the same accept-any-candidate check against `vm.cloud_properties_json`.
4. **Re-promotion**: Routine `bosh deploy` leaves healthy fallback VMs untouched. Any VM recreation (`bosh recreate`, `bosh deploy --recreate`, stemcell upgrade, or removing the fallback from cloud config) tries Candidate 0 (the primary `vm_type`) first, returning VMs to the primary SKU once capacity recovers.

---

### Operator Experience and Observability

* **Task output**: Emit a warning when fallback occurs:
  ```text
  Task 1234 | Creating missing vms: diego-cell/a1b2c3d4 (0)
  Task 1234 |   Warning: vm_type 'large' failed (insufficient_capacity), falling back to 'large-v4' (1/2)
  Task 1234 | Creating missing vms: diego-cell/a1b2c3d4 (0) (00:03:42)
  ```
* **BOSH events**: Include the configured `vm_type`, attempted candidates, and selected fallback in the VM `create` event `context`.
* **Director API and CLI (`bosh vms`, `bosh instances`)**: Add an optional fallback field to `Jobs::VmState` alongside `vm_type` and `cloud_properties`, and update `bosh-cli` to surface active fallback usage (for example, `large (fallback: large-v4)` or `large (fallback #2)`).

---

### Scope and Operational Considerations

**Out of scope:** Cross-AZ fallback (candidates always run in the instance's assigned AZ, preserving persistent disk locality and static IPs), `vm_resources`, and account/subscription quota limits.

**Operator responsibilities:**

* **Storage and architecture compatibility**: All fallback candidates MUST support the persistent disk types/limits and stemcell CPU architecture (`amd64` vs. `arm64`) used by the instance group.
* **Comparable sizing**: An instance group may temporarily run mixed VM sizes; operators SHOULD choose fallbacks with comparable CPU, memory, and network characteristics (especially for workloads like Diego cells).
* **SKU-bound properties**: Properties tied to a specific SKU (such as Azure `capacity_reservation_group`) SHOULD be isolated via named references or explicitly cleared with `~` in inline overrides.

## Alternatives Considered

### 1. CPI-Only Fallback vs. Director-Managed Fallback

* **CPI-only** (for example, having Azure CPI iterate over a `cloud_properties.instance_types` array on allocation failure): Requires no Director or contract changes and is quick to ship for one IaaS, but it is not cross-IaaS, diverges in configuration and logging across CPIs, hides the actual provisioned type from the Director, and cannot switch full `vm_type` configurations (such as dropping SKU-specific properties).
* **Director-managed (proposed)**: Provides one cross-IaaS configuration model, consistent observability, and full `vm_type` replacement while delegating only error classification to each CPI.

### 2. Fallback Configuration Syntax and Placement

* **Named `vm_type` references only**: Cleanly isolates SKU-specific properties and enables reuse, but forces operators to define extra top-level `vm_types` even when only `instance_type` differs (and every fallback becomes selectable on its own).
* **Inline `cloud_properties` overrides only**: Compact for simple family swaps, but duplicates shared fallback definitions across `vm_types` and requires explicitly clearing SKU-bound parent keys.
* **Both in cloud config (proposed)**: Combines concise inline overrides with reusable named references. Placing `fallbacks` in cloud config rather than deployment manifests keeps manifests IaaS-agnostic and avoids manifest changes.

### 3. Capacity Signaling in the CPI Contract

* **New CPI RPC error class** (e.g., `Bosh::Clouds::InsufficientCapacity`): Breaks backward compatibility with older Directors because `ExternalCpi::KNOWN_RPC_ERRORS` raises `UnknownError` for unrecognized error types.
* **Operator-configured fallback triggers (`when` / `fallback_on`)**: Adds schema complexity and risks masking configuration errors if operators fall back on broad failures.
* **Optional `reason` field on `VMCreationFailed` (proposed)**: Backward-compatible with existing Directors and CPIs, keeps classification inside each CPI, and leaves room for additional reasons or trigger options later if needed.

### 4. Convergence and Fallback Chain Depth

* **Always diff against primary `vm_type` only**: Probes for primary capacity on every `bosh deploy`, but causes unnecessary churn and failed deploys while a shortage is ongoing. Accept-any-candidate convergence (proposed) keeps routine deploys stable and returns instances to primary on recreation.
* **Transitive named fallback chains (`A -> B -> C`)**: Harder to audit and widens blast radius when editing a shared `vm_type`. Single-level non-transitive lists (proposed) keep effective candidates explicit and cycle-free.

## Workstreams

All work falls under the **Foundational Infrastructure Working Group** (`VM deployment lifecycle (BOSH)` area):

1. **Phase 1: CPI RPC Contract and SDKs**
   * Add optional `reason` support to `bosh-cpi-ruby` and `bosh-cpi-go`.
   * Document optional `error.reason` (`"insufficient_capacity"`) in `docs-bosh` (`cpi-api-rpc.md`).
2. **Phase 2: BOSH Director, CLI, and Docs**
   * Implement cloud-config `fallbacks`, capacity-triggered fallback execution, accept-any-candidate change detection, events, and `VmState` reporting in `bosh`.
   * Surface active fallback state in `bosh-cli` (`bosh vms`, `bosh instances`).
   * Document `fallbacks` in `docs-bosh` (`cloud-config.md`).
3. **Phase 3: CPI Adoption**
   * Map provider capacity errors to `reason: "insufficient_capacity"` with test coverage incrementally across `bosh-azure-cpi-release`, `bosh-aws-cpi-release`, `bosh-google-cpi-release`, and `bosh-openstack-cpi-release` (and optionally community CPIs).

## Open Questions

1. **CLI and API representation**: Should `bosh vms` annotate the existing `VM Type` column (e.g., `large (fallback: large-v4)`) or expose fallback info only under `--details` / a dedicated column to avoid breaking scripts that parse default table output?
2. **Optional inline fallback label**: Should inline fallback hashes accept an optional `name` field for friendlier logging and `bosh vms` display, or stay strictly `{cloud_properties: ...}` and rely on named `vm_type` references when a human-readable label is desired?
