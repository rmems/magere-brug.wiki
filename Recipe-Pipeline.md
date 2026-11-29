# Recipe Pipeline

A **recipe** is a small JSON document under `configs/recipes/` that says what to register, pack, export, or calibrate. It never carries weights: it points at manifests and records the lineage of whatever a run produces. The recipe module landed in PR #25 (`9bff4ff`) and lives in `crates/magere-cli/src/recipe/`.

Sources: [crates/magere-cli/src/recipe/mod.rs:1-18](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/mod.rs#L1-L18), [schemas/recipe.schema.json](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/schemas/recipe.schema.json)

## Commands

`magere recipe` has three subcommands ([mod.rs:56-78](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/mod.rs#L56-L78)):

| Command | What it does |
|---------|--------------|
| `magere recipe validate <FILE>` | JSON Schema check, then semantic checks. Prints `✓ Recipe '<id>' is valid (type: …, runner: …)` and the file each input reference resolved to |
| `magere recipe inspect <FILE>` | Human-readable summary: inputs, outputs, lineage, calibration, handoff placeholders |
| `magere recipe apply <FILE> [-r/--registry PATH]` | Validates again, then executes `register` or `saaq`. Other types fail with a message naming the owner |

Pack recipes have their own command, `magere pack-goz1 <RECIPE>` (PR #23, `80e3eec`), documented on [GOZ1 Manifests](GOZ1-Manifests#running-a-pack-magere-pack-goz1).

## Recipe types and runners

| `type` | Meaning | Runner at `80e3eec` |
|--------|---------|--------------------|
| `register` | Record an existing source artifact (GGUF, safetensors, HF repo, local dir) without conversion | `magere recipe apply` (implemented) |
| `goz1_pack` | Pack a source into a GOZ1 artifact | `magere pack-goz1` when the recipe has a `pack` block (skeleton payloads, `status: planned`). `recipe apply` refuses with "see issue #19 (magere pack-goz1)" |
| `ternary_pack` | Ternary weight pack, normally emitted as GOZ1 | Same: `magere pack-goz1`; `recipe apply` refuses |
| `gguf_export` | Optional conversion from safetensors / HF / local dir to GGUF | Placeholder. `apply` errors and tells you to `register` existing GGUF files instead |
| `saaq` | SAAQ validation run | `magere run-saaq`, also reachable through `magere recipe apply` (see [SAAQ Runner](SAAQ-Runner)) |

AWQ and GPTQ are not recipe types. The schema's `safe_string` pattern rejects those words in any free-text field, and `additionalProperties: false` refuses unknown keys. Since PR #23 the schema also has an optional top-level `pack` object (only on `goz1_pack` / `ternary_pack`, and only with `generated_format: "goz1"`), and `Recipe` carries it as an untyped `pack` field so validation accepts it.

Sources: [mod.rs:84-104](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/mod.rs#L84-L104), [mod.rs:323-350](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/mod.rs#L323-L350), [mod.rs:382-395](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/mod.rs#L382-L395)

## Validation

`Recipe::validate` ([mod.rs:302-316](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/mod.rs#L302-L316)) runs three layers in order:

1. **Explicit nulls are rejected** (`saaq::reject_explicit_nulls`), so a `null` can't sneak past typed deserialisation.
2. **JSON Schema.** `schemas/recipe.schema.json` is embedded at build time with `include_str!` ([mod.rs:33](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/mod.rs#L33)), so validation doesn't depend on the working directory.
3. **Semantic checks** ([validate.rs:8-16](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/validate.rs#L8-L16)) for rules the schema can't express:
   - `register`, `goz1_pack`, `ternary_pack`, `gguf_export` need `inputs.source_manifest`. `saaq` needs `source_manifest` or `goz1_ref`, plus `outputs.output_dir`.
   - `calibration` is refused on `register` and `saaq`.
   - `saaq` recipes may not set `outputs.register: true`, `registry_path`, `artifact_path`, `generated_format`, `manifest_id`, `goz1_version`, `checksum_algorithm` or `lineage`.
   - `inputs.source_format` must be one of `gguf`, `safetensors`, `hf_repo`, `local_dir`, and must equal the referenced manifest's `source_artifact.format`.
   - Pack recipes accept only `safetensors` or `local_dir` sources (`PACKABLE_SOURCE_FORMATS`). `gguf_export` accepts `safetensors`, `hf_repo`, `local_dir` (`EXPORTABLE_SOURCE_FORMATS`). The check runs on both the declared and the resolved format.
   - `outputs.generated_format` is required for pack and export recipes: `goz1_pack` → `goz1`, `ternary_pack` → `goz1` or `ternary`, `gguf_export` → `gguf`.
   - `outputs.goz1_version` must be `1` and is only allowed with `generated_format: "goz1"`. `checksum_algorithm` must be `sha256`. `lineage.recipe_id` must equal `recipe_id`.
   - A `register` recipe may not set `outputs.register: false`. Its `outputs.manifest_id` must match the manifest's `metadata.manifest_id`, and a declared `generated_format` must match the manifest's `generated_artifact.format`.
   - For pack recipes with `outputs.register: true`, `manifest_id` and `artifact_path` are required. Pack `lineage.parent_manifest_id` / `parent_path` must match the source manifest.
   - `inputs.goz1_ref` must point at a manifest whose `generated_artifact` has `format: "goz1"` and `status: "success"`.

Sources: [validate.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/validate.rs), [mod.rs:36-50](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/mod.rs#L36-L50)

## Reference resolution

`inputs.source_manifest` and `inputs.goz1_ref` are resolved by `load_referenced_manifest` ([resolve.rs:95-143](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/resolve.rs#L95-L143)):

- The value must end in `.json`. Registry-id references are refused ("not resolvable yet (see issues #19/#8)").
- **Absolute paths are refused**: "must be a repository-relative path, not an absolute path".
- `..` segments are refused (checked per path component, so `model..v2.json` is fine).
- The search starts in the recipe file's directory and walks up its ancestors only as far as the repository root, marked by `.git` (directory or worktree file) or `Cargo.lock` ([resolve.rs:40-42](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/resolve.rs#L40-L42)). With no marker, only the recipe's own directory is searched. A match must canonicalise inside that boundary, so symlinks that escape are rejected.
- The resolved file must parse **and** pass `Manifest::validate`.

So a recipe in `configs/recipes/` can name `manifests/examples/olmoe-1b-7b-instruct.json` and validate from any working directory.

## What `apply` does for a `register` recipe

```mermaid
flowchart TD
    A["magere recipe apply FILE"] --> B["Recipe::validate (nulls, schema, semantics)"]
    B --> C{"type"}
    C -->|"goz1_pack / ternary_pack"| X1["Error: use magere pack-goz1 (issue #19)"]
    C -->|"gguf_export"| X2["Error: placeholder, use register"]
    C -->|"saaq"| S["saaq::run_saaq_from_json (no --registry allowed)"]
    C -->|"register"| D["Resolve source_manifest and load it"]
    D --> E{"gguf or safetensors?"}
    E -->|"yes"| F["source_artifact.path must be an existing file"]
    E -->|"no (hf_repo, local_dir)"| G["Skip file check"]
    F --> H["Prepare registry update (register_or_update)"]
    G --> H
    H --> I["Emit base dir: outputs.output_dir, else registry parent, else ."]
    I --> J["Reject symlinks and aliased paths"]
    J --> K["Write manifests/ID.json (byte copy)"]
    K --> L["Write handoff/ID.json (peira)"]
    L --> M["Write registry atomically (temp file + persist)"]
```

Step by step ([apply.rs:22-96](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/apply.rs#L22-L96)):

1. `inputs.source_manifest` must be a `*.json` path. A registry id is refused.
2. `outputs.register` defaults to `true` on a register recipe; the same `registers_output` helper drives `inspect` and `apply`, so they can't disagree ([mod.rs:376-380](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/mod.rs#L376-L380)).
3. **For `gguf` and `safetensors` sources, `source_artifact.path` must be an existing file** (relative paths resolve against the manifest's directory) ([apply.rs:113-141](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/apply.rs#L113-L141)). `hf_repo` and `local_dir` sources skip this check.
4. Registry: `--registry` wins over `outputs.registry_path`, which wins over `registry.json` in the working directory. `ArtifactRegistry::register_or_update` replaces an existing slug, keeps `registered_at` when the `manifest_id` is unchanged, and refuses to move a `manifest_id` that already belongs to another slug ([apply.rs:172-186](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/apply.rs#L172-L186), [registry.rs:56-79](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/registry.rs#L56-L79)).
5. Output tree: base is `outputs.output_dir`, else the registry file's parent directory, else `.`. Symlinked path components are rejected, and the registry, source manifest, emitted manifest and handoff may not alias the same file (except an in-place re-emit of the source manifest) ([apply_emit.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/apply_emit.rs)).
6. `<base>/manifests/<manifest_id>.json` is a byte-for-byte copy of the source manifest.
7. `<base>/handoff/<manifest_id>.json` is the peira handoff ([apply.rs:253-278](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/apply.rs#L253-L278)):

```json
{
  "schema": "magere-brug/combine-for-ai-handoff/1",
  "recipe_id": "...",
  "manifest_ref": "<metadata.manifest_id>",
  "model_slug": "<model.slug>",
  "source_artifact": { "format": "...", "path": "...", "checksum": "sha256:... (when present)" },
  "emitted_manifest": "<absolute path>",
  "benchmark_linkage": { "status": "...", "pipeline_id": "... (optional)" },
  "kernel_placeholders": ["ternary", "binary", "saaq"]
}
```

The checked-in Peira handoff still uses the schema identifier `magere-brug/combine-for-ai-handoff/1` and the legacy recipe key `handoff.combine_for_ai`. Keep these literal identifiers when constructing or consuming a handoff. [Handoff writer](https://github.com/rmems/magere-brug/blob/dffe7ab93acc779f30da04e5d81ac75e46fbcf74/crates/magere-cli/src/recipe/apply.rs)

`benchmark_linkage.status` comes from `handoff.combine_for_ai` when the recipe declares it (a disabled target reports `placeholder`), otherwise from the manifest's `benchmark_linkage.status`, otherwise `pending`.

8. The registry is written last, through a temp file in the same directory that is synced and then persisted over the old file ([apply.rs:188-226](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/apply.rs#L188-L226)).

> **Heads-up:** the README quick start runs `recipe apply configs/recipes/register-gguf-example.json`. That example points at `/models/olmoe/OLMoE-1B-7B-0125-Instruct-F16.gguf`, so on a machine without that file apply stops with `source_artifact.path '…' for local format 'gguf' is not an existing file`. `register-local-dir-example.json` (Grok-1, `local_dir`) applies anywhere because local-dir sources skip the file check.

## Checked-in examples

All nine validate at `80e3eec` (checked with `magere recipe validate`); `manifest-validate.yml` runs `magere recipe validate` over `configs/recipes/*.json` on every PR to `main`.

| File | `recipe_id` | Type | Source manifest |
|------|-------------|------|-----------------|
| `register-gguf-example.json` | `olmoe-register-gguf` | `register` | `olmoe-1b-7b-instruct.json` (gguf) |
| `register-deepseek-gguf-example.json` | `deepseek-coder-register-gguf` | `register` | `deepseek-coder-v2-lite.json` (gguf) |
| `register-safetensors-example.json` | `redpajama-register-safetensors` | `register` | `redpajama-incite-7b-chat.json` |
| `register-local-dir-example.json` | `grok-1-register-local-dir` | `register` | `grok-1-future-plan.json` (local_dir) |
| `gguf-export-placeholder-example.json` | `redpajama-gguf-export-placeholder` | `gguf_export` | `redpajama-incite-7b-chat.json` |
| `ternary-pack-goz1-example.json` | `redpajama-ternary-pack-goz1` | `ternary_pack` | `redpajama-incite-7b-chat.json` |
| `ternary-pack-example.json` | `grok-1-ternary-pack-example` | `ternary_pack` (with `pack` block, runnable by `pack-goz1`) | `grok-1-future-plan.json` (local_dir) + `fixtures/grok-mini-dissect.json` |
| `goz1-ref-example.json` | `olmoe-goz1-ref-example` | `goz1_pack` (reference only, no `pack` block) | `goz1-pack-example.json` (safetensors) |
| `saaq-example.json` | `olmoe-saaq-example` | `saaq` | `olmoe-1b-7b-instruct.json` + `goz1_ref` `goz1-pack-example.json` |

## Tests

Recipe tests live beside the module: `tests.rs` (21 tests), `tests_resolve.rs` (11), `tests_apply_register.rs` (13), `tests_apply_emit.rs` (10), `tests_apply_saaq.rs` (8), sharing fixtures from `test_support.rs`. `cargo test --workspace` passes at `80e3eec` (204 `magere` binary tests, 31 corinth-core, 10 grok-process, 1 doctest). PR #23 added the pack tests under `crates/magere-cli/src/pack/tests/` (`happy.rs`, `reject.rs`, `verify.rs`).

## Related

- [SAAQ Runner](SAAQ-Runner) · [GOZ1 Manifests](GOZ1-Manifests) · [CLI Artifact Registry](CLI-Artifact-Registry) · [Configuration Validation Pipeline](Configuration-Validation-Pipeline)

---

*Last updated: 2026-10-16*
*Sources: package tip `80e3eec` (main @ 0.1.0; PR #23 pack-goz1)*

## Shared recipe and registry handling

The CLI shares recipe document and registry admission code across `pack-goz1`, `register`, and `recipe apply`. Input and registry behavior should be read from that common path, with output and verification described by each command. The `magere-grok-process` crate is dual-licensed Apache-2.0 OR MIT. The old Docker packaging and Vultr smoke workflows were removed.

[crates/magere-cli/src/pack/recipe.rs](https://github.com/rmems/magere-brug/blob/dffe7ab93acc779f30da04e5d81ac75e46fbcf74/crates/magere-cli/src/pack/recipe.rs) | [crates/magere-cli/src/recipe/apply.rs](https://github.com/rmems/magere-brug/blob/dffe7ab93acc779f30da04e5d81ac75e46fbcf74/crates/magere-cli/src/recipe/apply.rs) | [crates/magere-grok-process/Cargo.toml](https://github.com/rmems/magere-brug/blob/dffe7ab93acc779f30da04e5d81ac75e46fbcf74/crates/magere-grok-process/Cargo.toml)
