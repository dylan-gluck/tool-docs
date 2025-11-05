# SuperClaude - Framework Management Hub

Unified CLI for managing SuperClaude framework components including installation, updates, backups, and uninstallation of the SuperClaude framework.

## Common Use Cases

- Install SuperClaude framework components with safety checks
- Update existing SuperClaude installations to the latest version
- Remove SuperClaude framework from your system completely
- Create backups of SuperClaude installations for recovery

## Essential Flags

| Flag | Description |
|------|-------------|
| `-h, --help` | Display help message with usage information |
| `--verbose, -v` | Enable verbose logging for detailed operation output |
| `--quiet, -q` | Suppress all output except critical errors |
| `--install-dir DIR` | Specify target installation directory (default: `/Users/dylan/.claude`) |
| `--dry-run` | Simulate operation without making actual changes |
| `--force` | Force execution and skip safety checks |
| `--yes, -y` | Automatically answer yes to all prompts |
| `--version` | Show program version number |

## Practical Examples

```bash
# Preview installation without making changes
superclaude install --dry-run

# Install with verbose output to see detailed progress
superclaude install --verbose

# Update to latest version with automatic confirmation
superclaude update --yes

# Force update, skipping any validation checks
superclaude update --force

# Create a backup of your SuperClaude installation
superclaude backup --create

# Uninstall SuperClaude with quiet output
superclaude uninstall --quiet

# Install to custom directory
superclaude install --install-dir /custom/path
```

## Important Notes

- The default installation directory is `/Users/dylan/.claude`
- Use `--dry-run` before any destructive operations to preview changes
- The `--force` flag skips validation checks - use with caution
- Use `--verbose` for detailed troubleshooting when operations fail
- Always create backups before major updates with `superclaude backup --create`
