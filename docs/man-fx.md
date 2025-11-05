# fx - Terminal JSON Viewer

A lightweight, interactive terminal viewer for JSON, YAML, and TOML data with intuitive keyboard navigation and real-time exploration.

## Common Use Cases

- View and explore JSON files interactively in the terminal
- Pipe JSON output from commands (curl, API calls) directly into fx
- Inspect nested data structures with expand/collapse navigation
- Search through JSON data with regex patterns
- Export specific fields or copy data with keyboard shortcuts

## Essential Flags

| Flag | Description |
|------|-------------|
| `-h, --help` | Print help information |
| `-v, --version` | Print version number |
| `-r, --raw` | Treat input as a raw string instead of JSON |
| `-s, --slurp` | Read all inputs into a single array |
| `--yaml` | Parse input as YAML instead of JSON |
| `--toml` | Parse input as TOML instead of JSON |
| `--strict` | Enable strict mode for parsing |
| `--no-inline` | Disable inlining in output |
| `--themes` | Print available color themes |
| `--comp <shell>` | Print shell completion script |

## Practical Examples

```bash
# View a JSON file interactively
fx data.json

# Access specific field while viewing
fx data.json .field

# Pipe JSON from curl
curl https://api.example.com/data | fx

# Read multiple files into an array
fx --slurp file1.json file2.json

# Parse and view YAML file
fx --yaml config.yml

# Parse TOML configuration
fx --toml Cargo.toml

# Copy data from viewer (press 'y' to yank)
```

## Key Navigation Shortcuts

| Key | Action |
|-----|--------|
| `q, ctrl+c, esc` | Exit |
| `j/k, down/up` | Navigate |
| `h/l, left/right` | Collapse/expand |
| `H/L, shift+left/right` | Collapse/expand recursively |
| `g/G, home/end` | Go to top/bottom |
| `e/E` | Expand/collapse all |
| `1-9` | Collapse to nth level |
| `/` | Search with regex |
| `n/N` | Next/previous search result |
| `y` | Yank/copy node |
| `d` | Delete node |
| `v` | Open in editor |
| `?` | Show help |

## Important Notes

- Press `?` inside fx to view all available key bindings and commands
- Use `:` to open the command line for advanced operations
- The `.` operator extracts specific fields (e.g., `fx data.json .users[0].name`)
- Press `s` to toggle size/line number display
- Press `p` to show preview panel
