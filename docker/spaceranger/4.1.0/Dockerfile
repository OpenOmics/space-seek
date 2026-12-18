# Base image for spaceranger:4.1.0,
# uses Ubuntu Noble
FROM ubuntu:24.04

############### ABOUT ###############
# Depedencies of spaceranger:
# • https://www.10xgenomics.com/support/software/space-ranger/downloads/space-ranger-system-requirements
# • https://www.10xgenomics.com/support/software/space-ranger/downloads/space-ranger-installation
# @TLDR: 
#   • Ubuntu >= 18.04
#   • AVX capable CPU, >= 8 cores, >= 64GB RAM
#   • spaceranger mkfastq requires bcl2fastq2 (v2.20 or later),
#     this is NOT installed in this dockerfile since we do not
#     need to run spaceranger mkfastq.
#      •  https://emea.support.illumina.com/downloads/bcl2fastq-conversion-software-v2-20.html   
LABEL maintainer=kuhnsa@nih.gov

############### ARGS ################
# Spaceranger download URL
ARG SPACERANGER_URL="https://hpc.nih.gov/~OpenOmics/NIH-only/spaceranger/spaceranger-4.1.0.tar.gz" 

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
# Install spaceranger 4.1.0, requires a
# 10xgenomics account to download, and
# the download URL, which can be found
# on the downloads page:
# https://www.10xgenomics.com/support/software/space-ranger/downloads 
RUN curl -o /opt2/spaceranger-4.1.0.tar.gz "${SPACERANGER_URL}" \
        && tar -xvf /opt2/spaceranger-4.1.0.tar.gz -C /opt2/ \
        && rm /opt2/spaceranger-4.1.0.tar.gz 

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
ADD Dockerfile /opt2/spaceranger_4-1-0.dockerfile
RUN chmod -R a+rX /opt2
ENV PATH="/opt2/which-2.21/bin:/opt2/spaceranger-4.1.0:${PATH}"
WORKDIR /data2
