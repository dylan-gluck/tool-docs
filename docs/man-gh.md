# gh - GitHub CLI

Work seamlessly with GitHub from the command line.

## Common Use Cases

- **Manage pull requests**: Create, view, checkout, and merge PRs directly from the CLI
- **Work with issues**: Create, view, and manage GitHub issues
- **Repository operations**: Clone repositories, manage branches, and view repo information
- **Authentication**: Authenticate with GitHub and manage SSH/GPG keys
- **GitHub Actions**: View workflow runs and manage caches
- **API access**: Make authenticated requests to the GitHub API

## Essential Commands

| Command | Purpose |
|---------|---------|
| `gh auth login` | Authenticate gh and git with GitHub |
| `gh issue create` | Create a new GitHub issue |
| `gh pr create` | Create a new pull request |
| `gh pr checkout <number>` | Check out a pull request locally |
| `gh repo clone <repo>` | Clone a GitHub repository |
| `gh api <endpoint>` | Make authenticated API requests |
| `gh search repos <query>` | Search for repositories |
| `gh run list` | View workflow runs |
| `gh config set <key> <value>` | Configure gh settings |
| `gh --version` | Show gh version |

## Practical Examples

```bash
# Create an issue
gh issue create --title "Bug fix needed" --body "Description here"

# Clone a repository
gh repo clone cli/cli

# Check out a pull request
gh pr checkout 321

# Make an API request
gh api repos/owner/repo/issues

# View recent workflow runs
gh run list

# Create a new pull request
gh pr create --title "Feature branch" --body "Changes made"

# Search for repositories
gh search repos "golang web framework"
```

## Important Notes

- Use `gh <command> <subcommand> --help` for detailed help on any command
- Core commands include: `auth`, `browse`, `issue`, `pr`, `repo`, `release`, `workflow`
- Full manual available at https://cli.github.com/manual
- Exit codes reference: `gh help exit-codes`
- Supports shell completion: `gh completion`
- Extensions can be installed for additional functionality
