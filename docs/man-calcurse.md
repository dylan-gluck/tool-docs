# calcurse

A terminal-based calendar and scheduling application for managing events, appointments, and todo items.

## Common Use Cases

- View appointments and events for specific days or date ranges
- Manage and query todo lists with priority filtering
- Export calendar data in iCalendar or pcal format
- Run in interactive mode for full scheduling interface
- Execute scheduled reminders via background daemon
- Automate calendar queries in scripts

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-a, --appointment` | Show appointments and events for today |
| `-d DATE/NUM` | Display calendar for specific date or number of days |
| `-t [NUM]` | Show todo list, optionally filtered by priority (1-9) |
| `-n, --next` | Print first appointment within next 24 hours |
| `-Q, --query` | Query calendar items for a date range with filters |
| `-G, --grep` | Search and display items in data file format |
| `-x [FORMAT]` | Export data (ical or pcal format) |
| `-i FILE` | Import iCalendar data from file |
| `-D DIR` | Specify data directory |
| `-C DIR` | Specify configuration directory |

## Practical Examples

```bash
# View appointments for today
calcurse -a

# Show calendar for next 7 days
calcurse -d 7

# Display appointments for tomorrow
calcurse -d tomorrow

# Show next upcoming appointment with time remaining
calcurse -n

# List all open todos
calcurse -t

# Show only high-priority todos (priority 1)
calcurse -t 1

# Export calendar to iCalendar format
calcurse -x ical > my_calendar.ics

# Show appointments for past 3 days and future 3 days
calcurse -Q --from -3 --days 7

# Find and display appointments matching a pattern
calcurse -G --filter-pattern "meeting"

# Start background daemon for reminders
calcurse --daemon
```

## Important Notes

- Run without options to enter interactive mode (ncurses-based interface)
- Data files stored in `~/.local/share/calcurse/` by default
- Configuration stored in `~/.config/calcurse/` by default
- Use `-P, --purge` with caution - it removes items from data files permanently
- Date format can be: `MM/DD/YYYY`, `DD/MM/YYYY`, `YYYY/MM/DD`, `YYYY-MM-DD`, or weekday names
- Filter options (start/end times, priority, completion status) can be combined
- Background daemon requires configuration to be enabled for automatic reminders
- Backup data files before using purge operations

## Date and Time Shortcuts

- `today` - current date
- `tomorrow` - next day
- `yesterday` - previous day
- Weekday names: `mon`, `tue`, `wed`, `thu`, `fri`, `sat`, `sun` (next occurrence)
- Time format: `hh:mm` in 24-hour clock (e.g., "2025-11-04 14:30")
