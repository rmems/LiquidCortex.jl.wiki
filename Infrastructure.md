# Infrastructure

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

CI, coverage, docs, and dependency bots for LiquidCortex.jl live under `.github/workflows/`. Actions are **pinned to full commit SHAs** (not floating tags).

## Workflows

| File | Name | Trigger | Role |
|------|------|---------|------|
| `ci.yml` | CI (Julia) | push `main`/`release/*`, PRs | Julia **1.13** CPU smoke + coverage upload |
| `gpu-ci.yml` | GPU CI (self-hosted) | same-repo PRs, push, `workflow_dispatch` | CUDA suite on labels `self-hosted, Linux, X64, gpu` |
| `documentation.yml` | Documentation | (Documenter site) | Build/deploy docs |
| `TagBot.yml` | TagBot | Julia registry tagging | Version tags |
| `CompatHelper.yml` | CompatHelper | Julia `[compat]` scanner | Compat PRs |

Sentry release / preflight workflows were **removed** (PR #79). See [Sentry Release Automation](Sentry-Release-Automation) for the historical note.

## Supporting files

- `.github/ci-manifest/Manifest.toml` — CI-only lockfile (Julia 1.13); root `Manifest.toml` stays gitignored
- `codecov.yml` — Codecov settings (coverage collected inside `ci.yml`, not a duplicate workflow)
- `dependabot.yml` — includes Julia ecosystem; `CODEOWNERS` replaces deprecated Dependabot `reviewers:`
- `.env.example` — local env template (no Sentry DSN vars after removal)

## Secrets (as of current workflows)

| Secret | Used by |
|--------|---------|
| `CODECOV_TOKEN` | Codecov upload in `ci.yml` |

## Child Pages

- [Continuous Integration](Continuous-Integration)
- [Code Coverage](Code-Coverage)
- [Sentry Release Automation](Sentry-Release-Automation) — removed; historical

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c0ff867` (`main` at c0ff867cd974670198811b9fed1522443f3222a3)*
