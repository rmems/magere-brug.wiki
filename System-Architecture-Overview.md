<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# System Architecture Overview

## Introduction

`magere-brug` serves as a **Spiking Adaptive Activity Quantization (SAAQ) lab** designed for preparing and tracking model quantization experiments, specifically focusing on Mixture of Experts (MoE) and Spiking Neural Network (SNN) architectures. It acts as a central artifact registry and manifest system, providing the necessary infrastructure to manage model metadata, quantization recipes, and CPU-only SNN validation components.

The project scope includes the management of model manifests, SAAQ quantization recipes, calibration dataset configurations, and experiment tracking logs. It specifically provides the `magere-corinth-core` crate for SAAQ validation pipelines, which bridge spiking activity into dense embeddings for router context.

Sources: [README.md:3-17](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/README.md#L3-L17), [AGENTS.md:7-14](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/AGENTS.md#L7-L14)

## Core Components and Registry System

The architecture is centered around a manifest-driven registry that tracks the lifecycle of a model from source artifact to quantized product.

### Model Manifest Schema
The `Model Quantization Manifest` is the primary data structure, defining complete model metadata, source artifacts, quantization parameters, and backend compatibility.

| Component | Description |
|-----------|-------------|
| **Metadata** | Versioning, unique identifiers (manifest_id), and creation timestamps. |
| **Model Info** | Architecture details (Dense/MoE), parameter counts, and family classification. |
| **Source Artifact** | Details on the original model file (format, path, checksum, size). |
| **Quantization** | Parameters for the quantization process (method, bits, group size, calibration data). |
| **Generated Artifact**| Tracking for the output of quantization (status, path, checksum). |
| **SAAQ Experiment** | Metrics for SAAQ-specific runs, including routing entropy and expert utilization. |

Sources: [schemas/model_manifest.schema.json:7-270](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/schemas/model_manifest.schema.json#L7-L270), [crates/magere-cli/src/manifest.rs:5-135](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/manifest.rs#L5-L135)

### Registry Workflow
The system utilizes a CLI tool (`magere-cli`) to interact with the registry, allowing for validation, registration, and inspection of manifests.

```mermaid
flowchart TD
    A[Source Artifact] --> B[Manifest Creation]
    B --> C{magere-cli Validate}
    C -->|Valid| D[magere-cli Register]
    D --> E[Artifact Registry]
    E --> F[Quantization Orchestrator]
    F --> G[Generated Artifact]
    G --> H[Update Manifest Status]
```
The diagram shows the workflow from a raw source artifact to a registered and eventually quantized model tracked in the registry.
Sources: [crates/magere-cli/src/main.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/main.rs), [crates/magere-cli/src/saaq.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/saaq.rs)

## SAAQ Validation Pipeline (`magere-corinth-core`)

The `magere-corinth-core` crate implements the SAAQ validation pipeline. It is not a general training framework but a specialized pipeline for neuromorphic-ANN fusion.

### The Projector
The `Projector` is the central component of this module. It compresses high-dimensional SNN spike activity (neuron indices, firing rates, and membrane potentials) into a single dense embedding vector (`EMBEDDING_DIM = 2048`) used by the Router.

```mermaid
graph TD
    subgraph InputData [Telemetry & SNN Activity]
        S[Spike Train]
        P[Membrane Potentials]
        I[Izhikevich Potentials]
    end

    subgraph FeatureEngineering [Feature Construction]
        F1[Firing Rates EMA]
        F2[Temporal Histograms]
        F3[Clamped Potentials]
    end

    subgraph ProjectionModes [Projection Strategies]
        M1[RateSum]
        M2[TemporalHistogram]
        M3[MembraneSnapshot]
        M4[SpikingTernary]
    end

    InputData --> FeatureEngineering
    FeatureEngineering --> ProjectionModes
    ProjectionModes --> Output[Dense Embedding Vector]
```
The `Projector` processes raw SNN data through feature construction before applying a specific projection mode to generate an embedding.
Sources: [crates/magere-corinth-core/src/projector.rs:1-45](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/projector.rs#L1-L45), [crates/magere-corinth-core/src/types.rs:8-9](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/types.rs#L8-L9)

### Projection Strategies
The system supports multiple modes for aggregating spike activity:

1.  **RateSum**: Linear projection based on per-neuron spike counts; ideal for rate-coded telemetry.
2.  **TemporalHistogram**: Spikes binned over time, suitable for timing-sensitive data.
3.  **MembraneSnapshot**: Uses post-step membrane potentials for smooth gradient flow.
4.  **SpikingTernary**: Uses GIF (Generalised Integrate-and-Fire) membrane integration to fire ternary spikes (-1.0, 0.0, 1.0).

Sources: [crates/magere-corinth-core/src/projector.rs:9-15](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/projector.rs#L9-L15), [crates/magere-corinth-core/src/types.rs:125-131](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/types.rs#L125-L131)

## Quantization Orchestration

Sources: [crates/magere-cli/src/main.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/main.rs), [crates/magere-cli/src/saaq.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/saaq.rs)

### SAAQ Runner Orchestration
The recipe-driven SAAQ runner (`magere run-saaq <RECIPE>`) plans runs from a `type: "saaq"` recipe and writes a `run_manifest.json` reproducibility record plus `latent_telemetry.csv` into the recipe's output directory. (The old `AWQOrchestrator` was removed with the AWQ path.)

```mermaid
sequenceDiagram
    participant R as Recipe (saaq)
    participant C as magere run-saaq
    participant P as magere-corinth-core pipeline
    R->>C: load + validate recipe
    C->>P: TelemetryFunnel / Projector / Calibrator
    P-->>C: SnnLatentSnapshot per tick
    C-->>R: latent_telemetry.csv + run_manifest.json
```
This sequence illustrates how the runner orchestrates a deterministic SAAQ validation pass. See [SAAQ Runner](SAAQ-Runner).
Sources: [crates/magere-cli/src/main.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/main.rs), [crates/magere-cli/src/saaq.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/saaq.rs)

## Data Structures and Constants

The system relies on standardized types to ensure compatibility between the Rust-based core and the JSON-based manifests.

| Constant/Type | Value/Usage | Source |
|---------------|-------------|--------|
| `EMBEDDING_DIM` | 2048 | `types.rs:9` |
| `SNN_NEURONS` | 2048 | `projector.rs:37` |
| `TEMPORAL_BINS` | 4 | `projector.rs:38` |
| `IZ_NEURONS` | 5 | `projector.rs:41` |
| `ModelFamily` | Enum (Olmoe, Grok, Zaya, etc.) | `types.rs:12-40` |
| `CheckpointFormat`| Gguf, Safetensors | `types.rs:84-88` |

## Summary

`magere-brug` provides a structured environment for SAAQ quantization through a robust manifest and registry system. Its primary architectural value lies in the `Projector` component within `magere-corinth-core`, which enables the fusion of neuromorphic spiking data with standard ANN architectures. By tracking every stage of the quantization process—from source artifact format validation to generated artifact status—the system ensures reproducibility and traceability for complex MoE and SNN experiments.

Sources: [README.md:5-13](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/README.md#L5-L13), [AGENTS.md:7-14](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/AGENTS.md#L7-L14)

### Rust Workspace and Dependencies

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [Cargo.toml](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/Cargo.toml)
- [crates/magere-bridge/Cargo.toml](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-bridge/Cargo.toml)
- [crates/magere-cli/Cargo.toml](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/Cargo.toml)
- [crates/magere-corinth-core/Cargo.toml](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/Cargo.toml)
- [crates/magere-grok-process/Cargo.toml](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/Cargo.toml)
- [README.md](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/README.md)
- [AGENTS.md](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/AGENTS.md)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `9c899f9` (main @ 0.1.0)*
