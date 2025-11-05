# docling-tools

Command-line tool for managing Docling models, including downloading and managing various document processing models.

## Common Use Cases

- Download predefined models for document layout analysis and processing
- Download specific models like layout, tableformer, code_formula, or picture_classifier
- Download all available models at once
- Download models from HuggingFace repositories
- Customize the output directory for model storage

## Essential Commands

**`docling-tools models download [MODELS]`**
Download specific or predefined models. Available models: `layout`, `tableformer`, `code_formula`, `picture_classifier`, `smolvlm`, `granitedocling`, `granitedocling_mlx`, `smoldocling`, `smoldocling_mlx`, `granite_vision`, `easyocr`.

**`docling-tools models download-hf-repo MODELS...`**
Download models directly from HuggingFace repositories by their repo ID (e.g., `ds4sd/docling-models`).

## Important Flags

- `--output-dir, -o PATH` - Specify where to download models (default: `/Users/dylan/.cache/docling/models`)
- `--force / --no-force` - Force download even if models already exist (default: `--no-force`)
- `--all` - Download all available models (cannot be used with specific model names)
- `--quiet, -q` - Suppress extra output, print only the models directory
- `--help` - Show help message and exit

## Practical Examples

```bash
# Download default set of predefined models
docling-tools models download

# Download specific models
docling-tools models download layout tableformer code_formula

# Download all available models
docling-tools models download --all

# Download to custom directory
docling-tools models download --output-dir /custom/path layout

# Force re-download of models
docling-tools models download --force layout

# Download from HuggingFace repository
docling-tools models download-hf-repo ds4sd/docling-models

# Download quietly, output only the models directory
docling-tools models download --quiet layout
```

## Important Notes

- Default model cache directory: `/Users/dylan/.cache/docling/models`
- The `--all` flag is mutually exclusive with specifying individual model names
- Use `--force` carefully as it will re-download models even if they already exist
- HuggingFace repository downloads require the repo ID (e.g., `ds4sd/docling-models`)
