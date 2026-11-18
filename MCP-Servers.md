# Model Context Protocol (MCP) Servers

Toolshed provides specialized MCP servers designed to furnish AI models with high-precision context without blowing up the token budget.

---

## dev-context-mcp

Token-budgeted workspace search, file reading, and editing.

### Key Tools
- `read_file`: Reads file content within line limits and byte boundaries.
- `edit_file`: Applies single-target surgical string replacements with verification.
- `search_files`: Regex or literal file searching with token-capped outputs.
- `list_directory`: Shallow or nested directory listings.

### Configuration
```json
{
  "mcpServers": {
    "dev-context": {
      "command": "node",
      "args": ["path/to/toolshed/tools/dev-context-mcp/bin/server.js"]
    }
  }
}
```

---

## diagnostics-trim-mcp

Compiler and linter error trimmer that eliminates redundant cascade failures and extracts code snippets.

### Key Tools
- `trim_diagnostics`: Parses raw compiler or linter output text and formats it into compact error summaries.
- `check_diagnostics`: Runs a command (e.g. `npm run typecheck`, `cargo check`, `ruff check .`) and returns trimmed diagnostic output.

### Supported Parsers
- **TypeScript**: `tsc` single-line and multi-line errors.
- **ESLint**: standard compact output and JSON formatted reports.
- **Python**: Pyright and Ruff diagnostic formats.
- **Rust**: `cargo check` and `rustc` compiler error lines.

### Configuration
```json
{
  "mcpServers": {
    "diagnostics-trim": {
      "command": "node",
      "args": ["path/to/toolshed/tools/diagnostics-trim-mcp/bin/server.js"]
    }
  }
}
```

---

## db-schema-mcp

Safe database exploration tool for PostgreSQL and MySQL.

### Key Capabilities
- Read-only schema introspection (tables, columns, foreign keys, indexes).
- Guarded SELECT query runner (blocks destructive mutations such as DROP, DELETE, UPDATE, INSERT, ALTER).
- Auto-limits returned row counts to preserve prompt tokens.

### Configuration
```json
{
  "mcpServers": {
    "db-schema": {
      "command": "node",
      "args": ["path/to/toolshed/tools/db-schema-mcp/bin/server.js"],
      "env": {
        "DATABASE_URL": "postgresql://user:password@localhost:5432/mydb"
      }
    }
  }
}
```

---

## git-history-mcp

Answers "why was this code written this way?" using targeted git queries.

### Key Tools
- `file_history`: Commit log for a single file with diff summaries.
- `grouped_blame`: Blames lines grouped by commit author and message instead of line-by-line dumps.
- `churn`: Identifies the most frequently changed files in the repository.
- `line_origin`: Finds the exact commit that introduced a specific line.

### Configuration
```json
{
  "mcpServers": {
    "git-history": {
      "command": "node",
      "args": ["path/to/toolshed/tools/git-history-mcp/bin/server.js"]
    }
  }
}
```

---

## test-report-mcp

Runs test runners (Jest, Vitest, Node test runner, pytest) and filters out all passing tests, returning only actionable failures.

### Key Features
- Isolates failed test names, assertions, and line numbers.
- Trims deep node_modules stack frames to minimize context size.

### Configuration
```json
{
  "mcpServers": {
    "test-report": {
      "command": "node",
      "args": ["path/to/toolshed/tools/test-report-mcp/bin/server.js"]
    }
  }
}
```
