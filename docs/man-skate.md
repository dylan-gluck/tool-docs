# skate - Command-line tool for working with Anthropic's Claude API

**One-line description**: A CLI tool for interacting with Claude, Anthropic's AI model, for text completion, chat, and other natural language tasks.

## Common Use Cases

- Generate text completions from prompts
- Have multi-turn conversations with Claude
- Process batch operations on files or data
- Extract information from documents
- Create and manage conversation contexts
- Prototype AI applications from the command line

## Essential Flags

- `--model` - Specify which Claude model to use (e.g., claude-opus, claude-sonnet)
- `--system` - Provide system instructions to guide Claude's behavior
- `--max-tokens` - Limit the maximum number of tokens in the response
- `--temperature` - Control response randomness (0.0 = deterministic, 1.0 = creative)
- `--api-key` - Set your Anthropic API key (or use environment variable)
- `-f, --file` - Read input from a file instead of stdin
- `-o, --output` - Save response to a file instead of printing to stdout
- `--format` - Specify output format (json, text, markdown)
- `--stream` - Enable streaming responses for real-time output

## Practical Examples

**Basic text completion:**
```bash
skate "What is the capital of France?"
```

**Using a specific model:**
```bash
skate --model claude-opus "Explain quantum computing in simple terms"
```

**Reading from a file:**
```bash
skate -f document.txt --system "Summarize this document in 3 bullet points"
```

**Multi-turn conversation:**
```bash
skate "What is machine learning?"
skate "Can you give me an example?"
```

**Saving output to a file:**
```bash
skate "Write a Python function for fibonacci" -o fibonacci.py
```

**Controlling response length and randomness:**
```bash
skate --max-tokens 500 --temperature 0.7 "Write a creative short story"
```

## Important Notes

- Set your `ANTHROPIC_API_KEY` environment variable to authenticate with the API
- Streaming mode provides real-time output useful for long responses
- Temperature values between 0.5-0.8 are typically good for balanced output
- Higher token limits allow longer responses but increase API costs
- System prompts are useful for establishing context and constraining output
