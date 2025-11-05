# mods - AI-powered command-line interface

Mods is a command-line tool that provides easy access to AI language models (like GPT-4, Claude, and others) directly from your terminal. It allows you to pipe data into AI models, use them for text processing, and generate content without leaving your command line.

## Common Use Cases

- **Pipe command output to AI**: Feed shell command results to an AI model for analysis or transformation
- **Text processing and generation**: Use AI to rewrite, summarize, or expand text from stdin or arguments
- **Code assistance**: Ask for code review, debugging help, or code generation without leaving the terminal
- **Quick questions**: Get instant answers to questions directly from the command line
- **Multi-model interaction**: Switch between different AI providers and models seamlessly

## Essential Flags

| Flag | Description |
|------|-------------|
| `-m, --model` | Specify which AI model to use (e.g., `gpt-4`, `claude-3-sonnet`) |
| `-s, --system` | Provide a system prompt to guide the model's behavior |
| `-f, --format` | Specify output format (json, text, raw) |
| `-q, --quiet` | Suppress extra output, show only the response |
| `-r, --raw` | Output raw response without processing |
| `--no-stream` | Disable streaming output for non-interactive use |
| `-c, --cost` | Show API cost information for the request |
| `-l, --list` | List available models and configurations |

## Practical Examples

**Ask a quick question:**
```bash
mods "What are the top 3 JavaScript frameworks?"
```

**Pipe command output to AI for analysis:**
```bash
ps aux | mods "Summarize what processes are running"
```

**Use a specific model:**
```bash
mods -m gpt-4 "Explain quantum computing"
```

**Set a custom system prompt for code review:**
```bash
cat mycode.js | mods -s "You are an expert code reviewer. Be critical but constructive." "Review this code"
```

**Get JSON-formatted output:**
```bash
mods -f json "Create a JSON object with user profile fields"
```

**Show API costs:**
```bash
mods -c "Write a haiku about programming"
```

## Important Notes

- Requires API keys for the AI provider(s) you want to use (set via `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, etc.)
- Supports streaming responses for better interactivity (disable with `--no-stream` if needed)
- Can be configured via environment variables or config files
- Use quotes around prompts containing special characters or spaces
- Streaming by default; responses appear in real-time
- Check costs with `-c` flag if concerned about API usage
