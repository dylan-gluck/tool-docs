# git-lfs - tldr Guide

Git LFS (Large File Storage) is a Git extension that replaces large files with small pointer files, storing the actual file contents on a separate server.

## Common Use Cases

- Track large binary files (images, videos, datasets) without bloating your repository
- Improve clone and fetch performance for repositories with large files
- Work with multiple large files efficiently in collaborative projects
- Manage files exceeding Git's practical limits (multi-GB files)

## Essential Commands

**`git lfs install`**
Initialize Git LFS for your system or repository (required once per repo).

**`git lfs track <pattern>`**
Specify which files should be stored in LFS (e.g., `*.psd`, `*.zip`).

**`git lfs untrack <pattern>`**
Stop tracking specific file patterns in LFS.

**`git lfs ls-files`**
List all files currently tracked by LFS.

**`git lfs pull`**
Download LFS file contents after cloning or checking out branches.

**`git lfs push`**
Upload LFS objects to the remote server.

**`git lfs migrate`**
Convert existing Git history to use LFS (useful for retroactive tracking).

**`git lfs status`**
Show the status of LFS files in your working directory.

## Practical Examples

```bash
# Initialize LFS in your repository
git lfs install

# Track all PNG and PSD files
git lfs track "*.png" "*.psd"

# View what's being tracked
git lfs ls-files

# After cloning, download LFS content
git lfs pull

# Convert existing large files to LFS
git lfs migrate import --include="*.mp4" --include="*.zip"

# Check which LFS files need syncing
git lfs status
```

## Important Notes

- Always run `git lfs install` before first use in a repository
- Tracked files are stored in `.gitattributes` - commit this file
- LFS requires a compatible remote (GitHub, GitLab, Bitbucket, or custom server)
- When switching branches, run `git lfs pull` to fetch the correct file versions
- LFS files are not included in shallow clones by default
