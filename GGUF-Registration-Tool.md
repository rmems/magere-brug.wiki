<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# GGUF Registration Tool

The **GGUF Registration Tool** is a specialized utility within the `magere-brug` SAAQ (Spiking Adaptive Activity Quantization) lab designed to extract metadata from GGUF artifacts and generate manifest entries for the model registry. It serves as a bridge between raw binary model files and the project's structured manifest system, ensuring that quantization parameters and architecture details are accurately tracked for neuromorphic experiments.

The tool facilitates the preparation and tracking of experiments by automating the extraction of versioning, tensor counts, and quantization formats directly from GGUF headers. This metadata is essential for the `crates/magere-cli` manifest system, which manages the lifecycle of artifacts used in CPU-only SNN validation pipelines.
Sources: [scripts/register_gguf.py:1-8](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/register_gguf.py#L1-L8), [AGENTS.md:7-12](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L7-L12)

## Core Architecture and Data Flow

The registration tool operates through two primary Python classes: `GGUFInspector` for low-level binary parsing and `GGUFManifestBuilder` for high-level manifest construction.

### Metadata Extraction Logic
The extraction process involves reading the GGUF file header to validate magic bytes (`GGUF`) and retrieve critical structural information. 

```mermaid
flowchart TD
    Start[Start Registration] --> ReadHeader[Read 4 Magic Bytes]
    ReadHeader -->|Magic != GGUF| Error[Raise ValueError]
    ReadHeader -->|Magic == GGUF| ReadVersion[Read Version 4-bytes]
    ReadVersion --> ReadCounts[Read Tensor/Metadata Counts]
    ReadCounts --> InferQuant[Infer Quantization from Filename]
    InferQuant --> ReturnMeta[Return Metadata Dictionary]
```
The logic identifies the GGUF version, tensor count, and metadata count, while also calculating the file size in bytes for artifact tracking.
Sources: [scripts/register_gguf.py:16-56](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/register_gguf.py#L16-L56)

### Quantization Inference
Since GGUF files often embed quantization details in their filenames, the tool utilizes a systematic inference pattern to map string identifiers to specific bit-widths.

| Filename Fragment | Quantization Format | Bit Width |
|:---|:---|:---|
| `q8_0` | q8_0 | 8 |
| `q6_k` | q6_k | 6 |
| `q5_k` | q5_k | 5 |
| `q4` | q4 | 4 |
| `iq4_nl` | iq4_nl | 4 |
| `iq3_m` | iq3_m | 3 |
| `iq2_xxs` | iq2_xxs | 2 |
| `f16` / `fp16` | f16 | 16 |

Sources: [scripts/register_gguf.py:58-94](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/register_gguf.py#L58-L94)

## Manifest Snippet Generation

The tool generates JSON snippets that conform to the `model_manifest.schema.json`. These snippets define the relationship between the `model` identity, the `source_artifact`, and the `quantization` parameters.

### Snippet Structure
The generated output includes:
*   **Model Identification**: Includes the `slug`, `family`, and `architecture` (e.g., `dense` or `moe`).
*   **Source Artifact Details**: Captures the format (`gguf`), file path, data type summary, and total size.
*   **Quantization Context**: Maps the inferred method and bit-width to the manifest's quantization block.

```mermaid
sequenceDiagram
    participant CLI as CLI/User
    participant Builder as GGUFManifestBuilder
    participant Insp as GGUFInspector
    participant File as GGUF File
    
    CLI->>Builder: generate_manifest_snippet(path, slug, family)
    Builder->>Insp: Initialize(path)
    Insp->>File: Open for binary read
    File-->>Insp: Header data (magic, version, counts)
    Insp-->>Builder: Metadata Dict
    Builder->>Builder: _infer_bits(quantization_format)
    Builder-->>CLI: JSON Manifest Snippet
```
Sources: [scripts/register_gguf.py:97-138](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/register_gguf.py#L97-L138), [schemas/model_manifest.schema.json:141-175](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L141-L175)

## Integration with Magere-CLI

The output from the GGUF Registration Tool is consumed by the Rust-based `magere-cli` for formal registration into the `registry.json`.

### Validation Requirements
For a GGUF manifest to be successfully registered via `magere register`, it must pass several validation checks defined in the Rust manifest implementation:
1.  **Metadata**: Must contain a valid `schema_version` (>= 1), a `created_at` RFC3339 timestamp, and a unique `manifest_id`.
2.  **Model**: Requires a non-empty `slug`, `name`, and `family`. If the architecture is `moe`, a `moe_layout` must be provided.
3.  **Artifact**: The `format` must be exactly `gguf` and the `path` must be present.
Sources: [crates/magere-cli/src/manifest.rs:163-220](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L163-L220), [scripts/check_required_fields.py:30-104](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_required_fields.py#L30-L104)

### Data Structures
The Rust implementation mirrors the registration tool's output using Serde-serialized structs.

```rust
// From crates/magere-cli/src/manifest.rs:72-83
pub struct Artifact {
    pub format: String,
    pub path: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub source_url: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub dtype_summary: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub size_bytes: Option<u64>,
}
```
Sources: [crates/magere-cli/src/manifest.rs:72-83](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L72-L83)

## Execution and Testing

The tool can be executed as a standalone script to inspect GGUF files or through the `pytest` suite to verify manifest logic.

### Usage
```bash
python3 scripts/register_gguf.py <path_to_gguf_file>
```
Sources: [scripts/register_gguf.py:141-155](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/register_gguf.py#L141-L155)

### Testing Coverage
The `scripts/tests/test_manifest.py` file includes unit tests specifically for GGUF registration logic:
*   `test_gguf_quantization_inference`: Validates filename-to-quantization mapping.
*   `test_gguf_manifest_builder_creates_structure`: Ensures the generated dictionary contains all required top-level keys (`model`, `source_artifact`, `quantization`).
*   `test_gguf_format_accepted`: Confirms the schema validation accepts the "gguf" format string.
Sources: [scripts/tests/test_manifest.py:126-140](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/tests/test_manifest.py#L126-L140), [scripts/tests/test_manifest.py:207-238](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/tests/test_manifest.py#L207-L238)

## Summary
The GGUF Registration Tool is a foundational component of the `magere-brug` artifact registry. By automating the extraction of metadata from binary GGUF files and formatting it into schema-compliant manifests, it ensures consistency across SAAQ quantization experiments and facilitates seamless integration with the project's Rust-based CLI and SNN validation components.

### Configuration Validation Pipeline

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [scripts/validate_configs.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/validate_configs.py)
- [scripts/check_required_fields.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_required_fields.py)
- [scripts/check_artifact_shape.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_artifact_shape.py)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs)
- [crates/magere-cli/src/main.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json)
- [scripts/tests/test_manifest.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/tests/test_manifest.py)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `fe27f0e` (main @ 0.1.0)*
