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

`magere recipe validate` accepts pack recipes (including the new `pack` block), but **`magere recipe apply` does not execute `goz1_pack` or `ternary_pack`**: it errors with "see issue #19 (magere pack-goz1)". Pack recipes run through `magere pack-goz1` instead (below). `magere recipe validate` still prints the runner for pack recipes as "issue #19 (magere pack-goz1) — not implemented here", a label that predates PR #23.

Examples: `configs/recipes/ternary-pack-example.json` (runnable with `pack-goz1`, see below), `configs/recipes/goz1-ref-example.json` (reference-only `goz1_pack` with no `pack` block, so `pack-goz1` refuses it), `configs/recipes/ternary-pack-goz1-example.json` (pack config shape with calibration and lineage), and `configs/recipes/saaq-example.json` (runnable SAAQ recipe whose `goz1_ref` is `goz1-pack-example.json`).

Sources: [crates/magere-cli/src/recipe/validate.rs:195-228](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/validate.rs#L195-L228), [crates/magere-cli/src/recipe/validate.rs:363-392](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/validate.rs#L363-L392), [crates/magere-cli/src/recipe/resolve.rs:95-111](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/resolve.rs#L95-L111), [crates/magere-grok-process/src/stream.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-grok-process/src/stream.rs), [docs/ARCHITECTURE.md](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/docs/ARCHITECTURE.md)

## Running a pack: `magere pack-goz1`

Added in PR #23 (`80e3eec`, closes issue #19); code in `crates/magere-cli/src/pack/`.

```bash
cargo run --bin magere -- pack-goz1 configs/recipes/ternary-pack-example.json [--registry PATH] [--output-dir PATH]
```

**The `pack` block.** A `goz1_pack` / `ternary_pack` recipe becomes executable with a `pack` block, which maps onto `magere-grok-process`'s `QuantizeConfig`. The schema rejects a `pack` block on any other recipe type and requires `outputs.generated_format: "goz1"` alongside it. `pack-goz1` also refuses a recipe without one.

| Field | Required | Affects output today? |
|-------|----------|-----------------------|
| `dissect_manifest` | yes | **Yes.** The xai-dissect `DissectManifest` whose `preserve` / `fp16` / `ternary_candidates` tiers become the pack's tensor table |
| `input_dir` | no (defaults to the source manifest's path) | No; a missing directory is only reported as a note |
| `input_format` | no (`safetensors`, or `npy_dir` for a `local_dir` source) | No; GGUF and `hf_repo` sources must set it explicitly |
| `gif_threshold` | no (0.05, range 0–1) | No |
| `use_embedded_baseline` | no (false) | No |
| `allow_model_mismatch` | no (false) | Skips the check that the source manifest and the dissect manifest name the same model family |

`run_quantize` takes the config as `_config` and discards it, so only `dissect_manifest` changes the bytes; the other fields are validated and recorded for when real tensor loading lands.

**What a run does.**

```mermaid
flowchart TD
    R["pack recipe + pack block"] --> L["lock REGISTRY.lock, load registry"]
    L --> S["resolve inputs.source_manifest: path, or registry slug / manifest_id"]
    S --> D["load dissect manifest; family check unless allow_model_mismatch"]
    D --> Q["magere-grok-process run_quantize (skeleton)"]
    Q --> W["write OUTPUT_DIR/ID.goz1, fsync"]
    W --> V["read back: byte-for-byte compare, then parse_pack"]
    V --> M["write OUTPUT_DIR/ID.manifest.json, status planned"]
    M --> G["register slug SOURCE_goz1 (replaces own entry on re-run)"]
```

`ID` is `outputs.manifest_id`; `--output-dir` overrides `outputs.output_dir`, and `--registry` defaults to `registry.json` in the working directory. Paths inside the recipe resolve against the current working directory, so run it from the repo root. The byte comparison matters because `parse_pack` checks only the header and tensor table: a tail-truncated file would otherwise parse cleanly.

**Skeleton caveat.** `run_quantize` still writes a 4-byte placeholder payload with shape `[1, 1]` for every tensor. The output is a structurally valid GOZ1 shell, not a checkpoint. So the emitted `generated_artifact.status` is `planned` (never `success`), the full notice (`SKELETON_NOTICE`) is copied into `metadata.description`, the CLI prints it on every run, and `magere inspect` now prints the description last. Checked on `80e3eec`: the shipped example writes a 398-byte pack with 6 tensors (3 ternary, 3 f16/preserve) and registers it as `grok_1_future_goz1`.

**Licensing.** This made `magere-cli` link `magere-grok-process`, which is GPL-3.0-or-later. PR #23 asks for an explicit decision before the binary ships in a release or Docker image; none is recorded in the repo yet.

Sources: [crates/magere-cli/src/pack/mod.rs](https://github.com/rmems/magere-brug/blob/80e3eecd3f36dea9e4c7a07b7e89326ea9afbfad/crates/magere-cli/src/pack/mod.rs), [crates/magere-cli/src/pack/recipe.rs](https://github.com/rmems/magere-brug/blob/80e3eecd3f36dea9e4c7a07b7e89326ea9afbfad/crates/magere-cli/src/pack/recipe.rs), [crates/magere-cli/src/pack/paths.rs:54-116](https://github.com/rmems/magere-brug/blob/80e3eecd3f36dea9e4c7a07b7e89326ea9afbfad/crates/magere-cli/src/pack/paths.rs#L54-L116), [schemas/recipe.schema.json](https://github.com/rmems/magere-brug/blob/80e3eecd3f36dea9e4c7a07b7e89326ea9afbfad/schemas/recipe.schema.json), [configs/recipes/ternary-pack-example.json](https://github.com/rmems/magere-brug/blob/80e3eecd3f36dea9e4c7a07b7e89326ea9afbfad/configs/recipes/ternary-pack-example.json), [docs/ARCHITECTURE.md](https://github.com/rmems/magere-brug/blob/80e3eecd3f36dea9e4c7a07b7e89326ea9afbfad/docs/ARCHITECTURE.md)

---

*Last updated: 2026-10-16*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `80e3eec` (main @ 0.1.0; PR #23 pack-goz1)*
