# Inhibition and Reflex Gating

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Global Inhibition

Caller supplies a scalar `inhibition` to `step!` / `ensemble_step!`.

```julia
v_thresh_dynamic = v_thresh + clamp(inhibition, 0, max_inhibition) * inhibition_gain
```

Defaults (`BrainConfig` / module constants):

| Constant | Value | Role |
|----------|-------|------|
| `INHIBITION_GAIN` | 15.0 | mV increase per unit inhibition |
| `MAX_INHIBITION` | 3.0 | Clamp (exported as `MAX_INHIBITION`) |
| `V_THRESH` | −50 mV | Base threshold |

Higher inhibition → higher spike threshold → fewer spikes. There is no built-in market/telemetry type; the caller owns the stress signal.

## Reflex Flash-Learning (Ensemble)

On `ensemble_step!`:

```julia
reflex_fast = abs(reflex_signal) > 0.1f0 ? reflex_eta * 5.0f0 : reflex_eta
```

Only the **Fast** lobe (shortest τ_m among lobes; default index 1 for default taus) receives `reflex_fast` as its readout Hebbian η; other lobes keep `reflex_eta`.

`reflex_eta` default is exported `ETA = 0.001`.

## Related

- [STDP and Covariance](STDP-and-Covariance)
- [Neural Execution API](Neural-Execution-API)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c0ff867` (`main` at c0ff867cd974670198811b9fed1522443f3222a3)*
