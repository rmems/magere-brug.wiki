# Configuration Validation Pipeline

The **Configuration Validation Pipeline** in `magere-brug` is a multi-layered system designed to ensure the integrity, security, and structural correctness of model manifests and cloud configuration stubs. As a Spiking Adaptive Activity Quantization (SAAQ) lab, the project relies on these configurations to track artifact registries and quantization experiments.

The pipeline spans both Rust-based CLI tools and Python helper scripts, providing rigorous checks for JSON schema compliance, required metadata fields, artifact checksum shapes, and specialized security logic for cloud providers.

Sources: [AGENTS.md:5-10](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md#L5-L10), [README.md:3-8](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/README.md#L3-L8)

## Pipeline Architecture and Workflow

The validation process is triggered through various entry points, including the `magere` Rust CLI, standalone Python scripts, and Docker-based CI/CD tasks. The pipeline validates two primary types of data:
1.  **Model Manifests:** Detailed JSON files defining model architecture, source artifacts, and quantization parameters.
2.  **Cloud Configs:** Configuration files or stubs for cloud-hosted models (e.g., OpenAI-compatible APIs).

### Validation Flow

The following diagram illustrates the high-level logic used when validating configurations and manifests:

```mermaid
flowchart TD
    Start[Validation Request] --> FormatCheck{JSON Format Valid?}
    FormatCheck -- No --> Fail[Return Error]
    FormatCheck -- Yes --> TypeDetect{Config or Manifest?}
    
    TypeDetect -- Config --> TopLevel[Check REQUIRED_TOP_LEVEL]
    TopLevel --> ModelArray[Validate Models Array]
    ModelArray --> CloudSec{Is Cloud Path?}
    CloudSec -- Yes --> Security[Cloud Stub Security Logic]
    CloudSec -- No --> Success
    
    TypeDetect -- Manifest --> MetaCheck[Check Metadata & Schema]
    MetaCheck --> Architecture[Validate Architecture Logic]
    Architecture --> Artifact[Artifact Shape & Checksum]
    Artifact --> Success[Validation Success]
```
The pipeline ensures that critical files are not only syntactically correct but also semantically valid according to project-specific constraints.

Sources: [scripts/validate_configs.py:32-150](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/scripts/validate_configs.py#L32-L150), [scripts/check_required_fields.py:27-101](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/scripts/check_required_fields.py#L27-L101)

## Validation Components

### Rust CLI Validation (`magere-cli`)
The `magere` CLI provides a `validate` subcommand that leverages the `Manifest` struct's internal logic (hand-written Rust checks, not a JSON Schema engine). It enforces strict RFC3339 timestamp formats for `created_at` and ensures that Mixture-of-Experts (MoE) models contain the mandatory `moe_layout` field.

| Function | Description |
| :--- | :--- |
| `validate_command` | Entry point for CLI validation; loads file and calls `manifest.validate()`. |
| `Manifest::validate` | Core logic checking schema version, IDs, slugs, and architecture-specific fields. |
| `verify_command` | Validates physical artifact files against provided SHA256 hashes. |

Sources: [crates/magere-cli/src/main.rs:83-94](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/main.rs#L83-L94), [crates/magere-cli/src/manifest.rs:168-220](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs#L168-L220)

### Python Validation Scripts
Python scripts provide modular validation for specific domains, such as artifact shapes and cloud security.

*   **`validate_configs.py`**: Focuses on model lineup configs. It loads the `VALID_FAMILIES` enum directly from `schemas/model_manifest.schema.json` to ensure consistency.
*   **`check_required_fields.py`**: A strict enforcer of mandatory metadata and model identification fields.
*   **`check_artifact_shape.py`**: Uses regex patterns to verify that checksums (SHA256/MD5) are valid hex strings and that `shard_info` matches the actual `shard_count`.

Sources: [scripts/validate_configs.py:24-30](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/scripts/validate_configs.py#L24-L30), [scripts/check_artifact_shape.py:11-13](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/scripts/check_artifact_shape.py#L11-L13), [scripts/check_required_fields.py:16-24](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/scripts/check_required_fields.py#L16-L24)

### Recipe validation (`magere recipe validate`)
Since PR #25 (`9bff4ff`) recipes under `configs/recipes/` are a third validated config class. `magere recipe validate` rejects explicit `null`s, validates against `schemas/recipe.schema.json` (embedded in the binary, draft-07, via the `jsonschema` crate), then runs semantic checks: type-specific required inputs, source-format rules, GOZ1 version, lineage, and on-disk resolution of manifest references inside the repository. Details: [Recipe Pipeline](Recipe-Pipeline).

Sources: [crates/magere-cli/src/recipe/mod.rs:302-316](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/mod.rs#L302-L316), [crates/magere-cli/src/recipe/resolve.rs:44-72](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/resolve.rs#L44-L72)

### Where CI runs each check
| Workflow | Trigger | Validation steps |
|----------|---------|------------------|
| `manifest-validate.yml` (Validate Manifest Examples) | PR to `main` | `magere validate` on `manifests/examples/*.json`; `magere recipe validate` on `configs/recipes/*.json` (fails if none exist); `validate_configs.py` on `configs/models/*.json` and each cloud stub; `check_required_fields.py` and `check_artifact_shape.py` on the manifest examples |
| `docs-check.yml` (Repo Hygiene Checks) | PR to `main` | Required files exist; no `/home/<user>/` paths in manifests, model configs, cloud stubs and (since `9bff4ff`) `configs/recipes/*.json`; both `schemas/model_manifest.schema.json` and `schemas/recipe.schema.json` parse as JSON |

Sources: [.github/workflows/manifest-validate.yml](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/.github/workflows/manifest-validate.yml), [.github/workflows/docs-check.yml](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/.github/workflows/docs-check.yml)

## Security and Cloud Logic

The pipeline contains specialized logic for cloud configuration stubs to prevent operational errors in downstream tooling.

### Cloud Stub Security Rules
The script `validate_configs.py` enforces strict state-based requirements for cloud entries:
*   **Stubs:** Documentation-only stubs must have `enabled: false` and `stub: true`.
*   **Secrets Requirement:** To prevent false-positive credential checks, disabled stubs MUST have `requires_secrets: false`. Conversely, active cloud configs (except local providers like vLLM) MUST have `requires_secrets: true`.

```mermaid
sequenceDiagram
    participant V as Validator
    participant C as Cloud Config
    V->>C: Check "cloud" in path
    Note over V,C: If path contains "cloud"
    V->>C: Verify stub=true AND enabled=false
    alt Is Disabled Stub
        V->>C: Ensure requires_secrets=false
    else Is Active Provider
        V->>C: Ensure requires_secrets=true (if non-local)
    end
```
Sources: [scripts/validate_configs.py:108-144](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/scripts/validate_configs.py#L108-L144)

## Data Structure Validation

The pipeline validates objects against the `model_manifest.schema.json`. Key required structures include:

### Metadata Requirements
| Field | Type | Description |
| :--- | :--- | :--- |
| `schema_version` | Integer | Must be >= 1. |
| `created_at` | String | ISO 8601 / RFC3339 timestamp. |
| `manifest_id` | String | Unique identifier (e.g., `<model_slug>-<version>`). |

Sources: [schemas/model_manifest.schema.json:16-43](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/schemas/model_manifest.schema.json#L16-L43), [crates/magere-cli/src/manifest.rs:175-185](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs#L175-L185)

### Architecture Constraints
The pipeline enforces a conditional relationship: if `model.architecture` is set to `moe`, the `moe_layout` object becomes mandatory. This object must define `expert_count`, `capacity_factor`, and `routing_strategy`.

Sources: [schemas/model_manifest.schema.json:288-305](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/schemas/model_manifest.schema.json#L288-L305), [crates/magere-cli/src/manifest.rs:231-233](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs#L231-L233)

## Summary
The **Configuration Validation Pipeline** acts as the gatekeeper for the `magere-brug` artifact registry. By combining Rust's type safety for manifest structures with Python's flexibility for security auditing and schema-driven enum validation, the pipeline ensures that all quantization experiments are based on accurate and secure configurations.

Sources: [AGENTS.md:12-18](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md#L12-L18), [README.md:10-15](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/README.md#L10-L15)


## Testing Strategies

### Python Test Suite

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [scripts/tests/test_manifest.py](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/scripts/tests/test_manifest.py)
- [scripts/pyproject.toml](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/scripts/pyproject.toml)
- [scripts/check_artifact_shape.py](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/scripts/check_artifact_shape.py)
- [scripts/check_required_fields.py](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/scripts/check_required_fields.py)
- [scripts/validate_configs.py](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/scripts/validate_configs.py)
- [scripts/inspect_safetensors.py](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/scripts/inspect_safetensors.py)

</details>


---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `710b50b` (main @ 0.1.0). Page body first mirrored from the Cubic AI Wiki export (`rmems-magere-brug-wiki-v1.md`); statements re-checked and source links pinned to `710b50b`.*
