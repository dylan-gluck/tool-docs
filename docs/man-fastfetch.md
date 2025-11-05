# fastfetch

Fast neofetch-like system information fetcher that displays system details in a visually appealing format.

## Common Use Cases

- Display system information with a logo or ASCII art
- Generate configuration files for customized output
- Export system information in JSON format
- Customize display colors, layout, and module positioning
- Display available logos and system modules

## Essential Flags

| Flag | Description |
|------|-------------|
| `-h, --help` | Display help message or help for a specific command |
| `-v, --version` | Show the full version of fastfetch |
| `-c, --config <config>` | Specify config file or preset to load |
| `-l, --logo <logo>` | Set logo source (use "none" to disable) |
| `-s, --structure <structure>` | Set the structure/layout of the fetch output |
| `-j, --json` | Enable JSON output format |
| `--list-logos` | List all available logos |
| `--list-modules` | List all available modules |
| `--list-presets` | List available presets |
| `--print-logos` | Display all available logos |

## Configuration Generation

| Flag | Description |
|------|-------------|
| `--gen-config <path>` | Generate a minimal config file |
| `--gen-config-full <path>` | Generate a full config with all options |
| `--gen-config-force <path>` | Generate config, overwriting existing file |

## Display Options

| Flag | Description |
|------|-------------|
| `--pipe` | Disable colors in output |
| `--color <color>` | Set color for keys and title |
| `--color-keys <color>` | Set key color specifically |
| `--color-output <color>` | Set module output color |
| `--key-width <num>` | Align key width to specified characters |
| `--separator <str>` | Set separator between key and value |
| `--stat` | Show time usage in milliseconds per module |

## Logo Options

| Flag | Description |
|------|-------------|
| `--logo-type <enum>` | Set logo type (image, sixel, kitty, iterm, etc.) |
| `--logo-width <num>` | Set logo width in characters |
| `--logo-height <num>` | Set logo height in characters |
| `--logo-padding <num>` | Set left/right padding of logo |
| `--logo-position <enum>` | Set logo position in output |
| `--file <path>` | Use image file as logo |
| `--sixel <path>` | Use Sixel image as logo |
| `--kitty <path>` | Use Kitty terminal image as logo |

## Practical Examples

```bash
# Display system info with default logo
fastfetch

# Show system info without logo
fastfetch --logo none

# Display in JSON format
fastfetch --json

# Load a preset configuration
fastfetch --config ubuntu

# Generate a minimal config file
fastfetch --gen-config ~/.config/fastfetch/config.jsonc

# List available logos
fastfetch --list-logos

# List available modules
fastfetch --list-modules

# Display with custom colors (no output coloring)
fastfetch --pipe

# Show module timing information
fastfetch --stat

# Use custom logo from image file
fastfetch --file /path/to/image.png
```

## Important Notes

- Command flags are not case-sensitive (e.g., `--print-logos` equals `--Print-Logos`)
- Optional boolean values default to `true` if not specified (indicated by `?` in help)
- Use `-h <option>` for detailed help on specific options (without dashes)
- Extensive configuration options available via config files at paths listed by `--list-config-paths`
- For advanced configuration details, visit: https://github.com/fastfetch-cli/fastfetch/wiki/Configuration
