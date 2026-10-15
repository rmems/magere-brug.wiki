# Overview

**magere-brug** is a Spiking Adaptive Activity Quantization (SAAQ) lab for MoE/SNN quantization experiments: artifact registry, manifests, recipes, and CPU-only SNN validation (`magere-corinth-core`).

| | |
|--|--|
| **Repo** | https://github.com/rmems/magere-brug |
| **Package tip** | `710b50b` (v0.1.0) |
| **Binary** | `magere` (`crates/magere-cli`) |

## Start here

- [Home](Home)
- [System Architecture Overview](System-Architecture-Overview)
- [Recipe Pipeline](Recipe-Pipeline)
- [SAAQ Runner](SAAQ-Runner)
- [Project Overview](Project-Overview)
- [SAAQ Lab Scope and Boundaries](SAAQ-Lab-Scope-and-Boundaries)
- [Rust Workspace and Dependencies](Rust-Workspace-and-Dependencies)
- [SNN Funnel and Latent GIF Layers](SNN-Funnel-and-Latent-GIF-Layers)

## Mission

Owns the artifact registry, SAAQ recipes, calibration config, experiment run logs and handoff files, and CPU-only SNN validation. Does **not** own CUDA neuromorphic kernels (`myelin-accelerator`), benchmark scoring (`combine-for-AI`), general training (`agoge-forger`), or Grok-family checkpoint analysis (`xai-dissect`).

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `710b50b` (main @ 0.1.0)*
