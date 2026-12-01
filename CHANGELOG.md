# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [0.1.2] - 2026-12-02

### Changed

- Published on npm as `@evolurise/woocommerce-agent-ready`: `npx -y @evolurise/woocommerce-agent-ready https://shop.example.com`. README install instructions updated; running from GitHub still works.

## [0.1.1] - 2026-11-30

### Fixed

- Release workflow: it read `secrets` in a step `if`, which GitHub rejects, so the workflow file was invalid and every push showed a failed run.

### Changed

- Runs straight from GitHub: `npx -y github:walidsadfi-evolurise/woocommerce-agent-ready <url>` (the package now builds on `prepare`).
- npm package named `@evolurise/woocommerce-agent-ready` ahead of its first publication; the command stays `woo-agent-ready`. Publishing uses npm trusted publishing (OIDC) instead of a stored token (see `RELEASING.md`).
- Docker image built for `linux/amd64` and `linux/arm64`.

## [0.1.0] - 2026-11-04

### Added

- Seven read-only checks: Store API, product data completeness, product
  structured data, robots.txt, MCP detection, headless cart foundation, latency.
- Score out of 100 with grade and a fix for every finding.
- Terminal, JSON and self-contained HTML reports.
- `--min-score` exit code for CI gates.
- Library export (`runAudit`, `renderHtml`, `renderTerminal`).
- Test suite with a configurable in-process mock store and unit tests for the pure helpers.
- Control probe in the MCP check so authentication walls do not count as MCP servers.
