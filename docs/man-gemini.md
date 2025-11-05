# gemini

Gemini CLI - Launch an interactive CLI for querying the Gemini model, with support for one-shot prompts, interactive mode, and tool management.

## Common Use Cases

- Launch an interactive Gemini CLI session for multi-turn conversations
- Send a one-shot query to Gemini from the command line
- Execute a prompt and continue in interactive mode for follow-up questions
- Manage MCP servers and CLI extensions
- Use Gemini with automatic tool approval or sandbox mode

## Essential Flags

- `-p, --prompt` - Prompt text (deprecated; use positional argument instead)
- `-i, --prompt-interactive` - Execute a prompt and continue in interactive mode
- `-m, --model` - Specify which model to use
- `-d, --debug` - Run in debug mode for troubleshooting
- `-s, --sandbox` - Run in sandbox mode for isolation
- `-y, --yolo` - Automatically accept all actions without prompting
- `--approval-mode` - Set approval behavior: `default` (prompt), `auto_edit` (approve edits), `yolo` (approve all)
- `-e, --extensions` - Specify extensions to use (all used by default)
- `-l, --list-extensions` - List all available extensions and exit
- `-o, --output-format` - Output format: `text`, `json`, or `stream-json`

## Practical Examples

```bash
# Launch interactive Gemini CLI
gemini

# Send a one-shot query
gemini "What is the capital of France?"

# Start with a prompt and continue interactively
gemini -i "Explain quantum computing"

# Use a specific model
gemini -m "gemini-2.0-flash" "Your query here"

# List all available extensions
gemini --list-extensions

# Run in debug mode
gemini -d "Your query"

# Auto-approve all tool actions
gemini -y "analyze this file and make improvements"
```

## Important Notes

- The `-p/--prompt` flag is deprecated; use positional arguments instead
- MCP servers can be managed with the `gemini mcp` command
- Extensions can be managed with the `gemini extensions` command
- Use `--approval-mode auto_edit` to approve editing tools automatically while keeping other actions in default mode
- `--yolo` mode automatically accepts all actions; use with caution
- The `--experimental-acp` flag starts the agent in ACP mode (experimental feature)
