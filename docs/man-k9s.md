# k9s

A CLI to view and manage your Kubernetes clusters with an interactive terminal UI.

## Common Use Cases

- Browse and inspect Kubernetes resources (pods, deployments, services, etc.)
- Monitor cluster health and resource usage in real-time
- Execute commands against pods without kubectl
- Access logs, port-forward, and troubleshoot cluster issues
- Manage multiple clusters and namespaces efficiently

## Essential Flags

- `-A, --all-namespaces` - Launch k9s showing all namespaces
- `-n, --namespace <name>` - Scope operations to a specific namespace
- `-c, --command <resource>` - Load a specific resource type on startup (e.g., `pods`, `nodes`)
- `--context <context>` - Use a specific kubeconfig context
- `--kubeconfig <path>` - Path to kubeconfig file to use
- `-r, --refresh <seconds>` - Set default refresh rate in seconds (default: 2)
- `-l, --logLevel <level>` - Set log level: error, warn, info, debug (default: info)
- `--readonly` - Run in read-only mode (disables write operations)
- `--write` - Enable write mode, overriding config settings
- `--headless` - Run without the header UI
- `--crumbsless` - Hide breadcrumb navigation
- `--logoless` - Hide the k9s logo

## Practical Examples

```bash
# Launch k9s with default context
k9s

# View all namespaces
k9s --all-namespaces

# Launch into a specific namespace
k9s --namespace kube-system

# Load pods view on startup
k9s --command pods

# Use alternate kubeconfig and context
k9s --kubeconfig ~/.kube/custom --context production

# Set faster refresh rate and debug logging
k9s --refresh 1 --logLevel debug

# Run in read-only mode for safe browsing
k9s --readonly
```

## Important Notes

- k9s is interactive - use arrow keys to navigate and view resource details
- Press `?` in the UI to see available keyboard shortcuts
- The default refresh rate is 2 seconds; adjust with `--refresh` for slower/faster updates
- Read-only mode is useful for restricted environments or safe exploration
- kubeconfig authentication flags (--token, --certificate-authority, etc.) are available for custom clusters
