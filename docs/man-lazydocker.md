# lazydocker

The lazier way to manage everything docker - a terminal UI for docker management with a simplified interface.

## Common Use Cases

- Launch the interactive docker management terminal UI
- Debug docker containers and services with verbose output
- Work with multiple docker-compose files in one session
- Quickly view and interact with docker resources (containers, images, networks, volumes)

## Essential Flags

| Flag | Description |
|------|-------------|
| `--help` or `-h` | Display help with available flags, subcommands, and positional value parameters |
| `--version` | Display the program version string |
| `--config` or `-c` | Print the current default configuration |
| `--debug` or `-d` | Enable debug mode for verbose output |
| `--file` or `-f` | Specify alternate compose files to use |

## Practical Examples

**Start lazydocker with the default interface:**
```bash
lazydocker
```

**Launch with debug mode enabled:**
```bash
lazydocker --debug
```

**Use a specific docker-compose file:**
```bash
lazydocker --file docker-compose.prod.yml
```

**Specify multiple compose files:**
```bash
lazydocker --file docker-compose.yml --file docker-compose.prod.yml
```

**Print current configuration:**
```bash
lazydocker --config
```

**Check version:**
```bash
lazydocker --version
```

## Important Notes

- lazydocker provides an interactive terminal UI for managing docker resources
- The `--file` flag allows switching between different docker-compose configurations
- Debug mode (`--debug`) is useful for troubleshooting issues with lazydocker itself
- Configuration can be inspected and customized using the `--config` flag
