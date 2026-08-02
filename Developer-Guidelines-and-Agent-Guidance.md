<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# Developer Guidelines and Agent Guidance

`magere-brug` serves as a Spiking Adaptive Activity Quantization (SAAQ) laboratory. It is responsible for the artifact registry, manifest system, SAAQ recipes, and CPU-only Spiking Neural Network (SNN) validation components. Its primary purpose is to prepare and track quantization experiments for Mixture-of-Experts (MoE) and SNN architectures, rather than acting as a general-purpose model training framework.

The project maintains strict boundaries between registry management, SAAQ calibration, and external neuromorphic inference engines. Developers and automated agents must adhere to the telemetry-oriented abstractions defined in the core crates to ensure compatibility with downstream tools like `myelin-accelerator` and `agoge-forger`.

Sources: [AGENTS.md:5-10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L5-L10), [README.md:3-8](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L3-L8)

## Project Scope and Boundaries

Understanding the limits of `magere-brug` is critical for maintaining architectural integrity. The project is focused on the "bridge" between raw model artifacts and quantized neuromorphic deployments.

### In-Scope Responsibilities
*   **Manifest System**: Defining model metadata and tracking artifact versions via `crates/magere-cli`.
*   **SAAQ Pipeline**: CPU-only SNN components in `crates/magere-corinth-core` for validating quantization recipes.
*   **Experiment Tracking**: Managing calibration configurations and per-run handoff files.
*   **Validation**: Providing tools for manifest schema compliance and artifact checksum verification.

Sources: [AGENTS.md:12-19](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L12-L19), [README.md:10-16](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L10-L16)

### Out-of-Scope Responsibilities
Developers should avoid implementing the following within this repository:
*   **CUDA Kernels**: Live in `myelin-accelerator`.
*   **Benchmark Scoring**: Handled by `combine-for-AI`.
*   **Model Training**: General training logic belongs in `rmems/agoge-forger`.
*   **Static Analysis**: Grok-specific checkpoint dissection is handled by `xai-dissect`.

Sources: [AGENTS.md:21-26](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L21-L26), [README.md:18-24](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L18-L24)

## Core Architecture and Data Flow

The system operates as a validation pipeline where environmental telemetry is transformed into spiking activity, which then drives SAAQ calibration.

### SAAQ Validation Pipeline
The data flow follows a specific sequence: `TelemetrySnapshot` → `TelemetryEncoder` → Spikes → Hidden GIF Layer → `Projector` → SAAQ Calibration.

```mermaid
flowchart TD
    TS[TelemetrySnapshot] --> TE[TelemetryEncoder]
    TE --> SP[Spikes]
    SP --> GIF[Hidden GIF Layer]
    GIF --> PROJ[Projector]
    PROJ --> CAL[SAAQ Calibration]
    CAL --> MAN[Model Manifest]
```
The diagram represents the telemetry-oriented abstraction used for SAAQ validation.
Sources: [AGENTS.md:29-30](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L29-L30), [crates/magere-corinth-core/src/types.rs:81-88](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs#L81-L88), [crates/magere-corinth-core/src/projector.rs:56-62](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L56-L62)

### SAAQ Update Rules
The project supports multiple versions of SAAQ update logic for experiment tracking, primarily focused on populating `SnnLatentSnapshot` data for analysis in downstream scripts.

| Rule Version | Description | Key Equation Components |
| :--- | :--- | :--- |
| `LegacyV1_0` | Baseline SAAQ rule | Activity pressure, membrane pressure, routing entropy |
| `SaaqV1_5SqrtRate` | Updated rule | Sqrt of firing rate, previous delta Q |

Sources: [crates/magere-corinth-core/src/latent.rs:13-17](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/latent.rs#L13-L17), [crates/magere-corinth-core/src/latent.rs:81-94](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/latent.rs#L81-L94)

## Manifest and Registry System

The manifest is the central source of truth for any model in the registry. It is defined by a JSON schema that enforces strict metadata requirements.

### Manifest Structure
A valid manifest must contain `metadata`, `model` information, and `source_artifact` details. Optional fields include `quantization` parameters and `backend_compatibility` matrices.

```mermaid
classDiagram
    class Manifest {
        +Metadata metadata
        +ModelInfo model
        +Artifact source_artifact
        +Quantization quantization
        +SAAQExperiment saaq_experiment
    }
    class ModelInfo {
        +String slug
        +String family
        +ParameterCount parameter_count
        +String architecture
        +MoELayout moe_layout
    }
    class Artifact {
        +String format
        +String path
        +Checksum checksum
        +String dtype_summary
    }
    Manifest *-- Metadata
    Manifest *-- ModelInfo
    Manifest *-- Artifact
    ModelInfo *-- MoELayout
```
The relationship between manifest components as defined in the Rust implementation and JSON schema.
Sources: [crates/magere-cli/src/manifest.rs:5-18](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L5-L18), [schemas/model_manifest.schema.json:11-15](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L11-L15)

### Validation Requirements
Automated agents must ensure all manifests pass the following checks:
1.  **Schema Version**: Must be $\ge 1$.
2.  **Architecture**: Must be `dense` or `moe`. If `moe`, a `moe_layout` is mandatory.
3.  **Source Formats**: Limited to `safetensors`, `gguf`, `hf_repo`, or `local_dir`.
4.  **Timestamps**: `created_at` must follow RFC3339 format.

Sources: [crates/magere-cli/src/manifest.rs:159-204](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L159-L204), [scripts/check_required_fields.py:27-50](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_required_fields.py#L27-L50)

## Implementation Constraints

*   **No Training Concepts**: Do not introduce loss functions, optimizers, or gradient descent unless explicitly building a bridge to `agoge-forger`.
*   **Rust Validation**: All changes must pass `cargo fmt`, `clippy` (with `-D warnings`), and `workspace` tests.
*   **Telemetry Preservation**: The telemetry-oriented abstraction in `magere-corinth-core` is a stable API and should not be reframed as a generic trainable block.
*   **Deployment**: All changes must go through Pull Requests; direct pushes to `main` are prohibited.

Sources: [AGENTS.md:28-36](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L28-L36), [AGENTS.md:46-51](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L46-L51)

## Key Data Structures

### Telemetry and Latent Snapshots
These structures are used to record the state of the SNN during validation runs.

```rust
// From crates/magere-corinth-core/src/types.rs
pub struct TelemetrySnapshot {
    pub gpu_temp_c: f32,
    pub gpu_power_w: f32,
    pub cpu_tctl_c: f32,
    pub cpu_package_power_w: f32,
    pub timestamp_ms: u64,
}

// From crates/magere-corinth-core/src/latent.rs
pub struct SnnLatentSnapshot {
    pub timestamp_ms: u64,
    pub avg_pop_firing_rate_hz: f32,
    pub membrane_dv_dt: f32,
    pub routing_entropy: f32,
    pub saaq_delta_q_target: f32,
    // ... environmental metrics
}
```
Sources: [crates/magere-corinth-core/src/types.rs:81-88](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs#L81-L88), [crates/magere-corinth-core/src/latent.rs:20-42](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/latent.rs#L20-L42)

### Projector Configuration
The `Projector` converts high-dimensional spike activity into dense embeddings. It supports multiple `ProjectionMode` variants: `RateSum`, `TemporalHistogram`, `MembraneSnapshot`, and `SpikingTernary`.

Sources: [crates/magere-corinth-core/src/projector.rs:18-28](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L18-L28), [crates/magere-corinth-core/src/projector.rs:76-88](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L76-L88)

`magere-brug` provides the foundational registry and validation logic for SAAQ quantization. By strictly separating model metadata and CPU-based spiking validation from the high-performance CUDA inference and training logic located in sibling repositories, the project ensures a modular and reproducible experimental environment.


## System Architecture

### System Architecture Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md)
- [AGENTS.md](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs)
- [crates/magere-corinth-core/src/projector.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs)
- [crates/magere-corinth-core/src/types.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs)
- [scripts/quant_awq.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/quant_awq.py)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `fe27f0e` (main @ 0.1.0)*
