## Steps for Building the Docker Image

This guide explains how to build a Docker image for xeniumranger v4.0.1.

To build for `linux/amd64`, please run the following commands from the directory containing the Dockerfile:

```bash
# Build and tag the image from the Dockerfile
docker build --platform linux/amd64 --no-cache -t xeniumranger:v4.0.1 .

# Testing, take a peek inside the container
# and check all depedencies were installed
docker run --platform linux/amd64 --rm -it xeniumranger:v4.0.1 /bin/bash

# Updating Tag  before pushing to DockerHub
docker tag xeniumranger:v4.0.1 skchronicles/xeniumranger:v4.0.1
docker tag xeniumranger:v4.0.1 skchronicles/xeniumranger         # latest

# Push to Dockerhub
docker push skchronicles/xeniumranger:v4.0.1
docker push skchronicles/xeniumranger:latest
```

### Other Recommended Steps

Scan your image for known vulnerabilities:

```bash
docker scan xeniumranger:v4.0.1
```

> **Please Note**: Any references to `skchronicles` should be replaced your username if you would also like to push the image to a registry like DockerHub.