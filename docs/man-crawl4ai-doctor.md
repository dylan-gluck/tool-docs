# crawl4ai-doctor

**A health check and diagnostic tool for Crawl4AI web crawling framework**

Verifies that Crawl4AI is properly installed and functioning by running a series of tests including browser configuration, crawling capabilities, and content extraction.

## Common Use Cases

- **Verify installation**: Check if Crawl4AI is correctly installed and all dependencies are available
- **Test crawling capabilities**: Validate that the browser engine (Chromium) is functioning properly
- **Check content extraction**: Confirm that markdown extraction and screenshot functionality work
- **Diagnose issues**: Identify problems with browser configuration or Crawl4AI setup

## What It Does

When executed, `crawl4ai-doctor` performs the following tests:

1. **Initialization check**: Verifies Crawl4AI version and loads required modules
2. **Browser configuration**: Sets up a headless Chromium browser with specific viewport dimensions (1280x720)
3. **Network test**: Attempts to crawl https://crawl4ai.com
4. **Content extraction**: Validates that markdown extraction works correctly
5. **Media export**: Tests screenshot capability
6. **Cache bypass**: Ensures fresh content is fetched (bypasses cache)

## Usage

```bash
crawl4ai-doctor
```

The tool runs automatically with no command-line options or arguments. It performs a complete health check and reports pass/fail status.

## Output

- **Success**: Displays `✅ Crawling test passed!` with timing information
- **Failure**: Shows `❌ Test failed:` with error details
- **Logging**: Provides detailed progress logs with tags like `[INIT]`, `[TEST]`, `[EXPORT]`, `[FETCH]`, `[SCRAPE]`, `[COMPLETE]`

## Important Notes

- Requires internet connectivity (tests crawling of https://crawl4ai.com)
- Requires Chromium browser to be installed and available
- Headless mode is used (no visual browser window)
- Screenshot capability is tested automatically
- Tests use a bypass cache mode to ensure fresh content retrieval
- HTTPS certificate errors are ignored during testing
