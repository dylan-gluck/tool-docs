# tabiew (tw) - Lightweight TUI for Tabular Data

A lightweight terminal user interface (TUI) application to view and query tabular data files including CSV, TSV, Parquet, JSON, Arrow, Excel, SQLite, and fixed-width format files.

## Common Use Cases

- View and explore CSV or TSV files interactively
- Query Parquet and Excel spreadsheet data without external tools
- Load multiple files and concatenate them vertically
- Inspect data types and schemas before processing
- View SQLite database tables with custom key support

## Essential Flags

| Flag | Description |
|------|-------------|
| `-f, --format` | Specify input format (dsv, parquet, jsonl, json, arrow, fwf, sqlite, excel). Auto-detected by default. |
| `--separator` | Character used as field delimiter in DSV files (default: comma) |
| `--quote-char` | Character for quoting fields in DSV files (default: double quote) |
| `--no-header` | Treat input as having no header row |
| `--infer-schema` | Method to infer schema: no, fast, or safe (default: safe) |
| `--infer-datetimes` | Perform additional processing to parse date and datetime columns |
| `--theme` | Set UI theme (monokai, argonaut, nord, catppuccin, tokyo-night, chakra, terminal, config) |
| `--ignore-errors` | Continue loading despite parsing errors |
| `--multiparts` | Paths to files to concatenate vertically |
| `-s, --script` | Path to startup script for automation |

## Practical Examples

```bash
# View a CSV file interactively
tabiew data.csv

# Load TSV with custom separator
tabiew --format dsv --separator $'\t' data.tsv

# Open Parquet file
tabiew data.parquet

# Load multiple files and concatenate vertically
tabiew --multiparts file1.csv file2.csv file3.csv

# View Excel spreadsheet
tabiew spreadsheet.xlsx

# Query SQLite database table
tabiew --format sqlite --sqlite-key mykey database.db

# View CSV without header row
tabiew --no-header --separator '|' data.csv

# Infer date/datetime columns automatically
tabiew --infer-datetimes transactions.csv
```

## Important Notes

- Format is auto-detected based on file extension if not specified
- Fixed-width format (FWF) files require `--widths` parameter with comma-separated column widths
- Theme can be customized via config file; use `--generate-theme` to create sample config in `$HOME/.config/tabiew`
- Type inference can be disabled with `--no-type-inference` if causing issues
- Use `--ignore-errors` to skip malformed rows when loading problematic files
