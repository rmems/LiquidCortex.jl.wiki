# Testing and Examples

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## How to validate

| Path | Command / note |
|------|----------------|
| Unit / integration | `julia --project -e 'using Pkg; Pkg.test()'` |
| Coverage | `Pkg.test(; coverage=true)` |
| GPU smoke script | `julia --project examples/brain_standalone.jl` (needs CUDA) |
| Docs | `julia --project=docs docs/make.jl` (CPU-buildable; examples not doctested) |

CPU tests always run. GPU blocks gate on `LiquidCortex._cuda_available[]`.

## Child Pages

- [Test Suite](Test-Suite) — `runtests.jl` structure
- [Standalone Example](Standalone-Example) — `brain_standalone.jl`
- [Continuous Integration](Continuous-Integration)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c0ff867` (`main` at c0ff867cd974670198811b9fed1522443f3222a3)*
