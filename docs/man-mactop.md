# mactop

Real-time macOS system performance monitoring tool with powermetrics integration.

## Common Use Cases

- Monitor CPU, memory, and system performance metrics in real-time
- Track power consumption and thermal information
- Observe system behavior with live updates at customizable intervals
- Visualize performance data with optional colored output

## Essential Flags

| Flag | Description |
|------|-------------|
| `--help` | Show help message |
| `--version` | Show mactop version |
| `--interval` | Set powermetrics update interval in milliseconds (default: 1000) |
| `--color` | Set UI color: green, red, blue, cyan, magenta, yellow, or white |
| `-c` | Shorthand for `--color` |

## Practical Examples

```bash
# Basic usage - requires sudo
sudo mactop

# Set 2-second update interval
sudo mactop --interval 2000

# Use green colored output
sudo mactop --color green

# Use shorthand for color flag
sudo mactop -c blue

# Check version
sudo mactop --version

# Show help
sudo mactop --help
```

## Important Notes

- **Root privileges required**: Must use `sudo` to run mactop, as powermetrics requires elevated access
- **Update interval**: Measured in milliseconds; lower values increase CPU usage
- **Color options**: green, red, blue, cyan, magenta, yellow, white
- Default color is none (no coloring)
- Default update interval is 1000ms (1 second)
