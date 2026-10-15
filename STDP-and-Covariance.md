# STDP and Covariance

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Plasticity modes (`step!` keyword `plasticity`)

| Mode | Recurrent `W` | Readout `W_out` |
|------|---------------|-----------------|
| `:readout_only` (**default**) | Frozen | Hebbian update every 10 ticks |
| `:recurrent_stdp` | Pair STDP every tick (`recurrent_eta`, default `1f-4`) | Hebbian every 10 ticks |
| `:none` | Frozen | Frozen |

Default path does **not** train recurrent reservoir weights (README / experimental step API).

## Eligibility Traces

Per neuron, pre- and post-synaptic traces decay with `tau_trace` (default 20) and inject on spikes. Used by:

- Pair STDP on sparse edges (`_pair_stdp_apply!` / CUDA kernel) when `:recurrent_stdp`
- Hebbian outer-product update on `W_out` (`_readout_hebbian_update!`) when plasticity ≠ `:none` and `tick % 10 == 0`

Learning rate for readout Hebbian is `reflex_eta` (default `ETA = 0.001`); weights clamp toward `w_max`.

## Subsampled Covariance

```julia
compute_reservoir_covariance(brain)   # Matrix{Float32}
compute_reservoir_covariance!(brain)  # identical alias (read-only)
```

- Uses rolling spike history (`hist_depth × N`).
- Throws `LiquidCortexValidationError` until `hist_full` (buffer has wrapped).
- Subsamples `min(cov_subsample, N)` neurons (default 8192) to avoid O(N²) blow-up.
- Framing in README: `ΔW_ij = η (⟨s_i s_j⟩ - ⟨s_i⟩⟨s_j⟩)` — the helper returns the covariance matrix; it does not write `W`.

## Related

- [Inhibition and Reflex Gating](Inhibition-and-Reflex-Gating) — reflex η boost on Fast lobe
- [SparseBrain and EnsembleBrain](SparseBrain-and-EnsembleBrain)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c0ff867` (`main` at c0ff867cd974670198811b9fed1522443f3222a3)*
