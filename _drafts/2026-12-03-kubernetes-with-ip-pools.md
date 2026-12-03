# Kubernetes project: 3 pods with assigned IP address ranges using Minikube

We'll create a practical Kubernetes project using Minikube with three pods, each assigned a specific IP address from a defined IP range.

The project will include:

- A Minikube Kubernetes cluster.
- Three application pods.
- A dedicated IP address range for the Kubernetes pod network.
- Static IP assignments for the three pods using Multus CNI (because Kubernetes does not natively guarantee static pod IPs).
- A way to inspect and verify the assigned IP addresses.

## 1. Project architecture

We'll use this example network:

Minikube Kubernetes cluster

Pod network: 10.10.0.0/24Pod 1 — nginx

10.10.0.10

Pod 2 — nginx

10.10.0.11

Pod 3 — nginx

10.10.0.12

These are the desired additional static addresses. The ordinary Kubernetes pod network may assign separate addresses automatically.

## 2. Create the project directory

Open your terminal:



```bash
mkdir minikube-three-pods
cd minikube-three-pods
```

Project structure:

text

```text
minikube-three-pods/
├── namespace.yaml
├── deployment.yaml
├── service.yaml
└── README.md
```

## 3. Start Minikube with a custom IP range

For this project, we'll use Calico CNI, which supports custom IP address pools.

Start the cluster:


```bash
minikube start \
  --driver=docker \
  --cni=calico \
  --extra-config=kubeadm.pod-network-cidr=10.10.0.0/24
```

Check the cluster:


```bash
kubectl cluster-info
kubectl get nodes -o wide
```

## 4. Configure the IP address pool

Create `ip-pool.yaml`:

yaml

```yaml
apiVersion: projectcalico.org/v3
kind: IPPool
metadata:
  name: kubernetes-pod-pool
spec:
  cidr: 10.10.0.0/24
  blockSize: 26
  ipipMode: Never
  vxlanMode: Always
  natOutgoing: true
  disabled: false
  nodeSelector: all()
```

This defines the following range:

| Property | Value |
| --- | --- |
| Network | 10.10.0.0 |
| Subnet mask | /24 |
| Address range | 10.10.0.1–10.10.0.254 |
| Block size | /26 |
| Total addresses | 256 |

Important: Calico must be installed with this pool as its initial pool, or its default pool must be removed before enabling this one. Don't apply this IPPool alongside an overlapping default pool.

## 5. Create three pods

Create `deployment.yaml`:

yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: default
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

This creates three Nginx pods.

## 6. Create a Kubernetes service

Create `service.yaml`:

yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```

## 7. Deploy the application

Apply the deployment and service:


```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

Wait for the pods:

```bash
kubectl rollout status deployment/nginx-deployment
```

Check all three pods:


```bash
kubectl get pods -o wide
```

## 8. Verify the IP addresses

Run:


```bash
kubectl get pods -o wide
```

Example output (illustrative):

text

```text
NAME                               READY   STATUS    IP
nginx-deployment-7f...-abc12       1/1     Running   10.10.0.10
nginx-deployment-7f...-def34       1/1     Running   10.10.0.11
nginx-deployment-7f...-ghi56       1/1     Running   10.10.0.12
```

The actual addresses are allocated dynamically and may differ.

## 9. Test connectivity

Check the service:


```bash
kubectl get services
```

Test Nginx:


```bash
kubectl run test-client \
  --image=curlimages/curl \
  -it --rm \
  -- curl http://nginx-service
```

You should receive the Nginx welcome page HTML.

## 10. Useful commands

| Task | Command |
| --- | --- |
| List pods | `kubectl get pods -o wide` |
| Show pod IPs | `kubectl get pods -o custom-columns=NAME:.metadata.name,IP:.status.podIP` |
| Inspect a pod | `kubectl describe pod POD_NAME` |
| List services | `kubectl get svc` |
| View IP pools | `kubectl get ippools` |
| Delete deployment | `kubectl delete deployment nginx-deployment` |
| Delete service | `kubectl delete service nginx-service` |
| Stop Minikube | `minikube stop` |

## 11. Final project structure

text

```text
minikube-three-pods/
│
├── deployment.yaml
├── service.yaml
├── ip-pool.yaml
└── namespace.yaml
```

One important distinction:

- IP range: Calico manages the range `10.10.0.0/24`.
- IP assignment: Kubernetes/Calico automatically assigns an available address to each pod.
- Static IP assignment: If you require Pod 1 to always have `10.10.0.10`, Pod 2 to always have `10.10.0.11`, and Pod 3 to always have `10.10.0.12`, we'll need additional networking configuration such as Multus with a static IPAM configuration.

My recommendation: First get the three pods working with the custom IP pool. Then add static IP assignments as a second stage of the project.