A small Flask app you can deploy on an EC2 instance to verify HTTP connectivity. It provides a simple health-check endpoint and a browser-friendly status page.

## 1. Project structure

```text
ec2-http-test/
├── app.py
├── requirements.txt
└── Dockerfile          # Optional
```

## 2. Flask application

app.py

```python

from flask import Flask, jsonify
from datetime import datetime, timezone
import socket
import os

app = Flask(__name__)

@app.route("/", methods=["GET"])
def index():
    return """
    <html>
        <head><title>EC2 HTTP Test</title></head>
        <body style="font-family: Arial; text-align: center; margin-top: 80px;">
            <h1 style="color: green;">EC2 is reachable!</h1>
            <p>HTTP connectivity successful.</p>
            <p>Hostname: {}</p>
            <p>Time: {}</p>
            <p><a href="/health">Health endpoint</a></p>
        </body>
    </html>
    """.format(
        socket.gethostname(),
        datetime.now(timezone.utc).isoformat()
    )

@app.route("/health", methods=["GET"])
def health():
    return jsonify({
        "status": "OK",
        "message": "EC2 is reachable via HTTP",
        "hostname": socket.gethostname(),
        "timestamp": datetime.now(timezone.utc).isoformat()
    }), 200

@app.route("/status", methods=["GET"])
def status():
    return jsonify({
        "application": "EC2 HTTP Test",
        "status": "running"
    }), 200


if __name__ == "__main__":
    app.run(
        host="0.0.0.0",
        port=int(os.environ.get("PORT", 5000))
    )
```

## 3. Requirements

requirements.txt

```text
Flask>=3.0,<4.0
gunicorn>=22.0
```

## 4. Run on EC2

<!-- #TODO
- ssh to EC2
- create virtual environment -->

Install dependencies:

```bash
sudo apt install python3-pip -y

pip3 install -r requirements.txt
```

Start the application:

```bash
gunicorn --bind 0.0.0.0:5000 app:app
```

## 5. Configure AWS Security Group

Add an inbound rule to your EC2 security group:

| Setting | Value |
| --- | --- |
| Type | Custom TCP |
| Protocol | TCP |
| Port | 5000 |
| Source | Your public IP (/32) |

For a temporary connectivity test, you can use `0.0.0.0/0`, but restrict it afterward.

Also ensure the EC2 instance's network ACL and host firewall allow inbound traffic on port 5000.

## 6. Test connectivity

From your local machine:

Browser:

```text
http://<EC2-PUBLIC-IP>:5000/
```

Health check:

```bash
curl -i http://<EC2-PUBLIC-IP>:5000/health
```

Expected response:

```json
{
  "status": "OK",
  "message": "EC2 is reachable via HTTP",
  "hostname": "ip-172-31-10-20",
  "timestamp": "2026-12-05T08:30:00+00:00"
}
```

## 7. Optional: Docker deployment

Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
```

Build and run:

```bash
docker build -t ec2-http-test .
docker run -d -p 5000:5000 --name ec2-http-test ec2-http-test
```

## Summary

What this lets you verify:

- HTTP connectivity to the EC2 public IP.
- Whether the EC2 security group allows inbound traffic.
- Whether the application is listening on the expected port.
- Whether the Flask application is responding successfully.

Tip: If you get a timeout, investigate network access (security group, NACL, routing, firewall). If you get `Connection refused`, check whether the application is running and listening on port 5000.

Here are the commands to get everything done.

```bash
# Connect
ssh -i ~/.ssh/qelem-key.pem ubuntu@EC2-Public-IP

# Create files and directories
mkdir ec2-http-test
cd ec2-http-test/
nano app.py
nano requirements.txt

#sudo apt install python3-pip -y
# Install venv
sudo apt install python3-venv

# Create virtual environment
python3 -m venv .venv

# Change environment
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run the application
gunicorn --bind 0.0.0.0:5000 app:app

# Access the app
curl http://<ip>:5000
```