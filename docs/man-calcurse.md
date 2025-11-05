# calcurse

A lightweight calendar and scheduling application for the terminal.

## Common Use Cases

- **Interactive calendar mode**: Run `calcurse` to open the interactive calendar interface
- **Query upcoming events**: Use `-Q` with date ranges to list events without opening the UI
- **Import/Export calendars**: Import iCal files with `-i` or export to ical/pcal formats with `-x`
- **Run notifications**: Use `--daemon` to run the notification daemon in the background
- **Search events**: Use `-S` with regular expressions to find specific events

## Essential Flags

| Flag | Description |
|------|-------------|
| `-Q, --query` | Print items in a given query range (use with `--from`, `--to`, `--days`) |
| `-G, --grep` | Grep items from the data files |
| `-a` | Display all items |
| `-d <date\|number>` | Query events for a specific date or relative days |
| `-n` | Query next event |
| `-r[<number>]` | Query recurring events (optionally limit by number) |
| `-s[<date>]` | Query events starting from a date |
| `-t[<number>]` | Query tasks (optionally limit by number) |
| `-S, --search <regexp>` | Match regular expression in queries |
| `--from <date>` | Set start date for query range |
| `--to <date>` | Set end date for query range |
| `--days <number>` | Limit query range to number of days |
| `-l, --limit <number>` | Limit number of query results |
| `-i, --import <file>` | Import iCal data from file |
| `-x, --export[<format>]` | Export to ical (default) or pcal format |
| `--daemon` | Run notification daemon in background |
| `-C, --confdir <dir>` | Specify configuration directory |
| `-D, --datadir <dir>` | Specify data directory |
| `-c, --calendar <file>` | Specify calendar data file |
| `-P, --purge` | Read items and write them back (cleanup) |
| `-g, --gc` | Run the garbage collector |
| `--read-only` | Do not save configuration or data files |
| `--status` | Display status of running instances |

## Practical Examples

```bash
# Open interactive calendar
calcurse

# Show all events
calcurse -a

# Query events for specific date
calcurse -d 2025-11-04

# Query next event
calcurse -n

# Query events in date range
calcurse -Q --from 2025-11-01 --to 2025-11-30

# Limit results to 5 items
calcurse -Q -a --limit 5

# Search events matching pattern
calcurse -Q -a --search "meeting"

# Import calendar from iCal file
calcurse -i calendar.ics

# Export calendar to ical format
calcurse -x

# Export calendar to pcal format
calcurse -x pcal

# Run notification daemon
calcurse --daemon

# Check status of running instances
calcurse --status

# Use custom data directory
calcurse -D ~/.calcurse_backup
```

## Important Notes

- Interactive help available by pressing `?` from within calcurse
- Use `--read-only` mode to view data without making changes
- Filter and format options affect behavior of `-Q`, `-G`, `-P`, and `-x` commands
- The garbage collector (`-g`) optimizes data file storage
- Notification daemon runs in background and can be checked with `--status`
- Submit bug reports to `bugs@calcurse.org`
