<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# Example Model Manifests

Example model manifests serve as the foundational registry and tracking mechanism for the **Spiking Adaptive Activity Quantization (SAAQ)** lab. These JSON documents define the metadata, architectural specifics, and quantization parameters required to prepare and track experiments across various model families including DeepSeek, Grok, OLMoE, and RedPajama.

The manifest system acts as a bridge between raw model artifacts (such as GGUF or Safetensors) and the SAAQ validation pipeline. It ensures that every experiment is reproducible by capturing specific artifact checksums, primary data types, and backend compatibility matrices for tools like the `myelin-accelerator`.

Sources: [README.md](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/README.md), [schemas/model_manifest.schema.json:1-10](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/schemas/model_manifest.schema.json#L1-L10), [AGENTS.md](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/AGENTS.md)

## Manifest Structure and Components

The manifests follow a strict JSON schema that categorizes model data into logical blocks. This structure is enforced by both a JSON schema definition and Rust-based validation logic.

### Core Architecture
The following diagram illustrates the relationship between the major components of a manifest.

```mermaid
classDiagram
    class Manifest {
        +Metadata metadata
        +Model model
        +SourceArtifact source_artifact
        +GeneratedArtifact generated_artifact
        +Quantization quantization
        +BackendCompatibility backend_compatibility
        +SAAQExperiment saaq_experiment
    }
    class Model {
        +String slug
        +String family
        +String architecture
        +MoELayout moe_layout
    }
    class MoELayout {
        +int expert_count
        +float capacity_factor
        +String routing_strategy
    }
    Manifest *-- Metadata
    Manifest *-- Model
    Manifest *-- SourceArtifact
    Model *-- MoELayout
```
The diagram shows the hierarchical nesting of metadata, model architecture, and artifact details within a single manifest file.
Sources: [crates/magere-cli/src/manifest.rs:7-80](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/manifest.rs#L7-L80), [schemas/model_manifest.schema.json:12-250](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/schemas/model_manifest.schema.json#L12-L250)

### Field Descriptions
| Component | Key Fields | Description |
| :--- | :--- | :--- |
| **Metadata** | `schema_version`, `manifest_id` | Versioning and unique identifiers for tracking. |
| **Model** | `slug`, `family`, `architecture` | Identifies the model type (e.g., `dense` vs `moe`). |
| **Source Artifact** | `format`, `path`, `checksum` | Details of the input file (GGUF, Safetensors, etc.). |
| **Quantization** | `method`, `bits`, `group_size` | Parameters used for quantization (primary path: ternary -> GOZ1; AWQ/GPTQ removed). |
| **SAAQ Experiment** | `saaq_version`, `telemetry_source` | SAAQ-specific experiment metadata and telemetry. |

Sources: [schemas/model_manifest.schema.json:15-200](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/schemas/model_manifest.schema.json#L15-L200), [crates/magere-cli/src/manifest.rs:25-100](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/manifest.rs#L25-L100)

## Example Manifest Configurations

### MoE Model (DeepSeek-Coder-V2-Lite)
DeepSeek-Coder-V2-Lite demonstrates a Mixture-of-Experts (MoE) configuration. It includes specific `moe_layout` parameters and targets `gguf` quantization.

```json
{
  "model": {
    "slug": "deepseek_coder_v2_lite",
    "family": "deepseek",
    "architecture": "moe",
    "moe_layout": {
      "expert_count": 64,
      "capacity_factor": 1.0,
      "routing_strategy": "top-6"
    }
  },
  "quantization": {
    "method": "gguf",
    "bits": 6,
    "calibration_dataset": "code-300m"
  }
}
```
Sources: [manifests/examples/deepseek-coder-v2-lite.json:9-32](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/manifests/examples/deepseek-coder-v2-lite.json#L9-L32)

### Future Planning (Grok-1)
The Grok-1 manifest represents a "planned" experiment. It targets a `ternary` generated artifact (2-bit) intended for the `myelin_accelerator` backend rather than standard GGUF or Safetensors backends.

```mermaid
flowchart TD
    Source[Grok-1 Local Dir] --> Plan[Planned Status]
    Plan --> Quant[Ternary 2-bit]
    Quant --> Backend[Myelin Accelerator]
    Backend -.-> Kernels[Ternary/Binary/SAAQ]
```
The flowchart visualizes the transition from a local directory source to a planned ternary quantization for hardware acceleration.
Sources: [manifests/examples/grok-1-future-plan.json:28-60](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/manifests/examples/grok-1-future-plan.json#L28-L60)

### Dense Model (RedPajama-INCITE-7B)
The RedPajama example illustrates a standard dense architecture using `safetensors` as the source format. It defines `shard_info` for multi-file artifacts.

*   **Format:** Safetensors
*   **Shards:** 2 files (model-00001 and model-00002)
*   **Method:** Ternary -> GOZ1 pack (AWQ removed; see [GOZ1 Manifests](GOZ1-Manifests))

Sources: [manifests/examples/redpajama-incite-7b-chat.json:15-40](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/manifests/examples/redpajama-incite-7b-chat.json#L15-L40)

## Validation and Data Flow

The `magere-cli` and Python scripts provide validation logic to ensure manifests meet technical requirements.

### Logic Flow for Manifest Registration
```mermaid
sequenceDiagram
    participant User
    participant CLI as magere-cli
    participant Registry as registry.json
    User->>CLI: magere register manifest.json
    CLI->>CLI: Load & Parse JSON
    CLI->>CLI: Validate schema_version >= 1
    CLI->>CLI: Validate architecture/MoE requirements
    CLI->>Registry: Append Validated Entry
    Registry-->>User: Success (Registered model slug)
```
The sequence diagram details the internal validation steps performed by the CLI before a model is registered.
Sources: [crates/magere-cli/src/main.rs:90-115](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/main.rs#L90-L115), [crates/magere-cli/src/manifest.rs:136-170](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/manifest.rs#L136-L170)

### Mandatory Field Constraints
Manifests are invalid if they do not meet the following criteria:
*   `schema_version` must be an integer $\ge 1$.
*   `metadata.created_at` must be a valid RFC3339 timestamp.
*   If `architecture` is set to `moe`, the `moe_layout` block is mandatory.
*   `source_artifact.format` must be one of: `safetensors`, `gguf`, `hf_repo`, or `local_dir`.

Sources: [crates/magere-cli/src/manifest.rs:136-180](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/manifest.rs#L136-L180), [scripts/check_required_fields.py:25-50](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/scripts/check_required_fields.py#L25-L50)

## Summary
Example Model Manifests provide a standardized interface for model metadata within the `magere-brug` lab. By centralizing architecture class, quantization recipes, and hardware compatibility into a single schema, the system facilitates consistent SAAQ experiments across diverse model families like `olmoe` and `grok`.

### Cloud Model Integration

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [configs/models/cloud/nvcf-nim.json](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/configs/models/cloud/nvcf-nim.json)
- [configs/models/cloud/openai-compat.json](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/configs/models/cloud/openai-compat.json)
- [configs/models/cloud/vertex-ai.json](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/configs/models/cloud/vertex-ai.json)
- [crates/magere-corinth-core/src/types.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/types.rs)
- [scripts/validate_configs.py](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/scripts/validate_configs.py)
- [AGENTS.md](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/AGENTS.md)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `9c899f9` (main @ 0.1.0)*
