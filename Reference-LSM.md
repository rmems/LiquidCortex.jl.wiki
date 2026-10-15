# Reference LSM

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Dense prototyping path in `src/reference_lsm.jl` — **not** the SparseBrain OU-SDE.

## Constants

| Symbol | Value |
|--------|-------|
| `REF_N` | 2048 |
| `REF_IN_DEFAULT` | 16 |
| `REF_OUT_DEFAULT` | 16 |

## Dynamics

```text
x(t+1) = tanh(gain · (W x(t) + W_in u(t)))
y = W_out · x
gain = 1 - 0.4 · inhibit_val
```

Weights are dense `CuMatrix{Float32}`. GPU state is allocated lazily on first `run_lsm_step`.

## API

```julia
run_lsm_step(inputs_vec::Vector{Float32}, inhibit_val::Float32; n_out=REF_OUT_DEFAULT)
run_lsm_step_str(inputs_vec::Vector{Float32}, inhibit_val::Float32; n_out=REF_OUT_DEFAULT)
```

- Host `Vector{Float32}` input only.
- Requires CUDA (`_require_cuda`).
- Configurable input/output dims via init path; mismatch after init is validated in tests.

Prefer `SparseBrain` for production-capacity OU-SDE reservoirs.

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c0ff867` (`main` at c0ff867cd974670198811b9fed1522443f3222a3)*
