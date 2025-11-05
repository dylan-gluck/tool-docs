# Git tldr Guide

**Git** is a distributed version control system for tracking changes in source code and coordinating work among developers.

## Common Use Cases

- Initialize a new repository or clone an existing one
- Stage, commit, and push changes to a remote repository
- Create and manage branches for feature development
- View commit history and track code changes
- Merge branches and resolve merge conflicts
- Collaborate with team members on shared repositories

## Essential Flags & Commands

| Command | Purpose |
|---------|---------|
| `git init` | Initialize a new local repository |
| `git clone <url>` | Create a copy of a remote repository |
| `git add <file>` | Stage changes for commit |
| `git commit -m "<message>"` | Record staged changes with a message |
| `git push` | Upload commits to remote repository |
| `git pull` | Fetch and merge changes from remote |
| `git branch` | List, create, or delete branches |
| `git checkout -b <branch>` | Create and switch to a new branch |
| `git merge <branch>` | Combine another branch into current branch |
| `git log` | Display commit history |
| `git status` | Show current branch and staged/unstaged changes |
| `git diff` | Display differences between commits or working tree |

## Practical Examples

**Clone a repository:**
```bash
git clone https://github.com/user/repo.git
```

**Create a feature branch and commit changes:**
```bash
git checkout -b feature/new-feature
git add .
git commit -m "Add new feature"
git push origin feature/new-feature
```

**View commit history:**
```bash
git log --oneline -10
git log --graph --all --decorate --oneline
```

**Sync with remote and merge changes:**
```bash
git fetch origin
git merge origin/main
```

**Create and switch branches:**
```bash
git branch feature-xyz
git checkout feature-xyz
# Or in one command:
git checkout -b feature-xyz
```

**Undo recent commits:**
```bash
git reset --soft HEAD~1    # Undo commit, keep changes staged
git reset --hard HEAD~1    # Undo commit, discard changes
```

## Important Notes

- **Always commit before switching branches** to avoid losing work
- **Use meaningful commit messages** for better code tracking and history
- **Pull before pushing** to avoid conflicts: `git pull && git push`
- **Dangerous operations**: `git reset --hard` and `git push --force` can overwrite history
- **Before merging**, ensure your branch is up to date: `git pull origin main`
- Use `.gitignore` to exclude files from version control (logs, node_modules, build artifacts)
- Configure your identity first:
  ```bash
  git config --global user.name "Your Name"
  git config --global user.email "your@email.com"
  ```
