# SAAQ Runner (recipe-driven validation)

`magere run-saaq <RECIPE> [--output-dir <DIR>]` executes a `type: "saaq"` recipe (`schemas/recipe.schema.json`) against the CPU-only pipeline in `magere-corinth-core`. It is a **validation** pass over a telemetry stream: it observes how the SNN pipeline responds and records the SAAQ latent trajectory. It does not touch model weights, and there is no training loop anywhere in it.

## Per-tick pipeline

```text
TelemetrySnapshot
  → TelemetryFunnel::encode_snapshot   (TelemetryEncoder → ternary events → signed split banks → sparse GIF hidden layer)
  → Projector::project                 (spike train + potentials → dense embedding [2048])
  → ModelOutput                        (embedding → deterministic expert weights)
  → SnnLatentCalibrator / SnnDualLatentCalibrator
  → SnnLatentCsvExporter::write_row
```

The only state that evolves across ticks is the pipeline's own membrane / adaptation / baseline state — which is exactly what the SAAQ columns are there to observe.

## Recipe `saaq` block

| Field | Default | Role |
|-------|---------|------|
| `projection_mode` | `SpikingTernary` | `ProjectionMode`: `RateSum`, `TemporalHistogram`, `MembraneSnapshot`, `SpikingTernary` |
| `snn_steps` | `20` | SNN time-steps expanded per telemetry snapshot |
| `thresholds` | `[1.0, 5.0, 1.0, 5.0]` | Exactly 4 `TelemetryEncoder` thresholds: `gpu_temp_c`, `gpu_power_w`, `cpu_tctl_c`, `cpu_package_power_w` |
| `update_rule` | `LegacyV1_0` | `SaaqUpdateRule`: `LegacyV1_0` or `SaaqV1_5SqrtRate` |
| `dual_rule` | `false` | Observe both rules through `SnnDualLatentCalibrator`, filling the `*_legacy_*` and `*_v15_*` columns |
| `num_experts` | `8` | Surrogate router only (see below); capped at the embedding dim (2048) |
| `top_k` | `1` | Recorded-only provenance — the calibrator reads only `expert_weights`, so runs differing only in `top_k` are byte-identical |
| `telemetry.source` | `synthetic` | `synthetic` or `csv` |

`telemetry.source: "synthetic"` takes `ticks`, `tick_interval_ms`, `start_timestamp_ms`, and `start` / `delta` channel blocks. `telemetry.source: "csv"` takes `path` instead and rejects the synthetic-only knobs rather than silently ignoring them; the CSV must carry `timestamp_ms`, `gpu_temp_c`, `gpu_power_w`, `cpu_tctl_c` and `cpu_package_power_w` columns, in any order.

### The expert weights are a surrogate

`expert_weights` is **not** the source model's MoE router. It is a placeholder surrogate derived entirely from telemetry-driven SNN activity — softmaxing the per-slice means of `num_experts` contiguous proportional slices that partition every projector-embedding position. No model weights are read. Its dynamic range is correspondingly narrow: on the checked-in example run, `routing_entropy` spans `0.991067 → 1.000000` (under 1% of `[0, 1]`), so treat it as a recorded diagnostic, not a live routing signal. Every run manifest discloses the scheme.

### Input ref resolution (contained)

`inputs.source_manifest` and `inputs.goz1_ref` must resolve to a file on disk. Absolute references are taken as written; relative references are anchored to the recipe's directory and searched through its ancestors only as far as that recipe's repository root. `..` segments and symlinks that escape the tree are rejected — so repo-root-relative references in nested recipes work from any working directory without depending on the caller's cwd.

### Input validation

Recipe inputs are validated by type, the recipe load rejects overflowing synthetic timestamps, non-finite CSV values are rejected, and synthetic ramps that overflow to a non-finite value are rejected.

## Outputs (into `outputs.output_dir`, overridable with `--output-dir`)

- **`latent_telemetry.csv`** — one row per tick, in the exact `SnnLatentCsvExporter` column layout (`timestamp_ms,avg_pop_firing_rate_hz,membrane_dv_dt,routing_entropy,saaq_delta_q_prev,saaq_delta_q_target,gpu_temp_c,gpu_power_w,cpu_tctl_c,cpu_package_power_w,` plus the `*_legacy_*`/`*_v15_*` pairs when `dual_rule` is on).
- **`run_manifest.json`** — the reproducibility record: recipe id/path, resolved input refs (each canonicalised and pinned by SHA256), every effective SAAQ parameter (including the expert-weight scheme), telemetry parameters (input CSV's SHA256 for a `csv` source), tick count, output CSV path and SHA256, crate versions, `created_at`. Schema identifier `magere-brug/saaq-run/1`.

## Determinism

Replaying a recipe reproduces `latent_telemetry.csv` byte for byte on any machine with the same floating-point behaviour (the pipeline goes through libm `exp`/`ln`, not correctly-rounded — may differ by an ULP across platforms/libm versions). Debug and `--release` builds agree on the same machine. The synthetic source is a pure function of the tick index (`start.c + delta.c * i`), `timestamp_ms` comes from `start_timestamp_ms + tick_interval_ms * i` — never from the system clock — and the only wall-clock value emitted (`created_at`) lives in `run_manifest.json`, deliberately kept out of the CSV so two runs can be diffed directly.

Example recipe: `configs/recipes/saaq-example.json` (deterministic CPU-only SAAQ validation over a synthetic telemetry ramp).

Sources: `docs/ARCHITECTURE.md`, `crates/magere-cli/src/saaq.rs`, `schemas/recipe.schema.json` in [rmems/magere-brug](https://github.com/rmems/magere-brug).
