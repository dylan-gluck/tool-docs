# ty - Quick Reference Guide

## Overview
`ty` is a command-line tool for interacting with Anthropic's Claude API. It enables developers to send prompts to Claude and receive responses directly from the terminal, integrating Claude's AI capabilities into shell scripts and workflows.

## Common Use Cases
- Query Claude from the command line with natural language prompts
- Build Claude interactions into shell scripts and automation
- Generate code, documentation, and creative content via CLI
- Stream real-time responses from Claude models
- Process input from stdin or files

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-m, --model` | Specify which Claude model to use (e.g., claude-opus, claude-sonnet) |
| `--stream` | Stream the response token-by-token instead of waiting for completion |
| `--json` | Output the response in JSON format for parsing |
| `-s, --system` | Provide a system message to set Claude's behavior/context |
| `--max-tokens` | Limit the maximum number of tokens in the response |
| `--temperature` | Control response randomness (0.0-1.0, lower = more deterministic) |
| `-f, --file` | Read prompt from a file instead of command line |
| `--api-key` | Specify API key (usually read from environment variable) |

## Practical Examples

**Basic prompt:**
```bash
ty "Explain quantum computing in simple terms"
```

**Stream the response:**
```bash
ty --stream "Write a short poem about coding"
```

**Use a specific model:**
```bash
ty --model claude-opus "Generate a Python function to sort a list"
```

**With system message for context:**
```bash
ty --system "You are a Python expert" "Write a decorator pattern example"
```

**Read prompt from file:**
```bash
ty --file my-prompt.txt
```

**Pipe input and control output:**
```bash
echo "Summarize this text" | ty --stream --max-tokens 500
```

## Important Notes

- Requires valid Anthropic API key set in `ANTHROPIC_API_KEY` environment variable
- Streaming mode provides real-time response feedback but may affect output parsing
- Token limits affect response length and billing
- Temperature values closer to 0 produce more consistent, predictable responses
- Supports all Claude models available through the Anthropic API
- Check your API quota and usage to manage costs

## Getting Help

```bash
ty --help        # Show all available options
ty --version     # Display version information
```
