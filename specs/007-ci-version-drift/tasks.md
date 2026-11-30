# Tasks: CI Version-Drift Detection (spec 007)

- [x] Identify pinned version sources of truth:
      - OCP installer minor: `vars/rhoai-aws.yml` → `host_ocp4_installer_version: "4.22"`
      - RHOAI Helm chart tag: `roles/ocp4_workload_rhoai/defaults/main.yml` → `ocp4_workload_rhoai_chart_version: "v3.4"`
      - odh-gitops branch: `roles/ocp4_workload_rhoai/defaults/main.yml` → `ocp4_workload_rhoai_gitops_branch: "rhoai-devtest"`
- [x] Create `.github/workflows/version-drift-check.yml`:
      - Runs weekly Monday 08:00 UTC + workflow_dispatch
      - Checks latest OCP 4.22.x patch via OpenShift upgrade graph API
      - Checks latest RHOAI chart tag via Red Hat container catalog API
      - Checks odh-gitops `rhoai-devtest` branch last commit SHA via GitHub API
      - Opens GitHub issue labelled `version-drift` on drift; comments on existing open issue
      - Uses only `actions/checkout@v4` and `gh` CLI
- [x] Note: model-catalog-check.yml (separate workflow) handles Granite/Llama/Qwen/Nemotron model updates
- [x] Document in README: CI section references this workflow
