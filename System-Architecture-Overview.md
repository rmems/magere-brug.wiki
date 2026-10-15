# System Architecture Overview

`magere-brug` is a **Spiking Adaptive Activity Quantization (SAAQ) lab**. It owns the artifact registry, model manifests, pipeline recipes, and the CPU-only SNN components used to validate SAAQ runs. It is not a training framework (that is `rmems/agoge-forger`) and it holds no CUDA kernels (that is `myelin-accelerator`).

Sources: [README.md:1-24](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/README.md#L1-L24), [AGENTS.md:1-27](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md#L1-L27), [docs/ARCHITECTURE.md](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/docs/ARCHITECTURE.md)

## Workspace at a glance

A Cargo workspace (`members = ["crates/*"]`, `resolver = "3"`, edition 2024, version 0.1.0). There is no `rust-toolchain` file and no `rust-version`; CI uses floating `dtolnay/rust-toolchain@stable` and the Dockerfile builds on `rust:latest`.

| Crate | Kind | License | Role |
|-------|------|---------|------|
| `magere-cli` | binary `magere` | workspace (Apache-2.0 OR MIT) | Manifest validate/inspect/register/verify, recipe validate/inspect/apply, `run-saaq` |
| `magere-corinth-core` | library | Apache-2.0 OR MIT | CPU-only SNN pipeline: `TelemetryEncoder`, `TelemetryFunnel`, `SparseGifHiddenLayer`, `Projector`, `SnnLatentCalibrator` |
| `magere-grok-process` | library | **GPL-3.0-or-later** | Grok-1 GOZ1 layout, ternary/F16 quantisers, `DissectManifest` parsing. `run_quantize` is still a skeleton |
| `magere-bridge` | binary | none declared | Stub: `main` prints `Hello, world!` (see [magere-bridge](magere-bridge-Application-Entrypoint)) |

Python helpers in `scripts/` cover safetensors/GGUF inspection and config validation (see [Python Test Suite](Python-Test-Suite)).

Sources: [Cargo.toml](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/Cargo.toml), [crates/magere-cli/Cargo.toml](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/Cargo.toml), [crates/magere-grok-process/Cargo.toml](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-grok-process/Cargo.toml), [crates/magere-bridge/src/main.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-bridge/src/main.rs)

## Crate dependencies

Only one in-workspace edge exists: `magere-cli` depends on `magere-corinth-core` (used by the SAAQ runner). `magere-grok-process` is not linked into the CLI at `710b50b`; the pack CLI that would link it is open work (issue #19).

```mermaid
flowchart LR
    CLI["magere-cli (bin: magere)"] -->|"path dep"| CORE["magere-corinth-core"]
    GROK["magere-grok-process (GPL-3.0-or-later)"]
    BRIDGE["magere-bridge (stub)"]
    CLI -.->|"pack CLI, issue #19 (not wired)"| GROK
    SCHEMA["schemas/recipe.schema.json"] -->|"include_str! at build"| CLI
```

## The `magere` CLI

| Command | Module | Notes |
|---------|--------|-------|
| `validate <FILE>` | `main.rs` → `Manifest::validate` | Hand-written Rust checks in `manifest.rs`; the clap help says "against the JSON schema", but no JSON Schema engine runs for manifests |
| `register <FILE> [-r PATH]` | `main.rs` → `ArtifactRegistry::register` | Defaults to `registry.json` in the working directory; errors on an existing slug |
| `inspect <FILE>` | `main.rs` | Text summary |
| `verify <FILE> <SHA256>` | `checksum.rs` | SHA-256 only |
| `run-saaq <RECIPE> [--output-dir PATH]` | `saaq.rs` | See [SAAQ Runner](SAAQ-Runner) |
| `recipe validate\|inspect\|apply` | `recipe/` | See [Recipe Pipeline](Recipe-Pipeline) |

Sources: [crates/magere-cli/src/main.rs:20-72](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/main.rs#L20-L72), [crates/magere-cli/src/manifest.rs:214-218](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs#L214-L218)

## Data flow: manifests → recipes → SAAQ → handoff

```mermaid
flowchart TD
    M["manifests/examples/*.json"] -->|"magere validate"| V["Manifest::validate"]
    R["configs/recipes/*.json"] -->|"magere recipe validate"| RV["schema + semantic checks"]
    RV -->|"resolve refs inside repo"| M
    RV --> T{"recipe type"}
    T -->|"register"| REG["recipe apply: registry + manifests/ID.json + handoff/ID.json"]
    T -->|"saaq"| SAAQ["run-saaq (or recipe apply)"]
    T -->|"goz1_pack / ternary_pack"| P19["not implemented: issue #19"]
    T -->|"gguf_export"| GE["placeholder"]
    SAAQ --> CORE["magere-corinth-core pipeline"]
    CORE --> OUT["latent_telemetry.csv + run_manifest.json"]
    REG --> H["combine-for-AI handoff (magere-brug/combine-for-ai-handoff/1)"]
```

The primary path the docs describe is **packable source → ternary pack (`magere-grok-process`) → GOZ1 → SAAQ (`magere-corinth-core`) → handoff (`combine-for-AI`)**. At `710b50b` the pack step is not executable; GOZ1 packs are recorded in manifests (see [GOZ1 Manifests](GOZ1-Manifests)) and the SAAQ step runs on telemetry, not on weights.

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

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `710b50b` (main @ 0.1.0). Rewritten from the code; the earlier Cubic-mirrored page showed a "Quantization Orchestrator" step that does not exist.*
