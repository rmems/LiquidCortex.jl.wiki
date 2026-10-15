# Standalone Example

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

File: `examples/brain_standalone.jl` (requires CUDA GPU).

```bash
julia --project examples/brain_standalone.jl
```

## What it does

1. Constructs `SparseBrain(20.0f0; n_in=8, n_out=4, name="standalone")`
2. Steps 100 ticks with `CUDA.zeros(Float32, 8)` and `inhibition=0.2f0`
3. Prints diagnostics and `get_output`
4. `reset!(brain)` then `free!(brain)`
5. Builds `EnsembleBrain(n_in=8, n_out=4)`
6. Steps 50 ticks with `ensemble_step!` (`inhibition=0.1f0`, `reflex_signal=0.15f0`)
7. Prints ensemble diagnostics / output, then `free!(ensemble)`

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c0ff867` (`main` at c0ff867cd974670198811b9fed1522443f3222a3)*
