# codex

Codex CLI is an AI-powered command-line tool that assists with code generation, debugging, and automation. Run interactively by default or non-interactively with the `exec` command.

## Common Use Cases

- **Interactive assistance**: Run `codex` with a prompt to get real-time AI help with code and terminal tasks
- **Automated execution**: Use `exec` to run Codex non-interactively for scripting and CI/CD pipelines
- **Sandbox protection**: Execute generated commands safely with sandboxed environments before applying changes
- **Model selection**: Override default model choice for different AI capabilities
- **Git integration**: Apply generated diffs directly to your repository with the `apply` command

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-m, --model <MODEL>` | Specify which AI model to use for processing |
| `-c, --config <key=value>` | Override configuration values (supports nested paths like `foo.bar.baz`) |
| `-s, --sandbox <MODE>` | Set sandbox policy: `read-only`, `workspace-write`, or `danger-full-access` |
| `-a, --ask-for-approval <POLICY>` | Control when user approval is required: `untrusted`, `on-failure`, `on-request`, or `never` |
| `-p, --profile <CONFIG_PROFILE>` | Load a specific configuration profile from `~/.codex/config.toml` |
| `-i, --image <FILE>...` | Attach images to the initial prompt |
| `-C, --cd <DIR>` | Set working directory for the agent |
| `--oss` | Use local open source model (requires Ollama) |
| `--full-auto` | Low-friction execution with `on-failure` approval and `workspace-write` sandbox |
| `--dangerously-bypass-approvals-and-sandbox` | Skip all protections (extremely dangerous) |

## Practical Examples

```bash
# Interactive session with a prompt
codex "help me debug this Python error"

# Non-interactive execution with explicit command
codex exec "create a new bash script that lists files"

# Use specific model for better results
codex -m o3 "refactor this function"

# Run with low-friction automation (requests approval only on failure)
codex --full-auto "implement the missing feature"

# Set working directory and apply sandbox restrictions
codex -C /path/to/project -s workspace-write "add logging to main.py"

# Apply the latest diff produced by the agent
codex apply

# Resume a previous session
codex resume
```

## Important Notes

- Configuration values use JSON parsing; use raw strings as fallback if JSON parsing fails
- The sandbox modes protect against unintended commands; only use `danger-full-access` in trusted environments
- Use `--dangerously-bypass-approvals-and-sandbox` only in externally sandboxed environments like containers
- Run `codex help <COMMAND>` for detailed subcommand documentation
- Web search is disabled by default; enable with `--search` flag if needed
