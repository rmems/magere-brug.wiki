# SAAQ Runner (recipe-driven validation)

`magere run-saaq <RECIPE> [--output-dir <DIR>]` (or `magere recipe apply <RECIPE>`, which delegates here and refuses `--registry`) executes a `type: "saaq"` recipe (`schemas/recipe.schema.json`) against the CPU-only pipeline in `magere-corinth-core`. It is a **validation** pass over a telemetry stream: it observes how the SNN pipeline responds and records the SAAQ latent trajectory. It does not touch model weights, and there is no training loop anywhere in it.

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

`inputs.source_manifest` and `inputs.goz1_ref` must be repository-relative `*.json` paths that resolve to a file on disk. Before running, `run-saaq` passes the recipe bytes through the same validator as `magere recipe validate` (`recipe::validate_recipe_bytes`), and that validator **refuses absolute paths**, registry ids and `..` segments. Relative references are anchored to the recipe's directory and searched through its ancestors only as far as the repository root (`.git` or `Cargo.lock`); a match whose canonical path escapes that tree (for example through a symlink) is rejected. So repo-root-relative references in nested recipes work from any working directory.

> `docs/ARCHITECTURE.md` still says "Absolute references are taken as written". At `710b50b` that is not true: `magere run-saaq` on a recipe with an absolute `source_manifest` stops with "must be a repository-relative path, not an absolute path".

`inputs.source_format`, when set, must match the resolved manifest's `source_artifact.format`; the runner re-hashes the manifest and fails if it changed after validation.

The validator also rejects SAAQ recipes that carry `calibration`, `outputs.register: true`, `registry_path`, `artifact_path`, `generated_format`, `manifest_id`, `goz1_version`, `checksum_algorithm` or `lineage`.

Sources: [crates/magere-cli/src/saaq.rs:315-430](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/saaq.rs#L315-L430), [crates/magere-cli/src/recipe/resolve.rs:95-143](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/recipe/resolve.rs#L95-L143)

### Input validation

Recipe inputs are validated by type, the recipe load rejects overflowing synthetic timestamps, non-finite CSV values are rejected, and synthetic ramps that overflow to a non-finite value are rejected.

## Outputs (into `outputs.output_dir`, overridable with `--output-dir`)

- **`latent_telemetry.csv`** — one row per tick, in the exact `SnnLatentCsvExporter` column layout. The header always has 14 columns: `timestamp_ms,avg_pop_firing_rate_hz,membrane_dv_dt,routing_entropy,saaq_delta_q_prev,saaq_delta_q_target,gpu_temp_c,gpu_power_w,cpu_tctl_c,cpu_package_power_w,saaq_delta_q_legacy_prev,saaq_delta_q_legacy_target,saaq_delta_q_v15_prev,saaq_delta_q_v15_target`; the `*_legacy_*` / `*_v15_*` pairs are filled by `dual_rule`.
- **`run_manifest.json`** — the reproducibility record: recipe id/path, resolved input refs (each canonicalised and pinned by SHA256), every effective SAAQ parameter (including the expert-weight scheme), telemetry parameters (input CSV's SHA256 for a `csv` source), tick count, output CSV path and SHA256, crate versions, `created_at`. Schema identifier `magere-brug/saaq-run/1`; top-level keys `schema`, `created_at`, `recipe`, `inputs`, `saaq`, `telemetry`, `ticks`, `outputs`, `crate_versions`, `determinism`.

## Determinism

Replaying a recipe reproduces `latent_telemetry.csv` byte for byte on any machine with the same floating-point behaviour (the pipeline goes through libm `exp`/`ln`, not correctly-rounded — may differ by an ULP across platforms/libm versions). Debug and `--release` builds agree on the same machine. The synthetic source is a pure function of the tick index (`start.c + delta.c * i`), `timestamp_ms` comes from `start_timestamp_ms + tick_interval_ms * i` — never from the system clock — and the only wall-clock value emitted (`created_at`) lives in `run_manifest.json`, deliberately kept out of the CSV so two runs can be diffed directly.

Example recipe: `configs/recipes/saaq-example.json` (16 synthetic ticks at 250 ms, `SpikingTernary`, `SaaqV1_5SqrtRate`, `dual_rule: true`, `num_experts: 8`, `top_k: 2`). At `710b50b` it runs clean:

```text
$ magere run-saaq configs/recipes/saaq-example.json --output-dir /tmp/saaq
✓ SAAQ run 'olmoe-saaq-example' complete (16 ticks, projection SpikingTernary, rule SaaqV1_5SqrtRate, dual-rule)
```

Sources: [crates/magere-cli/src/saaq.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/saaq.rs), [crates/magere-corinth-core/src/latent.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/latent.rs), [schemas/recipe.schema.json](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/schemas/recipe.schema.json), [docs/ARCHITECTURE.md](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/docs/ARCHITECTURE.md). See also [Recipe Pipeline](Recipe-Pipeline).

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `710b50b` (main @ 0.1.0)*
