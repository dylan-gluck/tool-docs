# huggingface-cli tldr

**Hugging Face CLI** - Command-line tool for interacting with Hugging Face Hub repositories, models, and datasets.

## Common Use Cases

- Download and upload models and datasets from/to Hugging Face Hub
- Manage repository access tokens and authentication
- Clone, push, and sync repositories containing models and datasets
- Download individual files from Hub repositories
- Configure local Hub environment settings

## Essential Flags and Commands

**`huggingface-cli login`** - Authenticate with Hugging Face Hub using your access token

**`huggingface-cli logout`** - Remove stored credentials and log out from Hugging Face Hub

**`huggingface-cli download`** - Download files or entire repositories from the Hub

**`huggingface-cli upload`** - Upload files to a repository on the Hub

**`huggingface-cli repo-create`** - Create a new repository on the Hub

**`--repo-type {model|dataset|space}`** - Specify the type of repository (default: model)

**`--local-dir`** - Specify local directory for downloads or uploads

**`--cache-dir`** - Set custom cache directory for downloaded files

**`--token`** - Provide authentication token directly without stored credentials

## Practical Examples

```bash
# Authenticate with your Hugging Face account
huggingface-cli login

# Download a model repository
huggingface-cli download gpt2 --repo-type model --local-dir ./my-model

# Download a specific file from a model
huggingface-cli download meta-llama/Llama-2-7b-hf config.json

# Upload files to a repository
huggingface-cli upload my-org/my-model ./local-files --repo-type model

# Create a new model repository
huggingface-cli repo-create my-new-model

# Download a dataset
huggingface-cli download wikitext --repo-type dataset --local-dir ./data

# Use a specific token without login
huggingface-cli download model-name --token hf_xxxxx
```

## Important Notes

- Always run `huggingface-cli login` before uploading or accessing private repositories
- Downloaded files are cached by default in `~/.cache/huggingface/`
- Use `--local-dir` to specify custom download locations to avoid cache directory usage
- Large model downloads may take considerable time depending on your connection
- Token is stored securely in `~/.huggingface/token` after login
- Requires Python 3.7+ and the huggingface-hub package installed
