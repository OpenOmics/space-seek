## Steps for Building the Docker Image

This image provides Python 3.12, uv, R, and common system tools for the visium pipeline. Python packages are installed separately in the [QC](../qc/README.md) and [segmentation](../segmentation/README.md) images.

Build this base image before building either child image.

To build for `linux/amd64`, please run the following commands from the directory containing the Dockerfile:

```bash
# Build and tag the image from the Dockerfile
docker build --platform linux/amd64 --no-cache -t ghcr.io/openomics/space-seek:visium_base-0.1.0 .

# Testing, take a peek inside the container
# and check all depedencies were installed
docker run --platform linux/amd64 --rm -it ghcr.io/openomics/space-seek:visium_base-0.1.0 /bin/bash

# Log in with your GitHub username and
# use your token as the password
docker login ghcr.io -u YOUR_GITHUB_USERNAME

# Push to GitHub Container Registry
docker push ghcr.io/openomics/space-seek:visium_base-0.1.0
```

**Please Note**: Use a GitHub personal access token (classic) with `write:packages` scope and an account with permission to push to the OpenOmics package.
