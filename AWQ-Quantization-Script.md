<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# AWQ Quantization Script

The **AWQ Quantization Script** (`scripts/quant_awq.py`) serves as the orchestration layer for Activation-aware Weight Quantization (AWQ) experiments within the `magere-brug` project. Its primary role is to coordinate quantization runs, track experiment results, and generate manifest stubs that integrate with the broader model registry and artifact tracking system. Sources: [scripts/quant_awq.py:1-10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/quant_awq.py#L1-L10), [AGENTS.md:6-10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L6-L10)

Within the Spiking Adaptive Activity Quantization (SAAQ) lab context, this script acts as a bridge between raw model artifacts (e.g., Safetensors or GGUF) and the prepared experiments used for neuromorphic inference validation. Sources: [README.md:3-6](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md#L3-L6), [AGENTS.md:12-18](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L12-L18)

## Core Architecture and Components

The script is structured around two primary classes that handle the planning and metadata generation for AWQ tasks.

### AWQOrchestrator
The `AWQOrchestrator` manages the lifecycle of a quantization experiment. It handles the initialization of output directories and the planning of calibration runs. Sources: [scripts/quant_awq.py:15-18](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/quant_awq.py#L15-L18)

| Method | Purpose | Key Parameters |
|:-------|:--------|:---------------|
| `__init__` | Initializes orchestrator with model and output paths. | `model_path`, `output_dir` |
| `create_awq_manifest_stub` | Generates a JSON-compatible dictionary for a "planned" artifact. | `model_slug`, `quantization_bits`, `group_size` |
| `plan_quantization_run` | Defines the specific parameters for a run, including calibration data. | `calibration_dataset`, `calibration_samples` |
| `update_status` | Transitions the run through states: `planned`, `running`, `success`, `failed`. | `status`, `error` |

Sources: [scripts/quant_awq.py:20-80](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/quant_awq.py#L20-L80)

### AWQManifestBuilder
A utility class used to generate standardized manifest snippets. These snippets ensure that AWQ artifacts adhere to the project's global schema, facilitating downstream benchmarking and registry integration. Sources: [scripts/quant_awq.py:83-85](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/quant_awq.py#L83-L85), [scripts/tests/test_manifest.py:207-220](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/tests/test_manifest.py#L207-L220)

```mermaid
flowchart TD
    A[AWQManifestBuilder] --> B[generate_manifest_snippet]
    B --> C{Manifest Structure}
    C --> D[model Metadata]
    C --> E[source_artifact Data]
    C --> F[generated_artifact Stub]
    C --> G[quantization Params]
    C --> H[backend_compatibility]
```
The diagram shows how the `AWQManifestBuilder` aggregates various model and quantization properties into a structured manifest snippet. Sources: [scripts/quant_awq.py:87-120](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/quant_awq.py#L87-L120)

## Data Flow and Integration

The script interacts with the `magere-brug` manifest system, which defines how models are tracked. AWQ quantization is treated as a specific method within the `quantization` block of the manifest.

### Quantization Configuration
The script populates the `quantization` and `generated_artifact` fields as defined in the project's JSON schema. Sources: [schemas/model_manifest.schema.json:237-268](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L237-L268)

| Field | Description | AWQ Specifics |
|:------|:------------|:--------------|
| `method` | The quantization algorithm used. | Set to `awq`. |
| `bits` | Target bit width for weights. | Typically `4` or `8`. |
| `group_size` | Channel-wise quantization group size. | Default is `128`. |
| `status` | The current state of the artifact. | Starts as `planned`. |

Sources: [scripts/quant_awq.py:48-52](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/quant_awq.py#L48-L52), [manifests/examples/redpajama-incite-7b-chat.json:33-37](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/manifests/examples/redpajama-incite-7b-chat.json#L33-L37)

### Execution Sequence
The following sequence illustrates how the orchestrator prepares for a quantization run:

```mermaid
sequenceDiagram
    participant User
    participant Orchestrator as AWQOrchestrator
    participant OS as Filesystem
    User->>Orchestrator: init(model_path, output_dir)
    Orchestrator->>OS: mkdir(output_dir)
    User->>Orchestrator: plan_quantization_run(dataset)
    Orchestrator-->>User: Return Run Plan (JSON)
    User->>Orchestrator: create_awq_manifest_stub()
    Orchestrator-->>User: Return Manifest Snippet
```
The diagram depicts the initialization and planning phases where the orchestrator prepares the environment and generates the necessary configuration metadata. Sources: [scripts/quant_awq.py:20-70](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/quant_awq.py#L20-L70), [scripts/quant_awq.py:126-135](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/quant_awq.py#L126-L135)

## Validation and Manifest Linkage

Generated AWQ snippets are designed to be validated by the `magere-cli` (written in Rust) or the Python test suite. The `Manifest` struct in the Rust core validates that when the format is `awq`, the required metadata is present. Sources: [crates/magere-cli/src/manifest.rs:200-225](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L200-L225), [scripts/tests/test_manifest.py:21-40](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/tests/test_manifest.py#L21-L40)

### Example AWQ Manifest Entry
A typical entry generated by the script or stored in the registry includes source paths and backend support status:
- **Source**: Safetensors or GGUF files.
- **Backend Compatibility**: AWQ support is marked as `planned` or `proven` for compatibility with tools like the `myelin-accelerator`.
Sources: [manifests/examples/redpajama-incite-7b-chat.json:40-55](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/manifests/examples/redpajama-incite-7b-chat.json#L40-L55), [schemas/model_manifest.schema.json:296-308](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json#L296-L308)

## Summary
The AWQ Quantization Script provides the necessary orchestration to include AWQ-based models in the SAAQ laboratory. By standardizing the creation of "planned" artifacts and calibration parameters, it enables consistent experiment tracking from model registry through to neuromorphic hardware validation. Sources: [AGENTS.md:20-25](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L20-L25), [scripts/quant_awq.py:5-8](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/quant_awq.py#L5-L8)

### GGUF Registration Tool

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [scripts/register_gguf.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/register_gguf.py)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/schemas/model_manifest.schema.json)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs)
- [scripts/tests/test_manifest.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/tests/test_manifest.py)
- [scripts/check_required_fields.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_required_fields.py)
- [AGENTS.md](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md)

</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `fe27f0e` (main @ 0.1.0)*
