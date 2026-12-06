You can implement GitOps locally for your `visitor-counter` application using Git + Kubernetes + Argo CD + Helm.

The idea is that Git becomes the single source of truth for your Kubernetes deployment. Whenever you change your Kubernetes manifests or Helm values and push the changes to your local Git repository, Argo CD detects the changes and synchronizes your Kubernetes cluster automatically.

You don't need GitHub or GitLab. Everything can run locally.

# 1. Understand the architecture

I recommend using the following architecture:

![Architecture]("C:\Users\user\Downloads\Screenshot 2026-12-05 115853.png")

The tools:

| Tool | Purpose |
| --- | --- |
| Git | Version control |
| Local bare Git repository | Git remote |
| Docker | Build application image |
| Kubernetes | Run application |
| Helm | Package Kubernetes resources |
| Argo CD | GitOps automation |
| Minikube or kind | Local Kubernetes cluster |

# 2. Prepare your local Git repository

First, navigate to your project:

```bash
cd visitor-counter
```

Initialize Git:

```bash
git init
```

Create a `.gitignore`:

```gitignore
__pycache__/
*.pyc
.pytest_cache/
.venv/
venv/
.env
.DS_Store
```

Commit your project:

```bash
git add .
git commit -m "Initial visitor-counter application"
```

## Create a local Git remote

You can create a bare Git repository on your machine.

For example:

```bash
mkdir -p ~/git-repos

git init --bare ~/git-repos/visitor-counter.git
```

Connect your project to it:

```bash
git remote add origin ~/git-repos/visitor-counter.git
```

Push your code:

```bash
git branch -M main
git push -u origin main
```

Now you have a local Git remote without GitHub or GitLab.

# 3. Prepare your Kubernetes environment

You need a local Kubernetes cluster.

I recommend Minikube or kind.

For Minikube:

```bash
minikube start
```

Check your cluster:

```bash
kubectl get nodes
```

Create a namespace for your application:

```bash
kubectl create namespace visitor-counter
```

# 4. Install Argo CD

Argo CD is the component that implements GitOps reconciliation.

Create its namespace:

```bash
kubectl create namespace argocd
```

Install Argo CD:

```bash
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait for the components:

```bash
kubectl get pods -n argocd
```

Access the Argo CD dashboard:

```bash
kubectl port-forward svc/argocd-server \
  -n argocd 8080:443
```

Open:

`https://localhost:8080`

Get the initial password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
```

Username:

```text
admin
```

# 5. Configure Argo CD to use your local Git repository

There is one important detail here.

Your local bare Git repository is not automatically accessible to Argo CD.

Argo CD runs inside Kubernetes, so it cannot necessarily access:

```text
/home/your-user/git-repos/visitor-counter.git
```

There are two ways to solve this.

- **Option A**: Expose your local Git repository over HTTP or SSH.

You can run a lightweight local Git server, such as Gitea.

- **Option B**: Use a Git repository hosted on your local network.

For a proper local GitOps lab, let us go for Gitea.

## Install Gitea locally

You can run Gitea using Docker Compose.

Create a separate directory:

```bash
mkdir ~/gitea
cd ~/gitea
```

Create `docker-compose.yaml`:

```yaml
services:
  gitea:
    image: gitea/gitea:latest
    container_name: gitea
    restart: always
    ports:
      - "3000:3000"
      - "2222:22"
    volumes:
      - ./data:/data
```

Start it:

```bash
docker compose up -d
```

Open:

```text
http://localhost:3000
```

Complete the initial installation and create a repository named:

```text
visitor-counter
```

Add it as a Git remote in your project:

```bash
git remote add gitea http://localhost:3000/YOUR_USERNAME/visitor-counter.git

git push -u gitea main
```

**Important**: If Argo CD runs inside Kubernetes, `localhost:3000` refers to the Argo CD container, not your host machine. Configure Gitea with an address reachable from the Kubernetes cluster. For example, with kind, you can configure host networking or use an appropriate container-network address.

# 6. Connect Argo CD to your Helm chart

You already have a Helm chart:

```text
visitor-counter/
└── helm/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── app-deployment.yaml
        ├── app-service.yaml
        └── redis.yaml
```

That's great because Argo CD supports Helm natively.

Create a new directory in your project:

```text
visitor-counter/
├── Dockerfile
├── app/
├── helm/
├── k8s/
├── argocd/
│   └── visitor-counter-app.yaml
├── requirements.txt
└── tests/
```

Create `argocd/visitor-counter-app.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: visitor-counter
  namespace: argocd
spec:
  project: default

  source:
    repoURL: http://YOUR_GITEA_ADDRESS:3000/YOUR_USERNAME/visitor-counter.git
    targetRevision: main
    path: helm

  destination:
    server: https://kubernetes.default.svc
    namespace: visitor-counter

  syncPolicy:
    automated:
      prune: true
      selfHeal: true

    syncOptions:
      - CreateNamespace=true
```

Replace the repository URL with the address reachable from Argo CD.

Apply the configuration:

```bash
kubectl apply -f argocd/visitor-counter-app.yaml
```

Check the application:

```bash
kubectl get applications -n argocd
```

You should see your `visitor-counter` application.

# 7. Test your GitOps workflow

Now let's test whether everything works.

Suppose you want to change the number of application replicas.

Open:

```text
helm/values.yaml
```

Change the replica count:

```yaml
replicaCount: 3
```

Make sure your `app-deployment.yaml` template actually uses this value:

```yaml
spec:
  replicas: {{ .Values.replicaCount }}
```

Commit and push:

```bash
git add .
git commit -m "Increase visitor-counter replicas"
git push gitea main
```

Argo CD detects the change and updates Kubernetes.

Check:

```bash
kubectl get pods -n visitor-counter
```

You should see three application replicas, assuming the rest of your chart and cluster configuration support them.

# 8. Your final project structure

I would organize your project like this:

```text
visitor-counter/
│
├── app/
│   ├── __init__.py
│   └── main.py
│
├── tests/
│   └── test_app.py
│
├── helm/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── app-deployment.yaml
│       ├── app-service.yaml
│       └── redis.yaml
│
├── argocd/
│   └── visitor-counter-app.yaml
│
├── Dockerfile
├── requirements.txt
└── .gitignore
```

I would eventually remove the duplicate `k8s/` manifests if Helm becomes your single source of truth for Kubernetes deployment.

# 9. Important: Understand the complete GitOps lifecycle

There is one more important concept.

GitOps does not automatically build Docker images when you push application source code.

You need to distinguish between two workflows:

Application delivery

1. Change Python application code
2. Run tests
3. Build Docker image
4. Push image to a container registry
5. Update image tag in Helm values
6. Commit and push Helm changes to Git

GitOps deployment

1. Argo CD detects Git changes
2. Argo CD renders Helm templates
3. Argo CD synchronizes Kubernetes resources
4. Kubernetes starts the new application version

For example, your Helm values could contain:

```yaml
image:
  repository: visitor-counter
  tag: "1.0.0"
  pullPolicy: IfNotPresent
```

For a completely local setup, you can build the image directly into your Minikube Docker environment:

```bash
eval $(minikube docker-env)

docker build -t visitor-counter:1.0.0 .
```

This avoids needing an external container registry during development.

# 10. My recommendation for your project

I would build this as a small but complete DevOps/GitOps lab:

| Component | Recommended choice |
| --- | --- |
| Git repository | Gitea |
| Kubernetes | Minikube |
| Container runtime | Docker |
| Packaging | Helm |
| GitOps | Argo CD |
| Container registry | Local registry |
| CI/CD | Jenkins or GitHub Actions (optional) |
| Monitoring | Prometheus + Grafana (later) |

The most important distinction: Git is where you declare the desired state, and Argo CD continuously makes Kubernetes match that state.

You don't need Jenkins to implement GitOps. You can add CI later for testing and building images.

## One question before going further

Which local Kubernetes environment are you currently using?

1. Kubernetes environment

minikube Minikube

kind

k3d

Docker Desktop Kubernetes

I haven't installed Kubernetes yet

2. Git setup

local Git installed locally, no Git server

Gitea

Self-hosted GitLab

GitHub

 Continue with implementation

I can then walk you through a working implementation, including the Git server connectivity, Argo CD configuration, Helm chart, and automatic deployment of your visitor-counter application.