# taskline - Terminal-based Task Manager

A minimal, fast, and simple task management CLI tool that stores tasks locally in JSON format.

## Common Use Cases

- Create and manage tasks directly from the terminal
- Mark tasks as complete or archive them
- View all tasks with their priority and status
- Filter tasks by status (pending, completed, archived)
- Quickly check your task list without leaving the terminal

## Essential Flags

| Flag | Purpose |
|------|---------|
| `add` | Add a new task with optional priority |
| `list` / `ls` | Display all tasks with status and priority |
| `done` | Mark a task as completed |
| `remove` / `rm` | Delete a task permanently |
| `archive` | Move a task to archive |
| `clear` | Remove all completed tasks |
| `-p, --priority` | Set task priority (high, medium, low) |
| `-d, --description` | Add detailed description to a task |
| `--version` | Display version information |

## Practical Examples

**Add a simple task:**
```bash
taskline add "Review pull requests"
```

**Add a high-priority task:**
```bash
taskline add "Fix critical bug" --priority high
```

**View all tasks:**
```bash
taskline list
```

**Mark a task as done:**
```bash
taskline done 1
```

**Remove a completed task:**
```bash
taskline remove 2
```

**Archive completed tasks:**
```bash
taskline archive 3
```

**Clear all completed tasks at once:**
```bash
taskline clear
```

## Important Notes

- Tasks are stored in a local JSON file (typically in `~/.taskline/tasks.json`)
- Task IDs are numerical and assigned sequentially
- The tool is designed for simplicity and speed - not intended as a full project management system
- Deleted tasks cannot be recovered, so use `remove` carefully
- Archive functionality preserves completed tasks for reference before clearing
