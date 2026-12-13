# Homework 10 - Kubernetes and Model Serving

In this homework I deployed the lead-scoring API from Homework 5 to a local Kubernetes cluster made with kind, loaded the image into the cluster, exposed it with a service and checked the autoscaler config.

## Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Local container schema (conversion_probability) | 0.770 |
| 2 | Environment check | kind version 0.33.0<br>kubectl Client Version v1.36.1<br>Kustomize Version v5.8.1 |
| 3 | Smallest deployable unit in Kubernetes | Pod |
| 4 | TYPE of the `kubernetes` service | ClusterIP |
| 5 | Command to load the local image | kind load docker-image |
| 6 | Container port | 9696 |
| 7 | Selector value | app: subscription |
| 8 | maxReplicas in hpa.yaml | 3 |

## Steps

### 1. Build and run the image locally (Q1)

```
cd cohorts/2026/homework/05-deployment
docker build -t zoomcamp-model:2026-hw10 .
docker run --rm -p 9696:9696 zoomcamp-model:2026-hw10
```

In another terminal:

```
uv run python q6_test.py
```

Output was `{'conversion_probability': 0.769799, 'conversion': True}`, which is 0.770 rounded. Then I stopped the container with Ctrl+C.

![local container](screenshots/01-local-container.png)

### 2. Install kind and kubectl (Q2)

I installed both with winget:

```
winget install Kubernetes.kind
winget install Kubernetes.kubectl
```

Versions:

```
kind --version            -> kind version 0.33.0
kubectl version --client  -> Client Version: v1.36.1 , Kustomize Version: v5.8.1
```

![versions](screenshots/02-versions.png)

### 3. Create the cluster (Q3, Q4)

```
cd ../10-kubernetes
kind create cluster --name mlzoomcamp-2026
kubectl cluster-info --context kind-mlzoomcamp-2026
kubectl get services --context kind-mlzoomcamp-2026
```

The only service is `kubernetes` and its TYPE is ClusterIP. The smallest deployable unit is a Pod.

![cluster and services](screenshots/03-cluster-services.png)

### 4. Load the image into the cluster (Q5)

kind nodes can't see images from the host Docker, so the image has to be loaded:

```
kind load docker-image zoomcamp-model:2026-hw10 --name mlzoomcamp-2026
```

I checked that it is on the node with:

```
docker exec mlzoomcamp-2026-control-plane crictl images
```

![load image](screenshots/04-load-image.png)

### 5. Deploy the API (Q6)

```
kubectl apply -f deployment.yaml --context kind-mlzoomcamp-2026
kubectl rollout status deployment/subscription --context kind-mlzoomcamp-2026
kubectl get pods --context kind-mlzoomcamp-2026
```

The pod reached Running with READY 1/1. In deployment.yaml the containerPort is 9696.

![pods running](screenshots/05-pods-running.png)

### 6. Expose the deployment (Q7)

```
kubectl apply -f service.yaml --context kind-mlzoomcamp-2026
kubectl get service subscription --context kind-mlzoomcamp-2026
```

The service is ClusterIP on port 80 and its selector in service.yaml is `app: subscription`.

Then I used port forwarding and ran the same client:

```
kubectl port-forward service/subscription 9696:80 --context kind-mlzoomcamp-2026
uv run python q6_test.py
```

The result was 0.769799 again, same as the local container.

![service test](screenshots/06-service-test.png)

### 7. Autoscaling (Q8)

```
kubectl apply -f hpa.yaml --context kind-mlzoomcamp-2026
kubectl get hpa subscription-hpa --context kind-mlzoomcamp-2026
```

hpa.yaml has minReplicas 1 and maxReplicas 3. The CPU target shows `<unknown>/20%` because I did not install metrics-server, which is expected for this homework.

![hpa](screenshots/07-hpa.png)

### 8. Clean up

```
kind delete cluster --name mlzoomcamp-2026
```


