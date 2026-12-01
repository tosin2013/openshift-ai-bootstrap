# AGENTS.md — openshift-ai-bootstrap

Orientation for agents working in this repository. Procedure lives in the skills listed
below; this file points at them and does not repeat them.

---

## What This Project Is

> "Deploy Red Hat OpenShift AI (RHOAI) on OCP 4.22 with GPU support on AWS, GCP, or
> Azure — using AgnosticD v2, Helm, and Argo CD GitOps."
> — `README.md:1-3`

Engineers and Red Hat field teams provision a fully operational RHOAI environment by
running a single `agd provision` command against a cloud-provider vars file. The
provisioning pipeline is the means; a working, user-accessible RHOAI environment (with
GPU-enabled notebooks, pipelines, and model serving) is the end.
— `.specify/memory/roadmap.md:108-111`

**Current status:** AWS ✅, GCP ✅, Azure ✅ — all three clouds verified at v1.0.0.
— `README.md:7`

**Spec tracking:** 8 specs in `specs/001-008/`; specs 001–005, 007, 008 are `verified`;
006 (OCP 5) is `planned`. Lifecycle is tracked by the `spec status` CLI and Spec Kit.
— `.specify/memory/roadmap.md:163-337`

---

## Where to Start

| Task | First command | Citation |
|---|---|---|
| Check environment readiness | `./bootstrap.sh --check-only` | `README.md:68-69`, `onboard.yml:148-248` |
| See roadmap and spec status | `spec status` | `README.md:26`, `onboard.yml:66-69` |
| Read deployment flow | `README.md:159-163` (architecture diagram) | — |
| Inspect cloud vars | `vars/rhoai-aws.yml`, `vars/rhoai-gcp.yml`, `vars/rhoai-azure.yml` | `README.md:119-123` |
| Read current pin values | `grep 'host_ocp4_installer_version:' vars/rhoai-aws.yml` | `vars/rhoai-aws.yml:10` |

**Always run `./bootstrap.sh --check-only` before any deployment task.** It validates
all 8 readiness prerequisites without touching infrastructure.
— `README.md:68-69`, `onboard.yml:148-248`

---

## Skill Index

All skills live under `.claude/skills/`. Load a skill before beginning its task.

| Skill path | Name | Description |
|---|---|---|
| `.claude/skills/rhoai-deploy/SKILL.md` | `rhoai-deploy` | Provision, validate, and tear down a Red Hat OpenShift AI (RHOAI) cluster on AWS, GCP, or Azure using AgnosticD v2 — including cloud-specific pre-flight, the 8-check validation gate, and teardown gotchas. |
| `.claude/skills/version-drift-response/SKILL.md` | `version-drift-response` | Respond to a weekly version-drift GitHub issue — identify which pinned component (OCP installer, RHOAI Helm chart, odh-gitops branch SHA) drifted, update the correct pin file, and confirm re-validation on a live cloud cluster before closing the issue. |
| `.claude/skills/gpu-sizing-update/SKILL.md` | `gpu-sizing-update` | Respond to a weekly model-catalog GitHub issue — evaluate newly detected HuggingFace models, determine their VRAM tier, and add qualified models to the correct tier table in docs/gpu-sizing.md. |

**Spec Kit skills** (installed by the Spec Kit Claude integration, not built in Stage 2):

| Skill path | Purpose |
|---|---|
| `.claude/skills/speckit-roadmap-write/SKILL.md` | Record spec lifecycle transitions in the roadmap |
| `.claude/skills/speckit-specify/SKILL.md` | Create or update a feature spec |
| `.claude/skills/speckit-plan/SKILL.md` | Generate a plan.md for a spec |
| `.claude/skills/speckit-tasks/SKILL.md` | Generate tasks.md for a spec |
| `.claude/skills/speckit-implement/SKILL.md` | Execute tasks from tasks.md |
| `.claude/skills/speckit-analyze/SKILL.md` | Cross-artifact consistency check |
| `.claude/skills/speckit-converge/SKILL.md` | Append remaining unbuilt tasks |
| `.claude/skills/speckit-clarify/SKILL.md` | Clarify underspecified areas in a spec |
| `.claude/skills/speckit-checklist/SKILL.md` | Generate a custom checklist |
| `.claude/skills/speckit-constitution/SKILL.md` | Create or update the project constitution |
| `.claude/skills/speckit-roadmap-brief/SKILL.md` | Pre-implementation roadmap briefing |
| `.claude/skills/speckit-roadmap-debrief/SKILL.md` | Post-implementation roadmap check |
| `.claude/skills/speckit-roadmap-sync/SKILL.md` | Reconcile roadmap vs. specs on disk |
| `.claude/skills/speckit-spec-status-review/SKILL.md` | Summarize roadmap status |
| `.claude/skills/speckit-spec-status-reconcile/SKILL.md` | Reconcile recorded vs. actual status |
| `.claude/skills/speckit-spec-status-explain/SKILL.md` | Explain a status diagnostic code |
| `.claude/skills/speckit-spec-status-close-gap/SKILL.md` | Close the verified-share gap |
| `.claude/skills/speckit-spec-status-unblock/SKILL.md` | List and unblock blocked items |
| `.claude/skills/speckit-spec-status-verify-readiness/SKILL.md` | Pre-verified evidence check |

---

## Boundaries and Approval Stops

Every path below is **approval-gated**: an agent must present the action and get
explicit confirmation before executing it. No skill auto-runs any of these.

| Action | Why gated | Skill carrying the stop |
|---|---|---|
| `agd provision` (any cloud) | Provisions live cloud infrastructure (~60 min, cloud costs, sandbox quota) | `rhoai-deploy` — ⛔ APPROVAL STOP section |
| `agd destroy` (any cloud) | Permanently destroys the OCP cluster and all cloud resources | `rhoai-deploy` — ⛔ APPROVAL STOP section |
| Editing any `vars/rhoai-*.yml` pin value | Triggers re-validation on a live cluster after the edit | `version-drift-response` — Step 2 |
| Editing `roles/ocp4_workload_rhoai/defaults/main.yml` chart or branch pin | Same as above — affects all three clouds | `version-drift-response` — Step 2 |
| Creating or pushing a release tag | Tags a named release; requires 8/8 PASS confirmed first | `rhoai-deploy` — Validation Gate section |
| Committing anything | Commits to the shared repo | CONTRIBUTING.md procedure — see Maintainer Rules below |
| Pushing a branch or opening a PR | Visible to others | Confirm with user before running `git push` |

**Secrets are never read or committed.** Secrets live outside this repo in
`~/agnosticd-v2-secrets/` and are excluded by `.gitignore:1`. Do not read, print,
or reference secret file contents.
— `README.md:49-61`, `.gitignore:1`

---

## Maintainer Rules

These rules are evidenced in the repository. Follow them for all contribution work.

### Spec-first workflow
All planned work must be captured as a spec before code is written.
Check the roadmap first: `spec status`
— `CONTRIBUTING.md:22-28`

New features need a spec entry in `.specify/memory/roadmap.md` and a directory under
`specs/0NN-*/` following the pattern in `specs/003-aws-deployment/`.
— `CONTRIBUTING.md:38-43`

### Validation gate
A spec cannot be recorded `verified` until all 8 `ocp4_workload_validate_rhoai` checks
pass on a live deployment. This is the release gate.
— `.specify/memory/roadmap.md:spec 008`, `CONTRIBUTING.md:57-60`

### Ansible conventions
- Role names: `ocp4_workload_*`
- Variable prefix: `ocp4_workload_<rolename>_`
- All tasks must have `name:` fields
- Use FQCN: `ansible.builtin.*`, `kubernetes.core.*`, `agnosticd.core.*`
- Run `ansible-lint` with the production profile before submitting
— `CONTRIBUTING.md:51-55`

### PR requirements
- Link to the spec entry in `.specify/memory/roadmap.md`
- All changed Ansible roles pass `ansible-lint` (production profile)
- If adding a cloud provider: a live deployment must have produced `VALIDATION: PASS`
- Update `docs/gpu-sizing.md` if adding new instance types
- Update `README.md` if the deployment flow changes
— `CONTRIBUTING.md:63-69`

### Commit conventions
Commits follow a descriptive short summary pattern evidenced in git history:
`<scope>: <what changed> — <why or outcome>`
Examples: `fix: upgrade actions/checkout@v4 → v7`, `Azure (spec 005): all fixes verified — 8/8 validation PASS`
— `git log --oneline` (observed convention, not formally documented)

---

## Known Drift

These items were flagged in the Stage 1 inventory. The authoritative source is listed;
do not use the stale value.

| Stale item | Authoritative source |
|---|---|
| `.pinned-versions/odh-gitops-sha` is referenced by `.github/workflows/version-drift-check.yml:65` but the file does not exist — the odh-gitops SHA drift check never triggers | Create the file with the current HEAD SHA of `rhoai-devtest` on first use; see `version-drift-response` skill |
| `CONTRIBUTING.md:11-13` lists specs 004, 005, 007, 008 as "open contribution areas" — all four are `verified` | `.specify/memory/roadmap.md` (v2.0.0, last amended 2026-11-30) |
| `Makefile:12` includes `$(WORKSHOP_LIB)/workshop.mk`; `scripts/deploy.sh:21` and `scripts/teardown.sh:19` source `$WORKSHOP_LIB/workshop-common.sh` — this external library (`~/.local/share/rhel-devops-skills/`) is not in the repo and cannot be version-pinned or verified from the checkout | The core deploy command is `agd provision` (`README.md:77-85`); the wrapper scripts add state management via the external library only |
| `.github/workflows/version-drift-check.yml` reads OCP version only from `vars/rhoai-aws.yml:10` — GCP (`vars/rhoai-gcp.yml:13`) and Azure (`vars/rhoai-azure.yml:16`) are not read by the workflow | Update all three files when bumping OCP version |
| `CODE_OF_CONDUCT.md` is not a standalone file — only referenced inline in `CONTRIBUTING.md:102-104` | Contributor Covenant v2.1 (unverified external link) |
| `SECURITY.md` is absent | No security disclosure process is documented in this repo |
