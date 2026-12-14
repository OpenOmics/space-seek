# QC image for the visium pipeline
FROM ghcr.io/openomics/space-seek:visium_base-0.1.0

############### ABOUT ###############
# Overview of depedencies:
# • Merquaco (github), pandas, numpy,
#   scipy, tifffile, and imagecodecs
LABEL maintainer=kuhnsa@nih.gov
WORKDIR /opt2

############### SETUP ################
# This section installs system packages
# required for your project. If you need
# extra system packages add them here.
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y \
        libaec-dev \
        libblosc-dev \
        libbrotli-dev \
        libbz2-dev \
        libdeflate-dev \
        libgif-dev \
        libheif-dev \
        libjpeg-dev \
        libjxr-dev \
        liblcms2-dev \
        liblz4-dev \
        liblzma-dev \
        libopenjp2-7-dev \
        libpng-dev \
        libsnappy-dev \
        libtiff-dev \
        libwebp-dev \
        libzopfli-dev \
        libzstd-dev \
        libgl1 \
        libglib2.0-0t64 \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

############### INSTALL ################
# Install Merquaco via Github, there
# no release or tags, so lets checkout
# a specific commit for reproducibility,
# https://github.com/AllenInstitute/merquaco
RUN git clone https://github.com/AllenInstitute/merquaco /opt2/merquaco \
        && cd /opt2/merquaco \
        && git checkout 8a8bb1eea65a998b3da14c19c4f37211dccc1bf0 \
        && python -m pip install --no-cache-dir . scipy pandas\
        && python -m pip check \
        && python -I -c "import cv2; import imagecodecs; import merquaco; import merquaco.experiment; import pandas; import numpy; import tifffile"
WORKDIR /opt2

################ POST #################
# Add Dockerfile and export important
# environment variables
ADD Dockerfile /opt2/visium_qc-0-1-0.dockerfile
RUN chmod -R a+rX /opt2
WORKDIR /data2
