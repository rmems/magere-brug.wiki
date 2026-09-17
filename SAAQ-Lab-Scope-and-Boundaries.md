<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# SAAQ Lab Scope and Boundaries

`magere-brug` serves as the **Spiking Adaptive Activity Quantization (SAAQ) lab** for selected Mixture of Experts (MoE) and Spiking Neural Network (SNN) experiments. Its primary purpose is to own the artifact registry, manifest system, recipes, and CPU-only SNN validation components required to prepare and track SAAQ quantization experiments.

The project is strictly an experimental and validation environment. It does not handle general model training or high-performance GPU-accelerated neuromorphic inference, which are delegated to specialized sibling repositories within the `rmems` ecosystem.

Sources: [AGENTS.md:5-8](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L5-L8), [README.md:3-5](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L3-L5)

## Core System Scope

The "SAAQ Lab" boundaries define specific ownership of components involved in the quantization lifecycle.

### In-Scope Components
The following modules and tasks are natively owned by `magere-brug`:
*   **Model Manifests and Artifact Registry**: Managed via `crates/magere-cli`, this system tracks model metadata, source artifacts (safetensors, GGUF), and generated quantization artifacts.
*   **SAAQ Recipes**: Configuration and tracking for quantization experiments, including calibration datasets and per-run handoff files.
*   **CPU-only SNN Validation**: Handled by `crates/magere-corinth-core`, providing a pipeline for deterministic spike patterns and latent activity calibration.
*   **Calibration Logic**: Implementation of SAAQ update rules (e.g., `LegacyV1_0` and `SaaqV1_5SqrtRate`) used to fit candidate laws for quantization.

Sources: [AGENTS.md:12-18](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L12-L18), [README.md:8-14](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L8-L14), [crates/magere-corinth-core/src/latent.rs:13-17](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/latent.rs#L13-L17)

### Out-of-Scope Boundaries
To maintain technical focus, the following are explicitly excluded from the `magere-brug` repository:
*   **CUDA Kernels**: High-performance neuromorphic inference kernels for Blackwell/GPU hardware reside in `myelin-accelerator`.
*   **General Model Training**: Training loops, loss functions, and optimizers are owned by `rmems/agoge-forger`.
*   **Benchmark Scoring**: The neutral harness for scoring quantization experiments is in `combine-for-AI`.
*   **Static Analysis**: Checkpoint analysis for specific families (like Grok) is managed by `xai-dissect`.

Sources: [AGENTS.md:20-25](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L20-L25), [README.md:16-21](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L16-L21)

## Architectural Relationship and Data Flow

The SAAQ lab operates as a validation pipeline where telemetry and activity are transformed into quantization parameters.

```mermaid
flowchart TD
    Registry[Artifact Registry / Manifest] --> Source[Source Artifact: GGUF/Safetensors]
    Source --> Corinth[magere-corinth-core]
    
    subgraph CorinthPipeline [Validation Pipeline]
        direction TB
        Snapshot[Telemetry Snapshot] --> Encoder[Telemetry Encoder]
        Encoder --> Spikes[Spike Train]
        Spikes --> Hidden[Hidden GIF Layer]
        Hidden --> Proj[Projector]
    end
    
    CorinthPipeline --> Calib[SAAQ Calibration]
    Calib --> Latent[Latent LatentSnapshot]
    Latent --> CSV[CSV Exporter / SR.jl Input]
```

The `magere-corinth-core` crate is defined as an SAAQ validation pipeline rather than a generic trainable SNN block. It processes `TelemetrySnapshot` data into spike patterns and projects them to determine quantization pressure.

Sources: [AGENTS.md:28-30](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L28-L30), [crates/magere-corinth-core/src/latent.rs:71-75](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/latent.rs#L71-L75), [crates/magere-corinth-core/src/projector.rs:48-52](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L48-L52)

## Key Components and Data Structures

### Manifest System
The manifest defines the identity and quantization status of models. It is governed by a strict JSON schema that enforces requirements for architecture types and parameter counts.

| Component | Description | Relevant Fields |
| :--- | :--- | :--- |
| `Metadata` | Versioning and provenance. | `schema_version`, `manifest_id` |
| `ModelInfo` | Architecture classification. | `family`, `architecture` (dense/moe), `moe_layout` |
| `Artifact` | Source and generated files. | `format` (gguf, safetensors), `checksum`, `dtype_summary` |
| `Quantization` | Quantization parameters. | `method` (ternary; AWQ/GPTQ removed), `bits`, `group_size` |

Sources: [schemas/model_manifest.schema.json:15-180](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L15-L180), [crates/magere-cli/src/manifest.rs:7-60](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L7-L60)

### SAAQ Update Rules
`crates/magere-corinth-core` implements the update logic that defines how quantization changes based on model activity and hardware telemetry.

```rust
// crates/magere-corinth-core/src/latent.rs:76-88
let saaq_delta_q_target = match self.update_rule {
    SaaqUpdateRule::LegacyV1_0 => {
        let activity_pressure = (avg_pop_firing_rate_hz / 24.0).clamp(0.0, 1.0);
        let membrane_pressure = (membrane_dv_dt / 12.0).clamp(-1.0, 1.0);
        0.52 * saaq_delta_q_prev
            + 0.28 * activity_pressure
            + 0.12 * membrane_pressure
            + 0.20 * routing_entropy
            - 0.18
    }
    SaaqUpdateRule::SaaqV1_5SqrtRate => {
        0.0573 * avg_pop_firing_rate_hz.max(0.0).sqrt() + 0.496 * saaq_delta_q_prev
    }
};
```
Sources: [crates/magere-corinth-core/src/latent.rs:76-88](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/latent.rs#L76-L88)

### The Projector
The `Projector` is the bridge between spike activity and the dense embedding used for routing. It supports multiple projection modes:
*   **RateSum**: Per-neuron spike-count projection.
*   **TemporalHistogram**: Spikes binned over time.
*   **MembraneSnapshot**: Final membrane potentials.
*   **SpikingTernary**: GIF membrane integration producing ternary spikes (-1.0, 0.0, 1.0).

Sources: [crates/magere-corinth-core/src/projector.rs:11-20](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L11-L20), [crates/magere-corinth-core/src/projector.rs:200-210](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L200-L210)

## External Dependencies and Ecosystem

The SAAQ lab acts as a coordination hub, interacting with several external specialized tools:

```mermaid
graph TD
    Brug[magere-brug]
    Canal[corinth-canal] -- Reference SAAQ Impl --> Brug
    Forger[agoge-forger] -- Model Training --> Brug
    Dissect[xai-dissect] -- Static Analysis --> Brug
    Accel[myelin-accelerator] -- CUDA Kernels --> Brug
    Bench[combine-for-AI] -- Benchmark Scoring --> Brug
```

Technical constraints enforce that `magere-brug` must not introduce training-loop concepts (loss functions, dataloaders) unless specifically scoped as a bridge to `agoge-forger`.

Sources: [AGENTS.md:32-35](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L32-L35), [README.md:23-28](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L23-L28)

## Conclusion
The `magere-brug` SAAQ Lab is a focused environment for quantization experimentation. By maintaining strict boundaries between validation (CPU-only, manifest-driven) and execution (GPU-accelerated, training-heavy), it provides a stable registry and calibration pipeline for neuromorphic LLM research. All significant changes to the artifact tracking or validation logic are managed via `magere-cli` and `magere-corinth-core` crates.

Sources: [AGENTS.md:5-10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L5-L10), [crates/magere-cli/src/main.rs:1-10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs#L1-L10)

### Developer Guidelines and Agent Guidance

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md)
- [README.md](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs)
- [crates/magere-corinth-core/src/types.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs)
- [crates/magere-corinth-core/src/projector.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs)
- [crates/magere-corinth-core/src/latent.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/latent.rs)
- [scripts/check_required_fields.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_required_fields.py)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `fe27f0e` (main @ 0.1.0)*
