# markscribe

**Auto-generate markdown content for your repositories**

Markscribe is a CLI tool that automatically generates and updates markdown documentation files in your repository, including README files, changelog summaries, and other markdown content based on templates and repository metadata.

## Common Use Cases

- Generate or update README files automatically with repository information
- Create changelog files from git history or commit messages
- Generate API documentation from source code comments
- Create table of contents for markdown files
- Batch update multiple markdown documents with consistent templates

## Essential Flags

`markscribe [OPTIONS] [COMMAND]`

- `-c, --config <FILE>` - Specify configuration file path for settings and templates
- `-t, --template <FILE>` - Use a specific template file for generation
- `-o, --output <FILE>` - Specify output file path for generated markdown
- `-r, --readme` - Generate or update README.md file
- `-f, --force` - Overwrite existing files without confirmation
- `-p, --path <DIR>` - Set repository or target directory path
- `-v, --verbose` - Enable verbose output for detailed operation logging
- `--dry-run` - Preview changes without writing files
- `--version` - Display version information

## Practical Examples

```bash
# Generate a README.md for the current repository
markscribe readme

# Update README with a specific template
markscribe -t templates/readme.template -o README.md

# Generate documentation with dry-run to preview changes
markscribe --dry-run -r

# Generate markdown from config file
markscribe -c .markscribe.yml

# Force overwrite existing files
markscribe -f -o docs/API.md

# Verbose output for debugging generation process
markscribe -v --readme

# Generate changelog from git history
markscribe changelog
```

## Important Notes

- Check for a `.markscribe.yml` or similar config file in your repository for predefined templates
- Use `--dry-run` before making changes to review what will be generated
- Template files should contain placeholders that markscribe will replace with repository data
- Ensure your repository has proper git history for changelog generation features
- Generated files are typically in markdown format and ready for version control

