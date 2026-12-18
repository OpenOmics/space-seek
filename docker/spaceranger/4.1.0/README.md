## Steps for Building the Docker Image

This guide explains how to build a Docker image for spaceranger v4.1.0.

To build for `linux/amd64`, please run the following commands from the directory containing the Dockerfile:

```bash
# Build and tag the image from the Dockerfile
docker build --platform linux/amd64 --no-cache -t spaceranger:v4.1.0 .

# Testing, take a peek inside the container
# and check all depedencies were installed
docker run --platform linux/amd64 --rm -it spaceranger:v4.1.0 /bin/bash

# Updating Tag  before pushing to DockerHub
docker tag spaceranger:v4.1.0 skchronicles/spaceranger:v4.1.0
docker tag spaceranger:v4.1.0 skchronicles/spaceranger         # latest

# Push to GitHub Container Registry
docker push --platform linux/amd64 skchronicles/spaceranger:v4.1.0
docker push --platform linux/amd64 skchronicles/spaceranger:latest
```

### Other Recommended Steps

Scan your image for known vulnerabilities:

```bash
docker scan spaceranger:v4.1.0
```

> **Please Note**: Any references to `skchronicles` should be replaced your username if you would also like to push the image to a registry like DockerHub.