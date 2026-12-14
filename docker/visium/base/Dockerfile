# Base image for spaceranger visium
# subworkflow, uses Ubuntu Resolute
FROM ubuntu:26.04

############### ABOUT ###############
# Overview of depedencies:
# • R (apt-get, 4.5.2)
# • Python (via uv via cargo, 3.12)
# Python packages are installed in the
# QC and segmentation images derived
# from this base.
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
RUN python -m pip install --upgrade pip


############### INSTALL ################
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
ENV PATH="/opt2/which-2.21/bin:${PATH}"
WORKDIR /data2
