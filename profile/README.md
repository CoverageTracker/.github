# CoverageTracker

Self-hosted code quality tracking for GitHub repos — coverage, cyclomatic complexity,
and duplication, with trend charts, per-PR checks, and README badges.

Runs entirely on your own Cloudflare account (Worker + D1). Your data stays in your
own database — no SaaS, no subscriptions, no third-party access to your metrics.

## Projects

- **[coverage-tracker](https://github.com/CoverageTracker/coverage-tracker)** — the
  core product: a Cloudflare Worker + D1 dashboard, GitHub App, and reusable
  [reporting Action](https://github.com/CoverageTracker/coverage-tracker/tree/main/.github/actions/report)
  that ingests LCOV, Cobertura, JaCoCo, and Go coverage profiles from your CI, plus
  complexity (radon/gocyclo/lizard) and duplication (jscpd) reports. Deploys with a
  single "Deploy to Cloudflare" button.
- **[coveragetracker.dev](https://github.com/CoverageTracker/coveragetracker.dev)** —
  the marketing site and docs, built with SvelteKit and Tailwind, sharing the
  dashboard's theme system (Catppuccin, Gruvbox, Nord, Solarized, Dracula, Tokyo Night).
- **example-* repos** ([go](https://github.com/CoverageTracker/example-go),
  [python](https://github.com/CoverageTracker/example-python),
  [rust](https://github.com/CoverageTracker/example-rust),
  [java](https://github.com/CoverageTracker/example-java),
  [php](https://github.com/CoverageTracker/example-php),
  [typescript](https://github.com/CoverageTracker/example-typescript)) — small,
  idiomatic per-language demo projects that run through the reporting Action and
  feed the live demo dashboard at [demo.coveragetracker.dev](https://demo.coveragetracker.dev).

## Links

- Live demo: [demo.coveragetracker.dev](https://demo.coveragetracker.dev)
- Docs & install guide: [coveragetracker.dev/docs](https://coveragetracker.dev/docs)
