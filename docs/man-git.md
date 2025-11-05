# git

Version control system for tracking changes in code and collaborating with others.

## Common Use Cases

- **Initialize a repository**: Create a new Git repository or reinitialize an existing one
- **Clone a repository**: Copy a repository into a new directory with full history
- **Stage changes**: Add file contents to the index for the next commit
- **Commit changes**: Record staged changes with a descriptive message
- **Push changes**: Upload local commits to a remote repository
- **Pull updates**: Fetch and integrate changes from a remote repository

## Essential Commands

```bash
git init               # Create a new repository
git clone <url>       # Clone a repository
git status            # Show working tree status
git add <files>       # Stage files for commit
git commit -m "msg"   # Record staged changes
git push              # Upload commits to remote
git pull              # Fetch and merge from remote
git log               # Show commit history
git diff              # Show changes between commits
git branch <name>     # Create or list branches
git switch <branch>   # Switch to a different branch
```

## Key Options

### git init
- `-q, --quiet` - Suppress non-error output
- `--bare` - Create a bare repository (no working tree)
- `-b, --initial-branch=<name>` - Set initial branch name

### git clone
- `-l, --local` - Bypass Git transport for local repos (faster)
- `--no-hardlinks` - Copy objects instead of hardlinking
- `-b, --branch=<name>` - Checkout specified branch
- `--depth <n>` - Shallow clone with limited history
- `--single-branch` - Clone only one branch

### git add
- `-A, --all` - Stage all modified and deleted files
- `-p, --patch` - Interactively choose changes to stage
- `-f, --force` - Add otherwise ignored files
- `-i, --interactive` - Interactive staging mode
- `-n, --dry-run` - Show what would be added without adding

### git commit
- `-a, --all` - Automatically stage modified files
- `-m <msg>` - Commit message
- `-p, --patch` - Interactively select hunks to commit
- `--amend` - Modify the previous commit
- `--dry-run` - Show what would be committed

### git push
- `--all` - Push all branches
- `-f, --force` - Force push (overwrites remote)
- `-u, --set-upstream` - Set remote tracking branch
- `-n, --dry-run` - Show what would be pushed
- `--tags` - Push all tags

## Practical Examples

```bash
# Start a new project
git init my-project
cd my-project

# Copy an existing repository
git clone https://github.com/user/repo.git

# Make and commit changes
git add .
git commit -m "Add new feature"

# Push to remote
git push -u origin main

# Create and switch to a branch
git branch feature-x
git switch feature-x

# Check what's different
git status
git diff

# View commit history
git log --oneline
```

## Important Notes

- **Index concept**: Git uses an "index" (staging area) to prepare changes before committing. Use `git add` to stage files, then `git commit` to record them.
- **Remote defaults**: When pushing without specifying a repository, Git uses the default `origin` remote.
- **Force push caution**: `--force` and `--force-with-lease` rewrite history and can overwrite others' work on shared branches.
- **Safety**: Re-running `git init` is safe and won't overwrite existing repository data.
- **Ignored files**: Git ignores files by default matching patterns in `.gitignore`; use `-f` flag to force-add ignored files.

