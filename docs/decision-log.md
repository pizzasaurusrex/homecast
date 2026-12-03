# Decision Log

## 2026-12-02 — Enable Dependabot version updates

Added `.github/dependabot.yml` for weekly `gomod` and `github-actions` updates.
Previously only Dependabot security updates were enabled, so routine version
bumps never arrived. Commit prefixes (`chore(deps)`, `ci(deps)`) match the
project's conventional-commit style. Open PRs are capped at 5 per ecosystem to
limit noise.

## 2026-12-03 — Pin golangci-lint in CI

CI installed `golangci-lint@latest`, so a new linter release (v2.15.0 added an
`errcheck` finding in `cmd/homecast/serve.go`) failed every PR without any code
change. The version is now pinned via `GOLANGCI_LINT_VERSION` in
`.github/workflows/ci.yml` and must be bumped by hand: Dependabot does not
track `go install` commands.
