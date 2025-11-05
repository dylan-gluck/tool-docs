# fx - Command-line JSON processor

`fx` is a command-line tool for processing and querying JSON data with a flexible, interactive interface.

## Common Use Cases

- Pretty-print and format JSON output
- Extract specific fields or nested values from JSON data
- Filter and transform JSON arrays and objects
- Browse JSON interactively with an intuitive UI
- Apply JavaScript expressions to JSON data
- Convert JSON to other formats (YAML, CSV)

## Essential Flags

- `--slurp` / `-s`: Read entire input as a single JSON array
- `--raw-output` / `-r`: Output raw strings instead of JSON
- `--compact-output` / `-c`: Compact output without whitespace
- `--null-input` / `-n`: Don't read input, start with null
- `--raw-input` / `-R`: Read input as raw strings
- `--sort-keys` / `-S`: Sort object keys in output
- `--tab`: Use tabs for indentation
- `--yaml`: Output in YAML format
- `--csv`: Output in CSV format

## Practical Examples

**Pretty-print JSON:**
```bash
cat data.json | fx
```

**Extract a specific field:**
```bash
fx '.user.name' < data.json
```

**Filter array elements:**
```bash
fx '.items[] | select(.status == "active")' < data.json
```

**Transform objects:**
```bash
fx '.users[] | {name: .name, email: .email}' < data.json
```

**Pretty-print and colorize:**
```bash
echo '{"name":"john","age":30}' | fx
```

**Extract multiple values as array:**
```bash
fx -s '.[] | .id' < data.json
```

**Output raw strings:**
```bash
fx -r '.names[]' < data.json
```

## Important Notes

- `fx` uses JavaScript-like syntax for querying JSON
- When used interactively without arguments, provides a browsable interface
- Pipe JSON data via stdin or specify a file
- The tool supports standard jq-like filters and expressions
- Performance may vary with very large JSON files
- Interactive mode works best with terminal support for colors and navigation
