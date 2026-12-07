FROM ubuntu:26.04
LABEL maintainer="Felix Thaler <thaler@cscs.ch>"

RUN apt-get update -qq && \
    DEBIAN_FRONTEND=noninteractive apt-get install -qq -y \
        build-essential \
        ca-certificates \
        ccache \
        wget \
        git \
        tar \
        ninja-build \
        python3 \
        python3-pip \
        python3-venv \
        libboost-dev \
        cowsay && \
    ln -s /usr/games/cowsay /usr/bin/cowsay && \
    rm -rf /var/lib/apt/lists/*

ARG CMAKE_VERSION=4.5.1
RUN cd /tmp && \
    SRC="cmake-${CMAKE_VERSION}-linux-$(uname -m)" && \
    wget -q https://github.com/Kitware/CMake/releases/download/v${CMAKE_VERSION}/${SRC}.tar.gz && \
    tar xzf ${SRC}.tar.gz && \
    cp -r ${SRC}/bin ${SRC}/share /usr/local/ && \
    rm -rf /tmp/*

CMD ["/bin/bash", "-l"]
