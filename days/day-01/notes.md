# Day 1 Notes

## 1. Docker image size and user

- Image before optimization: `claimdesk:before`
- Starter image size: approximately **1.75 GB**
- Optimized image: `claimdesk:day1`
- Optimized image size: **252 MB**
- Runtime user: **appuser**

The optimized image is smaller because it uses `python:3.12-slim`, a multi-stage build, only the required application files, and a `.dockerignore` file.

Docker Hub image:

```text
hemanthmuvvala/claimdesk:day1
```

Commands used:

```bash
cd ~/fde/claims-app

# Build the starter and optimized images
docker build -t claimdesk:before .
docker build -t claimdesk:day1 .

# Check image sizes
docker images
docker images claimdesk:day1

# Check the runtime user
docker run --rm claimdesk:day1 whoami

# Sign in to Docker Hub
docker login

# Add the Docker Hub username and tag
docker tag claimdesk:day1 hemanthmuvvala/claimdesk:day1

# Push the image
docker push hemanthmuvvala/claimdesk:day1

# Pull and verify the pushed image
docker pull hemanthmuvvala/claimdesk:day1
docker run --rm hemanthmuvvala/claimdesk:day1 whoami
```

## 2. Kubernetes app pod

Not completed yet.

## 3. PostgreSQL pod and claims

Not completed yet.