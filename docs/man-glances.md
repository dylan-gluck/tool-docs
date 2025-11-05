# glances

A cross-platform system monitoring tool that displays real-time information about CPU, memory, disk usage, network I/O, and process activity in a single, intuitive dashboard.

## Common Use Cases

- Monitor overall system health and resource usage in real-time
- Track CPU, memory, disk, and network performance simultaneously
- Identify resource-heavy processes consuming system resources
- Remote system monitoring via web interface or client-server mode
- Export system metrics for logging and analysis

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-b, --byte` | Display network I/O in bytes/sec instead of bits/sec |
| `-c, --client` | Connect to a remote glances server |
| `-s, --server` | Run glances as a server for remote monitoring |
| `-p, --port PORT` | Specify port for server/client mode (default: 61209) |
| `-w, --web` | Enable web interface (access via http://localhost:8080) |
| `-f, --file FILE` | Export statistics to a JSON/CSV file |
| `--disable-plugin NAME` | Disable specific monitoring plugins |
| `-t, --time SECONDS` | Set refresh rate in seconds (default: 2) |
| `--export-csv FILE` | Export data to CSV file continuously |

## Practical Examples

```bash
# Start glances in default monitoring mode
glances

# Run as server for remote monitoring
glances -s

# Connect to remote glances server
glances -c 192.168.1.100

# Enable web interface accessible from any browser
glances -w

# Monitor with custom refresh rate (5 seconds)
glances -t 5

# Export stats to JSON file every 10 seconds
glances -f stats.json -t 10

# Disable GPU plugin and run web server
glances -w --disable-plugin gpu
```

## Important Notes

- Use `q` key to quit or `Ctrl+C` to exit
- Press `h` for interactive help showing keyboard shortcuts
- In the default view, press `1` to show single-core CPU, `2` for multi-core
- Network speeds display in bits/sec by default; use `-b` flag for bytes/sec
- Default refresh interval is 2 seconds; adjust with `-t` for slower systems
- Web interface runs on port 8080 by default; use `-p` to change port
- Server mode allows multiple clients to connect for distributed monitoring
