# codex

OpenAI's command-line interface for interacting with the Codex API for code generation, completion, and natural language to code translation.

## Common Use Cases

- Generate code from natural language descriptions
- Complete code snippets and functions
- Translate between programming languages
- Explain code functionality
- Create boilerplate and scaffold code
- Debug and optimize existing code

## Essential Flags

- `-m, --model`: Specify the model to use (default: `code-davinci-002`)
- `-t, --temperature`: Control creativity (0-1, default: 0.5)
- `-n, --num-completions`: Number of completions to generate (default: 1)
- `-M, --max-tokens`: Maximum tokens in response (default: 256)
- `-p, --prompt`: Input prompt or file path for code generation
- `--stop`: Stop sequence to terminate generation
- `-l, --language`: Programming language for context/output
- `--api-key`: Set API key (or use OPENAI_API_KEY environment variable)

## Practical Examples

```bash
# Generate a function from description
codex -p "Write a Python function that reverses a string"

# Complete existing code
codex -p "def fibonacci(" -M 100

# Translate code between languages
codex -p "Convert this JavaScript to Python: function add(a,b) {return a+b;}" -l python

# Generate with higher creativity
codex -p "Create a CSS animation" -t 0.8

# Get multiple suggestions
codex -p "Write a SQL query to find users" -n 3 -l sql

# Control response length
codex -p "Explain this function" -M 150 -t 0.3
```

## Important Notes

- Requires OpenAI API key (set via environment variable or flag)
- Temperature 0 = deterministic, 1 = highly creative
- Higher `max-tokens` increases latency and API costs
- The model is trained on code up to a specific date and may not know latest frameworks
- Codex API access requires OpenAI account with appropriate permissions
- Generated code should be reviewed and tested before production use

## Configuration

Set the OpenAI API key:
```bash
export OPENAI_API_KEY="your-api-key-here"
```

Or provide it with each command:
```bash
codex --api-key "your-api-key" -p "your prompt"
```
