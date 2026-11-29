# LiquidCortex.jl

![A liquid-like lattice of connected nodes with waves rippling through a sparse recurrent reservoir](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

**GPU-accelerated sparse Liquid State Machine for neuromorphic computing.**

**Version:** 0.2.0 (untagged; next release must be 0.3.0 per CHANGELOG) | **Language:** Julia 1.10+ (CI: 1.13) | **License:** MIT OR Apache-2.0 | **CUDA.jl:** 6.x

LiquidCortex provides a CUDA-accelerated sparse LSM with OU-SDE membrane dynamics, multi-lobe ensemble architecture, cuSPARSE Float16 mat-vec, and configurable plasticity (default Hebbian readout; opt-in recurrent STDP). The core is domain-agnostic: callers supply generic input vectors and an optional inhibition signal.

## What This Package Covers

- `BrainConfig` — reservoir size, connectivity, spectral radius, LIF/STDP knobs, host RNG
- `SparseBrain` — default 65,536-neuron sparse CUDA reservoir lobe (1% connectivity, Float16 weights)
- `EnsembleBrain` — default 4 lobes × 65,536 = 262,144 neurons with τ_m ∈ {10, 25, 50, 100} ms (custom `taus` / `weights` allowed)
- OU-SDE / LIF dynamics with refractory masking and adaptive threshold inhibition
- Plasticity modes: `:readout_only` (default), `:recurrent_stdp`, `:none`
- STDP eligibility traces + subsampled reservoir covariance
- `reset!` / `free!` lifecycle (keep weights across trials; release GPU buffers)
- Reference LSM — `ReferenceLSM` dense reservoir (default 2,048 neurons; CUDA, or host arrays with `gpu=false`) for rapid prototyping
- Clean CPU load: types and API defined without a GPU; constructions/`step!` require CUDA

## Start Here

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Install, hardware needs, first SparseBrain / EnsembleBrain steps |
| [Project Structure](Project-Structure) | Repo layout, module entry, `_cuda_available` |
| [Core Architecture](Core-Architecture) | LSM paradigm, SparseBrain vs Reference LSM |
| [SparseBrain and EnsembleBrain](SparseBrain-and-EnsembleBrain) | 65k-lobe design, ensemble weights, VRAM budget |
| [Inhibition and Reflex Gating](Inhibition-and-Reflex-Gating) | Global inhibition, flash-learning on Fast lobe |
| [STDP and Covariance](STDP-and-Covariance) | Learning modes, eligibility traces, covariance subsample |
| [Reference LSM](Reference-LSM) | 2,048-neuron dense prototype API |
| [Public API](Public-API) | Exported symbols overview |
| [Neural Execution API](Neural-Execution-API) | Constructors, `step!`, outputs, lifecycle |
| [Input Interface](Input-Interface) | Generic vector contract |
| [Infrastructure](Infrastructure) | CI, Codecov, TagBot, CompatHelper, docs |
| [Testing and Examples](Testing-and-Examples) | Test suite and standalone example |
| [Glossary](Glossary) | Terms, constants, and code pointers |

## Ecosystem Role

LiquidCortex is the **cortical reservoir** layer in the Limen-Neural research stack (maintained under `rmems`): it turns continuous time-series into high-dimensional spike-driven readouts that downstream systems can gate, size, or train against.

| Layer | Responsibility | Entity |
|-------|----------------|--------|
| **Encoding** | Continuous → spikes | axon-encoder (Rust) |
| **Reservoir / Cortex** | Sparse LSM, multi-timescale dynamics | LiquidCortex.jl |
| **Strategy / Control** | Confidence gate, Kelly sizing, backtest | DendriteTrader.jl |
| **Execution / Muscle** | HFT loops, IPC, venues | corpus-ipc (Rust) |

## Public API (at a glance)

| Type / Function | Description |
|-----------------|-------------|
| `BrainConfig(; N, conn_prob, spectral_radius, rng, …)` | Reservoir hyperparameters |
| `SparseBrain(tau_m; cfg, n_in, n_out, name)` | Sparse reservoir lobe (`tau_m::Real`) |
| `EnsembleBrain(; n_in, n_out, cfg, taus, weights)` | Multi-lobe ensemble |
| `step!(brain, u; inhibition, plasticity, …)` | One timestep (`CommonSolve.step!`) |
| `ensemble_step!(eb, u; inhibition, reflex_signal, …)` | Step all lobes + aggregate |
| `get_output` / `get_ensemble_output` | GPU → CPU readout copy |
| `spikes` / `membrane` / `traces` | Host copies of state |
| `compute_reservoir_covariance` / `!` | Subsampled covariance (alias) |
| `reset!` / `free!` | Rewind state / release GPU buffers |
| `diagnostics` / `ensemble_diagnostics` | Status strings |
| `ReferenceLSM` / `run_lsm_step!` | Isolated dense reference reservoir and its step |
| `run_lsm_step` / `run_lsm_step_str` | Step the process-wide default reference LSM |
| `LiquidCortexValidationError` / `EnsembleDesynchronizedError` | Caller-facing errors |
| `ETA` / `MAX_INHIBITION` | Default reflex η and inhibition clamp |

## Provenance

Extracted from [Eagle-Lander](https://github.com/rmems/Eagle-Lander), a private neuromorphic GPU supervisor. Domain-specific market/mining telemetry was removed in PR #12 so the LSM works with any time-series application. Sentry integration was removed entirely (PR #79 / CHANGELOG).

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: October 21, 2026*
*Package tip reference: `fe7c3ce` (`main`)*

## Latest documentation refresh

- [Spectral-radius measurement and benchmark](SparseBrain-and-EnsembleBrain#spectral-radius-measurement-and-benchmark)
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/LiquidCortex.jl?branch=main)
- [Repository revision reviewed](https://github.com/rmems/LiquidCortex.jl/tree/0d505d0329aa9cb4ea2a1b9e6b459b9779991bdc)

*Wiki updates by Codex (OpenAI).*
