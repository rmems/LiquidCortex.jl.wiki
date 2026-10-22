# Public API

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Exports from `src/LiquidCortex.jl` (ground truth: the `export` list).

## Types and Errors

| Symbol | Role | Detail page |
|--------|------|-------------|
| `BrainConfig` | Reservoir hyperparameters | [SparseBrain and EnsembleBrain](SparseBrain-and-EnsembleBrain) |
| `SparseBrain` | Single sparse lobe | [SparseBrain and EnsembleBrain](SparseBrain-and-EnsembleBrain) |
| `EnsembleBrain` | Multi-lobe ensemble | [SparseBrain and EnsembleBrain](SparseBrain-and-EnsembleBrain) |
| `LiquidCortexValidationError` | Bad kwargs / input size / incomplete history | [Neural Execution API](Neural-Execution-API) |
| `EnsembleDesynchronizedError` | Lobe clock mismatch or poisoned ensemble | [Neural Execution API](Neural-Execution-API) |

## Execution

| Symbol | Role |
|--------|------|
| `step!` | SparseBrain or EnsembleBrain timestep (`CommonSolve`) |
| `ensemble_step!` | Step all lobes and aggregate |
| `get_output` / `get_ensemble_output` | Copy readout to host |
| `spikes` / `membrane` / `traces` | Host copies of spike state, `V`, eligibility traces |
| `compute_reservoir_covariance` | Subsampled covariance (throws until history full) |
| `compute_reservoir_covariance!` | Read-only alias of the above |
| `diagnostics` / `ensemble_diagnostics` | Status strings |
| `reset!` / `free!` | Rewind state / release GPU buffers |
| `ReferenceLSM(; n_in, n_out, N, rng, gpu)` | Isolated dense reference reservoir (default `N=2048`) |
| `run_lsm_step!(lsm, u, inhibit)` | Step a `ReferenceLSM` |
| `run_lsm_step` / `run_lsm_step_str` | Step the process-wide default reference LSM; `run_lsm_step_str(lsm, u, inhibit)` also takes an instance |
| `ETA` / `MAX_INHIBITION` | Default `reflex_eta` (`0.001`) and inhibition clamp (`3`) |
| `REF_N` / `REF_IN_DEFAULT` / `REF_OUT_DEFAULT` | Reference LSM size defaults (2048 / 16 / 16) |

## Not Exported (but useful)

| Symbol | Notes |
|--------|-------|
| `LiquidCortex._cuda_available` | `Ref{Bool}` — gate GPU work |
| Module constants (`N`, `CONN_PROB`, `LOBE_TAUS`, …) | Defaults in `sparse_brain.jl` |

## Explicitly Removed (PR #12)

These **must not** appear in `names(LiquidCortex)`:

- `MarketPulse`
- `decode_market_pulse`
- `pulse_to_input`

Tests enforce their absence. Use generic vectors; see [Input Interface](Input-Interface).

## Documenter site

Docstrings for every exported name: [https://rmems.github.io/LiquidCortex.jl/dev/](https://rmems.github.io/LiquidCortex.jl/dev/) (`docs/src/api.md`).

## Child Pages

- [Neural Execution API](Neural-Execution-API) — signatures, types, examples
- [Input Interface](Input-Interface) — input / inhibition contract

---

*Last updated: October 21, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `fe7c3ce` (`main`)*
