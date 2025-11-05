# vhs - Generate Terminal Session Recordings and GIFs

**Description**: VHS is a tool for creating terminal session recordings, animated GIFs, and MP4 videos from declarative script files. It automates the process of recording terminal output with realistic typing speeds and pauses.

## Common Use Cases

- Create animated GIFs demonstrating CLI tool usage
- Generate terminal session recordings for documentation
- Produce tutorial videos with realistic typing and execution
- Automate screen recording with precise control over timing and output
- Create marketing materials showcasing command-line workflows

## Essential Flags

- `--output` / `-o` - Specify output file path (supports .gif, .mp4, .webm, .mov)
- `--fps` - Set frames per second for output video (default: 24)
- `--height` - Set terminal height in lines (default: 40)
- `--width` - Set terminal width in characters (default: 120)
- `--rate` / `-r` - Playback speed multiplier (default: 1.0)
- `--format` - Output format (gif, mp4, webm, mov)
- `--no-loop` - Disable looping for GIF output
- `--cursor` - Show cursor during recording (true/false)

## Practical Examples

**Create a basic GIF recording**:
```bash
vhs < script.tape
```

**Generate an MP4 video with custom dimensions**:
```bash
vhs --output demo.mp4 --width 100 --height 30 < script.tape
```

**Speed up playback to 2x**:
```bash
vhs --rate 2.0 --output fast-demo.gif < script.tape
```

**Create a non-looping GIF**:
```bash
vhs --output once.gif --no-loop < script.tape
```

**Record with specific frame rate for smoother output**:
```bash
vhs --fps 30 --output smooth.mp4 < script.tape
```

## Important Notes

- VHS uses a declarative `.tape` file format to define recordings with commands, typing, and delays
- Output filename extension determines format automatically (.gif, .mp4, .webm, .mov)
- Default output is `out.gif` in current directory
- Requires a `.tape` file input containing recording instructions
- Common `.tape` directives: `Output`, `Type`, `Sleep`, `Run`, `Ctrl+C`
- Realistic typing simulation includes natural delays between keystrokes
- GIFs are ideal for documentation; MP4s offer better compression for videos
