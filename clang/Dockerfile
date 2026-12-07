ARG REPOSITORY
ARG BASE
FROM ${REPOSITORY}:${BASE}
LABEL maintainer="Felix Thaler <thaler@cscs.ch>"

ARG CLANG_VERSION
ENV CLANG_VERSION=${CLANG_VERSION}

# versions not packaged by Ubuntu come from apt.llvm.org
RUN . /etc/os-release && \
    apt-get update -qq && \
    if ! apt-cache show clang-${CLANG_VERSION} > /dev/null 2>&1; then \
        wget -qO /etc/apt/keyrings/apt.llvm.org.asc https://apt.llvm.org/llvm-snapshot.gpg.key && \
        echo "deb [signed-by=/etc/apt/keyrings/apt.llvm.org.asc] https://apt.llvm.org/${VERSION_CODENAME}/ llvm-toolchain-${VERSION_CODENAME}-${CLANG_VERSION} main" > /etc/apt/sources.list.d/llvm.list && \
        apt-get update -qq; \
    fi && \
    DEBIAN_FRONTEND=noninteractive apt-get install -qq -y clang-${CLANG_VERSION} libomp-${CLANG_VERSION}-dev && \
    rm -rf /var/lib/apt/lists/*

ENV CXX=clang++-${CLANG_VERSION} CC=clang-${CLANG_VERSION} CUDAHOSTCXX=clang++-${CLANG_VERSION}
