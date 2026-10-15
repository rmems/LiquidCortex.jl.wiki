# Continuous Integration

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## CPU smoke — `.github/workflows/ci.yml`

- **Runner:** `ubuntu-latest`
- **Julia:** matrix `['1.13']` only
- **Concurrency:** cancel in-progress on non-`main` / non-`release/*` refs
- **Steps:** checkout → setup-julia → cache → pin CI Manifest → optional lockfile refresh for Dependabot/CompatHelper PRs → instantiate → `Pkg.test(; coverage=true)` → `julia-processcoverage` → Codecov upload

`Project.toml` declares `julia = "1.10, 1.11, 1.12"` which resolves to `[1.10, 2.0)` and therefore admits 1.13; CI never builds 1.10/1.11.

## GPU suite — `.github/workflows/gpu-ci.yml`

- **Runner labels:** `self-hosted`, `Linux`, `X64`, `gpu`
- **Julia:** job name asserts host Julia **1.13**
- **Security:** fork PRs skipped (`head.repo` must equal this repository)
- **Concurrency:** per-ref group; does not cancel `main`/`release/*` pushes
- Pins the same CI Manifest; timeout 60 minutes

## Related bots

- TagBot, CompatHelper, Dependabot (Julia ecosystem)
- Documentation workflow for Documenter.jl

## Related

- [Code Coverage](Code-Coverage)
- [Infrastructure](Infrastructure)
- [Test Suite](Test-Suite)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c0ff867` (`main` at c0ff867cd974670198811b9fed1522443f3222a3)*
