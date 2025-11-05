# crwl

**Website crawler that extracts content and structured data from web pages**

## Common Use Cases

- Crawl a website and extract content in various formats (JSON, Markdown)
- Extract structured data from web pages using LLM with optional schema validation
- Ask questions about crawled content for intelligent extraction
- Perform deep crawls using different traversal strategies (BFS, DFS, best-first)
- Configure browser behavior and crawler parameters for specific scraping needs

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-o, --output [format]` | Output format: `all`, `json`, `markdown`, `md`, `markdown-fit`, `md-fit` |
| `-O, --output-file PATH` | Write output to file instead of stdout |
| `-j, --json-extract TEXT` | Extract structured data using LLM with optional description |
| `-s, --schema PATH` | Validate extraction with JSON schema |
| `-q, --question TEXT` | Ask a question about the crawled content |
| `-C, --crawler-config PATH` | Crawler configuration file (YAML/JSON) |
| `-B, --browser-config PATH` | Browser configuration file (YAML/JSON) |
| `--deep-crawl [bfs\|dfs\|best-first]` | Enable deep crawling with specified strategy |
| `--max-pages INTEGER` | Maximum pages to crawl in deep crawl mode |
| `-v, --verbose` | Enable verbose output |
| `-bc, --bypass-cache` | Bypass cache when crawling |

## Practical Examples

```bash
# Basic crawl of a website
crwl crawl https://example.com

# Extract as JSON and save to file
crwl crawl https://example.com -o json -O output.json

# Ask a question about the content
crwl crawl https://example.com -q "What are the main features?"

# Extract structured data with LLM
crwl crawl https://example.com -j "Extract all product prices"

# Validate extraction with JSON schema
crwl crawl https://example.com -j "Extract products" -s schema.json

# Deep crawl using breadth-first strategy, max 50 pages
crwl crawl https://example.com --deep-crawl bfs --max-pages 50

# Use crawler config and output as markdown
crwl crawl https://example.com -C config.yaml -o markdown -O output.md
```

## Important Notes

- Default output format is printed to stdout; use `-O` flag to save to file
- LLM extraction (`-j`) supports optional description for better context
- Deep crawl strategies: BFS explores breadth-first, DFS explores depth-first, best-first prioritizes promising pages
- Browser and crawler parameters can be configured via config files (YAML/JSON) or inline with `-b` and `-c` flags using `key1=value1,key2=value2` format
- Use `-bc` flag to bypass cache for fresh data on repeat crawls
