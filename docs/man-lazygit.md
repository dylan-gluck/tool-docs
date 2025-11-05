# lazygit

A simple terminal UI for git commands, providing an interactive interface to manage repositories without memorizing complex git syntax.

## Common Use Cases

- Open lazygit in the current repository
- Focus on a specific panel (status, branch, log, or stash) on startup
- Filter commits and operations by a specific file path
- Debug issues with logging and profiling
- Work with git repositories at custom paths

## Essential Flags

- `-h, --help` - Display help with available flags and parameters
- `-p, --path` - Specify path of git repo (equivalent to `--work-tree` and `--git-dir`)
- `-f, --filter` - Filter `git log` by path; restricts commits, reflog, and stash to the given path
- `-v, --version` - Print current version
- `-d, --debug` - Run in debug mode with logging (control level with `LOG_LEVEL` env var)
- `-l, --logs` - Tail lazygit logs (use in separate terminal when running with `--debug`)
- `-c, --config` - Print the default config
- `-cd, --print-config-dir` - Print the config directory location
- `-ucd, --use-config-dir` - Override default config directory
- `-ucf, --use-config-file` - Use comma-separated custom config file(s)
- `-sm, --screen-mode` - Set initial screen-mode: `normal` (default), `half`, or `full`

## Practical Examples

```bash
# Open lazygit in current repository
lazygit

# Open and focus on branch panel
lazygit branch

# Open and focus on commits
lazygit log

# Work with repository at custom path
lazygit --path /path/to/repo

# Filter operations for specific file
lazygit --filter path/to/file

# Run with debug logging
lazygit --debug

# View logs from debug session (in another terminal)
lazygit --logs

# Use custom config file
lazygit --use-config-file ~/.config/lazygit.yml

# Start with half-screen layout
lazygit --screen-mode half
```

## Important Notes

- The `--filter` flag restricts some git operations and is useful for narrowing focus to a specific file path
- Use `LOG_LEVEL` environment variable to control debug output levels (debug/info/warn/error)
- The `--git-dir` and `--work-tree` flags offer lower-level git directory control if needed instead of `--path`
- Config directory can be customized per session with `-ucd` flag
- Screen mode affects the initial layout; normal mode is the default
