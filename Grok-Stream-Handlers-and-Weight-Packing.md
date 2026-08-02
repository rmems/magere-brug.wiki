<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# Grok Stream Handlers and Weight Packing

The **Grok-1 quantization engine** is a specialized reimplementation of the `grok-ozempic` logic designed to process heavyweight Grok checkpoints. Its primary purpose is to convert source artifacts into a "spiking-friendly" **GOZ1 packed format**. This format utilizes ternary Spiking Neural Network (SNN) encoding while maintaining FP16 passthrough for critical components such as layer normalization and routing weights.

The system operates as an out-of-core pipeline, ensuring that massive model weights—which can reach upwards of 600GB for Grok-1—can be processed without exceeding system memory limits. This is achieved through a multi-pass architecture that transitions from high-level manifests to detailed weight packing and final data streaming.

Sources: [crates/magere-grok-process/src/lib.rs:4-9](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-grok-process/src/lib.rs#L4-L9), [AGENTS.md:7-13](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L7-L13), [manifests/examples/grok-1-future-plan.json:28-34](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/manifests/examples/grok-1-future-plan.json#L28-L34)

## Architecture and Data Flow

The quantization pipeline follows a three-pass out-of-core approach. This design allows the engine to handle parameters at scale, specifically targeting Grok's Mixture of Experts (MoE) architecture, which involves hundreds of billions of parameters.

### Quantization Pipeline Stages
1.  **Manifest Pass:** Parsing of the `DissectManifest` to identify model topology, including expert counts, hidden dimensions, and layer structures.
2.  **Header Pass:** Determining the precision requirements (Ternary vs. FP16) for each tensor based on the manifest's preservation and candidate lists.
3.  **Data Pass:** Execution of the `weight_pack` logic to stream weights, apply ternary encoding to candidates, and pack them into the GOZ1 format.

The following diagram illustrates the high-level data flow from a raw Grok-1 checkpoint to a quantized artifact compatible with the `myelin_accelerator` backend.

```mermaid
flowchart TD
    Source[Grok-1 Checkpoint /local_dir/] --> Manifest[DissectManifest xai-dissect-v1]
    Manifest --> Selection[Selection Logic: Ternary vs FP16]
    Selection --> Stream[Stream Handler: Out-of-Core Processing]
    Stream --> Pack[Weight Packing: GOZ1 Format]
    Pack --> Output[Generated Artifact: Ternary/SAAQ]
    
    subgraph Precision_Assignment
    P1[Preserve: Router/Norms]
    P2[Ternary: Expert Weights]
    end
    
    Selection --- Precision_Assignment
```
Sources: [crates/magere-grok-process/src/lib.rs:4-9](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-grok-process/src/lib.rs#L4-L9), [crates/magere-grok-process/src/manifest.rs:7-15](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-grok-process/src/manifest.rs#L7-L15), [manifests/examples/grok-1-future-plan.json:28-40](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/manifests/examples/grok-1-future-plan.json#L28-L40)

## Manifest Handling and Precision Selection

The engine utilizes the `DissectManifest` (based on `xai-dissect` schema v1) to drive the quantization process. This manifest explicitly defines which layers are candidates for ternary quantization and which must be preserved in high precision (FP16).

### Manifest Components
*   **Model Metadata:** Captures parameters such as `num_experts` (e.g., 256 for Grok-1) and `hidden_dim` (e.g., 6144).
*   **Precision Tiers:** Defines defaults for routers, normalization layers, and experts.
*   **Preserve/FP16 Lists:** Explicitly names tensors that must avoid ternary quantization for numerical stability or routing criticality.
*   **Ternary Candidates:** Lists weights eligible for 2-bit ternary SNN encoding.

| Component | Description | Relevance to Packing |
|:---|:---|:---|
| `num_experts` | Number of experts in MoE | Determines shard/slot count for weight packing |
| `router_precision` | Usually "preserve" or "fp16" | Critical for `weight_pack` passthrough logic |
| `ternary_candidates` | Layers targeted for SNN | Triggers the ternary encoder in the stream handler |

Sources: [crates/magere-grok-process/src/manifest.rs:17-64](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-grok-process/src/manifest.rs#L17-L64), [manifests/examples/grok-1-future-plan.json:16-22](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/manifests/examples/grok-1-future-plan.json#L16-L22)

## Weight Packing and GOZ1 Format

The `weight_pack` module is responsible for the bit-level organization of quantized weights. For Grok-1, the engine targets a "ternary" format suitable for the `myelin_accelerator` backend, which supports specialized SAAQ (Spiking Adaptive Activity Quantization) kernels.

### Spiking-Friendly Encoding
The encoding process converts standard floating-point weights into a ternary set `{-1, 0, 1}`. This is specifically optimized for Spiking Neural Networks where activity is sparse. Critical metadata, such as routing entropy and expert utilization, is tracked during this process to ensure the quantized model maintains performance.

```mermaid
sequenceDiagram
    participant S as Source Weights (FP16/BF16)
    participant E as Ternary Encoder
    participant P as Weight Packer
    participant O as GOZ1 Artifact

    S->>E: Stream weight block
    Note over E: Apply SAAQ v2.0 Rules
    E->>P: Ternary values (-1, 0, 1)
    P->>P: Bit-pack into 2-bit representation
    P->>O: Write to streaming buffer
```
Sources: [crates/magere-grok-process/src/lib.rs:7-12](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-grok-process/src/lib.rs#L7-L12), [manifests/examples/grok-1-future-plan.json:52-59](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/manifests/examples/grok-1-future-plan.json#L52-L59), [AGENTS.md:15-20](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L15-L20)

## Configuration and Defaults

The engine relies on `ManifestDefaults` to handle tensors not explicitly listed in specific lists. These defaults ensure consistent behavior across the 64 layers and 8 blocks typically found in Grok-family models.

### Default Precision Configuration
```rust
// crates/magere-grok-process/src/manifest.rs
pub struct ManifestDefaults {
    pub router_precision: String,  // e.g., "preserve"
    pub norm_precision: String,    // e.g., "fp16"
    pub expert_precision: String,  // e.g., "ternary_snn"
}
```
Sources: [crates/magere-grok-process/src/manifest.rs:43-47](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-grok-process/src/manifest.rs#L43-L47), [crates/magere-grok-process/src/manifest.rs:136-140](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-grok-process/src/manifest.rs#L136-L140)

## Conclusion

The Grok Stream Handlers and Weight Packing system provides the infrastructure necessary to transition Grok-1 from high-precision research checkpoints to efficient, neuromorphic-ready artifacts. By leveraging an out-of-core streaming architecture and strict manifest-driven precision selection, `magere-grok-process` enables SAAQ experiments on one of the largest open-weights MoE models currently available.

### Grok Checkpoint Selection Rules

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/magere-grok-process/src/lib.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-grok-process/src/lib.rs)
- [crates/magere-grok-process/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-grok-process/src/manifest.rs)
- [manifests/examples/grok-1-future-plan.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/manifests/examples/grok-1-future-plan.json)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json)
- [AGENTS.md](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `fe27f0e` (main @ 0.1.0)*
