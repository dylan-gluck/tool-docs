# gemini-cli

Command-line interface for Google's Gemini AI API, enabling prompt execution and chat interactions from the terminal.

## Common Use Cases

- Execute quick AI prompts and receive responses directly in your terminal
- Engage in multi-turn conversations with the Gemini AI model
- Process text files and pipe content through Gemini for analysis or transformation
- Stream responses for real-time feedback on longer operations
- Configure API keys and manage authentication for automated workflows

## Essential Flags

- `-k, --key` - Set or specify the Gemini API key for authentication
- `-m, --model` - Choose the Gemini model version (default: gemini-pro)
- `-t, --temperature` - Control response creativity (0-1, where 0 is deterministic, 1 is creative)
- `-s, --system` - Provide a system prompt to set context or instructions for the model
- `-c, --context` - Include conversation history or previous messages for continuity
- `-j, --json` - Parse and format output as JSON
- `-f, --file` - Read input from a file instead of command-line arguments
- `--stream` - Enable streaming responses for real-time output display

## Practical Examples

**Send a simple prompt:**
```bash
gemini-cli "Explain quantum computing in simple terms"
```

**Set your API key:**
```bash
gemini-cli --key "your-api-key-here"
```

**Use a specific model with custom temperature:**
```bash
gemini-cli -m gemini-1.5-pro -t 0.7 "Write a creative story about robots"
```

**Process file content through Gemini:**
```bash
gemini-cli --file mytext.txt --system "Summarize the following text:"
```

**Pipe content from another command:**
```bash
cat document.txt | gemini-cli "Translate to Spanish"
```

**Stream responses for long operations:**
```bash
gemini-cli --stream "Generate a comprehensive guide on machine learning"
```

## Important Notes

- Requires a valid Google Gemini API key to function; obtain one from Google AI Studio
- API usage is subject to rate limits and may incur costs depending on your plan
- System prompts can significantly influence response quality and should be crafted carefully
- Temperature settings above 0.8 may produce unpredictable or nonsensical results
- Long conversations without clearing context may hit token limits; manage conversation history accordingly
