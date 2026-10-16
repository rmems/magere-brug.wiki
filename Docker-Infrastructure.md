# Docker Infrastructure

The Docker infrastructure within `magere-brug` serves as the deployment and packaging layer for the **Spiking Adaptive Activity Quantization (SAAQ) lab**. Its primary purpose is to provide a consistent environment for the artifact registry, manifest system, and CPU-only SNN validation components. By containerizing these services, the project ensures that quantization experiments—specifically for Mixture-of-Experts (MoE) and Spiking Neural Network (SNN) models—remain reproducible across different hardware targets, ranging from local CPU validation to handoffs for neuromorphic inference.

This infrastructure encapsulates the logic for managing model metadata, tracking SAAQ experiment recipes, and providing calibration configurations. While the lab itself focuses on CPU-based validation via `magere-corinth-core`, the Docker setup is designed to interface with broader neuromorphic inference pipelines, such as `myelin-accelerator` and the `agoge-forger` training framework.

Sources: [AGENTS.md:3-10](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md#L3-L10), [README.md:3-10](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/README.md#L3-L10)

## What the Dockerfile builds (at `710b50b`)

| Stage | Base | What happens |
|-------|------|--------------|
| `builder` | `rust:latest` | Copies `Cargo.toml`, `Cargo.lock`, `crates/`, `schemas/`, `configs/`, `manifests/`, `scripts/`; runs `cargo build --workspace --release --locked` |
| `runtime` | `debian:bookworm-slim` | Installs `ca-certificates`, `python3`, `python3-pip`; copies the `magere` and `magere-bridge` binaries to `/usr/local/bin/`; copies `schemas/`, `configs/`, `manifests/`, `scripts/` to `/app`; `pip3 install jsonschema`; pre-creates `/app/artifacts` owned by `appuser`; runs as `appuser` with `ENTRYPOINT ["magere"]` |

`docker-compose.yml` defines three services on the `runtime` target: `validate-manifests` (`magere validate manifests/examples/deepseek-coder-v2-lite.json`), `validate-configs` (entrypoint overridden to `python3 scripts/validate_configs.py configs/models/batch-a-gguf-routing.json`), and `shell` (bash, repo mounted at `/app`).

`docker.yml` builds the image on pushes to `main`, `v*` tags and PRs, and pushes to `ghcr.io` except on pull requests.

> **Known gaps (from reading the code):**
> - The runtime stage copies no `Cargo.lock` or `.git`, which is what the recipe resolver uses as the repository-root marker. Without one, references are searched only in the recipe's own directory, so `magere recipe validate` / `magere run-saaq configs/recipes/saaq-example.json` fail inside the image with "could not be resolved to a file on disk". The Dockerfile comment says that command works in the image. (Reproduced by copying the same four directories into a marker-less directory; not run in a real container.)
> - `docs/DOCKER.md` shows `docker run --rm magere-brug python3 scripts/validate_configs.py …`. Because the entrypoint is `magere`, that runs `magere python3 …`; use `--entrypoint python3` (as `docker-compose.yml` does).

Sources: [Dockerfile](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/Dockerfile), [docker-compose.yml](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/docker-compose.yml), [.github/workflows/docker.yml](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/.github/workflows/docker.yml), [docs/DOCKER.md](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/docs/DOCKER.md), [crates/magere-cli/src/recipe/resolve.rs:35-42](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/resolve.rs#L35-L42)

## Service Architecture and Lifecycle

The infrastructure is built to support the lifecycle of a model quantization experiment, starting from source artifact registration to the generation of specialized kernels for neuromorphic hardware. The environment orchestrates the interaction between the Rust-based CLI tools and the Python-based quantization orchestration scripts.

### Component Relationship
The following diagram illustrates how the Docker-based infrastructure facilitates the flow from raw model checkpoints to validated SAAQ artifacts.

```mermaid
flowchart TD
    IMG["Docker image (runtime stage)"] --> CLI["magere binary (magere-cli)"]
    CLI --> Validate["magere validate (manifests)"]
    CLI --> Register["magere register / recipe apply"]
    CLI --> SAAQ["magere run-saaq"]
    SAAQ --> Corinth["magere-corinth-core (CPU-only)"]
    Corinth --> Out["latent_telemetry.csv + run_manifest.json"]
    Register --> Handoff["combine-for-AI handoff JSON"]
    CLI --> Pack["magere pack-goz1 (PR #23)"]
    Pack --> GOZ1["skeleton GOZ1 shell + manifest (status: planned)"]
```
Manifests record artifact states (`planned`, `running`, `success`, `failed`, `skipped`); nothing in the image changes those states automatically. Since PR #23 (`80e3eec`) the `magere` binary the image ships includes `pack-goz1`, which links the GPL-3.0-or-later `magere-grok-process`; the PR asks for a licensing decision before a release or Docker image ships, and none is recorded yet. Its packs are placeholder shells written with `status: planned` (see [GOZ1 Manifests](GOZ1-Manifests#running-a-pack-magere-pack-goz1)).
Sources: [schemas/model_manifest.schema.json:173-180](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/schemas/model_manifest.schema.json#L173-L180), [crates/magere-cli/src/manifest.rs:250-285](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs#L250-L285)

## Manifest and Metadata Management

A critical role of the infrastructure is enforcing the `Model Quantization Manifest` schema. This ensures that every containerized experiment has a verifiable record of its architecture, parameter counts, and quantization method.

### Supported Model Families and Architectures
The infrastructure supports both `dense` and `moe` (Mixture-of-Experts) architectures. The manifest system specifically tracks MoE layouts, including expert counts and routing strategies.

| Model Family | Slugs / Identifiers | Architecture Support |
| :--- | :--- | :--- |
| **Olmoe** | `olmoe` | MoE |
| **Gemma** | `gemma` | Dense / MoE |
| **Llama** | `llama`, `llama_moe` | Dense / MoE |
| **Grok** | `grok` | MoE |
| **Deepseek** | `deepseek` | MoE |
| **Zaya** | `zaya` | Dense |

Sources: [schemas/model_manifest.schema.json:54-94](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/schemas/model_manifest.schema.json#L54-L94), [crates/magere-corinth-core/src/types.rs:12-45](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/types.rs#L12-L45)

### Validation Logic
The Rust-based `magere-cli` (inside the container) performs strict validation on manifests before they are registered in the registry.

```mermaid
sequenceDiagram
    participant User
    participant CLI as magere-cli
    participant FS as File System
    
    User->>CLI: magere validate <manifest.json>
    CLI->>FS: Read manifest
    CLI->>CLI: Check schema_version (>=1)
    CLI->>CLI: Verify RFC3339 timestamps
    CLI->>CLI: Validate architecture (dense/moe)
    alt is MoE
        CLI->>CLI: Ensure moe_layout exists
    end
    CLI-->>User: Validation Success/Error
```
Sources: [crates/magere-cli/src/manifest.rs:149-180](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs#L149-L180), [crates/magere-cli/src/main.rs:94-104](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/main.rs#L94-L104)

## Execution Targets and Compatibility

The Docker environment is configured to handle different execution targets, distinguishing between local CPU-only validation and cloud-hosted model stubs.

### Local vs. Cloud Targets
Models are classified into two primary targets to determine how the infrastructure should handle their execution:
*   **Local:** Executed within the `magere-brug` environment using `magere-corinth-core`.
*   **Cloud:** Delegate execution to external providers (e.g., `openai-compat` stubs). The infrastructure records these candidates but requires environment variables (e.g., `OPENAI_API_KEY`) for activation.

Sources: [crates/magere-corinth-core/src/types.rs:188-196](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/types.rs#L188-L196), [configs/models/cloud/openai-compat.json:7-25](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/configs/models/cloud/openai-compat.json#L7-L25)

### Backend Support Matrix
The infrastructure tracks compatibility across multiple quantization and inference backends:
*   **safetensors:** The primary source format for dense and MoE weights.
*   **gguf:** Used for local routing targets and SAAQ experiments.
*   **ternary/goz1:** Pack formats tracked for generated artifacts (AWQ/GPTQ removed).
*   **myelin_accelerator:** The target for SAAQ, ternary, and binary kernel types.

Sources: [schemas/model_manifest.schema.json:200-260](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/schemas/model_manifest.schema.json#L200-L260), [crates/magere-corinth-core/src/types.rs:72-82](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/types.rs#L72-L82)

## SAAQ Validation Pipeline

The infrastructure hosts `magere-corinth-core`, which provides the telemetry-oriented abstraction for SAAQ validation. It captures hardware metrics (GPU temperature, power) to seed deterministic spike patterns for SNN simulations.

### Telemetry and Experiment Tracking
Experiments are defined by their `saaq_version` and `telemetry_source`. The system tracks metrics such as:
*   **Expert Utilization:** The percentage of MoE experts used during inference.
*   **Entropy Score:** The routing diversity of the model.
*   **Load Balance Score:** How evenly tasks are distributed across experts.

Sources: [schemas/model_manifest.schema.json:398-412](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/schemas/model_manifest.schema.json#L398-L412), [crates/magere-corinth-core/src/types.rs:56-65](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/types.rs#L56-L65)

## Conclusion

The `magere-brug` Docker infrastructure provides a standardized lab environment for quantization experiments. By strictly enforcing manifest schemas and providing a bridge between local CPU validation and downstream neuromorphic acceleration, it serves as the foundational registry for SAAQ research. Its design emphasizes reproducibility, enabling developers to track the complete lineage of an artifact from a high-precision source to a hardware-specific quantized model.


---

*Last updated: 2026-10-16*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `80e3eec` (main @ 0.1.0; pack-goz1 note from PR #23). Page body first mirrored from the Cubic AI Wiki export (`rmems-magere-brug-wiki-v1.md`); statements re-checked and source links pinned to `710b50b`.*
