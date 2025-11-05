# serpl

A simple terminal UI for search and replace, ala VS Code.

## Common Use Cases

- Interactive search and replace across project files with a VS Code-like interface
- Replace text in multiple files within a specified project directory
- Run from project root or specify a custom project root path

## Essential Flags

- `-p, --project-root <PATH>` — Set the root directory for search and replace operations (default: current directory)
- `-h, --help` — Display help information
- `-V, --version` — Display version information

## Practical Examples

```bash
# Start serpl in the current directory
serpl

# Start serpl with a custom project root
serpl --project-root /path/to/project

# Display version information
serpl --version

# Display help
serpl --help
```

## Important Notes

- serpl provides an interactive terminal UI similar to VS Code's find and replace feature
- By default, it operates on the current directory (`.`)
- Specify an alternative project root with the `-p` flag to search and replace in a different directory
