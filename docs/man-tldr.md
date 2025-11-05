# tldr — Official tldr Client (Rust)

A command-line tool for accessing simplified man page documentation. Provides quick reference guides for common commands with practical examples instead of verbose man pages.

## Common Use Cases

- **Look up command syntax**: `tldr tar` - Get simplified documentation for a command
- **Search for platform-specific pages**: `tldr --platform windows diskpart` - View documentation for a specific OS
- **Update documentation cache**: `tldr --update` - Download latest command documentation
- **List available pages**: `tldr --list` - See all commands available for your platform
- **View cache information**: `tldr --info` - Check cache location, age, and installed languages

## Essential Flags

| Flag | Description |
|------|-------------|
| `--update`, `-u` | Update the cache of tldr pages. Downloads new archives; use `--clean-cache` first to force a full redownload |
| `--list`, `-l` | List all pages available for the current platform |
| `--list-all`, `-a` | List all pages across all platforms |
| `--list-platforms` | Show available platforms (linux, osx, windows, etc.) |
| `--list-languages` | List available languages; use `--info` for detailed information |
| `--info`, `-i` | Display cache information: path, age, installed languages, and page count |
| `--platform <PLATFORM>`, `-p` | Specify platform (linux, osx, windows). Default: current operating system |
| `--language <CODE>`, `-L` | Set language for pages (can be used multiple times). Overrides environment defaults |
| `--offline`, `-o` | Skip cache updates; useful when offline. Shows error if cache is empty |
| `--compact`, `-c` | Strip empty lines from output |
| `--raw`, `-R` | Print raw markdown instead of rendering |
| `--color <WHEN>` | Control color output: 'always', 'never', or 'auto' (default) |
| `--config <FILE>` | Specify alternative config file path |
| `--version`, `-v` | Print version information |
| `--help`, `-h` | Print help message |

## Practical Examples

```bash
# View simplified documentation for a command
tldr tar

# Look up a command for a specific platform
tldr --platform windows diskpart

# Update the documentation cache
tldr --update

# List all available pages for your platform
tldr --list

# View raw markdown output
tldr --raw grep

# Display cache information
tldr --info

# Generate and save default config
tldr --gen-config > "$(tldr --config-path)"

# Use offline mode without updating cache
tldr --offline curl
```

## Important Notes

- Language is determined by config, `LANG`, or `LANGUAGE` environment variables unless `--language` is specified
- When `--language` is set, tldr will not fall back to English if the page isn't available in that language
- Config file location varies by OS: Linux/BSD use `~/.config/tlrc/config.toml`; macOS uses `~/Library/Application Support/tlrc/config.toml`
- Exit codes: 0 = success, 4 = cache update errors, 5 = invalid tldr syntax in pages
- Use `--clean-cache` to interactively remove cached content and force a full redownload on next update
