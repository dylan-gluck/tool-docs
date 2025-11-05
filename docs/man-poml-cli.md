# poml-cli

Command-line tool for processing input strings and files with context variables, stylesheets, and various output formatting options.

## Common Use Cases

- Process template strings with variable substitution using context data
- Transform input files with stylesheet transformations
- Generate JSON output in speaker mode for interactive applications
- Validate and parse input with strict mode enabled by default
- Pretty print output for human-readable results

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-i, --input` | Process an inline input string directly |
| `-f, --file` | Read and process content from a file |
| `-o, --output` | Write processed output to a file |
| `-c, --context` | Pass context variables as an array for substitution |
| `--contextFile` | Load context variables from a JSON file |
| `-s, --stylesheet` | Apply transformations using a stylesheet file |
| `--stylesheetFile` | Apply transformations using a stylesheet JSON file |
| `-t, --trim` | Trim whitespace between elements during parsing (default: true) |
| `--speakerMode, --chat` | Output results in JSON speaker mode format (default: true) |
| `-p, --prettyPrint` | Pretty print the output for readability |
| `--strict` | Enable strict mode validation (default: true) |
| `--cwd` | Set working directory (defaults to file location or current directory) |
| `--traceDir` | Enable tracing and save debug files to specified directory |

## Practical Examples

```bash
# Process a simple input string
poml-cli --input "Hello, world!"

# Process a file and write output
poml-cli --file input.txt --output result.txt

# Apply context variables to template
poml-cli --input "Name: {name}" --context name=John

# Load context from JSON file
poml-cli --file template.txt --contextFile vars.json

# Pretty print output as JSON
poml-cli --input "content" --prettyPrint

# Apply stylesheet transformation
poml-cli --file input.txt --stylesheet rules.css

# Enable tracing for debugging
poml-cli --file input.txt --traceDir ./trace
```

## Important Notes

- **Whitespace trimming enabled by default** - Use `--trim false` to disable if you need to preserve spacing
- **Speaker mode enabled by default** - Set `--speakerMode false` to disable JSON output formatting
- **Strict mode enabled by default** - Validates input rigorously; disable with `--strict false` if needed
- **Working directory defaults** - If using a file, cwd defaults to that file's directory; otherwise uses current directory
- **Context variables** - Can be provided inline with `-c` or loaded from JSON with `--contextFile`
