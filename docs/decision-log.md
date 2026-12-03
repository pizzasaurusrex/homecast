# Decision Log

## 2026-12-02 — Enable Dependabot version updates

Added `.github/dependabot.yml` for weekly `gomod` and `github-actions` updates.
Previously only Dependabot security updates were enabled, so routine version
bumps never arrived. Commit prefixes (`chore(deps)`, `ci(deps)`) match the
project's conventional-commit style. Open PRs are capped at 5 per ecosystem to
limit noise.
