# Contributing to Quantara

Thanks for your interest in Quantara! This is the org-wide default — every repo has
its own `CONTRIBUTING.md` with repo-specific setup steps; read that one first if
you're already looking at a specific repo.

## Where to start

- **[quantara-core](https://github.com/quantarahq/quantara-core)** — Java/Spring
  Boot backend and the Rust/Soroban contract. Look for
  [`good-first-issue`](https://github.com/quantarahq/quantara-core/labels/good-first-issue).
- **[quantara-web](https://github.com/quantarahq/quantara-web)** — Next.js/TypeScript
  dashboard. Look for
  [`good-first-issue`](https://github.com/quantarahq/quantara-web/labels/good-first-issue).
- **[quantara-toolkit](https://github.com/quantarahq/quantara-toolkit)** — not open
  for implementation PRs yet; open a design-discussion issue there instead.

## General expectations

- Small, focused commits with descriptive messages (loose
  [Conventional Commits](https://www.conventionalcommits.org/) style).
- Run the repo's own test/lint/format commands before opening a PR — CI runs the
  same checks, so there should be no surprises.
- Keep PRs scoped to one concern.

## Code of Conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md). Be kind.
