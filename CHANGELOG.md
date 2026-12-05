# Changelog

All notable changes to Streamline are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Zero-compile release packaging via `dist-workspace.toml`, `.github/workflows/release.yml` (macOS `arm64`/`x86_64` and Linux `x86_64` archives, SHA-256 checksums, shell installer, and Homebrew tap automation), and `[package.metadata.binstall]` in `Cargo.toml`.
- Community governance files: `CHANGELOG.md`, `CONTRIBUTING.md`, root `SECURITY.md`, GitHub issue forms (`bug_report.yml`, `benchmark_receipt.yml`, `feature_request.yml`), and `PULL_REQUEST_TEMPLATE.md`.
- Top-of-fold quickstart install commands and copy-paste MCP JSON client config snippet in `README.md`.

## [0.1.1] - 2026-11-22

### Added
- Single-binary Rust governance catalog, Streamable HTTP + stdio MCP server, and REST tool API (45 tools across 5 workspace crates).
- Mechanical rule acknowledgement gate (`412 RULES_ACK_REQUIRED` until `ack_rules` matches `rules_sha256`).
- Tag-scoped SHA-256 hashed grant credentials, uniform `404` isolation, and `streamline-safe` high-entropy secret/private-IP redaction gate (`422 REDACTION_BLOCKED`).
- Unix-only `PinnedDir` (`O_NOFOLLOW`) root-walked descriptor pinning and bounded `streamline-conveyor` worker staging, cross-family acceptance, cleanup quarantine, and JSONL trajectory export.
- Scalable Trio+ engine (`P0` to `P4`), `OWN` decision lock, `D -> I -> T -> A -> L` requirement tracking, `check_sync`, central `lessons_learned`, `DOC_PENDING_OWNER`, and `AUDIT_PENDING` closeout gates.
- Embedded zero-CDN workspace UI with OFL fonts, `Calm mode`, optional `presence_plugin_dir` slot, and `/downloads/streamline-skills.zip`.

[Unreleased]: https://github.com/Gavinbombay/Streamline/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/Gavinbombay/Streamline/releases/tag/v0.1.1
