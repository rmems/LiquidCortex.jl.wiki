# Core Architecture: Liquid State Machines

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Reservoir Computing

LiquidCortex implements a **Liquid State Machine (LSM)**: a high-dimensional recurrent reservoir projects inputs into a rich dynamical state; a (learnable) linear readout maps that state to outputs.

Key properties:

- Fixed or slowly plastic recurrent weights provide fading memory (default path freezes recurrent `W`).
- Different membrane time constants capture multi-scale temporal structure.
- Sparse connectivity keeps large reservoirs GPU-feasible.
- `BrainConfig` parameterizes size, sparsity, spectral radius, LIF biophysics, and host RNG.

Primary references used in the design narrative:

- Maass, Natschläger & Markram (2002) — liquid state machines
- Ornstein & Uhlenbeck (1930) — OU process for membrane noise
- Bi & Poo (1998); Hebb (1949) — STDP / covariance learning framing

## Two Implementations

| Implementation | File | Neurons | Connectivity | Dynamics | Use case |
|----------------|------|---------|--------------|----------|----------|
| **SparseBrain / EnsembleBrain** | `sparse_brain.jl` | default 65,536 / lobe; 262,144 ensemble | Sparse 1% Float16 CSC | OU-SDE LIF + refractory | Production capacity |
| **Reference LSM** | `reference_lsm.jl` | 2,048 (default `N`) | Dense Float32 | tanh gain-control | Fast prototyping |

Both accept generic input vectors and a scalar inhibition signal. Neither exports domain-specific pulse types (`MarketPulse` and related helpers were removed in PR #12).

## Step Flow (SparseBrain)

```mermaid
flowchart TD
  U["u: host Vector or CuVector Float32"] --> Val["validate length == n_in, plasticity kwargs"]
  Val --> Inhib["v_thresh_dynamic = v_thresh + clamp(inhibition) * gain"]
  Inhib --> Curr["I_rec = W * S_f16; I_ext = W_in * u; noise"]
  Curr --> EM["Euler-Maruyama OU-SDE on non-refractory neurons"]
  EM --> Spike["spike / reset / refractory"]
  Spike --> Trace["eligibility traces"]
  Trace --> Plast{"plasticity mode"}
  Plast -->|:recurrent_stdp| STDP["pair STDP on sparse edges"]
  Plast -->|:readout_only / not :none| Heb["Hebbian W_out every 10 ticks"]
  Plast -->|:none| Skip["no weight updates"]
  STDP --> Out["output = W_out * S"]
  Heb --> Out
  Skip --> Out
  Out --> Hist["optional history row + clock commit"]
  Hist --> Sync["optional CUDA.synchronize"]
```

## Shared Mathematical Skeleton

### SparseBrain (production)

Euler–Maruyama discretization of:

```text
dV = ((V_rest - V)/τ_m + W_rec·S(t) + W_in·u(t)) dt + σ dW
```

Spike when `V > v_thresh_dynamic`, then reset to `V_reset` and enter refractory. Readout:

```text
y = W_out · S
```

### Reference LSM (prototype)

```text
x(t+1) = tanh(gain · W x(t) + W_in u(t))
y = W_out · x
gain = 1 - 0.4 · inhibit_val
```

This path is **not** OU-SDE; it is a dense tanh reservoir with gain-control inhibition on the recurrent term only. State is held on a `ReferenceLSM` instance (default `N = 2048`); `run_lsm_step` steps a process-wide default instance ([Reference LSM](Reference-LSM)).

## Ensemble Multi-Timescale Design

`EnsembleBrain` runs independent `SparseBrain` lobes on the **same** input each tick (default four), then aggregates readouts with fixed weights (default 0.4 / 0.3 / 0.2 / 0.1). Lobes differ in membrane τ_m. Custom `taus` / `weights` / `names` are supported. Clock desynchronization or a poisoned prior step raises `EnsembleDesynchronizedError`.

## Lifecycle

`src/brain_lifecycle.jl` provides:

- `reset!(; keep_weights=true)` — rewind neuron state, traces, history; keep weights (`keep_weights=false` rejected until #57)
- `free!` — release GPU buffers into the CUDA.jl pool; subsequent ops assert not freed
- Ensemble `reset!` also clears the `desynchronized` poison flag (PR #83)

## Child Pages

- [SparseBrain and EnsembleBrain](SparseBrain-and-EnsembleBrain) — capacity, init, VRAM
- [Inhibition and Reflex Gating](Inhibition-and-Reflex-Gating) — threshold and flash-learning
- [STDP and Covariance](STDP-and-Covariance) — plasticity and stats
- [Reference LSM](Reference-LSM) — dense 2k API

## Ecosystem Data Flow

```text
time-series / sensors
        │
        ▼
  Vector/CuVector{Float32} (n_in)  +  inhibition / reflex_signal
        │
        ▼
  SparseBrain or EnsembleBrain  ──►  Vector{Float32} (n_out)
        │
        ▼
  strategy / training / control plane (e.g. DendriteTrader)
```

---

*Last updated: October 21, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `fe7c3ce` (`main`)*
