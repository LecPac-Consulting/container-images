ARG BASE_TAG=stable
FROM ghcr.io/lecpac-consulting/container-images/base:${BASE_TAG}

USER root

RUN apt-get update && \
    apt-get install -y --no-install-recommends cryptsetup mdadm xfsprogs fio && \
    rm -rf /var/lib/apt/lists/*

USER 1001
