# Code Coverage

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## How coverage is collected

Coverage runs **inside** `.github/workflows/ci.yml` on the same Julia 1.13 CPU job (`Pkg.test(; coverage=true)`), then:

1. `julia-actions/julia-processcoverage` with `directories: src`
2. `codecov/codecov-action` uploading `lcov.info` with flag `julia` and `CODECOV_TOKEN`

A separate Codecov-only workflow was folded into `ci.yml` (CHANGELOG / #69) so the suite is not executed twice.

## Config

- Badge in README: Codecov graph for `rmems/LiquidCortex.jl` branch `main`
- Repo root `codecov.yml` for Codecov settings

## Local

```bash
julia --project -e 'using Pkg; Pkg.test(; coverage=true)'
```

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c0ff867` (`main` at c0ff867cd974670198811b9fed1522443f3222a3)*
