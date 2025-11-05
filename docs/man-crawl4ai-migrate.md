# crawl4ai-migrate

**Description**: CLI tool for migrating Crawl4AI projects and configurations to newer versions.

## Common Use Cases

- Migrate legacy Crawl4AI project configurations to the latest version format
- Update deprecated syntax and options in existing projects
- Perform batch migrations across multiple project files
- Validate project compatibility before and after migration
- Generate migration reports and logs for tracking changes

## Essential Flags

- `--help` or `-h`: Display help message with all available options
- `--version` or `-v`: Show the current version of crawl4ai-migrate
- `--config` or `-c`: Specify the path to the configuration file to migrate
- `--output` or `-o`: Set the output directory for migrated files
- `--backup`: Create backup copies of original files before migration
- `--dry-run`: Perform a test migration without writing changes to disk
- `--force` or `-f`: Overwrite existing files without confirmation
- `--verbose`: Enable detailed logging and status output

## Practical Examples

```bash
# Migrate a single configuration file
crawl4ai-migrate --config old_config.yaml

# Perform a dry run to preview changes
crawl4ai-migrate --config old_config.yaml --dry-run

# Migrate with backup and save to specific output directory
crawl4ai-migrate --config old_config.yaml --output ./migrated/ --backup

# Migrate with verbose output to track all changes
crawl4ai-migrate --config old_config.yaml --verbose

# Force overwrite existing migrated files
crawl4ai-migrate --config old_config.yaml --output ./migrated/ --force

# Check the current version
crawl4ai-migrate --version
```

## Important Notes

- Always use `--dry-run` first to preview changes before applying migrations
- Enable `--backup` to preserve original files in case rollback is needed
- Use `--verbose` mode when troubleshooting migration issues
- Check the migration report after completion to verify all changes were successful
- Some legacy features may require manual updates after automated migration

