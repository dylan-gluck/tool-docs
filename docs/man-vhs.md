# vhs

Create terminal screen recordings and convert them to animated GIFs or MP4 videos.

## Common Use Cases

- Record terminal sessions and convert them to shareable GIFs or videos
- Create reproducible terminal demos from tape files describing actions
- Generate animated documentation of CLI tool usage
- Share command-line workflows as visual media

## Essential Flags

- `<file>` - Run a tape file and generate its outputs
- `-o, --output strings` - Specify output file name(s) for the video
- `-p, --publish` - Publish your GIF to vhs.charm.sh and get a shareable URL
- `-q, --quiet` - Suppress log messages (URL still logged if publishing)
- `-v, --version` - Display version information

## Subcommands

- `new <name>` - Create a new tape file with example contents and documentation
- `record` - Create a new tape file by recording your actions interactively
- `publish` - Publish a GIF to vhs.charm.sh and get a shareable URL
- `validate <glob>` - Validate tape files without running them
- `themes` - List all available themes for rendering
- `serve` - Start the VHS SSH server

## Practical Examples

```bash
# Run a tape file and generate output
vhs demo.tape -o demo.gif

# Record a new tape file interactively
vhs record

# Create a new tape file with example template
vhs new my-demo

# Run a tape file and publish to vhs.charm.sh
vhs demo.tape -p

# Generate multiple output formats from one tape
vhs demo.tape -o demo.gif -o demo.mp4

# Record using a specific shell
vhs record -s bash

# Validate tape files before running them
vhs validate "*.tape"
```

## Important Notes

- Tape files describe terminal actions in a declarative format
- When using `-p, --publish`, the shareable URL is logged even with `-q, --quiet` flag
- The default shell for recording is `zsh` but can be changed with `-s, --shell`
- Use `vhs [command] --help` for detailed help on specific subcommands
