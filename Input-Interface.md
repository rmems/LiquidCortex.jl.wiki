# Input Interface

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Contract

| Item | Rule |
|------|------|
| Input vector | `AbstractVector` or `CuVector{Float32}` with `length(u) == brain.n_in` (or ensemble lobe `n_in`) |
| Host vectors | Uploaded into preallocated `u_buf` (no per-tick `cu(u)` alloc) |
| Inhibition | Scalar `Real`, keyword-only; clamped via `BrainConfig.max_inhibition` |
| Reflex | Ensemble-only `reflex_signal::Real` for Fast-lobe η boost |
| Domain types | **None** — `MarketPulse` / `decode_market_pulse` / `pulse_to_input` removed (PR #12) |

Wrong length or invalid plasticity kwargs → `LiquidCortexValidationError`.

## Defaults

- SparseBrain / EnsembleBrain: `n_in=14`, `n_out=16` unless overridden
- Reference LSM: `REF_IN_DEFAULT=16`, `REF_OUT_DEFAULT=16`

## Related

- [Neural Execution API](Neural-Execution-API)
- [Public API](Public-API)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c0ff867` (`main` at c0ff867cd974670198811b9fed1522443f3222a3)*
