# Contributing & Releasing Guide

Toolshed follows a disciplined monorepo architecture and branch management strategy.

---

## Repository Principles

1. **Independent Tools**: Every tool in `tools/<name>` must be independently installable and runnable. Tools must never depend on each other's source trees.
2. **Zero Unnecessary Runtime Dependencies**: Prefer Node.js built-ins (`node:fs`, `node:child_process`, `node:test`, `node:path`) over external npm packages where practical.
3. **Cross-Platform Compatibility**: Every tool must run reliably on Windows, macOS, and Linux.
4. **Punctuation and Styling**: In documentation, commits, and UI text, stick to plain ASCII punctuation (avoid em dashes or unicode ellipsis characters).

---

## Branch Protection & Development Flow

The `main` branch is protected by strict GitHub rulesets:

1. **Direct pushes are forbidden**: All modifications must arrive via pull requests.
2. **Issue Linking**: Every pull request body must explicitly reference an existing open tracking issue using `Closes #<id>` or `Refs #<id>`.
3. **Required Checks**:
   - `linked-issue`: Confirms an open issue is linked.
   - `changelog`: Confirms `CHANGELOG.md` reflects the change.
   - `commit-guard`: Confirms no secrets or personal paths are introduced.
   - `gitleaks`: Verifies commit diffs are secret-free.
   - `ci`: Matrix test suite across Node 20 and Node 22 on Linux, Windows, and macOS.
4. **Linear Trunk**: PRs are merged via squash or rebase to keep history linear.

---

## Adding a New Tool

1. Create directory `tools/<tool-name>/`.
2. Provide standard files:
   - `package.json` (with name, version `0.1.0`, scripts `test` and `typecheck`).
   - `jsconfig.json` (or `tsconfig.json` for typecheck).
   - `README.md` (overview, installation, usage, configuration).
   - `CHANGELOG.md` (Keep a Changelog format with `## Unreleased`).
   - `.npmrc` and `.gitignore`.
3. Add entry to the tools table in the root `README.md`.
4. Ensure tests run via `npm test` using `node:test`.

---

## Releasing a Tool

Tools are versioned independently using Semantic Versioning. Releases are tagged per tool:

1. Update `package.json` to the target version (e.g. `0.2.0`).
2. Move `## Unreleased` notes in `tools/<tool>/CHANGELOG.md` to `## 0.2.0 - YYYY-MM-DD`.
3. Merge the release PR to `main`.
4. Create and push an annotated git tag:
   ```bash
   git tag -a <tool-name>@<version> -m "<tool-name> <version>"
   git push origin <tool-name>@<version>
   ```
5. Draft a GitHub release for that tag.
