# git-lfs

Git LFS (Large File Storage) is a system for managing and versioning large files in Git repositories. Instead of storing large files as blobs, Git LFS stores pointer files in the repository while keeping actual file contents on a Git LFS server, with automatic downloading when needed.

## Common Use Cases

- **Track large binary files** (images, videos, archives) without bloating repository size
- **Initialize Git LFS** on your system and configure file tracking patterns
- **Fetch and checkout** large files when switching branches or cloning
- **Migrate existing repositories** to use Git LFS for large files
- **Lock files** on the server to prevent concurrent edits by multiple users

## Essential Commands

| Command | Purpose |
|---------|---------|
| `git lfs install` | Install Git LFS configuration (one-time per user) |
| `git lfs track "<pattern>"` | Add file patterns to track with LFS (e.g., `*.iso`, `*.psd`) |
| `git lfs untrack "<pattern>"` | Remove file patterns from LFS tracking |
| `git lfs fetch [remote]` | Download LFS files from remote server |
| `git lfs pull [remote]` | Fetch LFS changes and checkout working tree files |
| `git lfs push [remote]` | Push queued large files to LFS endpoint |
| `git lfs checkout` | Populate working copy with real content from LFS files |
| `git lfs status` | Show status of LFS files in working tree |
| `git lfs ls-files` | List LFS files in the index and working tree |
| `git lfs migrate` | Migrate repository history to or from Git LFS |

## Getting Started

1. **One-time setup**:
   ```bash
   git lfs install
   ```

2. **Track file types**:
   ```bash
   git lfs track "*.iso"
   git lfs track "*.psd"
   ```

3. **Commit tracking configuration**:
   ```bash
   git add .gitattributes
   git commit -m "Configure Git LFS"
   ```

4. **Work normally**:
   ```bash
   git add file.iso
   git commit -m "Add disk image"
   git push
   ```

## Important Notes

- Run `git lfs install` once per user account—it sets up smudge and clean filters
- Git LFS uses pointer files in the repository and a pre-push hook to upload actual content
- Large files are downloaded automatically when checking out branches containing them
- Use `git lfs lock` to prevent concurrent edits on the server
- Use `git lfs prune` to delete old LFS files from local storage
- Run `git lfs uninstall` to remove Git LFS hooks and filter configuration

## Additional Commands

- `git lfs logs`: View errors from Git LFS commands
- `git lfs env`: Display Git LFS environment configuration
- `git lfs version`: Report the Git LFS version number
- `git lfs fsck`: Check Git LFS files for consistency
- `git lfs completion`: Generate shell completion scripts
