# pnpm - Fast, disk space efficient package manager

Fast, disk space efficient package manager for JavaScript projects that uses a hard-link/copy-on-write mechanism to avoid duplication in the node_modules directory.

## Common Use Cases

- **Install dependencies**: `pnpm install` or `pnpm i` to install all project dependencies
- **Add packages**: `pnpm add <package>` to add a new production dependency
- **Run scripts**: `pnpm run <script>` or `pnpm test` to execute package scripts
- **Check security**: `pnpm audit` to scan for known vulnerabilities in dependencies
- **Review installed packages**: `pnpm list` or `pnpm ls` to view dependency tree
- **Manage workspaces**: Use `-r` or `--recursive` flag to run commands across all projects

## Essential Commands

| Command | Description |
|---------|-------------|
| `pnpm install` / `pnpm i` | Install all dependencies for a project |
| `pnpm add <pkg>` | Install a package as a production dependency |
| `pnpm install-test` / `pnpm it` | Run install followed immediately by test |
| `pnpm run <script>` | Execute a defined package script |
| `pnpm test` / `pnpm t` | Run the test script from package.json |
| `pnpm start` | Run the start script from package.json |
| `pnpm remove <pkg>` / `pnpm rm` | Uninstall a package from project |
| `pnpm update` / `pnpm up` | Update packages to their latest versions |
| `pnpm audit` | Check for security vulnerabilities |
| `pnpm list` / `pnpm ls` | Display installed packages in tree structure |
| `pnpm outdated` | Find packages with newer versions available |
| `pnpm exec <cmd>` | Execute shell command within project scope |
| `pnpm prune` | Remove extraneous packages from node_modules |

## Essential Flags

- `-r, --recursive`: Run the command across all projects in a workspace
- `-h, --help`: Display help information
- `-v, --version`: Display pnpm version

## Practical Examples

```bash
# Install all dependencies
pnpm install

# Add a new dependency
pnpm add lodash

# Run a custom script
pnpm run build

# Run tests
pnpm test

# Check for security issues
pnpm audit

# List all installed packages
pnpm list

# Update all packages
pnpm update

# Run command in multiple workspace projects
pnpm -r run build

# Remove a package
pnpm remove old-package
```

## Important Notes

- pnpm v10.12.1 bundles Node.js v22.21.1
- Use `-r` or `--recursive` flag to run commands across all projects in a monorepo/workspace setup
- New packages are installed as production dependencies by default with `pnpm add`
- The store mechanism allows efficient disk space usage through hard-link/copy-on-write optimization
