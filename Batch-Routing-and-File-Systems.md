<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# Batch Routing and File Systems

The Batch Routing and File System components in `magere-brug` provide a structured framework for managing model artifacts and their associated metadata across different storage backends and execution environments. This system acts as an artifact registry for Spiking Adaptive Activity Quantization (SAAQ) experiments, allowing developers to define, track, and validate model quantization workflows.

The system is designed to handle various file formats, including GGUF and Safetensors, and supports both local filesystem paths and cloud-based provider stubs. By utilizing a rigorous manifest schema, the system ensures consistency between source artifacts and generated quantized versions, facilitating repeatable experiments in the SAAQ lab.
Sources: [AGENTS.md:7-11](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L7-L11), [README.md:10-15](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L10-L15), [schemas/model_manifest.schema.json:1-6](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L1-L6)

## Architecture and Data Flow

The architecture revolves around a centralized manifest system that defines the lifecycle of a model from source artifact to generated quantization. Batch configuration files act as high-level routing targets that group multiple models for specific experiment runs.

### Model Manifest Lifecycle
The following diagram illustrates how a model is defined and processed through the manifest system:

```mermaid
flowchart TD
    A[Source Artifact] --> B{Manifest Registry}
    B --> C[Validation CLI]
    C --> D[Quantization Planning]
    D --> E[Generated Artifact]
    E --> F[Backend Compatibility Check]
    
    subgraph Storage_Layer
        G[Local Filesystem]
        H[HF Repositories]
        I[Cloud API Stubs]
    end
    
    A --- Storage_Layer
    E --- Storage_Layer
```
The manifest tracks the transition from a `source_artifact` to a `generated_artifact` while maintaining metadata regarding the quantization method and backend status.
Sources: [schemas/model_manifest.schema.json:133-176](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L133-L176), [crates/magere-cli/src/manifest.rs:13-25](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L13-L25), [crates/magere-cli/src/main.rs:88-112](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs#L88-L112)

## Batch Configuration and Routing

Batch files (e.g., `batch-a-gguf-routing.json`) provide a way to organize models into logical groups for processing. These files map model slugs to specific filesystem paths and link them to more detailed manifest records via `manifest_ref`.

### Batch Structure Comparison
Models can be routed based on their storage format and intended use:

| Feature | GGUF Routing (Batch A) | Cloud Provider Stubs |
| :--- | :--- | :--- |
| **Primary Format** | `gguf` | `openai-compat` |
| **Path Definition** | Absolute local paths | API Base URLs |
| **Status Types** | `active`, `planned` | `planned`, `stub` |
| **Identification** | Slug and Manifest Reference | Slug and Model Name |

Sources: [configs/models/batch-a-gguf-routing.json:6-23](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/configs/models/batch-a-gguf-routing.json#L6-L23), [configs/models/cloud/openai-compat.json:2-20](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/configs/models/cloud/openai-compat.json#L2-L20)

## Artifact Registry and File Formats

The system supports a variety of file system abstractions to handle different model packaging standards. This is primarily managed through the `Artifact` and `ShardInfo` structures.

### Supported Source Formats
The `magere-cli` and the manifest schema enforce strict validation for the following source formats:
*   **safetensors**: High-performance tensor storage, often requiring shard information.
*   **gguf**: Unified format for LLM inference (e.g., llama.cpp).
*   **hf_repo**: Reference to a HuggingFace repository.
*   **local_dir**: A directory containing unstructured model files.

Sources: [schemas/model_manifest.schema.json:107-112](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L107-L112), [crates/magere-cli/src/manifest.rs:168-173](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L168-L173)

### Multi-file Artifacts (Sharding)
For large models stored in Safetensors format, the system tracks individual shards to ensure data integrity during quantization.

```rust
pub struct ShardInfo {
    pub shard_count: u32,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub shard_size_bytes: Option<u64>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub shard_paths: Option<Vec<String>>,
}
```
Sources: [crates/magere-cli/src/manifest.rs:103-108](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L103-L108), [manifests/examples/redpajama-incite-7b-chat.json:30-38](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/manifests/examples/redpajama-incite-7b-chat.json#L30-L38)

## Validation and Integrity

Integrity is maintained through a combination of schema validation and cryptographic checksums. The `magere` CLI provides commands to verify that local files match the metadata recorded in the manifest.

### Checksum Verification Process
```mermaid
sequenceDiagram
    participant CLI as magere CLI
    participant FS as Local Filesystem
    participant M as Manifest Metadata
    
    CLI->>M: Load manifest_id
    CLI->>FS: Read file at source_artifact.path
    FS-->>CLI: File Bytes
    CLI->>CLI: Calculate SHA256/MD5
    CLI->>M: Compare with source_artifact.checksum
    alt Match
        CLI-->>User: Verification Successful
    else Mismatch
        CLI-->>User: Checksum Mismatch Error
    end
```
Sources: [crates/magere-cli/src/main.rs:163-172](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs#L163-L172), [crates/magere-cli/src/manifest.rs:96-101](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L96-L101)

## Conclusion
The Batch Routing and File System in `magere-brug` provides the necessary abstractions to manage a diverse set of model artifacts. By combining high-level batch routing for experiment management with granular manifest-based tracking for individual files, the project ensures that SAAQ experiments are conducted on a reliable and verifiable data foundation. This structure supports local development through GGUF/Safetensors and future-proofs the system with cloud provider stubs.


## Developer Tools

### Artifact Shape Validation Tools

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [scripts/check\_artifact\_shape.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_artifact_shape.py)
- [scripts/check\_required\_fields.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_required_fields.py)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs)
- [scripts/validate_configs.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/validate_configs.py)
- [scripts/tests/test_manifest.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/tests/test_manifest.py)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `fe27f0e` (main @ 0.1.0)*
