# AWQ Quantization Script — REMOVED

> **This path was removed.** The AWQ quantization path (`scripts/quant_awq.py`, the AWQ enums, and its tests) was **deleted in PR #21** ("first-class GOZ1 manifests; remove AWQ/GPTQ path"). GPTQ was removed in the same PR. The primary path is **ternary → GOZ1 → SAAQ**.

This page is kept so old links don't go dead. For the current pipeline, see:

- [GOZ1 Manifests](GOZ1-Manifests) — first-class GOZ1 generated artifacts (version 1, lineage, tensor_summary)
- [SAAQ Runner](SAAQ-Runner) — `magere run-saaq <recipe>` recipe-driven validation
- [Model Manifest JSON Schema](Model-Manifest-JSON-Schema) — the current schema

## What it used to be

`scripts/quant_awq.py` was an orchestration layer for Activation-aware Weight Quantization (AWQ) experiments: an `AWQOrchestrator` class planned calibration runs and transitioned them through `planned` → `running` → `success`/`failed`, and an `AWQManifestBuilder` generated manifest stubs with a `quantization` block (`method: awq`, `bits`, `group_size`, `generated_artifact`, `backend_compatibility`).

## Why it was removed

The lab's primary path is ternary → GOZ1 → SAAQ, and the AWQ/GPTQ paths were dead ends that complicated the schema, CLI validation, examples, and tests. PR #21 removed them wholesale and made GOZ1 first-class in the schema, CLI validation, and examples.

---
*Updated 2026-09-16 — path confirmed removed; former content replaced with this notice. Re-checked 2026-10-15 by Wiki Keeper (Grok Bot) at `710b50b`: no AWQ code remains; recipes and manifests reject `awq`/`gptq`.*
