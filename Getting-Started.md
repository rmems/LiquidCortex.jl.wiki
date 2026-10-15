# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Requirements

| Requirement | Detail |
|-------------|--------|
| **Julia** | 1.10 or newer — `Project.toml` compat spans `[1.10, 2.0)`; CI builds **1.13** only |
| **CUDA** | CUDA.jl **6.x**; a functional NVIDIA GPU for real steps |
| **VRAM** | RTX-class GPU with **≥14 GB** for default-size `SparseBrain` / `EnsembleBrain` |
| **CPU-only** | Package loads and runs CPU tests; GPU constructors/`step!`/`run_lsm_step` need a device |

Check availability after load:

```julia
using LiquidCortex
LiquidCortex._cuda_available[]  # true when CUDA.functional()
```

## Installation

### From the local project

```julia
] activate .
] instantiate
```

Or:

```bash
julia --project -e 'using Pkg; Pkg.instantiate()'
```

### From GitHub

```julia
using Pkg
Pkg.add(url="https://github.com/rmems/LiquidCortex.jl")
```

> Registry `Pkg.add("LiquidCortex")` may not resolve until published; prefer the Git URL or a local clone for now.

### Dependencies (`Project.toml`)

| Package | Purpose |
|---------|---------|
| `CUDA` | GPU arrays, cuSPARSE mat-vec (compat `6`) |
| `CommonSolve` | `step!` interface |
| `PrecompileTools` | Install-time method warmup (no large constructions) |
| `SparseArrays` / `LinearAlgebra` / `Statistics` / `Random` / `Printf` | Sparse init, norms, covariance, RNG, diagnostics |

Sentry is **not** a dependency (removed; see CHANGELOG / PR #79).

## Your First SparseBrain

```julia
using LiquidCortex, CUDA, Random

# Default 65,536-neuron lobe, τ_m = 20 ms (n_in=14, n_out=16)
brain = SparseBrain(20.0)  # tau_m::Real accepted; stored as Float32

# Custom I/O dimensions
brain = SparseBrain(20.0f0; n_in=8, n_out=4, name="demo")

# Small seeded reservoir for sweeps / tests
cfg = BrainConfig(N=256, spectral_radius=0.8f0, rng=Random.Xoshiro(42))
brain = SparseBrain(20.0f0; cfg=cfg, n_in=8, n_out=4)

u = zeros(Float32, 8)          # host vector OK — uploaded internally
step!(brain, u; inhibition=0.3f0)

println(diagnostics(brain))
println(get_output(brain))
reset!(brain)
free!(brain)
```

## Your First EnsembleBrain

```julia
using LiquidCortex, CUDA

ensemble = EnsembleBrain(n_in=8, n_out=4)
u = CUDA.zeros(Float32, 8)

ensemble_step!(ensemble, u; inhibition=0.1f0, reflex_signal=0.15f0)
# or: step!(ensemble, u; ...)

println(ensemble_diagnostics(ensemble))
println(get_ensemble_output(ensemble))
free!(ensemble)
```

Default lobes:

| Lobe | τ_m | Aggregation weight |
|------|-----|--------------------|
| Fast | 10 ms | 0.4 |
| Medium | 25 ms | 0.3 |
| Slow | 50 ms | 0.2 |
| Integrator | 100 ms | 0.1 |

When `|reflex_signal| > 0.1`, the Fast lobe (shortest τ_m) gets a **5×** readout η boost. See [Inhibition and Reflex Gating](Inhibition-and-Reflex-Gating).

## Experimental `step!` kwargs

| Keyword | Default | Meaning |
|---------|---------|---------|
| `plasticity` | `:readout_only` | Frozen recurrent `W`; Hebbian `W_out` every 10 ticks |
| | `:recurrent_stdp` | Opt-in pair STDP on sparse edges every tick |
| | `:none` | No weight updates |
| `recurrent_eta` | `1f-4` | Learning rate for `:recurrent_stdp` |
| `sync` | `true` | `CUDA.synchronize()` at end of step |
| `record_history` | `true` | Write spike history (needed for covariance) |
| `use_device_noise` | `false` | Host Gaussian from `cfg.rng`; `true` uses CUDA device RNG |

## Standalone Example Script

With a GPU:

```bash
julia --project examples/brain_standalone.jl
```

Runs 100 SparseBrain steps and 50 EnsembleBrain steps with custom dims, then `reset!` / `free!`. See [Standalone Example](Standalone-Example).

## Run Tests

```bash
julia --project -e 'using Pkg; Pkg.test()'
# with coverage:
julia --project -e 'using Pkg; Pkg.test(; coverage=true)'
```

CPU tests always run (exports, validation, host kernels). GPU tests run only when `LiquidCortex._cuda_available[]` is true.

## Next Steps

- [Project Structure](Project-Structure) — module layout and deferred GPU allocation
- [Core Architecture](Core-Architecture) — LSM foundations
- [Neural Execution API](Neural-Execution-API) — full call signatures
- [Testing and Examples](Testing-and-Examples) — suite and smoke scripts

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c0ff867` (`main` at c0ff867cd974670198811b9fed1522443f3222a3)*
