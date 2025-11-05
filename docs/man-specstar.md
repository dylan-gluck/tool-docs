# specstar

Interactive TUI for specification management and testing in projects.

## Common Use Cases

- Launch the interactive terminal UI to manage project specifications
- Initialize a new Specstar configuration in your project
- Force overwrite existing configuration during setup
- Check the installed version of Specstar

## Essential Flags

| Flag | Description |
|------|-------------|
| `--init` | Initialize `.specstar` directory with default configuration in the current project |
| `--force` | Force overwrite existing configuration (use with `--init` to replace current setup) |
| `--version` | Display the installed version of Specstar |
| `--help`, `-h` | Show the help message with all available options |

## Practical Examples

Launch the interactive TUI:
```bash
specstar
```

Initialize Specstar in a new project:
```bash
specstar --init
```

Reinitialize and overwrite existing configuration:
```bash
specstar --init --force
```

Check your Specstar version:
```bash
specstar --version
```

## Important Notes

- Running `specstar` without arguments launches the interactive terminal UI
- The `--force` flag is only effective when used with `--init` to replace existing configuration
- Configuration is stored in a `.specstar` directory created in your project root
