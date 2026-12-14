# Image for visium segmentation
FROM ghcr.io/openomics/space-seek:visium_base-0.1.0

############### ABOUT ###############
# Overview of dependencies:
# • Proseg (via cargo)
# • Python: Sopa, StarDist, TensorFlow,
#   pandas, numpy, scipy, tifffile
LABEL maintainer=kuhnsa@nih.gov

WORKDIR /opt2

############### SETUP ################
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        libgl1 \
        libglib2.0-0t64 \
    && rm -rf /var/lib/apt/lists/*

############### INSTALL ################
# Install proseg via cargo,
# https://github.com/dcjones/proseg
RUN mkdir -p /opt2/proseg && \
    cargo install --locked --root /opt2/proseg --version 3.2.0 proseg
ENV PATH="/opt2/proseg/bin:${PATH}"
RUN proseg --version

RUN python -m pip install --no-cache-dir \
        "pandas==2.2.2" "numpy==1.26.4" scipy "sopa[stardist]==2.1.3" stardist "tensorflow[and-cuda]" \
        "tifffile==2024.5.10" "setuptools<82" "pyarrow<26" "datashader==0.19.1" \
    && python -m pip check \
    && python -I -c "import numpy, pandas, scipy, sopa, tensorflow, tifffile; from stardist.models import StarDist2D"

################ POST #################
# Add Dockerfile and export important
# environment variables
ADD Dockerfile /opt2/visium_segmentation-0-1-0.dockerfile
RUN chmod -R a+rX /opt2
WORKDIR /data2
