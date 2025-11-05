# jnv - JSON Viewer and Navigator

Interactive command-line JSON viewer with syntax highlighting, navigation, and search capabilities.

## Common Use Cases

- Explore and navigate large JSON files interactively
- View JSON with syntax highlighting and formatting
- Search and filter through JSON data
- Pretty-print JSON from stdin or files
- Validate JSON structure visually

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-c`, `--color` | Enable colored output (default: auto) |
| `-r`, `--raw` | Output raw JSON strings without quotes |
| `-s`, `--sort` | Sort object keys alphabetically |
| `-C`, `--no-color` | Disable colored output |
| `-n`, `--null` | Treat null values specially in display |
| `-e`, `--exit-code` | Set exit code based on output |
| `-j`, `--join` | Join multiple JSON inputs |
| `-f`, `--file` | Read JSON from file instead of stdin |

## Practical Examples

```bash
# View and navigate a JSON file interactively
jnv data.json

# View JSON from stdin with colors
cat data.json | jnv

# Pretty-print JSON without interactive mode
jnv < data.json

# Navigate JSON and output filtered results
jnv -r data.json

# Combine multiple JSON files
jnv -j file1.json file2.json

# View JSON with sorted keys
jnv -s data.json

# Disable colors for piping
jnv -C data.json | grep "key"
```

## Important Notes

- Use arrow keys, vim keybindings, or hjkl to navigate JSON structure
- Press `q` to quit the interactive viewer
- Press `/` to search within the JSON
- Press `?` to view help within the viewer
- Handles large JSON files efficiently with streaming support
- Automatically detects pretty-printed vs. minified JSON
