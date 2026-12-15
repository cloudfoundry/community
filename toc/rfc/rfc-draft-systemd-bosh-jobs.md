# Meta

[meta]: #meta

- Name: Support BOSH Jobs Managed by systemd Without Monit
- Start Date: 2026-11-13
- Author(s): @mkocher
- Status: Draft
- RFC Pull Request: https://github.com/cloudfoundry/community/pull/1706
- Related RFCs: (none)
- Affected Component(s): bosh-agent, bosh (director), bosh-cli, bpm-release, bosh-linux-stemcell-builder

## Summary

Add a first-class way for BOSH jobs to be supervised by systemd instead of monit. Release authors opt a job in by moving its job spec to version 2, where BPM is the default supervisor; process definitions stay in the job's existing `bpm.yml`. The BOSH agent generates the systemd configuration, and BPM continues to provide process isolation. Monit-managed and systemd-managed jobs coexist on the same VM, so releases can migrate one job at a time. Jobs can also declare readiness checks and start ordering, and scripts get a supervisor-neutral way to stop and start jobs. Monit is deprecated when this reaches GA and removed in a later major stemcell line.

## Problem

Monit is the process supervisor for every BOSH-deployed job. It has several problems:

**1. Monit is frozen on an old version due to a license change.**
BOSH stemcells ship monit **5.2.5**, released in March 2011. The current monit version is **5.35.2**. After 5.2.5, monit relicensed to AGPL-3+, which is incompatible with the Apache 2.0 license used by BOSH. The community cannot upgrade without a license exception. [This has been a known blocker since at least 2018.](https://github.com/cloudfoundry/bosh/issues/1295) We are permanently stuck on a 14-year-old process supervisor.

**2. We have already adopted systemd elsewhere in the BOSH stack.**
The BOSH agent itself moved to systemd (replacing runit) when the Noble stemcell was introduced. systemd is the standard process supervisor on every Linux distribution BOSH targets. Continuing to run a separate, frozen process supervisor alongside systemd creates unnecessary complexity.

**3. For jobs that already use BPM, the monit file is pure boilerplate.**
The vast majority of CF BOSH jobs use BPM for process isolation. Their monit files are identical copies of the same template:

```
check process <name>
  with pidfile /var/vcap/sys/run/bpm/<name>/<name>.pid
  start program "/var/vcap/jobs/bpm/bin/bpm start <name>"
  stop program "/var/vcap/jobs/bpm/bin/bpm stop <name>"
  group vcap
```

## Proposal

Release authors opt a job into systemd supervision in its job spec. The job keeps its existing `bpm.yml`; no new process-definition file is introduced. Jobs that don't opt in continue to use monit unchanged.

BPM is required for the systemd path. Release authors don't need to learn anything about systemd.

### Versioned Job Spec

The job `spec` gains two fields:

```yaml
# jobs/cloud_controller_ng/spec
name: cloud_controller_ng
schema_version: "2.0"
supervisor: bpm # the default for schema_version >= 2; may be omitted
templates:
  bpm.yml.erb: config/bpm.yml
  cloud_controller_ng.yml.erb: config/cloud_controller_ng.yml
```

**`schema_version`** declares which job spec format the job uses. A spec without it is version 1, today's format, and behaves exactly as today. Future minor versions can add features; BOSH components reject a job whose schema version is newer than they understand, rather than silently ignoring what they don't support.

**`supervisor`** declares how the job's processes are run:

| Value   | Meaning                                                                                                        |
| ------- | -------------------------------------------------------------------------------------------------------------- |
| `monit` | Today's behavior, and the default for version 1 specs.                                                         |
| `bpm`   | The processes in `bpm.yml` are supervised by BOSH through BPM, without monit. The default for version 2 specs. |
| `none`  | The job has nothing to supervise, such as errands and utility jobs.                                            |

systemd is an implementation detail and is not part of the job spec.

The supervisor is chosen per job by the release author; there is no deployment-level toggle. Problems such as a `supervisor: bpm` job with no `bpm.yml` are caught when the release is uploaded.

### How Jobs Run

For `supervisor: bpm` jobs, the agent generates a systemd service for each process in `bpm.yml`. Each service runs the process through BPM, and systemd restarts it if it exits, matching monit's behavior. The services are created fresh on every boot, so nothing starts before the agent has prepared the VM, and restarting the agent does not restart healthy workloads.

BPM is updated so that its foreground mode (`bpm run`) is suitable for use under systemd. A BPM version deployed with the job continues to take precedence over the one on the stemcell; if that BPM is too old to support this mode, the job fails with a clear error rather than falling back to monit.

### Coexistence and Compatibility

Monit and systemd jobs can run side by side on the same VM, and a single process is never supervised by both.

- Jobs with a version 1 spec, or `supervisor: monit`, keep using monit everywhere.
- Older Directors, agents and stemcells don't understand the new fields. Releases that need to stay deployable on them can keep their monit files alongside `supervisor: bpm`; older platforms use monit, and newer ones use systemd and ignore the monit file.
- A job with no monit file requires a new enough Director, agent and stemcell. On a platform that can't run it, the deploy fails with a clear error.

### Health Checks

Monit supports restarting a service when a health check fails. Rather than building health-check logic into the supervisor, jobs bring their own health checks as ordinary processes. Any process in `bpm.yml` can declare that when it exits, other processes in the same job should be restarted:

```yaml
# config/bpm.yml
processes:
  - name: cloud_controller_ng
    executable: /var/vcap/packages/cloud_controller_ng/bin/cloud_controller_ng
  - name: cc_healthchecker
    executable: /var/vcap/packages/cc_healthchecker/bin/healthchecker
    restarts_on_exit:
      - cloud_controller_ng
```

When `cc_healthchecker` exits, `cloud_controller_ng` is restarted. This design:

- Lets release authors write whatever health check logic they need in their process binary.
- Allows health check processes to be packaged and shared across jobs (the same pattern as healthchecker-release).
- Does not require any changes to the process being monitored — the main process is unaware of the health check.

Restarts triggered this way don't happen while BOSH is intentionally stopping the job, and are rate-limited so a failing health check can't restart the main process in a tight loop.

### Readiness

Any process in `bpm.yml` can declare a `ready_check`, a command that exits 0 once the process is ready to serve:

```yaml
# config/bpm.yml
processes:
  - name: bosh-dns
    executable: /var/vcap/packages/bosh-dns/bin/bosh-dns
    args:
      - --config
      - /var/vcap/jobs/bosh-dns/config/config.json
    ready_check: /var/vcap/jobs/bosh-dns/bin/wait
```

BPM runs the check inside the process's container after starting it, repeating it until it succeeds or times out, in which case the process is reported as failing. It runs only at startup; ongoing health checking is left to health-check processes. Without a `ready_check`, a process is ready once it has started. A job is reported as running only when all of its processes are ready, so deploys and `post-start` wait for readiness.

### Start Ordering

Today every job on a VM starts at once, and jobs that need another job cope by crashing and being restarted until it's available, or with workarounds such as starting bosh-dns from another job's `pre-start`. A job spec can instead list jobs on the same instance that must be ready before it starts:

```yaml
# jobs/director/spec
name: director
schema_version: "2.0"
starts_after:
  - bosh-dns
  - postgres
```

Listed jobs that aren't on the instance, or that are still supervised by monit, are ignored. If a listed job doesn't become ready, the jobs that depend on it don't start. Cycles are rejected at deploy time, and jobs stop in reverse order. Ordering applies during both deploys and reboots; ordering between instances remains the Director's job.

### Scripts That Call Monit

Some job scripts stop and start their job's processes by calling `monit`, most commonly BBR lock and unlock scripts, as the BBR exemplar release recommends. The agent provides a replacement that works for both monit and BPM jobs, so scripts can switch before the job migrates:

```
/var/vcap/bosh/bin/bosh-job-ctl stop <job>
/var/vcap/bosh/bin/bosh-job-ctl start <job>
```

`stop` gracefully stops all of the job's processes and keeps them stopped until `start`. Both return once the change has taken effect. This state survives an agent restart but not a reboot. Any Director start or stop overrides it, and `start` fails on an instance stopped through the Director.

### Lifecycle Hooks on VM Reboot

Today, `pre-start` and `post-start` only run during Director-orchestrated deployments. When a VM reboots without Director involvement, monit immediately starts all jobs, and neither hook runs. This is a long-standing gap in BOSH semantics.

During deploys nothing changes: the Director continues to tell the agent when to run each hook, as it does today. The new behavior is limited to reboots. For jobs with a version 2 spec, the agent runs both hooks on its own when the VM reboots, with the same ordering guarantees as a deploy:

1. All `pre-start` scripts finish before any job starts.
2. All jobs are running and ready before any `post-start` script begins.

As in a deploy, if a `pre-start` fails, the jobs are not started, and the failure is reported through the Health Monitor. Hooks are not rerun when only the agent restarts, and jobs stopped through the Director stay stopped.

Hooks already run on every deploy, so they are expected to be idempotent; this RFC makes that expectation explicit for reboots too. Jobs with a version 1 spec keep today's reboot behavior.

### What Is Not In Scope

**Raw systemd unit templates**: This RFC does not let release authors write systemd units directly. Jobs always run through BPM, which leads to more secure BOSH releases and avoids exposing the entire supervisor surface to release authors. A future schema version could add this if a real need arises.

**Older stemcell lines**: The systemd path targets the Resolute stemcell first. Supporting older stemcell lines is optional later work.

**Windows**: Windows stemcells are unaffected.

### Monit Deprecation and Removal

Monit is deprecated when the systemd path reaches GA and removed in a later major stemcell line. The timeline will be announced at GA so release authors have time to migrate. Until removal, monit continues to work for every job that uses it today.

## Migration Path for Release Authors

For an existing BPM-managed job:

1. Add `schema_version: "2.0"` to the job spec. `supervisor: bpm` is the default for version 2 specs, so it doesn't need to be added. Mark errands and utility jobs `supervisor: none`.
2. Make sure `pre-start` and `post-start` scripts are safe to run on reboot.
3. Replace monit-based health checks with health-check processes using `restarts_on_exit`.
4. Replace calls to `monit` in BBR and other scripts with `bosh-job-ctl`. Scripts can switch before the job migrates on platforms that ship `bosh-job-ctl`; releases that also support older platforms should fall back to `monit` when it isn't present.
5. Cut a new release.

Keep the monit file while the release must support older platforms, and remove it once it doesn't.

## Workstreams

- **bosh-agent**: generate and manage systemd services alongside monit, run lifecycle hooks on reboot, support `restarts_on_exit`, start jobs in `starts_after` order, and provide `bosh-job-ctl` for both monit and BPM jobs.
- **bpm-release**: make `bpm run` suitable for supervision by systemd, and run `ready_check` commands non-interactively inside the process's container (today BPM can only open an interactive shell there).
- **bosh (Director)**: understand the new job spec fields, reject `starts_after` cycles, accept jobs without monit files, and pass the supervisor choice to the agent.
- **bosh-cli**: the same job spec support for `create-release` and `create-env`.
- **bosh-linux-stemcell-builder**: ship what the systemd path needs in the Resolute stemcell.
- **Release authors**: migrate jobs as described above, when ready.

## Hat Tip

This RFC borrows heavily from @jpalermo's [original proposal](https://github.com/cloudfoundry/bosh-linux-stemcell-builder/discussions/338).
