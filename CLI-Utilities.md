# CLI Utilities Guide

Toolshed provides zero-runtime-dependency CLI utilities built for automation, safety, and token conservation.

---

## repo-pack

Packs repository files into a single structured Markdown or XML document for LLM prompts, respecting strict token budgets.

### Installation
```bash
cd tools/repo-pack
npm install -g .
```

### Usage Examples
```bash
# Pack repository into Markdown with a 32k token budget
repo-pack --max-tokens 32000 --out prompt-context.md

# Prioritize critical files (e.g. schemas, core entrypoints) before secondary files
repo-pack --priority "src/schema.ts" --priority "src/types/*.ts" --max-tokens 16000

# Pack a specific subfolder with line numbers in XML format
repo-pack src/services --format xml --line-numbers --out services.xml
```

### Key Flags
- `--priority <glob>`: Guarantees matching files are budgeted first (Tier -1).
- `--max-tokens <int>`: Upper limit on total estimated prompt tokens.
- `--include <glob>` / `--exclude <glob>`: Filter target paths.
- `--format <markdown|xml>`: Output structure format.
- `--line-numbers`: Prepend 1-based line numbers to file code blocks.

---

## commit-guard

Pre-commit hook and repository scanner that detects sensitive data, private paths, uncommitted secrets, and typography defects.

### Installation & Hook Setup
```bash
cd tools/commit-guard
npm install -g .

# Install as git pre-commit hook in your repository
commit-guard hook install
```

### Usage Examples
```bash
# Scan currently staged git changes
commit-guard check --staged

# Scan all tracked files in the repository
commit-guard check --all

# Automatically fix typographic punctuation in staged files
commit-guard check --staged --fix
```

### Features
- **Secret Detection**: Detects AWS keys, GitHub tokens, OpenAI and Anthropic keys, JWTs, Stripe keys, and private SSH keys.
- **Path Sanitization**: Detects leaked personal local home paths (e.g. `C:\Users\...` or `/home/...`).
- **Typography Normalization**: When `text.typography` is enabled, flags non-ASCII punctuation (em dashes, en dashes, and ellipses) and converts them to standard ASCII (`--`, `-`, `...`) with `--fix`.

---

## env-check

Validates that environment variables referenced in application source code match `.env.example`.

### Usage
```bash
cd tools/env-check
node bin/env-check.js
```

### Checks
- Warns about variables read via `process.env.<VAR>` or `os.environ[<VAR>]` missing from `.env.example`.
- Flags obsolete variables documented in `.env.example` that are never referenced in code.

---

## token-count

Calculates exact or estimated token counts across files and folders.

### Usage
```bash
cd tools/token-count
node bin/token-count.js src/
```

- Fast local heuristic (approximately 4 characters per token).
- Exact counts via Anthropic API when `ANTHROPIC_API_KEY` is provided.

---

## changelog-gen

Generates Keep a Changelog compliant entries directly from conventional git commit messages.

### Usage
```bash
cd tools/changelog-gen
node bin/changelog-gen.js --since v0.1.0
```

- Supports mono-repo tool prefixes (e.g. `repo-pack: add --priority flag`).
- Groups changes into Added, Changed, Deprecated, Removed, Fixed, and Security.

---

## claude-code-hooks

Safety hooks for Claude Code workflows.

### Installation
```bash
cd tools/claude-code-hooks
node bin/install.js
```

### Protections
- Blocks reading files containing credentials (`.env`, `.npmrc`, SSH keys).
- Warns or blocks destructive commands (`rm -rf`, `DROP DATABASE`, force pushes).
- Automatically formats modified files post-edit.
