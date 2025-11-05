# crawl4ai-download-models

Downloads all required models for Crawl4AI operations.

## Common Use Cases

- Download all models needed for Crawl4AI functionality
- Refresh models by removing and re-downloading existing ones
- Set up a fresh Crawl4AI environment with all dependencies

## Essential Flags

| Flag | Description |
|------|-------------|
| `-h, --help` | Show help message and exit |
| `--remove-existing` | Remove existing models before downloading new ones |

## Practical Examples

**Basic model download:**
```bash
crawl4ai-download-models
```

**Download models and replace existing ones:**
```bash
crawl4ai-download-models --remove-existing
```

**View available options:**
```bash
crawl4ai-download-models --help
```

## Important Notes

- The script will download all models required for Crawl4AI
- Use `--remove-existing` if you need to replace previously downloaded models
- The script provides log output prefixed with `[LOG]` to track download progress
