ARG REPOSITORY
ARG BASE
FROM ${REPOSITORY}:${BASE}
LABEL maintainer="Felix Thaler <thaler@cscs.ch>"

ARG CUDA_VERSION
ENV CUDA_VERSION=${CUDA_VERSION}

RUN . /etc/os-release && \
    REPO="ubuntu$(echo ${VERSION_ID} | tr -d .)/$(uname -m | sed 's/aarch64/sbsa/')" && \
    wget -q https://developer.download.nvidia.com/compute/cuda/repos/${REPO}/cuda-keyring_1.1-1_all.deb && \
    dpkg -i cuda-keyring_1.1-1_all.deb && \
    rm cuda-keyring_1.1-1_all.deb && \
    CUDA_VERSION_DASH=$(echo ${CUDA_VERSION} | sed 's/\./-/g') && \
    apt-get update -qq && \
    DEBIAN_FRONTEND=noninteractive apt-get install -qq -y cuda-minimal-build-${CUDA_VERSION_DASH} libcurand-dev-${CUDA_VERSION_DASH} && \
    rm -rf /var/lib/apt/lists/*

ENV CUDACXX=/usr/local/cuda-${CUDA_VERSION}/bin/nvcc CUDAHOSTCXX=${CXX}
