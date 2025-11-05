# htop

Interactive process viewer and system monitor - a colorized, real-time alternative to `top`.

## Common Use Cases

- Monitor running processes and system resource usage in real-time
- View process hierarchy and relationships in tree view
- Filter processes by user, PID, or command name
- Sort processes by CPU usage, memory, or other system metrics
- Track process changes with highlighting to spot new or modified processes

## Essential Flags

| Flag | Description |
|------|-------------|
| `-d, --delay=DELAY` | Set update interval in tenths of seconds (e.g., `-d 10` for 1 second) |
| `-u, --user[=USERNAME]` | Show only processes for specified user, or current user if no name given |
| `-p, --pid=PID[,PID,...]` | Show only specific PIDs (comma-separated) |
| `-s, --sort-key=COLUMN` | Sort by specified column (use `--sort-key=help` to list available columns) |
| `-t, --tree` | Display process tree view showing parent-child relationships |
| `-F, --filter=FILTER` | Show only commands matching the given filter string |
| `-n, --max-iterations=NUMBER` | Exit after NUMBER updates (useful for scripting) |
| `-C, --no-color` | Use monochrome color scheme instead of default colors |
| `-H, --highlight-changes[=DELAY]` | Highlight newly started and recently modified processes |
| `-M, --no-mouse` | Disable mouse support |
| `--readonly` | Disable all system and process modification features |

## Practical Examples

```bash
# Start htop with default settings (interactive)
htop

# Show processes for a specific user
htop -u username

# Monitor only specific processes by PID
htop -p 1234,5678,9012

# Display in tree view sorted by memory usage
htop -t -s PERCENT_MEM

# Update every half-second (faster monitoring)
htop -d 5

# Monochrome mode without colors
htop -C

# Exit after 10 frames (useful for automation/scripts)
htop -n 10

# Show processes matching a filter pattern
htop -F "python"
```

## Important Notes

- Press **F1** inside htop to access online help while running
- The `--sort-key=help` option shows all available sorting columns before starting
- Highlighting with `-H` requires a delay value to specify how long changes remain highlighted
- `--readonly` mode prevents accidental system modifications through the interface
- Use `--max-iterations` with output redirection to capture process snapshots programmatically
