# lazydocker - Simple Docker TUI

**Overview**: A simple terminal user interface for Docker and Docker Compose that provides an intuitive, interactive way to manage containers, images, networks, and volumes without remembering complex CLI commands.

## Common Use Cases

- View and manage Docker containers in real-time with an interactive interface
- Monitor container logs, stats, and resource usage
- Execute commands inside running containers
- Manage Docker images, networks, and volumes through an intuitive UI
- Handle Docker Compose services and orchestration visually

## Essential Commands

| Command | Purpose |
|---------|---------|
| `lazydocker` | Launch the interactive Docker management TUI |
| `lazydocker --help` | Display help and available options |
| `lazydocker --version` | Show installed version |
| `lazydocker --logs` | Open with logs tab in focus |
| `lazydocker --docker-flags="--host=..."` | Pass custom flags to Docker CLI |

## Practical Examples

**Start lazydocker with default settings:**
```bash
lazydocker
```

**View version and exit:**
```bash
lazydocker --version
```

**Launch with specific Docker host:**
```bash
lazydocker --docker-flags="--host=unix:///var/run/docker.sock"
```

**Pass environment variables:**
```bash
DOCKER_HOST=unix:///var/run/docker.sock lazydocker
```

## Key Navigation & Shortcuts

- `Tab` - Switch between panels (containers, images, networks, volumes)
- `l` - View container logs
- `e` - Execute shell in container
- `d` - Delete selected item
- `r` - Restart container
- `s` - Stop/Start container
- `Enter` - Inspect selected item
- `Esc` - Exit/Back to menu
- `?` - Show help

## Important Notes

- lazydocker requires Docker to be installed and running on your system
- The tool provides a visual interface for Docker operations; no complex flag memorization needed
- All standard Docker operations are accessible through interactive menus
- Works with both Docker daemon and Docker Compose projects
- Environment variables for Docker configuration (like `DOCKER_HOST`) are respected
- Interactive UI significantly reduces the risk of accidental destructive operations compared to CLI commands

