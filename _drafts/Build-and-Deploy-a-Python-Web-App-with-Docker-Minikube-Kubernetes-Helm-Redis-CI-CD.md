---
layout: single
title:  "DevOps in Action: A Guide to Building and Deploying a Web App with Python, Docker, Kubernetes, Helm, Redis and CI/CD"
header:
  teaser: "unsplash-gallery-image-2-th.jpg"
categories: 
  - DevOps
  - GitOps
  - CI/CD
  - Kubernetes
tags:
  - DevOps
  - GitOps
  - Python
  - Docker
  - Kubernetes
  - Helm
  - Redis
  - CI/CD
  - GitHub Actions
---

# 1. What you will build
In this tutorial, you will create a small containerized Python web application that communicates with Redis, deploy it to a local Kubernetes cluster using Minikube, package the deployment using Helm, and automate testing and deployment using CI/CD.

The tutorial is structured as a learning journey. Each stage introduces a concept, explains why it is needed, and then applies it to the project.

**The final architecture**

You will build a simple Python Visitor Counter application.

Whenever someone visits the web application:

- A browser sends an HTTP request to the Python application.
- The Python application receives the request.
- The application connects to Redis.
- Redis increments a visitor counter.
- The Python application returns the current visitor count.
- Kubernetes ensures that the application and Redis are running.
- Helm manages the Kubernetes deployment configuration.
- GitHub Actions runs tests and builds the application image whenever code is pushed.
- The CI/CD pipeline deploys updated versions to Minikube.

**Technology stack**

| Technology | Purpose in this tutorial|
|------------|-------------------------|
| Python + Flask | Web application and HTTP API
Docker | Packages the Python application into a container image
Kubernetes + Minikube | Runs and manages containers locally
Helm | Packages and configures Kubernetes resources
Redis | Stores the visitor counter 
GitHub Actions | Automates testing, building and deployment

# 2. Learning objectives
By the end of the tutorial, learners should be able to:

- Explain the difference between containers and virtual machines.
- Understand Docker images and containers.
- Explain Kubernetes clusters, nodes, Pods, Deployments and Services.
- Run a local Kubernetes cluster using Minikube.
- Understand how Python applications communicate with Redis.
- Write Dockerfiles for Python applications.
- Deploy applications using Kubernetes manifests.
- Create and configure Helm charts.
- Understand CI/CD pipelines and GitHub Actions.
- Deploy application updates automatically.
- Troubleshoot common container and Kubernetes problems.

# 3. Tutorial roadmap
The tutorial is divided into ten stages.

Stage 1 – Containerization fundamentals -- Learn containers, Docker, images and networking.

Stage 2 – Kubernetes fundamentals -- Understand clusters, Pods, Deployments, Services and namespaces.

Stage 3 – Redis fundamentals -- Learn key-value storage and how Redis communicates with Python.

Stage 4 – Build the Python application -- Create a Flask application that increments and displays a visitor counter.

Stage 5 – Containerize the application -- Build and test a Docker image.

Stage 6 – Set up Minikube -- Create a local Kubernetes cluster and deploy the application.

Stage 7 – Introduce Helm -- Create a reusable Helm chart for the application and Redis.

Stage 8 – Add CI/CD -- Use GitHub Actions to test, build and deploy application updates.

Stage 9 – Monitoring and troubleshooting -- Inspect Pods, logs, services and application health.

Stage 10 – Hands-on challenges -- Extend the project with additional features and deployment exercises.

---

## Stage 1 – Understand containerization

1.1 What is containerization?

Imagine you develop a Python application on your laptop.

It works perfectly, but when another developer runs it, the application fails because:

- They have a different Python version.
- A required library is missing.
- Their operating system behaves differently.
- Their environment variables are configured differently.

This is commonly described as the "it works on my machine" problem.

Containerization helps solve this problem by packaging an application together with its runtime dependencies and configuration requirements.

A container provides an isolated environment in which an application runs.

1.2 Containers versus virtual machines
Images:
- https://www.cherryservers.com/blog/virtualization-vs-containerization
- https://www.freecodecamp.org/news/a-beginner-friendly-introduction-to-containers-vms-and-docker-79a9e3e119b

Virtual machine -- Each VM runs its own guest operating system on virtualized hardware.

Container -- Containers share the host operating system kernel while isolating application processes.

| Feature | Virtual machine | Container |
|---------|-----------------|-----------|
Operating system | Own guest OS | Shares host kernel
Startup | Generally slower | Generally faster
Resource usage | Usually higher | Usually lower
Portability | High | High
Isolation | Hardware virtualization | OS-level isolation

1.3 Important Docker concepts

Docker is a platform for building and running containers.

You should understand four important concepts:
- Dockerfile: Instructions describing how to build an image.
- Image: A packaged, immutable application template.
- Container: A running instance of an image.
- Registry: A location where container images are stored.

/// Image: https://www.linkedin.com/pulse/4-core-docker-components-every-developer-should-know-manish-sahani-p8s4f

The typical workflow looks like this:
```text
Application source code
        |
        v
    Dockerfile
        |
        v
   Docker Image
        |
        v
   Container
        |
        v
 Running application
 ```

 1.4 Install the required tools

For this tutorial, you need:

| Tool | Purpose|
|------|--------|
Python 3.11+| Develop the application
Docker | Build container images
kubectl | Interact with Kubernetes
Minikube | Run Kubernetes locally
Helm | Manage Kubernetes applications
Git | Version control
GitHub account | Host code and run CI/CD

**Installation**

- [Docker documentation](https://docs.docker.com/get-started)
- [Minikube installation](https://minikube.sigs.k8s.io/docs/start)
- [kubectl installation](https://kubernetes.io/docs/tasks/tools)
- [Helm installation](https://helm.sh/docs/intro/install)

Check your installations:
```bash
python --version
docker --version
kubectl version --client
minikube version
helm version
git --version
```

Stage 1 – Exercises

1. Explain the difference between a Docker image and a container.
2. Why are containers useful for application deployment?
3. What is the role of a Docker registry?
4. Explain why containers generally use fewer resources than virtual machines.

Practical task: Install Docker and run:

```bash
docker run hello-world
```

Observe the output and explain what happened.

---

## Stage 2 – Understand Kubernetes

2.1 What is Kubernetes?
Docker helps you build and run containers. But what happens when your application becomes more complex?

For example:

- You want multiple copies of your application.
- A container crashes and should restart automatically.
- You want your application to be accessible over a network.
- You need to update the application without manually restarting everything.

This is where Kubernetes comes in.

Kubernetes is a container orchestration platform.

It automates deploying, scaling and managing containerized applications.

2.2 What is Minikube?

Minikube creates a local Kubernetes cluster on your computer, making it ideal for learning and experimenting.

Instead of using a cloud Kubernetes service, you can run Kubernetes locally.

Start Minikube:

```bash
minikube start --driver=docker
```

Check its status:

```bash
minikube status
```

Check your cluster:

```bash
kubectl cluster-info
kubectl get nodes
```

2.3 Kubernetes architecture
#TODO
![Architecture](architecture.png)

Kubernetes has two major architectural parts:

1. Control plane -- Responsible for managing the cluster.

Important components include:

- API Server: Receives Kubernetes requests.
- Scheduler: Decides where Pods should run.
- Controller Manager: Ensures the desired state is maintained.
- etcd: Stores Kubernetes cluster state.

2. Worker nodes -- Run your applications.

Important components include:

- Kubelet: Communicates with the control plane.
- Container runtime: Runs containers.
- Networking components: Enable communication between workloads and Services.

In a local Minikube setup, these components are generally hosted within your local cluster environment.

2.4 Important Kubernetes objects
#TODO
diagram https://depicta.ai

|Object | Purpose | Example in our project|
|-------|---------|-----------------------|
Pod | Smallest deployable workload unit | Python application
Deployment | Manages replicated Pods and updates | Flask deployment
Service | Provides stable network access | Redis Service
ConfigMap | Stores non-sensitive configuration | Redis hostname 
Secret | Stores sensitive configuration | Redis password
Namespace | Organizes cluster resources | visitor-app
Ingress | Exposes HTTP services through routing | Optional web entry point

What is a Pod?
A Pod is the smallest deployable unit in Kubernetes.

It contains one or more containers.

For our project, we will initially run:

- One Flask container in an application Pod.
- One Redis container in a Redis Pod.

What is a Deployment?
A Deployment tells Kubernetes how many application replicas should run.

For example:

```yaml
replicas: 2
```
This tells Kubernetes to maintain two application Pods.

If one Pod crashes, Kubernetes attempts to replace it.

What is a Service?
Pods are temporary. Their IP addresses can change.

A Kubernetes Service provides a stable network endpoint for accessing a group of Pods.

For example:

```text
Python application
       |
       v
redis-service:6379
       |
       v
Redis Pod
```

This is important because our Python application should connect to Redis through its Service name rather than a hardcoded Pod IP.

Stage 2 – Exercises
1. What is the difference between a Pod and a Deployment?
2. Why do we need a Kubernetes Service?
3. What happens when a Pod crashes?
4. Why is Minikube useful for learning Kubernetes?

Practical task:

```bash
kubectl create deployment nginx --image=nginx
kubectl get deployments
kubectl get pods
kubectl expose deployment nginx --port=80 --type=NodePort
minikube service nginx
```

Observe how Kubernetes creates and exposes an application.

Clean up:

```bash
kubectl delete deployment nginx
kubectl delete service nginx
```
---

## Stage 3 – Understand Redis

3.1 What is Redis?

Redis is an in-memory data store commonly used for caching, counters, queues and real-time application data.

Redis stores information as key-value pairs.

Think of it as a dictionary:

```text
Key                 Value
-------------------------
visitor_count       25
username            alice
application_status  running
```

Redis is particularly useful when an application needs fast access to frequently updated data.

3.2 How does Redis work?

Redis supports several data structures, including:

- Strings
- Lists
- Sets
- Sorted sets
- Hashes

For our project, we will use a Redis string with an integer value.

Redis provides an INCR command that increments an integer stored at a particular key.

Example:

```bash
INCR visitor_count
```

If the current value is 10, the next value becomes 11.

3.3 Run Redis locally using Docker

Before introducing Kubernetes, let's understand Redis independently.

Start Redis:

```bash
docker run -d \
  --name redis-demo \
  -p 6379:6379 \
  redis:7-alpine
```

Connect to Redis:

```bash
docker exec -it redis-demo redis-cli
```

Try these commands:

```redis
SET visitor_count 0
INCR visitor_count
INCR visitor_count
GET visitor_count
```

Expected result:

```text
"0"
(integer) 1
(integer) 2
"2"
```

Exit Redis:

```redis
EXIT
```

Stop the container:

```bash
docker rm -f redis-demo
```

3.4 How will Python communicate with Redis?
Our Python application will use the Redis Python client.

The connection will look like this:
#TODO
https://medium.com/%40volochkov/asynchronous-tasks-with-flask-rq-and-redis-in-docker-fcc61033e1b

Python sends Redis commands over a network connection.

For example:

```python
import redis

client = redis.Redis(
    host="localhost",
    port=6379,
    decode_responses=True
)

client.incr("visitor_count")
```

There is an important distinction:

- When running locally, the Redis hostname can be localhost.
- When running in Kubernetes, the Redis hostname will be redis-service.
- We will make the hostname configurable through an environment variable.

Stage 3 – Exercises
1. What is a key-value data store?
2. What is the difference between Redis and a traditional relational database?
3. What does the Redis INCR command do?
4. Why might Redis be useful for visitor counters?
5. Why should an application avoid hardcoding its database hostname?

Practical task: Use Redis CLI to create a key called page_views and increment it five times.

---

## Stage 4 – Build the Python web application
Now we can start building the actual project.

4.1 Project overview
Our project will be called visitor-counter.

The application will provide three HTTP endpoints:

|Endpoint | Purpose |
|---------|---------|
/ | Display the visitor count
/health | Check application health
/metrics | Display a simple JSON representation of visitor statistics

We will use Flask because it is lightweight and easy for beginners.

4.2 Create the project structure

Create a directory:

```bash
mkdir visitor-counter
cd visitor-counter
```

<!-- Create the following structure:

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
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── .gitignore
│
├── helm/
│   └── visitor-counter/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── app-deployment.yaml
│           ├── app-service.yaml
│           ├── redis-deployment.yaml
│           ├── redis-service.yaml
│           └── configmap.yaml
│
└── .github/
    └── workflows/
        └── pipeline.yml
``` -->
We will create the project files step by step.

4.3 Create the Python dependencies

Create `requirements.txt`:

```text
Flask>=3.0,<4.0
redis>=5.0,<7.0
gunicorn>=22.0,<24.0
pytest>=8.0,<10.0
```

These libraries have different responsibilities:

| Library | Purpose |
|---------|---------|
Flask | Creates HTTP endpoints
redis | Connects Python to Redis
Gunicorn | Runs Flask using a production-oriented WSGI server
pytest | Tests the application

4.4 Implement the application

Create app/main.py:

```python
import os

import redis
from flask import Flask, jsonify

app = Flask(__name__)

redis_client = redis.Redis(
    host=os.getenv("REDIS_HOST", "localhost"),
    port=int(os.getenv("REDIS_PORT", "6379")),
    decode_responses=True,
    socket_connect_timeout=2,
    socket_timeout=2
)


@app.route("/")
def home():
    try:
        visitors = redis_client.incr("visitor_count")

        return f"""
        <html>
            <head>
                <title>Visitor Counter</title>
            </head>
            <body>
                <h1>Welcome to Visitor Counter!</h1>
                <h2>Total visits: {visitors}</h2>
            </body>
        </html>
        """

    except redis.RedisError:
        return "Redis is currently unavailable", 503


@app.route("/health")
def health():
    return jsonify({"status": "healthy"})


@app.route("/metrics")
def metrics():
    try:
        visitors = redis_client.get("visitor_count") or "0"

        return jsonify({
            "visitor_count": int(visitors)
        })

    except redis.RedisError:
        return jsonify({
            "error": "Redis unavailable"
        }), 503


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

Create `app/__init__.py` as an empty file.

4.5 Understand the application

Let's understand the important parts.

Connecting to Redis:

```python
host=os.getenv("REDIS_HOST", "localhost")
```

The application reads the Redis hostname from an environment variable.

If no variable is configured, it uses localhost.

Incrementing the counter:

```python
redis_client.incr("visitor_count")
```

Every time a visitor accesses /, Redis increments the counter.

Health endpoint:

```python
@app.route("/health")
```

This endpoint will later help Kubernetes determine whether the application is responding.

Metrics endpoint:

```python
@app.route("/metrics")
```

This endpoint returns visitor statistics as JSON.

Example:

```json
{
  "visitor_count": 12
}
```

4.6 Run the application locally

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it.

Linux/macOS:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start Redis in Docker:

```bash
docker run -d \
  --name visitor-redis \
  -p 6379:6379 \
  redis:7-alpine
```

Start Flask:

```bash
python -m flask --app app.main run \
  --host=0.0.0.0 \
  --port=5000
```

Open:

LOCAL APPLICATION
```
http://localhost:5000 
http://localhost:5000/health 
http://localhost:5000/metrics 
```
You should see the visitor counter increase each time you refresh the homepage.

4.7 Add automated tests

Create tests/test_app.py:

```python
from unittest.mock import Mock, patch

from app.main import app

def test_health_endpoint():
    client = app.test_client()

    response = client.get("/health")

    assert response.status_code == 200
    assert response.json["status"] == "healthy"


@patch("app.main.redis_client")
def test_home_increments_counter(mock_redis):
    mock_redis.incr.return_value = 5

    client = app.test_client()
    response = client.get("/")

    assert response.status_code == 200
    assert b"Total visits: 5" in response.data
    mock_redis.incr.assert_called_once_with("visitor_count")


@patch("app.main.redis_client")
def test_metrics(mock_redis):
    mock_redis.get.return_value = "10"

    client = app.test_client()
    response = client.get("/metrics")

    assert response.status_code == 200
    assert response.json["visitor_count"] == 10
```

Run the tests:

```bash
python -m pytest -v
```

We mock Redis in these tests so that the application endpoints can be tested without requiring a running Redis instance.

---

## Stage 5 – Containerize the Python application
Now that the application works locally, we will package it into a Docker image.


The workflow:

- Create a Dockerfile.
- Build the image.
- Run the container.
- Test the application.
- Prepare the image for deployment.

5.1 Create the Dockerfile
Create Dockerfile:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app/ ./app/

RUN useradd --create-home appuser \
    && chown -R appuser:appuser /app

USER appuser

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", \
     "--workers", "2", "app.main:app"]
```

**Understand the Dockerfile**

| Instruction | Explanation |
|-------------|-------------|
FROM | Selects the base image
WORKDIR | Sets the working directory
COPY | Copies application files
RUN | Executes commands during image building
USER | Runs the application as a non-root user
EXPOSE | Documents the application port
CMD | Defines the default startup command

One important detail: the application runs as a non-root user, which is a useful security practice.

Create .dockerignore:

```text
.venv/
__pycache__/
.pytest_cache/
.git/
.github/
tests/
*.pyc
```

5.2 Build the image

```bash
docker build -t visitor-counter:1.0 .
```

Check the image:

```bash
docker images
```

5.3 Run the application container:

```bash
docker run -d \
  --name visitor-app \
  --network host \
  -e REDIS_HOST=localhost \
  -e REDIS_PORT=6379 \
  visitor-counter:1.0
```

Check the running container:

```bash
docker ps
```

Open the application:

```text
http://localhost:5000
```
Inspect the logs:

```bash
docker logs visitor-app
```

Stop the container:

```bash
docker stop visitor-app
docker rm visitor-app
```

5.6 Test the container without Redis

```bash
docker run -d \
  --name visitor-app \
  -p 5000:5000 \
  visitor-counter:1.0
```

The following should return "Redis is currently unavailable" because it is our app is not connected to Redis when it is run.
```bash
curl http://localhost:5000
```

Stage 5 completed!
Expected result: Your application runs successfully inside a Docker container.

Practical exercise:

- Build a second image tagged 2.0.
- Change the application's welcome message.
- Rebuild the image.
- Compare both image sizes.

---

## Stage 6 – Set up Minikube

Goal: Create a local Kubernetes cluster

The workflow:

- Start Minkube cluster.
- Make docker image available to Minikube.
- Create Kubernetes deployment manifest and deploy.
- Create Kubernetes service manifest and deploy.
- Test scaling the application.
- Verify.

6.1 What is Minikube?

Minikube allows you to run a local Kubernetes cluster on your computer.

It is useful for learning Kubernetes without needing a cloud provider.

6.2 Start Minikube

```bash
minikube start --driver=docker
```

Check the cluster:

```bash
minikube status
```

Check Kubernetes nodes:

```bash
kubectl get nodes
```

Expected output:

```text
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   ...   ...
```

6.3 Make the Docker image available to Minikube

For a locally built image, configure Docker to use Minikube's image environment:

```bash
eval $(minikube docker-env)
```

An alternative way is to identify and load images using the command
```bash
minikube images load <image-name>
```
While it is good to laod existing images, this approach is inconvenient because you will have to load your images actively and forgetting it can lead to troubleshooting process.

Now build the image inside that environment:

```bash
docker build -t visitor-counter:1.0 .
```

On Windows PowerShell, use the corresponding Minikube Docker environment command for PowerShell rather than the Unix eval command.

6.4 Create a Kubernetes Deployment

Create a directory:

```bash
mkdir -p k8s
```

Create `k8s/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: visitor-app

spec:
  replicas: 2

  selector:
    matchLabels:
      app: visitor-app

  template:
    metadata:
      labels:
        app: visitor-app

    spec:
      containers:
        - name: visitor-app
          image: visitor-counter:1.0
          imagePullPolicy: IfNotPresent

          ports:
            - containerPort: 5000
```

Deploy the application:

```bash
kubectl apply -f k8s/deployment.yaml
```

Check the Pods:

```bash
kubectl get pods
```

6.5 Create a Kubernetes Service

Create `k8s/service.yaml`:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: visitor-app-service

spec:
  type: NodePort

  selector:
    app: visitor-app

  ports:
    - port: 5000
      targetPort: 5000
      nodePort: 30080
```

Apply the configuration:

```bash
kubectl apply -f k8s/service.yaml
```

Check the service:

```bash
kubectl get services
```

Open the application:

```bash
minikube service visitor-counter-service
```

6.6 Scale the application

Increase the number of replicas:

```bash
kubectl scale deployment visitor-app --replicas=3
```

Verify:

```bash
kubectl get pods
```

Stage 6 completed!

Expected result: Your application runs inside a local Kubernetes cluster with three replicas.

Practical exercise:

- Scale the application to five replicas.
- Delete one Pod.
- Observe how Kubernetes creates a replacement.
- Access the application through the Kubernetes Service.

---

## Stage 7 – Introduce Helm into the Stack

Goal: Create a reusable Helm chart for the application and Redis

7.1 What is Helm?

Helm is a package manager for Kubernetes.

Instead of manually managing multiple YAML files, Helm allows you to package your Kubernetes resources into a reusable chart.

#TODO
- https://www.datacamp.com/tutorial/helm-chart

Important concepts:

- **Chart**: A collection of Kubernetes templates.
- **Values**: Configuration parameters.
- **Release**: An installed instance of a chart.
- **Templates**: Reusable Kubernetes manifests.

7.2 Install Helm

Installation instructions:

[Official Helm installation guide](https://helm.sh/docs/intro/install)

Verify installation:

```bash
helm version
```

7.3 Create a Helm chart

Generate a chart:

```bash
helm create helm
```

The resulting structure:

```text
helm/
├── Chart.yaml
├── values.yaml
├── charts/
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    └── ...
```

For this tutorial, simplify the chart by removing unused generated templates and creating the following files:

```text
helm/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── app-deployment.yaml
    ├── app-service.yaml
    └── redis.yaml
```

7.4 Configure values.yaml

```yaml
replicaCount: 2

image:
  repository: visitor-app
  tag: "1.0"
  pullPolicy: IfNotPresent

service:
  type: NodePort
  port: 5000
  nodePort: 30080

redis:
  image: redis:7-alpine
  port: 6379
```

These values allow you to customize the application without editing the Kubernetes templates.

7.5 Create the application Deployment template

Create templates/app-deployment.yaml:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: visitor-app

spec:
  replicas: {{ .Values.replicaCount }}

  selector:
    matchLabels:
      app: visitor-app

  template:
    metadata:
      labels:
        app: visitor-app

    spec:
      containers:
        - name: visitor-app

          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"

          imagePullPolicy: {{ .Values.image.pullPolicy }}

          ports:
            - containerPort: 5000
```

7.6 Create the application Service template

Create templates/app-service.yaml:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: visitor-app-service

spec:
  type: {{ .Values.service.type }}

  selector:
    app: visitor-app

  ports:
    - port: {{ .Values.service.port }}
      targetPort: 3000
      nodePort: {{ .Values.service.nodePort }}
```

7.7 Deploy Redis

Create templates/redis.yaml:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: redis

spec:
  replicas: 1

  selector:
    matchLabels:
      app: redis

  template:
    metadata:
      labels:
        app: redis

    spec:
      containers:
        - name: redis
          image: {{ .Values.redis.image }}

          ports:
            - containerPort: 6379
---
apiVersion: v1
kind: Service

metadata:
  name: redis-service

spec:
  selector:
    app: redis

  ports:
    - port: 6379
      targetPort: 6379
```

For this learning deployment, Redis uses a single Pod without persistent storage or authentication. For production, configure persistent storage, credentials, resource limits and a suitable Redis deployment strategy.

Configure your application to connect to Redis using:

```text
redis-service:6379
```

The application must actually use this hostname and port in its Redis client configuration.

7.8 Install the Helm chart

First validate the templates:

```bash
helm lint ./helm
```

Preview the generated Kubernetes manifests:

```bash
helm template helm ./helm
```

Install:

```bash
helm install helm ./helm
```

Check the release:

```bash
helm list
```

Check Kubernetes resources:

```bash
kubectl get pods
kubectl get services
```

7.9 Upgrade the application

Change the replica count in values.yaml:

```yaml
replicaCount: 3
```

Apply the changes:

```bash
helm upgrade helm ./helm
```

Roll back if necessary:

```bash
helm history helm
helm rollback helm 1
```

Stage 7 completed!

Expected result: Your application and Redis are deployed through a reusable Helm chart.

Practical exercise:

1. Increase the application replicas to four.
2. Change the application image tag.
3. Upgrade the Helm release.
4. Perform a rollback.

---

## Stage 8 – Add CI/CD with GitHub Actions

Goal: Automatically test, build and deploy application updates

8.1 Understand the CI/CD pipeline

CI/CD stands for Continuous Integration and Continuous Delivery/Deployment.

The workflow:
#TODO
<!-- image: https://medium.com/%40yassinejedidi10/deploying-your-app-with-helm-kubernetes-and-github-actions-a-complete-ci-cd-pipeline-8b57f4f5b563 -->

- Developer pushes code to GitHub.
- GitHub Actions starts the workflow.
- Application tests execute.
- Docker image is built.
- Image is pushed to a container registry.
- Application is deployed to Kubernetes.

For this tutorial, we will use GitHub Container Registry (GHCR).

8.2 Create a GitHub Actions workflow

In your project, create:

```text
.github/
└── workflows/
    └── ci-cd.yaml
```
Add the following workflow in ci-cd.yaml
```yaml

name: Python CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run Tests
        run: |
          pip install pytest
          pytest

      - name: Build Docker Image
        run: |
          docker build -t python-app:latest .
```

This workflow tests pull requests and builds and publishes images after pushes to main.

For a production repository, pin third-party actions to verified full commit SHAs and configure image scanning.

8.3 Configure GitHub permissions

Go to your GitHub repository:

- Open Settings.
- Select Actions.
- Check workflow permissions.
- Ensure the workflow can access the required package permissions.

The GITHUB_TOKEN is automatically provided by GitHub Actions. You do not need to create a personal access token for this example.

8.4 Deploy updates to Kubernetes

A GitHub-hosted runner cannot automatically access your local Minikube cluster.

For this reason, use one of these approaches:

- Deploy to a remotely accessible Kubernetes cluster.
- Use a self-hosted GitHub Actions runner with access to the cluster.
- Use a separate deployment system that watches the image registry.
- You can also implement GitOps locally for your application using Git + Kubernetes + Argo CD

For a real cluster, add a separate deployment job after the build job.

Example deployment step using Helm:

```yaml
deploy:
  needs: build
  runs-on: ubuntu-latest

  environment: production

  steps:
    - name: Checkout repository
      uses: actions/checkout@v4

    - name: Setup Helm
      uses: azure/setup-helm@v4

    - name: Deploy using Helm
      run: |
        helm upgrade --install devops-platform ./devops-platform \
          --namespace production \
          --create-namespace \
          --set image.repository=ghcr.io/${{ github.repository }} \
          --set image.tag=${{ github.sha }}
```

**Important:** This is the deployment portion, not a complete standalone production deployment configuration. You must configure secure Kubernetes authentication, cluster access, registry pull credentials and environment protection before using it. Never commit a kubeconfig file or cluster credentials to Git.

8.5 Test the CI/CD pipeline

Make a small change to your application.

```bash
git add .
git commit -m "Add automated CI/CD pipeline"
git push origin main
```

Open your GitHub repository and select:

- Actions → DevOps CI/CD Pipeline

You should see the test and build jobs executing.

Stage 8 completed!

Expected result: Your application is automatically tested, containerized and published whenever you push updates to the main branch.

Practical exercise:

1. Add a new automated test.
2. Make the test fail intentionally.
3. Observe whether the Docker build is blocked.
4. Fix the test and push again.

---

## Stage 9 – Monitoring and troubleshooting

Goal: Inspect Pods, logs, services and application health

Monitoring helps you understand whether your application is working correctly.

9.1 Inspect Kubernetes resources

List all Pods:

```bash
kubectl get pods
```

List Deployments:

```bash
kubectl get deployments
```

List Services:

```bash
kubectl get services
```

List all resources:

```bash
kubectl get all
```

Check resources in a specific namespace:

```bash
kubectl get all -n production
```
9.2 Inspect Pod details

If a Pod is not running correctly:

```bash
kubectl describe pod <pod-name>
```

This command displays:
- Pod status
- Container information
- Scheduling events
- Restart counts
- Error messages

9.3 Inspect application logs

View logs:

```bash
kubectl logs <pod-name>
```

Follow logs continuously:

```bash
kubectl logs -f <pod-name>
```
