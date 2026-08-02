<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# SNN Funnel and Latent GIF Layers

The SNN Funnel and Latent GIF (Generalized Integrate-and-Fire) layers form the core CPU-only Spiking Neural Network (SNN) validation pipeline within `magere-corinth-core`. This system is designed to ingest telemetry snapshots, transform them into spike trains, and integrate those spikes through adaptive hidden layers to produce embeddings and latent metrics for Spiking Adaptive Activity Quantization (SAAQ) calibration.

The pipeline facilitates a transition from raw telemetry events to dense embeddings used by expert routers, while simultaneously calculating delta-quantization ($\Delta Q$) targets based on population firing rates and membrane potential dynamics.

Sources: [crates/magere-corinth-core/src/lib.rs:1-30](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/lib.rs#L1-L30), [crates/magere-corinth-core/src/funnel.rs:1-10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/funnel.rs#L1-L10)

## Architecture and Data Flow

The system operates as a sequential pipeline that converts environmental telemetry into actionable routing context.

```mermaid
flowchart TD
    TS[TelemetrySnapshot] --> TE[TelemetryEncoder]
    TE --> |Ternary Events| SBB[SignedSplitBankBridge]
    SBB --> |Input Spike Train| GHL[SparseGifHiddenLayer]
    GHL --> |Activity & Potentials| PROJ[Projector]
    PROJ --> |Dense Embedding| SLC[SnnLatentCalibrator]
    SLC --> |Latent Snapshot| EXP[CSV Exporter]
    
    subgraph Funnel_Logic [Telemetry Funnel]
        TE
        SBB
        GHL
    end
```
*The data flow from raw telemetry to latent calibration snapshots.*
Sources: [crates/magere-corinth-core/src/lib.rs:8-25](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/lib.rs#L8-L25), [crates/magere-corinth-core/src/funnel.rs:163-190](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/funnel.rs#L163-L190)

## Telemetry Funnel Components

The `TelemetryFunnel` encapsulates the encoder, bridge, and hidden layer components to process a `TelemetrySnapshot`.

### Telemetry Encoding and Bridge
The `TelemetryEncoder` converts snapshots into ternary events (+1, 0, -1). These events are then expanded by the `SignedSplitBankBridge` into a high-dimensional spike train. The bridge maps each of the 4 telemetry channels to specific neuron banks (2 neurons per bank) to preserve the sign of the signal.

*   **Positive Spike (+1):** Maps to neurons at `channel_base` and `channel_base + 1`.
*   **Negative Spike (-1):** Maps to neurons at `channel_base + 2` and `channel_base + 3`.

Sources: [crates/magere-corinth-core/src/funnel.rs:43-70](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/funnel.rs#L43-L70), [crates/magere-corinth-core/src/telemetry.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/telemetry.rs)

### Sparse GIF Hidden Layer
The `SparseGifHiddenLayer` contains 2048 hidden neurons. It integrates the input spike train using a Generalized Integrate-and-Fire (GIF) model with internal adaptation and leak factors.

| Parameter | Value | Description |
|:---|:---|:---|
| `FUNNEL_INPUT_NEURONS` | 2048 | Dimension of the input spike vector |
| `FUNNEL_HIDDEN_NEURONS` | 2048 | Number of neurons in the hidden GIF layer |
| `GIF_FAN_IN` | 4 | Number of synaptic connections per hidden neuron |
| `leak` | 0.92 | Membrane leak factor |
| `threshold_base` | 0.65 | Base firing threshold before adaptation |

Sources: [crates/magere-corinth-core/src/funnel.rs:4-80](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/funnel.rs#L4-L80)

```rust
// SparseGifHiddenLayer Integration Logic
self.membrane[hidden] = self.membrane[hidden] * self.leak
    + drive * self.drive_scale
    - self.adaptation[hidden] * 0.05;

let threshold = self.threshold_base + self.adaptation[hidden] * self.adaptation_scale;
if self.membrane[hidden] >= threshold {
    step_spikes.push(hidden);
    self.membrane[hidden] -= threshold * self.reset_ratio;
    self.adaptation[hidden] += 1.0;
}
```
Sources: [crates/magere-corinth-core/src/funnel.rs:125-136](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/funnel.rs#L125-L136)

## Latent Calibration and SAAQ Rules

The `SnnLatentCalibrator` observes SNN activity and model outputs to determine the "pressure" for adaptive quantization. It calculates the `saaq_delta_q_target`, which dictates how quantization should change in response to network activity.

### SAAQ Update Rules
The system supports multiple versions of the SAAQ update logic:

1.  **LegacyV1_0:** A multi-factor rule incorporating population firing rate (activity pressure), membrane change ($\Delta V / \Delta t$), and routing entropy.
2.  **SaaqV1_5SqrtRate:** A refined rule that primarily evolves $\Delta Q$ based on the square root of the average population firing rate.

Sources: [crates/magere-corinth-core/src/latent.rs:12-70](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/latent.rs#L12-L70)

### Latent Snapshot Structure
The `SnnLatentSnapshot` captures the internal state of the SNN alongside hardware telemetry.

| Field | Description | Source |
|:---|:---|:---|
| `avg_pop_firing_rate_hz` | Firing rate across all hidden neurons | Derived from `FunnelActivity` |
| `membrane_dv_dt` | Rate of change in mean membrane potential | Derived from `FunnelActivity` |
| `routing_entropy` | Normalized entropy of expert weights | Derived from `ModelOutput` |
| `saaq_delta_q_target` | The calculated quantization adjustment | SAAQ Update Rule |

Sources: [crates/magere-corinth-core/src/latent.rs:20-40](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/latent.rs#L20-L40)

## Projector Layer

The `Projector` sits between the SNN and the LLM Router. It compresses high-dimensional spike activity into a dense embedding of size `EMBEDDING_DIM` (2048).

### Projection Modes
The projector supports different aggregation strategies to generate the embedding:

*   **RateSum:** Projects per-neuron spike counts.
*   **TemporalHistogram:** Flattened bins of spikes over time (sensitive to HFT/timing).
*   **MembraneSnapshot:** Direct linear projection of post-step membrane potentials.
*   **SpikingTernary:** Uses a secondary GIF integration to produce sparse $\{-1, 0, 1\}$ ternary spikes.

Sources: [crates/magere-corinth-core/src/projector.rs:9-25](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L9-L25), [crates/magere-corinth-core/src/types.rs:11-13](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs#L11-L13)

### Feature Vector Construction
The feature vector used for projection is a concatenated representation of SNN activity:
1.  **Firing Rates:** (16 dimensions per input group)
2.  **Temporal Histograms:** 4 equal-width bins.
3.  **Clamped Potentials:** Clamped to $[0, 1]$.
4.  **Adaptive Bank:** 5 Izhikevich neuron potentials.

Sources: [crates/magere-corinth-core/src/projector.rs:135-215](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L135-L215)

## Implementation Details

### Dual Calibration
The `SnnDualLatentCalibrator` allows running both `LegacyV1_0` and `SaaqV1_5SqrtRate` in parallel on the same telemetry stream. This is used to generate comparative datasets for symbolic regression without run-to-run noise.

```mermaid
sequenceDiagram
    participant App as Application
    participant Dual as SnnDualLatentCalibrator
    participant L10 as Calibrator (V1.0)
    participant V15 as Calibrator (V1.5)

    App->>Dual: observe(snap, activity, output)
    activate Dual
    Dual->>L10: observe(...)
    L10-->>Dual: LegacySnapshot
    Dual->>V15: observe(...)
    V15-->>Dual: V1.5Snapshot
    Dual->>Dual: Merge results (Primary=V1.5)
    Dual-->>App: Combined LatentSnapshot
    deactivate Dual
```
*Sequence diagram of dual-rule latent observation.*
Sources: [crates/magere-corinth-core/src/latent.rs:165-210](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/latent.rs#L165-L210)

### Summary
The SNN Funnel and Latent GIF Layers provide a robust CPU-based validation environment for SAAQ. By transforming raw telemetry into structured spike activity, the system enables deterministic evaluation of adaptive quantization rules (`SaaqUpdateRule`) and generates the dense embeddings (`Projector`) necessary for neuromorphic-ANN fusion in MoE architectures.

Sources: [crates/magere-corinth-core/src/lib.rs:1-35](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/lib.rs#L1-L35), [crates/magere-corinth-core/src/types.rs:120-150](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs#L120-L150)

### SAAQ Projector Module

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/magere-corinth-core/src/projector.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs)
- [crates/magere-corinth-core/src/types.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs)
- [crates/magere-corinth-core/src/latent.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/latent.rs)
- [AGENTS.md](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md)
- [crates/magere-cli/src/manifest.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `fe27f0e` (main @ 0.1.0)*
