<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# Rust CI, Linting, and Testing

The `magere-brug` project implements a strict validation and testing pipeline to ensure the integrity of the Spiking Adaptive Activity Quantization (SAAQ) lab. As a registry and validation suite for MoE (Mixture of Experts) and SNN (Spiking Neural Network) experiments, the project relies on Rust's toolchain to enforce code quality, structural correctness of manifests, and mathematical accuracy of neuromorphic components.

The CI and testing scope includes model manifest validation through the `magere-cli`, unit testing of CPU-only SNN pipeline components in `magere-corinth-core`, and automated linting using standard Rust utilities. This ensures that artifact tracking and quantization recipes remain consistent before being handed off to accelerated backends.

Sources: [AGENTS.md:1-12](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/AGENTS.md#L1-L12), [README.md:1-14](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/README.md#L1-L14)

## Continuous Integration Workflow

The project utilizes a standard Rust CI workflow designed to catch errors before code is merged into the `main` branch. This workflow is enforced through pull requests and involves three primary stages: formatting, linting, and workspace-wide testing.

### CI Command Suite
Developers are required to run the following commands to validate changes:

| Command | Purpose | Scope |
|:---|:---|:---|
| `cargo fmt` | Enforces consistent code style | Entire Workspace |
| `cargo clippy --workspace --all-targets -- -D warnings` | Static analysis to catch common mistakes and enforce idioms | All targets with warnings treated as errors |
| `cargo test --workspace` | Executes all unit and integration tests | Entire Workspace |

Sources: [AGENTS.md:46-47](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/AGENTS.md#L46-L47), [README.md:27-30](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/README.md#L27-L30)

### Containerized Validation
The project provides a `docker-compose.yml` configuration to standardize the runtime environment for validation tasks. This ensures that manifest and configuration checks are performed in a consistent environment identical to the production/lab deployment.

```mermaid
flowchart TD
    subgraph Docker_Validation
        A[Context: .] --> B{Target: Runtime}
        B --> C[Service: validate-manifests]
        B --> D[Service: validate-configs]
        B --> E[Service: shell]
    end
    C --> F[Command: validate example.json]
    D --> G[Entrypoint: python3 scripts/validate_configs.py]
```
*The diagram illustrates the service-based validation structure defined in the Docker configuration.*
Sources: [docker-compose.yml:1-30](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/docker-compose.yml#L1-L30)

## Testing Architecture

Testing is distributed across the workspace, with a focus on two critical areas: the CLI manifest registry and the core spiking neural network logic.

### Manifest and Registry Testing
The `magere-cli` crate includes comprehensive tests for its `Manifest` struct. These tests verify the ability to load, parse, and validate complex JSON structures against the internal schema, ensuring that required fields (like `model.slug` and `source_artifact.format`) are present and valid.

Key validation logic tested:
- **Schema Versioning**: Ensures `schema_version >= 1`.
- **Architectural Constraints**: Validates that MoE models include a `moe_layout`.
- **Format Verification**: Checks that source formats are restricted to `safetensors`, `gguf`, `hf_repo`, or `local_dir`.

Sources: [crates/magere-cli/src/manifest.rs:166-200](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/manifest.rs#L166-L200), [crates/magere-cli/src/manifest.rs:270-295](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/manifest.rs#L270-L295)

### Core Component Testing
In `magere-corinth-core`, tests focus on the mathematical validity of the `Projector` and SNN-to-ANN fusion. These tests verify:
- **Output Dimensionality**: Ensuring the projector consistently emits vectors matching `EMBEDDING_DIM`.
- **Value Bounding**: Verifying that non-spiking modes remain within `tanh` ranges [-1, 1].
- **State Management**: Confirming that `reset_membrane` effectively clears GIF membrane history.

Sources: [crates/magere-corinth-core/src/projector.rs:253-305](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/projector.rs#L253-L305)

## Linting and Static Analysis

Linting is primarily handled by `clippy`. The project uses a specific configuration to treat all warnings as errors (`-D warnings`), ensuring that technical debt and non-idiomatic code do not enter the codebase.

### Clippy and Formatting Standards
1. **Workspace Scope**: All crates within the `crates/` directory are linted simultaneously.
2. **Target Coverage**: Includes library code, binary targets, and test modules.
3. **Documentation**: Docs-only changes are encouraged to undergo the same validation if they touch module-level doc comments.

Sources: [AGENTS.md:46-47](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/AGENTS.md#L46-L47), [Cargo.toml:1-5](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/Cargo.toml#L1-L5)

### Manifest Name Conventions
Linting also extends to logical conventions within the code. For instance, the `magere-grok-process` crate enforces specific name conventions (`xai-dissect-v1`) and schema versions during parsing, returning `ManifestNameConventionMismatch` or `ManifestSchemaVersion` errors if standards are not met.

```mermaid
sequenceDiagram
    participant P as Parser
    participant B as Bytes
    participant V as Validator
    P->>B: Read manifest bytes
    P->>V: Validate schema_version
    Note over V: Must match MANIFEST_SCHEMA_VERSION (1)
    V--xP: Err if version mismatch
    P->>V: Validate name_convention
    Note over V: Must match xai-dissect-v1
    V--xP: Err if convention mismatch
    V-->>P: Success: DissectManifest
```
*Logic flow for manifest validation within the Grok processing module.*
Sources: [crates/magere-grok-process/src/manifest.rs:77-100](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-grok-process/src/manifest.rs#L77-L100)

## Summary
Rust CI and testing in `magere-brug` serve as the primary gatekeeper for SAAQ experiment integrity. By combining strict `clippy` linting with workspace-wide `cargo test` execution and containerized manifest validation, the project ensures that its artifact registry and CPU-only SNN pipeline remain robust. This rigorous approach prevents regression in the quantization recipes and maintains the reliability of the experiment tracking system.

Sources: [AGENTS.md:46-47](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/AGENTS.md#L46-L47), [README.md:27-33](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/README.md#L27-L33)


## Deployment/Infrastructure

### Docker Infrastructure

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/AGENTS.md)
- [README.md](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/README.md)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/schemas/model_manifest.schema.json)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-cli/src/manifest.rs)
- [crates/magere-corinth-core/src/types.rs](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/crates/magere-corinth-core/src/types.rs)
- [configs/models/cloud/openai-compat.json](https://github.com/rmems/magere-brug/blob/9c899f97127be87ec82e6eec2d1a70889f1b9317/configs/models/cloud/openai-compat.json)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `9c899f9` (main @ 0.1.0)*
