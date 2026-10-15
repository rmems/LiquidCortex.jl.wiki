# Overview

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

This page is the historical landing stub for the Devin wiki outline. The living documentation lives on the pages below (GitHub wiki).

## Wiki Map

| Page | Purpose |
|------|---------|
| [Home](Home) | High-level intro, ecosystem role, API at a glance |
| [Getting Started](Getting-Started) | Install, hardware, first steps |
| [Project Structure](Project-Structure) | Repo layout, deferred GPU load |
| [Core Architecture](Core-Architecture) | LSM paradigm, two implementations, Mermaid step flow |
| [SparseBrain and EnsembleBrain](SparseBrain-and-EnsembleBrain) | Production capacity path + BrainConfig |
| [Inhibition and Reflex Gating](Inhibition-and-Reflex-Gating) | Threshold + flash-learning |
| [STDP and Covariance](STDP-and-Covariance) | Plasticity modes and subsampled covariance |
| [Reference LSM](Reference-LSM) | 2,048 dense prototype |
| [Public API](Public-API) | Export surface |
| [Neural Execution API](Neural-Execution-API) | Signatures and lifecycle |
| [Input Interface](Input-Interface) | Generic signal protocol |
| [Infrastructure](Infrastructure) | DevOps hub |
| [Continuous Integration](Continuous-Integration) | Julia 1.13 CPU + GPU CI |
| [Code Coverage](Code-Coverage) | Codecov via ci.yml |
| [Sentry Release Automation](Sentry-Release-Automation) | Removed — historical note |
| [Testing and Examples](Testing-and-Examples) | How to validate |
| [Test Suite](Test-Suite) | `runtests.jl` detail |
| [Standalone Example](Standalone-Example) | `brain_standalone.jl` |
| [Glossary](Glossary) | Terms and constants |

## Devin outline (cross-check)

Devin DeepWiki for `rmems/LiquidCortex.jl` covers Overview → Core Reservoir Engine (SparseBrain, EnsembleBrain, lifecycle, reference LSM) → Observability → Testing → CI/CD → Glossary. Content here is grounded in package `main` at tip `c0ff867`, not pre–PR #12 domain code. Devin is a cross-check only; **code always wins**.

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c0ff867` (`main` at c0ff867cd974670198811b9fed1522443f3222a3)*
