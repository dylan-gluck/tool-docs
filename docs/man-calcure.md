# calcure

Terminal-based calendar and task management application with interactive curses interface.

## Common Use Cases

- View and manage a calendar with events and tasks in an interactive terminal interface
- Create and track tasks with different statuses (normal, important, done, unimportant)
- Create calendar events on specific dates with recurrence options
- Import events from calcurse data files or iCalendar files
- Manage weather display and moon phases for enhanced calendar information

## Essential Flags

- `--task="task name"` - Add a new task and exit (saves to CSV file)
- `--event="YYYY-MM-DD-event name"` - Add a new event on specified date and exit
- `--folder="path"` - Specify custom folder for data files
- `--config="path"` - Specify custom configuration file location
- `-p` - Launch in privacy mode (hides sensitive data)
- `-j` - Launch in journal mode (alternate view)
- `-v` - Display version information
- `-i` - Import events from external calendar sources
- `-h` - Display help information

## Practical Examples

```bash
# Start calcure with default calendar view
calcure

# Add a task and exit
calcure --task="Buy groceries"

# Add an event on a specific date and exit
calcure --event="2025-12-25-Christmas"

# Launch with custom configuration
calcure --config="~/.config/calcure/custom.ini"

# Use custom data folder
calcure --folder="~/.local/share/calcure"

# Run in privacy mode
calcure -p
```

## Important Notes

- Calcure is an interactive terminal application using curses - requires a terminal environment
- Configuration stored in `~/.config/calcure/config.ini` (created on first run)
- Task data saved to CSV files in the configured folder
- Supports multiple languages: English (default), French, Russian, Italian, Brazilian Portuguese, Turkish, Chinese, Traditional Chinese, and Slovak
- Can import data from calcurse (another calendar app) or iCalendar files
- Keyboard-driven interface with customizable keybindings shown on launch
- Version: 3.2.1
