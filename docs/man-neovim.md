# Neovim (nvim)

Highly extensible text editor based on Vim with modern features, async jobs, terminal emulation, and a powerful Lua API.

## Common Use Cases

- Edit files with modal editing and powerful text manipulation commands
- Use as a full-featured IDE with language server support and plugins
- Execute commands before or after loading configuration
- Run in headless mode for scripting or remote RPC access
- Compare files side-by-side in diff mode
- Work with remote Neovim instances over RPC

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-u <config>` | Use custom config file (instead of default) |
| `-c <cmd>` | Execute command after config and loading first file |
| `+<cmd>` | Execute command after config (shorthand for -c) |
| `--cmd <cmd>` | Execute command before any config loads |
| `-l <script>` | Execute Lua script with optional arguments |
| `-d` | Start in diff mode to compare files |
| `-n` | Disable swap file, use memory only |
| `-R` | Open in read-only (view) mode |
| `--clean` | Skip user config, plugins, and shada (factory defaults) |
| `--headless` | Don't start a user interface (batch/scripting mode) |
| `--listen <address>` | Serve RPC API from specified address |
| `-o[N]` | Open N windows horizontally (one per file by default) |
| `-p[N]` | Open N tab pages (one per file by default) |

## Practical Examples

```bash
# Edit a file
nvim myfile.txt

# Edit multiple files in tabs
nvim -p file1.txt file2.txt

# Run custom command on startup
nvim +20 myfile.txt          # Jump to line 20
nvim +"set number" myfile.txt # Enable line numbers

# Use custom configuration
nvim -u ~/.config/nvim/init.lua myfile.txt

# Compare two files in diff mode
nvim -d file1.txt file2.txt

# Execute Lua script
nvim -l myscript.lua arg1 arg2

# Headless mode for scripting
nvim --headless --cmd "set number" file.txt

# Start RPC server
nvim --listen /tmp/nvim.sock --headless
```

## Important Notes

- Use `--` to explicitly end option parsing; everything after is treated as filenames
- See `:help startup-options` inside Neovim for comprehensive option documentation
- `--clean` is useful for testing without plugin interference or corrupted config
- `--headless` with `--listen` enables remote control via RPC clients
- Swap files are created by default; use `-n` to disable for temporary edits
