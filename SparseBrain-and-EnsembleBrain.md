# SparseBrain and EnsembleBrain

![Wiki hero](assets/hero-16x9.jpg)

Primary high-capacity path in `src/sparse_brain.jl`. Hyperparameters live in `BrainConfig`; module constants remain the defaults.

## Module Defaults / BrainConfig

| Field / Constant | Default | Meaning |
|------------------|---------|---------|
| `N` | 65,536 | Neurons per lobe |
| `conn_prob` | 0.01 | ~1% sparse connectivity |
| `spectral_radius` | 0.9 | Echo-state scaling target |
| `dt` | 1.0 | Simulation timestep |
| `hist_depth` | 1000 | Rolling spike-history depth |
| `cov_subsample` | 8192 | Covariance subsample (clamped to `N`) |
| `LOBE_TAUS` | 10, 25, 50, 100 ms | Fast / Medium / Slow / Integrator |
| `LOBE_WEIGHTS` | 0.4, 0.3, 0.2, 0.1 | Ensemble aggregation |
| `v_rest` / `v_thresh` / `v_reset` | −65 / −50 / −70 mV | LIF levels |
| `sigma` | 2.0 | OU noise amplitude |
| `refrac_t` | 5 | Refractory timesteps |
| `tau_trace` | 20 | Eligibility trace decay |
| `w_max` | 1.0 | Weight saturation (Float16 range) |
| `inhibition_gain` | 15 | mV per unit inhibition |
| `max_inhibition` | 3 | Inhibition clamp |
| `rng` | `Random.default_rng()` | Host RNG for topology / host noise |

## SparseBrain Structure

```text
SparseBrain
├── W          CuSparseMatrixCSC{Float16}   # recurrent sparse
├── pre_idx, post_idx, nnz                  # edge lists for pair STDP
├── W_in       CuMatrix{Float32}            # N × n_in
├── W_out      CuMatrix{Float32}            # n_out × N
├── V, S, refrac                            # membrane, spikes, refractory
├── S_f16, I_rec, I_ext, noise              # work buffers
├── trace_pre, trace_post                   # STDP eligibility
├── output     CuVector{Float32}            # readout
├── n_in, n_out, tau_m
├── cfg::BrainConfig
├── history    CuMatrix{Float32}            # hist_depth × N circular buffer
├── hist_idx, hist_full
├── v_thresh_dynamic
├── tick_count, total_spikes, last_spike_rate, name
├── u_buf                                   # host-input upload buffer
└── freed::Bool                             # true after free!
```

### Constructor

```julia
SparseBrain(tau_m::Real; cfg::BrainConfig=BrainConfig(),
            n_in::Int=14, n_out::Int=16, name::AbstractString="default")
```

Initialization (high level):

1. **W** — random COO sparse at `conn_prob`, zero diagonal, rescale using the host Arnoldi estimate of `spectral_radius`, upload as `CuSparseMatrixCSC{Float16}`.
2. **W_in** / **W_out** — dense Xavier-style init via host Gaussian + upload (`cpu_randn_cu`).
3. **State** — `V` filled with `v_rest`; spikes, traces, refrac zeroed.
4. **History** — `hist_depth × N` Float32 buffer on GPU.

Requires CUDA; validates dims and `tau_m`.

## One Timestep (`_step_impl!`)

1. **Inhibition** — `v_thresh_dynamic = _inhibited_threshold(inhibition; …)`.
2. **Currents** — `I_rec = W * Float16.(S)`; `I_ext = W_in * u`; OU noise.
3. **Integrate** — Euler–Maruyama on non-refractory neurons.
4. **Spike / reset** — threshold, set `S`, reset `V`, set refrac; spike diagnostics when `sync`.
5. **Traces** — exponential decay + spike inject.
6. **Plasticity** — `:recurrent_stdp` → pair STDP; not `:none` → Hebbian `W_out` every 10 ticks.
7. **Readout** — `output = W_out * S`.
8. **History / clock** — optional history row; commit after optional `CUDA.synchronize`.

## EnsembleBrain

```julia
EnsembleBrain(; n_in=14, n_out=16, cfg=BrainConfig(),
              taus=LOBE_TAUS, weights=LOBE_WEIGHTS, names=nothing)
```

| Lobe (default) | Role |
|----------------|------|
| **Fast** (10 ms) | Quick reaction; highest weight; reflex flash-learning target |
| **Medium** (25 ms) | Short-term patterns |
| **Slow** (50 ms) | Multi-period swings |
| **Integrator** (100 ms) | Longer trend memory |

Aggregation: `agg_output = Σ_i weights[i] * lobes[i].output`.

Fields: `lobes`, `lobe_names`, `agg_output`, `weights`, `desynchronized`.

### `ensemble_step!`

Steps every lobe on the same `u` / `inhibition` without committing clocks mid-loop, then aggregates and commits together. Poisoned or mismatched clocks raise `EnsembleDesynchronizedError`. `reset!(eb)` clears `desynchronized`.

## VRAM Budget

Default-size lobes need RTX-class GPUs with **≥14 GB** free VRAM (enforced at construction when `cfg.N == N`). Smaller `BrainConfig(N=…)` skips the floor check. Constructor logs used/total GB at debug level after ensemble init.

## Diagnostics

```julia
diagnostics(brain)           # tick, spikes, rate %, V_thresh, W_out_norm
ensemble_diagnostics(eb)     # per-lobe lines; notes desync when set
```

## Related

- [Inhibition and Reflex Gating](Inhibition-and-Reflex-Gating)
- [STDP and Covariance](STDP-and-Covariance)
- [Neural Execution API](Neural-Execution-API)

---

*Last updated: October 14, 2026*
*Package tip reference: `c0ff867` (`main` at c0ff867cd974670198811b9fed1522443f3222a3)*

## Spectral-radius measurement and benchmark

SparseBrain scales its recurrent weight matrix from a host Float32 Arnoldi estimate. It records the measured radius on the final Float16 matrix in `brain.spectral_radius_measured` and warns when it differs from the target by more than 5%. The earlier scale used the spread of sampled weights, so results from that implementation do not demonstrate the configured radius. The separate Machine Interoception Benchmark v1 defines its replay timebase, data contract, models, and reporting. GPU CI uses Julia 1.13.2 on a suitable Linux or Windows self-hosted runner.

[CHANGELOG.md](https://github.com/rmems/LiquidCortex.jl/blob/0d505d0329aa9cb4ea2a1b9e6b459b9779991bdc/CHANGELOG.md) | [src/sparse_brain.jl](https://github.com/rmems/LiquidCortex.jl/blob/0d505d0329aa9cb4ea2a1b9e6b459b9779991bdc/src/sparse_brain.jl) | [docs/machine-interoception.md](https://github.com/rmems/LiquidCortex.jl/blob/0d505d0329aa9cb4ea2a1b9e6b459b9779991bdc/docs/machine-interoception.md) | [.github/workflows/gpu-ci.yml](https://github.com/rmems/LiquidCortex.jl/blob/0d505d0329aa9cb4ea2a1b9e6b459b9779991bdc/.github/workflows/gpu-ci.yml)
