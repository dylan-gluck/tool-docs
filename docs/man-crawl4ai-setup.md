# crawl4ai-setup

Post-installation setup utility for Crawl4AI that initializes required components.

## Purpose

`crawl4ai-setup` runs post-installation tasks for the Crawl4AI package. It automatically installs Playwright browsers, Patchright browsers for undetected mode, and initializes the database.

## Common Use Cases

- **First-time setup**: Run after initial Crawl4AI installation to prepare all dependencies
- **API-only setup**: Initialize without browser dependencies by setting `CRAWL4AI_MODE=api`
- **Dependency reinstallation**: Re-run to install or repair browser installations
- **Database initialization**: Set up the Crawl4AI database for the first time

## Essential Options

The command operates based on environment variables:

- `CRAWL4AI_MODE=api` - Skip Playwright browser installation and only set up API mode components
- No command-line flags are available; configuration is handled exclusively through environment variables

## Practical Examples

**Standard post-installation setup**:
```bash
crawl4ai-setup
```
Installs Playwright browsers, Patchright browsers for undetected mode, and initializes the database.

**API-only setup (skip browser installation)**:
```bash
CRAWL4AI_MODE=api crawl4ai-setup
```
Runs post-installation tasks without installing Playwright browsers, suitable for API-only deployments.

## What Gets Installed

The setup process performs the following tasks in sequence:

1. **Playwright browsers** - Web automation framework for web scraping
2. **Patchright browsers** - Undetected browser mode for circumventing bot detection
3. **Database initialization** - Sets up the Crawl4AI database for persistent storage

## Important Notes

- This is an automatic setup command with no interactive options or flags
- All output follows the `[INIT]....` and `[COMPLETE]` format showing progress
- The command is typically run once after package installation
- Browser installation requires disk space and internet connectivity
- Set `CRAWL4AI_MODE=api` before running if you don't need browser automation
