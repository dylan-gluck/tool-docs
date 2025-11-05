# codebuff

AI-powered codebase assistant that analyzes and modifies code with intelligent agents.

## Common Use Cases

- **Interactive code analysis**: Start codebuff in a project to ask questions and receive AI-assisted code modifications
- **Batch processing**: Use print mode (`-p`) to run single queries non-interactively
- **Project scaffolding**: Create new projects from templates (Next.js, etc.) with `--create`
- **Project initialization**: Set up codebuff configuration for smoother experience with `--init`
- **Custom agents**: Invoke specific agents for specialized tasks (file-picker, reviewer, etc.)

## Essential Flags

| Flag | Description |
|------|-------------|
| `--agent <agent-id>` | Specify which agent to invoke (e.g., "file-picker", "reviewer", "base") |
| `--params <json>` | Pass JSON parameters to the agent |
| `-p, --print` | Print-only mode: run until first response completes then exit |
| `--lite` | Use budget models and fetch fewer files for faster operation |
| `--max` | Use higher quality models and fetch more files for better accuracy |
| `--ask` | Start in ask mode (won't change code) |
| `--cwd <directory>` | Set the working directory (default: current directory) |
| `--trace` | Log all subagent messages to `.agents/traces/*.log` files |
| `--create <template> [name]` | Create new project from template |
| `--init` | Initialize codebuff on current project |

## Practical Examples

```bash
# Start interactive session in current directory
codebuff

# Ask a question in print mode (single response, non-interactive)
codebuff -p "tell me about the codebase"

# Start in a specific directory
codebuff --cwd my-project

# Enable debug tracing for subagent messages
codebuff --trace

# Create a new Next.js project
codebuff --create nextjs my-app

# Use a specific agent with JSON parameters
codebuff --agent reviewer --params '{"focus": "security"}' "review this code"

# Use file-picker agent to find relevant files
codebuff --agent file-picker "find relevant files for authentication"

# Use budget models for faster operation
codebuff --lite "optimize this function"

# Use high-quality models for better results
codebuff --max "refactor this complex module"
```

## Subcommands

| Subcommand | Description |
|------------|-------------|
| `init-agents` | Create example agent files in `.agents` directory |
| `save-agent <agent-id>` | Add agent ID to spawnable agents list |
| `publish <agent>` | Publish agent template to store |
| `shims install <agent@version>` | One-step setup for direct command usage |
| `shims env` | Output environment setup for direct agent commands |
| `shims list` | List installed shims |
| `shims upgrade` | Upgrade all shims to latest versions |

## Important Notes

- **Interactive by default**: Codebuff starts in interactive mode unless using `-p` (print) or `--ask` flags
- **Agent system**: Can invoke specific agents via `--agent` flag for specialized tasks
- **Tracing**: Enable `--trace` to debug subagent behavior via `.agents/traces/*.log` files
- **Model selection**: Choose between `--lite` (faster) and `--max` (higher quality) based on needs
- **Shims**: Direct commands can be created and installed via the shims system for faster access
