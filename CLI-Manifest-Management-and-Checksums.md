# CLI Manifest Management and Checksums

The CLI Manifest Management and Checksum system in `magere-brug` serves as the primary interface for managing, validating, and registering model artifacts within the Spiking Adaptive Activity Quantization (SAAQ) lab environment. It ensures that model metadata, quantization recipes, and experiment logs are tracked consistently across the artifact registry.

The core of this system is the `magere-cli` crate, which provides a structured way to handle JSON-based model manifests. These manifests define the identity, architecture, and artifact status of models, while the checksum component provides integrity verification for large model files. This infrastructure is critical for the project's goal of preparing and tracking SAAQ quantization experiments.
Sources: [AGENTS.md:3-8](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md#L3-L8), [crates/magere-cli/src/main.rs:13-17](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/main.rs#L13-L17)

## CLI Architecture and Commands

The CLI is built using the `clap` library to provide a robust command-line interface. It acts as the orchestrator for manifest validation, artifact registration, and data inspection.

### Command Structure
At `710b50b` the `magere` binary has six top-level commands (four manifest commands plus `run-saaq` and the `recipe` group):
*   **validate `<FILE>`**: Runs `Manifest::validate()` — hand-written Rust checks in `manifest.rs`. The clap help text says "against the JSON schema", but no JSON Schema engine runs for manifests (the `jsonschema` crate is only used for recipes).
*   **register `<FILE>` `[-r/--registry PATH]`**: Adds a model from its manifest to an `ArtifactRegistry` (default `registry.json` in the working directory). Errors if the slug is already registered.
*   **inspect `<FILE>`**: Human-readable summary of the manifest.
*   **verify `<FILE>` `<SHA256>`**: SHA-256 checksum check of one artifact file.
*   **run-saaq `<RECIPE>` `[--output-dir PATH]`**: See [SAAQ Runner](SAAQ-Runner).
*   **recipe validate|inspect|apply**: See [Recipe Pipeline](Recipe-Pipeline).

```mermaid
flowchart TD
    CLI["magere CLI"] --> VAL["validate"]
    CLI --> REG["register"]
    CLI --> INS["inspect"]
    CLI --> VER["verify"]
    CLI --> RS["run-saaq"]
    CLI --> RC["recipe validate / inspect / apply"]

    VAL --> LOAD["Load Manifest"]
    LOAD --> V_LOGIC["Manifest::validate (Rust checks)"]

    REG --> A_REG["ArtifactRegistry::register"]
    A_REG --> SAVE["Write registry.json"]

    VER --> CSUM["compute_file_sha256"]
    CSUM --> FILE["Artifact File"]

    RS --> SAAQ["saaq.rs + magere-corinth-core"]
    RC --> RECIPE["recipe/ module"]
```

### Data Flow for Manifest Processing
When a command is executed, the CLI follows a strict sequence: loading the manifest from a file, deserializing the JSON into the `Manifest` struct, and then applying validation rules.
Sources: [crates/magere-cli/src/main.rs:104-111](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/main.rs#L104-L111)

## Manifest Data Model

The manifest is the central data structure in the system, defined in Rust and mirrored in a JSON schema. It contains everything needed to track a model's lifecycle from source artifact to quantized result.

### Core Structs
| Struct | Description | Key Fields |
| :--- | :--- | :--- |
| `Manifest` | Root document | metadata, model, source_artifact, generated_artifact |
| `Metadata` | Versioning and provenance | schema_version, created_at, manifest_id |
| `ModelInfo` | Identity and Architecture | slug, name, family, parameter_count, architecture |
| `Artifact` | File metadata | format, path, checksum, size_bytes |
| `Quantization` | Quantization parameters | method, bits, group_size, calibration_dataset |

Sources: [crates/magere-cli/src/manifest.rs:5-156](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs#L5-L156), [schemas/model_manifest.schema.json:11-200](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/schemas/model_manifest.schema.json#L11-L200)

### Relationship Diagram
The following class diagram illustrates the relationships between the various manifest components as defined in the Rust implementation.

```mermaid
classDiagram
    class Manifest {
        +Metadata metadata
        +ModelInfo model
        +Artifact source_artifact
        +Option~GeneratedArtifact~ generated_artifact
        +Option~Quantization~ quantization
    }
    class ModelInfo {
        +String slug
        +String family
        +ParameterCount parameter_count
        +Option~MoELayout~ moe_layout
    }
    class Artifact {
        +String format
        +String path
        +Option~Checksum~ checksum
        +Option~ShardInfo~ shard_info
    }
    class Checksum {
        +Option~String~ sha256
        +Option~String~ md5
    }
    
    Manifest *-- ModelInfo
    Manifest *-- Artifact
    ModelInfo *-- MoELayout
    Artifact *-- Checksum
    Artifact *-- ShardInfo
```
Sources: [crates/magere-cli/src/manifest.rs:5-100](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs#L5-L100)

## Validation Logic

Validation ensures data integrity before any registration or quantization occurs. This is handled through two layers: Rust-based logic and external Python verification scripts.

### Internal Rust Validation
`Manifest::validate()` enforces, among others:
1.  **Schema Version**: `metadata.schema_version` must be ≥ 1.
2.  **Timestamps**: `created_at` is required and must be a valid RFC3339 string.
3.  **Identity**: `manifest_id`, `model.slug`, `model.name`, `model.family` are required.
4.  **Architecture**: `dense` or `moe`; `moe` requires `moe_layout`.
5.  **Formats**: `source_artifact.format` ∈ `safetensors`, `gguf`, `hf_repo`, `local_dir`; `generated_artifact.format` ∈ `goz1`, `gguf`, `ternary`, `binary`; `quantization.method` ∈ `gguf`, `ternary`, `binary`, `saaq`, `none` (AWQ/GPTQ get explicit "not supported" errors).
6.  **Generated artifacts**: status/path/GOZ1-version/tensor-summary rules (see [GOZ1 Manifests](GOZ1-Manifests)) and a closed set of `backend_compatibility` keys.

Sources: [crates/magere-cli/src/manifest.rs:214-400](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs#L214-L400)

### External Validation Scripts
The project includes Python scripts to perform supplementary checks on artifacts and required fields:
*   **`check_artifact_shape.py`**: Verifies that checksums are valid hex strings (64 chars for SHA256, 32 for MD5) and that `size_bytes` is non-negative.
*   **`check_required_fields.py`**: Ensures all mandatory fields defined in the schema are present and correctly typed.

Sources: [scripts/check_artifact_shape.py:18-80](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/scripts/check_artifact_shape.py#L18-L80), [scripts/check_required_fields.py:24-60](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/scripts/check_required_fields.py#L24-L60)

## Checksum Verification

The checksum system provides a mechanism to verify that large model artifacts have not been corrupted. The `verify_command` in the CLI utilizes a dedicated checksum module to compare actual file hashes against expected values.

### Supported Algorithms
The system primarily tracks two hash types:
*   **SHA256**: The only algorithm `magere verify` computes (`checksum.rs`). `checksum.rs` also gained `compute_bytes_sha256` for in-memory buffers, used by the SAAQ runner to pin recipe and manifest bytes.
*   **MD5**: Accepted as a field in manifests (`checksum.md5`, 32 hex chars per `check_artifact_shape.py`) but never computed by the CLI.

```mermaid
sequenceDiagram
    participant CLI as magere verify
    participant FS as Filesystem
    participant CS as Checksum Module
    
    CLI->>FS: Open Artifact File
    CLI->>CS: Calculate SHA256
    FS-->>CS: Stream Bytes
    CS-->>CLI: Result Hash
    CLI->>CLI: Compare Result with Expected
    alt Match
        CLI-->>User: ✓ Checksum verified
    else Mismatch
        CLI-->>User: ✗ Checksum mismatch
    end
```
Sources: [crates/magere-cli/src/main.rs:162-173](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/main.rs#L162-L173), [schemas/model_manifest.schema.json:138-150](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/schemas/model_manifest.schema.json#L138-L150)

## Registry Management

The `ArtifactRegistry` acts as a collection of registered manifests, allowing the project to track multiple models and their quantization statuses in a single `registry.json` file.

*   **Registration Flow**: The `register` command first validates the input manifest, then loads the existing registry (or creates a new one), registers the new model, and serializes the updated registry back to disk.
*   **Serialization**: Manifests use `serde` with `skip_serializing_if = "Option::is_none"` to maintain clean and concise JSON output by omitting empty optional fields.

Sources: [crates/magere-cli/src/main.rs:127-155](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/main.rs#L127-L155), [crates/magere-cli/src/manifest.rs:9-15](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs#L9-L15)

Manifest management and checksumming provide the necessary rigor for SAAQ experiments. By enforcing schema compliance and file integrity, `magere-brug` ensures that quantization recipes are applied to verified model artifacts, enabling reproducible experiments across the neuromorphic inference pipeline.
Sources: [AGENTS.md:3-8](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md#L3-L8), [README.md:3-10](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/README.md#L3-L10)

### Model Manifest JSON Schema

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/schemas/model_manifest.schema.json)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs)
- [scripts/check_required_fields.py](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/scripts/check_required_fields.py)
- [manifests/examples/deepseek-coder-v2-lite.json](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/manifests/examples/deepseek-coder-v2-lite.json)
- [crates/magere-corinth-core/src/types.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/types.rs)
- [scripts/inspect_safetensors.py](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/scripts/inspect_safetensors.py)
- [README.md](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/README.md)

</details>


---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `710b50b` (main @ 0.1.0). Page body first mirrored from the Cubic AI Wiki export (`rmems-magere-brug-wiki-v1.md`); statements re-checked and source links pinned to `710b50b`.*
