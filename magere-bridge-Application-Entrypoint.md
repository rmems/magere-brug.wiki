<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# magere-bridge Application Entrypoint

The `magere-bridge` application entrypoint serves as the primary interface for managing the Spiking Adaptive Activity Quantization (SAAQ) lab's artifact registry and manifest system. It facilitates the tracking, validation, and registration of model quantization experiments within the `magere-brug` project.

As part of the broader SAAQ pipeline, this entrypoint connects raw model artifacts with their quantization recipes and CPU-only Spiking Neural Network (SNN) validation components. It ensures that experiments are reproducible by strictly enforcing schema-based validation for all model metadata and artifacts.
Sources: [AGENTS.md:6-10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L6-L10), [crates/magere-cli/src/main.rs:1-15](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs#L1-L15)

## Core Architecture and Responsibilities

The entrypoint is structured as a Command Line Interface (CLI) built using the `clap` crate. It manages the interaction between local files (manifests), the centralized `ArtifactRegistry`, and the underlying data structures defined in `magere-corinth-core`.

### Primary CLI Commands
The application exposes several critical subcommands for manifest management:
- **Validate**: Checks a JSON manifest against internal logic and schema requirements.
- **Register**: Persists a validated manifest into a local or specified `registry.json` file.
- **Inspect**: Provides a human-readable summary of model metadata, architecture (dense vs. MoE), and quantization status.
- **Verify**: Performs cryptographic checksum validation (SHA256) on physical artifacts to ensure data integrity.
- **RunSaaq** (`magere run-saaq <RECIPE> [--output-dir <DIR>]`): Runs the recipe-driven SAAQ validation pipeline in `magere-corinth-core` and emits `latent_telemetry.csv` + `run_manifest.json`. See [SAAQ Runner](SAAQ-Runner).

Sources: [crates/magere-cli/src/main.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/main.rs), [crates/magere-cli/src/saaq.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/saaq.rs)

### Data Flow for Model Registration
The following diagram illustrates the lifecycle of a manifest from local file to registry entry:

```mermaid
flowchart TD
    User([User]) --> CLI[magere CLI Entrypoint]
    CLI --> CMD_R[Register Command]
    CMD_R --> Load[Load JSON from File]
    Load --> Valid[Manifest::validate]
    Valid --> RegLoad[Load Existing registry.json]
    RegLoad --> RegEntry[ArtifactRegistry::register]
    RegEntry --> Write[Write Updated registry.json]
    Write --> Success([Success Message])
```
*The flow demonstrates the sequence of validation and persistence when adding new model artifacts to the registry.*
Sources: [crates/magere-cli/src/main.rs:94-123](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs#L94-L123)

## Manifest and Metadata Structure

The bridge relies on a strictly defined `Manifest` struct that aligns with the `model_manifest.schema.json`. This structure tracks both the source metadata and the results of SAAQ experiments.

### Key Data Structures
| Component | Description | Relevant Fields |
|:---|:---|:---|
| `Metadata` | Versioning and IDs | `schema_version`, `created_at`, `manifest_id` |
| `ModelInfo` | Identity and Architecture | `slug`, `family`, `architecture`, `moe_layout` |
| `Artifact` | Source file metadata | `format`, `path`, `checksum`, `dtype_summary` |
| `Quantization` | Quantization parameters | `method`, `bits`, `group_size`, `calibration_dataset` |
| `SAAQExperiment` | Experiment metrics | `saaq_version`, `expert_utilization`, `entropy_score` |

Sources: [crates/magere-cli/src/manifest.rs:6-120](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L6-L120), [schemas/model_manifest.schema.json:10-330](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L10-L330)

### Validation Logic
The `Manifest::validate` function ensures architectural consistency. For example, if a model's architecture is set to `moe` (Mixture of Experts), the `moe_layout` field (containing `expert_count` and `routing_strategy`) becomes mandatory.

```rust
// crates/magere-cli/src/manifest.rs:168-171
if !VALID_ARCHITECTURES.contains(&self.model.architecture.as_str()) {
    return Err("model.architecture must be one of: dense, moe".to_string());
}
if self.model.architecture == "moe" && self.model.moe_layout.is_none() {
    return Err("model.moe_layout is required when architecture is moe".to_string());
}
```
Sources: [crates/magere-cli/src/manifest.rs:141-186](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L141-L186)

## Integration with corinth-core

While `magere-bridge` handles the registry, it imports core types from `magere-corinth-core` to ensure compatibility with the SNN validation pipeline.

### Shared Type Hierarchies
The entrypoint uses standardized enums to classify models and artifacts, ensuring that manifests correctly reference supported formats like GGUF or Safetensors.

```mermaid
classDiagram
    class ModelFamily {
        <<enumeration>>
        Olmoe
        DeepSeek2
        Grok
        LlamaMoe
        slug() string
    }
    class CheckpointFormat {
        <<enumeration>>
        Gguf
        Safetensors
    }
    class ProjectionMode {
        <<enumeration>>
        RateSum
        TemporalHistogram
        SpikingTernary
    }
    
    Manifest --> ModelFamily : references
    Artifact --> CheckpointFormat : uses
```
*Relationship between bridge manifest fields and core neuromorphic processing types.*
Sources: [crates/magere-corinth-core/src/types.rs:10-150](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs#L10-L150), [crates/magere-corinth-core/src/lib.rs:36-42](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/lib.rs#L36-L42)

## Summary

The `magere-bridge` Application Entrypoint is the administrative hub of the `magere-brug` lab. By providing a CLI for manifest validation, artifact verification, and registry management, it bridges the gap between raw model checkpoints and the SAAQ experiment pipeline. It enforces strict data integrity through JSON schema validation and SHA256 verification, ensuring that quantization results remain traceable and reproducible across different model families and architectures.
Sources: [README.md:1-15](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L1-L15), [crates/magere-cli/src/main.rs:1-10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs#L1-L10)


## Corinth Core (SNN Components)

### Telemetry Abstraction and Metrics

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/magere-corinth-core/src/telemetry.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/telemetry.rs)
- [crates/magere-corinth-core/src/latent.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/latent.rs)
- [crates/magere-corinth-core/src/types.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs)
- [crates/magere-corinth-core/src/projector.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs)
- [crates/magere-corinth-core/src/lib.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/lib.rs)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json)

</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `fe27f0e` (main @ 0.1.0)*
