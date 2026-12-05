# Contributing to Streamline

Thank you for your interest in contributing to Streamline.

## Workflow

1. Fork the repository and create a short-lived branch from `main` (for example, `feat/your-change` or `fix/your-bug`).
2. Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages and PR titles:
   - `feat:` new functionality
   - `fix:` bug fixes
   - `perf:` performance improvements
   - `docs:` documentation updates
   - `ci:` CI and release workflow changes
   - `chore:` maintenance and packaging tasks
3. Keep changes focused and include workspace unit or integration tests for new behavior.

## Local Checks Before Opening a PR

Run the verification suite from the repository root:

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
python3 tools/skill-lint.py --strict skills
```

## Safety and Hygiene Requirements

- Preserve Unix-only `PinnedDir` (`O_NOFOLLOW`) invariants in `streamline-safe` and bounded output scanning in `streamline-conveyor`.
- Never commit secrets, grant credentials, private hostnames, or LAN IP literals.
- Keep all tracked text files free of em dashes (`U+2014`) and en dashes (`U+2013`), enforced automatically by CI.
- Verify no stray credentials or private paths exist before pushing.
