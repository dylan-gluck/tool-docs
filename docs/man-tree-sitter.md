# tree-sitter

Parse and analyze source code using incremental parsing with language grammars.

## Common Use Cases

- Parse and query source code syntax trees for code analysis and transformation
- Extract specific patterns from source code across multiple programming languages
- Generate syntax trees for language-aware tooling and linters
- Perform incremental parsing for real-time code analysis in editors
- Build language-specific development tools with precise syntax understanding

## Essential Flags

| Flag | Purpose |
|------|---------|
| `build` | Build a parser from a grammar definition |
| `generate` | Generate parser code from language grammar |
| `query` | Execute S-expressions queries against parsed code |
| `highlight` | Apply syntax highlighting to source code |
| `--help` | Display help information for commands |
| `--version` | Show version information |
| `--scope` | Specify the language scope for parsing |
| `--quiet` | Suppress output messages |
| `--debug` | Enable debug output for troubleshooting |

## Practical Examples

**Parse a single file and display the syntax tree:**
```bash
tree-sitter parse example.js
```

**Build a grammar from a grammar definition:**
```bash
tree-sitter build
```

**Generate C code parser from grammar:**
```bash
tree-sitter generate
```

**Parse with specific language scope:**
```bash
tree-sitter parse --scope source.javascript myfile.js
```

**Execute a query against parsed code:**
```bash
tree-sitter query file.js query.scm
```

**Apply syntax highlighting with a queries file:**
```bash
tree-sitter highlight --queries-file highlights.scm code.js
```

## Important Notes

- tree-sitter requires a grammar definition (usually `grammar.js`) in the current directory for building
- Parser generation creates native C code that must be compiled
- Queries use S-expression syntax compatible with Emacs style patterns
- The tool supports incremental parsing for efficient updates to large syntax trees
- Language grammars are community-maintained and available in the tree-sitter GitHub organization
- Performance is optimized for real-time editing scenarios with minimal re-parsing

**Key Warning**: Generated parsers include binary code and should be version-controlled carefully. Rebuild parsers after updating grammar definitions.
