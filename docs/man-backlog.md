# backlog

Backlog.md - Project management CLI for managing tasks, documents, and decisions in your repository.

## Common Use Cases

- Initialize a backlog project in your current repository
- Create, edit, and manage tasks with different statuses
- View tasks in a Kanban board layout for visual project management
- Search tasks, documents, and decisions across your project
- Monitor project statistics and metrics with the overview command
- Generate AI-assisted drafts and manage agent instructions

## Essential Commands

- `backlog init` - Initialize backlog project in current repository with configuration options
- `backlog task create <title>` - Create a new task
- `backlog task list` - List all tasks grouped by status
- `backlog task view <taskId>` - Display task details
- `backlog task edit <taskId>` - Edit an existing task
- `backlog board view` - Display tasks in Kanban board
- `backlog search <query>` - Search tasks, documents, and decisions using shared index
- `backlog overview` - Display project statistics and metrics
- `backlog browser` - Open browser interface for task management

## Important Flags

**Init Options:**
- `--agent-instructions <instructions>` - Comma-separated agent instructions (claude, agents, gemini, copilot, cursor, none)
- `--integration-mode <mode>` - AI tool integration mode (mcp, cli, or none)
- `--web-port <number>` - Default web UI port (default: 6420)
- `--auto-open-browser <boolean>` - Auto-open browser for web UI (default: true)

**Task Options:**
- `--plain` - Use plain text output instead of formatted display

**Board Options:**
- `--layout <layout>` - Board layout (horizontal|vertical), default: horizontal
- `--vertical` - Use vertical layout (shortcut for --layout vertical)

**Search Options:**
- `--type <type>` - Limit results to type (task, document, decision)
- `--status <status>` - Filter task results by status
- `--priority <priority>` - Filter task results by priority (high, medium, low)
- `--limit <number>` - Limit total results returned

## Practical Examples

```bash
# Initialize a new backlog project with defaults
backlog init

# Create a new task
backlog task create "Implement user authentication"

# List all tasks
backlog task list

# View a specific task
backlog task view 1

# View Kanban board in vertical layout
backlog board view --vertical

# Search for high-priority tasks
backlog search --type task --priority high

# Display project overview and statistics
backlog overview

# Open browser interface for task management
backlog browser
```

## Important Notes

- The web UI runs on port 6420 by default and can auto-open in your browser
- Task IDs are typically zero-padded (configurable with --zero-padded-ids option)
- The tool integrates with git and can check task states across branches
- Search results can be filtered by type (task, document, decision) and task properties
- Use `backlog help <command>` to get detailed help for any subcommand
