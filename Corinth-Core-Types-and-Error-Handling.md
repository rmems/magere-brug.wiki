<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# Corinth Core Types and Error Handling

Corinth Core serves as the central library for the Spiking Adaptive Activity Quantization (SAAQ) validation pipeline. It defines the foundational data structures, model configurations, and error handling mechanisms required to bridge CPU-only Spiking Neural Network (SNN) components with neuromorphic-ANN fusion processes. The module is designed to be pure CPU, intentionally excluding CUDA dependencies to ensure portability across environments without GPU toolkits.

The core pipeline facilitates a data flow starting from `TelemetrySnapshot` through a `TelemetryEncoder`, resulting in spikes processed by a `SparseGifHiddenLayer`, projected into dense embeddings via a `Projector`, and finally calibrated using the `SnnLatentCalibrator`.
Sources: [crates/magere-corinth-core/src/lib.rs:5-29](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/lib.rs#L5-L29)

## Data Models and Core Types

The system utilizes a variety of specialized types to handle model metadata, runtime configurations, and telemetry snapshots. These types ensure deterministic spike patterns and consistent routing across different model families and architectures.

### Model Families and Architectures
Corinth Core supports a wide range of model families, primarily focusing on Mixture of Experts (MoE) and dense architectures. Each family is identified by a unique slug used for routing tensor selection.

| Family | Slug | Description |
| :--- | :--- | :--- |
| `Olmoe` | `olmoe` | OLMoE model family |
| `DeepSeek2` | `deepseek2` | DeepSeek-V2 MoE models |
| `Grok` | `grok` | Grok family checkpoints |
| `Nemotron` | `nemotron` | NVIDIA Nemotron models |
| `Zaya` | `zaya` | Zaya architecture |

Sources: [crates/magere-corinth-core/src/types.rs:10-75](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/types.rs#L10-L75)

### Runtime Configuration
The `ModelConfig` struct governs the execution of the hybrid quantization pipeline, specifying checkpoint formats, routing modes, and projection strategies.

```rust
pub struct ModelConfig {
    pub checkpoint_path: String,
    pub checkpoint_format: CheckpointFormat,
    pub model_family: Option<ModelFamily>,
    pub gpu_synapse_tensor_name: String,
    pub num_experts: usize,
    pub top_k_experts: usize,
    pub routing_mode: RoutingMode,
    pub snn_steps: usize,
    pub projection_mode: ProjectionMode,
    pub gpu_routing_telemetry_path: Option<PathBuf>,
}
```
Sources: [crates/magere-corinth-core/src/types.rs:104-121](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/types.rs#L104-L121)

### Telemetry and Latent Snapshots
Telemetry is captured via `TelemetrySnapshot`, which includes hardware metrics like GPU temperature and power. This data is transformed into `SnnLatentSnapshot` during calibration, adding SNN-specific metrics such as population firing rates and routing entropy.

```mermaid
classDiagram
    class TelemetrySnapshot {
        +f32 gpu_temp_c
        +f32 gpu_power_w
        +f32 cpu_tctl_c
        +u64 timestamp_ms
        +thermal_stress() f32
    }
    class SnnLatentSnapshot {
        +u64 timestamp_ms
        +f32 avg_pop_firing_rate_hz
        +f32 membrane_dv_dt
        +f32 routing_entropy
        +f32 saaq_delta_q_target
    }
    TelemetrySnapshot ..> SnnLatentSnapshot : Calibrated into
```
The `thermal_stress` calculation provides a clamped metric based on GPU temperature, used to seed deterministic spike patterns.
Sources: [crates/magere-corinth-core/src/types.rs:81-98](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/types.rs#L81-L98), [crates/magere-corinth-core/src/latent.rs:19-41](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/latent.rs#L19-L41)

## Projection and Embedding Logic

The `Projector` is the critical component that compresses high-dimensional spike activity into a dense embedding vector (of dimension `EMBEDDING_DIM = 2048`). This embedding serves as a context prefix for the model's router.

### Projection Modes
The behavior of the projector is determined by the `ProjectionMode`, which defines how spike activity is aggregated.

*   **RateSum**: Per-neuron spike-count converted via linear projection.
*   **TemporalHistogram**: Spikes binned over time to capture timing sensitivity.
*   **MembraneSnapshot**: Uses post-step membrane potentials for smooth gradient flow.
*   **SpikingTernary**: Uses GIF (Generalised Integrate-and-Fire) membrane integration to fire ternary spikes (-1, 0, 1).

Sources: [crates/magere-corinth-core/src/projector.rs:1-30](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/projector.rs#L1-L30), [crates/magere-corinth-core/src/types.rs:141-148](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/types.rs#L141-L148)

### Projection Workflow
The projector builds a feature vector from firing rates, temporal histograms, membrane potentials, and adaptive bank potentials (Izhikevich neurons).

```mermaid
flowchart TD
    In1[Spike Train] --> Feat[Feature Construction]
    In2[Membrane Potentials] --> Feat
    In3[Adaptive Potentials] --> Feat
    Feat --> Mode{Projection Mode}
    Mode -- Dense --> DenseProj[Dense Linear Projection]
    Mode -- Spiking --> GIF[GIF Membrane Integration]
    DenseProj --> Tanh[Tanh Squash]
    GIF --> Ternary[Ternary Spikes]
    Tanh --> Out[2048-dim Embedding]
    Ternary --> Out
```
The `SpikingTernary` mode incorporates a "reset-with-refractory" mechanism where the membrane potential is adjusted by the threshold value upon firing a spike.
Sources: [crates/magere-corinth-core/src/projector.rs:136-248](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/projector.rs#L136-L248)

## Latent Calibration and SAAQ Rules

The `SnnLatentCalibrator` and `SnnDualLatentCalibrator` are responsible for evolving SAAQ delta-q targets based on telemetry and SNN activity. 

### SAAQ Update Rules
Two primary rules are implemented for updating quantization targets:
1.  **LegacyV1_0**: A linear combination of activity pressure, membrane pressure, and routing entropy.
2.  **SaaqV1_5SqrtRate**: An updated rule utilizing the square root of the average population firing rate: `0.0573 * sqrt(rate) + 0.496 * prev_delta_q`.

Sources: [crates/magere-corinth-core/src/latent.rs:13-17](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/latent.rs#L13-L17), [crates/magere-corinth-core/src/latent.rs:77-92](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/latent.rs#L77-L92)

### Dual Calibration
The `SnnDualLatentCalibrator` runs both SAAQ rules in parallel. This allows researchers to compare trajectories against the same input stream without run-to-run noise.

```mermaid
sequenceDiagram
    participant C as DualCalibrator
    participant L as LegacyRule
    participant V as V1.5Rule
    C->>L: observe(telemetry, activity)
    C->>V: observe(telemetry, activity)
    L-->>C: SAAQ 1.0 delta-q
    V-->>C: SAAQ 1.5 delta-q
    Note over C: Merge into single Snapshot
    C-->>User: SnnLatentSnapshot (both rules)
```
Sources: [crates/magere-corinth-core/src/latent.rs:163-205](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/latent.rs#L163-L205)

## Error Handling

Corinth Core implements a centralized error handling strategy using the `thiserror` crate. The primary error type is `HybridError`, which encapsulates various failure modes encountered during manifest processing, model projection, and routing.

### HybridError Variants
| Variant | Description |
| :--- | :--- |
| `Io(std::io::Error)` | Standard I/O failures. |
| `Json(serde_json::Error)` | Serialization or deserialization errors. |
| `InputLengthMismatch` | Occurs when weight matrices or input buffers do not match expected dimensions (e.g., `EMBEDDING_DIM`). |
| `RouterForward(String)` | Errors specific to the routing logic, such as missing expert weights. |
| `WeightLoad(String)` | Failures when loading weights from the external spine (e.g., from Julia). |

Sources: [crates/magere-corinth-core/src/error.rs:10-35](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/error.rs#L10-L35)

### Result Alias
The crate defines a convenience `Result` type: `pub type Result<T> = std::result::Result<T, HybridError>;`. This is used throughout the library to provide consistent diagnostic messages across the CPU-only SNN pipeline.
Sources: [crates/magere-corinth-core/src/error.rs:37](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/error.rs#L37)

## Summary

Corinth Core provides the essential infrastructure for the SAAQ lab, ensuring that neuromorphic activity is accurately projected into embeddings for ANN routers. By maintaining a strict separation between CPU logic and GPU acceleration, and by providing robust, parallelized calibration rules (SAAQ 1.0 vs 1.5), it enables deterministic and reproducible quantization experiments. The strongly typed interface for `ModelConfig` and `TelemetrySnapshot`, paired with the `HybridError` system, creates a reliable foundation for the broader `magere-brug` ecosystem.


## Grok Model Processing

### Grok Artifact Processing

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/magere-grok-process/src/manifest.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs)
- [crates/magere-grok-process/src/lib.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/lib.rs)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/manifest.rs)
- [manifests/examples/grok-1-future-plan.json](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/manifests/examples/grok-1-future-plan.json)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/schemas/model_manifest.schema.json)
- [crates/magere-cli/src/main.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/main.rs)
- [AGENTS.md](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/AGENTS.md)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `9c899f9` (main @ 0.1.0)*
