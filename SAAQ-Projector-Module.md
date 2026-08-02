<!-- Cubic wiki source=rmems/magere-brug export=rmems-magere-brug-wiki-v1.md mirrored_by=Grok Build: Grok 4.5 (high) -->

# SAAQ Projector Module

The **SAAQ Projector Module** is a critical component of the Spiking Adaptive Activity Quantization (SAAQ) validation pipeline. Its primary role is to act as the bridge between a Spiking Neural Network (SNN) and a Mixture-of-Experts (MoE) router. It compresses high-dimensional, sparse spike activity into a dense embedding vector that serves as a context prefix for expert selection.

Within the `magere-brug` laboratory, the projector facilitates neuromorphic-ANN fusion by translating telemetry-driven spike data into actionable context for large language model (LLM) backends. It is designed as a "pure" module, maintaining no direct dependency on specific routers to ensure reusability across different architectures.

Sources: [crates/magere-corinth-core/src/projector.rs:4-25](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L4-L25), [AGENTS.md:21-25](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/AGENTS.md#L21-L25)

## Architecture and Data Flow

The Projector implements a learned linear layer that transforms features derived from SNN activity into a fixed-dimension embedding (defined as `EMBEDDING_DIM`). The internal weight matrix $W$ and bias $b$ are typically initialized using Xavier-uniform distribution and are intended to be updated externally via E-prop or similar neuromorphic learning rules.

### Input Features
The module constructs a feature vector from four distinct sources of SNN activity:
1.  **Firing Rates**: Per-neuron spike counts normalized by time steps.
2.  **Temporal Histograms**: Spikes binned across equal-width time intervals to capture timing-sensitive data.
3.  **Membrane Potentials**: Post-step potentials from the SNN, typically clamped between 0 and 1.
4.  **Adaptive Bank Potentials**: Voltages from specific adaptive neurons (e.g., Izhikevich neurons).

Sources: [crates/magere-corinth-core/src/projector.rs:56-65](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L56-L65), [crates/magere-corinth-core/src/projector.rs:136-180](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L136-L180)

### Projection Process Flow
The following diagram illustrates the transformation from raw spike activity to the final dense embedding used by the router.

```mermaid
flowchart TD
    subgraph Input_Activity [SNN Output]
        S[Spike Train]
        P[Membrane Potentials]
        I[IZ Adaptive Potentials]
    end

    subgraph Feature_Engineering [Feature Construction]
        F1[Firing Rates]
        F2[Temporal Bins]
        F3[Clamped Potentials]
        F4[Adaptive Signals]
    end

    subgraph Linear_Layer [Projection Engine]
        L[W * f + b]
        M[Projection Mode Logic]
    end

    S --> F1
    S --> F2
    P --> F3
    I --> F4

    F1 & F2 & F3 & F4 --> L
    L --> M
    M --> Out[Dense Embedding / Ternary Spikes]
```
The diagram shows how the `Projector` aggregates diverse spiking data into a unified feature vector before applying weights and biases.
Sources: [crates/magere-corinth-core/src/projector.rs:131-210](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L131-L210)

## Projection Modes

The Projector supports multiple strategies for aggregating spike activity, allowing the system to adapt to different telemetry types or inference requirements.

| Mode | Internal Logic | Primary Use Case |
| :--- | :--- | :--- |
| `RateSum` | Linear projection of per-neuron spike counts. | Rate-coded telemetry. |
| `TemporalHistogram` | Flattens spikes binned over time; weights histograms more heavily. | Timing-sensitive HFT / temporal data. |
| `MembraneSnapshot` | Uses post-step membrane potentials as the primary signal. | Smooth gradient flow. |
| `SpikingTernary` | Uses GIF membrane integration to fire ternary spikes (-1, 0, 1). | Event-driven, sparse context prefixes. |

Sources: [crates/magere-corinth-core/src/projector.rs:10-18](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L10-L18), [crates/magere-corinth-core/src/projector.rs:182-205](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L182-L205), [crates/magere-corinth-core/src/types.rs:138-144](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs#L138-L144)

## Component Specifications

### Dimensionality and Constants
The module uses several fixed constants to define its operation within the `magere-corinth-core` crate.

| Constant | Value | Description |
| :--- | :--- | :--- |
| `EMBEDDING_DIM` | 2048 | The length of the output vector for the Router. |
| `SNN_NEURONS` | 2048 | Default number of neurons in the input SNN. |
| `TEMPORAL_BINS` | 4 | Number of bins used for temporal histograms. |
| `IZ_NEURONS` | 5 | Number of Izhikevich neurons in the adaptive bank. |

Sources: [crates/magere-corinth-core/src/types.rs:10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs#L10), [crates/magere-corinth-core/src/projector.rs:37-43](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L37-L43)

### Integration with SAAQ Experiments
Projector configuration and its resulting metrics are tracked via the `Manifest` system. This allows for reproducibility across different quantization recipes.

```rust
// From crates/magere-cli/src/manifest.rs
pub struct SAAQExperiment {
    pub saaq_version: Option<String>,
    pub telemetry_source: Option<String>,
    pub routing_entropy_metrics: Option<EntropyScore>,
}
```
Sources: [crates/magere-cli/src/manifest.rs:108-113](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-cli/src/manifest.rs#L108-L113)

## SpikingTernary Logic

The `SpikingTernary` mode implements a Generalized Integrate-and-Fire (GIF) membrane model for the output layer. Unlike dense modes that use a `tanh` squash, this mode maintains internal state across calls.

1.  **Leakage**: Membrane potentials decay according to a leak factor (default 0.92) each step.
2.  **Integration**: Input drive is integrated into the membrane.
3.  **Thresholding**: If the membrane exceeds a threshold (default 0.8), a +1 spike is emitted. If it falls below the negative threshold, a -1 spike is emitted.
4.  **Soft Reset**: Upon firing, the threshold value is subtracted from (or added to) the membrane potential.

Sources: [crates/magere-corinth-core/src/projector.rs:224-255](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L224-L255), [crates/magere-corinth-core/src/projector.rs:94-95](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L94-L95)

## Weight Management

Because the Projector is "frozen" from the Rust side during inference/validation, it provides explicit APIs to load updated parameters from external learning environments (like Julia-based e-prop implementations).

-   **`load_weights(&mut self, weights: &[f32])`**: Replaces the flat weight matrix if the provided slice matches `EMBEDDING_DIM * FEATURE_DIM`.
-   **`load_bias(&mut self, bias: &[f32])`**: Replaces the bias vector if length matches `EMBEDDING_DIM`.
-   **`reset_membrane(&mut self)`**: Resets GIF states to zero, crucial when starting new episodes in `SpikingTernary` mode.

Sources: [crates/magere-corinth-core/src/projector.rs:265-300](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L265-L300)

## Summary
The SAAQ Projector Module is the primary interface for converting SNN telemetry into LLM routing context. By supporting both dense and event-driven (ternary) projection modes, it enables flexible validation of quantization experiments. Its reliance on learned linear transformations and SNN temporal features makes it essential for achieving high expert-utilization and routing entropy in spiking MoE architectures.

Sources: [crates/magere-corinth-core/src/projector.rs:4-10](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs#L4-L10), [crates/magere-corinth-core/src/latent.rs:77-80](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/latent.rs#L77-L80)

### Corinth Core Types and Error Handling

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/magere-corinth-core/src/types.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/types.rs)
- [crates/magere-corinth-core/src/error.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/error.rs)
- [crates/magere-corinth-core/src/lib.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/lib.rs)
- [crates/magere-corinth-core/src/projector.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/projector.rs)
- [crates/magere-corinth-core/src/latent.rs](https://github.com/rmems/magere-brug/blob/fe27f0e7190a70ca30d682cc435e24d75d71d67e/crates/magere-corinth-core/src/latent.rs)
</details>


---

*Last updated: 2026-08-02*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/magere-brug) · local export `rmems-magere-brug-wiki-v1.md` · package tip `fe27f0e` (main @ 0.1.0)*
