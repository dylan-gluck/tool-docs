# htop - Interactive Process Viewer

An interactive system-monitor and process-manager for Unix/Linux systems. Displays a live, updating list of running processes with resource usage information including CPU, memory, and other metrics.

## Common Use Cases

- Monitor system processes in real-time with dynamic updates
- Identify resource-hungry applications consuming CPU or memory
- Sort processes by different criteria (CPU, memory, runtime)
- Kill or manage processes interactively without leaving htop
- Track system load and resource utilization across cores

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-u <user>` | Show only processes owned by specified user |
| `-p <pid>` | Monitor specific process IDs (comma-separated) |
| `-s <column>` | Sort by column at startup (e.g., PERCENT_CPU, PERCENT_MEM) |
| `-H` | Hide threads; show only processes |
| `-t` | Display processes in tree format showing parent-child relationships |
| `--help` | Display available options and keybindings |
| `-C` | Disable color output for terminal compatibility |

## Practical Examples

**Launch htop to monitor all processes:**
```bash
htop
```

**Show only processes from a specific user:**
```bash
htop -u username
```

**Monitor specific processes by PID:**
```bash
htop -p 1234,5678
```

**Display processes sorted by memory usage at startup:**
```bash
htop -s PERCENT_MEM
```

**View process hierarchy with tree layout:**
```bash
htop -t
```

**Hide threads to show only processes:**
```bash
htop -H
```

## Important Interactive Keys

- `F1` or `h`: Show help and available keybindings
- `F3` or `/`: Search for process by name
- `F4` or `\`: Filter displayed processes
- `F5` or `t`: Toggle tree/list view
- `F6`: Change sorting column
- `F9` or `k`: Kill selected process
- `F10` or `q`: Quit htop
- Arrow keys: Navigate process list
- `Space`: Tag/untag process for batch operations

## Important Notes

- htop requires elevated privileges to display all system processes; run with `sudo` for complete visibility
- Changes made in htop (like killing processes) are immediate and cannot be undone
- Configuration is typically stored in `~/.config/htop/htoprc`
- Press `?` while running htop to view the complete keybinding reference
