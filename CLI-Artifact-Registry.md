<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# CLI Artifact Registry

The CLI Artifact Registry is a central component of the `magere-brug` laboratory, designed to track model metadata, quantization recipes, and artifact provenance for Spiking Adaptive Activity Quantization (SAAQ) experiments. It provides a structured system for registering models, validating their manifests against a formal JSON schema, and maintaining a persistent registry of all managed artifacts.

The registry operates within the `magere-cli` crate, serving as the primary interface for researchers to document model identities, source formats (such as Safetensors or GGUF), and the status of generated quantized artifacts. It ensures consistency across the experiment lifecycle by enforcing strict validation rules on model architectures (Dense vs. MoE) and checksum integrity.

Sources: [README.md:3-8](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L3-L8), [AGENTS.md:5-9](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L5-L9), [crates/magere-cli/src/main.rs:1-10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs#L1-L10)

## Architecture and Components

The registry system is built on a hierarchical data model where individual **Manifests** describe specific model versions and their associated artifacts, while the **ArtifactRegistry** acts as a persistent collection of these entries.

### Data Structures

The core logic is implemented in Rust using `serde` for serialization. The primary structures are:

*   **Manifest:** The complete metadata for a single model version, including source artifacts, quantization parameters, and SAAQ experiment metrics.
*   **ArtifactRegistry:** A container that maps model slugs to `RegistryEntry` objects, facilitating lookup and listing.
*   **RegistryEntry:** A lightweight summary of a registered model stored within the global registry file.

```mermaid
classDiagram
    class ArtifactRegistry {
        +u32 version
        +HashMap models
        +register(Manifest)
        +lookup(slug)
        +to_json_pretty()
    }
    class RegistryEntry {
        +String slug
        +String manifest_id
        +String family
        +String status
        +String registered_at
        +Option notes
    }
    class Manifest {
        +Metadata metadata
        +ModelInfo model
        +Artifact source_artifact
        +Option generated_artifact
        +Option quantization
        +validate()
    }
    ArtifactRegistry "1" *-- "many" RegistryEntry
    RegistryEntry ..> Manifest : references
```
Sources: [crates/magere-cli/src/registry.rs:6-23](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/registry.rs#L6-L23), [crates/magere-cli/src/manifest.rs:5-17](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L5-L17)

## Command Line Interface

The `magere` CLI tool provides four primary subcommands to interact with the registry and its manifests.

| Command | Argument | Description |
| :--- | :--- | :--- |
| `validate` | `<FILE>` | Validates a manifest JSON against internal rules and schema constraints. |
| `register` | `<FILE> [--registry PATH]` | Enrolls a model into the artifact registry, ensuring no slug collisions. |
| `inspect` | `<FILE>` | Outputs a human-readable summary of the manifest's contents. |
| `verify` | `<FILE> <SHA256>` | Verifies the physical integrity of an artifact file using SHA256. |

Sources: [crates/magere-cli/src/main.rs:20-53](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs#L20-L53)

### Registration Workflow

When a user registers a model, the CLI performs a validation check before updating the persistent `registry.json` file.

```mermaid
flowchart TD
    Start[User: magere register] --> Load[Load Manifest JSON]
    Load --> Validate[Validate Required Fields]
    Validate -- Fail --> Exit[Print Error & Exit]
    Validate -- Pass --> OpenReg[Open/Create registry.json]
    OpenReg --> Collision{Slug Exists?}
    Collision -- Yes --> ErrColl[Error: Already Registered]
    Collision -- No --> Map[Create RegistryEntry]
    Map --> Save[Write Updated registry.json]
    Save --> Success[Print Success Message]
```
Sources: [crates/magere-cli/src/main.rs:101-125](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs#L101-L125), [crates/magere-cli/src/registry.rs:31-50](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/registry.rs#L31-L50)

## Manifest Schema and Validation

The registry enforces a strict schema defined in `schemas/model_manifest.schema.json`. This ensures that all models have the necessary metadata for SAAQ experiments.

### Key Validation Rules
1.  **Architecture Consistency:** If a model's architecture is set to `moe` (Mixture of Experts), a `moe_layout` (expert count, routing strategy) must be provided.
2.  **Source Formats:** Only `safetensors`, `gguf`, `hf_repo`, and `local_dir` are accepted as valid source formats.
3.  **Temporal Integrity:** Manifests must include an RFC3339-compliant `created_at` timestamp.
4.  **Identity:** `manifest_id`, `slug`, `name`, and `family` are mandatory strings.

Sources: [schemas/model_manifest.schema.json:11-100](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L11-L100), [crates/magere-cli/src/manifest.rs:141-180](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L141-L180)

### Artifact Tracking
The registry distinguishes between the **Source Artifact** (the original model) and the **Generated Artifact** (the result of quantization).

| Field | Type | Description |
| :--- | :--- | :--- |
| `format` | Enum | Format of the artifact (`goz1`, `gguf`, `ternary`, `binary`; AWQ/GPTQ removed — see [GOZ1 Manifests](GOZ1-Manifests)). |
| `status` | Enum | Current state: `planned`, `running`, `success`, `failed`, `skipped`. |
| `checksum` | Object | SHA256 or MD5 hashes for verification. |
| `shard_info` | Object | Metadata for sharded models (count, sizes, paths). |

Sources: [schemas/model_manifest.schema.json:133-210](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L133-L210), [crates/magere-cli/src/manifest.rs:72-108](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L72-L108)

## SAAQ Experiment Linkage

A unique feature of the Artifact Registry is its support for SAAQ-specific telemetry and experiment tracking. This is handled via the `saaq_experiment` and `benchmark_linkage` objects within the manifest.

*   **Routing Entropy Metrics:** Captures `expert_utilization`, `entropy_score`, and `load_balance_score` to evaluate the effectiveness of the quantization.
*   **Backend Compatibility:** Tracks the status of the model across different backends, specifically focusing on the `myelin_accelerator` for neuromorphic inference.

```mermaid
graph TD
    subgraph Manifest
        Q[Quantization Params]
        S[SAAQ Metrics]
        B[Backend Status]
    end
    S --> |Expert Utilization| R[Routing Analysis]
    Q --> |Method: Ternary/GOZ1| P[Pipeline Execution]
    B --> |Kernel: Binary/SAAQ| M[Myelin Accelerator]
```
Sources: [schemas/model_manifest.schema.json:289-345](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L289-L345), [crates/magere-cli/src/manifest.rs:122-138](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L122-L138)

## Summary

The CLI Artifact Registry serves as the foundational data management layer for `magere-brug`. By centralizing model metadata and enforcing strict validation through the `magere-cli` tool, it provides a reliable audit trail for SAAQ experiments, from initial source artifact registration to final quantized model verification and backend deployment.

### CLI Manifest Management and Checksums

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/magere-cli/src/main.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json)
- [scripts/check_artifact_shape.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_artifact_shape.py)
- [scripts/check_required_fields.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_required_fields.py)
- [AGENTS.md](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md)

</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `fe27f0e` (main @ 0.1.0)*
