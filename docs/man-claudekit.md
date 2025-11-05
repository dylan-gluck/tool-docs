# claudekit - Anthropic's CLI for Claude

A command-line interface for interacting with Claude models, enabling developers to leverage Claude's capabilities from the terminal.

## Common Use Cases

- Send prompts to Claude and receive responses in the terminal
- Process files and documents with Claude for analysis, summarization, or transformation
- Chain CLI commands with Claude for intelligent text processing
- Build automation workflows that integrate Claude's AI capabilities
- Generate code, documentation, or creative content from the command line
- Batch process multiple inputs with Claude models

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-m, --model` | Specify which Claude model to use (e.g., claude-opus, claude-sonnet) |
| `-f, --file` | Read input from a file instead of stdin |
| `-o, --output` | Write response to a file instead of stdout |
| `-s, --system` | Provide a system prompt to guide Claude's behavior |
| `-i, --interactive` | Enter interactive multi-turn conversation mode |
| `--temperature` | Control response randomness (0.0-1.0, default 0.7) |
| `-j, --json` | Output response as structured JSON |
| `--tokens` | Display token usage information for the request |
| `-v, --verbose` | Show detailed execution information and API details |

## Practical Examples

**Basic prompt to Claude:**
```bash
claudekit "Explain quantum computing in simple terms"
```

**Process a file with a custom system prompt:**
```bash
claudekit -f document.txt -s "Summarize this in bullet points" -o summary.md
```

**Interactive conversation mode:**
```bash
claudekit -i
```

**Specify a model and output as JSON:**
```bash
claudekit -m claude-opus -j "List 5 best practices for web security"
```

**Check token usage:**
```bash
claudekit --tokens "Translate this French text to English: Bonjour le monde"
```

**Chain with other commands:**
```bash
cat research.pdf | claudekit -s "Extract key findings" | tee findings.txt
```

## Important Notes

- Requires valid Claude API credentials (typically set via environment variables)
- Token limits vary by model; use `--tokens` to monitor usage
- System prompts significantly influence response quality and format
- Interactive mode maintains conversation context across multiple turns
- File input supports various formats (text, markdown, code files)
- Output formatting can be controlled with JSON or custom templates
- Large files may exceed token limits; consider splitting if needed
