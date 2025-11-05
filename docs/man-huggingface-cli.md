# huggingface-cli (hf)

Hugging Face Hub command-line interface for managing models, datasets, and spaces on the Hugging Face Hub.

## Common Use Cases

- **Download models and datasets** from the Hub to your local machine
- **Upload files and folders** to repositories on the Hub
- **Authenticate** with your Hugging Face account
- **Manage repositories** (create, delete, move, configure)
- **Handle local cache** of downloaded Hub content

## Essential Commands

| Command | Purpose |
|---------|---------|
| `hf auth login` | Login with a Hugging Face access token |
| `hf auth logout` | Logout from a specific token |
| `hf auth whoami` | Display currently logged-in account |
| `hf download REPO_ID` | Download files from a repository |
| `hf upload REPO_ID LOCAL_PATH` | Upload files or folders to a repository |
| `hf repo create` | Create a new repository on the Hub |
| `hf repo delete REPO_ID` | Delete a repository |
| `hf cache ls` | List cached repositories |
| `hf cache prune` | Remove detached revisions from cache |

## Key Flags

**Download options:**
- `--repo-type [model|dataset|space]` - Specify repository type (default: model)
- `--revision TEXT` - Git revision (branch, tag, or commit hash)
- `--include PATTERN` - Glob patterns to include files
- `--exclude PATTERN` - Glob patterns to exclude files
- `--local-dir PATH` - Directory for downloaded files
- `--force-download` - Re-download even if cached
- `--dry-run` - Preview download without downloading
- `--max-workers N` - Parallel download workers (default: 8)
- `--quiet` - Disable progress bars

**Upload options:**
- `--repo-type [model|dataset|space]` - Repository type (default: model)
- `--revision TEXT` - Git revision for upload target
- `--private` - Create private repo if it doesn't exist
- `--include PATTERN` - Glob patterns for files to upload
- `--exclude PATTERN` - Glob patterns to exclude
- `--delete PATTERN` - Delete files matching pattern
- `--commit-message TEXT` - Custom commit message
- `--create-pr` - Upload as a pull request
- `--token TEXT` - User access token

## Practical Examples

```bash
# Login to Hugging Face
hf auth login

# Download a model from the Hub
hf download username/model-name

# Download specific files from a repository
hf download username/repo-name config.json model.safetensors

# Download with inclusion/exclusion patterns
hf download username/repo --include "*.json" --exclude "old_*"

# Upload a file to a repository
hf upload username/repo-name ./model.safetensors

# Upload a folder and specify destination path
hf upload username/repo-name ./my-folder ./destination-path

# Create a new repository
hf repo create my-new-repo

# List cached models and datasets
hf cache ls

# Remove a specific cached revision
hf cache rm username/model-name
```

## Important Notes

- **Authentication**: Most operations require a valid Hugging Face token. Generate tokens at `https://huggingface.co/settings/tokens`
- **Default type**: Repository type defaults to "model" unless specified with `--repo-type`
- **Caching**: Downloaded files are cached by default; use `--force-download` to re-download
- **Parallel downloads**: Download speed improves with parallel workers (`--max-workers` flag)
- **Git revisions**: Supports branch names, tags, or commit hashes for specific versions
