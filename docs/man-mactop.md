# mactop - macOS System Monitor

Real-time system activity monitor for macOS showing CPU, memory, and process information in a top-like interface.

## Common Use Cases

- Monitor CPU and memory usage across all processes
- Identify resource-heavy applications consuming system resources
- Track system performance metrics in real-time
- View process details including PID, CPU %, memory usage, and command names
- Monitor network I/O and disk activity on the system

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-h, --help` | Display help information and usage instructions |
| `-n <count>` | Limit number of processes displayed in output |
| `-s <seconds>` | Set refresh/update interval in seconds |
| `-p <pid>` | Monitor specific process by PID |
| `-u <username>` | Show only processes for a specific user |
| `-d` | Display disk I/O statistics |
| `-m` | Focus on memory usage metrics |
| `--cpu` | Focus on CPU usage metrics |

## Practical Examples

```bash
# Start mactop with default settings (real-time monitoring)
mactop

# Monitor with 2-second refresh interval
mactop -s 2

# Show only top 20 processes by resource usage
mactop -n 20

# Monitor specific process by PID
mactop -p 12345

# Monitor only processes from specific user
mactop -u username

# Display with emphasis on memory usage
mactop -m

# Show disk I/O statistics
mactop -d
```

## Important Notes

- mactop requires macOS/Darwin operating system
- Press `q` or `Ctrl+C` to exit the monitoring session
- Columns sort by CPU usage by default; click column headers to change sort order
- Some metrics may require elevated privileges (consider using `sudo` if data appears incomplete)
- Refresh interval should be at least 1 second for stable display
- Memory values are typically displayed in MB or GB format depending on magnitude

## Interactive Controls

Once running, mactop supports interactive commands:

- **q**: Quit the application
- **j/k**: Scroll up/down through process list
- **c**: Sort by command name
- **m**: Sort by memory usage
- **p**: Sort by CPU percentage
- **t**: Toggle between different view modes
