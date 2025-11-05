# superclaude - AI-powered CLI tool for Claude interactions

One-line description: A command-line interface for interacting with Claude AI models with support for conversation management, file operations, and advanced features.

## Common Use Cases

- Start interactive conversations with Claude AI
- Process files or text through Claude for analysis, generation, or transformation
- Manage conversation history and context across sessions
- Chain operations together using pipe commands
- Generate code, documentation, or creative content via CLI

## Essential Flags

`--help, -h` - Display help information and available commands
`--model, -m` - Specify the Claude model to use (e.g., claude-3-sonnet-20240229)
`--system, -s` - Provide a system prompt to guide Claude's behavior
`--file, -f` - Process input from a file instead of stdin
`--output, -o` - Save output to a file instead of stdout
`--conversation` - Load or save conversation history for multi-turn interactions
`--temperature` - Set response creativity (0.0-1.0, default 0.7)
`--max-tokens` - Limit the maximum response length
`--verbose, -v` - Enable verbose output for debugging

## Practical Examples

**Basic interaction with Claude:**
```bash
superclaude "Explain quantum computing in simple terms"
```

**Process a file and save results:**
```bash
superclaude --file input.txt --output results.txt "Summarize this content"
```

**Use a specific model with custom system prompt:**
```bash
superclaude --model claude-3-sonnet-20240229 --system "You are a helpful coding assistant" "Write a Python function for sorting"
```

**Continue a conversation:**
```bash
superclaude --conversation history.json "What were we discussing earlier?"
```

**Pipe text through Claude:**
```bash
cat document.md | superclaude "Fix grammar and improve readability"
```

## Important Notes

- Authentication requires valid Claude API credentials (set via environment variables or config)
- API usage may incur costs depending on your plan
- Conversation history is stored locally in JSON format
- Model availability depends on your API access tier
- Temperature values closer to 0 produce more deterministic results; values closer to 1 produce more creative responses
