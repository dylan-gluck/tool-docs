# tabiew - Terminal Table Viewer

A lightweight terminal UI for viewing and exploring tabular data in various formats.

## Common Use Cases

- View CSV, JSON, and other tabular data files in an interactive terminal interface
- Filter and search through large datasets without leaving the terminal
- Export filtered data to different formats
- Navigate and inspect structured data with keyboard shortcuts
- Inspect CSV files with syntax highlighting and formatting

## Essential Flags

- `-o, --output FORMAT` - Specify output format (csv, json, tsv, markdown)
- `-d, --delimiter CHAR` - Set custom delimiter for parsing (default: auto-detect)
- `-h, --headers` - Treat first row as headers (enable for proper column alignment)
- `-s, --separator` - Use custom separator for multi-character delimiters
- `--no-headers` - Disable header row interpretation
- `-c, --columns NAMES` - Select specific columns to display
- `-f, --filter EXPR` - Apply filter expression to rows

## Practical Examples

**View a CSV file with headers**:
```bash
tabiew -h data.csv
```

**View JSON data in table format**:
```bash
cat data.json | tabiew
```

**Filter rows where a column matches a pattern**:
```bash
tabiew -h -f "column=='value'" data.csv
```

**Export filtered data as JSON**:
```bash
tabiew -h -o json data.csv > output.json
```

**Select specific columns from a CSV file**:
```bash
tabiew -h -c "name,email,date" data.csv
```

**View with custom delimiter**:
```bash
tabiew -d '|' data.txt
```

## Important Notes

- Use `-h` flag when your data has headers to ensure proper alignment and functionality
- The interactive UI supports arrow keys for navigation and Enter for selection
- Press `?` or `h` in the interactive mode to view available keyboard shortcuts
- Auto-detection of delimiters works for common formats (CSV, TSV, PSV)
- Large datasets load incrementally for better performance
- Filter expressions use column names when headers are enabled

## Keyboard Shortcuts (Interactive Mode)

- Arrow keys - Navigate table
- Enter - Confirm selection
- q - Quit
- ? - Show help menu
- / - Start search
