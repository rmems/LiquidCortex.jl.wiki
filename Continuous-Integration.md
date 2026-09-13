# Continuous Integration (GitHub Actions)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Workflow: `.github/workflows/ci.yml` — **CI (Julia)**.

## Triggers

- `push` to `main` and `release/*`
- `pull_request` to any branch

## Concurrency

```yaml
group: ci-julia-${{ github.workflow }}-${{ github.ref }}
cancel-in-progress: true
```

Permissions: `contents: read`.

## Matrix

| Dimension | Values |
|-----------|--------|
| Julia | **1.13** (the only version CI builds) |
| Runner | `ubuntu-latest` |
| `fail-fast` | **false** (all versions report) |

Job title: `Julia ${{ matrix.julia-version }} — CPU smoke tests`.

## Steps

1. **Checkout** — `actions/checkout` (SHA-pinned).
2. **Set up Julia** — `julia-actions/setup-julia` with matrix version.
3. **Cache** — `julia-actions/cache`.
4. **Instantiate** — `Pkg.instantiate(); Pkg.precompile()` under `--project=.`.
5. **Run tests** — `Pkg.test()`.
6. **Doctests (optional)** — `Pkg.test(; test_args=["doctest"])` with `continue-on-error: true`.

## Scope: CPU Smoke

GitHub-hosted runners typically **do not** expose an NVIDIA GPU. The suite:

- Always runs package-load and export-integrity tests.
- Skips the GPU block when `!LiquidCortex._cuda_available[]` (logs skip).

GPU paths (`SparseBrain` construction, `step!`, cuSPARSE) must be validated on a machine with CUDA (local workstation or GPU CI if added later).

## Related

- [Code Coverage](Code-Coverage)
- [Test Suite](Test-Suite)
- [Infrastructure](Infrastructure)

---

*Last updated: July 28, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `4e2698c` (main)*
