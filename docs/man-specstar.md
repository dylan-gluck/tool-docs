# specstar - AI-powered test specification generator

Generate comprehensive test specifications from code using AI analysis.

## Common Use Cases

- Generate test specifications from source code files
- Create unit test outlines for new functions or classes
- Document test requirements and expected behaviors
- Analyze code structure and identify testable components
- Generate specifications in multiple formats (markdown, JSON, etc.)

## Essential Flags

- `--help, -h` - Display help information and usage examples
- `--input, -i <file>` - Specify input source code file to analyze
- `--output, -o <file>` - Write specifications to output file
- `--format, -f <format>` - Choose output format (markdown, json, yaml)
- `--model, -m <model>` - Select AI model for analysis
- `--verbose, -v` - Enable verbose output with detailed analysis
- `--language, -l <lang>` - Specify programming language for analysis
- `--depth, -d <level>` - Control analysis depth (basic, standard, comprehensive)

## Practical Examples

```bash
# Generate test specs for a JavaScript file
specstar -i app.js -o test-specs.md

# Create specifications in JSON format
specstar --input index.ts --output specs.json --format json

# Analyze with comprehensive depth and verbose output
specstar -i utils.py -o specs.md -d comprehensive -v

# Generate specifications for multiple files
specstar -i src/*.js -o specs-directory/

# Use specific AI model for analysis
specstar --input mycode.go --model gpt-4 --output go-specs.md
```

## Important Notes

- Requires internet connection for AI analysis
- Output quality depends on code clarity and comments in source files
- Generated specifications should be reviewed and refined manually
- Large files may take longer to process depending on AI service
- Ensure your API credentials are configured before running
- Generated specs serve as starting points, not production-ready test suites
