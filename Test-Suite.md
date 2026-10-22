# Test Suite

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Single entry: `test/runtests.jl`.

## CPU testsets (always run)

- Package load
- Public API exports
- Removed domain symbols absent (`MarketPulse`, …)
- Plasticity mode validation
- `reset!` kwargs (`keep_weights=false` rejected)
- SparseBrain constructor validation / CUDA guard fails fast
- `_require_cuda` messaging / VRAM floor messaging
- BrainConfig defaults, validation, RNG isolation
- Host-side reservoir kernels (pair STDP, readout Hebbian, CSC, inhibition, aggregation)
- Lifecycle frees host step! input buffer
- Ensemble clock desync detection
- Reference LSM dimension validation, isolated `ReferenceLSM` instances on host arrays, and deprecated `_ref_*` accessors (GPU-gated `Independent GPU instances` when CUDA present)

## GPU testsets (when `_cuda_available[]`)

- Default-size and custom-dim SparseBrain / EnsembleBrain
- `BrainConfig` small `N` + covariance
- Seeded reproducibility
- Custom lobe count + small `N`
- Inhibition + plasticity modes (`:none`, `:readout_only`, `:recurrent_stdp`)
- Failed `step!` does not commit tick/history
- `record_history=false`, `sync=false`, `use_device_noise=true`
- Pair STDP LTP/LTD on a known edge

GPU cases often use small `N` (e.g. 128) so a 4-lobe ensemble fits CI VRAM; one default-size SparseBrain case still exercises full `N`.

## Running

```bash
julia --project -e 'using Pkg; Pkg.test()'
```

See [Continuous Integration](Continuous-Integration) for Julia 1.13 CPU and self-hosted GPU workflows.

---

*Last updated: October 21, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `fe7c3ce` (`main`)*
