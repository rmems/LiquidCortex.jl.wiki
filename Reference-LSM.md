# Reference LSM

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Dense prototyping path in [`src/reference_lsm.jl`](https://github.com/rmems/LiquidCortex.jl/blob/fe7c3ce/src/reference_lsm.jl) — **not** the SparseBrain OU-SDE.

Since commit [`c4e3ded`](https://github.com/rmems/LiquidCortex.jl/commit/c4e3ded) the reservoir state lives on a `ReferenceLSM` instance instead of module-level globals, so two reservoirs can't interfere. The old free functions still work and step a process-wide default instance.

## Constants

| Symbol | Value |
|--------|-------|
| `REF_N` | 2048 (default reservoir size) |
| `REF_IN_DEFAULT` | 16 |
| `REF_OUT_DEFAULT` | 16 |

## Dynamics

```text
x(t+1) = tanh(gain · W x(t) + W_in u(t))
y = W_out · x
gain = 1 - 0.4 · inhibit_val
```

The inhibition gain scales only the recurrent term `W x`; the input drive `W_in u` is added unscaled. Weights are drawn from the host `rng` as `randn` scaled by 0.02 (`W`), 0.5 (`W_in`), and 0.1 (`W_out`); `x` starts at zero.

## `ReferenceLSM`

```julia
lsm = ReferenceLSM(; n_in=16, n_out=16, N=2048, rng=Random.default_rng(), gpu=LiquidCortex._cuda_available[])
y = run_lsm_step!(lsm, inputs, inhibit)        # Vector{Float32} of length n_out
s = run_lsm_step_str(lsm, inputs, inhibit)     # comma-joined readout
```

| Field | Shape |
|-------|-------|
| `W` | `N × N` recurrent |
| `Win` | `N × n_in` |
| `Wout` | `n_out × N` |
| `x` | `N` state |
| `n_in`, `n_out` | input / readout dims |

- Each instance owns its own arrays, and construction is deterministic given `rng`.
- `gpu=true` draws on the host and uploads with `cpu_randn_cu` (needs CUDA via `_require_cuda`); `gpu=false` keeps the same draws as host arrays, which is how CPU tests run.
- `n_in`, `n_out`, and `N` must be positive (`ArgumentError`); the inner constructor also checks that the matrix shapes agree.
- `run_lsm_step!` accepts any `AbstractVector{<:Real}` and throws `DimensionMismatch` when its length isn't `lsm.n_in`. It returns a host copy of the readout.

## Default-instance functions (compatibility)

```julia
run_lsm_step(inputs_vec::Vector{Float32}, inhibit_val::Float32; n_out=REF_OUT_DEFAULT)
run_lsm_step_str(inputs_vec::Vector{Float32}, inhibit_val::Float32; n_out=REF_OUT_DEFAULT)
LiquidCortex._init_ref_lsm!(; n_in=16, n_out=16, rng=Random.default_rng())
```

- The first `run_lsm_step` lazily creates a GPU `ReferenceLSM` with `n_in = length(inputs_vec)` and the `n_out` keyword; after that `n_out` is ignored and a wrong input length throws `DimensionMismatch`. Requires CUDA.
- `_init_ref_lsm!` pre-allocates (or replaces) the default instance with explicit dims.
- The module-level `_ref_W`, `_ref_Win`, `_ref_Wout`, `_ref_x`, `_ref_n_in`, `_ref_n_out`, and `_ref_initialized` are **deprecated**: `_ref_*[]` still reads and writes the default instance but emits a deprecation warning. Hold state on a `ReferenceLSM` instead.

```mermaid
flowchart LR
  U["inputs u, inhibit"] --> Q{"which API?"}
  Q -->|"run_lsm_step!(lsm, ...)"| L["caller-owned ReferenceLSM"]
  Q -->|"run_lsm_step(...)"| D{"default instance set?"}
  D -->|no| I["_init_ref_lsm!: GPU ReferenceLSM<br/>n_in = length(u), n_out keyword"]
  D -->|yes| DL["process-wide default ReferenceLSM"]
  I --> DL
  L --> S["x = tanh(gain·W x + W_in u)"]
  DL --> S
  S --> Y["y = W_out · x (host Vector{Float32})"]
```

## Tests

`CPU: Reference LSM instances do not share state`, `CPU: deprecated default-instance accessors`, and the GPU-gated `Independent GPU instances` testset cover the instance API ([`test/runtests.jl`](https://github.com/rmems/LiquidCortex.jl/blob/fe7c3ce/test/runtests.jl), commits `c4e3ded` and `fe7c3ce`).

Prefer `SparseBrain` for production-capacity OU-SDE reservoirs.

---

*Last updated: October 21, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `fe7c3ce` (`main`)*
