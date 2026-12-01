---
name: gpu-sizing-update
description: Respond to a weekly model-catalog GitHub issue — evaluate newly detected HuggingFace models, determine their VRAM tier, and add qualified models to the correct tier table in docs/gpu-sizing.md.
metadata:
  trigger: GitHub issue labelled "model-catalog" opened by model-catalog-check workflow
  related_workflow: .github/workflows/model-catalog-check.yml
  schedule: weekly, Monday 09:00 UTC (cron 0 9 * * 1)
---

# GPU Sizing Update

## Quick Diagnostics

Run these before anything else. If a check fails, **stop and reconcile** — do not
proceed on stale instructions.

```bash
# 1. Confirm the detection workflow exists
test -f .github/workflows/model-catalog-check.yml && echo OK || echo MISSING

# 2. Confirm the target document exists
test -f docs/gpu-sizing.md && echo OK || echo MISSING

# 3. Confirm the tier headers still match what this skill expects
grep -n "Entry tier\|Mid tier\|High tier\|Multi-GPU tier" docs/gpu-sizing.md
# Expected: lines ~175, ~191, ~215, ~224
```

If tier headers are absent or renamed, the table structure has changed. Update this
skill (Write-Back Rule, below) before continuing.

---

## Background

`.github/workflows/model-catalog-check.yml` runs every Monday at 09:00 UTC and on
`workflow_dispatch`. It queries the HuggingFace Hub API for recent models from five
organizations:

| Org | Limit | Filter |
|---|---|---|
| `ibm-granite` | 20 | none |
| `meta-llama` | 30 | none |
| `mistralai` | 20 | none |
| `Qwen` | 30 | none |
| `nvidia` | 30 | `nemotron` (grep -i) |

(Source: `.github/workflows/model-catalog-check.yml:22-35`)

The workflow cross-checks each model's short name against `docs/gpu-sizing.md` with a
case-insensitive grep. If the name is not found, it appears in the GH issue body as a
new model candidate. The issue is labelled `model-catalog,documentation`
(`.github/workflows/model-catalog-check.yml:90`).

**This skill covers the human/agent response loop — from open issue to updated doc.**
Detection itself is fully automated.

---

## Table Structure in docs/gpu-sizing.md

### Tier definitions (from `docs/gpu-sizing.md:11-17` and tier headings)

| Tier | VRAM range | Current deployment examples |
|---|---|---|
| Entry | 16–24 GB (T4, A10G, L4) | AWS `g4dn.xlarge` (T4, 16 GB), `g5.xlarge` (A10G, 24 GB); GCP `g2-standard-4` (L4, 24 GB); Azure `Standard_NC4as_T4_v3` (T4, 16 GB) |
| Mid | 40 GB (A100 40 GB) | GCP `a2-highgpu-1g` — current GCP deployment |
| High | 80 GB (A100 80 GB, 2×A100 40 GB) | Not in current deployment |
| Multi-GPU | 160 GB+ | Not in current deployment |

**Rule of thumb** (`docs/gpu-sizing.md:19-20`): 1B parameters ≈ 2 GB VRAM (FP16).
4-bit quantization reduces by ~4×. KV-cache adds 20–30% overhead.

### Column format per tier

**Entry tier** (`docs/gpu-sizing.md:177`, heading `### Entry tier`):

```
| Model | Params | VRAM (BF16) | VRAM (4-bit) | License | Notes |
```

**Mid tier** (`docs/gpu-sizing.md:193`, heading `### Mid tier`):

```
| Model | Params | VRAM needed | License | Notes |
```

**High tier** (`docs/gpu-sizing.md:216`, heading `### High tier`):

```
| Model | Params | VRAM needed | License | Notes |
```

**Multi-GPU tier** (`docs/gpu-sizing.md:224`, heading `### Multi-GPU tier`):

```
| Model | Params | Min setup | Notes |
```

The `Model` cell contains the full HuggingFace path in backtick code format:
`` `org/model-name` ``. Existing rows in the doc follow this pattern consistently.

---

## Response Procedure

### Step 1 — Read the GH issue

The issue body lists new models as `- [model/name](https://huggingface.co/...)` entries.
Each is a candidate, not a confirmed addition — evaluation is required.

### Step 2 — Filter models

Skip a model if any of the following applies:
- It is already present in `docs/gpu-sizing.md` (the workflow's grep is exact-substring;
  variant names can slip through — verify manually with `grep -i <short-name> docs/gpu-sizing.md`)
- It is a quantized variant of a model already listed (e.g. `-GPTQ`, `-AWQ`, `-gguf` suffixes)
- It is not from the five monitored organizations
  (`ibm-granite`, `meta-llama`, `mistralai`, `Qwen`, `nvidia/nemotron-*`)
- It requires restricted access or is not publicly available on HuggingFace

### Step 3 — Determine VRAM and tier

**INFERRED — not documented in this repo:** VRAM figures must be sourced from the model
card on HuggingFace (`https://huggingface.co/<org>/<model>`). The `docs/gpu-sizing.md`
document does not provide a sourcing procedure. Existing rows were written by the
maintainer based on model card data. Use the VRAM rule of thumb
(`docs/gpu-sizing.md:19-20`) as a cross-check but do not rely on it alone — MoE models
(e.g. Qwen3-Coder, Muse Spark) have active-param VRAM far below their total params.

For each model, determine:
- **Parameter count** (total and active, for MoE)
- **VRAM at BF16** (or FP16 — treat as equivalent for sizing)
- **VRAM at 4-bit** (approximate: BF16 VRAM ÷ 4, rounded up; note if official
  quantized weights exist)
- **License** (Apache 2.0, Llama 3.x, NVIDIA Open, etc.)
- **Tier**: based on VRAM at BF16 (the primary fit constraint without quantization)

Tier assignment:
- BF16 VRAM ≤ 24 GB → Entry tier
- BF16 VRAM 25–40 GB → Mid tier (or Entry tier at 4-bit if the 4-bit fit is tight)
- BF16 VRAM 41–80 GB → High tier
- BF16 VRAM > 80 GB → Multi-GPU tier

Models that fit a tier only at 4-bit (not BF16) belong in the tier where they
comfortably fit at 4-bit, with a note (see existing mid-tier Llama 3.3-70B row,
`docs/gpu-sizing.md:199`, for the "Fits tight" pattern).

### Step 4 — Write the new table row

Add the row at the **end** of the correct tier's table, before the next `---` or `>` callout block.

Use the column format for that tier (see Table Structure above). Follow these style conventions from existing rows:
- `Model` cell: backtick-quoted full HuggingFace path, e.g. `` `ibm-granite/granite-4.2-8b` ``
- `Notes` cell: short phrase; include month/year if the model is recent (e.g. `Aug 2026`)
- For MoE models: note the active parameter count and that "only active params load
  into VRAM" (see Qwen3-Coder row pattern, `docs/gpu-sizing.md:204`)

### Step 5 — Update the "Last updated" note

`docs/gpu-sizing.md:172` reads `> **Last updated: November 2026.**`. Update the month
and year to the current date after adding new rows.

### Step 6 — Verify the doc renders correctly

```bash
# No build step — just confirm the markdown table is well-formed
grep -c "^|" docs/gpu-sizing.md   # count table rows; should increase by number of rows added
```

No CI gate validates this document. Verification is visual only.

---

## Common Failure Modes

| Symptom | Cause | Correct Response |
|---|---|---|
| Model appears in the issue but is already in the doc | Workflow grep uses short name (after `/`), case-insensitive; variant casing can cause re-detection | Run `grep -i <short-name> docs/gpu-sizing.md` before adding; skip if found |
| Wrong tier assigned to a MoE model | Total params (not active params) used for VRAM estimate | For MoE models, use active-param count for VRAM sizing; annotate total params in the Notes cell |
| Issue opens weekly even though models were added | Workflow grep is `short=$(echo "$model_id" \| cut -d'/' -f2 \| tr '[:upper:]' '[:lower:]')` — it only checks the short name after `/`; the backtick format in the table is enough to match | Confirm the short model name (lowercase, after `/`) appears in the doc after the add |
| "Last updated" date not changed | Manual step (Step 5) skipped | Update `docs/gpu-sizing.md:172` on every edit to this file |
| CONTRIBUTING.md says to update `docs/gpu-sizing.md` with GPU instances, not models | CONTRIBUTING covers both — GPU instance additions and model additions are separate concerns | Follow Step 4 for model rows; GPU instance additions are a different edit entirely (not covered by this skill) |

---

## Known Drift

| Item | Gap | Authoritative source |
|---|---|---|
| No sourcing procedure for VRAM figures | The doc records VRAM values without citing a methodology | HuggingFace model cards are the de facto source (INFERRED); the doc itself provides only the rule-of-thumb cross-check at `docs/gpu-sizing.md:19-20` |
| Workflow monitors only 5 organizations | Models from other orgs (e.g. `google`, `microsoft`, `cohere`) are not checked | `.github/workflows/model-catalog-check.yml:22-35` is the authoritative org list; additions there require a corresponding update to this skill |
| `CONTRIBUTING.md:11` lists "GPU instance additions" as a contribution type but does not describe model additions | Model additions are only described in `docs/gpu-sizing.md:252-264` | `docs/gpu-sizing.md` is the authoritative procedure for model catalog maintenance |

---

## Version & Dependency Sync

This skill edits `docs/gpu-sizing.md` only. There are no lockfiles, manifests, or
generated artifacts tied to this document.

If a model is added that changes the recommended GPU tier for the current deployment,
the following may also need updating:
- `README.md` Cloud Providers table (line ~119) if the recommended default GPU changes
- `docs/dra-use-cases.md` if DRA recommendations depend on new model sizing

**INFERRED:** Neither `README.md` nor `docs/dra-use-cases.md` has an automated link
to `docs/gpu-sizing.md`. Cross-file consistency is a manual concern.

---

## Validation Criteria

After editing `docs/gpu-sizing.md`:

1. The workflow will re-run the following Monday. If the new model names appear in the
   doc (lowercase short name after `/`) the issue will not re-open for those models.
2. Visual check: the markdown table is well-formed (each row starts with `|`,
   column count matches the tier's header row).
3. No CI pipeline validates this document. The only automated gate is the next weekly
   run of the detection workflow.

**Cannot be reproduced locally without a GH token:** The model-catalog workflow uses
`gh issue create` / `gh issue comment` and the HuggingFace API, neither of which is
testable without credentials.

---

## Related Skills

- **`version-drift-response`** (`.claude/skills/version-drift-response/SKILL.md`) —
  covers responding to version-drift issues from the weekly `version-drift-check`
  workflow. Separate recurring task; uses different files.
- **`speckit-roadmap-write`** (`.claude/skills/speckit-roadmap-write/SKILL.md`) —
  not normally needed for model additions (doc-only change, no spec). Use it only if
  a model addition triggers a new spec (e.g. adding a new model serving workload role).

**Out of scope for this skill:**
- GPU instance additions to the cloud provider tables — those require vars file edits
  and are covered by `CONTRIBUTING.md` and the cloud-deployment spec pattern
- Running `agd provision` to test a new GPU instance — that is a deployment operation
- Updating validation role settings when switching GPU instances (`vars/rhoai-*.yml`
  `ocp4_workload_validate_rhoai_gpu_instance_type` and related vars)

---

## Write-Back Rule

When this skill's instructions diverge from what you observe in the repo — changed
tier headers, new column format in the tables, new monitored organizations in the
workflow, a changed cron schedule — **update this skill file** and flag the change
in your response for user review before pushing or committing. Do not silently work
around stale instructions.

Specific triggers to update this file:
- Tier headers in `docs/gpu-sizing.md` are renamed or reordered (update Quick Diagnostics
  and Table Structure)
- New organizations added to `.github/workflows/model-catalog-check.yml` (update
  Background table and Known Drift)
- Column format in a tier table changes (update Table Structure)
- A new failure mode is encountered during a model addition (add to Common Failure Modes)
