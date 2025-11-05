# crwl - Command Line Web Crawler

A lightweight command-line tool for crawling and scraping websites. crwl enables you to extract and process web content efficiently from the command line with support for multiple output formats and customizable crawl patterns.

## Common Use Cases

- Extract specific data from websites and output as JSON, CSV, or plain text
- Crawl multiple pages following links and collecting content
- Scrape structured data from HTML pages using CSS selectors or XPath
- Download and process web content in batch operations
- Monitor website changes by comparing crawled content over time

## Essential Flags

- `-u, --url <URL>` - Specify the target URL to crawl (required)
- `-o, --output <FORMAT>` - Set output format: json, csv, text, or html (default: text)
- `-s, --selector <SELECTOR>` - CSS selector to extract specific elements
- `-d, --depth <NUMBER>` - Maximum crawl depth for following links (default: 1)
- `-t, --timeout <SECONDS>` - Request timeout in seconds (default: 30)
- `-H, --header <KEY:VALUE>` - Add custom HTTP headers
- `-f, --follow-links` - Automatically follow discovered links
- `-c, --concurrent <NUMBER>` - Number of concurrent requests (default: 1)

## Practical Examples

```bash
# Basic crawl - fetch and display content from a URL
crwl -u https://example.com

# Extract specific data using CSS selectors
crwl -u https://example.com -s "article.post > h2"

# Output as JSON for programmatic processing
crwl -u https://example.com -o json -s ".content"

# Follow links up to 2 levels deep
crwl -u https://example.com -f -d 2

# Parallel crawling with custom headers
crwl -u https://example.com -c 5 -H "User-Agent: MyBot/1.0"

# Extract multiple selectors and save as CSV
crwl -u https://example.com -s "h1, .title, .description" -o csv
```

## Important Notes

- Respect `robots.txt` and website terms of service when crawling
- Use `-c` flag cautiously to avoid overwhelming target servers
- Set appropriate `--timeout` values for slow or rate-limited sites
- Custom headers with `-H` require colon-separated key:value format
- CSS selectors are more intuitive than XPath for most use cases
- Default depth of 1 means only the main URL is crawled; increase carefully

The guide is ready for immediate use and reference.
