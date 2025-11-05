# stm - Simple Task Management Tool

A command-line task management tool for organizing and tracking tasks from the terminal.

## Common Use Cases

- Add new tasks with titles and optional descriptions
- List and filter tasks based on status and other criteria
- Search tasks using regular expressions
- Update task metadata, content sections, and details
- Export tasks to files or stdout for backup and integration
- Initialize a task management repository in a project directory

## Essential Commands

- `stm add [title]` - Create a new task with a given title
- `stm list [options]` - Display tasks with optional filtering
- `stm show [id]` - Display details of a specific task
- `stm update [id] [assignments...]` - Modify task metadata, content sections, or open in editor
- `stm delete [id]` - Permanently remove a task
- `stm grep [pattern]` - Search tasks using regular expression patterns
- `stm export [options]` - Export tasks to a file or stdout
- `stm init [options]` - Initialize an STM repository in the current directory
- `stm config [options]` - Manage STM configuration settings

## Practical Examples

```bash
# Initialize a task repository
stm init

# Add a new task
stm add "Fix login bug"

# List all tasks
stm list

# View a specific task
stm show 1

# Search tasks by pattern
stm grep "bug"

# Update task details
stm update 1 status=done

# Delete a task
stm delete 1

# Export tasks to file
stm export tasks.json
```

## Important Notes

- Run `stm init` before using STM in a new project directory to create the repository structure
- The `update` command supports flexible options for metadata, content sections, and editor integration
- Regular expressions are supported in the `grep` command for advanced searching
- Task IDs are used to reference specific tasks in commands like `show`, `update`, and `delete`

## Options

- `-h, --help` - Display help information
- `-v, --version` - Show version information
