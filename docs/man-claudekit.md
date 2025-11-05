# claudekit

**CLI tools for claudekit development workflow**

## Common Use Cases

- Initialize claudekit in a project directory
- Add, remove, or update hooks and commands
- List project configuration and installed hooks/commands
- Run project validation checks to detect issues
- Check tool status and validate agent/command markdown files

## Essential Flags

| Flag | Description |
|------|-------------|
| `-V, --version` | Output the version number |
| `-v, --verbose` | Enable verbose output for detailed information |
| `-q, --quiet` | Suppress non-error output |
| `-d, --dry-run` | Perform a dry run without making actual changes |
| `-h, --help` | Display help for command |

## Commands

| Command | Purpose |
|---------|---------|
| `setup [options]` | Initialize claudekit in the current directory |
| `add [options] <type> <name>` | Add a new hook or command to the project |
| `remove [options] <type> <name>` | Remove a hook or command from the project |
| `update [options] <type> <name>` | Update a hook or command configuration |
| `list [options] [type]` | List hooks, commands, or settings |
| `doctor [options]` | Run project validation checks |
| `status [options] <subcommand>` | Check status of tools (stm) |
| `lint-agents <directory>` | Lint agent markdown files for frontmatter issues |
| `lint-commands <directory>` | Lint slash command markdown files for frontmatter issues |
| `show` | Show agent or command prompts |

## Practical Examples

```bash
# Initialize claudekit in current directory
claudekit setup

# Add a new hook or command
claudekit add hook pre-commit

# List all hooks and commands in project
claudekit list

# Run validation checks on project
claudekit doctor

# Remove a specific hook
claudekit remove hook pre-commit

# Check status of tools
claudekit status

# Lint agent markdown files for issues
claudekit lint-agents ./.claude/agents

# Perform a dry run of setup
claudekit -d setup

# Show help for a specific command
claudekit help add
```

## Important Notes

- Global flags (`-v`, `-q`, `-d`) can be used with any command
- Use `--dry-run` to preview changes before applying them
- The `lint-agents` and `lint-commands` commands validate markdown frontmatter
- Run `claudekit doctor` to identify and fix project configuration issues
