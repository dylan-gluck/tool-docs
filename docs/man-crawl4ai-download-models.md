# crawl4ai-download-models

Download and manage AI models for Crawl4AI web crawling and processing.

## Common Use Cases

- Download pre-trained models for document parsing and understanding
- Set up model cache directories for offline usage
- Update existing models to the latest versions
- Manage multiple model installations on different machines
- Prepare models before running large-scale web crawling operations

## Essential Flags

- `--help, -h` - Display help message and available options
- `--model MODEL` - Specify which model to download (e.g., 'default', 'advanced')
- `--cache-dir PATH` - Set custom cache directory for model storage
- `--force, -f` - Force download even if model already exists
- `--list, -l` - List available models that can be downloaded
- `--verbose, -v` - Show detailed progress and download information
- `--no-verify` - Skip model verification after download

## Practical Examples

**Download default model:**
```bash
crawl4ai-download-models
```

**List all available models:**
```bash
crawl4ai-download-models --list
```

**Download specific model with verbose output:**
```bash
crawl4ai-download-models --model advanced --verbose
```

**Download to custom cache directory:**
```bash
crawl4ai-download-models --cache-dir /custom/path/to/models
```

**Force re-download of existing model:**
```bash
crawl4ai-download-models --model default --force
```

**Download without verification:**
```bash
crawl4ai-download-models --no-verify
```

## Important Notes

- Models can be large (100MB+); ensure sufficient disk space before downloading
- Default cache location is typically `~/.cache/crawl4ai/` or system cache directory
- Downloads require internet connection; offline installation requires pre-downloaded models
- Some models may require specific Python versions or dependencies
- Use `--force` flag carefully as it will overwrite existing models without confirmation

