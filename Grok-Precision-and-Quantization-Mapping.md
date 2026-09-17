<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# Grok Precision and Quantization Mapping

Grok Precision and Quantization Mapping is a core component of the `magere-grok-process` engine, responsible for converting heavyweight Grok checkpoints into optimized, spiking-friendly formats. The system utilizes a three-pass out-of-core pipeline—manifest, header, and data—to transform model weights into a packed format (GOZ1) that supports ternary Spiking Neural Network (SNN) encoding and FP16 passthrough.

The mapping logic is driven by the `xai-dissect` schema v1, which defines how specific tensors are handled during the quantization process. This includes maintaining high-precision tiers for critical components like routers and normalization layers while mapping expert weights to ternary SNN candidates to maximize efficiency in neuromorphic inference environments like the Myelin Accelerator.

Sources: [crates/magere-grok-process/src/lib.rs:5-10](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/lib.rs#L5-L10), [crates/magere-grok-process/src/manifest.rs:4-7](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L4-L7), [manifests/examples/grok-1-future-plan.json:52-60](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/manifests/examples/grok-1-future-plan.json#L52-L60)

## Quantization Architecture and Data Flow

The quantization process follows a structured pipeline where model metadata and tensor-specific instructions determine the final precision of each weight. The `magere-grok-process` crate implements this as a conversion from standard checkpoint formats to a packed representation.

### Data Flow Overview

```mermaid
flowchart TD
    A[Grok Checkpoint] --> B[xai-dissect Manifest]
    B --> C{Selection Logic}
    C -->|Preserve| D[Original Precision]
    C -->|FP16 Entry| E[FP16 Passthrough]
    C -->|Ternary Candidate| F[Ternary SNN Encoding]
    D & E & F --> G[GOZ1 Packed Format]
    G --> H[Myelin Accelerator]
```
The diagram shows the transformation of weights from a Grok checkpoint into the GOZ1 format based on manifest instructions.
Sources: [crates/magere-grok-process/src/lib.rs:7-10](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/lib.rs#L7-L10), [crates/magere-grok-process/src/manifest.rs:10-19](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L10-L19)

## Manifest Configuration and Precision Tiers

The precision mapping is governed by the `DissectManifest` structure. This manifest categorizes model components into specific tiers to balance performance and numerical stability.

### Default Precision Tiers
The manifest defines global defaults for different parts of the Grok architecture:

| Component | Default Action | Reason |
| :--- | :--- | :--- |
| **Router** | `preserve` | Routing-critical; requires full precision for expert selection accuracy. |
| **Normalization** | `fp16` | Numerical stability; standard normalization is sensitive to low bit-widths. |
| **Experts** | `ternary_snn` | Efficiency; majority of parameters are mapped to sparse ternary events. |

Sources: [crates/magere-grok-process/src/manifest.rs:43-47](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L43-L47), [crates/magere-grok-process/src/manifest.rs:114-118](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L114-L118)

### Precision Selection Data Structures
The engine uses specific structures to determine if a tensor should be processed or bypassed:
*   `PreserveEntry`: Tensors that must not be ternarized due to criticality (e.g., `router`).
*   `Fp16Entry`: Tensors designated for FP16 passthrough to maintain stability (e.g., `norm`).
*   `TernaryCandidate`: Tensors identified by block and slot as candidates for 2-bit ternary encoding.

Sources: [crates/magere-grok-process/src/manifest.rs:50-70](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L50-L70)

## Quantization Methods and Metadata

The system supports multiple quantization methods beyond ternary encoding, managed through the core `Manifest` schema used by `magere-cli`.

### Supported Quantization Parameters
The quantization mapping is tracked via the `Quantization` and `GeneratedArtifact` objects within the registry:

```json
"quantization": {
  "method": "ternary",
  "bits": 2,
  "calibration_dataset": "reasoning-1m",
  "calibration_config_path": "/configs/quantization/ternary_grok1_reasoning.json"
}
```
Sources: [manifests/examples/grok-1-future-plan.json:42-47](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/manifests/examples/grok-1-future-plan.json#L42-L47), [crates/magere-cli/src/manifest.rs:102-111](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/manifest.rs#L102-L111)

### Backend Compatibility Matrix
Mapping also considers the target hardware or software backend. For Grok-class models, compatibility is primarily focused on neuromorphic kernels.

```mermaid
classDiagram
    class BackendStatus {
        +Boolean supported
        +String status
        +List~String~ kernel_types
    }
    class MyelinAccelerator {
        +status: planned
        +kernel_types: ["ternary", "binary", "saaq"]
    }
    BackendStatus <|-- MyelinAccelerator
```
The relationship between backend support and the specific kernel types required for Grok quantization.
Sources: [crates/magere-cli/src/manifest.rs:145-150](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/manifest.rs#L145-L150), [manifests/examples/grok-1-future-plan.json:52-60](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/manifests/examples/grok-1-future-plan.json#L52-L60)

## Implementation Details: Manifest Validation

The `magere-grok-process` crate enforces strict versioning and naming conventions to ensure the quantization mapping matches the expected Grok checkpoint structure.

```rust
// crates/magere-grok-process/src/manifest.rs:73-89
pub fn parse_manifest_bytes(bytes: &[u8]) -> Result<DissectManifest> {
    let manifest: DissectManifest =
        serde_json::from_slice(bytes).map_err(|e| GrokProcessError::ManifestParse {
            path: "<bytes>".into(),
            source: e,
        })?;

    if manifest.schema_version != MANIFEST_SCHEMA_VERSION {
        return Err(GrokProcessError::ManifestSchemaVersion {
            got: manifest.schema_version,
            expected: MANIFEST_SCHEMA_VERSION,
        });
    }

    if manifest.name_convention != MANIFEST_NAME_CONVENTION_V1 {
        return Err(GrokProcessError::ManifestNameConventionMismatch {
            got: manifest.name_convention.clone(),
            expected: MANIFEST_NAME_CONVENTION_V1.into(),
        });
    }

    Ok(manifest)
}
```
Sources: [crates/magere-grok-process/src/manifest.rs:73-89](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L73-L89)

## Summary
Grok Precision and Quantization Mapping serves as the blueprint for transforming massive Grok-1 checkpoints into efficient formats. By utilizing a manifest-driven approach, it ensures that critical routing and normalization weights remain at high precision while aggressively quantizing MoE experts to 2-bit ternary formats. This hybrid mapping is essential for the Spiking Adaptive Activity Quantization (SAAQ) experiments conducted within the `magere-brug` lab.

Sources: [crates/magere-grok-process/src/lib.rs:5-10](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/lib.rs#L5-L10), [AGENTS.md:5-10](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/AGENTS.md#L5-L10)

### Grok Stream Handlers and Weight Packing

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/magere-grok-process/src/lib.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/lib.rs)
- [crates/magere-grok-process/src/manifest.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs)
- [crates/magere-grok-process/Cargo.toml](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/Cargo.toml)
- [AGENTS.md](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/AGENTS.md)
- [manifests/examples/grok-1-future-plan.json](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/manifests/examples/grok-1-future-plan.json)
- [README.md](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/README.md)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `9c899f9` (main @ 0.1.0)*
