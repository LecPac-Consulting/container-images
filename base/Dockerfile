ARG UBUNTU_VERSION=24.04
FROM ubuntu:${UBUNTU_VERSION}

RUN groupadd -g 1001 user && \
    useradd -m -s /bin/bash -u 1001 -g 1001 user 

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    ca-certificates \
    jq \
    nano \
    bash \
    curl \
    screen \
    p7zip-full \
    unzip \
    rsync \
    python3 \
    python3-pip \
    python3-venv \
    && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

USER 1001
