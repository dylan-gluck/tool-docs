# kubectl - Kubernetes Cluster Manager

**kubectl** controls the Kubernetes cluster manager, providing command-line access to manage containerized applications and infrastructure across Kubernetes clusters.

## Common Use Cases

- Manage deployments, pods, and services in your cluster
- Query cluster resources and their status
- Execute commands in running containers
- Configure and modify cluster resources
- Monitor logs and events across your infrastructure
- Scale applications and manage replica sets

## Essential Flags

| Flag | Description |
|------|-------------|
| `-n, --namespace=""` | Scope the operation to a specific Kubernetes namespace |
| `--context=""` | Specify the kubeconfig context to use for the operation |
| `--cluster=""` | Set which kubeconfig cluster to use |
| `--user=""` | Specify the kubeconfig user to use |
| `--kubeconfig=""` | Path to the kubeconfig file for CLI requests |
| `--server=""` | Address and port of the Kubernetes API server |
| `--token=""` | Bearer token for authentication to the API server |
| `--as=""` | Impersonate a user or service account for the operation |
| `--insecure-skip-tls-verify=false` | Skip server certificate verification (insecure) |
| `--request-timeout="0"` | Timeout duration for server requests (e.g., 1s, 2m, 3h) |

## Practical Examples

```bash
# Get pods in the current namespace
kubectl get pods

# Get pods from a specific namespace
kubectl get pods -n kube-system

# Describe a specific pod
kubectl describe pod my-pod

# Execute a command in a running container
kubectl exec -it my-pod -- /bin/bash

# View logs from a pod
kubectl logs my-pod

# Apply a configuration file
kubectl apply -f deployment.yaml

# Create a resource from a file
kubectl create -f service.yaml

# Delete a resource
kubectl delete pod my-pod
```

## Important Notes

- **Authentication**: Use `--kubeconfig` to specify a kubeconfig file, or set the KUBECONFIG environment variable
- **Namespace scope**: Operations default to the current namespace; use `-n` to target different namespaces
- **Context switching**: Use `--context` to switch between different cluster contexts defined in kubeconfig
- **Insecure connections**: Avoid `--insecure-skip-tls-verify` in production; use only for testing
- **Impersonation**: The `--as` flag allows impersonating different users/service accounts for testing RBAC policies
- **Additional subcommands**: Refer to kubectl-specific manuals for detailed information about operations like apply, get, delete, create, and exec

For comprehensive documentation, visit: https://kubernetes.io/docs/reference/kubectl/
