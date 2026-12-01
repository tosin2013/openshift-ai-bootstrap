---
name: version-drift-response
description: Respond to a weekly version-drift GitHub issue — identify which pinned component (OCP installer, RHOAI Helm chart, odh-gitops branch SHA) drifted, update the correct pin file, and confirm re-validation on a live cloud cluster before closing the issue.
metadata:
  trigger: GitHub issue labelled "version-drift" opened by version-drift-check workflow
  related_workflow: .github/workflows/version-drift-check.yml
  schedule: weekly, Monday 08:00 UTC (cron 0 8 * * 1)
---

# Version Drift Response

## Quick Diagnostics

Run these before anything else. If a check fails, **stop and reconcile** — do not
proceed on stale instructions.

```bash
# 1. Confirm the detection workflow exists
test -f .github/workflows/version-drift-check.yml && echo OK || echo MISSING

# 2. Confirm the three pin source files the workflow reads from
grep 'host_ocp4_installer_version:' vars/rhoai-aws.yml   # line 10 → "4.22"
grep 'ocp4_workload_rhoai_chart_version:' roles/ocp4_workload_rhoai/defaults/main.yml  # line 5 → "v3.4"
grep 'ocp4_workload_rhoai_gitops_branch:' roles/ocp4_workload_rhoai/defaults/main.yml  # line 21 → "rhoai-devtest"

# 3. Check whether the SHA baseline file exists (it currently does not — see Known Drift)
test -f .pinned-versions/odh-gitops-sha && cat .pinned-versions/odh-gitops-sha || echo "FILE MISSING (expected drift)"
```

If any pin value differs from the values listed above, the skill's Known Drift section
no longer reflects reality. Update the skill (Write-Back Rule, below) before continuing.

---

## Background

`.github/workflows/version-drift-check.yml` runs every Monday at 08:00 UTC and on
`workflow_dispatch`. It checks three upstream sources against the repo's pinned values:

| Component | Pinned in | Workflow step |
|---|---|---|
| OCP installer minor | `vars/rhoai-aws.yml:10` | `steps.pinned` reads `host_ocp4_installer_version` |
| RHOAI Helm chart tag | `roles/ocp4_workload_rhoai/defaults/main.yml:5` | `steps.pinned` reads `ocp4_workload_rhoai_chart_version` |
| odh-gitops branch SHA | `.pinned-versions/odh-gitops-sha` (see Known Drift) | `steps.gitops` compares live SHA vs file content |

When drift is detected the workflow opens a GitHub issue labelled `version-drift,maintenance`
(`.github/workflows/version-drift-check.yml:149`) or comments on an existing open one.
The issue body includes a table: `Component | Pinned | Latest | Action`.

**This skill covers the human/agent response loop — from open issue to closed issue.**
Detection itself is fully automated and does not require agent action.

---

## Pin Locations (sources of truth)

### OCP installer version

Pinned in **three vars files** — all three must be kept in sync:

- `vars/rhoai-aws.yml:10` — `host_ocp4_installer_version: "4.22"`
- `vars/rhoai-gcp.yml:13` — `host_ocp4_installer_version: "4.22"`
- `vars/rhoai-azure.yml:16` — `host_ocp4_installer_version: "4.22"`

The workflow reads **only** `vars/rhoai-aws.yml` for the minor version
(`.github/workflows/version-drift-check.yml:23`). If only the AWS file is updated, GCP
and Azure deployments will still use the old pin on the next `agd provision`.

### RHOAI Helm chart version

Role default: `roles/ocp4_workload_rhoai/defaults/main.yml:5` —
`ocp4_workload_rhoai_chart_version: "v3.4"`

This default is overridden in every vars file:
- `vars/rhoai-aws.yml:54`
- `vars/rhoai-gcp.yml:35`
- `vars/rhoai-azure.yml:40`

Update the role default **and** all three vars file overrides. The workflow reads the
role default only, but the override in each vars file takes precedence at deploy time.

### odh-gitops branch SHA

Branch name: `rhoai-devtest` (Constraint C-05 in `.specify/memory/roadmap.md`).

The SHA baseline file `.pinned-versions/odh-gitops-sha` does not currently exist —
see **Known Drift**. Create it when you first pin a SHA:

```bash
mkdir -p .pinned-versions
echo "<sha>" > .pinned-versions/odh-gitops-sha
```

The workflow checks the live HEAD SHA of `rhoai-devtest` against this file at
`.github/workflows/version-drift-check.yml:65-66`. Without the file `PINNED` is empty
and the drift comparison never triggers for this component.

---

## Response Procedure

### Step 1 — Read the GH issue

Open the issue and note which components appear in the drift table. Each row is one
work unit.

### Step 2 — For each drifted component, update the pin

**OCP installer version bump** (e.g. `4.22` → `4.22.5` or `4.22` → `4.23`):

> **Minor bump** (e.g. `4.22.x` patch): update the minor string if the workflow
> reports a newer patch. The workflow compares the minor stream channel, not an
> exact patch, so a patch-level bump means verifying the new patch deploys cleanly —
> not necessarily changing the pin string (which is the minor `4.22`).
>
> **Minor bump** (e.g. `4.22` → `4.23`): edit all three vars files. This requires
> a full re-deployment on all three clouds before the issue can be closed.

Edit `vars/rhoai-aws.yml`, `vars/rhoai-gcp.yml`, `vars/rhoai-azure.yml` and change
`host_ocp4_installer_version` to the new value.

**RHOAI Helm chart version bump** (e.g. `v3.4` → `v3.5`):

Edit:
1. `roles/ocp4_workload_rhoai/defaults/main.yml:5`
2. `vars/rhoai-aws.yml:54`
3. `vars/rhoai-gcp.yml:35`
4. `vars/rhoai-azure.yml:40`

**odh-gitops branch SHA update:**

```bash
# Get current HEAD SHA of rhoai-devtest from the issue table (workflow output)
echo "<new-sha>" > .pinned-versions/odh-gitops-sha
```

### Step 3 — Run bootstrap validation (read-only, local)

```bash
./bootstrap.sh --check-only
```

This runs the 8 readiness checks defined in `onboard.yml:148-248` without deploying
anything. It confirms secrets and tooling are in place before spending ~60 min on a
live deploy.

### Step 4 — ⛔ APPROVAL STOP — live cluster deploy

**Do not run `agd provision` without explicit user confirmation.**

Before proceeding, present the user with:
- Which cloud(s) need re-validation (all three if chart or role defaults changed;
  only the affected cloud if only that cloud's vars file changed)
- The expected cost and time (~60 min per cloud)
- The expected outcome: all 8 `ocp4_workload_validate_rhoai` checks must pass
  (`VALIDATION: PASS`) before closing the issue

Deploy command pattern (from `README.md:77-85`):
```bash
cd ~/agnosticd-v2
./bin/agd provision \
  --guid <guid> \
  --config openshift-cluster \
  --account <sandbox-account-id>
```

### Step 5 — Confirm 8/8 validation

After deployment, run:
```bash
# Check all 8 validation checks passed
# Output in agnosticd_user_info — look for VALIDATION: PASS in deployment output
# Or check directly on the cluster:
export KUBECONFIG=~/agnosticd-v2-output/<guid>/openshift-cluster_<guid>_kubeconfig
oc get datasciencecluster -n redhat-ods-operator
oc get route rhods-dashboard -n redhat-ods-applications -o jsonpath='{.spec.host}'
```

The release gate rule (`.specify/memory/roadmap.md`, spec 008): a deployment is only
tagged as a release when all 8 checks emit `VALIDATION: PASS`.

### Step 6 — Update the roadmap and tag a release

After a confirmed 8/8 PASS:

1. Use the `speckit-roadmap-write` skill to record the version bump. If the bump
   applies to an existing verified spec (003/004/005), add a roadmap note, not a new spec.
2. Tag the release following the pattern in `README.md:7`:
   - AWS: `v0.<N>.0-aws`, GCP: `v0.<N>.0-gcp`, Azure: `v0.<N>.0-azure-final`

### Step 7 — Close the GH issue

Confirm in the issue comment that all three clouds passed 8/8 validation and the new
pins are committed.

---

## Common Failure Modes

| Symptom | Cause (cited) | Correct Response |
|---|---|---|
| AWS vars updated but GCP/Azure still deploy old version | `host_ocp4_installer_version` exists in all three vars files; workflow only reads `vars/rhoai-aws.yml:23` | Update all three files before deploying |
| `chart_version` override in vars file wins over role default | `vars/rhoai-aws.yml:54`, `vars/rhoai-gcp.yml:35`, `vars/rhoai-azure.yml:40` override `roles/ocp4_workload_rhoai/defaults/main.yml:5` | Update both role default and all three overrides |
| odh-gitops drift detected but SHA never changes | `.pinned-versions/odh-gitops-sha` does not exist (workflow line 65-66 returns empty `PINNED`); comparison is always false | Create the file with the current SHA from the issue table |
| `agd provision` fails at bastion packages | Bastion uses RHEL 10 Hourly2 AMI (`vars/rhoai-aws.yml:71-77`); GOLD AMI requires RHSM registration which sandbox accounts don't have | Confirm `agnosticd_images.bastion.name` still matches a valid RHUI image |
| nvidia.com/gpu not allocatable after deploy | GPU Operator takes 5-10 min after ClusterPolicy creation (`README.md:213`) | Wait and re-run the validate role; do not close the drift issue on a failed GPU check |
| GCP STOCKOUT on g2-standard-4 in us-east1 | Historical: g2 not available in us-east1 (Constraint C-07, `.specify/memory/roadmap.md`); current GCP vars use `a2-highgpu-1g` in us-east1 | Confirm `vars/rhoai-gcp.yml:26` before deploying to GCP |
| Azure: RHOAI chart version bump breaks DataScienceCluster | `components.dashboard` and `components.workbenches` must be `Managed`; other components can be `Removed` (Q3 note in roadmap) | Inspect Argo CD app status after chart bump before declaring PASS |

---

## Known Drift

| Item | Stale value / gap | Authoritative source | Action |
|---|---|---|---|
| `.pinned-versions/odh-gitops-sha` does not exist | File referenced in `.github/workflows/version-drift-check.yml:65` but never created | The workflow is authoritative on what the file should contain | Create the file with the current HEAD SHA of `rhoai-devtest` on first use |
| `CONTRIBUTING.md:11-13` lists specs 004, 005, 007, 008 as "open" | All four are `verified` as of roadmap v2.0.0 | `.specify/memory/roadmap.md` (last amended 2026-11-30) | Minor content drift; does not affect version pin procedure |
| Workflow detects OCP minor from `vars/rhoai-aws.yml` only | GCP and Azure have the same pin; they are not read by the workflow | `vars/rhoai-gcp.yml:13`, `vars/rhoai-azure.yml:16` | Always update all three files; the workflow report is not the full picture |

---

## Version & Dependency Sync

The following values must move together when any one changes:

| Pin | File : line | Must also update |
|---|---|---|
| `host_ocp4_installer_version` | `vars/rhoai-aws.yml:10` | `vars/rhoai-gcp.yml:13`, `vars/rhoai-azure.yml:16` |
| `ocp4_workload_rhoai_chart_version` | `roles/ocp4_workload_rhoai/defaults/main.yml:5` | `vars/rhoai-aws.yml:54`, `vars/rhoai-gcp.yml:35`, `vars/rhoai-azure.yml:40` |
| `ocp4_workload_rhoai_gitops_branch` | `roles/ocp4_workload_rhoai/defaults/main.yml:21` | `vars/rhoai-aws.yml:59`, `vars/rhoai-gcp.yml:40`, `vars/rhoai-azure.yml:45` |
| odh-gitops SHA | `.pinned-versions/odh-gitops-sha` | No dependents; this file is the baseline only |

There are no lockfiles, no package.json, no Helm `Chart.lock`, and no Dockerfile in
this repo. The dependency surface is entirely in the Ansible vars files and the role
defaults listed above.

The `Makefile` includes `$(WORKSHOP_LIB)/workshop.mk` (line 12) and
`scripts/deploy.sh` / `scripts/teardown.sh` source `$WORKSHOP_LIB/workshop-common.sh` —
both are from the external `rhel-devops-skills` library at
`~/.local/share/rhel-devops-skills/`. That library is **not in this repo** and cannot
be version-pinned from here. Treat it as a declared-but-unverifiable dependency.

**INFERRED:** The release tag convention (`v0.N.0-aws`, etc.) is derived from observed
tags in `README.md:7` and the roadmap. No formal release process document exists in
this repo; the convention is inferred from practice.

---

## Validation Criteria

After any version bump, before closing the GH issue:

1. `./bootstrap.sh --check-only` exits 0 (all 8 readiness checks defined in
   `onboard.yml:148-248` pass).
2. `agd provision` completes without error on each affected cloud.
3. `ocp4_workload_validate_rhoai` emits `VALIDATION: PASS` for all 8 checks
   (defined in `roles/ocp4_workload_validate_rhoai/tasks/workload.yml`).

**Cannot be reproduced locally:** Checks 2 and 3 require a live cloud cluster with
valid sandbox credentials. Bootstrap check 1 is the only gate runnable without
cloud access.

---

## Related Skills

- **`speckit-roadmap-write`** (`.claude/skills/speckit-roadmap-write/SKILL.md`) —
  use after a version bump is verified to record the transition in the roadmap.
  Version bumps on existing verified specs (003/004/005) add a roadmap note; they do
  not create a new spec unless the scope changes.
- **`speckit-spec-status-reconcile`** — use if the roadmap status of a spec needs
  correction after the update.

**Out of scope for this skill:**
- Initial cloud deployment (covered by `README.md` and `onboard.yml`)
- Authoring new Ansible roles (covered by `CONTRIBUTING.md` and `specs/002-*/`)
- Responding to the model-catalog GH issue — that is the `gpu-sizing-update` skill

---

## Write-Back Rule

When this skill's instructions diverge from what you observe in the repo — a changed
pin value, a file that now exists, a new failure mode encountered during deployment —
**update this skill file** and flag the change in your response for user review before
pushing or committing. Do not silently work around stale instructions.

Specific triggers to update this file:
- Any pin value changes (update Quick Diagnostics + Version & Dependency Sync tables)
- `.pinned-versions/odh-gitops-sha` is created (remove the Known Drift entry for it)
- A new cloud provider is added (update all file/line citations and the validation step)
- A new failure mode is encountered during a live deploy (add to Common Failure Modes)
