# tree-sitter

Parser generator and interactive tool for working with syntax trees. Generates and tests parsers for programming languages.

## Common Use Cases

- **Generate parsers** from grammar definitions in JavaScript
- **Parse source files** and output syntax trees in various formats (JSON, XML, CST)
- **Query syntax trees** using queries to find patterns and extract information
- **Test parsers** against test suites to verify correctness
- **Highlight code** and generate tags for source files

## Essential Flags

### Parse Command
- `-c, --cst` - Output parse data in pretty-printed CST format
- `-x, --xml` - Output parse data in XML format
- `-j, --json` - Output parsing results in JSON format
- `-d, --debug [LEVEL]` - Show parsing debug log (quiet, normal, pretty)
- `-D, --debug-graph` - Produce log.html file with debug graphs
- `--dot` - Output parse data with graphviz dot format
- `-t, --time` - Measure execution time
- `-s, --stat` - Show parsing statistics
- `--timeout <TIMEOUT>` - Interrupt parsing after timeout (microseconds)
- `--scope <SCOPE>` - Select language by scope instead of file extension

### Generate Command
- `-b, --build` - Compile all defined languages in current directory
- `--abi <VERSION>` - Select language ABI version to generate (default 15)
- `-l, --log` - Show debug log during generation
- `-0, --debug-build` - Compile parser in debug mode
- `-o, --output <DIRECTORY>` - Output directory for generated source files

### Query Command
- `-c, --captures` - Order results by captures instead of matches
- `-t, --time` - Measure execution time
- `--byte-range <RANGE>` - Execute query within byte offset range
- `--row-range <RANGE>` - Execute query within row range
- `--scope <SCOPE>` - Select language by scope instead of file extension

## Practical Examples

```bash
# Parse a file and output as JSON
tree-sitter parse --json script.js

# Generate parser from grammar
tree-sitter generate

# Query a file using query expressions
tree-sitter query queries/functions.scm src/main.js

# Parse with debug output
tree-sitter parse --debug normal script.py

# Generate parser and compile immediately
tree-sitter generate --build

# Parse and measure execution time
tree-sitter parse --time --json large_file.rs

# Output CST format for visual inspection
tree-sitter parse --cst script.js
```

## Important Notes

- Tree-sitter uses file extensions to detect language; use `--scope` to override
- The `generate` command works on grammar repositories with language definitions
- Use `--debug-build` for development; produces larger but debuggable binaries
- Query results can be filtered by byte or row ranges for targeted analysis
- The ABI version (default 15) should match your parser library version

## Subcommands

- `init` - Initialize a grammar repository
- `build` - Compile a parser
- `test` - Run parser tests
- `version` - Increment grammar version
- `fuzz` - Fuzz test a parser
- `highlight` - Highlight a file with syntax coloring
- `tags` - Generate tag list from source
- `playground` - Start browser-based parser playground
- `dump-languages` - List all known language parsers
