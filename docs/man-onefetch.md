# onefetch

**Display Git repository information in your terminal**

Onefetch is a command-line tool that displays detailed information about a Git repository in a beautifully formatted output, including statistics, languages, contributors, and more.

## Common Use Cases

- Display repository statistics and language breakdown at a glance
- Show repository information without needing to visit the web interface
- Generate a quick overview of project composition and activity
- Export repository information for documentation or reports
- Integrate repository info into terminal workflows

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-r, --repo <PATH>` | Specify the repository path (default: current directory) |
| `-o, --output <FORMAT>` | Output format: `text`, `json`, or `markdown` (default: `text`) |
| `-i, --include <FIELDS>` | Include specific fields in output |
| `-e, --exclude <FIELDS>` | Exclude specific fields from output |
| `-d, --no-color` | Disable colored output |
| `-a, --ascii` | Use ASCII characters instead of Unicode |
| `-T, --text-colors` | Use text colors in output |
| `--no-title` | Omit the repository title from output |
| `--no-bold` | Disable bold text styling |
| `-h, --help` | Display help information |

## Practical Examples

### Basic Repository Summary
```bash
onefetch
```
Displays full repository information for the current directory.

### Show Repository Statistics from Specific Path
```bash
onefetch --repo /path/to/repo
```
Display information for a repository at a specific location.

### Export as JSON
```bash
onefetch --output json
```
Output repository data in JSON format for programmatic use.

### Export as Markdown
```bash
onefetch --output markdown
```
Generate markdown-formatted output suitable for documentation.

### Show Only Specific Fields
```bash
onefetch --include lines,languages,contributors
```
Display only selected fields like line count, languages, and contributors.

### Disable Styling
```bash
onefetch --no-color --ascii
```
Output with no colors and ASCII characters only for compatibility.

### Combine Multiple Options
```bash
onefetch --repo /path/to/repo --output json --exclude churn
```
Display repo info in JSON format while excluding churn statistics.

## Important Notes

- Onefetch works best in repositories with commit history
- Requires a valid Git repository to function
- JSON output is useful for shell scripting and automation
- Use `--exclude` with field names to filter the output
- The tool respects `.gitignore` settings when calculating statistics
- Some fields may be unavailable in new repositories or forks
