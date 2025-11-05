# mise

Manages dev tools, environment variables, and runs tasks. A unified tool version manager and task runner for development workflows.

## Common Use Cases

- **Install tools**: Set up specific versions of Node.js, Python, Rust, and other development tools
- **Manage tool versions**: Switch between different tool versions per project or globally
- **Set environment variables**: Define and persist environment configuration in `mise.toml`
- **Run and automate tasks**: Execute project tasks defined in configuration with task runner capabilities
- **Execute with context**: Run commands with proper tool versions and environment variables already loaded

## Essential Commands

- `mise install [TOOL][@VERSION]` - Install a tool version (or all from config if no tool specified)
- `mise use [TOOL]@VERSION` - Install and add tool version to `mise.toml`
- `mise use -g [TOOL]@VERSION` - Set a tool version globally as default
- `mise exec [TOOL]@VERSION -- [COMMAND]` (alias: `x`) - Run command with specific tool version on PATH
- `mise run [TASK]` (alias: `r`) - Run task(s) defined in configuration
- `mise watch [TASK]` (alias: `w`) - Run task and rerun when files change
- `mise ls` - List installed and active tool versions
- `mise shell [TOOL]@VERSION` - Set tool version for current session only
- `mise set KEY=VALUE` - Set environment variable in `mise.toml`
- `mise upgrade` (alias: `up`) - Upgrade outdated tools

## Important Flags

- `-C, --cd DIR` - Change directory before running command
- `-E, --env ENV` - Load `mise.<ENV>.toml` environment config file
- `-g, --global` - Apply command to global config (for use/unuse commands)
- `-j, --jobs JOBS` - Number of parallel jobs [default: 8]
- `-v, --verbose` - Show extra output (use `-vv` for more)
- `-y, --yes` - Answer yes to all confirmation prompts
- `--no-config` - Do not load any config files

## Practical Examples

```bash
# Install specific Node version
mise install node@20.0.0

# Install version matching prefix
mise install node@20

# Install all configured tools from mise.toml
mise install

# Set Node.js as project default
mise use node@20

# Set Node.js as global default
mise use -g node@20

# Use latest version
mise use node@latest

# Run npm install with tools configured
mise x -- npm install

# Run node app.js with specific node version
mise x node@20 -- node app.js

# Run a project task
mise run build

# Watch and rerun build task on file changes
mise watch build

# Set environment variable in config
mise set NODE_ENV=production

# Show current settings
mise settings
```

## Important Notes

- By default, tasks run with 8 parallel jobs (configurable with `-j` flag)
- Tool versions are stored in `mise.toml` file in project root or home directory
- The `exec` command (aliased as `x`) loads the full mise environment into PATH before executing
- Use `-v` or `--verbose` to debug configuration and installation issues
- Install backend-specific tools with prefix: `mise install cargo:ripgrep` or `mise install npm:prettier`
