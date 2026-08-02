<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# Cloud Model Integration

Cloud Model Integration in `magere-brug` allows the Spiking Adaptive Activity Quantization (SAAQ) lab to include models that cannot be executed locally within experiment manifests. These models delegate execution to cloud-based providers such as NVIDIA NIM (NVCF), Google Cloud Vertex AI, or OpenAI-compatible backends (vLLM, LiteLLM).

The integration primarily serves as a metadata registry for recording candidate models in experiment manifests and ensuring "fail-fast" behavior during runtime if required cloud environment variables are missing. While many entries are currently documentation-only stubs, the system defines a rigorous structure for provider requirements and security validation.

Sources: [crates/magere-corinth-core/src/types.rs:160-166](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs#L160-L166), [AGENTS.md:5-9](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L5-L9), [configs/models/cloud/openai-compat.json:4-10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/configs/models/cloud/openai-compat.json#L4-L10)

## Architecture and Data Structures

The core of the cloud integration is the `CloudModelSpec` structure, which defines how a remote model is represented within the SAAQ pipeline. Models are classified by their architecture (Dense or MoE) and their execution target (Cloud).

### Model Representation

```mermaid
classDiagram
    class CloudModelSpec {
        +String slug
        +Option~ModelFamily~ family
        +String cloud_model_id
        +String source_url
        +ModelTarget target
        +ModelArchitectureClass architecture
        +String active_params
        +String total_params
        +String provider_format
        +Vec~String~ required_env_vars
        +cloud_provider_available() bool
    }
    class ModelTarget {
        <<enumeration>>
        Local
        Cloud
    }
    class ModelArchitectureClass {
        <<enumeration>>
        Dense
        Moe
    }
    CloudModelSpec --> ModelTarget
    CloudModelSpec --> ModelArchitectureClass
```
This diagram illustrates the metadata structure used to track cloud models and verify environment readiness.
Sources: [crates/magere-corinth-core/src/types.rs:167-194](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs#L167-L194)

### Data Fields Summary

| Field | Type | Description |
| :--- | :--- | :--- |
| `slug` | String | Directory-safe identifier for artifact paths. |
| `cloud_model_id` | String | The provider-specific model ID (e.g., `nvidia/nemotron-nano-4b`). |
| `provider_format` | String | Expected runtime format (e.g., `nvcf-nim`, `openai-compat`, `vertex-ai`). |
| `required_env_vars` | Vec\<String\> | Environment variables required for execution (e.g., API keys). |
| `target` | Enum | Set to `cloud` for integrated remote models. |

Sources: [crates/magere-corinth-core/src/types.rs:172-192](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs#L172-L192), [configs/models/cloud/openai-compat.json:14-23](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/configs/models/cloud/openai-compat.json#L14-L23)

## Provider Integrations

The system supports multiple cloud backends, each defined via JSON configuration files acting as stubs for planned or active integrations.

### Supported Backends

| Provider | Format Identifier | Required Environment Variables |
| :--- | :--- | :--- |
| NVIDIA NIM | `nvcf-nim` | `NVCF_API_KEY`, `NVCF_FUNCTION_ID` |
| OpenAI Compatible | `openai-compat` | `OPENAI_API_KEY`, `OPENAI_API_BASE` |
| Google Vertex AI | `vertex-ai` | `GOOGLE_APPLICATION_CREDENTIALS`, `GCP_PROJECT_ID` |

Sources: [configs/models/cloud/nvcf-nim.json:1-10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/configs/models/cloud/nvcf-nim.json#L1-L10), [configs/models/cloud/openai-compat.json:1-15](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/configs/models/cloud/openai-compat.json#L1-L15), [configs/models/cloud/vertex-ai.json:1-25](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/configs/models/cloud/vertex-ai.json#L1-L25)

### Validation Logic

The `validate_configs.py` script enforces security and structural integrity for cloud stubs. It ensures that disabled stubs do not claim to require secrets, preventing false-positive credential checks in downstream tooling.

```mermaid
flowchart TD
    Start[Validate Config] --> IsCloud{Is Cloud Path?}
    IsCloud -- Yes --> CheckSec[Check Security Fields]
    CheckSec --> Enabled{enabled == true?}
    Enabled -- Yes --> Error[Fail: Stubs must be disabled]
    Enabled -- No --> DisabledStub{Is Disabled Stub?}
    DisabledStub -- Yes --> RequireSec{requires_secrets == true?}
    RequireSec -- Yes --> Error2[Fail: Disabled stubs must not require secrets]
    RequireSec -- No --> Pass[Validation Pass]
    IsCloud -- No --> Generic[Standard JSON Validation]
```
This flow represents the security assertions made during the build and validation phase for cloud configuration files.
Sources: [scripts/validate_configs.py:100-145](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/validate_configs.py#L100-L145)

## Environment and Security

The `CloudModelSpec` implements an availability check that verifies the presence of mandatory credentials before attempting to delegate execution.

```rust
impl CloudModelSpec {
    pub fn cloud_provider_available(&self) -> bool {
        self.required_env_vars
            .iter()
            .all(|var| std::env::var(var).is_ok_and(|v| !v.is_empty()))
    }
}
```
Sources: [crates/magere-corinth-core/src/types.rs:196-202](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs#L196-L202)

### Security Constraints
1. **Requires Secrets:** Active cloud configurations must have `requires_secrets: true` unless they are local providers (e.g., `local-vllm`).
2. **Environment Isolation:** Credential values themselves never appear in manifests or artifacts; only the variable names are recorded.
3. **Documentation Stubs:** Stubs are globally disabled (`enabled: false`) and marked as `stub: true` to prevent unintended activation.

Sources: [scripts/validate_configs.py:126-145](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/validate_configs.py#L126-L145), [configs/models/cloud/openai-compat.json:2-10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/configs/models/cloud/openai-compat.json#L2-L10)

## Summary

Cloud Model Integration provides a standardized framework for incorporating remote compute resources into SAAQ experiments. By leveraging a strict metadata schema and automated validation scripts, the project maintains a clear registry of cloud-hosted models while ensuring that execution only proceeds when the necessary environment configurations and security prerequisites are satisfied.

### Local Inference Compatibility

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [configs/models/cloud/local-llamacpp.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/configs/models/cloud/local-llamacpp.json)
- [configs/models/cloud/local-vllm.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/configs/models/cloud/local-vllm.json)
- [crates/magere-corinth-core/src/types.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs)
- [configs/models/batch-a-gguf-routing.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/configs/models/batch-a-gguf-routing.json)
- [AGENTS.md](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `fe27f0e` (main @ 0.1.0)*
