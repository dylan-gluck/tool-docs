# glances

A cross-platform system monitoring tool that displays CPU, memory, disk, network, and process information in real-time via terminal UI or web interface.

## Common Use Cases

- Monitor system resources in real-time (CPU, memory, disk, network)
- Export system metrics to CSV, JSON, or time-series databases
- Run a monitoring server and connect multiple clients
- Access system stats through a web interface and REST API
- Filter and display specific processes by name or pattern
- Monitor remote systems via client-server mode

## Essential Flags

| Flag | Description |
|------|-------------|
| `-w, --webserver` | Run web server mode (FastAPI) for web UI and REST API access |
| `-s, --server` | Start Glances in server mode for remote monitoring |
| `-c CLIENT` | Connect to remote Glances server by IP/hostname |
| `--export EXPORT` | Enable export module (csv, json, influxdb, statsd, etc.) |
| `--export-csv-file FILE` | Export stats to CSV file |
| `--export-json-file FILE` | Export stats to JSON file |
| `-t TIME` | Set refresh rate in seconds (default: 2) |
| `-f PATTERN` | Filter processes by regex pattern |
| `--sort-processes FIELD` | Sort by cpu_percent, memory_percent, username, cpu_times, io_counters, or name |
| `--stdout STATS` | Display stats to stdout (e.g., `now,cpu.user,mem.used`) |

## Practical Examples

**Monitor local system in real-time**:
```bash
glances
```

**Start web server on port 61208**:
```bash
glances -w
```

**Run REST API only (no web UI)**:
```bash
glances -w --disable-webui
```

**Export stats to CSV every 5 seconds**:
```bash
glances -t 5 --export csv --export-csv-file /tmp/glances.csv
```

**Connect to remote server**:
```bash
glances -c 192.168.1.10
```

**Display specific stats to stdout**:
```bash
glances --stdout now,cpu.user,mem.used,load
```

**Filter processes and export to JSON**:
```bash
glances -f python --export json --export-json-file /tmp/stats.json
```

## Important Notes

- Default refresh rate is 2 seconds; use `-t` to adjust
- Default port for server/client mode is 61209
- Web UI runs on port 61208 by default
- Use `--module-list` to see available plugins and exporters
- SNMP mode available for monitoring remote systems
- Disable specific plugins with `--disable-plugin` or enable with `--enable-plugin`
