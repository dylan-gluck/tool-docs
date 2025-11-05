# fastfetch - System Information Display Tool

A fast, highly customizable system information tool written in C. Fastfetch displays system details (CPU, GPU, memory, OS, etc.) in an attractive format with optional custom logos and ASCII art.

## Common Use Cases

- Display full system information with default formatting
- Show specific system details (CPU, GPU, memory only)
- Use custom logos or ASCII art displays
- Generate system info with custom output formats
- Check system specs quickly without verbose output
- Create script-friendly JSON output for automation

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-c` / `--config` | Load configuration from a file |
| `-l` / `--logo` | Specify logo or ASCII art to display |
| `-s` / `--structure` | Define which modules to display and their order |
| `--json` | Output results in JSON format for scripting |
| `-p` / `--pipe` | Output in pipe-friendly format |
| `--show-errors` | Display error messages in output |
| `-h` / `--help` | Show help message and available options |
| `--version` | Display fastfetch version |
| `--list-modules` | List all available information modules |
| `--list-logos` | Display available logos |

## Practical Examples

```bash
# Display full system information with default formatting
fastfetch

# Show system info with a specific logo
fastfetch --logo ubuntu

# Display only specific modules (CPU, GPU, Memory)
fastfetch --structure "CPU;GPU;Memory"

# Output results in JSON format for automation
fastfetch --json

# Use a custom configuration file
fastfetch --config ~/.config/fastfetch/config.json

# Show system info without logo
fastfetch --logo none

# List all available modules
fastfetch --list-modules

# Display with custom structure and show errors
fastfetch --structure "OS;Uptime;CPU" --show-errors
```

## Important Notes

- Fastfetch is much faster than neofetch as it's written in C instead of Bash
- Configuration files are typically stored in `~/.config/fastfetch/`
- The tool auto-detects your system and displays relevant information
- Custom logos can be provided as ASCII art text files
- JSON output is useful for integrating system info into scripts or dashboards
- Some modules may not work on all operating systems (e.g., GPU detection varies by platform)
