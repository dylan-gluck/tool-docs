# glow

Render markdown on the CLI with pizzazz - a terminal markdown viewer that displays formatted markdown files with syntax highlighting and styling.

## Common Use Cases

- View markdown files in the terminal with syntax highlighting and formatting
- Render markdown from a file or directory in interactive TUI mode
- Display markdown through a pager for easy scrolling and navigation
- Apply custom styling to markdown output
- Manage markdown snippets with the stash functionality

## Essential Flags

| Flag | Description |
|------|-------------|
| `-p, --pager` | Display output with pager (useful for long documents) |
| `-s, --style` | Apply a style name or JSON path to customize markdown appearance (default: "auto") |
| `-w, --width` | Word-wrap output at specified width (in characters) |
| `-a, --all` | Show system files and directories in TUI mode |
| `-l, --local` | Show local files only; disable network access in TUI mode |
| `--config` | Specify custom config file path (default: `/Users/dylan/Library/Preferences/glow/glow.yml`) |
| `-v, --version` | Display glow version |
| `-h, --help` | Show help information |

## Practical Examples

```bash
# View a markdown file with default styling
glow README.md

# Browse markdown files in a directory interactively
glow ./docs

# Render markdown through a pager
glow -p README.md

# Apply custom styling
glow -s dark README.md

# Wrap text at 80 characters
glow -w 80 README.md

# View only local files (no network access)
glow -l

# Edit the glow configuration file
glow config
```

## Important Notes

- **TUI Mode**: When rendering a directory, glow opens an interactive terminal UI for browsing files
- **Style Options**: The `--style` flag accepts either predefined style names or paths to JSON style files; "auto" adapts to your terminal theme
- **Config Location**: Configuration file is stored in `~/.config/glow/glow.yml` on Linux or `~/Library/Preferences/glow/glow.yml` on macOS
- **Subcommands**: Use `glow [command] --help` for detailed information about specific commands like `stash` or `completion`
