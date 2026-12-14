## Steps for Building the Docker Image

This image provides Proseg 3.2.0, Sopa 2.1.3, StarDist, TensorFlow, and their Python
dependencies for Visium segmentation. It inherits Python 3.12 and the shared
tools from `visium_base-0.1.0`; its packages use `/opt2/py-venv`.

This image is built on top of the [visium base image](../base/README.md). Please run the following commands from the directory containing this Dockerfile:

```bash
# Build and tag the segmentation image
docker build --platform linux/amd64 -t ghcr.io/openomics/space-seek:visium_segmentation-0.1.0 .

# Testing, take a peek inside the container
docker run --platform linux/amd64 --rm -it ghcr.io/openomics/space-seek:visium_segmentation-0.1.0 /bin/bash

# Check Python dependencies and Proseg
docker run --platform linux/amd64 --rm ghcr.io/openomics/space-seek:visium_segmentation-0.1.0 python -m pip check
docker run --platform linux/amd64 --rm ghcr.io/openomics/space-seek:visium_segmentation-0.1.0 proseg --version

# Log in with your GitHub username and
# use your token as the password
docker login ghcr.io -u YOUR_GITHUB_USERNAME

# Push to GitHub Container Registry
docker push ghcr.io/openomics/space-seek:visium_segmentation-0.1.0
```

The build also checks imports of Sopa, StarDist, and TensorFlow; these checks do
not require a GPU. GPU execution requires an NVIDIA GPU and driver on the runtime
host, with GPU access enabled for the container.

**Please Note**: Use a GitHub personal access token (classic) with `write:packages`
scope and an account with permission to push to the OpenOmics package.
