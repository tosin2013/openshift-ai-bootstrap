# Agent Harness Quickstart — openshift-ai-bootstrap

Short orientation for a new human or agent. Read in this order:

1. **This file** — entry points and skill map
2. **`AGENTS.md`** (repo root) — project identity, boundaries, maintainer rules, known drift
3. **The relevant skill** — procedure for the specific task at hand

---

## What This Repo Does

Deploys Red Hat OpenShift AI (RHOAI) on OCP 4.22 with GPU support on AWS, GCP, or Azure
using AgnosticD v2, Helm, and Argo CD. See `README.md:1-3` for the one-line description
and `README.md:7` for current cloud verification status.

---

## First Commands

Before any deployment or maintenance task, confirm the environment is ready:

```bash
# 1. Check all 8 readiness prerequisites (read-only, no cloud calls)
./bootstrap.sh --check-only
# Must show 8/8 required PASS before any deployment

# 2. See current roadmap and spec status
spec status
# Requires spec-status v0.4.1 — README.md:26
```

These commands are cited in `onboard.yml:148-248` and `README.md:68-69`.

---

## Skill Map

Skills live under `.claude/skills/`. Load the skill for your task before starting work.

| Task | Skill to load |
|---|---|
| Provision, validate, or tear down a cloud cluster | `.claude/skills/rhoai-deploy/SKILL.md` |
| Respond to a weekly version-drift GH issue | `.claude/skills/version-drift-response/SKILL.md` |
| Respond to a weekly model-catalog GH issue | `.claude/skills/gpu-sizing-update/SKILL.md` |
| Write or amend a spec or roadmap entry | `.claude/skills/speckit-roadmap-write/SKILL.md` |
| Work through a spec lifecycle (specify → plan → tasks → implement) | `.claude/skills/speckit-specify/SKILL.md` and companions |

The three project-specific skills (`rhoai-deploy`, `version-drift-response`,
`gpu-sizing-update`) each carry their own Quick Diagnostics section — run those checks
first to confirm the skill still matches the repo state.

---

## Project Entry Points

| File / path | Purpose | Citation |
|---|---|---|
| `bootstrap.sh` | Onboarding — installs prereqs, configures, validates readiness | `README.md:37-69` |
| `onboard.yml` | Manifest read by `bootstrap.sh` — prereqs, setup steps, 8 validation checks | `bootstrap.sh:88-99` |
| `vars/rhoai-aws.yml` | AWS deployment config — OCP version, GPU instance, workload list | `README.md:119-123` |
| `vars/rhoai-gcp.yml` | GCP deployment config | `README.md:119-123` |
| `vars/rhoai-azure.yml` | Azure deployment config | `README.md:119-123` |
| `roles/ocp4_workload_rhoai/` | Ansible role that installs RHOAI via Helm + Argo CD | `README.md:145` |
| `roles/ocp4_workload_validate_rhoai/` | 8-check validation role; determines release gate | `README.md:170-180` |
| `specs/` | Spec Kit spec directories (001–008); lifecycle tracked by `spec status` | `CONTRIBUTING.md:30-32` |
| `.specify/memory/roadmap.md` | Living roadmap — constraints, decisions, spec entries | `CONTRIBUTING.md:43` |
| `.github/workflows/version-drift-check.yml` | Weekly: detects OCP/chart/odh-gitops drift, opens GH issue | `README.md` (implied by spec 007) |
| `.github/workflows/model-catalog-check.yml` | Weekly: detects new HuggingFace models, opens GH issue | `README.md:128-130` |
| `docs/gpu-sizing.md` | GPU instance sizing guide + model recommendations | `README.md:201` |

---

## Approval-Gated Paths

The following actions require explicit confirmation before execution. See `AGENTS.md`
(Boundaries and Approval Stops section) and the relevant skill for the full stop:

- `agd provision` / `agd destroy` — live cloud infrastructure
- Editing any version pin in `vars/rhoai-*.yml` or `roles/ocp4_workload_rhoai/defaults/main.yml`
- Creating or pushing a release tag
- Committing or pushing to the shared repo

No skill auto-runs any of these paths.

---

## Where to Go Next

- Full orientation, maintainer rules, and known drift: **`AGENTS.md`**
- Deployment procedure with per-cloud gotchas: **`.claude/skills/rhoai-deploy/SKILL.md`**
- Weekly CI response procedures: **`version-drift-response`** and **`gpu-sizing-update`** skills
- Spec lifecycle and roadmap: **`CONTRIBUTING.md`** and the Spec Kit skills
