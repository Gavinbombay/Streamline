---
name: github-repo-design
description: Definitive v2 standard for preparing, polishing, auditing, and releasing public open-source GitHub repositories. Covers repo layout, README and HOW-IT-WORKS blueprints, offline-safe GitHub Actions CI templates, SemVer releases, mandatory security audit and pre-push hygiene gates, and a 10-point 60-second scoring rubric.
---

# GitHub Repo Design Skill (v2)

Use this skill whenever creating, polishing, auditing, or releasing a public open-source GitHub repository. It synthesizes the proven patterns across **Thaladex**, **Beacon**, **Diffuser**, **Streamline**, **Cadence**, **Columbus**, **diffuser-control-room**, and **mcpcheck** into one repeatable bar.

## 1. Standard Root & `docs/` Layout

Keep the repository root clean and predictable (**10 to 16 top-level entries**). Never commit internal run logs (`RUN*_REPORT.md`, `SHA256SUMS.run*`), scratch dumps, archived `kit/` trees, or private or local-only skill folders. In dual-use repos, hide local-only directories with `.git/info/exclude` instead of polluting `.gitignore` or committing private files.

### Required root files
- `README.md`: Showcase entry point (8 KB to 25 KB, scannable, never an internal dev dump).
- `HOW-IT-WORKS.md`: Plain-English operator guide (mental model, module map, runtime paths, request lifecycle, health/logs, failure modes).
- `DESIGN.md`: Concise 1-page architectural boundaries and invariants.
- `AUDIT.md`: Latest independent security audit record (`CLEAN_PASS`, audited commit SHA, finding counts, verified controls, test counts).
- `LICENSE`: Apache-2.0 (or explicit approved OSS license).
- `NOTICE`: Copyright, license pointer, and third-party asset/font attributions.
- `.gitignore` and `.gitattributes`.
- Optional: `BENCHMARKS.md` (for performance-sensitive repos like Thaladex with reproducible benchmark scripts).

### Standard `docs/` layout
- `docs/SECURITY.md`: Supported versions, explicit operator trust boundaries (loopback defaults, size caps, auth requirements), and private vulnerability reporting via GitHub Security Advisories.
- `docs/assets/<repo>-mark.png`: Square brand mark rendered at `width="88"` at the top of `README.md`.
- `docs/assets/<repo>-hero.jpg`: Widescreen `16:9` editorial hero banner (dark slate/obsidian with warm amber-gold/teal accents, **zero text, zero letters, zero watermarks**).
- `docs/badges/`: Self-hosted local SVG badges (`license.svg`, `build.svg`, `security-audit.svg`). Avoid external `img.shields.io` URLs.
- `docs/social-preview.png`: Optional `1280x640` PNG (< 1 MB, no metadata) for GitHub Settings > General > Social preview (as in Beacon and Streamline).
- `docs/REPO-METADATA.md`: Canonical GitHub About description, topics list, social preview notes, and badge provenance.
- `docs/CAPTURES.md` + `docs/captures/`: Real verified UI or terminal captures with exact reproduction commands (as in Beacon and Streamline).
- API/policy specs when applicable: `docs/openapi.json`, `docs/command-policy.json` (as in Diffuser).

## 2. Exact `README.md` Blueprint (Top to Bottom)

Follow this exact order so every repository reads as part of one cohesive family:

1. **Centered 88px mark**:
   ```html
   <p align="center"><img src="docs/assets/<repo>-mark.png" alt="<Repo> mark" width="88"></p>
   ```
2. **Title and one-line tagline** (3 to 6 words):
   ```markdown
   # <Repo>

   ### <Three to six word tagline.>
   ```
   Examples: `Your sites. One front door.` (Beacon), `Your context. One enforced workflow.` (Streamline), `One request. The right worker.` (Diffuser).
3. **Self-hosted local SVG badges** (3 badges max):
   - License (`docs/badges/license.svg` -> `LICENSE`)
   - Verified build/test count (`docs/badges/build.svg` -> `#quickstart` or CI)
   - Security audit (`docs/badges/security-audit.svg` -> `AUDIT.md`)
4. **Widescreen `16:9` zero-text hero artwork**:
   ```markdown
   ![<Descriptive alt text>](docs/assets/<repo>-hero.jpg)
   ```
5. **Bold one-sentence summary + inline navigation bar**:
   ```markdown
   **<One crisp sentence explaining what the program is and what problem it solves.>**

   [For AI agents](#for-ai-agents) · [How it works](HOW-IT-WORKS.md) · [Architecture](#architecture) · [Quickstart](#quickstart) · [Security notes](docs/SECURITY.md) · [Security audit](AUDIT.md)
   ```
6. **Core `##` sections in order**:
   - `## Features`: 5 to 7 crisp bullets focused on concrete guarantees.
   - `## For AI agents`: Exact auth handshake, base endpoints, MCP tool or CLI contract, and a compact reference table so agents can operate the tool without guessing.
   - `## Architecture`: Clean `mermaid` `flowchart LR` diagram (quote labels containing parentheses or brackets; never expose internal hostnames or legacy prefixes).
   - `## Screenshots` (if applicable): Real verified captures backed by `docs/CAPTURES.md`.
   - `## Quickstart`: Copy-pasteable build, config, and health check commands.
   - `## Benchmarks` (if applicable): Key numbers with hardware context and link to `BENCHMARKS.md`.
   - `## Capability status`: Honest table separating proven features from staged, optional, or experimental ones.
   - `## Security notes` / `## Security audit`: Honest trust boundaries and links to `AUDIT.md` and `docs/SECURITY.md`.
   - `## License`: License name + `NOTICE` link.

## 3. `HOW-IT-WORKS.md` Template

Every public repo needs a plain-English `HOW-IT-WORKS.md` modeled on Thaladex and Cadence:

```markdown
# How <Repo> Works

<One paragraph: what binary or service it is, key safety invariants, and graceful degradation when optional dependencies are unavailable.>

## Mental model

- **<Component 1>**: <Plain-English analogy and on-disk/runtime role.>
- **<Component 2>**: <How requests or data move through it.>
- **<Entry points>**: <CLI, loopback HTTP, or MCP stdio interfaces.>

## Overview and purpose

| Module | Job |
| --- | --- |
| `<module>` | <One-line responsibility> |

## Runtime location

- Config format, default loopback bind (`127.0.0.1:<port>`), state paths, and file permissions (`0600` configs, `0700` state dirs).
- Exact CLI subcommands (`init`, `serve`, `verify`, etc.) and optional sidecar endpoints.

## Request lifecycle

```mermaid
flowchart LR
    Caller["Caller (CLI, Agent, or Browser)"] --> Entry["Entry point"]
    Entry --> Guard["Validation / Auth Guard"]
    Guard --> Core["Core Engine"]
    Core --> Store["Local State / Output"]
```

## Health, logs, and verification

- Exact health endpoint or CLI self-check command, log destination (`stderr` / journald), and expected exit codes.

## Failure modes and guardrails

| Failure mode | System behavior | Operator recovery |
| --- | --- | --- |
| <Condition> | <Fail-closed / fallback behavior> | <Concrete fix> |
```

## 4. Offline-Safe GitHub Actions CI Templates

Every public repo must ship `.github/workflows/ci.yml` that runs cleanly on `ubuntu-latest` with **no GPU, NPU, cloud credentials, or external network dependencies** beyond standard toolchain/package installs. Always include `permissions: { contents: read }`, `concurrency` cancellation, and a tracked-file em/en dash hygiene check.

### A. Rust CI Template (Thaladex / mcpcheck pattern)
```yaml
name: CI

on:
  push:
    branches: ["main"]
  pull_request:

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

env:
  CARGO_TERM_COLOR: always

jobs:
  rust:
    name: Format, Clippy & Test
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with:
          components: rustfmt, clippy
      - uses: Swatinem/rust-cache@v2
      - run: cargo fmt --all -- --check
      - run: cargo check --workspace --all-targets --locked
      - run: cargo clippy --workspace --all-targets --locked -- -D warnings
      - run: cargo test --workspace --locked

  hygiene:
    name: Style Hygiene
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Verify zero em dashes (U+2014) and en dashes (U+2013)
        run: |
          python3 -c 'import subprocess, sys
          exts = (".rs", ".py", ".md", ".yml", ".yaml", ".toml", ".sh", ".html", ".js", ".css")
          bad = []
          for p in subprocess.check_output(["git", "ls-files"], text=True).splitlines():
              if not p.endswith(exts):
                  continue
              t = open(p, encoding="utf-8", errors="replace").read()
              for ch, name in (("\u2014", "em dash"), ("\u2013", "en dash")):
                  if ch in t:
                      bad.append(f"{p}: {t.count(ch)} {name}")
          if bad:
              sys.stderr.write("\n".join(bad) + "\n")
              sys.exit(1)
          print("OK: zero em/en dashes.")'
```
*(Optional for Rust crates: add a `#![forbid(unsafe_code)]` grep check as in Thaladex, and a `cargo install --path . --locked` CLI smoke + exit-code check as in mcpcheck.)*

### B. Python CI Template (Cadence / Columbus pattern)
```yaml
name: CI

on:
  push:
    branches: ["main"]
  pull_request:

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  python:
    name: Syntax Compile & Offline Tests
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Compile all Python files
        run: python3 -m py_compile $(git ls-files '*.py')
      - name: Run offline unit tests
        run: python3 -m unittest discover -s tests -v
      - name: Verify zero em/en dashes
        run: |
          python3 -c 'import subprocess, sys
          exts = (".py", ".md", ".yml", ".yaml", ".toml", ".sh", ".json")
          bad = []
          for p in subprocess.check_output(["git", "ls-files"], text=True).splitlines():
              if not p.endswith(exts):
                  continue
              t = open(p, encoding="utf-8", errors="replace").read()
              for ch, name in (("\u2014", "em dash"), ("\u2013", "en dash")):
                  if ch in t:
                      bad.append(f"{p}: {t.count(ch)} {name}")
          if bad:
              sys.stderr.write("\n".join(bad) + "\n")
              sys.exit(1)
          print("OK: zero em/en dashes.")'
```

### C. Static / Web + Python Server CI Template (diffuser-control-room pattern)
Start from the Python CI template above and add:
- Offline server unit tests (`unittest`) with mocked backend fixtures (never require live LAN services).
- If standalone `.js` files exist, run `node --check <file>` on each tracked JS file.
- Verify HTML assets reference only local/relative paths (no broken internal LAN URLs).

## 5. GitHub Releases & SemVer Tagging Checklist

1. **Match manifest version**: Tag `vX.Y.Z` to match `Cargo.toml`, `pyproject.toml`, or documented release version (e.g., `v0.3.3`, `v1.0.0`).
2. **Green CI first**: Wait for `.github/workflows/ci.yml` to pass green on `main` before creating the release.
3. **Audit parity**: Confirm `AUDIT.md` reflects the audited commit SHA and `CLEAN_PASS`.
4. **Publish release**:
   ```sh
   gh release create vX.Y.Z \
     --repo <owner>/<Repo> \
     --title "<Repo> vX.Y.Z" \
     --notes-file /tmp/release-notes.md
   ```
   Keep release notes crisp: **Highlights**, **Security Audit baseline**, and **CI verification** (zero em/en dashes).
5. **Repo metadata**: Sync About description and topics via `gh repo edit <owner>/<Repo> --description "..." --add-topic ...`, and record the social preview (`docs/social-preview.png`, 1280x640 PNG < 1 MB) in `docs/REPO-METADATA.md` for manual upload in GitHub Settings.

## 6. Mandatory Pre-Push Security & Hygiene Gates

No public commit or push may bypass these gates:

1. **Security Audit Gate (mandatory for ANY new runtime code)**:
   - Any new or modified runtime code hitting GitHub MUST pass a high-reasoning security audit before release.
   - Loop `Fix -> Re-Audit` until `CLEAN_PASS` (`0` open confirmed findings, `0` unresolved validation items, all automated validators passing).
   - Update `AUDIT.md` with the audited commit SHA, scope, verified controls, and test counts.
   - *(Docs-only or CI-only commits on already-audited code do not require re-auditing unchanged runtime code.)*
2. **Pre-Push Hygiene Scan (on a clean `git archive` snapshot)**:
   - Never run secret/PII scanners directly against a working tree containing multi-GB build directories (`target/`, `node_modules/`). Always export a clean `git archive HEAD` snapshot first:
     ```sh
     rm -rf /tmp/<label>-scan && mkdir -p /tmp/<label>-scan
     git archive HEAD | tar -x -C /tmp/<label>-scan
     # Run your secret, PII, and path hygiene scanner against /tmp/<label>-scan
     rm -rf /tmp/<label>-scan
     ```
   - Require `0` secret, credential, PII, or private-path hits before committing.
3. **Public vs. Personal Edition Rule**:
   - Never commit private workstation paths (`/srv/...`, `/home/<user>/...`), internal scanner paths, private infrastructure names, or local machine nicknames (even inside unit test fixtures or skill templates) into public OSS repositories. Keep local environment specifics strictly outside public repos.
3. **Curated public mirror rule**:
   - When syncing from an internal working repo to a public mirror, sync only audited source files. **NEVER overwrite the curated public `README.md` with an internal dev `README.md`.**
4. **Mandatory Commit Identity**:
   - Author and commit all public commits as:
     ```sh
     GIT_AUTHOR_NAME="<GitHubHandle>" \
     GIT_AUTHOR_EMAIL="<id>+<GitHubHandle>@users.noreply.github.com" \
     GIT_COMMITTER_NAME="<GitHubHandle>" \
     GIT_COMMITTER_EMAIL="<id>+<GitHubHandle>@users.noreply.github.com" \
     git commit -m "<message>"
     ```
   - NEVER use placeholder emails (`owner@example.com`, `builder@example.com`, `you@example.com`, `*.example.com`, or empty emails).
5. **Hard Prose & Brand Rules**:
   - **ZERO em dashes (`\u2014`) and ZERO en dashes (`\u2013`)** anywhere in docs, comments, CI workflows, release notes, or commit messages.
   - Use consistent, public-facing product names everywhere in prose and diagrams (never internal binary or legacy codenames).
   - **Hardware-agnostic & PII-free**: No private LAN IPs (`10.0.0.x`), no `/home/<user>` paths, no personal emails, no internal box codenames.
   - **Never print secrets, tokens, API keys, or credentials** in files, logs, or chat.
6. **Owner approval**: Never push publicly to GitHub without explicit owner approval.

## 7. Quick 10-Point Repo Scoring Rubric (60-Second Audit)

Score 1 point per check. Target **10/10** before publishing or cutting a release.

| # | Check | Pass Criteria |
| --- | --- | --- |
| 1 | **Clean Root & `docs/`** | 10 to 16 root entries; zero run logs, scratch dumps, or private files. |
| 2 | **`README.md` Blueprint** | Centered 88px mark, tagline, 3 local SVG badges, 16:9 zero-text hero, bold summary + nav bar, `For AI agents`. |
| 3 | **Operator & Design Docs** | `HOW-IT-WORKS.md` and `DESIGN.md` present, accurate, and include honest capability status. |
| 4 | **Security Audit & Policy** | `AUDIT.md` shows `CLEAN_PASS` for audited code; `docs/SECURITY.md` states trust boundaries. |
| 5 | **License & Provenance** | `LICENSE` and `NOTICE` present; any screenshots documented in `docs/CAPTURES.md`. |
| 6 | **Offline-Safe CI** | `.github/workflows/ci.yml` passes green on `ubuntu-latest` with `contents: read` and no hardware/secret deps. |
| 7 | **SemVer Release** | GitHub Release (`vX.Y.Z`) published matching manifest version with clean notes. |
| 8 | **Repo Metadata** | About description and topics set via `gh repo edit`; `docs/REPO-METADATA.md` and `docs/social-preview.png` ready. |
| 9 | **Hygiene & Prose Gate** | Hygiene scanner reports 0 hits; zero em/en dashes; zero LAN IPs, PII, private paths, or secrets. |
| 10 | **Commit & Mirror Discipline** | 100% verified GitHub noreply commit identity; curated showcase `README.md` preserved on mirror syncs. |
