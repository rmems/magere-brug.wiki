<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# Artifact Shape Validation Tools

The Artifact Shape Validation Tools within the `magere-brug` project provide a robust mechanism for ensuring the integrity and structural correctness of model quantization manifests and configuration files. These tools verify that model metadata, artifact references, and quantization parameters adhere to the defined schema, preventing downstream errors in the Spiking Adaptive Activity Quantization (SAAQ) lab pipeline.

The validation suite operates across both Python scripts and Rust-based CLI tools, covering various aspects such as mandatory field presence, data type consistency, and specific artifact attributes like checksums and sharding information. This ensures that every model registered in the system is properly described for experimental tracking and backend compatibility.

## Core Validation Components

The validation logic is distributed across specialized scripts and internal library functions to handle different stages of manifest processing.

### Structural Verification Logic
The primary Python validation scripts, `check_artifact_shape.py` and `check_required_fields.py`, focus on the internal structure of the `source_artifact` and `generated_artifact` objects. They ensure that paths, formats, and checksums follow strict patterns. For instance, checksums must be valid hex strings (SHA256 being 64 characters and MD5 being 32 characters).

Sources: [scripts/check_artifact_shape.py:17-64](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_artifact_shape.py#L17-L64), [scripts/check_required_fields.py:23-50](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_required_fields.py#L23-L50)

### Field and Type Enforcement
Validation rules enforce mandatory metadata and model identification fields. This includes checking that `schema_version` is at least 1, `created_at` follows RFC3339 or ISO 8601 timestamps, and model architectures are limited to known types like "dense" or "moe".

Sources: [schemas/model_manifest.schema.json:15-32](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L15-L32), [crates/magere-cli/src/manifest.rs:163-188](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L163-L188)

### Validation Workflow Diagram
The following diagram illustrates the flow of a manifest file through the various validation checks.

```mermaid
flowchart TD
    Start[Manifest JSON File] --> Parse[JSON Parse Check]
    Parse -- Success --> ReqFields[Check Required Fields]
    Parse -- Failure --> Error[Abort: Invalid JSON]
    
    ReqFields --> Metadata[Verify Metadata & Model Info]
    Metadata --> ArtShape[Verify Artifact Shape]
    
    ArtShape --> ShardCheck{Shard Info Present?}
    ShardCheck -- Yes --> ShardVal[Verify Shard Count & Paths]
    ShardCheck -- No --> ChecksumCheck
    ShardVal --> ChecksumCheck
    
    ChecksumCheck{Checksum Present?}
    ChecksumCheck -- Yes --> HexVal[Verify Hex Pattern & Length]
    ChecksumCheck -- No --> Final[Validation Complete]
    HexVal --> Final
```
The diagram shows the sequential validation steps, starting from basic JSON parsing to deep inspection of artifact sharding and checksum integrity.
Sources: [scripts/check_artifact_shape.py:108-161](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_artifact_shape.py#L108-L161), [scripts/check_required_fields.py:30-109](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_required_fields.py#L30-L109)

## Manifest Schema Constraints

The tools are built to satisfy the `model_manifest.schema.json`, which defines the source of truth for all artifact metadata.

### Data Model Requirements
| Field | Requirement | Context |
| :--- | :--- | :--- |
| `metadata.schema_version` | Integer >= 1 | Backwards compatibility tracking |
| `model.architecture` | Enum: `dense`, `moe` | Architecture classification |
| `source_artifact.format` | Enum: `safetensors`, `gguf`, `hf_repo`, `local_dir` | Source format verification |
| `checksum.sha256` | 64-char Hex String | Integrity verification |
| `shard_info.shard_count` | Positive Integer | Multi-file artifact tracking |

Sources: [schemas/model_manifest.schema.json:20-100](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L20-L100), [scripts/check_artifact_shape.py:36-54](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_artifact_shape.py#L36-L54)

### Rust Validation Implementation
In the `magere-cli` crate, the `Manifest::validate()` function performs synchronous validation of the internal data structures. It specifically ensures that if a model is marked as `moe` (Mixture of Experts), the `moe_layout` object must be provided.

```rust
if self.model.architecture == "moe" && self.model.moe_layout.is_none() {
    return Err("model.moe_layout is required when architecture is moe".to_string());
}
```
Sources: [crates/magere-cli/src/manifest.rs:188-190](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L188-L190)

## Configuration and Artifact Verification

Beyond individual manifests, the tools validate batch model lineup configurations and cloud stubs.

### Configuration Security Checks
The `validate_configs.py` script includes specialized logic for cloud provider stubs. It ensures that disabled stubs (documentation-only) do not claim to require secrets, while active non-local cloud configurations must have `requires_secrets=true`. This prevents false-positive credential checks in the pipeline.

Sources: [scripts/validate_configs.py:112-143](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/validate_configs.py#L112-L143)

### Validation Sequence for Artifacts
This sequence diagram shows how the `magere` CLI interacts with the manifest and registry to ensure data integrity during registration.

```mermaid
sequenceDiagram
    participant CLI as magere-cli
    participant M as Manifest Object
    participant R as Artifact Registry
    participant FS as File System

    CLI->>FS: Read manifest.json
    FS-->>CLI: File Content
    CLI->>M: from_json()
    M->>M: validate()
    Note over M: Check mandatory fields & formats
    M-->>CLI: Validation OK
    CLI->>R: register(manifest)
    R->>FS: Update registry.json
    FS-->>R: Write Success
    R-->>CLI: Registration Complete
```
The diagram represents the internal process of the Rust `magere-cli` when validating and registering new model artifacts.
Sources: [crates/magere-cli/src/main.rs:88-118](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs#L88-L118), [crates/magere-cli/src/manifest.rs:154-204](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L154-L204)

## Summary of Verification Rules

The validation tools enforce the following critical invariants:
*   **Checksum Integrity:** Any provided SHA256 or MD5 hash must match a specific regex pattern (`^[a-fA-F0-9]+$`) and fixed lengths (64 for SHA256, 32 for MD5).
*   **Artifact Consistency:** The length of `shard_paths` must exactly match the `shard_count` defined in `shard_info`.
*   **Quantization Bounds:** The `bits` field in the `quantization` object is restricted to a specific set of integers: `[1, 2, 3, 4, 5, 6, 8, 16]`.
*   **Path Availability:** While `source_artifact` always requires a path, a `generated_artifact` is allowed to omit the path only if its status is `planned` or `skipped`.

Sources: [scripts/check_artifact_shape.py:46-102](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_artifact_shape.py#L46-L102), [crates/magere-cli/src/manifest.rs:200-204](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L200-L204), [schemas/model_manifest.schema.json:165-175](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L165-L175)

## Conclusion
The Artifact Shape Validation Tools serve as the gateway for all data entering the `magere-brug` lab. By enforcing strict adherence to the model manifest schema through multi-language validation (Python and Rust) and thorough security checks for cloud configurations, the system maintains a high standard of metadata quality necessary for repeatable SAAQ experiments.

### Safetensors Inspection Tool

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [scripts/inspect\_safetensors.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/inspect_safetensors.py)
- [scripts/tests/test\_manifest.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/tests/test_manifest.py)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs)
- [schemas/model\_manifest.schema.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json)
- [scripts/check\_artifact\_shape.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_artifact_shape.py)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `fe27f0e` (main @ 0.1.0)*
