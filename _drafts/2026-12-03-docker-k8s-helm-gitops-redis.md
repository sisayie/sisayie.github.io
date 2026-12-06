---
layout: single
title:  "Build and Deploy a Go Web Application with Docker, Redis, Kubernetes, and Helm"
header:
  teaser: "unsplash-gallery-image-2-th.jpg"
categories: 
  - Docker 
  - Kubernetes
  - DevOps
  - Cloud
tags:
  - docker
  - redis
  - kubernetes
  - helm
---

In this tutorial, we'll build a simple web application using Go (Golang) that interacts with Redis for data storage. We'll containerize the application with Docker, deploy it to a Kubernetes cluster, and manage the deployment using Helm.

The goal is to create a small but realistic application that demonstrates the essential concepts of cloud-native application development.

# 1. Architecture overview
The application will expose a simple REST API that allows users to:
- Add a message to Redis.
- Retrieve all stored messages.
- Check the application's health.
- Use Redis as the backend data store.

We'll deploy the application and Redis into Kubernetes using Helm.

Application architecture
![Image description](architecture.jpg)

# 2. Prerequisites
You'll need the following tools installed:

|Tool | Purpose|
|-----|--------|
|Go 1.24+ | Application development|
|Docker | Container image creation|
|kubectl | Kubernetes management|
|Helm 3+ | Kubernetes package management|
|Kubernetes cluster | Application runtime|

For the Kubernetes cluster, you can use:

- Minikube
- Kind (Kubernetes in Docker)
- Docker Desktop Kubernetes
- A managed cluster such as EKS, AKS, or GKE

Check your installations:

```bash
go version
docker version
kubectl version --client
helm version
kubectl cluster-info
```

# 3. Create the Go application
Let's create a project called go-redis-app.

```bash
mkdir go-redis-app
cd go-redis-app

go mod init example.com/go-redis-app
```

<!-- Our project structure will look like this:

```text
go-redis-app/
├── main.go
├── go.mod
├── Dockerfile
├── .dockerignore
└── helm/
    └── go-redis-app/
        ├── Chart.yaml
        ├── values.yaml
        └── templates/
            ├── deployment.yaml
            ├── service.yaml
            ├── configmap.yaml
            └── redis.yaml
``` -->

3.1 Install the Redis Go client
We'll use the official community-maintained Go Redis client, go-redis.

```bash
go get github.com/redis/go-redis/v9
```

3.2 Implement the application
Create main.go:

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"net/http"
	"os"
	"time"

	"github.com/redis/go-redis/v9"
)

var (
	ctx = context.Background()
	rdb *redis.Client
)

type Message struct {
	Text      string    `json:"text"`
	CreatedAt time.Time `json:"created_at"`
}

func main() {
	redisAddr := os.Getenv("REDIS_ADDR")
	if redisAddr == "" {
		redisAddr = "localhost:6379"
	}

	rdb = redis.NewClient(&redis.Options{
		Addr: redisAddr,
	})

	http.HandleFunc("/health", healthHandler)
	http.HandleFunc("/messages", messagesHandler)

	port := os.Getenv("PORT")
	if port == "" {
		port = "8080"
	}

	log.Printf("Starting server on port %s", port)
	log.Fatal(http.ListenAndServe(":"+port, nil))
}

func healthHandler(w http.ResponseWriter, r *http.Request) {
	if err := rdb.Ping(r.Context()).Err(); err != nil {
		http.Error(w, "Redis unavailable", http.StatusServiceUnavailable)
		return
	}

	w.WriteHeader(http.StatusOK)
	w.Write([]byte("OK"))
}

func messagesHandler(w http.ResponseWriter, r *http.Request) {
	switch r.Method {
	case http.MethodPost:
		var message Message

		if err := json.NewDecoder(r.Body).Decode(&message); err != nil {
			http.Error(w, "Invalid JSON", http.StatusBadRequest)
			return
		}

		message.CreatedAt = time.Now()

		data, err := json.Marshal(message)
		if err != nil {
			http.Error(w, "Encoding error", http.StatusInternalServerError)
			return
		}

		if err := rdb.LPush(r.Context(), "messages", data).Err(); err != nil {
			http.Error(w, "Redis error", http.StatusInternalServerError)
			return
		}

		w.WriteHeader(http.StatusCreated)
		json.NewEncoder(w).Encode(message)

	case http.MethodGet:
		messages, err := rdb.LRange(
			r.Context(), "messages", 0, 99,
		).Result()

		if err != nil {
			http.Error(w, "Redis error", http.StatusInternalServerError)
			return
		}

		w.Header().Set("Content-Type", "application/json")
		json.NewEncoder(w).Encode(messages)

	default:
		http.Error(w, "Method not allowed", http.StatusMethodNotAllowed)
	}
}
```

Our API has three endpoints:

|Endpoint | Method | Description|
|---------|--------|------------|
/health | GET | Checks Redis connectivity
/messages | POST | Stores a message in Redis
/messages | GET | Retrieves the last 100 messages

How Redis works here: We use a Redis list named messages. Every new message is inserted at the beginning using LPUSH. The application retrieves the most recent 100 entries using LRANGE.

# 4. Test the application locally
Before deploying anything to Kubernetes, let's verify that the application works.

We'll start Redis locally using Docker:

```bash
docker run -d \
  --name redis \
  -p 6379:6379 \
  redis:7-alpine
  ```

Set the Redis address and start the Go application:
```bash
export REDIS_ADDR=localhost:6379
export PORT=8080

go run main.go
```

4.1 Check application health

```bash
curl http://localhost:8080/health
```

Expected response:

```text
OK
```

4.2 Insert a message
```bash
curl -X POST http://localhost:8080/messages \
  -H "Content-Type: application/json" \
  -d '{"text":"Hello from Go and Redis!"}’
```
Expected response:

```json
{
  "text": "Hello from Go and Redis!",
  "created_at": "2026-12-03T..."
}
```
4.3 Retrieve messages

```bash
curl http://localhost:8080/messages
```

You should see the messages stored in Redis.

At this point, we have a working Go application communicating with Redis.

----

# 5. Containerize the application with Docker
Now we'll create a Docker image.

Create a file named Dockerfile:
```docker
# Build stage
FROM golang:1.24-alpine AS builder

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .

RUN CGO_ENABLED=0 GOOS=linux \
    go build -o /go-redis-app main.go

# Runtime stage
FROM alpine:3.21

RUN apk --no-cache add ca-certificates

WORKDIR /app

COPY --from=builder /go-redis-app .

RUN adduser -D -u 10001 appuser
USER appuser

EXPOSE 8080

CMD ["./go-redis-app"]
```

Create .dockerignore:


```text
.git
.idea
.vscode
*.log
```

Build the Docker image:

```bash
docker build -t go-redis-app:1.0.0 .
```

Check that the image exists:

```bash
docker images | grep go-redis-app
```

5.1 Test the container
Start the application container:

```bash
docker run -d \
  --name go-redis-app \
  -p 8080:8080 \
  -e REDIS_ADDR=host.docker.internal:6379 \
  go-redis-app:1.0.0
```

This hostname works with Docker Desktop. On Linux, you may need to use a shared Docker network and connect both containers by their service names.

Test the endpoint:

```bash
curl http://localhost:8080/health
```
For Kubernetes deployment, the image must be available to the cluster.

For example, with a remote container registry:

```bash
docker tag go-redis-app:1.0.0 \
  YOUR_REGISTRY/go-redis-app:1.0.0

docker push YOUR_REGISTRY/go-redis-app:1.0.0
```

Replace YOUR_REGISTRY with your Docker Hub, GitHub Container Registry, or private registry address.

# 6. Create the Helm chart
Now comes the Kubernetes deployment.

We'll create a Helm chart that deploys:

- One Go application Deployment.
- One Go application Service.
- One Redis Deployment.
- One Redis Service.
- Configuration for the Redis connection.

For this introductory example, Redis will use an emptyDir volume. This means Redis data is lost when its Pod is replaced. This is acceptable for a demonstration, but not for production.

Create the chart:

```bash
mkdir -p helm/go-redis-app/templates

cd helm/go-redis-app
```
6.1 Create Chart.yaml

```yaml
apiVersion: v2
name: go-redis-app
description: A Go web application using Redis
type: application
version: 0.1.0
appVersion: "1.0.0"
```

The important fields are:

- apiVersion: Helm chart format.
- name: Chart name.
- version: Helm chart version.
- appVersion: Application version.

6.2 Create values.yaml
This file contains the configuration values used by our templates.

```yaml
replicaCount: 2

image:
  repository: YOUR_REGISTRY/go-redis-app
  tag: "1.0.0"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80
  targetPort: 8080

app:
  port: 8080

redis:
  image: redis:7-alpine
  port: 6379
  storage: emptyDir

resources:
  requests:
    cpu: 100m
    memory: 64Mi
  limits:
    cpu: 500m
    memory: 256Mi
```

Notice that the application is configured to run with two replicas.

We also define resource requests and limits to prevent the application from consuming unlimited cluster resources.

6.3 Create the Redis Deployment
Create templates/redis.yaml:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-redis
  labels:
    app: redis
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
            - name: redis
              containerPort: {{ .Values.redis.port }}
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 256Mi
          readinessProbe:
            tcpSocket:
              port: redis
            initialDelaySeconds: 5
            periodSeconds: 5
          livenessProbe:
            tcpSocket:
              port: redis
            initialDelaySeconds: 15
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-redis
spec:
  selector:
    app: redis
  ports:
    - name: redis
      port: {{ .Values.redis.port }}
      targetPort: redis
  type: ClusterIP
```
This creates two Kubernetes resources:

- A Redis Deployment.
- A Redis ClusterIP Service.

The Service gives Redis a stable DNS name inside the Kubernetes cluster.

For example, if our Helm release is called go-redis, the Redis address becomes:

```text
go-redis-redis:6379
```

6.4 Create the Go application Deployment
Create templates/deployment.yaml:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
  labels:
    app: go-redis-app
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: go-redis-app
  template:
    metadata:
      labels:
        app: go-redis-app
    spec:
      containers:
        - name: go-redis-app
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}

          ports:
            - name: http
              containerPort: {{ .Values.app.port }}

          env:
            - name: PORT
              value: "{{ .Values.app.port }}"

            - name: REDIS_ADDR
              value: "{{ .Release.Name }}-redis:{{ .Values.redis.port }}"

          resources:
            {{- toYaml .Values.resources | nindent 12 }}

          readinessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 5
            periodSeconds: 10

          livenessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 15
            periodSeconds: 20
```
A few important things are happening here:

- replicas controls the number of application Pods.
- image specifies the Docker image.
- REDIS_ADDR tells Go where Redis is running.
- readinessProbe checks whether the application can serve traffic.
- livenessProbe checks whether the application is healthy.

Because our /health endpoint checks Redis connectivity, Kubernetes will also detect Redis connectivity problems.

6.5 Create the application Service
Create templates/service.yaml:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}
spec:
  type: {{ .Values.service.type }}
  selector:
    app: go-redis-app
  ports:
    - name: http
      port: {{ .Values.service.port }}
      targetPort: http
      protocol: TCP
```

This Service exposes our application internally in Kubernetes.

We're using ClusterIP, which is the default internal service type.

We can access the application externally during testing using port forwarding.

# 7. Validate the Helm chart
Before installing the chart, let's validate the configuration.

Go back to the project root:

```bash
cd ../..
```

Check the chart:

```bash
helm lint helm/go-redis-app
```

Expected output should indicate that the chart is valid.

Next, render the Kubernetes manifests:

```bash
helm template go-redis helm/go-redis-app
```

This command generates the Kubernetes YAML without deploying anything.

It's particularly useful when debugging Helm templates.

# 8. Deploy to Kubernetes using Helm
Make sure your Kubernetes cluster is running:

```bash
kubectl cluster-info
```

Create a namespace:

```bash
kubectl create namespace go-redis
```

Update the image repository in values.yaml with your actual registry.

Install the application:

```bash
helm install go-redis \
  ./helm/go-redis-app \
  --namespace go-redis
```

Check the Helm release:

```bash
helm list -n go-redis
```

Check the Kubernetes resources:

```bash
kubectl get all -n go-redis
```

You should see:

- Two Go application Pods.
- One Redis Pod.
- One Go application Service.
- One Redis Service.

Check that the Pods are running:

```bash
kubectl get pods -n go-redis -w
```

Wait until all Pods show Running and the application Pods are Ready.

# 9. Access and test the application in Kubernetes
Let's expose the application locally using kubectl port-forward.

```bash
kubectl port-forward \
  -n go-redis \
  svc/go-redis 8080:80
```

The application is now accessible at:

```text
http://localhost:8080
```

9.1 Check application health

```bash
curl http://localhost:8080/health
```

Expected response:

```text
OK
```

9.2 Insert a message

```bash
curl -X POST http://localhost:8080/messages \
  -H "Content-Type: application/json" \
  -d '{"text":"Hello Kubernetes!"}'
  ```

9.3 Retrieve messages

```bash
curl http://localhost:8080/messages
```

You should see the message stored in Redis.

9.4 Verify Redis directly
You can also connect to the Redis Pod:

```bash
kubectl exec -it \
  -n go-redis \
  deploy/go-redis-redis \
  -- redis-cli
```

Inside the Redis CLI, execute:

```
redis
PING
LRANGE messages 0 -1
```

Expected output for the first command:

```text
PONG
```

You should also see your stored messages.

Congratulations! Your Go application is now running in Kubernetes and communicating with Redis.

---

# 10. Manage the application with Helm
One of the main advantages of Helm is that it makes application upgrades and configuration changes straightforward.

10.1 Scale the application
Edit values.yaml:

```yaml
replicaCount: 3
```

Apply the changes:

```bash
helm upgrade go-redis \
  ./helm/go-redis-app \
  --namespace go-redis
```

Verify the number of Pods:

```bash
kubectl get deployment -n go-redis
```

You should now have three Go application replicas.

10.2 Change the application image version
Suppose you've built a new version of your application:

```bash
docker build -t YOUR_REGISTRY/go-redis-app:1.1.0 .
docker push YOUR_REGISTRY/go-redis-app:1.1.0
```

Update values.yaml:

```yaml
image:
  repository: YOUR_REGISTRY/go-redis-app
  tag: "1.1.0"
  pullPolicy: IfNotPresent
```

Apply the upgrade:

```bash
helm upgrade go-redis \
  ./helm/go-redis-app \
  --namespace go-redis
```

Kubernetes will perform a rolling update of the application Deployment.

10.3 Roll back a deployment
If the new application version introduces a problem, Helm allows you to roll back.

List release history:

```bash
helm history go-redis -n go-redis
```

Roll back to the previous revision:

```bash
helm rollback go-redis 1 -n go-redis
```

Check the Deployment:

```bash
kubectl rollout status deployment/go-redis -n go-redis
```

10.4 Uninstall the application
When you're finished:

```bash
helm uninstall go-redis -n go-redis
```

Optionally delete the namespace:

```bash
kubectl delete namespace go-redis
```

# 11. Understanding the complete deployment workflow

Here is the workflow we've implemented:

- Develop the application

Write Go code and integrate the Redis client.

```bash
go build
```

- Build the Docker image

Package the Go application into a container.

```bash
docker build -t go-redis-app:1.0.0 .
```

- Push the image to a registry

Make the image accessible to Kubernetes.

```bash
docker push YOUR_REGISTRY/go-redis-app:1.0.0
```

- Deploy using Helm

Create the application and Redis resources.

```bash
helm install go-redis ./helm/go-redis-app
```

Verify the deployment

Check Pods, Services, logs, and application endpoints.

```bash
kubectl get pods
```

---

# 12. Improvements for a production-ready application
The example above is intentionally simple. Before using this architecture in a production environment, there are several important improvements to consider.

Area | Tutorial implementation | Production recommendation

Redis | Single Deployment | Redis StatefulSet or managed Redis
Redis storage | Ephemeral | PersistentVolumeClaim
Redis security | No authentication | Passwords and network restrictions
Application replicas | 2 | Autoscaling with HPA
Configuration | Helm values | ConfigMaps and Secrets
Networking | ClusterIP | Ingress or Gateway API
Monitoring | Basic health check | Prometheus and Grafana
Deployment | Manual Helm commands | CI/CD pipeline

12.1 Improve application health checks
There is an important distinction between readiness and liveness:

- Readiness: Is the application ready to receive traffic? Checking Redis connectivity makes sense here.

- Liveness: Is the application process still functioning? This should not depend on Redis.

Otherwise, a temporary Redis outage could cause Kubernetes to repeatedly restart healthy Go processes.

For the liveness probe, replace the HTTP probe with:

```yaml
livenessProbe:
  tcpSocket:
    port: http
  initialDelaySeconds: 15
  periodSeconds: 20
```

Keep the existing /health readiness probe.

12.2 Improve Redis persistence

The example Redis deployment is suitable for learning, but Redis data should survive Pod replacement in production.

Consider:
- Redis StatefulSet.
- PersistentVolumeClaim.
- Redis snapshots and backups.
- Redis authentication.
- A managed Redis service such as Amazon ElastiCache or Azure Managed Redis.

12.3 Improve security
Some recommended changes:
- Run containers as non-root users.
- Store credentials in Kubernetes Secrets.
- Avoid committing passwords to Git.
- Configure Kubernetes NetworkPolicies.
- Use TLS where appropriate.
- Scan Docker images for vulnerabilities.

12.4 Improve observability
Consider adding:

- Prometheus metrics for application performance.
- Grafana dashboards.
- Structured JSON logging.
- Distributed tracing using OpenTelemetry.
- Kubernetes resource monitoring.

# 13. Suggested next step: Automate deployment with CI/CD
Once the application works, the natural next step is to automate the entire deployment process.

For example, a GitHub Actions pipeline could look like this:
![Image description](GitHub-Actions-Pipeline.jpg)

# 14. Final project structure
After completing the tutorial, your project should look like this:

```text
go-redis-app/
├── main.go
├── go.mod
├── go.sum
├── Dockerfile
├── .dockerignore
└── helm/
    └── go-redis-app/
        ├── Chart.yaml
        ├── values.yaml
        └── templates/
            ├── deployment.yaml
            ├── service.yaml
            └── redis.yaml
```

One small application, several important cloud-native concepts: Go development, Redis integration, Docker containerization, Kubernetes orchestration, and Helm-based deployment.

This provides a good foundation for learning how to develop and operate applications in a Kubernetes environment.