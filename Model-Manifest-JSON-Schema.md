<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# Model Manifest JSON Schema

The Model Manifest JSON Schema is the foundational metadata standard for the `magere-brug` artifact registry and artifact tracking system. It defines the structure for recording complete model metadata, source and generated artifacts, quantization parameters, and backend compatibility for Spiking Adaptive Activity Quantization (SAAQ) experiments.

The manifest serves as the central handoff file between the SAAQ lab components, including the Rust-based CLI for registry management and Python-based orchestration scripts for quantization and inspection.

Sources: [schemas/model_manifest.schema.json:1-6](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L1-L6), [README.md:1-10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L1-L10)

## Core Schema Structure

The manifest is organized into several primary modules, covering identity, physical artifact location, quantization logic, and experimental metadata.

### Data Relationships
The following diagram illustrates the high-level relationship between the mandatory and optional components of a model manifest.

```mermaid
erDiagram
    MANIFEST ||--|| METADATA : contains
    MANIFEST ||--|| MODEL_INFO : identifies
    MANIFEST ||--|| SOURCE_ARTIFACT : references
    MANIFEST ||--o| GENERATED_ARTIFACT : tracks
    MANIFEST ||--o| QUANTIZATION : defines
    MANIFEST ||--o| BACKEND_COMPATIBILITY : supports
    MANIFEST ||--o| SAAQ_EXPERIMENT : logs
    
    MODEL_INFO ||--o| MOE_LAYOUT : optional_if_moe
    SOURCE_ARTIFACT ||--o| SHARD_INFO : sharding
```
Sources: [schemas/model_manifest.schema.json:7-15](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L7-L15), [crates/magere-cli/src/manifest.rs:6-18](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L6-L18)

### Top-Level Fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `metadata` | Object | Yes | Versioning and creation timestamps. |
| `model` | Object | Yes | Model identity (slug, family) and architecture. |
| `source_artifact`| Object | Yes | Metadata for the original input file (e.g., HF Safetensors). |
| `generated_artifact`| Object| No | Metadata for the output of a quantization run. |
| `quantization` | Object | No | Parameters like method, bits, and group size. |
| `backend_compatibility`| Object | No | Matrix of supported runtimes (GGUF, Myelin, etc.). |

Sources: [schemas/model_manifest.schema.json:10-20](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L10-L20), [scripts/check_required_fields.py:22-24](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_required_fields.py#L22-L24)

## Component Specifications

### Model Identity and Architecture
The `model` block provides a stable identifier (`slug`) and defines the architecture class. If the architecture is set to `moe` (Mixture of Experts), the schema enforces the presence of `moe_layout` properties.

```mermaid
flowchart TD
    A[Model Object] --> B{Architecture?}
    B -- dense --> C[Basic Metadata]
    B -- moe --> D[Enforce moe_layout]
    D --> E[expert_count]
    D --> F[routing_strategy]
    D --> G[capacity_factor]
```
Sources: [schemas/model_manifest.schema.json:284-297](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L284-L297), [crates/magere-cli/src/manifest.rs:189-191](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L189-L191)

- **Supported Families**: The schema supports a wide range of families including `olmoe`, `deepseek`, `llama`, `grok`, `nemotron`, and `zaya`.
- **Parameter Tracking**: Explicitly tracks `active` vs `total` parameters, which is critical for MoE models where only a subset of weights are used per token.

Sources: [schemas/model_manifest.schema.json:62-95](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L62-L95), [crates/magere-corinth-core/src/types.rs:12-35](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs#L12-L35)

### Artifact Tracking
Manifests distinguish between the `source_artifact` (the input) and the `generated_artifact` (the result of quantization).

- **Formats**: Supports `safetensors`, `gguf`, `hf_repo`, and `local_dir`.
- **DType Summary**: Tracks the primary data type, such as `fp32`, `bf16`, `int8`, `q6_k`, or `mixed`.
- **Verification**: Includes optional `checksum` objects for `sha256` and `md5` verification.

Sources: [schemas/model_manifest.schema.json:133-219](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L133-L219), [scripts/inspect_safetensors.py:75-90](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/inspect_safetensors.py#L75-L90)

## Validation Logic

The project implements validation in both Rust (via `magere-cli`) and Python (via maintenance scripts).

### Mandatory Field Validation
The system requires the following fields for a valid manifest:
1. `metadata.schema_version` (minimum 1)
2. `metadata.created_at` (RFC3339/ISO 8601 string)
3. `metadata.manifest_id`
4. `model.slug`, `model.name`, `model.family`
5. `source_artifact.format` and `source_artifact.path`

Sources: [crates/magere-cli/src/manifest.rs:158-199](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L158-L199), [scripts/check_required_fields.py:35-103](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_required_fields.py#L35-L103)

### Quantization Planning Flow
The following sequence demonstrates how a manifest is used during an AWQ quantization experiment.

```mermaid
sequenceDiagram
    participant User
    participant Inspector as "Safetensors Inspector"
    participant Orchestrator as "AWQ Orchestrator"
    participant CLI as "magere-cli"
    
    User->>Inspector: Inspect source artifact
    Inspector-->>User: Return tensor/dtype metadata
    User->>Orchestrator: Plan quantization run
    Orchestrator->>Orchestrator: Create Manifest Stub (Status: planned)
    User->>CLI: Validate and Register Manifest
    CLI->>CLI: Verify required fields
    CLI-->>User: Registered in registry.json
```
Sources: [scripts/quant_awq.py:32-55](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/quant_awq.py#L32-L55), [crates/magere-cli/src/main.rs:88-115](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs#L88-L115)

## Experimental Metadata (SAAQ)

A unique aspect of the schema is the `saaq_experiment` block, designed for tracking Spiking Adaptive Activity Quantization research.

- **`saaq_version`**: Tracks the specific version of the SAAQ ruleset (e.g., `saaq_v1_5`).
- **`routing_entropy_metrics`**: Captures runtime statistics such as `expert_utilization`, `entropy_score`, and `load_balance_score`. These metrics are crucial for determining the efficiency of MoE routing.

Sources: [schemas/model_manifest.schema.json:284-315](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L284-L315), [crates/magere-cli/src/manifest.rs:134-142](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L134-L142)

## Summary

The Model Manifest JSON Schema provides a strict yet flexible structure for the `magere-brug` laboratory. By enforcing architecture-specific requirements (like MoE layouts) and tracking both source and generated artifacts with comprehensive checksums and backend compatibility matrices, it ensures reproducibility across quantization experiments and downstream inference on neuromorphic accelerators.

Sources: [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json)


## Model Integration

### Example Model Manifests

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [manifests/examples/deepseek-coder-v2-lite.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/manifests/examples/deepseek-coder-v2-lite.json)
- [manifests/examples/grok-1-future-plan.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/manifests/examples/grok-1-future-plan.json)
- [manifests/examples/olmoe-1b-7b-instruct.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/manifests/examples/olmoe-1b-7b-instruct.json)
- [manifests/examples/redpajama-incite-7b-chat.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/manifests/examples/redpajama-incite-7b-chat.json)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `fe27f0e` (main @ 0.1.0)*
