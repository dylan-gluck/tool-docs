# md-tree - Markdown Tree Parser CLI

A powerful command-line tool for parsing, extracting, and manipulating markdown document structures. Perfect for breaking apart large markdown files, analyzing their hierarchy, and reassembling sections.

## Common Use Cases

- **Extract sections**: Pull out specific headings and their content from markdown files
- **Split large documents**: Break markdown files into separate files organized by heading level
- **Analyze structure**: View document hierarchy as a tree or generate tables of contents
- **Search by pattern**: Find headings using CSS-like selectors
- **Validate links**: Check that all markdown links in a document are reachable
- **Generate statistics**: Get overview metrics about document structure and content

## Essential Commands

| Command | Purpose |
|---------|---------|
| `md-tree list <file>` | List all headings in the file |
| `md-tree extract <file> <heading>` | Extract specific section by heading text |
| `md-tree extract-all <file> [level]` | Extract all sections at specified heading level |
| `md-tree explode <file> <dir>` | Split file into separate files organized in directory |
| `md-tree assemble <dir> <file>` | Reassemble exploded sections back into one file |
| `md-tree tree <file>` | Display document structure as a tree |
| `md-tree search <file> <selector>` | Find sections using CSS-like selectors |
| `md-tree stats <file>` | Show document statistics |
| `md-tree toc <file>` | Generate table of contents |
| `md-tree check-links <file>` | Verify all links are reachable |

## Key Options

- `-o, --output <dir>`: Specify output directory for extracted files
- `-l, --level <number>`: Specify heading level to work with
- `-f, --format <json|text>`: Set output format (default: text)
- `--max-level <number>`: Maximum heading level for TOC (default: 3)
- `-r, --recursive`: Recursively check linked markdown files for link validation

## Practical Examples

```bash
# View all headings in a markdown file
md-tree list README.md

# Extract a specific section
md-tree extract README.md "Installation"

# Split file into separate sections at level 2
md-tree extract-all README.md 2 --output ./sections

# Explode document into organized directory structure
md-tree explode README.md ./exploded

# Reassemble the exploded sections
md-tree assemble ./exploded reassembled.md

# View document structure as tree
md-tree tree README.md

# Search for level 2 headings
md-tree search README.md "heading[depth=2]"

# Generate table of contents (max 2 levels)
md-tree toc README.md --max-level 2

# Verify all links in document and linked files
md-tree check-links README.md --recursive
```

## Important Notes

- The `extract-all` command defaults to level 2 headings if no level is specified
- The `explode` command creates both separate section files and an index file
- Use the `--recursive` flag with `check-links` to validate links across multiple markdown files
- The tool supports JSON output format for programmatic integration
