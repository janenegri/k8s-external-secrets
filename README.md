# k8s-external-secrets

This repository contains example manifests for using External Secrets (External Secrets Operator) with a Kubernetes cluster.

Files in this repo:

- `1-secret.yaml` - Kubernetes Secret for AWS credentials
- `2-secret-store.yaml` - SecretStore / ClusterSecretStore configuration
- `3-external-secret.yaml` - ExternalSecret CR to sync secrets into Kubernetes

Prerequisites

- `kubectl` configured to talk to your cluster
- `helm` (optional, recommended for installing the operator)

Install External Secrets Operator (recommended via Helm)

1. Add the chart repo and install the operator:

```bash
helm repo add external-secrets https://charts.external-secrets.io
helm repo update
helm install external-secrets external-secrets/external-secrets \
   -n external-secrets --create-namespace
```

2. Verify the operator is running:

```bash
kubectl get pods -n external-secrets
```


Using the example manifests in this repo

1. Edit `1-secret-store.yaml` to configure your secret provider credentials (e.g., AWS, GCP, Vault).

1. `2-secret-store.yaml` to configure your secret provider credentials (e.g., AWS, GCP, Vault).

2. Apply the manifests in order:

```bash
kubectl apply -f 1-secret.yaml
kubectl apply -f 2-secret-store.yaml
kubectl apply -f 3-external-secret.yaml
```

3. Check ExternalSecret status and resulting Kubernetes Secret:

```bash
kubectl get externalsecrets --all-namespaces
kubectl describe externalsecret <your-external-secret-name> -n <namespace>
kubectl get secret <target-secret-name> -n <namespace>
```

Common edits

- In `3-external-secret.yaml` set `spec.refreshInterval`, `spec.target.name` and the keys you want to sync.

Troubleshooting

- Check operator logs:

```bash
kubectl logs -l app.kubernetes.io/name=external-secrets -n external-secrets --tail=200
```

- Common issues:
   - SecretStore misconfiguration (wrong credentials or permissions)
   - RBAC in cluster prevents access to stored secrets
   - External provider API errors (inspect `ExternalSecret` events)

