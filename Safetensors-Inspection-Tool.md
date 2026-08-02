<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# Safetensors Inspection Tool

The Safetensors Inspection Tool is a specialized utility within the `magere-brug` project designed to extract metadata and structural information from Safetensors model files. Its primary purpose is to automate the generation of manifest snippets and facilitate the registration of models into the artifact registry. By parsing the Safetensors header, the tool identifies tensor counts, data types (dtypes), and file sizes, which are critical for Spiking Adaptive Activity Quantization (SAAQ) experiments.

The tool bridges the gap between raw model weights and the structured [Model Quantization Manifest](#manifest-structure), ensuring that metadata used for quantization recipes and CPU-only SNN validation is accurate and derived directly from the source artifacts.
Sources: [scripts/inspect_safetensors.py:1-12](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/inspect_safetensors.py#L1-L12), [AGENTS.md:5-9](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L5-L9)

## Core Architecture and Logic

The inspection logic is implemented in Python and centers around the `SafetensorsInspector` class. This class handles the low-level binary reading of Safetensors files, which follow a specific header-first format.

### Binary Header Extraction
The tool reads the first 8 bytes of a Safetensors file to determine the length of the JSON header. It then parses this header to extract metadata while filtering out non-tensor keys such as `__metadata__`.
Sources: [scripts/inspect_safetensors.py:32-47](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/inspect_safetensors.py#L32-L47)

```mermaid
flowchart TD
    A[Start: Safetensors File] --> B[Read First 8 Bytes]
    B --> C[Convert to Little-Endian Integer]
    C --> D[Read Header JSON based on Length]
    D --> E[Parse JSON String]
    E --> F[Filter __metadata__]
    F --> G[Extract Tensor dtypes & Shapes]
    G --> H[Return Metadata Dictionary]
```
The diagram above illustrates the sequence of operations required to extract metadata from a Safetensors binary file.
Sources: [scripts/inspect_safetensors.py:35-55](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/inspect_safetensors.py#L35-L55)

### Dtype Normalization and Summarization
To maintain consistency across the manifest system, the tool normalizes various string representations of data types into a standard set (e.g., mapping `float16`, `f16`, and `fp16` all to `fp16`). It also provides a "summary" of the model's data types:
*   **Single Dtype**: If all tensors share one dtype, that dtype is returned.
*   **Mixed**: If multiple dtypes are present, it is labeled as `mixed`.
*   **Unknown**: Default for empty or invalid headers.

Sources: [scripts/inspect_safetensors.py:68-96](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/inspect_safetensors.py#L68-L96), [scripts/tests/test_manifest.py:192-208](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/tests/test_manifest.py#L192-L208)

## Component Overview

| Component | Responsibility | Relevant Files |
| :--- | :--- | :--- |
| `SafetensorsInspector` | Low-level parsing of the Safetensors header and dtype extraction. | [scripts/inspect\_safetensors.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/inspect%5C_safetensors.py) |
| `SafetensorsManifestBuilder` | High-level generator that produces JSON snippets compatible with the project's schema. | [scripts/inspect\_safetensors.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/inspect%5C_safetensors.py) |
| `check_artifact_shape.py` | Validation script that ensures the extracted artifact metadata meets the project's structural requirements. | [scripts/check\_artifact\_shape.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check%5C_artifact%5C_shape.py) |
| `Manifest` (Rust) | The target data structure that consumes the output of the inspection tool. | [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs) |

## Data Integration Flow

The information extracted by the inspector is used to populate the `source_artifact` and `metadata` sections of a model manifest. This data flow ensures that the manifest accurately reflects the physical properties of the model on disk.

```mermaid
sequenceDiagram
    participant CLI as magere-cli / scripts
    participant Insp as SafetensorsInspector
    participant MB as ManifestBuilder
    participant Reg as Artifact Registry

    CLI->>Insp: Initialize(file_path)
    Insp->>Insp: get_metadata()
    Note right of Insp: Reads N bytes & parses JSON
    Insp-->>CLI: Metadata (tensor_count, dtypes, size)
    CLI->>MB: generate_manifest_snippet(metadata, slug, family)
    MB-->>CLI: Manifest JSON Snippet
    CLI->>Reg: Register(Manifest)
```
This sequence shows how the inspection tool is utilized by broader registry workflows to move from a file path to a registered artifact.
Sources: [scripts/inspect_safetensors.py:100-130](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/inspect_safetensors.py#L100-L130), [crates/magere-cli/src/main.rs:104-135](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs#L104-L135)

## Manifest Snippet Structure

The output generated for a Safetensors model follows the `model_manifest.schema.json` specification. Key fields populated include:

*   **source_artifact.format**: Always set to `"safetensors"`.
*   **source_artifact.dtype_summary**: The normalized primary data type.
*   **source_artifact.shard_info**: Information regarding the number of files and their sizes.
*   **metadata.tensor_count**: Total number of tensors found in the header.

Sources: [scripts/inspect_safetensors.py:117-130](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/inspect_safetensors.py#L117-L130), [schemas/model_manifest.schema.json:115-155](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L115-L155)

### Example Snippet Generation
```python

# From scripts/inspect_safetensors.py:117-130
{
    "model": {
        "slug": model_slug,
        "family": model_family,
        "architecture": "dense",
    },
    "source_artifact": {
        "format": "safetensors",
        "path": file_path,
        "dtype_summary": metadata["dtype_summary"],
        "size_bytes": metadata["file_size_bytes"],
        "shard_info": {
            "shard_count": 1,
            "shard_size_bytes": metadata["file_size_bytes"],
        }
    },
    "metadata": {
        "tensor_count": metadata["tensor_count"],
        "dtypes": metadata["dtypes"],
    }
}
```

## Validation and Testing

The `magere-brug` project includes several layers of validation for the output of the Safetensors Inspection Tool:

1.  **Unit Tests**: The `TestSafetensorsInspection` class in `scripts/tests/test_manifest.py` verifies dtype summarization logic and the structure of generated snippets.
2.  **Schema Validation**: The `magere-cli` (written in Rust) validates that the produced JSON matches the `Manifest` struct requirements, including valid architecture types (`dense`, `moe`) and mandatory fields.
3.  **Artifact Shape Checks**: The `check_artifact_shape.py` script verifies that hex checksums (if provided) are valid and that `shard_info` matches the actual file distribution.

Sources: [scripts/tests/test_manifest.py:190-224](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/tests/test_manifest.py#L190-L224), [crates/magere-cli/src/manifest.rs:160-205](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L160-L205), [scripts/check_artifact_shape.py:18-60](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_artifact_shape.py#L18-L60)

## Conclusion

The Safetensors Inspection Tool provides a critical automated entry point for models into the SAAQ lab ecosystem. By extracting technical metadata directly from the Safetensors binary headers, it eliminates manual entry errors and provides the foundational data needed for subsequent quantization and validation stages in the `magere-brug` pipeline.

### AWQ Quantization Script

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [scripts/quant_awq.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/quant_awq.py)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs)
- [scripts/tests/test_manifest.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/tests/test_manifest.py)
- [AGENTS.md](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md)
- [README.md](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md)
- [manifests/examples/redpajama-incite-7b-chat.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/manifests/examples/redpajama-incite-7b-chat.json)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `fe27f0e` (main @ 0.1.0)*
