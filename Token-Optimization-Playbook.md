# Token Optimization Playbook

When developing with AI assistants, prompt token bloat increases cost, slows down response latency, and exhausts context windows. Toolshed tools are built specifically to counter token inflation.

---

## 1. Prioritized File Packing (`repo-pack`)

Instead of dumping an entire repository or relying on naive glob dumps:

1. **Set strict token limits**: Use `--max-tokens` to guarantee prompts fit within desired context boundaries (e.g. 16k or 32k tokens).
2. **Use Priority Matching**: Use `--priority` to load core contracts, schemas, and README docs first before application logic:
   ```bash
   repo-pack --priority "src/types.ts" --priority "src/core/*.ts" --max-tokens 24000
   ```
3. **Automate Default Exclusions**: `repo-pack` automatically omits lockfiles, minified bundles, build outputs, and test artifacts.

---

## 2. Compact Diagnostics (`diagnostics-trim-mcp`)

Standard compiler and linter outputs frequently generate hundreds of lines of noise for a single missing import or type mismatch:

- **Deduplication**: Suppresses repeated identical warnings across multiple files.
- **Cascade Filtering**: When a missing module triggers 50 secondary errors, only the root failure is reported.
- **Code Snippet Highlighting**: Shows only the relevant source lines with line and column markers.

Use `check_diagnostics` or `trim_diagnostics` instead of pasting raw terminal logs into the conversation.

---

## 3. Failure-Only Test Summaries (`test-report-mcp`)

When running a test suite with 200 tests where only 2 fail:

- Standard terminal output prints 200 passing test lines.
- `test-report-mcp` discards all passing test records and extracts only the failed assertions, line numbers, and truncated stack frames.
- Reduces test output token volume by over 90%.

---

## 4. Guarded Database Exploration (`db-schema-mcp`)

Avoid asking an assistant to write `SELECT * FROM table`:

- Introspect schema definitions, table structures, and relations without fetching data rows.
- Run safe, row-capped queries to examine sample records without risking context saturation or unintended mutations.
