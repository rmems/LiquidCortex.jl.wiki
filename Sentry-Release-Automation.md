# Sentry Release Automation (Removed)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Status

**Sentry integration has been removed from LiquidCortex.jl** (CHANGELOG “Removed”; merge via PR #79 / `ci: remove Sentry integration entirely`).

Removed surface (no longer in `main`):

- `Sentry.jl` dependency and `enable_telemetry!`
- Runtime capture helpers in `__init__` / `step!`
- `.github/workflows/sentry.yml` and `sentry-release.yml`
- Sentry env vars in `.env.example` (`SENTRY_DSN`, `SENTRY_AUTH_TOKEN`, org/project)

Current `.env.example` is a blank local template with no Sentry keys. Package deps do **not** include Sentry.

## What to use instead

- CI failure visibility: GitHub Actions ([Continuous Integration](Continuous-Integration), [Infrastructure](Infrastructure))
- Exception handling: catch `LiquidCortexValidationError` and `EnsembleDesynchronizedError` in callers (the latter is documented as caller-handled, not an internal fault)

This page is kept so existing wiki links do not 404.

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c0ff867` (`main` at c0ff867cd974670198811b9fed1522443f3222a3)*
