# mods

**GPT on the command line. Built for pipelines.**

## Common Use Cases

- Ask an LLM question directly from the terminal
- Process piped input (stdin) through an LLM
- Continue previous conversations or save multi-turn interactions
- Use different AI models and providers (OpenAI, LocalAI, Anthropic)
- Generate formatted output with markdown or raw text

## Essential Flags

| Flag | Description |
|------|-------------|
| `-m, --model` | Specify the model to use (e.g., gpt-3.5-turbo, gpt-4, ggml-gpt4all-j) |
| `-M, --ask-model` | Interactively choose which model to use |
| `-a, --api` | Specify API provider (openai, localai, anthropic, etc.) |
| `-f, --format` | Request markdown-formatted response by default |
| `-r, --raw` | Render output as raw text instead of formatted |
| `-p, --prompt-args` | Include your prompt in the response |
| `-c, --continue` | Continue from last response or a saved conversation |
| `-C, --continue-last` | Quick continue from the last response |
| `-t, --title` | Save the current conversation with a given title |
| `-l, --list` | List all saved conversations |
| `-s, --show` | Display a saved conversation by title or ID |
| `-d, --delete` | Delete saved conversations by title or ID |
| `-q, --quiet` | Hide spinner and suppress success messages |
| `-R, --role` | Set system role for the conversation |
| `--max-tokens` | Limit tokens in the response |
| `--temp` | Control randomness (0.0-2.0, default enables it) |

## Practical Examples

```bash
# Simple question
mods "explain kubernetes in simple terms"

# Process piped input
cat README.md | mods "write a new section documenting a pdf sharing feature"

# Use specific model
mods -m gpt-4 "write a bash script to backup files"

# Save conversation for later
mods -t "project-notes" "what are best practices for error handling?"

# Continue a saved conversation
mods -c "project-notes" "now add logging"

# List all saved conversations
mods -l

# Show a specific saved conversation
mods -s "project-notes"

# Raw text output without formatting
mods -r "list 5 programming tips"

# Use custom API provider
mods -a localai "generate a poem"
```

## Important Notes

- Pipe input via stdin for processing files and text
- Saved conversations are stored locally and can be continued later with `-c` or `-C`
- Use `--reset-settings` to restore defaults
- `--no-cache` disables prompt/response caching
- Model and API provider must be configured (check documentation for setup)
- `--max-retries` controls retry attempts for API calls
- Use `--theme` to customize form appearance (charm, catppuccin, dracula, base16)
