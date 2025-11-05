# onefetch

**Command-line Git information tool** that displays repository statistics and information in a visually formatted output.

## Common Use Cases

- Display repository summary with language breakdown and author information
- Customize output fields and visual formatting
- Export repository data in JSON or YAML format
- Filter repository statistics by programming language type
- Generate shell completion scripts

## Essential Flags

| Flag | Description |
|------|-------------|
| `-d, --disabled-fields <FIELD>...` | Disable specific fields from appearing in output |
| `--no-title` | Hide the repository title |
| `-e, --exclude <EXCLUDE>...` | Ignore files and directories matching pattern |
| `--no-merges` | Exclude merge commits from analysis |
| `-E, --email` | Show email addresses of authors |
| `-T, --type <TYPE>...` | Filter by language type (programming, markup, prose, data) |
| `-i, --image <IMAGE>` | Display image instead of ASCII art |
| `--ascii-language <LANGUAGE>` | Specify ASCII art language |
| `-o, --output <FORMAT>` | Output as JSON or YAML |
| `--nerd-fonts` | Use Nerd Font icons for language chips |

## Practical Examples

```bash
# Display repository info in current directory
onefetch

# Show repository info for specific path
onefetch /path/to/repo

# Hide specific fields from output
onefetch --disabled-fields lines-of-code contributors

# Exclude merge commits and show email addresses
onefetch --no-merges --email

# Export repository data as JSON
onefetch --output json

# Display only programming language files
onefetch --type programming

# Use custom image instead of ASCII art
onefetch --image /path/to/image.png

# Generate shell completions
onefetch --generate bash > ~/.bash_completion
```

## Important Notes

- Default shows 3 authors, 6 languages, and 3 file churns (customize with `--number-of-*` flags)
- Use `--languages` to list all supported programming languages
- Use `--package-managers` to view supported package managers
- ISO 8601 timestamps available with `--iso-time` flag
- True color support defaults to auto-detection with `--true-color auto|never|always`
