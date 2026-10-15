# Rust CI, Linting, and Testing

The `magere-brug` project implements a strict validation and testing pipeline to ensure the integrity of the Spiking Adaptive Activity Quantization (SAAQ) lab. As a registry and validation suite for MoE (Mixture of Experts) and SNN (Spiking Neural Network) experiments, the project relies on Rust's toolchain to enforce code quality, structural correctness of manifests, and mathematical accuracy of neuromorphic components.

The CI and testing scope includes model manifest validation through the `magere-cli`, unit testing of CPU-only SNN pipeline components in `magere-corinth-core`, and automated linting using standard Rust utilities. This ensures that artifact tracking and quantization recipes remain consistent before being handed off to accelerated backends.

Sources: [AGENTS.md:1-12](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md#L1-L12), [README.md:1-14](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/README.md#L1-L14)

## Continuous Integration Workflow

The project utilizes a standard Rust CI workflow designed to catch errors before code is merged into the `main` branch. This workflow is enforced through pull requests and involves three primary stages: formatting, linting, and workspace-wide testing.

### GitHub Actions workflows (as of `710b50b`)
| Workflow file | Name | Trigger | Steps |
|---------------|------|---------|-------|
| `ci.yml` | CI — Rust + Python Sanity | push to `main` / `feature/**`, PR to `main` | `dtolnay/rust-toolchain@stable` (rustfmt, clippy) → `cargo fmt --check` → `cargo clippy --workspace --all-targets -- -D warnings` → `cargo test --workspace --verbose`; Python job: `uv sync --extra dev` + `uv run pytest tests/ -v` in `scripts/` |
| `manifest-validate.yml` | Manifest Validate | PR to `main` | `cargo build --release -p magere-cli`, then manifest, recipe, model-config and cloud-stub validation (see [Configuration Validation Pipeline](Configuration-Validation-Pipeline)); `permissions: contents: read` |
| `docs-check.yml` | Docs Check | PR to `main` | Repo hygiene: required files, personal-path scan, schema JSON validity |
| `docker.yml` | Docker Build & Push | push to `main`, `v*` tags, PR to `main` | Buildx build of the Dockerfile; pushes to `ghcr.io` except on pull requests |
| `vultr-smoke.yml` | Vultr Smoke — Manual Only | `workflow_dispatch` | Builds `magere-cli`, checks runner scripts, optional dry-run manifest smoke test |

The toolchain is floating stable: there is no `rust-toolchain` file or `rust-version`, and the Dockerfile builder uses `rust:latest`. PR #22 (`710b50b`) added `#[allow(clippy::approx_constant)]` on the projector's truncated golden-ratio seed so `cargo clippy -D warnings` stays green on newer stable toolchains.

At `710b50b`, `cargo test --workspace` passes locally with rustc 1.98.1: 160 tests in `magere-cli`, 31 in `magere-corinth-core`, 10 in `magere-grok-process`, plus 1 doctest.

Sources: [.github/workflows/ci.yml](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/.github/workflows/ci.yml), [.github/workflows/manifest-validate.yml](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/.github/workflows/manifest-validate.yml), [.github/workflows/docker.yml](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/.github/workflows/docker.yml), [.github/workflows/vultr-smoke.yml](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/.github/workflows/vultr-smoke.yml), [Dockerfile](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/Dockerfile)

### Local command suite (AGENTS.md)
`AGENTS.md` asks contributors to run:

| Command | Purpose | Scope |
|:---|:---|:---|
| `cargo fmt` | Enforces consistent code style | Entire Workspace |
| `cargo clippy --workspace --all-targets -- -D warnings` | Static analysis to catch common mistakes and enforce idioms | All targets with warnings treated as errors |
| `cargo test --workspace` | Executes all unit and integration tests | Entire Workspace |

Sources: [AGENTS.md:46-47](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md#L46-L47), [README.md:27-30](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/README.md#L27-L30)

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
Sources: [docker-compose.yml:1-30](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/docker-compose.yml#L1-L30)

## Testing Architecture

Testing is distributed across the workspace, with a focus on two critical areas: the CLI manifest registry and the core spiking neural network logic.

### Manifest and Registry Testing
The `magere-cli` crate includes comprehensive tests for its `Manifest` struct. These tests verify the ability to load, parse, and validate complex JSON structures against the internal schema, ensuring that required fields (like `model.slug` and `source_artifact.format`) are present and valid.

Key validation logic tested:
- **Schema Versioning**: Ensures `schema_version >= 1`.
- **Architectural Constraints**: Validates that MoE models include a `moe_layout`.
- **Format Verification**: Checks that source formats are restricted to `safetensors`, `gguf`, `hf_repo`, or `local_dir`.

Sources: [crates/magere-cli/src/manifest.rs:166-200](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs#L166-L200), [crates/magere-cli/src/manifest.rs:270-295](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs#L270-L295)

### Core Component Testing
In `magere-corinth-core`, tests focus on the mathematical validity of the `Projector` and SNN-to-ANN fusion. These tests verify:
- **Output Dimensionality**: Ensuring the projector consistently emits vectors matching `EMBEDDING_DIM`.
- **Value Bounding**: Verifying that non-spiking modes remain within `tanh` ranges [-1, 1].
- **State Management**: Confirming that `reset_membrane` effectively clears GIF membrane history.

Sources: [crates/magere-corinth-core/src/projector.rs:255-307](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/projector.rs#L255-L307)

## Linting and Static Analysis

Linting is primarily handled by `clippy`. The project uses a specific configuration to treat all warnings as errors (`-D warnings`), ensuring that technical debt and non-idiomatic code do not enter the codebase.

### Clippy and Formatting Standards
1. **Workspace Scope**: All crates within the `crates/` directory are linted simultaneously.
2. **Target Coverage**: Includes library code, binary targets, and test modules.
3. **Documentation**: Docs-only changes are encouraged to undergo the same validation if they touch module-level doc comments.

Sources: [AGENTS.md:46-47](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md#L46-L47), [Cargo.toml:1-5](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/Cargo.toml#L1-L5)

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
Sources: [crates/magere-grok-process/src/manifest.rs:77-100](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-grok-process/src/manifest.rs#L77-L100)

## Summary
Rust CI and testing in `magere-brug` serve as the primary gatekeeper for SAAQ experiment integrity. By combining strict `clippy` linting with workspace-wide `cargo test` execution and containerized manifest validation, the project ensures that its artifact registry and CPU-only SNN pipeline remain robust. This rigorous approach prevents regression in the quantization recipes and maintains the reliability of the experiment tracking system.

Sources: [AGENTS.md:46-47](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md#L46-L47), [README.md:27-33](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/README.md#L27-L33)


## Deployment/Infrastructure

### Docker Infrastructure

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md)
- [README.md](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/README.md)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/schemas/model_manifest.schema.json)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs)
- [crates/magere-corinth-core/src/types.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/types.rs)
- [configs/models/cloud/openai-compat.json](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/configs/models/cloud/openai-compat.json)
</details>


---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `710b50b` (main @ 0.1.0). Page body first mirrored from the Cubic AI Wiki export (`rmems-magere-brug-wiki-v1.md`); statements re-checked and source links pinned to `710b50b`.*
