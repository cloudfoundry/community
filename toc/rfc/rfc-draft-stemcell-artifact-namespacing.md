# Meta
[meta]: #meta
- Name: Stemcell Artifact and Index Namespacing
- Start Date: 2026-12-16
- Author(s): @ramonskie
- Status: Draft
- RFC Pull Request: [community#1732](https://github.com/cloudfoundry/community/pull/1732)


## Summary

Introduce one consistent OS-line namespace for BOSH stemcell artifacts across the stemcell index repositories and their GCS buckets.

The proposal keeps the existing bosh.io discovery contract (`published/<line>/<version>/*.meta4`) and public stemcell filenames intact, while adding the release line as the first path segment in artifact buckets. Variants such as FIPS and rosetta are handled explicitly, and ARM64 gets a defined namespace rule so it is not left as an ad hoc `dev-arm64/` tree.

The migration is additive and backward compatible: existing published objects are left in place at their legacy paths and remain available subject to the existing retention policy, while new releases use the namespaced paths.

## Problem

Stemcell metadata and artifacts currently use three different namespacing schemes:

| Artifact | Index repository | GCS bucket |
|---|---|---|
| Heavy dev | `dev/<line>/<build>/<iaas>-<hypervisor>[-variant][-agent][-arch].meta4` | — |
| Heavy candidate | `candidate/<line>/<version>/stemcells.meta4` | `bosh-core-stemcells-candidate/<iaas>/<filename>` |
| Heavy published | `published/<line>/<version>/stemcells.meta4` | `bosh-core-stemcells/<version>/<filename>` |
| FIPS | `dev\|candidate\|published/ubuntu-jammy-fips/...` | separate `bosh-core-stemcells[-candidate]-fips` buckets, `<iaas>/<filename>` and `<version>/<filename>` |
| Rosetta | shared `ubuntu-resolute` line; old `ubuntu-resolute-rosetta` entries remain | shared resolute buckets; `-rosetta` only in filename |
| Light (CPI index) | `candidate-<provider>-light/<line>/v<version>.meta4`; `published/<line>/<version>/stemcells.<provider>.meta4` | `bosh-<provider>-light-stemcells-candidate/<version>/<filename>`; published same by version |
| ARM64 | `dev-arm64/<line>/<build>/...meta4` | reuses `bosh-core-stemcells-candidate/<iaas>/<filename>`; not published yet |

In short:

- **Index repositories are line-first.** They have been separated by OS line since metalink publishing was introduced in 2017 (`a6ebce2dc`, `d45ff04d9`).
- **Published heavy buckets are version-first.** By March 2019 published meta4 URLs used `bosh-core-stemcells/<version>/<filename>` (for example `0b61b0669d` in `bosh-io-stemcells-core-index`, 2019-03-06), and the 2021 migration to GCS preserved that layout (`e3b413a92`).
- **Heavy candidate buckets are IaaS-first** and contain neither a line nor a version directory: `bosh-core-stemcells-candidate/<iaas>/<filename>`.
- **Light buckets are version-first** and rely on filenames for OS distinction.
- **Exceptions were added when features needed them**, rather than from a single namespace rule:
  - FIPS added separate private buckets and a separate index line `ubuntu-jammy-fips` (`adbf1f9d5`, 2023).
  - Rosetta was initially modeled as a fake OS line `ubuntu-resolute-rosetta`; this was later corrected so rosetta shares the `ubuntu-resolute` index directory and release train (`46f271bc0`, `7e5373723`, `621933cfa`, 2026).
  - ARM64 added a sibling `dev-arm64/<line>/` tree to prevent amd64 candidate promotion from pulling in arm64 builds (`58ba40090`, 2026), while still sharing the plain candidate bucket.

This divergence creates several practical problems:

1. **No single namespace key.** Tooling, cleanup jobs, and operators must remember a different path rule for each repository and bucket.
2. **Cross-line collision and cleanup risk.** Bucket prefixes cannot be scoped or lifecycle-managed by release line; a shared `<version>/` or `<iaas>/` prefix relies entirely on filenames for uniqueness.
3. **Feature-specific ad hoc layouts.** Rosetta, FIPS, and ARM64 each introduced their own conventions. Some stale `ubuntu-resolute-rosetta` entries and historical 404 artifacts remain in the index.
4. **Current bosh.io discovery contract.** bosh.io currently discovers stemcells by globbing `published/*/*/*.meta4` from configured index repositories (`stemcell/stemsrepo/s3_stemcells_repository.go`). It never scans the GCS buckets; it downloads from the URL recorded in each meta4 file. Because the community operates bosh.io, this discovery contract could be relaxed if a future namespace layout needs it, but doing so requires a coordinated bosh.io update and is not necessary for the bucket namespacing proposed here.

A naive "make everything line-first" change could therefore either:

- add a directory level under `published` and make bosh.io silently stop seeing stemcells until its discovery is updated, or
- move existing public objects and break historical and direct GCS URLs.

This RFC defines a scheme that avoids both outcomes.

## Proposal

### Definitions

- **Release line** (or simply **line**): the versioned stemcell release train. Examples: `ubuntu-jammy`, `ubuntu-noble`, `ubuntu-resolute`.
- **Canonical line key**: the directory name of the line in the index repository. Existing published line names MUST NOT be renamed.
- **OS line**: the OS release line without a publication-boundary suffix, for example `ubuntu-jammy` for both `ubuntu-jammy` and `ubuntu-jammy-fips`.
- **Variant**: an attribute of a stemcell within a line, such as `rosetta`. A variant that shares the same bucket, version, and publication train as the plain stemcell MUST remain inside the line and be distinguished by filename/metadata.
- **Separate publication boundary**: an artifact that has its own bucket, access controls, or independent release/versioning chain. FIPS is the existing example. Only a separate publication boundary MAY use a distinct line key.

### Index repository layout

The index layout MUST remain line-first and MUST keep exactly two directory levels between `published` and the meta4 file for this proposal; this matches the current bosh.io discovery glob and lets bosh.io consume the index without changes:

```text
# Heavy (bosh-io-stemcells-core-index)
dev/<line>/<build>/<iaas>-<hypervisor>[-variant][-agent][-arch].meta4
candidate/<line>/<version>/stemcells.meta4
published/<line>/<version>/stemcells.meta4

# Light (bosh-io-stemcells-cpi-index)
candidate-<provider>-light/<line>/v<version>.meta4
published/<line>/<version>/stemcells.<provider>.meta4
```

Rules:

1. **Existing published line directories MUST NOT be renamed.** For example, `published/ubuntu-jammy/...` stays `published/ubuntu-jammy/...`.
2. **No new directory level under `published` in this RFC.** `published/heavy/<line>/<version>/...`, `published/<line>/<arch>/<version>/...`, and similar layouts would not match the current bosh.io glob. Supporting them would require a separate, coordinated bosh.io discovery change with backward compatibility for existing two-level paths.
3. **Variants do not get their own line.** Rosetta and future non-FIPS variants MUST stay inside the canonical line directory, for example `dev/ubuntu-resolute/...` with `-rosetta` in the meta4 filename.
4. **FIPS keeps its separate line and buckets.** Because FIPS has a separate private/controlled bucket and publication chain, `ubuntu-jammy-fips` is a legitimate canonical line key.
5. **Stale special-case directories MUST be retired.** New rosetta builds MUST NOT write to `ubuntu-resolute-rosetta`; remaining stale entries should be cleaned up under the retention policy.

### Bucket object layout

The canonical line key (or the FIPS `<os-line>` exception below) becomes the first path segment in every stemcell artifact bucket. Subordinate path segments keep their current purpose so the change is minimal and understandable:

| Artifact | Target bucket layout |
|---|---|
| Heavy candidate | `bosh-core-stemcells-candidate/<line>/<iaas>/<filename>` |
| Heavy published | `bosh-core-stemcells/<line>/<version>/<filename>` |
| FIPS heavy candidate | `bosh-core-stemcells-candidate-fips/<os-line>/<iaas>/<filename>` |
| FIPS heavy published | `bosh-core-stemcells-fips/<os-line>/<version>/<filename>` |
| Light candidate | `bosh-<provider>-light-stemcells-candidate/<line>/<version>/<filename>` |
| Light published | `bosh-<provider>-light-stemcells/<line>/<version>/<filename>` |

For FIPS, `<os-line>` is the OS line without the FIPS suffix, currently `ubuntu-jammy`. The dedicated FIPS bucket name already encodes the separate publication boundary, so repeating `-fips` in the bucket prefix is unnecessary. The FIPS index line key remains `ubuntu-jammy-fips` (see Index repository layout).

The first path segment MUST be the canonical line key, except in the dedicated FIPS buckets where it MUST be `<os-line>` as above. Buckets MAY retain additional existing prefixes after the line segment where they are operationally useful (for example `<iaas>` in the heavy candidate bucket).

### Filenames and stemcell identity

This RFC does **not** change public stemcell filenames or bosh.io stemcell names.

- Version, IaaS, hypervisor, OS line, variant, agent suffix, and architecture remain encoded in the filename as they are today.
- bosh.io parses stemcell identity from the meta4 `file.Name`, not from the bucket path. Changing filenames would change API names and listings and is out of scope.
- `rosetta` remains a filename variant (`-rosetta`), not a separate line or bucket namespace.
- FIPS remains a filename variant (`-fips`) within the separate FIPS line/buckets.

### ARM64

ARM64 MUST be given one explicit, consistent rule instead of the current separate `dev-arm64/` dimension with no matching published namespace.

- If ARM64 shares the amd64 release/version train, represent architecture as an attribute within the canonical line:
  - index: `dev/<line>/...-arm64.meta4` and `published/<line>/<version>/stemcells.meta4`
  - bucket: `<line>/<version>/<filename>-arm64.tgz`
  - candidate aggregation and publication MUST be architecture-aware. Filtering an unrelated ARM64 build out of the amd64 candidate is not sufficient by itself: the pipeline MUST also have an explicit path to include a matching ARM64 build in publication (for example a separate ARM64 aggregation/publication job, or matching-version architecture selection), and MUST record the `-arm64` download URL in the published meta4.
- If ARM64 maintains an independent release/version/promotion train, make it an independent canonical line and use the same key everywhere:
  - index: `dev/<line>-arm64/...`, `candidate/<line>-arm64/...`, `published/<line>-arm64/...`
  - bucket: `<line>-arm64/...`
  - do not keep a sibling `dev-arm64/<line>/` tree.

Before any ARM64 stemcell is published to bosh.io, bosh.io MUST be updated to parse and expose the architecture suffix. As of bosh-io-web commit `6b69a78` (2026-12-08), the filename regex supports `-fips` and `-rosetta` but not `-arm64`; arm64 artifacts published today would be ignored.

### bosh.io compatibility

This proposal is compatible with bosh.io because:

1. `published/*/*/*.meta4` still matches exactly one `published/<line>/<version>/stemcells.meta4` (or provider-specific `stemcells.<provider>.meta4`).
2. bosh.io reads the download URL and filename from the meta4 file. It does not derive a URL from the bucket path.
3. Filename-based identity and distro/variant parsing remain unchanged.

No bosh.io change is required to move bucket paths, as long as published meta4 files point at the new URLs and those objects are publicly readable. A bosh.io parser/API change is required before first ARM64 publication, and a UI/distro change is also required if a new public line name is exposed.

The two-level `published/<line>/<version>/` shape is a current discovery contract, not an immutable constraint. Since the community owns bosh.io, its discovery could be extended to support additional index path dimensions, for example architecture directories or nesting variants under the OS line. That would not make the bucket namespacing in this RFC easier, because bosh.io obtains artifact URLs from meta4 files rather than bucket paths, and new stemcell attributes such as ARM64 would still require bosh.io parsing, API, and UI support. Any relaxation should therefore be a separate coordinated change that preserves backward compatibility for existing `published/*/*/*.meta4` paths.

## Migration and Backward Compatibility

The migration is staged and additive.

### Phase 1: candidate and dev paths (low risk)

1. Update build tasks to emit and upload to `<line>`-prefixed candidate paths and meta4 URLs.
2. Update publisher copy logic to use separate source and destination keys. `publish.sh` currently copies `FROM/$file` to `TO/$file`; the new layout requires reading `<line>/<iaas>/<filename>` from the candidate bucket and writing `<line>/<version>/<filename>` to the published bucket.
3. Keep existing candidate objects in place; they can be cleaned up under normal retention.
4. Update any index resource filters or cleanup jobs that assume old paths.

`dev` and `candidate` are not consumed by bosh.io, so this phase has no direct bosh.io impact.

### Phase 2: new published releases

1. Publish new versions to `<line>/<version>/<filename>` and record those URLs in the new published meta4.
2. Keep all existing published objects at their legacy `<version>/<filename>` paths.
3. Do **not** rewrite historical published meta4 files or proactively delete legacy objects. Historical index commits, documentation, CI pins, and direct download links remain valid as long as their legacy objects exist under the existing retention policy; the Problem section already notes that some historical index entries have aged out.
4. Existing legacy objects are not moved; they age out under the normal three-year retention policy (see RFC-0010, Stemcell Cleanup). There is no flag day.

If the community later wants existing versions moved to the new layout, that MUST be an opt-in copy with a compatibility alias/retained original; a destructive move is not part of this RFC.

### Phase 3: special cases and cleanup

1. Stop writing to `ubuntu-resolute-rosetta`; retain or retire existing entries explicitly.
2. Define lifecycle/retention rules for `dev`, `candidate`, and `published` prefixes by line so stale meta4 entries and 404 artifacts do not accumulate.
3. Before publishing ARM64, complete the bosh.io parser/API update and adopt the chosen ARM64 line/attribute rule consistently across index and buckets.

### Breaking-change assessment

| Change | Impact | Mitigation |
|---|---|---|
| Candidate bucket path `<iaas>/...` → `<line>/<iaas>/...` | Internal pipeline and any direct candidate consumers | Update tasks/filters; old candidates grandfathered |
| Published bucket path `<version>/...` → `<line>/<version>/...` for new releases | New artifacts get new URLs; direct URL consumers of new versions must use published meta4 | New versions only; legacy URLs are not rewritten or deleted by this RFC and remain valid until objects age out under RFC-0010 retention |
| Moving/deleting existing published objects | Breaking for historical/direct URLs and old index commits | Do not do it; keep legacy objects |
| Adding a level under `published` | Current bosh.io discovery would ignore those entries until updated | Not part of this RFC; requires a separate coordinated bosh.io discovery change |
| Changing filenames | Breaks bosh.io identity/API names | Out of scope; filenames unchanged |
| ARM64 publication before bosh.io support | bosh.io ignores the artifacts | Coordinate bosh.io parser update first |
| FIPS bucket/line path change | Private/controlled consumers and hidden bosh.io entries | Keep FIPS buckets; apply line-first layout for new objects without deleting old |

## Alternatives Considered

### Option A: Keep buckets unchanged and only standardize the index

Leave published buckets at `<version>/<filename>` and candidate buckets at `<iaas>/<filename>`, and only fix index anomalies such as `ubuntu-resolute-rosetta` and `dev-arm64`.

- Pros: no bucket migration at all; least work; zero new URL surface.
- Cons: retains two different namespace models; cannot scope cleanup/lifecycle per line; cross-line prefixes remain shared; future special cases will keep improvising.

This is the acceptable fallback if any change to published bucket paths is unacceptable, but it does not fully solve the problem.

### Option B: Move all existing published objects and rewrite published meta4 files

Re-key every published object to `<line>/<version>/<filename>` and rewrite current index meta4 files to point at the new paths.

- Pros: immediately uniform bucket layout.
- Cons: breaks historical index commits and all external direct URLs; risks partial/mismatched migration; requires cleanup or aliases to avoid 404s; high operational risk for no bosh.io benefit.

Not recommended.

### Option C: Model variants and architecture as top-level lines

Use `ubuntu-resolute-rosetta`, `ubuntu-jammy-fips`, `ubuntu-noble-arm64` as line directories for every attribute.

- Pros: simple fixed-depth paths.
- Cons: variants like rosetta are not independent OS releases and should share the line's release/version/promotion constraints; splitting them caused the original rosetta problem (separate unconstrained publication chain). Only attributes with a genuinely separate publication boundary should become distinct line keys.

Rejected for variants; allowed for FIPS and, if independently released, ARM64.

## Open Questions

1. Does ARM64 share the amd64 release/version train, or will it have an independent release train? The answer chooses between the two ARM64 options in the Proposal.
2. Should legacy published objects continue aging out under RFC-0010's existing three-year retention after new versions move to line-first paths, or is a one-time retention extension needed?

## References

- bosh-io-web discovery contract: `stemcell/stemsrepo/s3_stemcells_repository.go` (`published/*/*/*.meta4`) and `stemcell/stemsrepo/s3_stemcell.go` (filename parsing), commit `6b69a78`.
- bosh.io publishing documentation: `docs/publishing-stemcells.md` in `cloudfoundry/bosh-io-web`.
- Historical namespacing changes and evidence:
  - `a6ebce2dc`, `d45ff04d9`: metalink index and OS-line directories introduced (2017).
  - `0a644a8a1`: candidate/publish split (2019); `0b61b0669d` (in `cloudfoundry/bosh-io-stemcells-core-index`): version-first published URLs (2019-03-06).
  - `a9074d1de`: per-OS publishing pipelines (2021).
  - `e3b413a92`: GCS publisher migration preserving version-first paths (2021).
  - `adbf1f9d5`: separate FIPS buckets and line (2023).
  - `46f271bc0`, `7e5373723`, `621933cfa`: rosetta introduced as separate line, then moved into shared resolute line as a variant (2026).
  - `58ba40090`: ARM64 support, `dev-arm64/` index tree, and `-arm64` filename suffix (2026).
- RFC-0010: Stemcell Cleanup.
- RFC-0023: CF components support FIPS certified stemcells.
