# lnk - Git-native Dotfiles Management

Git-native dotfiles management tool that moves dotfiles to `~/.config/lnk`, symlinks them back, and manages them with Git like normal. Supports common configurations, host-specific setups, and bulk operations.

## Common Use Cases

- Initialize and manage dotfiles with Git versioning
- Clone existing dotfiles repository with automatic bootstrap
- Add files or directories to lnk management
- Manage host-specific configurations separately
- Push and pull dotfiles changes to remote repository
- Run bootstrap scripts for environment setup

## Essential Flags

| Flag | Description |
|------|-------------|
| `--dry-run` | Preview changes without applying them |
| `--recursive` | Add directory contents individually instead of as a single symlink |
| `--host <name>` | Manage host-specific files for different machines |
| `--no-bootstrap` | Skip automatic bootstrap script execution when cloning |
| `--colors <mode>` | Control color output: `auto`, `always`, or `never` (default: auto) |
| `--emoji` / `--no-emoji` | Enable or disable emoji in output |
| `-v, --version` | Display lnk version |

## Practical Examples

```bash
# Initialize a new lnk repository
lnk init

# Clone existing dotfiles and run bootstrap automatically
lnk init -r https://github.com/user/dotfiles.git

# Add common files to management
lnk add ~/.vimrc ~/.bashrc

# Add entire directory with individual file tracking
lnk add --recursive ~/.config/nvim

# Preview changes before applying
lnk add --dry-run ~/.gitconfig

# Add host-specific configuration
lnk add --host work ~/.ssh/config

# List all managed files
lnk list --all

# Pull remote changes and restore symlinks
lnk pull --host work

# Push local changes to remote
lnk push "setup complete"

# Check repository sync status
lnk status

# Remove file from management
lnk rm ~/.vimrc

# Run bootstrap script manually
lnk bootstrap
```

## Important Notes

- Bootstrap script (`bootstrap.sh`) runs automatically when cloning a repository unless `--no-bootstrap` is specified
- Host-specific files allow managing different configurations per machine
- The `--dry-run` flag is useful to preview changes before committing them
- All dotfiles are moved to `~/.config/lnk` and symlinked back to their original locations
