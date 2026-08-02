<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# Local Inference Compatibility

Local Inference Compatibility within the `magere-brug` project defines the framework and configuration required to execute Large Language Models (LLMs) and Spiking Neural Networks (SNNs) on local hardware. This system primarily facilitates Spiking Adaptive Activity Quantization (SAAQ) experiments and validation by providing structured stubs for local inference engines and a robust manifest system to track artifact compatibility.

The project differentiates between local execution—handled by CPU-only SNN pipeline components—and cloud delegation. Local compatibility is managed through model manifests that specify backend support status, artifact formats (such as GGUF), and specific provider configurations for tools like `llama.cpp` and `vLLM`.

Sources: [AGENTS.md:5-15](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L5-L15), [crates/magere-corinth-core/src/types.rs:150-155](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs#L150-L155), [README.md:1-10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L1-L10)

## Local Execution Architecture

Local inference is structured around two primary paths: native SNN validation via the `magere-corinth-core` crate and local LLM server stubs. While the project focuses on CPU-only validation for quantization experiments, it provides configuration for external local backends.

### Model Target Classification
Models are categorized by their execution target, where `local` indicates hardware controlled by the user and `cloud` indicates delegated execution. Local models are verified for availability based on the presence of required environment variables or local artifact paths.

```mermaid
flowchart TD
    A[Model Manifest] --> B{Target Type}
    B -- local --> C[Local Provider]
    B -- cloud --> D[Cloud Provider]
    
    C --> C1[llama.cpp]
    C --> C2[vLLM]
    C --> C3[magere-corinth-core]
    
    C1 --> E[Local Artifacts .gguf]
    C2 --> F[Local Artifacts .safetensors]
    C3 --> G[SAAQ Validation]
```
The diagram shows the routing of model execution based on the target type defined in the system metadata.
Sources: [crates/magere-corinth-core/src/types.rs:141-155](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs#L141-L155), [configs/models/cloud/local-llamacpp.json:1-10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/configs/models/cloud/local-llamacpp.json#L1-L10)

## Supported Local Backends

The project defines compatibility profiles for several local inference providers. These are categorized by their `provider_format` and `api_base` configurations.

### 1. llama.cpp Compatibility
Compatibility with `llama.cpp` is centered on the GGUF format. Configuration stubs define the `api_base` (typically `http://localhost:8080`) and specific GGUF paths required for execution.

| Parameter | Value / Description |
|-----------|---------------------|
| Provider Format | `llamacpp` |
| Primary Artifact | `.gguf` |
| Status | Planned / Stub |
| Typical Port | 8080 |

Sources: [configs/models/cloud/local-llamacpp.json:10-30](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/configs/models/cloud/local-llamacpp.json#L10-L30), [configs/models/batch-a-gguf-routing.json:10-25](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/configs/models/batch-a-gguf-routing.json#L10-L25)

### 2. vLLM Compatibility
For development and testing, `vLLM` stubs are used to represent local OpenAI-compatible API servers. These typically target models in `safetensors` or `vllm` specific formats.

| Parameter | Value / Description |
|-----------|---------------------|
| Provider Format | `vllm` |
| API Base | `http://localhost:8000/v1` |
| Status | Planned |

Sources: [configs/models/cloud/local-vllm.json:1-20](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/configs/models/cloud/local-vllm.json#L1-L20)

## Artifact and Manifest Structure

The `Manifest` struct and the accompanying JSON schema define the source of truth for local compatibility. A model is considered compatible if its `source_artifact` matches the requirements of a local backend.

### Backend Compatibility Matrix
Each manifest includes a `backend_compatibility` object that tracks the status of various formats.

```mermaid
classDiagram
    class Manifest {
        +Metadata metadata
        +ModelInfo model
        +Artifact source_artifact
        +BackendCompatibility backend_compatibility
    }
    class BackendStatus {
        +bool supported
        +String status
        +Vec~String~ kernel_types
    }
    Manifest "1" *-- "1" BackendStatus : contains
```
The class diagram represents the relationship between a model manifest and its backend support status.
Sources: [crates/magere-cli/src/manifest.rs:7-20](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L7-L20), [schemas/model_manifest.schema.json:285-350](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L285-L350)

### Compatibility Status Definitions
The system uses specific strings to track the maturity of a local backend's support for a model:
*   **proven**: Verified to work in the local environment.
*   **testing**: Currently undergoing local validation.
*   **planned**: Intended for future local support.
*   **not_applicable**: Format or backend is incompatible with the model architecture.

Sources: [schemas/model_manifest.schema.json:295-310](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L295-L310), [crates/magere-cli/src/manifest.rs:107-115](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L107-L115)

## Local Configuration Elements

Local inference requires specific metadata defined in the `ModelConfig` and `CloudModelSpec` (which, despite its name, handles local targets as well).

```rust
// crates/magere-corinth-core/src/types.rs:114-125
pub struct ModelConfig {
    pub checkpoint_path: String,
    pub checkpoint_format: CheckpointFormat,
    pub model_family: Option<ModelFamily>,
    pub gpu_synapse_tensor_name: String,
    pub num_experts: usize,
    pub routing_mode: RoutingMode,
}
```
Sources: [crates/magere-corinth-core/src/types.rs:114-125](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs#L114-L125)

### Artifact Validation Logic
The `magere-cli` provides validation to ensure local artifacts are correctly formatted before inference. Valid local source formats include `safetensors`, `gguf`, `hf_repo`, and `local_dir`.

```mermaid
sequenceDiagram
    participant CLI as magere-cli
    participant M as Manifest
    participant L as Local Filesystem
    CLI->>M: Load from File
    M->>M: Validate schema_version
    M->>M: Check source_artifact.format
    CLI->>L: Verify Checksum (Verify command)
    L-->>CLI: Success/Failure
```
The sequence diagram illustrates the validation workflow for local model artifacts.
Sources: [crates/magere-cli/src/manifest.rs:140-180](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L140-L180), [crates/magere-cli/src/main.rs:25-50](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs#L25-L50)

## Conclusion
Local Inference Compatibility in `magere-brug` is a manifest-driven system that prepares artifacts for SAAQ experiments. By standardizing backend status and providing configuration stubs for local servers like `llama.cpp` and `vLLM`, the project ensures that quantization recipes can be validated against a consistent local environment before deployment.

Sources: [AGENTS.md:1-10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L1-L10), [README.md:1-5](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L1-L5)

### Batch Routing and File Systems

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [configs/models/batch-a-gguf-routing.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/configs/models/batch-a-gguf-routing.json)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs)
- [manifests/examples/redpajama-incite-7b-chat.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/manifests/examples/redpajama-incite-7b-chat.json)
- [configs/models/cloud/openai-compat.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/configs/models/cloud/openai-compat.json)
- [crates/magere-cli/src/main.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `fe27f0e` (main @ 0.1.0)*
