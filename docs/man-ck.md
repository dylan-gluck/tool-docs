# ck - Semantic Search and Drop-in Grep Replacement

A drop-in replacement for grep with semantic search capabilities using embeddings and BM25 full-text search.

## Common Use Cases

- **Grep-style text search**: Basic pattern matching without requiring indexing
- **Semantic search**: Find conceptually similar code (e.g., "error handling" finds try/catch blocks)
- **Full-text search**: BM25 lexical search with ranking for phrase-based queries
- **Hybrid search**: Combine regex patterns with semantic understanding
- **Index management**: Create and maintain searchable codebase indexes

## Essential Flags

| Flag | Description |
|------|-------------|
| `-i, --ignore-case` | Case-insensitive search |
| `-n, --line-number` | Show line numbers in output |
| `-w, --word-regexp` | Match whole words only |
| `-F, --fixed-strings` | Treat pattern as literal string (no regex) |
| `--sem` | Semantic search (finds conceptually similar code) |
| `--lex` | BM25 lexical search for phrase-based queries |
| `--hybrid` | Combine regex and semantic results |
| `--topk N` | Limit results to top N matches |
| `--threshold SCORE` | Minimum score threshold (0.0-1.0) |
| `--index` | Create or update search index |
| `--json` | Output as JSON for scripts/tools |

## Practical Examples

```bash
# Basic grep-style search (no index needed)
ck "error" src/                    # Find text matches
ck -i "TODO" .                     # Case-insensitive search
ck -n "import" lib.py              # Show line numbers

# Semantic search (requires index)
ck --index .                       # Create index first
ck --sem "error handling" src/     # Find related concepts
ck --sem "auth" --limit 5          # Top 5 results only

# Lexical and hybrid search
ck --lex "user authentication"     # Full-text search with ranking
ck --hybrid "async function"       # Regex + semantic combined

# Context and filtering
ck -C 2 "error" src/               # Show 2 lines of context
ck -w "test" .                     # Whole word matches only
ck --json --sem "bug fix" src/     # JSON output for tools
```

## Important Notes

- Default search mode is grep-compatible (regex), no index required
- Semantic search requires creating an index first with `--index`
- Default semantic search threshold is 0.6 and returns top 10 results
- Hybrid RRF scoring uses different thresholds (0.01-0.05) than semantic/lexical (0.0-1.0)
- Supports `--full-section` for Python, JavaScript, TypeScript, and Haskell to return complete functions/classes
- Default excludes apply (.git, node_modules, etc.) - use `--no-default-excludes` to override
