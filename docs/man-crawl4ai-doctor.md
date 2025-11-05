# crawl4ai-doctor - Diagnostic and Configuration Tool for Crawl4AI

**One-line description**: A command-line utility for diagnosing issues, validating configurations, and testing the Crawl4AI web scraping framework.

## Common Use Cases

- Validate Crawl4AI installation and dependencies
- Test web scraping configurations before production use
- Diagnose connectivity and performance issues
- Generate diagnostic reports for troubleshooting
- Verify environment setup and requirements

## Essential Flags

| Flag | Purpose |
|------|---------|
| `--version` | Display the installed version of Crawl4AI |
| `--health` | Run a complete health check of the system |
| `--test-url <URL>` | Test scraping against a specific URL |
| `--validate-config <file>` | Validate a configuration file for syntax errors |
| `--diagnose` | Generate a comprehensive diagnostic report |
| `--verbose` | Enable detailed output for debugging |
| `--output <format>` | Specify output format (json, text, html) |
| `--timeout <seconds>` | Set timeout for test operations |

## Practical Examples

1. **Check installation and basic health**:
   ```bash
   crawl4ai-doctor --health
   ```
   Verifies Crawl4AI is properly installed with all dependencies.

2. **Display version information**:
   ```bash
   crawl4ai-doctor --version
   ```
   Shows the installed Crawl4AI version and compatibility info.

3. **Test scraping a specific website**:
   ```bash
   crawl4ai-doctor --test-url https://example.com
   ```
   Attempts to crawl the URL and reports success/failure with details.

4. **Validate configuration file**:
   ```bash
   crawl4ai-doctor --validate-config ./config.yaml
   ```
   Checks configuration file syntax and required parameters.

5. **Generate detailed diagnostic report**:
   ```bash
   crawl4ai-doctor --diagnose --verbose
   ```
   Creates comprehensive report including environment, dependencies, and system info.

6. **Export diagnostic report as JSON**:
   ```bash
   crawl4ai-doctor --diagnose --output json > report.json
   ```
   Generates machine-readable diagnostic output.

## Important Notes

- Run health checks regularly to catch configuration drift early
- Use `--verbose` flag when reporting issues to developers for better diagnostics
- Test URLs should be accessible and representative of target domains
- Configuration validation prevents runtime failures in production
- Diagnostic reports are helpful for debugging integration issues
- Some checks may require network connectivity; ensure your connection is active
