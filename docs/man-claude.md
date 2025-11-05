# claude

**Claude Code** - Interactive CLI for Claude AI that starts an interactive session by default; use `-p/--print` for non-interactive output.

## Common Use Cases

- Start an interactive conversation with Claude in your terminal
- Run Claude in non-interactive mode to integrate with scripts and pipes
- Resume previous conversations or fork sessions for experimentation
- Specify custom models, system prompts, and tool permissions
- Connect to your IDE and use MCP servers for extended functionality

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-p, --print` | Print response and exit (non-interactive); skips workspace trust dialog |
| `--model <model>` | Specify model by alias (e.g., 'sonnet', 'opus') or full name |
| `--output-format <format>` | Set output format: "text" (default), "json", or "stream-json" |
| `--input-format <format>` | Set input format: "text" (default) or "stream-json" |
| `-c, --continue` | Continue the most recent conversation |
| `-r, --resume [sessionId]` | Resume a specific or previously active conversation |
| `--system-prompt <prompt>` | Override default system prompt |
| `--tools <tools...>` | Specify available tools (e.g., "Bash,Edit,Read") or use "default" for all |
| `--add-dir <directories...>` | Grant tool access to additional directories |
| `-d, --debug [filter]` | Enable debug mode with optional category filtering |

## Practical Examples

```bash
# Interactive session with Claude
claude

# Non-interactive: pipe a question and get text response
echo "What is 2+2?" | claude -p

# Stream JSON output in real-time
claude -p --output-format stream-json "Explain recursion"

# Resume a previous conversation
claude --continue

# Use a specific model
claude --model sonnet "Write a Python function"

# Set custom system prompt
claude --system-prompt "You are a code reviewer" -p

# Restrict available tools
claude --tools "Bash,Edit" -p "Fix this code: ..."

# Continue conversation with a fork (new session ID)
claude --resume --fork-session
```

## Important Notes

- The `-p/--print` flag **skips the workspace trust dialog** - only use in trusted directories
- Use `--allowed-tools` or `--disallowed-tools` to control tool access granularly
- MCP servers can be configured via `--mcp-config` for extended capabilities
- Model aliases like 'sonnet' resolve to the latest version automatically
- Stream formats (`stream-json`) enable real-time streaming of responses
- Use `--debug` without arguments for all categories, or filter by name (e.g., "api,hooks" or "!statsig")
