# magere-brug

![A slender engineering bridge linking stacked artifact blocks on one side to tagged recipe folders on the other](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

**Magere is the SAAQ lab for evaluating selected MoE/SNN quantization experiments.** It owns experiment recipes, calibration, artifact provenance, run records, and CPU-only SNN validation.

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/magere-brug?branch=main)

**Spiking Adaptive Activity Quantization (SAAQ) lab** for selected MoE/SNN experiments: artifact registry, model manifests, pipeline recipes, and CPU-only SNN validation. Not a training framework (see `rmems/agoge-forger`) and no CUDA kernels (see `myelin-accelerator`).

| | |
|--|--|
| **Version** | 0.1.0 (workspace; edition 2024; no `rust-version` / toolchain file, CI uses floating stable) |
| **Wiki matches code at** | `main` @ [`80e3eec`](https://github.com/rmems/magere-brug/commit/80e3eecd3f36dea9e4c7a07b7e89326ea9afbfad) (2026-10-16) |
| **Binary** | `magere` (crate `magere-cli`) |
| **Repo** | https://github.com/rmems/magere-brug |

## What changed since the last wiki refresh (`710b50b`)

- **`magere pack-goz1` (PR #23, `80e3eec`, closes issue #19)** — runs a `goz1_pack` / `ternary_pack` recipe that carries a new `pack` block: recipe → `QuantizeConfig` → `magere-grok-process` `run_quantize` → GOZ1 file → byte-for-byte read-back and re-parse → emitted manifest → registry. The packer is still a skeleton (4-byte placeholder payloads), so the emitted `generated_artifact.status` is `planned`, never `success`. `magere-grok-process` now uses Apache-2.0 OR MIT. See [GOZ1 Manifests](GOZ1-Manifests#running-a-pack-magere-pack-goz1).

### Earlier (refresh to `710b50b`)

- **Recipe pipeline (PR #25, `9bff4ff`)** — `magere recipe validate|inspect|apply`, an embedded `schemas/recipe.schema.json`, a `register` runner that writes the registry atomically and emits `manifests/<id>.json` + a peira handoff, `saaq` apply via `run-saaq`, and eight checked-in example recipes. See [Recipe Pipeline](Recipe-Pipeline).
- **Truncated golden-ratio seed kept (PR #22, `710b50b`)** — the projector's `GOLDEN_RATIO_FRAC = 1.618_034` now carries `#[allow(clippy::approx_constant)]` so `cargo clippy -D warnings` stays green on newer stable.

## Quick start

```bash
cargo build --workspace
cargo test --workspace
cargo run --bin magere -- recipe validate configs/recipes/register-gguf-example.json
cargo run --bin magere -- run-saaq configs/recipes/saaq-example.json --output-dir /tmp/saaq
cargo run --bin magere -- pack-goz1 configs/recipes/ternary-pack-example.json   # skeleton GOZ1 shell into artifacts/packs/
```

`recipe apply` on a GGUF or safetensors `register` recipe needs the artifact file named in the manifest to exist locally; `configs/recipes/register-local-dir-example.json` applies anywhere (see [Recipe Pipeline](Recipe-Pipeline)).

## Start here

| Page | What it covers |
|------|----------------|
| [Overview](Overview) | Short hub map |
| [System Architecture Overview](System-Architecture-Overview) | Crates, CLI commands, data flow (Mermaid) |
| [Recipe Pipeline](Recipe-Pipeline) | Recipe types, validation, `register` apply, handoff |
| [SAAQ Runner](SAAQ-Runner) | `magere run-saaq`, outputs, determinism |
| [GOZ1 Manifests](GOZ1-Manifests) | GOZ1 generated artifacts and pack recipes |
| [Project Overview](Project-Overview) | Components and lifecycle |

## All pages

**Project**
- [Project Overview](Project-Overview)
- [SAAQ Lab Scope and Boundaries](SAAQ-Lab-Scope-and-Boundaries)
- [Developer Guidelines and Agent Guidance](Developer-Guidelines-and-Agent-Guidance)
- [System Architecture Overview](System-Architecture-Overview)
- [Rust Workspace and Dependencies](Rust-Workspace-and-Dependencies)
- [magere-bridge (stub crate)](magere-bridge-Application-Entrypoint)

**SNN pipeline (`magere-corinth-core`)**
- [Telemetry Abstraction and Metrics](Telemetry-Abstraction-and-Metrics)
- [SNN Funnel and Latent GIF Layers](SNN-Funnel-and-Latent-GIF-Layers)
- [SAAQ Projector Module](SAAQ-Projector-Module)
- [Corinth Core Types and Error Handling](Corinth-Core-Types-and-Error-Handling)

**Grok-1 processing (`magere-grok-process`)**
- [Grok Artifact Processing](Grok-Artifact-Processing)
- [Grok Precision and Quantization Mapping](Grok-Precision-and-Quantization-Mapping)
- [Grok Stream Handlers and Weight Packing](Grok-Stream-Handlers-and-Weight-Packing)
- [Grok Checkpoint Selection Rules](Grok-Checkpoint-Selection-Rules)

**CLI, manifests and recipes (`magere-cli`)**
- [CLI Artifact Registry](CLI-Artifact-Registry)
- [CLI Manifest Management and Checksums](CLI-Manifest-Management-and-Checksums)
- [Model Manifest JSON Schema](Model-Manifest-JSON-Schema)
- [Example Model Manifests](Example-Model-Manifests)
- [GOZ1 Manifests](GOZ1-Manifests)
- [Recipe Pipeline](Recipe-Pipeline)
- [SAAQ Runner](SAAQ-Runner)

**Model configs**
- [Cloud Model Integration](Cloud-Model-Integration)
- [Local Inference Compatibility](Local-Inference-Compatibility)
- [Batch Routing and File Systems](Batch-Routing-and-File-Systems)

**Python helpers**
- [Artifact Shape Validation Tools](Artifact-Shape-Validation-Tools)
- [Safetensors Inspection Tool](Safetensors-Inspection-Tool)
- [GGUF Registration Tool](GGUF-Registration-Tool)
- [AWQ Quantization Script](AWQ-Quantization-Script) (removed path, kept for old links)

**Validation, CI and packaging**
- [Configuration Validation Pipeline](Configuration-Validation-Pipeline)
- [Python Test Suite](Python-Test-Suite)
- [Rust CI, Linting, and Testing](Rust-CI-Linting-and-Testing)
- [Retired Docker packaging](Docker-Infrastructure)

## Related

- [corinth-canal](https://github.com/rmems/corinth-canal) — reference SAAQ implementation
- [agoge-forger](https://github.com/rmems/agoge-forger) — model-training forge
- [myelin-accelerator](https://github.com/rmems/myelin-accelerator) — CUDA neuromorphic kernels
- [peira](https://github.com/rmems/peira) — benchmark harness that consumes the handoff files
- [xai-dissect](https://github.com/rmems/xai-dissect) — Grok-family checkpoint analysis

---

*Last updated: 2026-10-16*
*Sources: package tip `80e3eec` (main @ 0.1.0). The pack-goz1 changes (System Architecture Overview, Recipe Pipeline, GOZ1 Manifests, CLI Artifact Registry, Model Manifest JSON Schema) are checked against `80e3eec`; other pages were last re-checked against `710b50b`. Most page bodies were first mirrored from the Cubic AI Wiki export (`rmems-magere-brug-wiki-v1.md`) and have been re-checked against `710b50b`; source links are pinned to `710b50b`.*

## Latest documentation refresh

- [Shared recipe and registry handling](Recipe-Pipeline#shared-recipe-and-registry-handling)
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/magere-brug?branch=main)
- [Repository revision reviewed](https://github.com/rmems/magere-brug/tree/dffe7ab93acc779f30da04e5d81ac75e46fbcf74)

*Wiki updates by Codex (OpenAI).*

[Magere experiment scope](https://github.com/rmems/magere-brug/blob/dffe7ab93acc779f30da04e5d81ac75e46fbcf74/README.md) | [Peira handoff consumer](https://github.com/rmems/peira/blob/03404fc31df26e2d2daffc561ee7a9975cf7d016/README.md)
