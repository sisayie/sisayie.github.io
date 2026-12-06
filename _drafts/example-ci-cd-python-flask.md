For a Python Flask application, you can use almost the same CI/CD workflow accross your apps. The main difference is how you install dependencies, run tests, build the Docker image, and start the Flask application.

In this post, I will take you through a practical end-to-end example using GitHub Actions + Docker + Flask.

## 1. Typical Flask CI/CD architecture

```text

       Developer
           |
           v
     Push code to GitHub
           |
           v
      GitHub Actions
           |
           v
    Install Python 3.12
           |
           v
    Install requirements
           |
           v
    Run Flask unit tests
       (pytest)
           |
           v
    Build Docker Image
           |
           v
    Security / Image Scan
           |
           v
    Push Image to Registry
           |
           v
    Deploy to Server
    (AWS / Azure / K8s)
           |
           v
      Flask Application
```

## 2. Example Flask project structure

Your Flask project could look something like this:

```text
flask-app/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── pytest.ini
│
├── tests/
│   └── test_app.py
│
└── .github/
    └── workflows/
        └── ci-cd.yml
```

## 3. Flask application

app.py

```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/")
def home():
    return jsonify({
        "message": "Hello from Flask CI/CD!"
    })

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

## 4. Dependencies

requirements.txt

```text
Flask
gunicorn
pytest
```

For production, pin dependency versions and consider separating testing dependencies from runtime dependencies.

## 5. Dockerfile

This packages your Flask application into a Docker image.

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
```

## 6. GitHub Actions CI/CD pipeline

Create `.github/workflows/ci-cd.yml`.

```yaml

name: Flask CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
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

      - name: Run Flask Tests
        run: pytest

  docker-build:
    needs: test
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Build Docker Image
        run: |
          docker build -t flask-app:latest .
```

This example performs automated testing and Docker image building. It does not yet push the image to a registry or deploy it.

## 7. Flask unit test

tests/test\_app.py

```python
from app import app

def test_home():
    client = app.test_client()

    response = client.get("/")

    assert response.status_code == 200
    assert response.json["message"] == \
        "Hello from Flask CI/CD!"
```

## 8. What the complete production pipeline could look like

| Stage | Tool | Purpose |
| --- | --- | --- |
| Source control | GitHub | Store Flask code |
| CI/CD | GitHub Actions | Automate pipeline |
| Testing | Pytest | Validate application |
| Code quality | Ruff | Check Python code |
| Containerization | Docker | Package Flask app |
| Image registry | Docker Hub / ECR | Store images |
| Deployment | Kubernetes | Deploy application |
| Monitoring | Prometheus / Grafana | Monitor application |

<!-- ## Let's take it one step further

I can help you build a complete production-ready Flask CI/CD pipeline.

One important question:

Where do you want to deploy your Flask application?

- AWS EC2
- AWS EKS (Kubernetes)
- Azure App Service
- Azure AKS
- Docker on a Linux server
- On-premises Kubernetes

The deployment target determines the final stages of the CI/CD workflow. -->