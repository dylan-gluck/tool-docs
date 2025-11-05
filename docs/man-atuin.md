# atuin

Magical shell history - a command-line tool for searching, syncing, and managing shell command history across machines.

## Common Use Cases

- **Search history interactively**: Find and re-run previous commands with fuzzy search and filtering
- **Sync history across machines**: Keep command history synchronized across multiple computers
- **Analyze command patterns**: Calculate statistics about your most-used commands
- **Manage duplicates**: Remove duplicate or unwanted commands from history
- **Import history**: Migrate shell history from other tools or formats

## Essential Flags

### search - Interactive history search
- `-i, --interactive` - Open interactive search UI
- `-c, --cwd <CWD>` - Filter results by working directory
- `--exclude-cwd <EXCLUDE_CWD>` - Exclude directory from results
- `-e, --exit <EXIT>` - Filter by exit code
- `--limit <LIMIT>` - Maximum number of entries to return
- `--search-mode <MODE>` - Set search algorithm (prefix, full-text, fuzzy, skim)
- `--filter-mode <MODE>` - Set filter scope (global, host, session, directory, workspace)
- `--delete` - Delete entries matching the query
- `--print0` - Terminate output with null for multiline handling
- `-r, --reverse` - Show oldest results first

### history - Manipulate shell history
- `list` - List all items in history
- `last` - Get the last command that ran
- `dedup` - Delete duplicate history entries
- `prune` - Delete history entries matching exclusion filters

### Other Commands
- `sync [--force]` - Sync with configured server (use `--force` to re-download everything)
- `login` - Authenticate with the configured server
- `register` - Create a new account on the configured server
- `import` - Import shell history from file
- `stats` - Calculate statistics for your history
- `status` - Display the sync status

## Practical Examples

```bash
# Search history interactively
atuin search -i

# Search for commands in a specific directory
atuin search -c /home/user/projects "git commit"

# Find commands that failed (exit code non-zero)
atuin search -e 1

# List all history entries
atuin history list

# Get the last command executed
atuin history last

# Remove duplicate entries
atuin history dedup

# Sync history with server
atuin sync

# Force re-download all history
atuin sync --force

# Delete all history matching a pattern
atuin search --delete "rm -rf"
```

## Important Notes

- Atuin is designed for interactive shell integration - use `atuin init` to install shell hooks
- The `--delete-it-all` flag will delete your entire history without confirmation
- Search filtering modes (global, host, session, directory, workspace) determine scope of results
- Syncing requires prior authentication with `atuin login` or `atuin register`
- Use `atuin doctor` to diagnose common setup issues
