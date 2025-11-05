# tl - Tasks, Boards & Notes for the Command Line

A task management and note-taking system designed for terminal workflows, enabling users to create tasks, organize them across multiple boards, and maintain notes without leaving the command line.

## Common Use Cases

- Create and manage tasks with priorities and due dates
- Organize tasks across multiple boards
- Search and filter tasks by various attributes
- Archive and restore completed or temporary items
- Take quick notes alongside task management

## Essential Commands

| Command | Description |
|---------|-------------|
| `tl task` / `tl t` | Create a new task with optional priority and due date |
| `tl note` / `tl n` | Create a note with optional priority |
| `tl check` / `tl c` | Check/uncheck a task (mark as done) |
| `tl list` / `tl l` | List items by attributes or search terms |
| `tl find` / `tl f` | Search for items by search terms |
| `tl delete` / `tl d` | Delete an item permanently |
| `tl move` / `tl m` | Move items between boards |
| `tl priority` / `tl p` | Update task priority level |
| `tl due` | Update or set task due date |
| `tl begin` / `tl b` | Start/pause a task |

## Practical Examples

Create a new task:
```bash
tl task Buy groceries
tl t -p 3 "Fix critical bug"
```

Check off a completed task:
```bash
tl check 1
```

Search and list items:
```bash
tl find bug
tl list @board-name
```

Organize across boards:
```bash
tl move 5 work-board
```

Archive or restore items:
```bash
tl archive
tl restore 3
```

Create and manage notes:
```bash
tl note "Meeting notes from standup"
```

## Important Notes

- Use item IDs returned from commands to reference specific tasks or notes
- The `clear` command deletes all checked items permanently
- The `refactor` command rearranges all item IDs sequentially
- For detailed command options and full documentation, see: https://github.com/perryrh0dan/taskline#flight-manual
- Boards allow organizing tasks into separate contexts (work, personal, projects, etc.)
