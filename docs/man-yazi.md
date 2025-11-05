# yazi

A blazing fast terminal file manager written in Rust.

## Common Use Cases

- Browse and navigate directories in the terminal with a modern TUI interface
- Integrate file picker functionality into shell workflows using `--cwd-file` and `--chooser-file`
- Open the file manager at a specific file or directory entry
- Multi-instance support using unique client IDs for complex workflows
- Debug file manager behavior and event handling

## Essential Flags

| Flag | Description |
|------|-------------|
| `--cwd-file <FILE>` | Write the current working directory on exit to specified file |
| `--chooser-file <FILE>` | Write selected files to this file when open is fired |
| `--clear-cache` | Clear the cache directory and exit |
| `--client-id <ID>` | Use a specified client ID (must be globally unique number) |
| `--local-events <EVENTS>` | Report specified local events to stdout |
| `--remote-events <EVENTS>` | Report specified remote events to stdout |
| `--debug` | Print debug information during execution |
| `-V, --version` | Print version information |
| `-h, --help` | Print help message |

## Practical Examples

```bash
# Open yazi at a specific directory
yazi /path/to/directory

# Open multiple files/directories in current window
yazi file1.txt /path/to/dir file2.txt

# Use as a file picker, returning selected path to parent shell
yazi --cwd-file /tmp/yazi-cwd && cd "$(cat /tmp/yazi-cwd)"

# Use as a file chooser for applications
yazi --chooser-file /tmp/selected-files

# Clear yazi cache
yazi --clear-cache

# Run with debug output
yazi --debug

# Use with unique client ID for multi-instance setup
yazi --client-id 1
```

## Important Notes

- Arguments are treated as entries to set as current working directory on startup
- The `--cwd-file` option enables shell integration by writing the final directory to a file that can be sourced
- `--chooser-file` writes selected files when the "open" action is fired
- `--client-id` must be a globally unique number for each instance in multi-instance scenarios
- Version: 25.5.31 (as of Homebrew 2025-05-30)
