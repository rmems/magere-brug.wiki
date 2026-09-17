# GOZ1 Manifests

**GOZ1** is the hybrid packed-weight format written by `magere-grok-process` (file magic `GOZ1`: ternary tensors + FP16 passthrough). It is a first-class generated artifact in manifests, schemas, CLI validation, and examples.

## The primary path

**packable source → ternary pack (`magere-grok-process`) → GOZ1 → SAAQ (`magere-corinth-core`) → handoff (`combine-for-AI`).** AWQ and GPTQ were removed from the repo and are not supported.

## Manifest representation

In `schemas/model_manifest.schema.json`, `generated_artifact` takes:

| Field | Value |
|-------|-------|
| `format` | `"goz1"` (alongside `gguf`, `ternary`, `binary` — prefer `goz1` for hybrid ternary packs) |
| `version` | Pack format version, aligned with `GOZ1_VERSION` — currently **1** (version `1` is required on successful GOZ1 manifests) |
| `status` | `planned` / `running` / `success` (+ `skipped`) |
| `path` | Required unless `planned`/`skipped` |
| `lineage` | Version/lineage info for the pack |
| `tensor_summary` | Tensor summary partition |

Generated-artifact validation was tightened to close `additionalProperties` for backends, require `path` unless `planned`/`skipped`, and require the GOZ1 version/test-tensor-summary partition.

## Recipes referencing GOZ1

`schemas/recipe.schema.json` defines recipe types `register` | `goz1_pack` | `ternary_pack` | `saaq`. GOZ1-referencing recipes use:

- `inputs.goz1_ref` — path or registry id of a registered GOZ1 pack
- `outputs.generated_format` — prefer `goz1`

Recipe inputs are validated by type. The SAAQ runner ([SAAQ Runner](SAAQ-Runner)) resolves `goz1_ref` as a contained, on-disk reference.

Examples: `configs/recipes/goz1-ref-example.json` (reference-only), `configs/recipes/saaq-example.json` (runnable SAAQ recipe referencing a GOZ1 pack). The packing CLI is tracked separately; the SAAQ runner is implemented.

Sources: `docs/ARCHITECTURE.md`, `schemas/model_manifest.schema.json`, `schemas/recipe.schema.json` in [rmems/magere-brug](https://github.com/rmems/magere-brug).
