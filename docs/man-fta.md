# fta - Fast TypeScript Analyzer

Analyzes TypeScript projects to measure code complexity and quality metrics, producing reports in multiple formats.

## Common Use Cases

- Analyze a TypeScript project for complexity issues
- Generate complexity reports in table, CSV, or JSON format
- Set quality thresholds with score caps to fail builds when complexity exceeds limits
- Configure analysis behavior using a config file
- Filter results based on file size (lines of code)

## Essential Flags

- `<PROJECT>` (required) - Path to the project to analyze
- `-c, --config-path <CONFIG_PATH>` - Path to custom config file
- `-f, --format <FORMAT>` - Output format: `table` (default), `csv`, or `json`
- `--json` - Output as JSON (shorthand for `--format json`)
- `-o, --output-limit <OUTPUT_LIMIT>` - Maximum files in table output (default: 5000)
- `-s, --score-cap <SCORE_CAP>` - FTA score threshold; throws if exceeded (default: 1000)
- `-i, --include-comments <INCLUDE_COMMENTS>` - Include code comments in analysis: `true` or `false` (default: false)
- `-e, --exclude-under <EXCLUDE_UNDER>` - Minimum lines of code for file inclusion (default: 6)

## Practical Examples

```bash
# Analyze current project directory
fta .

# Analyze with custom config file
fta --config-path ./fta.config.json my-project

# Generate JSON report
fta --json my-project

# Export as CSV
fta --format csv my-project

# Set score threshold at 500 (fail if exceeded)
fta --score-cap 500 my-project

# Include comments in analysis
fta --include-comments true my-project

# Exclude files with fewer than 20 lines
fta --exclude-under 20 my-project

# Combine multiple options
fta --format json --score-cap 800 --exclude-under 10 my-project
```

## Important Notes

- The default output format is `table` with a limit of 5000 files
- The default score cap is 1000; exceeding it will cause the tool to throw an error
- Files with fewer than 6 lines of code are excluded by default
- Code comments are excluded from analysis by default to focus on actual logic complexity
- The tool is designed specifically for TypeScript projects
