<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# Docker Infrastructure

The Docker infrastructure within `magere-brug` serves as the deployment and packaging layer for the **Spiking Adaptive Activity Quantization (SAAQ) lab**. Its primary purpose is to provide a consistent environment for the artifact registry, manifest system, and CPU-only SNN validation components. By containerizing these services, the project ensures that quantization experiments—specifically for Mixture-of-Experts (MoE) and Spiking Neural Network (SNN) models—remain reproducible across different hardware targets, ranging from local CPU validation to handoffs for neuromorphic inference.

This infrastructure encapsulates the logic for managing model metadata, tracking SAAQ experiment recipes, and providing calibration configurations. While the lab itself focuses on CPU-based validation via `magere-corinth-core`, the Docker setup is designed to interface with broader neuromorphic inference pipelines, such as `myelin-accelerator` and the `agoge-forger` training framework.

Sources: [AGENTS.md:3-10](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/AGENTS.md#L3-L10), [README.md:3-10](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/README.md#L3-L10)

## Service Architecture and Lifecycle

The infrastructure is built to support the lifecycle of a model quantization experiment, starting from source artifact registration to the generation of specialized kernels for neuromorphic hardware. The environment orchestrates the interaction between the Rust-based CLI tools and the Python-based quantization orchestration scripts.

### Component Relationship
The following diagram illustrates how the Docker-based infrastructure facilitates the flow from raw model checkpoints to validated SAAQ artifacts.

```mermaid
flowchart TD
    Registry[Artifact Registry] --> CLI[magere-cli]
    CLI --> Validate[Manifest Validation]
    CLI --> Register[Model Registration]
    
    subgraph "Quantization Pipeline"
        GOZ1[GOZ1 Pack (magere-grok-process)]
        SAAQ[SAAQ Runner (magere run-saaq)]
        Corinth[magere-corinth-core]
    end
    
    Register --> GOZ1
    GOZ1 --> SAAQ
    SAAQ --> Corinth
    Corinth --> Artifacts[Generated Artifacts]
    
    Artifacts --> Benchmark[Benchmark Linkage]
```
The infrastructure manages the transitions between "planned", "running", and "success/failed" states for artifacts.
Sources: [schemas/model_manifest.schema.json:173-180](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/schemas/model_manifest.schema.json#L173-L180), [crates/magere-cli/src/manifest.rs:250-285](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/manifest.rs#L250-L285)

## Manifest and Metadata Management

A critical role of the infrastructure is enforcing the `Model Quantization Manifest` schema. This ensures that every containerized experiment has a verifiable record of its architecture, parameter counts, and quantization method.

### Supported Model Families and Architectures
The infrastructure supports both `dense` and `moe` (Mixture-of-Experts) architectures. The manifest system specifically tracks MoE layouts, including expert counts and routing strategies.

| Model Family | Slugs / Identifiers | Architecture Support |
| :--- | :--- | :--- |
| **Olmoe** | `olmoe` | MoE |
| **Gemma** | `gemma` | Dense / MoE |
| **Llama** | `llama`, `llama_moe` | Dense / MoE |
| **Grok** | `grok` | MoE |
| **Deepseek** | `deepseek` | MoE |
| **Zaya** | `zaya` | Dense |

Sources: [schemas/model_manifest.schema.json:54-94](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/schemas/model_manifest.schema.json#L54-L94), [crates/magere-corinth-core/src/types.rs:12-45](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/types.rs#L12-L45)

### Validation Logic
The Rust-based `magere-cli` (inside the container) performs strict validation on manifests before they are registered in the registry.

```mermaid
sequenceDiagram
    participant User
    participant CLI as magere-cli
    participant FS as File System
    
    User->>CLI: magere validate <manifest.json>
    CLI->>FS: Read manifest
    CLI->>CLI: Check schema_version (>=1)
    CLI->>CLI: Verify RFC3339 timestamps
    CLI->>CLI: Validate architecture (dense/moe)
    alt is MoE
        CLI->>CLI: Ensure moe_layout exists
    end
    CLI-->>User: Validation Success/Error
```
Sources: [crates/magere-cli/src/manifest.rs:149-180](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/manifest.rs#L149-L180), [crates/magere-cli/src/main.rs:88-98](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/main.rs#L88-L98)

## Execution Targets and Compatibility

The Docker environment is configured to handle different execution targets, distinguishing between local CPU-only validation and cloud-hosted model stubs.

### Local vs. Cloud Targets
Models are classified into two primary targets to determine how the infrastructure should handle their execution:
*   **Local:** Executed within the `magere-brug` environment using `magere-corinth-core`.
*   **Cloud:** Delegate execution to external providers (e.g., `openai-compat` stubs). The infrastructure records these candidates but requires environment variables (e.g., `OPENAI_API_KEY`) for activation.

Sources: [crates/magere-corinth-core/src/types.rs:188-196](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/types.rs#L188-L196), [configs/models/cloud/openai-compat.json:7-25](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/configs/models/cloud/openai-compat.json#L7-L25)

### Backend Support Matrix
The infrastructure tracks compatibility across multiple quantization and inference backends:
*   **safetensors:** The primary source format for dense and MoE weights.
*   **gguf:** Used for local routing targets and SAAQ experiments.
*   **ternary/goz1:** Pack formats tracked for generated artifacts (AWQ/GPTQ removed).
*   **myelin_accelerator:** The target for SAAQ, ternary, and binary kernel types.

Sources: [schemas/model_manifest.schema.json:200-260](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/schemas/model_manifest.schema.json#L200-L260), [crates/magere-corinth-core/src/types.rs:72-82](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/types.rs#L72-L82)

## SAAQ Validation Pipeline

The infrastructure hosts `magere-corinth-core`, which provides the telemetry-oriented abstraction for SAAQ validation. It captures hardware metrics (GPU temperature, power) to seed deterministic spike patterns for SNN simulations.

### Telemetry and Experiment Tracking
Experiments are defined by their `saaq_version` and `telemetry_source`. The system tracks metrics such as:
*   **Expert Utilization:** The percentage of MoE experts used during inference.
*   **Entropy Score:** The routing diversity of the model.
*   **Load Balance Score:** How evenly tasks are distributed across experts.

Sources: [schemas/model_manifest.schema.json:398-412](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/schemas/model_manifest.schema.json#L398-L412), [crates/magere-corinth-core/src/types.rs:56-65](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/types.rs#L56-L65)

## Conclusion

The `magere-brug` Docker infrastructure provides a standardized lab environment for quantization experiments. By strictly enforcing manifest schemas and providing a bridge between local CPU validation and downstream neuromorphic acceleration, it serves as the foundational registry for SAAQ research. Its design emphasizes reproducibility, enabling developers to track the complete lineage of an artifact from a high-precision source to a hardware-specific quantized model.


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `9c899f9` (main @ 0.1.0)*
