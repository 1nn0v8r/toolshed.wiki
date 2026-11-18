<p align="center">
  <img src="https://raw.githubusercontent.com/1nn0v8r/toolshed/main/docs/images/toolshed-hero.jpg" alt="toolshed" width="100%">
</p>

# Toolshed Documentation Wiki

Welcome to the official documentation wiki for [**toolshed**](https://github.com/1nn0v8r/toolshed), an open-source monorepo of developer tools engineered for faster, leaner, AI-assisted coding.

Every tool in Toolshed lives in its own directory under `tools/<name>`, is self-contained, operates cross-platform (Windows, macOS, Linux), and adheres to zero unnecessary runtime dependencies.

---

## Tool Directory

### Model Context Protocol (MCP) Servers
MCP servers give AI coding assistants (Claude Code, Cursor, Windsurf, Copilot, Antigravity) high-density context while conserving prompt tokens:

| Server | Description | Primary Capabilities |
|---|---|---|
| [**dev-context-mcp**](MCP-Servers#dev-context-mcp) | Token-capped workspace context | Line-bounded file reads, regex search, surgical edits |
| [**diagnostics-trim-mcp**](MCP-Servers#diagnostics-trim-mcp) | Compact compiler and linter output | Deduplication, cascade suppression, code snippets (TypeScript, ESLint, Python, Rust) |
| [**db-schema-mcp**](MCP-Servers#db-schema-mcp) | Safe database schema exploration | Read-only schema introspection and guarded SELECT queries (PostgreSQL, MySQL) |
| [**git-history-mcp**](MCP-Servers#git-history-mcp) | Contextual git history queries | Grouped blames, file churn metrics, line origin discovery |
| [**test-report-mcp**](MCP-Servers#test-report-mcp) | Failure-only test reporting | Isolates failed tests and trims external stack traces (Jest, Vitest, pytest, node:test) |

Detailed configuration and usage examples are available in the [**MCP Servers Guide**](MCP-Servers).

---

### CLI Utilities & Bundlers
Lightweight terminal tools to streamline daily developer tasks and prepare LLM prompts:

| Utility | Description | Primary Capabilities |
|---|---|---|
| [**repo-pack**](CLI-Utilities#repo-pack) | Context bundler for LLM prompts | Token budgeting, Markdown and XML formats, `--priority` file matching |
| [**commit-guard**](CLI-Utilities#commit-guard) | Pre-commit hook and repository scanner | Detects secrets, personal paths, `.env` files, and fixes typography with `--fix` |
| [**env-check**](CLI-Utilities#env-check) | Environment variable auditor | Flags missing or obsolete variables across source files and `.env.example` |
| [**token-count**](CLI-Utilities#token-count) | Token cost estimator | Fast local heuristic estimation or Anthropic API-accurate counting |
| [**changelog-gen**](CLI-Utilities#changelog-gen) | Keep a Changelog generator | Automatically turns conventional git commits into categorized release notes |

Command-line syntax, flag references, and recipes are available in the [**CLI Utilities Guide**](CLI-Utilities).

---

### Safety Hooks
Defensive runtime controls for agentic environments:

- [**claude-code-hooks**](CLI-Utilities#claude-code-hooks): Pre-tool and post-tool hooks for Claude Code preventing destructive bash commands, secret leaks, and unwanted edits.

---

## Core Guides & Playbooks

- [**MCP Servers Guide**](MCP-Servers): Installation, tool reference, and client configuration snippets for Claude Desktop, Cursor, and IDEs.
- [**CLI Utilities Guide**](CLI-Utilities): Full CLI documentation, options, and everyday workflow examples.
- [**Token Optimization Playbook**](Token-Optimization-Playbook): Actionable patterns to cut LLM prompt token consumption by up to 80%.
- [**Contributing & Releasing Guide**](Contributing-and-Releasing): Monorepo design rules, branch protection standards, and semantic version tagging.

---

## Repository Principles

1. **Self-Contained Tools**: Each tool in `tools/<name>` has its own `package.json`, tests, and documentation. No tool imports another tool.
2. **Zero Unnecessary Runtime Dependencies**: Built with native Node.js libraries (`node:fs`, `node:child_process`, `node:test`, `node:path`) to keep installations instant and attack surfaces minimal.
3. **Cross-Platform Compatibility**: Every tool and test suite runs reliably across Windows, macOS, and Linux.
4. **Punctuation Hygiene**: Plain ASCII punctuation only throughout documentation, commit messages, and UI text.
