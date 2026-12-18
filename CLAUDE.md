## Code Intelligence (codemap)

This project is indexed with codemap for semantic code search,
symbol lookup, dependency analysis, and PageRank file ranking.

### MCP Tools

| Tool | Description |
|------|-------------|
| `mcp__codemap__search_code` | Hybrid vector + BM25 semantic code search |
| `mcp__codemap__search_symbols` | Find functions, classes, types by name |
| `mcp__codemap__read_file` | Read full source or a line range (`from`/`to` params) |
| `mcp__codemap__get_file_summary` | File overview with symbols and line count |
| `mcp__codemap__get_index_stats` | Index statistics (files, chunks, size) |
| `mcp__codemap__get_dependencies` | Files this file imports (outgoing) |
| `mcp__codemap__get_dependents` | Files that import this file (incoming) |
| `mcp__codemap__get_file_rank` | PageRank importance score |
| `mcp__codemap__find_cycles` | Detect circular dependencies |
| `mcp__codemap__get_coupling_metrics` | Afferent/efferent coupling analysis |
| `mcp__codemap__get_depgraph_stats` | Aggregate dependency graph statistics |
| `mcp__codemap__reindex` | Re-index the codebase |
| `mcp__codemap__rebuild_depgraph` | Rebuild dependency graph |

### CLI Commands

| Command | Description |
|---------|-------------|
| `codemap search <query>` | Hybrid vector + BM25 semantic code search |
| `codemap symbols <query>` | Find functions, classes, types by name |
| `codemap read <file>` | Read full source or line range (`--from N --to M`) |
| `codemap summary <file>` | File overview with symbols and line count |
| `codemap status` | Index statistics (files, chunks, size) |
| `codemap deps <file>` | Files this file imports (outgoing) |
| `codemap dependents <file>` | Files that import this file (incoming) |
| `codemap rank [file]` | PageRank importance score |
| `codemap cycles` | Detect circular dependencies |
| `codemap coupling` | Afferent/efferent coupling analysis |
| `codemap graph-stats` | Aggregate dependency graph statistics |
| `codemap index` | Re-index the codebase |
| `codemap rebuild-depgraph` | Rebuild dependency graph |

### When to Use

- **Reading files**: `read_file` to read full source or a line range (e.g. lines 10–50) — works across all connected projects
- **Before editing**: `search_code` or `search_symbols` to find relevant files
- **Understanding impact**: `get_dependents` to see what breaks if you change a file
- **Architecture review**: `get_coupling_metrics` and `find_cycles` for code health
- **Navigation**: `get_file_rank` to identify the most important files
- **Cross-project**: Any `codemap-<name>` MCP servers (e.g. `codemap-frontend`) are connected projects — use their tools to search and trace dependencies across your stack
- **Which codemap to use**: `codemap` is always the current project — use it by default. Only use `codemap-<name>` when you need to look up code in that specific project (e.g. checking an API contract, tracing a shared type, or understanding how the other side works)
