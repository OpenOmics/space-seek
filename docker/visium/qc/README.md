## Steps for Building the Docker Image

This image provides Merquaco at commit `8a8bb1eea65a998b3da14c19c4f37211dccc1bf0`, its pinned Python dependencies, SciPy, and the system libraries needed by Imagecodecs and OpenCV. It uses the Python 3.12 environment from the shared Visium base image.

This image is built on top of the [visium base image](../base/README.md). Please run the following commands from the directory containing this Dockerfile:

```bash
# Build and tag the QC image from the Dockerfile
docker build --platform linux/amd64 -t ghcr.io/openomics/space-seek:visium_qc-0.1.0 .

# Check declared dependencies and import the QC packages
docker run --platform linux/amd64 --rm ghcr.io/openomics/space-seek:visium_qc-0.1.0 /bin/bash -c 'python -m pip check && python -I -c "import cv2; import imagecodecs; import merquaco; import merquaco.experiment"'

# Testing, take a peek inside the container
# and check all depedencies were installed
docker run --platform linux/amd64 --rm -it ghcr.io/openomics/space-seek:visium_qc-0.1.0 /bin/bash

# Log in with your GitHub username and
# use your token as the password
docker login ghcr.io -u YOUR_GITHUB_USERNAME

# Push to GitHub Container Registry
docker push ghcr.io/openomics/space-seek:visium_qc-0.1.0
```

**Please Note**: Use a GitHub personal access token (classic) with `write:packages` scope and an account with permission to push to the OpenOmics package.
