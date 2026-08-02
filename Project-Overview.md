<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# Project Overview

`magere-brug` is a **Spiking Adaptive Activity Quantization (SAAQ) lab** focused on preparing and tracking quantization experiments for Mixture-of-Experts (MoE) and Spiking Neural Network (SNN) models. It serves as a central hub for artifact registry, manifest management, and SAAQ quantization recipes.

The project provides the necessary infrastructure for SAAQ experiments, including a comprehensive manifest system for model metadata, artifact tracking, and a CPU-only SNN pipeline for validation. It is designed to work in conjunction with other components like `corinth-canal` for SAAQ implementation and `myelin-accelerator` for neuromorphic inference.

Sources: [README.md:3-8](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L3-L8), [AGENTS.md:5-9](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L5-L9)

## System Architecture

The project is structured as a collection of Rust crates and Python helper scripts, focusing on three primary domains: Manifest Management, Artifact Registry, and Neuromorphic Validation.

### Core Components

| Component | Responsibility | Primary Files |
|-----------|----------------|---------------|
| **Manifest System** | Defines and validates the structure of model quantization metadata. | `schemas/model_manifest.schema.json`, `crates/magere-cli/src/manifest.rs` |
| **CLI & Registry** | Provides tools for registering models, validating manifests, and verifying checksums. | `crates/magere-cli/src/main.rs`, `crates/magere-cli/src/registry.rs` |
| **Corinth Core** | CPU-only SNN validation pipeline, including the Spike-to-expert Projector. | `crates/magere-corinth-core/src/projector.rs`, `crates/magere-corinth-core/src/types.rs` |
| **Quantization Scripts** | Python helpers for specific quantization methods like AWQ. | `scripts/quant_awq.py`, `scripts/inspect_safetensors.py` |

Sources: [README.md:10-16](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L10-L16), [AGENTS.md:11-17](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L11-L17), [crates/magere-cli/src/main.rs:16-52](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs#L16-L52)

### High-Level Data Flow

The following diagram illustrates the flow from a source model artifact to a validated, quantized manifest entry:

```mermaid
flowchart TD
    A[Source Artifacts: Safetensors/GGUF] --> B[Inspection Scripts]
    B --> C[Manifest Generation]
    C --> D[magere-cli Validate]
    D --> E[magere-cli Register]
    E --> F[(Artifact Registry)]
    F --> G[SAAQ Experimentation]
    G --> H[magere-corinth-core Validation]
```
*The diagram shows the lifecycle of model metadata from initial artifact inspection to experiment validation.*

Sources: [README.md:20-22](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L20-L22), [crates/magere-cli/src/main.rs:88-121](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs#L88-L121), [scripts/quant_awq.py:100-146](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/quant_awq.py#L100-L146)

## Manifest & Registry System

The manifest system is the central source of truth for all models in the lab. It defines complete metadata, source and generated artifacts, and quantization parameters.

### Manifest Structure
The `Manifest` struct in Rust mirrors the JSON schema, containing several key sections:
- **Metadata**: Versioning and identification (e.g., `schema_version`, `manifest_id`).
- **Model Info**: Identity and architecture (e.g., `family`, `parameter_count`, `moe_layout`).
- **Artifacts**: Details for both `source_artifact` and `generated_artifact` (paths, formats, checksums).
- **Quantization**: Parameters used (e.g., `method`, `bits`, `group_size`).
- **SAAQ Experiment**: Metrics for expert utilization and routing entropy.

Sources: [crates/magere-cli/src/manifest.rs:5-30](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L5-L30), [schemas/model_manifest.schema.json:10-250](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L10-L250)

### Validation Logic
The `magere-cli` enforces strict validation rules to ensure data integrity:
- `schema_version` must be at least 1.
- `created_at` must be a valid RFC3339 timestamp.
- If the architecture is `moe`, a `moe_layout` is required.
- Source formats must be one of: `safetensors`, `gguf`, `hf_repo`, or `local_dir`.

Sources: [crates/magere-cli/src/manifest.rs:166-220](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L166-L220)

## Neuromorphic Validation (magere-corinth-core)

The `magere-corinth-core` crate provides the CPU-only components needed for SAAQ validation. The central piece of this module is the `Projector`.

### The Projector
The `Projector` acts as the bridge between SNN spike activity and the LLM Router. It compresses high-dimensional spike activity into a dense embedding vector.

```mermaid
flowchart TD
    subgraph Input_Activity
        A[Spike Train]
        B[Membrane Potentials]
        C[Izhikevich Potentials]
    end
    
    Input_Activity --> D[Feature Vector Construction]
    D --> E{Projection Mode}
    
    E -->|RateSum| F[Dense Linear Project]
    E -->|TemporalHistogram| F
    E -->|MembraneSnapshot| F
    E -->|SpikingTernary| G[GIF Membrane Integration]
    
    F --> H[Dense Embedding]
    G --> I[Sparse Ternary Spikes]
```
*This diagram represents how the Projector transforms raw SNN signals into embeddings suitable for MoE routing.*

Sources: [crates/magere-corinth-core/src/projector.rs:1-40](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L1-L40), [crates/magere-corinth-core/src/projector.rs:107-130](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L107-L130)

### Projection Modes
The projector supports multiple strategies for feature aggregation:
- **RateSum**: Per-neuron spike-count converted via linear projection.
- **TemporalHistogram**: Spikes binned over time, useful for timing-sensitive tasks.
- **MembraneSnapshot**: Uses post-step membrane potentials for smooth gradient flow.
- **SpikingTernary**: Uses Generalized Integrate-and-Fire (GIF) membrane integration to produce sparse ternary spikes (-1, 0, 1).

Sources: [crates/magere-corinth-core/src/projector.rs:11-20](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L11-L20), [crates/magere-corinth-core/src/types.rs:125-131](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs#L125-L131)

## Quantization Orchestration

Python scripts are used to orchestrate quantization runs and generate manifest snippets. Specifically, the `AWQOrchestrator` handles the planning and status tracking of AWQ (Activation-aware Weight Quantization) experiments.

### Quantization Parameters
The system tracks several key quantization parameters defined in the manifest and managed by the scripts:
- **Method**: The algorithm used (e.g., `awq`, `gguf`, `ternary`).
- **Bits**: The bit width of the quantized weights (1, 2, 4, 8, etc.).
- **Group Size**: Used for channel-wise quantization.
- **Calibration Dataset**: The dataset used for activation statistics.

Sources: [schemas/model_manifest.schema.json:200-230](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L200-L230), [scripts/quant_awq.py:100-146](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/quant_awq.py#L100-L146)

## Summary

`magere-brug` provides a structured environment for SAAQ experimentation. By combining a robust Rust-based manifest and registry system with a specialized neuromorphic validation pipeline (`magere-corinth-core`), the project enables precise tracking and validation of quantization impacts on MoE model routing. While it avoids general training logic, it offers the specialized tools necessary for high-fidelity neuromorphic-ANN fusion research.

Sources: [README.md:25-35](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L25-L35), [AGENTS.md:25-35](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L25-L35)

### SAAQ Lab Scope and Boundaries

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md)
- [README.md](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json)
- [crates/magere-corinth-core/src/latent.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/latent.rs)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs)
- [crates/magere-corinth-core/src/types.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs)
- [crates/magere-corinth-core/src/projector.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs)

</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `fe27f0e` (main @ 0.1.0)*
