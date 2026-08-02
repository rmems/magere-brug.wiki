<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# Python Test Suite

The Python Test Suite within the `magere-brug` project provides a comprehensive validation and inspection framework for model quantization manifests, artifact shapes, and configuration lineups. Its primary purpose is to ensure that the metadata describing Spiking Adaptive Activity Quantization (SAAQ) experiments remains consistent, technically accurate, and compatible with the project's [Model Quantization Manifest](#manifest-system) schema.

The suite is primarily composed of `pytest`-based unit tests and specialized validation scripts designed for CI/CD integration. It covers critical areas such as manifest JSON validation, checksum verification, GGUF and Safetensors inspection, and AWQ quantization orchestration planning.

Sources: [scripts/pyproject.toml](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/pyproject.toml), [scripts/tests/test_manifest.py:1-20](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/tests/test_manifest.py#L1-L20), [README.md](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md)

## Test Configuration and Environment
The Python environment is managed via a standard project configuration specifying dependencies and test discovery rules.

### Environment Specification
The suite requires Python 3.10 or higher. Development dependencies include `pytest` (version 7.0 or greater).

| Component | Value | Description |
| :--- | :--- | :--- |
| **Project Name** | magere-brug-scripts | Name for the Python helper scripts package. |
| **Python Version** | >=3.10 | Required runtime version. |
| **Test Engine** | pytest | Primary framework for running unit tests. |
| **Test Directory** | scripts/tests | Root directory for test discovery. |

Sources: [scripts/pyproject.toml:1-20](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/pyproject.toml#L1-L20)

## Validation Logic and Framework
The test suite utilizes both unit tests and standalone scripts to enforce structural integrity across the repository's configuration files.

### Manifest Unit Testing
The `test_manifest.py` file defines several test classes to verify the core logic of manifest handling:
- **TestManifestLoading**: Ensures valid JSON structures load correctly and identifies missing required fields like `metadata`, `model`, and `source_artifact`.
- **TestChecksum**: Validates the hex string format and optional nature of checksum fields.
- **TestSourceFormats**: Confirms support for `safetensors`, `gguf`, `hf_repo`, and `local_dir` formats.

Sources: [scripts/tests/test_manifest.py:22-130](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/tests/test_manifest.py#L22-L130)

### Specialized Validation Scripts
Beyond unit tests, the suite includes focused scripts that perform deep structural checks on manifest files.

```mermaid
flowchart TD
    A[Manifest JSON] --> B{Validation Scripts}
    B --> C[check_required_fields.py]
    B --> D[check_artifact_shape.py]
    B --> E[validate_configs.py]
    C --> F{Pass/Fail}
    D --> F
    E --> F
```
*This diagram illustrates the parallel execution of specialized validation scripts against manifest files.*

- **Required Fields**: `check_required_fields.py` enforces minimum metadata (version, ID, timestamps) and model attributes (slug, architecture, parameters).
- **Artifact Shape**: `check_artifact_shape.py` verifies the internal structure of artifact objects, including hex-encoded SHA256/MD5 hashes and shard information.
- **Config Lineup**: `validate_configs.py` checks model lineup files, ensuring family values match the schema enum and verifying security flags for cloud stubs.

Sources: [scripts/check_required_fields.py:1-40](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_required_fields.py#L1-L40), [scripts/check_artifact_shape.py:1-50](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_artifact_shape.py#L1-L50), [scripts/validate_configs.py:1-60](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/validate_configs.py#L1-L60)

## Metadata Inspection and Orchestration
The test suite validates helper classes used to automate the generation of manifest entries from physical model files.

### Safetensors and GGUF Inspection
The suite tests logic that extracts technical metadata directly from model headers to prevent manual entry errors.

| Inspector | Targeted Metadata | Logic |
| :--- | :--- | :--- |
| **SafetensorsInspector** | dtypes, tensor_count, size_bytes | Reads the 8-byte header length followed by JSON metadata. |
| **GGUFInspector** | quantization, gguf_version | Infers quantization (e.g., q8_0, iq3_m) from filenames. |

Sources: [scripts/inspect_safetensors.py:14-60](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/inspect_safetensors.py#L14-L60), [scripts/tests/test_manifest.py:175-195](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/tests/test_manifest.py#L175-L195)

### AWQ Quantization Planning
Tests for the `AWQOrchestrator` ensure that quantization experiment planning generates valid manifest snippets. These snippets include planned statuses for artifacts that do not yet exist on disk.

```mermaid
sequenceDiagram
    participant P as AWQOrchestrator
    participant M as AWQManifestBuilder
    participant R as Registry
    P->>M: generate_manifest_snippet(params)
    M-->>P: Planned Manifest Snippet
    P->>R: create_awq_manifest_stub()
    Note right of R: status: "planned"
```
*Sequence showing the creation of a planned quantization entry in the registry.*

Sources: [scripts/quant_awq.py:16-80](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/quant_awq.py#L16-L80), [scripts/tests/test_manifest.py:162-173](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/tests/test_manifest.py#L162-L173)

## Summary
The Python Test Suite serves as the primary gatekeeper for the `magere-brug` artifact registry. By combining `pytest` unit tests for logic validation with specialized Python scripts for structural schema enforcement, the suite ensures that model manifests are technically sound before being utilized in SAAQ experiments. Key components include robust JSON schema validation, checksum verification, and automated metadata extraction for Safetensors and GGUF artifacts.

Sources: [scripts/tests/test_manifest.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/tests/test_manifest.py), [scripts/check_artifact_shape.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/check_artifact_shape.py), [scripts/validate_configs.py](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/scripts/validate_configs.py)

### Rust CI, Linting, and Testing

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md)
- [README.md](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/README.md)
- [crates/magere-cli/src/main.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/main.rs)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs)
- [docker-compose.yml](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/docker-compose.yml)
- [crates/magere-corinth-core/src/projector.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs)
- [crates/magere-grok-process/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-grok-process/src/manifest.rs)

</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `fe27f0e` (main @ 0.1.0)*
