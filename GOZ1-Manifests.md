# GOZ1 Manifests

**GOZ1** is the hybrid packed-weight format written by `magere-grok-process` (file magic `GOZ1`: ternary tensors + FP16 passthrough). It is a first-class generated artifact in manifests, schemas, CLI validation, and examples.

## The primary path

**packable source → ternary pack (`magere-grok-process`) → GOZ1 → SAAQ (`magere-corinth-core`) → handoff (`combine-for-AI`).** AWQ and GPTQ were removed from the repo and are not supported.

## Manifest representation

In manifests, `generated_artifact` carries the pack. `Manifest::validate` (`magere validate`) enforces:

| Field | Rule at `710b50b` |
|-------|-------------------|
| `format` | Required; one of `goz1`, `gguf`, `ternary`, `binary`. `awq` / `gptq` get a dedicated "not supported; use goz1" error |
| `status` | Optional; one of `planned`, `running`, `success`, `failed`, `skipped` |
| `path` | Required unless `status` is `planned` or `skipped`. If the path exists on disk it must be a file |
| `version` | For `goz1`: must be `1` when set, and required when `status` is `success` |
| `source_lineage` | Parent `manifest_id` and source `path` used for packing |
| `tensor_summary` | Optional `tensor_count`, `f16_count`, `ternary_count`; for `goz1`, when all three are set, `f16_count + ternary_count` must equal `tensor_count` |

`quantization.method` must be one of `gguf`, `ternary`, `binary`, `saaq`, `none` (`goz1` is a generated format, not a method).

Sources: [crates/magere-cli/src/manifest.rs:267-372](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs#L267-L372), [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/schemas/model_manifest.schema.json), [crates/magere-grok-process/src/types.rs:61-62](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-grok-process/src/types.rs#L61-L62)

## Recipes referencing GOZ1

`schemas/recipe.schema.json` defines five recipe types: `register` | `goz1_pack` | `ternary_pack` | `gguf_export` | `saaq` (see [Recipe Pipeline](Recipe-Pipeline)). GOZ1-related fields:

- `inputs.goz1_ref` — a repository-relative **`*.json` manifest path**. Registry ids are refused at `710b50b` ("not resolvable yet (see issues #19/#8)"), and so are absolute paths. The referenced manifest must carry a `generated_artifact` with `format: "goz1"` and `status: "success"`.
- `outputs.generated_format` — `goz1_pack` must use `goz1`; `ternary_pack` may use `goz1` or `ternary`.
- `outputs.goz1_version` — must be `1` (`SUPPORTED_GOZ1_VERSION`) and is only allowed with `generated_format: "goz1"`.
- Pack recipes may only name `safetensors` or `local_dir` sources; GGUF is a registry/routing format, not a packer input.

`magere recipe validate` accepts pack recipes, but **`magere recipe apply` does not execute `goz1_pack` or `ternary_pack`** — it errors with "see issue #19 (magere pack-goz1)". `magere-grok-process`'s `run_quantize` is still a skeleton that writes a structurally valid pack shell without real tensor data.

Examples: `configs/recipes/goz1-ref-example.json` (`goz1_pack` over the safetensors source in `goz1-pack-example.json`, expecting the GOZ1 pack that same manifest records), `configs/recipes/ternary-pack-goz1-example.json` (pack config shape with calibration and lineage), and `configs/recipes/saaq-example.json` (runnable SAAQ recipe whose `goz1_ref` is `goz1-pack-example.json`).

Sources: [crates/magere-cli/src/recipe/validate.rs:195-228](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/validate.rs#L195-L228), [crates/magere-cli/src/recipe/validate.rs:363-392](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/validate.rs#L363-L392), [crates/magere-cli/src/recipe/resolve.rs:95-111](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/resolve.rs#L95-L111), [crates/magere-grok-process/src/stream.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-grok-process/src/stream.rs), [docs/ARCHITECTURE.md](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/docs/ARCHITECTURE.md)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `710b50b` (main @ 0.1.0)*
