<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# Grok Checkpoint Selection Rules

The Grok Checkpoint Selection Rules define how specific tensors and layers within Grok-family models (such as Grok-1) are identified for Spiking Adaptive Activity Quantization (SAAQ) or preserved in higher precision. These rules are implemented as part of the `magere-grok-process` engine, which reimplements logic from `grok-ozempic` to convert heavyweight checkpoints into a spiking-friendly GOZ1 packed format.

Sources: [crates/magere-grok-process/src/lib.rs:5-10](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/lib.rs#L5-L10), [AGENTS.md:14-14](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/AGENTS.md#L14)

## Manifest-Driven Selection

The selection process is governed by a `DissectManifest` (specifically following the `xai-dissect-v1` convention). This manifest categorizes model parameters into distinct precision tiers to ensure numerical stability while maximizing the benefits of ternary SNN encoding.

### Precision Tier Categorization
Tensors are sorted into three primary categories based on the manifest rules:
*   **Preserve List:** Tensors that must not be ternarized, typically due to being "routing-critical."
*   **FP16 List:** Tensors held in 16-bit floating point for numerical stability (e.g., normalization layers).
*   **Ternary Candidates:** Tensors eligible for conversion to ternary SNN weights, identified by block and slot.

Sources: [crates/magere-grok-process/src/manifest.rs:10-21](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L10-L21), [crates/magere-grok-process/src/manifest.rs:114-125](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L114-L125)

### Selection Logic Flow
The following diagram illustrates how the `magere-grok-process` pipeline uses selection rules to determine tensor treatment during quantization.

```mermaid
flowchart TD
    A[Grok Checkpoint] --> B{Load Manifest}
    B --> C[Identify Tensors]
    C --> D{Check Lists}
    D -- Match Preserve --> E[Keep Original]
    D -- Match FP16 --> F[Cast to FP16]
    D -- Match Ternary --> G[Ternary SNN Encoding]
    E --> H[Packed GOZ1 Artifact]
    F --> H
    G --> H
```
The selection logic determines whether a tensor remains in its original format, is converted to FP16, or is encoded as a ternary SNN weight.
Sources: [crates/magere-grok-process/src/lib.rs:7-10](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/lib.rs#L7-L10), [crates/magere-grok-process/src/manifest.rs:12-21](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L12-L21)

## Model Architecture Metadata

Selection rules are constrained by the physical layout of the Grok model as defined in the manifest. The `ManifestModel` structure provides the necessary dimensions to validate selection targets.

| Field | Type | Description |
| :--- | :--- | :--- |
| `family` | String | Model family (e.g., "grok") |
| `num_experts` | usize | Number of experts in the MoE layout |
| `num_layers` | usize | Total number of transformer layers |
| `num_blocks` | usize | Number of processing blocks |
| `hidden_dim` | usize | Hidden dimension size (e.g., 6144 for Grok-1) |

Sources: [crates/magere-grok-process/src/manifest.rs:25-34](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L25-L34), [manifests/examples/grok-1-future-plan.json:11-20](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/manifests/examples/grok-1-future-plan.json#L11-L20)

## Implementation of Selection Rules

The selection is implemented through specific data structures that pair tensor names with their intended treatment and the rationale behind that choice.

### Preserve and FP16 Entries
These entries explicitly blacklist tensors from the ternarization process.
```rust
pub struct PreserveEntry {
    pub name: String,
    pub reason: String,
}

pub struct Fp16Entry {
    pub name: String,
    pub reason: String,
}
```
Sources: [crates/magere-grok-process/src/manifest.rs:51-60](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L51-L60)

### Ternary Candidate Identification
Candidates for ternary conversion are identified by name and optionally by their structural location within the model's blocks and slots.
Sources: [crates/magere-grok-process/src/manifest.rs:63-68](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L63-L68)

## System Integration

The selection rules are integrated into the broader `magere-brug` ecosystem via the model manifest schema. This schema supports MoE (Mixture of Experts) layouts common in Grok models, including specific routing strategies like "expert_choice" or "top-k".

```mermaid
classDiagram
    class DissectManifest {
        +u32 schema_version
        +ManifestModel model
        +ManifestDefaults defaults
        +Vec~PreserveEntry~ preserve
        +Vec~Fp16Entry~ fp16
        +Vec~TernaryCandidate~ ternary_candidates
    }
    class ManifestDefaults {
        +String router_precision
        +String norm_precision
        +String expert_precision
    }
    class MoELayout {
        +u32 expert_count
        +f32 capacity_factor
        +String routing_strategy
    }
    DissectManifest *-- ManifestDefaults
    DissectManifest *-- PreserveEntry
    MoELayout --o ManifestModel : architecture="moe"
```
The class diagram shows the relationship between manifest components and the MoE layout requirements for Grok models.
Sources: [crates/magere-grok-process/src/manifest.rs:12-21](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L12-L21), [crates/magere-cli/src/manifest.rs:43-47](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/manifest.rs#L43-L47), [schemas/model_manifest.schema.json:344-358](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/schemas/model_manifest.schema.json#L344-L358)

## Summary

Grok Checkpoint Selection Rules provide a deterministic framework for identifying tensors for quantization. By utilizing a three-tier precision system (Preserve, FP16, and Ternary), the system ensures that critical components like routers remain high-precision while bulk weights are converted into ternary spiking formats for neuromorphic acceleration. This process is validated against a schema-versioned manifest to ensure consistency across different model versions and experiments.

Sources: [crates/magere-grok-process/src/lib.rs:5-12](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/lib.rs#L5-L12), [crates/magere-grok-process/src/manifest.rs:12-21](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L12-L21)


## Data Management/Flow

### CLI Artifact Registry

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/magere-cli/src/main.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/main.rs)
- [crates/magere-cli/src/registry.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/registry.rs)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/manifest.rs)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/schemas/model_manifest.schema.json)
- [AGENTS.md](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/AGENTS.md)
- [README.md](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/README.md)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `9c899f9` (main @ 0.1.0)*
