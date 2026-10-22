# Project Structure and Module Layout

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Repository Layout

```text
LiquidCortex.jl/
├── src/
│   ├── LiquidCortex.jl      # Module entry, __init__, exports, CUDA guard
│   ├── sparse_brain.jl      # BrainConfig, SparseBrain, EnsembleBrain, step!, STDP
│   ├── brain_lifecycle.jl   # reset!, free!
│   └── reference_lsm.jl     # ReferenceLSM dense reservoir + lazy process-wide default
├── test/
│   └── runtests.jl          # CPU export/kernel checks + CUDA-gated GPU tests
├── examples/
│   └── brain_standalone.jl  # GPU smoke script
├── docs/
│   ├── make.jl              # Documenter.jl site
│   └── src/                 # index.md, api.md
├── .github/
│   ├── workflows/
│   │   ├── ci.yml           # Julia 1.13 CPU smoke + Codecov
│   │   ├── gpu-ci.yml       # Self-hosted GPU suite
│   │   ├── documentation.yml
│   │   ├── TagBot.yml
│   │   └── CompatHelper.yml
│   ├── ci-manifest/         # CI-only Manifest.toml (Julia 1.13)
│   ├── CODEOWNERS
│   ├── dependabot.yml
│   └── ISSUE_TEMPLATE / PULL_REQUEST_TEMPLATE
├── Project.toml             # name LiquidCortex, version 0.2.0, CUDA=6
├── CHANGELOG.md
├── AGENTS.md
├── CONTRIBUTING.md / SECURITY.md / REVIEW.md
├── codecov.yml
├── .JuliaFormatter.toml
└── .env.example             # Local env template (no Sentry vars)
```

## Module Load Path

`src/LiquidCortex.jl`:

1. `using CUDA`, `CommonSolve`, `PrecompileTools`; `import CommonSolve: step!`
2. Defines `_cuda_available::Ref{Bool}` and `__init__` (sets flag from `CUDA.functional()`)
3. Defines `LiquidCortexValidationError` and `_require_cuda` (optional ≥14 GB VRAM floor for default `N`)
4. `include("sparse_brain.jl")` → `include("brain_lifecycle.jl")` → `include("reference_lsm.jl")`
5. Exports the public API
6. `@compile_workload` warms validators and (if CUDA functional) method signatures — **does not** construct default-size brains

### Deferred GPU Allocation

- Types and API are defined on CPU-only hosts.
- Constructing `SparseBrain` / `EnsembleBrain` or calling `run_lsm_step` calls `_require_cuda` and fails immediately if no device (no multi-GB host COO draw).
- Default-size constructions also enforce a ≥14 GB VRAM floor.
- The process-wide default reference LSM allocates GPU state on first `run_lsm_step`; `ReferenceLSM(; gpu=false)` uses host arrays for CPU tests.

## Source Responsibilities

| File | Role |
|------|------|
| `LiquidCortex.jl` | Module, CUDA flag, validation error, exports, precompile |
| `sparse_brain.jl` | `BrainConfig`, lobes, ensemble, step kernels, covariance |
| `brain_lifecycle.jl` | `reset!`, `free!`, freed-buffer guards |
| `reference_lsm.jl` | Dense 2k tanh reservoir |

## Related

- [Public API](Public-API)
- [Neural Execution API](Neural-Execution-API)
- [Infrastructure](Infrastructure)

---

*Last updated: October 21, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `fe7c3ce` (`main`)*
