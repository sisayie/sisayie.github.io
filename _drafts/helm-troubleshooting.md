When kubctl describe shows an error "Back-off pulling image ...", it means k8s could not find your image.
The reason is: Kubernetes is trying to download your image from Docker Hub, but the image cannot be found there or you don't have permission to access it.

Inspect the error and focus on the part that contains:

```text
failed to resolve reference
"docker.io/library/visitor-app:1.0"

pull access denied, repository does not exist
or may require authorization
```

**Why this happens with Minikube?**

You are using Minikube, and your Helm deployment references:

```yaml
image:
  repository: visitor-app
  tag: "1.0"
```

When Kubernetes sees this image name, it assumes it should pull it from Docker Hub:

```text
docker.io/library/visitor-app:1.0
```

However, you probably built `visitor-app:1.0` locally rather than pushing it to Docker Hub.

**Solution 1: Load your local image into Minikube**

If you have already built the Docker image locally, you can load it directly into Minikube.

Step 1: Check that the image exists locally

```bash
docker images
```

You should see something like:

```text
REPOSITORY      TAG       IMAGE ID
visitor-app     1.0       abc123
```

Step 2: Load the image into Minikube

```bash
minikube image load visitor-app:1.0
```

Step 3: Update your Helm values.yaml

Make sure you have:

```yaml
image:
  repository: visitor-app
  tag: "1.0"
  pullPolicy: IfNotPresent
```

The important setting is:

```yaml
pullPolicy: IfNotPresent
```

This tells Kubernetes to use the locally available image rather than pulling it from Docker Hub.

Step 4: Upgrade your Helm deployment

```bash
helm upgrade visitor-app-helm ./your-chart
```

Step 5: Check the pod

```bash
kubectl get pods
```

You should eventually see:

```text
NAME                              READY   STATUS
visitor-app-helm-xxxxx            1/1     Running
```

**Solution 2: Build the image directly inside Minikube**

Alternatively, you can build your Docker image directly in Minikube's Docker environment.

```bash
eval $(minikube docker-env)
```

Then:

```bash
docker build -t visitor-app:1.0 .
```

Update your Helm values:

```yaml
image:
  repository: visitor-app
  tag: "1.0"
  pullPolicy: IfNotPresent
```

Deploy:

```bash
helm upgrade visitor-app-helm ./your-chart
```

In general, if you have a Minikube + Helm setup and you already have an image built, the recommended way is Solution 1 (`minikube image load`). It's straightforward and doesn't require pushing your image to Docker Hub.

One more important point: If your Helm chart uses `imagePullPolicy: Always`, change it to `IfNotPresent`, otherwise Kubernetes will continue trying to pull the image from Docker Hub.

<!-- One question: How are you currently building your Docker image?

1. `docker build -t visitor-app:1.0 .`
2. `eval $(minikube docker-env)` followed by `docker build`
3. Docker Compose -->