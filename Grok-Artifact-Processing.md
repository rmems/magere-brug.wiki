<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# Grok Artifact Processing

Grok Artifact Processing is a specialized quantization pipeline within the `magere-brug` laboratory environment designed to transform heavyweight Grok-1 checkpoints into optimized formats. This process leverages logic reimplemented from `grok-ozempic` to convert source artifacts into spiking-friendly formats, specifically using ternary Spiking Neural Network (SNN) encoding and FP16 passthrough for critical components.

The system acts as a bridge between static analysis (via `xai-dissect`) and neuromorphic inference, utilizing a three-pass out-of-core pipeline: manifest parsing, header generation, and data transformation. It tracks experiments through a rigorous manifest system, ensuring compatibility with the `myelin-accelerator` for ternary, binary, and SAAQ (Spiking Adaptive Activity Quantization) kernels.

Sources: [crates/magere-grok-process/src/lib.rs:3-10](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/lib.rs#L3-L10), [AGENTS.md:7-13](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/AGENTS.md#L7-L13), [manifests/examples/grok-1-future-plan.json:44-53](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/manifests/examples/grok-1-future-plan.json#L44-L53)

## Processing Pipeline Architecture

The processing logic is structured as an out-of-core pipeline to handle the massive memory requirements of Grok-family models (e.g., Grok-1's 314B parameters). The engine follows a strict sequence to ensure data integrity and precision preservation for critical model components like routers and norms.

### The Three-Pass Pipeline
1.  **Manifest Pass**: The system ingests an `xai-dissect` compatible manifest that defines model topology (layers, experts, dimensions) and identifies specific tensors for quantization or preservation.
2.  **Header Pass**: Generates the metadata for the target GOZ1 packed format, mapping out the memory layout for the transformed weights.
3.  **Data Pass**: Performs the actual weight transformation, converting weight matrices into ternary formats while maintaining FP16 for stability-critical tensors.

Sources: [crates/magere-grok-process/src/lib.rs:7-10](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/lib.rs#L7-L10), [crates/magere-grok-process/src/manifest.rs:9-20](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L9-L20)

### Data Flow Diagram

The following diagram illustrates the flow from source checkpoint analysis to the final generated artifact.

```mermaid
flowchart TD
    A[Grok-1 Checkpoint] -->|Static Analysis| B(xai-dissect)
    B -->|Generates| C[DissectManifest JSON]
    C -->|Input| D[magere-grok-process]
    subgraph Engine [Quantization Engine]
        D --> E[Manifest Parser]
        E --> F[Header Generator]
        F --> G[Data Transformer]
    end
    G -->|Outputs| H[GOZ1 Packed Artifact]
    H -->|Registry| I[Artifact Registry]
```
The diagram shows the transition from raw checkpoints to the final registry-tracked SNN-optimized artifacts.
Sources: [crates/magere-grok-process/src/lib.rs:7-10](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/lib.rs#L7-L10), [crates/magere-cli/src/main.rs:93-125](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/main.rs#L93-L125)

## Manifest Schema and Structure

Grok processing relies on two primary manifest definitions: the general `magere-brug` registry manifest and the specific `DissectManifest` used for technical weight selection.

### DissectManifest (Grok-Specific)
The `DissectManifest` (Version 1, Convention "xai-dissect-v1") defines how internal weights are treated during processing. It categorizes tensors into three tiers:
*   **Preserve**: Tensors that must remain in original precision (e.g., routing-critical tensors).
*   **FP16**: Tensors kept at 16-bit floating point for numerical stability (e.g., normalization layers).
*   **Ternary Candidates**: Weight matrices eligible for conversion to ternary SNN weights.

Sources: [crates/magere-grok-process/src/manifest.rs:9-20](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L9-L20), [crates/magere-grok-process/src/manifest.rs:44-58](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L44-L58)

### Registry Manifest (General)
The general manifest tracks the lifecycle of the Grok artifact, including its quantization status and backend compatibility.

| Field | Type | Description |
| :--- | :--- | :--- |
| `slug` | String | Stable identifier (e.g., `grok_1_future`). |
| `moe_layout` | Object | Defines `expert_count` and `routing_strategy` (e.g., `expert_choice`). |
| `generated_artifact` | Object | Tracks `format` (e.g., `ternary`) and `status` (e.g., `planned`). |
| `quantization` | Object | Defines `method` (e.g., `ternary`), `bits`, and `calibration_dataset`. |

Sources: [schemas/model_manifest.schema.json:65-120](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/schemas/model_manifest.schema.json#L65-L120), [manifests/examples/grok-1-future-plan.json:8-43](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/manifests/examples/grok-1-future-plan.json#L8-L43)

## Model Specifications

Processing logic is specifically tuned for the Grok-1 architecture, characterized by its Mixture-of-Experts (MoE) design and large scale.

### Grok-1 Architecture Metadata
*   **Total Parameters**: 314,000,000,000
*   **Architecture**: Mixture-of-Experts (MoE)
*   **Hidden Dimension**: 6,144
*   **Experts**: 8 per block (256 total experts in future planning)
*   **Layers**: 64
*   **Vocab Size**: 131,072

Sources: [crates/magere-grok-process/src/manifest.rs:136-146](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L136-L146), [manifests/examples/grok-1-future-plan.json:14-25](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/manifests/examples/grok-1-future-plan.json#L14-L25)

### Precision Tiers Configuration
The quantization engine uses default precision assignments unless overridden by the manifest:
```json
{
  "defaults": {
    "router_precision": "preserve",
    "norm_precision": "fp16",
    "expert_precision": "ternary_snn"
  }
}
```
Sources: [crates/magere-grok-process/src/manifest.rs:149-153](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L149-L153)

## Artifact Registration and Validation

The `magere-cli` tool manages the registration of processed Grok artifacts into the laboratory registry. It provides commands for validation, inspection, and checksum verification to ensure artifact integrity.

### CLI Command Operations
*   **Validate**: Checks manifests against the JSON schema, ensuring `schema_version` is ≥ 1 and required fields (slug, architecture, formats) are present.
*   **Register**: Adds model metadata to `registry.json`.
*   **Verify**: Performs SHA256/MD5 checksum verification of the generated weight files.

Sources: [crates/magere-cli/src/main.rs:25-54](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/main.rs#L25-L54), [crates/magere-cli/src/manifest.rs:189-232](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/manifest.rs#L189-L232)

```mermaid
sequenceDiagram
    participant User as Developer
    participant CLI as magere-cli
    participant Reg as registry.json
    User->>CLI: magere register grok-manifest.json
    CLI->>CLI: validate(manifest)
    alt is valid
        CLI->>Reg: register(model_slug)
        Reg-->>CLI: Success
        CLI-->>User: Registered model 'Grok-1'
    else is invalid
        CLI-->>User: Error: Missing required field
    end
```
Sequence of registering a processed artifact into the laboratory registry.
Sources: [crates/magere-cli/src/main.rs:93-125](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/main.rs#L93-L125)

## Backend Compatibility

Processed Grok artifacts target specialized backends, primarily the `myelin_accelerator` for neuromorphic inference.

*   **Supported Kernels**: Ternary, Binary, SAAQ.
*   **Status**: Often marked as `planned` or `testing` in experiment manifests.
*   **Exclusions**: Standard backends like `gguf` are often marked as `not_applicable` for ternary SNN Grok artifacts due to the specific neuromorphic requirements. (AWQ/GPTQ were removed from the repo entirely.)

Sources: [manifests/examples/grok-1-future-plan.json:44-65](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/manifests/examples/grok-1-future-plan.json#L44-L65), [schemas/model_manifest.schema.json:285-320](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/schemas/model_manifest.schema.json#L285-L320)

## Conclusion
Grok Artifact Processing in `magere-brug` provides the specialized infrastructure required to transition the Grok-1 model into an SNN-compatible format. By utilizing a three-pass pipeline and a precision-aware manifest system, the project enables high-fidelity quantization experiments while ensuring the stability of critical model components during neuromorphic execution.

### Grok Precision and Quantization Mapping

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/magere-grok-process/src/lib.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/lib.rs)
- [crates/magere-grok-process/src/manifest.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs)
- [manifests/examples/grok-1-future-plan.json](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/manifests/examples/grok-1-future-plan.json)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/schemas/model_manifest.schema.json)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/manifest.rs)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `9c899f9` (main @ 0.1.0)*
