# Neural Execution API

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Call signatures grounded in `src/sparse_brain.jl` and `src/brain_lifecycle.jl`.

## Constructors

```julia
BrainConfig(; N=65_536, conn_prob=0.01, spectral_radius=0.9f0,
             dt=1.0f0, hist_depth=1000, cov_subsample=8192,
             v_rest=-65f0, v_thresh=-50f0, v_reset=-70f0, sigma=2f0,
             refrac_t=5, tau_trace=20f0, w_max=1f0,
             inhibition_gain=15f0, max_inhibition=3f0,
             rng=Random.default_rng())

SparseBrain(tau_m::Real; cfg::BrainConfig=BrainConfig(),
            n_in::Int=14, n_out::Int=16, name::AbstractString="default")

EnsembleBrain(; n_in::Int=14, n_out::Int=16,
              cfg::BrainConfig=BrainConfig(),
              taus=LOBE_TAUS,          # [10, 25, 50, 100]
              weights=LOBE_WEIGHTS,    # [0.4, 0.3, 0.2, 0.1]
              names=nothing)
```

- `tau_m` must be positive and finite; stored as `Float32`.
- `n_in` / `n_out` must be positive.
- Default-size constructions require CUDA and ≥14 GB VRAM (`_require_cuda`).
- `BrainConfig.rng` must be a **host** RNG; device noise is `use_device_noise=true` on `step!`.

## `step!` (SparseBrain)

```julia
step!(brain::SparseBrain, u::CuVector{Float32}; kwargs...)
step!(brain::SparseBrain, u::AbstractVector; kwargs...)  # uploaded via u_buf
```

Keywords (defaults):

| Keyword | Default | Notes |
|---------|---------|-------|
| `inhibition` | `0.0f0` | Clamped to `[0, max_inhibition]`; raises threshold |
| `reflex_eta` | `ETA` (`0.001`) | Hebbian rate for `W_out` |
| `plasticity` | `:readout_only` | Also `:recurrent_stdp`, `:none` |
| `recurrent_eta` | `1.0f-4` | Used when `:recurrent_stdp` |
| `sync` | `true` | End-of-step `CUDA.synchronize` |
| `record_history` | `true` | Circular spike history write |

Mis-sized `u` or unknown plasticity throws `LiquidCortexValidationError`. Freed brains are rejected.

## `ensemble_step!` / `step!(::EnsembleBrain)`

```julia
ensemble_step!(eb, u; inhibition=0, reflex_eta=ETA, reflex_signal=0,
               plasticity=:readout_only, recurrent_eta=1f-4,
               sync=true, record_history=true, use_device_noise=false)
step!(eb::EnsembleBrain, u; …)  # forwards to ensemble_step!
```

- Same `u` and `inhibition` to every lobe.
- `|reflex_signal| > 0.1` → Fast lobe (shortest τ_m) uses `reflex_eta * 5`.
- Clocks commit together after aggregate; desync / poison → `EnsembleDesynchronizedError`.

## Outputs and inspection

```julia
get_output(brain)::Vector{Float32}
get_ensemble_output(eb)::Vector{Float32}
spikes(brain) / membrane(brain) / traces(brain)  # host copies
diagnostics(brain)::String
ensemble_diagnostics(eb)::String
compute_reservoir_covariance(brain)   # throws until hist_full
compute_reservoir_covariance!(brain)  # alias
```

## Lifecycle

```julia
reset!(brain; keep_weights=true)   # keep_weights=false → LiquidCortexValidationError (#57)
reset!(eb; keep_weights=true)      # also clears eb.desynchronized
free!(brain)                       # release GPU buffers; sets freed=true
free!(eb)
```

## Errors

| Type | When |
|------|------|
| `LiquidCortexValidationError` | Bad kwargs, wrong `length(u)`, covariance before history wrap, `keep_weights=false` |
| `EnsembleDesynchronizedError` | Lobe `tick_count` mismatch or poisoned prior ensemble step |

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c0ff867` (`main` at c0ff867cd974670198811b9fed1522443f3222a3)*
