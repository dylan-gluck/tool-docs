# gh - GitHub CLI

GitHub's official command-line tool for interacting with GitHub from your terminal. Manage repositories, issues, pull requests, and more without leaving the command line.

## Common Use Cases

- Create and manage pull requests and issues
- Clone and work with GitHub repositories
- View repository information and status
- Authenticate and manage GitHub workflows
- Release management and version control

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-R, --repo` | Specify the target repository (owner/repo format) |
| `-h, --help` | Display help information for any command |
| `--version` | Show the gh CLI version |
| `-B, --browser` | Open results in your web browser |
| `--json` | Format output as JSON for scripting |
| `-q, --quiet` | Suppress non-essential output |
| `--web` | Open in GitHub's web interface |

## Practical Examples

**Authenticate with GitHub**
```bash
gh auth login
```
Initiates the authentication flow to connect gh with your GitHub account.

**Create a new pull request**
```bash
gh pr create --title "Add feature" --body "Description here"
```
Creates a pull request in the current repository with specified title and description.

**List open issues**
```bash
gh issue list --state open --limit 10
```
Shows the 10 most recent open issues in the current repository.

**View a specific pull request**
```bash
gh pr view 42
```
Displays detailed information about pull request #42.

**Clone a repository**
```bash
gh repo clone owner/repo
```
Clones a repository using your authenticated GitHub account.

**Check repository status**
```bash
gh repo view
```
Shows information about the current repository including description, visibility, and permissions.

**Create a GitHub release**
```bash
gh release create v1.0.0 --title "Version 1.0.0"
```
Creates a new release with the specified tag and title.

## Important Notes

- You must authenticate with `gh auth login` before using most commands
- gh respects your existing git configuration and SSH keys
- Use `gh [command] --help` for detailed information on any subcommand
- JSON output is useful for scripting and automation workflows
- Most commands default to the current repository if `-R` is not specified
