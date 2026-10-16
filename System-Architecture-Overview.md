# System Architecture Overview

`magere-brug` is a **Spiking Adaptive Activity Quantization (SAAQ) lab**. It owns the artifact registry, model manifests, pipeline recipes, and the CPU-only SNN components used to validate SAAQ runs. It is not a training framework (that is `rmems/agoge-forger`) and it holds no CUDA kernels (that is `myelin-accelerator`).

Sources: [README.md:1-24](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/README.md#L1-L24), [AGENTS.md:1-27](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md#L1-L27), [docs/ARCHITECTURE.md](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/docs/ARCHITECTURE.md)

## Workspace at a glance

A Cargo workspace (`members = ["crates/*"]`, `resolver = "3"`, edition 2024, version 0.1.0). There is no `rust-toolchain` file and no `rust-version`; CI uses floating `dtolnay/rust-toolchain@stable` and the Dockerfile builds on `rust:latest`.

| Crate | Kind | License | Role |
|-------|------|---------|------|
| `magere-cli` | binary `magere` | none declared in its `Cargo.toml` (links the GPL crate below since PR #23) | Manifest validate/inspect/register/verify, recipe validate/inspect/apply, `run-saaq`, `pack-goz1` |
| `magere-corinth-core` | library | Apache-2.0 OR MIT | CPU-only SNN pipeline: `TelemetryEncoder`, `TelemetryFunnel`, `SparseGifHiddenLayer`, `Projector`, `SnnLatentCalibrator` |
| `magere-grok-process` | library | **GPL-3.0-or-later** | Grok-1 GOZ1 layout, ternary/F16 quantisers, `DissectManifest` parsing. `run_quantize` is still a skeleton |
| `magere-bridge` | binary | none declared | Stub: `main` prints `Hello, world!` (see [magere-bridge](magere-bridge-Application-Entrypoint)) |

Python helpers in `scripts/` cover safetensors/GGUF inspection and config validation (see [Python Test Suite](Python-Test-Suite)).

Sources: [Cargo.toml](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/Cargo.toml), [crates/magere-cli/Cargo.toml](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/Cargo.toml), [crates/magere-grok-process/Cargo.toml](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-grok-process/Cargo.toml), [crates/magere-bridge/src/main.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-bridge/src/main.rs)

## Crate dependencies

Two in-workspace edges exist: `magere-cli` depends on `magere-corinth-core` (SAAQ runner) and, since PR #23 (`80e3eec`), on `magere-grok-process` (the `pack-goz1` runner in `crates/magere-cli/src/pack/`). `magere-grok-process` is GPL-3.0-or-later while the workspace root and `magere-corinth-core` are `Apache-2.0 OR MIT`, so the distributed `magere` binary now links GPL code. PR #23 flags this as needing an explicit licensing decision before a release or Docker image ships; no decision is recorded in the repo yet ([crates/magere-cli/Cargo.toml](https://github.com/rmems/magere-brug/blob/80e3eecd3f36dea9e4c7a07b7e89326ea9afbfad/crates/magere-cli/Cargo.toml)).

```mermaid
flowchart LR
    CLI["magere-cli (bin: magere)"] -->|"path dep"| CORE["magere-corinth-core"]
    GROK["magere-grok-process (GPL-3.0-or-later)"]
    BRIDGE["magere-bridge (stub)"]
    CLI -->|"path dep (pack-goz1)"| GROK
    SCHEMA["schemas/recipe.schema.json"] -->|"include_str! at build"| CLI
```

## The `magere` CLI

| Command | Module | Notes |
|---------|--------|-------|
| `validate <FILE>` | `main.rs` → `Manifest::validate` | Hand-written Rust checks in `manifest.rs`; the clap help says "against the JSON schema", but no JSON Schema engine runs for manifests |
| `register <FILE> [-r PATH]` | `main.rs` → `ArtifactRegistry::register_at` | Defaults to `registry.json` in the working directory; errors on an existing slug; stores the manifest path on the entry |
| `inspect <FILE>` | `main.rs` | Text summary; ends with `metadata.description` so a skeleton pack's caveat is shown |
| `verify <FILE> <SHA256>` | `checksum.rs` | SHA-256 only |
| `run-saaq <RECIPE> [--output-dir PATH]` | `saaq.rs` | See [SAAQ Runner](SAAQ-Runner) |
| `pack-goz1 <RECIPE> [-r/--registry PATH] [-o/--output-dir PATH]` | `pack/` | Runs a pack recipe with a `pack` block; writes a skeleton GOZ1 shell, its manifest (`status: planned`), and a registry entry. See [GOZ1 Manifests](GOZ1-Manifests#running-a-pack-magere-pack-goz1) |
| `recipe validate\|inspect\|apply` | `recipe/` | See [Recipe Pipeline](Recipe-Pipeline) |

Sources: [crates/magere-cli/src/main.rs:22-84](https://github.com/rmems/magere-brug/blob/80e3eecd3f36dea9e4c7a07b7e89326ea9afbfad/crates/magere-cli/src/main.rs#L22-L84), [crates/magere-cli/src/manifest.rs:214-218](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs#L214-L218)

## Data flow: manifests → recipes → SAAQ → handoff

```mermaid
flowchart TD
    M["manifests/examples/*.json"] -->|"magere validate"| V["Manifest::validate"]
    R["configs/recipes/*.json"] -->|"magere recipe validate"| RV["schema + semantic checks"]
    RV -->|"resolve refs inside repo"| M
    RV --> T{"recipe type"}
    T -->|"register"| REG["recipe apply: registry + manifests/ID.json + handoff/ID.json"]
    T -->|"saaq"| SAAQ["run-saaq (or recipe apply)"]
    T -->|"goz1_pack / ternary_pack (recipe apply refuses)"| PACK["magere pack-goz1 (needs a pack block)"]
    PACK --> GROKQ["magere-grok-process run_quantize (skeleton)"]
    GROKQ --> GOZ["NAME.goz1 + NAME.manifest.json (status: planned) + registry entry"]
    T -->|"gguf_export"| GE["placeholder"]
    SAAQ --> CORE["magere-corinth-core pipeline"]
    CORE --> OUT["latent_telemetry.csv + run_manifest.json"]
    REG --> H["combine-for-AI handoff (magere-brug/combine-for-ai-handoff/1)"]
```

The primary path the docs describe is **packable source → ternary pack (`magere-grok-process`) → GOZ1 → SAAQ (`magere-corinth-core`) → handoff (`combine-for-AI`)**. At `80e3eec` the pack step runs through `magere pack-goz1`, but `run_quantize` still emits placeholder payloads, so the output is a structurally valid GOZ1 shell, not a checkpoint (see [GOZ1 Manifests](GOZ1-Manifests)). The SAAQ step runs on telemetry, not on weights.

## SAAQ validation pipeline (per tick)

```mermaid
flowchart LR
    TS["TelemetrySnapshot (4 channels)"] --> F["TelemetryFunnel::encode_snapshot"]
    F --> FA["FunnelActivity (ternary events, spikes, potentials)"]
    FA --> P["Projector::project (EMBEDDING_DIM = 2048)"]
    P --> EW["surrogate expert weights (softmax of slice means)"]
    EW --> CAL["SnnLatentCalibrator / SnnDualLatentCalibrator"]
    CAL --> CSV["SnnLatentCsvExporter row"]
```

The expert weights are a surrogate derived from SNN activity, not the source model's router. Details: [SAAQ Runner](SAAQ-Runner), [SAAQ Projector Module](SAAQ-Projector-Module), [SNN Funnel and Latent GIF Layers](SNN-Funnel-and-Latent-GIF-Layers).

## Key constants

| Constant | Value | Where |
|----------|-------|-------|
| `EMBEDDING_DIM` | 2048 | [types.rs:9](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/types.rs#L9) |
| `SNN_NEURONS` | 2048 | [projector.rs:35](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/projector.rs#L35) |
| `TEMPORAL_BINS` | 4 | [projector.rs:36](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/projector.rs#L36) |
| `IZ_NEURONS` | 5 | [projector.rs:39](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/projector.rs#L39) |
| `FUNNEL_INPUT_NEURONS` / `FUNNEL_HIDDEN_NEURONS` | 2048 / 2048 | [funnel.rs:5-6](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/funnel.rs#L5-L6) |
| `GOZ1_MAGIC` / `GOZ1_VERSION` | `b"GOZ1"` / 1 | [types.rs:61-62](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-grok-process/src/types.rs#L61-L62) |
| `RUN_MANIFEST_SCHEMA` | `magere-brug/saaq-run/1` | [saaq.rs:74](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/saaq.rs#L74) |

The projector's Xavier-style init uses a deliberately truncated golden-ratio literal `GOLDEN_RATIO_FRAC: f32 = 1.618_034` under `#[allow(clippy::approx_constant)]`. The code comment calls it "an intentional deterministic seed; do not use f32::consts::GOLDEN_RATIO" (commit `710b50b`, PR #22) ([projector.rs:112-118](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/projector.rs#L112-L118)).

---

*Last updated: 2026-10-16*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `80e3eec` (main @ 0.1.0; PR #23 pack-goz1). Rewritten from the code; the earlier Cubic-mirrored page showed a "Quantization Orchestrator" step that does not exist.*
