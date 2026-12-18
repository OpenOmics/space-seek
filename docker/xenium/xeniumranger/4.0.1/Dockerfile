# Base image for xeniumranger:4.0.1,
# uses Ubuntu Noble
FROM ubuntu:24.04

############### ABOUT ###############
# Dependencies of xeniumranger:
# • https://www.10xgenomics.com/support/software/xenium-ranger/latest/release-notes/XR-system-requirements
# • https://www.10xgenomics.com/support/software/xenium-ranger/downloads/XR-installation
# @TLDR: 
#   • Ubuntu >= 16.04
#   • AVX capable CPU, >= 8 cores, >= 64GB RAM
LABEL maintainer=kuhnsa@nih.gov

############### ARGS ################
# xeniumranger download URL
ARG xeniumranger_URL="https://hpc.nih.gov/~OpenOmics/NIH-only/xeniumranger/xeniumranger-4.0.1.tar.gz" 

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
        curl \
        gawk \
        git \
        gzip \
        locales \
        unzip \
        wget \
        zlib1g-dev \
    && apt-get clean && apt-get purge \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# Set the locale
RUN localedef -i en_US -f UTF-8 en_US.UTF-8

############### INSTALL ################
# Install xeniumranger 4.0.1, requires a
# 10xgenomics account to download, and
# the download URL, which can be found
# on the downloads page:
# https://www.10xgenomics.com/support/software/xenium-ranger/downloads 
RUN curl -o /opt2/xeniumranger-4.0.1.tar.gz "${xeniumranger_URL}" \
        && tar -xvf /opt2/xeniumranger-4.0.1.tar.gz -C /opt2/ \
        && rm /opt2/xeniumranger-4.0.1.tar.gz 

# Install GNU which, increases compatability
# with which distros included with Debian/Rocky
# linux installations, this version of which
# includes extra options that the ubuntu version 
# does not have. The gnu verison is backwards 
# compatiable with the ubunutu version.
RUN wget --no-check-certificate -O /opt2/which.tar.gz https://ftp.gnu.org/gnu/which/which-2.21.tar.gz \
        && tar -xvf /opt2/which.tar.gz -C /opt2/ \
        && rm /opt2/which.tar.gz \
        && cd /opt2/which-2.21/ \
        && ./configure --prefix=/opt2/which-2.21 \
        && make \
        && make install
WORKDIR /opt2

################ POST #################
# Add Dockerfile and export important 
# environment variables
ADD Dockerfile /opt2/xeniumranger_4-0-1.dockerfile
RUN chmod -R a+rX /opt2
ENV PATH="/opt2/which-2.21/bin:/opt2/xeniumranger-xenium4.0:${PATH}"
WORKDIR /data2
