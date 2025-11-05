# markscribe

Markscribe is a tool that processes markdown templates. It takes a template file as input and generates output based on that template.

## Common Use Cases

- Process markdown template files and generate output
- Write processed output to a specified file
- Transform template content based on markscribe rules

## Essential Flags

**`-write <path>`**
Write the output to the specified file path instead of stdout.

## Practical Examples

**Basic usage with a template file:**
```bash
markscribe template.md
```

**Process a template and write output to a file:**
```bash
markscribe template.md -write output.md
```

## Important Notes

- Markscribe expects a template file as a positional argument
- Without the `-write` flag, output is printed to stdout
- The template format and processing rules are determined by markscribe's internal implementation
