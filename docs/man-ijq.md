# ijq - Interactive jq

Interactive wrapper for jq that provides a visual interface for JSON querying and transformation with real-time feedback.

## Common Use Cases

- **Interactive JSON exploration**: Explore and filter JSON documents with immediate visual feedback
- **Real-time filter testing**: Test jq filters without leaving the interactive session
- **JSON transformation**: Transform and pretty-print JSON data interactively
- **Raw string output**: Extract and manipulate raw string values from JSON
- **JSON array processing**: Slurp multiple inputs into arrays for batch processing

## Essential Flags

| Flag | Description |
|------|-------------|
| `-f filename` | Read initial filter from a file instead of command line |
| `-c` | Compact output (minified JSON) instead of pretty-printed |
| `-r` | Output raw strings instead of JSON text format |
| `-R` | Read raw strings as input instead of parsing as JSON |
| `-s` | Slurp mode: read all inputs into an array before filtering |
| `-n` | Use `null` as the single input value |
| `-S` | Sort object keys in output |
| `-M` | Monochrome output (disable JSON colorization) |
| `-C` | Force colorized output even when piping to file/pipe |
| `-H` | Set history file path (default: `~/.config/ijq/history`) |
| `-jqbin` | Specify alternative jq binary or path |
| `-hide-input-pane` | Hide the left input viewing pane in interactive mode |
| `-V` | Print version information and exit |

## Practical Examples

```bash
# Start interactive session with a JSON file
ijq filter.jq data.json

# Compact output mode
ijq -c '.[] | select(.status == "active")' data.json

# Process multiple files as single array
ijq -s '.[].name' file1.json file2.json

# Extract raw string values
ijq -r '.email' users.json

# Use null as input
ijq -n '{greeting: "hello", value: 1}'

# Read filter from file for complex queries
ijq -f my-filter.jq data.json

# Sorted and colorized output
ijq -C -S '.' data.json
```

## Important Notes

- `ijq` provides an interactive visual interface for jq, making it ideal for exploratory data work
- History is saved to a configurable location (default: `/Users/dylan/Library/Application Support/ijq/history`)
- Use `-jqbin` to specify a custom jq binary if needed (useful for different jq versions)
- The input pane can be hidden with `-hide-input-pane` to focus on output
- Colorization is automatic in interactive mode but can be controlled with `-C` and `-M` flags
