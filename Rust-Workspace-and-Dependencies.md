# Rust Workspace and Dependencies

## Introduction

The `magere-brug` project is structured as a Rust workspace, serving as a Spiking Adaptive Activity Quantization (SAAQ) lab. It manages an artifact registry, manifest systems, and CPU-only Spiking Neural Network (SNN) validation components used for tracking and preparing quantization experiments for Mixture-of-Experts (MoE) models.

The workspace architecture promotes modularity by separating the Command Line Interface (CLI), core SNN logic, and specialized model processing (such as Grok-1 logic) into distinct crates. This design ensures that shared dependencies are managed centrally at the workspace level while allowing individual crates to define their specific requirements.

Sources: [README.md:1-5](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/README.md#L1-L5), [AGENTS.md:5-10](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md#L5-L10), [Cargo.toml:1-5](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/Cargo.toml#L1-L5)

## Workspace Structure

The project utilizes a standard Rust workspace layout where all internal crates are located within the `crates/` directory. The root configuration defines the workspace members and common package metadata shared across the ecosystem.

```mermaid
flowchart TD
    Root[magere-brug Workspace] --> CLI[magere-cli]
    Root --> Bridge[magere-bridge]
    Root --> Core[magere-corinth-core]
    Root --> Grok[magere-grok-process]
    
    subgraph Crates
        CLI
        Bridge
        Core
        Grok
    end
    
    subgraph Purpose
        CLI_P[Manifest & Registry CLI]
        Bridge_P[Schema & Bridge Logic]
        Core_P[CPU SNN Components]
        Grok_P[Grok-1 Quantization]
    end
    
    CLI --- CLI_P
    Bridge --- Bridge_P
    Core --- Core_P
    Grok --- Grok_P
```
The diagram above illustrates the relationship between the workspace root and its constituent crates, each serving a specific role in the SAAQ pipeline.

Sources: [Cargo.toml:1-12](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/Cargo.toml#L1-L12), [README.md:12-20](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/README.md#L12-L20), [AGENTS.md:12-25](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md#L12-L25)

### Core Workspace Configuration

The root `Cargo.toml` defines the workspace members and uses `resolver = "3"`. It also establishes a `[workspace.package]` section to centralize ownership and licensing information.

| Field | Value |
| :--- | :--- |
| Version | 0.1.0 |
| Edition | 2024 |
| License | Apache-2.0 OR MIT |
| Repository | https://github.com/rmems/magere-brug |

Sources: [Cargo.toml:1-12](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/Cargo.toml#L1-L12)

## Dependency Management

Dependencies are managed using a hybrid approach: common libraries are defined in the root `[workspace.dependencies]` table and inherited by sub-crates, while crate-specific libraries are defined within individual `Cargo.toml` files.

### Workspace-Level Dependencies
The root `[workspace.dependencies]` table pins these versions. Only `magere-corinth-core`, `magere-grok-process` and `magere-cli`'s `tempfile` inherit with `workspace = true`; `magere-cli` and `magere-bridge` otherwise restate the same versions directly. There is no `rust-toolchain` file and no `rust-version` (MSRV) in any manifest.

| Dependency | Version | Features | Used For |
| :--- | :--- | :--- | :--- |
| `serde` | 1.0.228 | `derive` | Serialization/Deserialization |
| `serde_json` | 1.0.150 | - | JSON processing |
| `thiserror` | 2.0.18 | - | Error derivation |
| `tracing` | 0.1.44 | - | Instrumentation |
| `miette` | 7.6.0 | - | Error reporting |
| `clap` | 4.6.1 | `derive` | CLI argument parsing |
| `jsonschema` | 0.46.5 | - | Recipe schema validation in `magere-cli` (draft-07); manifests are validated by hand-written Rust checks |
| `tracing-subscriber` | 0.3.23 | - | Log output |
| `camino` | 1.2.2 | - | UTF-8 paths |
| `chrono` | 0.4 | `serde` | Timestamps (`registered_at`, `created_at`) |
| `tempfile` | 3.8.1 | - | Atomic registry writes in `magere recipe apply` (inherited by `magere-cli` as a normal dependency since `9bff4ff`) |
| `sha2` | 0.10.8 | - | SHA-256 checksums |

Sources: [Cargo.toml:14-24](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/Cargo.toml#L14-L24)

### Crate-Specific Dependencies

Each crate identifies specific requirements that are not global to the workspace:

*   **`magere-cli`**: Adds `same-file` 1.0.6, `csv` 1.4.0 (SAAQ telemetry CSV input), a path dependency on `magere-corinth-core`, and `tempfile` (workspace).
    *   Sources: [crates/magere-cli/Cargo.toml:11-20](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/Cargo.toml#L11-L20)
*   **`magere-bridge`**: Declares `blake3` 1.8.5 and `schemars` 1.2.1 among others, but its `main.rs` is a hello-world stub that uses none of them.
    *   Sources: [crates/magere-bridge/Cargo.toml:6-17](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-bridge/Cargo.toml#L6-L17)
*   **`magere-corinth-core`**: Focuses on the CPU-only SNN pipeline, inheriting basic workspace dependencies without additional unique external crates in its manifest.
    *   Sources: [crates/magere-corinth-core/Cargo.toml:7-12](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/Cargo.toml#L7-L12)
*   **`magere-grok-process`**: Re-implements Grok-1 quantization logic, inheriting `serde`, `serde_json`, `thiserror` and `sha2` from the workspace.
    *   Sources: [crates/magere-grok-process/Cargo.toml:7-12](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-grok-process/Cargo.toml#L7-L12)

## Crate Functional Overview

The workspace is divided into functional layers, ranging from user-facing tools to low-level SNN logic.

### magere-cli (Binary Crate)
The primary entry point for users (binary name `magere`). It validates, inspects and registers manifests, verifies checksums, validates/inspects/applies recipes, and runs SAAQ validation (`run-saaq`). It depends on `clap` for command definitions and `miette` for diagnostic output.
Sources: [crates/magere-cli/Cargo.toml:5-20](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/Cargo.toml#L5-L20)

### magere-corinth-core (Library Crate)
Contains the "Proven CPU-only SNN pipeline components." This module is responsible for the SAAQ validation pipeline, including `TelemetrySnapshot`, `Projector`, and adaptive activity quantization logic.
Sources: [crates/magere-corinth-core/Cargo.toml:1-6](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/Cargo.toml#L1-L6), [AGENTS.md:16-20](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md#L16-L20)

### magere-grok-process (Library Crate)
A specialized engine for Grok-1 quantization. It follows the `GPL-3.0-or-later` license, distinguishing it from the Apache/MIT license used by the rest of the workspace.
Sources: [crates/magere-grok-process/Cargo.toml:1-6](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-grok-process/Cargo.toml#L1-L6)

## Summary of Rust Tooling

The project enforces code quality through standard Rust tooling as defined in the agent guidelines:
*   `cargo fmt`: Ensures consistent formatting across the workspace.
*   `cargo clippy`: Used with `--all-targets` and `-D warnings` to enforce strict linting.
*   `cargo test`: Executes the test suite across all workspace members.

Sources: [AGENTS.md:40-44](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md#L40-L44), [README.md:27-30](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/README.md#L27-L30)


## Backend Systems

### magere-bridge Application Entrypoint

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/magere-bridge/src/main.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-bridge/src/main.rs)
- [crates/magere-cli/src/main.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/main.rs)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs)
- [schemas/model_manifest.schema.json](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/schemas/model_manifest.schema.json)
- [crates/magere-corinth-core/src/lib.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/lib.rs)
- [crates/magere-corinth-core/src/types.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/types.rs)
- [AGENTS.md](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md)
</details>


---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `710b50b` (main @ 0.1.0). Page body first mirrored from the Cubic AI Wiki export (`rmems-magere-brug-wiki-v1.md`); statements re-checked and source links pinned to `710b50b`.*
