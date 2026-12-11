# Base image for spaceranger visium
# subworkflow, uses Ubuntu Resolute
FROM ubuntu:26.04

############### ABOUT ###############
# Overview of depedencies:
# • Proseg (via cargo) 
# • R (apt-get, 4.5.2)
# • Python (via uv via cargo, 3.12)
#     • Merquaco (github), pandas,
#     • numpy, tifffile, tensorflow,
#     • sopa, stardist
LABEL maintainer=kuhnsa@nih.gov

############### INIT ################
# Create Container filesystem specific 
# working directory and opt directories
# to avoid collisions with the host's
# filesystem, i.e. /opt and /data
RUN mkdir -p /opt2 && mkdir -p /data2
WORKDIR /opt2 

# Set time zone to US east coast 
ENV TZ=America/New_York
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime \
        && echo $TZ > /etc/timezone

############### SETUP ################
# This section installs system packages 
# required for your project. If you need 
# extra system packages add them here.
RUN apt-get update \
    && apt-get -y upgrade \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y \
        build-essential \
        bzip2 \
        ca-certificates \
        cargo \
        curl \
        gawk \
        git \
        gzip \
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
        locales \
        # R/4.5.2
        r-base \
        unzip \
        wget \
        zlib1g-dev \
    && apt-get clean && apt-get purge \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# Set the locale
RUN localedef -i en_US -f UTF-8 en_US.UTF-8

# Install install python/3.12 via uv
RUN cargo install --locked --version 0.10.12 --root /opt2/uv uv
ENV PATH="/opt2/uv/bin:${PATH}" \
    UV_PYTHON_INSTALL_DIR=/opt2/python \
    UV_PYTHON_BIN_DIR=/opt2/python/bin
RUN uv python install 3.12 \
    && uv venv --python 3.12 --seed /opt2/py-venv
ENV PATH="/opt2/py-venv/bin:${PATH}"
RUN uv python install 3.12 && \
    pip3 install -U pip


############### INSTALL ################
# Install proseg via cargo,
# https://github.com/dcjones/proseg
RUN mkdir -p /opt2/proseg && \
    cargo install --locked --root /opt2/proseg --version 3.2.0 proseg

# Install Merquaco via Github, there
# no release or tags, so lets checkout
# a specific commit for reproducibility,
# https://github.com/AllenInstitute/merquaco
RUN git clone https://github.com/AllenInstitute/merquaco /opt2/merquaco \
        && cd /opt2/merquaco \
        && git checkout 8a8bb1eea65a998b3da14c19c4f37211dccc1bf0 \
        && python -m pip install \
            . pandas numpy scipy "sopa[stardist]==2.1.3" stardist "tensorflow[and-cuda]" \
            tifffile "setuptools<82" "pyarrow<26" "datashader==0.19.1" \
        && python -m pip check
WORKDIR /opt2

# Install GNU which, increases compatability
# with which distros included with Debian/Rocky
# linux installations, this version of which
# includes extra options that the ubuntu version 
# does not have. The gnu verison is backwards 
# compatiable with the ubunutu version.
RUN wget -O /opt2/which.tar.gz https://ftp.gnu.org/gnu/which/which-2.21.tar.gz \
        && python -m tarfile --filter=data -e /opt2/which.tar.gz /opt2/ \
        && rm /opt2/which.tar.gz \
        && cd /opt2/which-2.21/ \
        && ./configure --prefix=/opt2/which-2.21 \
        && make \
        && make install
WORKDIR /opt2

################ POST #################
# Add Dockerfile and export important 
# environment variables
ADD Dockerfile /opt2/visium_base-0-1-0.dockerfile
RUN chmod -R a+rX /opt2
ENV PATH="/opt2/which-2.21/bin:/opt2/proseg/bin:${PATH}"
WORKDIR /data2
