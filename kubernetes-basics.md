# Kubernetes Basics for Beginners

Kubernetes (K8s) runs and heals containerised apps for you. If a container crashes, Kubernetes can restart it and keep the number of copies you asked for.

## The three ideas to remember

- **Pod** — the smallest unit; one or more containers running together.
- **Deployment** — says which image to run and how many copies (replicas).
- **Service** — a stable address so users and other apps can reach the pods.

## Practical commands

```bash
kubectl get pods            # list pods in the current namespace
kubectl get deployments     # list deployments
kubectl get services        # list services
kubectl describe pod <pod>  # why is this pod unhealthy?
kubectl logs <pod>          # read the app logs
kubectl apply -f app.yaml   # create/update from a YAML file
kubectl delete -f app.yaml  # remove what that file created
```

## A tiny deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels: { app: web }
  template:
    metadata:
      labels: { app: web }
    spec:
      containers:
        - name: web
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Save it as `app.yaml`, run `kubectl apply -f app.yaml`, then check with `kubectl get pods`.

## Stay safe while learning

- Practice on a local cluster (kind, minikube, or Docker Desktop), not production.
- Never commit secrets (passwords, tokens) into YAML files in Git.
- Give apps only the permissions they need; avoid running as root where you can.

Watch the 60-second version: https://www.youtube.com/shorts/MhovMTmu4F8

— CyberShield: defence and learning only.
