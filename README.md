# kubect-nginx
kubectl
cd ~/k8s-practice
cat > README.md <<'EOF'
# Kubernetes Practice with kind

A local Kubernetes cluster running on Windows with WSL (Ubuntu), used to learn pods and YAML manifests.

## Stack

- Windows + WSL 2 (Ubuntu)
- Docker Engine (installed inside Ubuntu)
- kind v0.27.0 (Kubernetes in Docker)
- kubectl v1.32.0
- Kubernetes node image kindest/node:v1.32.2

## What is in this repo

| File | Purpose |
|---|---|
| first-pod.yaml | A pod with two containers |
| README.md | These notes |

## Setup summary

    sudo service docker start
    kind create cluster --name dev
    kubectl get nodes

The node `dev-control-plane` should show `Ready`.

## Run the example

    kubectl apply -f first-pod.yaml
    kubectl get pods
    kubectl port-forward pod/first-pod 8080:80

Open http://localhost:8080 to see the nginx welcome page.

## Useful commands

| Task | Command |
|---|---|
| List pods | kubectl get pods |
| Pod details and events | kubectl describe pod first-pod |
| Container logs | kubectl logs first-pod -c app-container |
| Shell into a container | kubectl exec -it first-pod -c second-container -- sh |
| Delete the pod | kubectl delete pod first-pod |
| Delete the cluster | kind delete cluster --name dev |

## What I learned

- A pod holds one or more containers that share one network.
- A manifest is a YAML file that describes the pod. `kubectl apply -f` creates it.
- A pod's containers cannot be edited in place. Delete the pod, then apply again.
- Two containers in one pod cannot listen on the same port.
- Always use a fixed image tag such as `nginx:1.27`. The tag `latest` forces a fresh download.
- Debug in this order: `get pods`, `describe pod`, `logs`.

## Loading images into the cluster

On a slow network the cluster cannot download images, so load them from the host:

    docker pull nginx:1.27
    docker save --platform linux/amd64 nginx:1.27 -o nginx.tar
    kind load image-archive nginx.tar --name dev

## Troubleshooting

| Problem | Fix |
|---|---|
| Cannot connect to Docker | sudo service docker start |
| Could not resolve host | echo "nameserver 1.1.1.1" \| sudo tee /etc/resolv.conf |
| ErrImagePull | Load the image into the cluster and use a fixed tag |
| Connection refused from kubectl | docker start dev-control-plane |
| Pod updates may not change fields | Delete the pod and apply again |

## Next steps

- Deployments and scaling
- Services
- ConfigMaps and Secrets
EOF
- Created namespace: devs
- Deployed ngix with 4 replicas using app-deployment.yml
-Tested self-healing by deleting a pod
cat >> README.md << 'EOF'
- Created namespace: devs
- Deployed ngix with 4 replicas using app-deployment.yml
-Tested self-healing by deleting a pod
kubectl apply -f app-deployment.yml
kebectl get pods -n devs
