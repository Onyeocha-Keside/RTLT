# Step 7: Deployment

**Goal:** Package RTLT into Docker containers for reproducible deployment on any machine with a GPU.

**Time:** 30 minutes

**Prerequisite:** [Step 6](STEP_06_CLIENT.md) completed and working locally.

---

## 7.1 Dockerfile

**`Dockerfile`**

```dockerfile
FROM nvidia/cuda:12.1.1-runtime-ubuntu22.04

# Prevent interactive prompts
ENV DEBIAN_FRONTEND=noninteractive

# System dependencies
RUN apt-get update && apt-get install -y \
    python3.11 \
    python3.11-venv \
    python3-pip \
    libsndfile1 \
    ffmpeg \
    && rm -rf /var/lib/apt/lists/*

# Set python3.11 as default
RUN update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.11 1 \
    && update-alternatives --install /usr/bin/python python /usr/bin/python3.11 1

WORKDIR /app

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY src/ src/
COPY static/ static/
COPY scripts/ scripts/

# Download model weights at build time (cached in Docker layer)
# Comment this out if you prefer to mount models at runtime
RUN python scripts/download_model.py

# Expose port
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=120s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')" || exit 1

# Run server
CMD ["python", "-m", "src.server"]
```

**Note:** The `RUN python scripts/download_model.py` line downloads the ~4GB model during build. This makes the image large but startup fast. If you prefer smaller images, comment it out and mount model weights as a volume.

---

## 7.2 Docker Compose

**`docker-compose.yml`**

```yaml
services:
  rtlt:
    build: .
    ports:
      - "8000:8000"
    environment:
      - RTLT_DEVICE=cuda
      - RTLT_MODEL_NAME=seamlessM4T_v2_large
      - RTLT_SOURCE_LANG=eng
      - RTLT_TARGET_LANG=yor
      - RTLT_HOST=0.0.0.0
      - RTLT_PORT=8000
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    restart: unless-stopped

    # Optional: mount model cache to avoid re-downloading
    # volumes:
    #   - model-cache:/root/.cache

# volumes:
#   model-cache:
```

---

## 7.3 Build and Run

### Build the image

```bash
docker compose build
```

This takes 15-30 minutes on first build (model download). Subsequent builds use cached layers.

### Run

```bash
docker compose up
```

Open `http://localhost:8000` — the client should work exactly as it did locally.

### Run in background

```bash
docker compose up -d

# View logs
docker compose logs -f

# Stop
docker compose down
```

---

## 7.4 CPU-Only Dockerfile

If deploying without GPU (slower, for testing):

**`Dockerfile.cpu`**

```dockerfile
FROM python:3.11-slim

RUN apt-get update && apt-get install -y \
    libsndfile1 \
    ffmpeg \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir torch torchaudio --index-url https://download.pytorch.org/whl/cpu \
    && pip install --no-cache-dir -r requirements.txt

COPY src/ src/
COPY static/ static/
COPY scripts/ scripts/

RUN python scripts/download_model.py

EXPOSE 8000

CMD ["python", "-m", "src.server"]
```

```bash
docker build -f Dockerfile.cpu -t rtlt-cpu .
docker run -p 8000:8000 -e RTLT_DEVICE=cpu rtlt-cpu
```

---

## 7.5 Makefile

**`Makefile`**

```makefile
.PHONY: dev build run stop logs test clean

# Development
dev:
	python -m src.server

# Docker
build:
	docker compose build

run:
	docker compose up -d

stop:
	docker compose down

logs:
	docker compose logs -f

# Testing
test:
	python -m pytest tests/ -v

test-model:
	python scripts/test_translation.py

test-e2e:
	python scripts/test_e2e.py

# Utilities
download-model:
	python scripts/download_model.py

clean:
	find . -type d -name __pycache__ -exec rm -rf {} +
	find . -type f -name '*.pyc' -delete
	rm -f *.wav
```

---

## 7.6 Production Deployment Checklist

### Before deploying to production:

| Item | Status | Notes |
|------|--------|-------|
| TLS/HTTPS | Required | Use a reverse proxy (nginx, Caddy) for TLS termination |
| Authentication | Required | Add API key middleware to server.py |
| Rate limiting | Required | Limit WebSocket connections per client |
| Monitoring | Recommended | Prometheus metrics endpoint |
| Logging | Recommended | Structured JSON logging |
| GPU monitoring | Recommended | nvidia-smi metrics |
| Auto-restart | Required | Docker restart policy or systemd |
| Health checks | Done | `/health` endpoint exists |
| Firewall | Required | Only expose port 443 (HTTPS) |

### Adding HTTPS with nginx

**`nginx.conf`** (minimal example)

```nginx
server {
    listen 443 ssl;
    server_name rtlt.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/rtlt.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/rtlt.yourdomain.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 86400;
    }
}
```

The `proxy_read_timeout` and WebSocket upgrade headers are essential for long-lived WebSocket connections.

### Cloud GPU Providers

| Provider | GPU Option | Cost (approx) | Notes |
|----------|-----------|----------------|-------|
| AWS | g5.xlarge (A10G) | ~$1/hr | Most mature |
| GCP | a2-highgpu-1g (A100) | ~$3/hr | Best GPU |
| Azure | NC4as_T4 (T4) | ~$0.50/hr | Budget option |
| Lambda Labs | A10 | ~$0.75/hr | Simple GPU cloud |
| RunPod | A10G | ~$0.50/hr | Good for ML workloads |
| Vast.ai | Various | ~$0.30/hr | Cheapest, community GPUs |

For the MVP, a single **A10G (24GB)** instance handles ~50-100 concurrent sessions.

---

## 7.7 Quick Deploy to a Cloud VM

Example for a fresh Ubuntu 22.04 VM with NVIDIA GPU:

```bash
# 1. Install NVIDIA drivers and Docker
sudo apt update && sudo apt install -y nvidia-driver-535 docker.io
sudo systemctl enable docker
sudo systemctl start docker

# 2. Install NVIDIA Container Toolkit
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt update && sudo apt install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker

# 3. Install docker-compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# 4. Clone and run
git clone https://github.com/your-org/rtlt.git
cd rtlt
docker compose up -d

# 5. Check logs
docker compose logs -f
```

---

## Expected Output

After completing this step:

- [x] `Dockerfile` — GPU-enabled container
- [x] `Dockerfile.cpu` — CPU-only container (for testing)
- [x] `docker-compose.yml` — one-command deployment
- [x] `Makefile` — common tasks
- [x] RTLT runs in Docker with GPU access
- [x] Health checks pass
- [x] Web client works through Docker

---

## Next Step

→ [Step 8: Optimization](STEP_08_OPTIMIZE.md) — Reduce latency, optimize GPU usage, and prepare for scale.
