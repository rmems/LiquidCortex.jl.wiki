# Glossary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Term | Meaning | Code pointer |
|------|---------|--------------|
| **LSM** | Liquid State Machine — recurrent reservoir + readout | package design |
| **OU-SDE** | Ornstein–Uhlenbeck SDE membrane dynamics (SparseBrain) | `_step_impl!` |
| **BrainConfig** | Hyperparameters: `N`, connectivity, spectral radius, LIF/STDP, host `rng` | `struct BrainConfig` |
| **SparseBrain** | Single sparse CUDA lobe | `mutable struct SparseBrain` |
| **EnsembleBrain** | Multi-lobe weighted aggregate | `mutable struct EnsembleBrain` |
| **Reference LSM** | Dense 2048 tanh reservoir | `reference_lsm.jl` |
| **τ_m / tau_m** | Membrane time constant (ms) | lobe field / `LOBE_TAUS` |
| **Inhibition** | Caller stress signal raising spike threshold | `_inhibited_threshold` |
| **Reflex gating** | `|reflex_signal| > 0.1` → 5× η on Fast lobe | `_reflex_fast_eta` |
| **Plasticity `:readout_only`** | Default: frozen `W`, Hebbian `W_out` every 10 ticks | `step!` kwarg |
| **Plasticity `:recurrent_stdp`** | Opt-in pair STDP on sparse edges | `_apply_pair_stdp!` |
| **Plasticity `:none`** | No weight updates | `step!` kwarg |
| **STDP / covariance** | Traces + subsampled history covariance helper | `compute_reservoir_covariance` |
| **ETA** | Default `reflex_eta` = 0.001 | exported const |
| **MAX_INHIBITION** | Inhibition clamp = 3 | exported const |
| **reset!** | Rewind state; keep weights (`keep_weights=false` rejected) | `brain_lifecycle.jl` |
| **free!** | Release GPU buffers to CUDA.jl pool | `brain_lifecycle.jl` |
| **EnsembleDesynchronizedError** | Lobe clocks disagree or ensemble poisoned | exported |
| **LiquidCortexValidationError** | Bad kwargs / input size / incomplete history | exported |
| **_cuda_available** | `Ref{Bool}` set in `__init__` from `CUDA.functional()` | module |

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c0ff867` (`main` at c0ff867cd974670198811b9fed1522443f3222a3)*
