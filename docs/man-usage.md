# usage - CLI for working with usage-based CLIs

A tool for generating shell completions, documentation, and other artifacts from usage specifications (KDL format).

## Common Use Cases

- Generate shell completions for custom CLIs
- Create documentation automatically from usage specs
- Generate completion candidates for partial command lines
- Execute shell scripts with bash, fish, or zsh
- Export usage specifications in KDL format

## Essential Flags

- `--help` / `-h` - Display help information
- `--version` / `-V` - Show version number
- `--usage-spec` - Output the KDL usage specification for the usage CLI itself

## Subcommands

- `complete-word` / `cw` - Generate shell completion candidates for a partial command line
- `generate` / `g` - Generate completions, documentation, and other artifacts from usage specs
- `bash` - Execute a shell script using bash
- `fish` - Execute a shell script using fish
- `zsh` - Execute a shell script using zsh
- `help` - Print help or subcommand help

## Practical Examples

```bash
# Show help for usage itself
usage --help

# Display version
usage --version

# Output the KDL specification for usage CLI
usage --usage-spec

# Generate completions for bash from a usage spec
usage generate --help

# Show help for a specific subcommand
usage help generate

# Get completions for a partial command
usage complete-word bash
```

## Important Notes

- The tool expects usage specifications to be defined in KDL (KDL Data Language) format
- Subcommands support aliases (e.g., `g` for `generate`, `cw` for `complete-word`)
- Shell execution subcommands (`bash`, `fish`, `zsh`) allow scripting integration
- Use `usage help [SUBCOMMAND]` to get detailed help for any subcommand
