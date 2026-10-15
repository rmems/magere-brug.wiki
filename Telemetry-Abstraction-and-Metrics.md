# Telemetry Abstraction and Metrics

The Telemetry Abstraction and Metrics system in `magere-brug` provides a structured framework for collecting, encoding, and analyzing hardware and software performance data. This system is a core component of the Spiking Adaptive Activity Quantization (SAAQ) lab, enabling deterministic spike pattern generation and real-time calibration of Spiking Neural Network (SNN) behaviors based on environmental and model-internal signals.

The system encompasses low-level hardware telemetry snapshots, event-driven delta encoding, and high-level latent state calibration. These components work together to provide the necessary feedback loops for SAAQ experiments, allowing the system to adapt quantization parameters dynamically based on metrics like firing rates, routing entropy, and thermal stress.

Sources: [crates/magere-corinth-core/src/lib.rs:5-25](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/lib.rs#L5-L25), [AGENTS.md:6-15](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/AGENTS.md#L6-L15)

## Telemetry Data Structures

At the base of the telemetry stack is the `TelemetrySnapshot`, which captures hardware state at a specific point in time. This data is used to seed spike patterns within the SNN pipeline.

### TelemetrySnapshot
| Field | Type | Description |
| :--- | :--- | :--- |
| `gpu_temp_c` | `f32` | GPU temperature in Celsius. |
| `gpu_power_w` | `f32` | GPU power consumption in Watts. |
| `cpu_tctl_c` | `f32` | CPU Tctl temperature in Celsius. |
| `cpu_package_power_w` | `f32` | CPU package power in Watts. |
| `timestamp_ms` | `u64` | Millisecond-precision timestamp. |

Sources: [crates/magere-corinth-core/src/types.rs:60-68](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/types.rs#L60-L68)

### Thermal Stress Calculation
The system includes a helper method to calculate `thermal_stress`, which normalizes GPU temperature against a baseline of 60.0°C over a 30.0°C range, clamped between `[0.0, 1.0]`.

```rust
pub fn thermal_stress(&self) -> f32 {
    ((self.gpu_temp_c - 60.0) / 30.0).clamp(0.0, 1.0)
}
```
Sources: [crates/magere-corinth-core/src/types.rs:70-73](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/types.rs#L70-L73)

## Telemetry Encoding Logic

The `TelemetryEncoder` transforms raw continuous telemetry values into discrete ternary events (`+1`, `0`, `-1`). This process is essential for converting hardware metrics into spike trains compatible with SNN components.

The encoder uses a delta-based thresholding mechanism. Upon the first call, it seeds a baseline from the initial values. Subsequent calls compare new values against this baseline; if the change exceeds a specified threshold, a spike is emitted and the baseline is updated.

```mermaid
flowchart TD
    Start[Telemetry Snapshot Received] --> InitCheck{Initialized?}
    InitCheck -- No --> Seed[Store Baseline / Return 0s]
    InitCheck -- Yes --> CalcDelta[Calculate Delta from Baseline]
    CalcDelta --> Threshold{Delta > Threshold?}
    Threshold -- Yes [+] --> EmitPos[Emit +1 / Update Baseline]
    Threshold -- Yes [-] --> EmitNeg[Emit -1 / Update Baseline]
    Threshold -- No --> EmitZero[Emit 0 / Keep Baseline]
    EmitPos --> End[Return Spikes]
    EmitNeg --> End
    EmitZero --> End
```
Sources: [crates/magere-corinth-core/src/telemetry.rs:5-40](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/telemetry.rs#L5-L40)

## Latent State Calibration

The `SnnLatentCalibrator` and `SnnDualLatentCalibrator` consume telemetry, SNN activity, and model outputs to evolve the SAAQ latent `saaq_delta_q` (`saaq_delta_q_prev` → `saaq_delta_q_target`, plus `*_legacy_*` / `*_v15_*` pairs in dual mode).

### Calibration Metrics
The calibrator tracks several key performance indicators (KPIs) to determine the adaptive quantization update:

*   **Average Firing Rate (`avg_pop_firing_rate_hz`):** Calculated as `total_hidden_spikes / neurons / dt`.
*   **Membrane Potential Delta (`membrane_dv_dt`):** The rate of change of the mean membrane potential.
*   **Routing Entropy:** A normalized entropy score derived from expert weights in Mixture-of-Experts (MoE) models.

Sources: [crates/magere-corinth-core/src/latent.rs:72-95](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/latent.rs#L72-L95)

### SAAQ Update Rules
The system supports multiple update rules for calculating `saaq_delta_q_target`:

1.  **LegacyV1_0:** A multi-factor linear combination of activity pressure, membrane pressure, and routing entropy.
2.  **SaaqV1_5SqrtRate:** A rule based on the square root of the firing rate and previous delta.

| Rule | Formula |
| :--- | :--- |
| `LegacyV1_0` | `0.52*prev + 0.28*act_press + 0.12*mem_press + 0.20*entropy - 0.18` |
| `SaaqV1_5SqrtRate` | `0.0573 * sqrt(rate) + 0.496 * prev` |

Sources: [crates/magere-corinth-core/src/latent.rs:97-113](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/latent.rs#L97-L113)

## Dual-Rule Calibration Flow

The `SnnDualLatentCalibrator` allows running two update rules in parallel against the same input stream. This is primarily used to compare `LegacyV1_0` and `SAAQ V1.5` trajectories for research purposes without introducing run-to-run noise.

```mermaid
sequenceDiagram
    participant Pipeline as SNN Pipeline
    participant DualCalc as SnnDualLatentCalibrator
    participant Legacy as LegacyV1_0 Logic
    participant V15 as SaaqV1_5 Logic

    Pipeline->>DualCalc: observe(snap, activity, output)
    activate DualCalc
    DualCalc->>Legacy: observe()
    Legacy-->>DualCalc: LegacySnapshot
    DualCalc->>V15: observe()
    V15-->>DualCalc: V15Snapshot
    Note over DualCalc: Merge shared activity metrics
    DualCalc-->>Pipeline: Merged SnnLatentSnapshot
    deactivate DualCalc
```
Sources: [crates/magere-corinth-core/src/latent.rs:163-228](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/latent.rs#L163-L228)

## Manifest Integration

Telemetry and experiment metrics are persisted via the Model Quantization Manifest. The `saaq_experiment` section of the manifest tracks the specific versions and metrics generated during a calibration run.

### SAAQ Experiment Schema
| Property | Type | Description |
| :--- | :--- | :--- |
| `saaq_version` | `string` | The version/rule used (e.g., `saaq_v1_5`). |
| `telemetry_source` | `string` | The source of collection (e.g., `csv_telemetry`). |
| `routing_entropy_metrics` | `object` | Detailed metrics including `expert_utilization`, `entropy_score`, and `load_balance_score`. |

Sources: [schemas/model_manifest.schema.json:289-315](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/schemas/model_manifest.schema.json#L289-L315), [crates/magere-cli/src/manifest.rs:135-150](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-cli/src/manifest.rs#L135-L150)

## Projector Metrics and EMA

The `Projector` component maintains a running exponential moving average (EMA) of firing rates for normalization. This EMA is updated every time a projection is made, providing a smoothed view of neuron activity levels.

```rust
// Update EMA for normalisation
for (ema, rate) in self.rate_ema.iter_mut().zip(rates.iter()) {
    *ema = self.ema_alpha * *rate + (1.0 - self.ema_alpha) * *ema;
}
```
Sources: [crates/magere-corinth-core/src/projector.rs:151-154](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/projector.rs#L151-L154)

## Summary

The Telemetry Abstraction and Metrics system provides a robust pipeline for bridging hardware-level signals with neuromorphic model adaptation. By distilling raw telemetry into ternary spikes and further into high-level SAAQ calibration targets, it enables the "adaptive" aspect of Spiking Adaptive Activity Quantization. The dual-rule calibration capabilities further ensure that experimenters can validate new mathematical laws against legacy baselines using deterministic telemetry data.

### SNN Funnel and Latent GIF Layers

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/magere-corinth-core/src/funnel.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/funnel.rs)
- [crates/magere-corinth-core/src/latent.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/latent.rs)
- [crates/magere-corinth-core/src/projector.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/projector.rs)
- [crates/magere-corinth-core/src/lib.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/lib.rs)
- [crates/magere-corinth-core/src/types.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/types.rs)
- [crates/magere-corinth-core/src/telemetry.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-corinth-core/src/telemetry.rs)
</details>


---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `710b50b` (main @ 0.1.0). Page body first mirrored from the Cubic AI Wiki export (`rmems-magere-brug-wiki-v1.md`); statements re-checked and source links pinned to `710b50b`.*
