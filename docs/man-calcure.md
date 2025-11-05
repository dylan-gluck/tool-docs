# calcure - Terminal Calendar and Scheduling Tool

A lightweight terminal-based calendar application with scheduling capabilities, designed for quick date navigation and event management directly from the command line.

## Common Use Cases

- View current month calendar in the terminal
- Navigate between months and years quickly
- Display specific dates or date ranges
- Manage lightweight event scheduling
- Check upcoming events and deadlines
- Integration with system calendar or task workflows

## Essential Flags

- `--help, -h` - Display help information and available commands
- `--version, -v` - Show version information
- `--month, -m` - Display specific month (1-12)
- `--year, -y` - Display specific year (YYYY format)
- `--today` - Highlight and display today's date
- `--next` - Navigate to the next month
- `--prev` - Navigate to the previous month
- `--event` - Add or view events for specific dates
- `--color, -c` - Enable or customize color output
- `--format` - Customize date/calendar display format

## Practical Examples

**View current month calendar**
```bash
calcure
```

**Display specific month and year**
```bash
calcure -m 12 -y 2024
```

**Navigate to next month**
```bash
calcure --next
```

**View calendar with today highlighted**
```bash
calcure --today
```

**Navigate between months interactively**
```bash
calcure
# Use arrow keys to navigate months
```

**Check specific date information**
```bash
calcure -m 3 -y 2025
```

## Important Notes

- calcure works best in terminals with UTF-8 support for proper character rendering
- Some features may require specific terminal capabilities for color and formatting
- Navigation using keyboard arrows may depend on terminal emulator support
- Default view shows current month if no arguments provided
- Use `--help` flag for complete list of options and keyboard shortcuts
- The tool integrates well with shell scripting for automated date calculations

