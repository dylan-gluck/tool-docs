# k9s - Kubernetes CLI Manager

**A terminal UI for managing Kubernetes clusters interactively**

k9s is a powerful command-line interface that provides a user-friendly, real-time monitoring and management interface for Kubernetes clusters. It displays cluster resources in an organized grid format with keyboard shortcuts for navigation and common operations.

## Common Use Cases

- Monitor pods, nodes, and services in real-time
- View logs and events from containers without kubectl
- Execute commands in running pods directly
- Inspect cluster resources and their relationships
- Scale deployments and manage replicas
- Switch between namespaces and contexts quickly
- Troubleshoot issues with live resource metrics

## Essential Commands

- `k9s` - Launch k9s in the default namespace of the current kubeconfig context
- `k9s -A` - View all resources across all namespaces
- `k9s -n [namespace]` - Start in a specific namespace
- `k9s -c [context]` - Use a specific kubeconfig context
- `k9s --headless` - Run in headless mode (useful for CI/CD)
- `k9s -f [config-file]` - Use an alternate kubeconfig file

## Key Keyboard Shortcuts

- `:` - Enter command mode to filter/search resources
- `p` - Display pods
- `n` - Display nodes
- `s` - Display services
- `d` - Display deployments
- `l` - Show logs for selected pod
- `e` - Execute shell in selected pod
- `/` - Search/filter resources
- `q` - Quit k9s

## Practical Examples

**Monitor pods in the default namespace:**
```bash
k9s
```

**View all resources across all namespaces:**
```bash
k9s -A
```

**Start in a specific namespace:**
```bash
k9s -n kube-system
```

**Use a different kubeconfig context:**
```bash
k9s -c minikube
```

## Important Notes

- k9s requires kubectl and a valid kubeconfig to be configured
- The tool respects your current kubeconfig context if no `-c` flag is specified
- Resource updates happen in real-time with automatic refresh
- Press `?` inside k9s to view the help menu with all available shortcuts
- Changes made in k9s (like deleting pods) are permanent - use with caution
