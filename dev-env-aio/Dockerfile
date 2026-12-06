FROM ghcr.io/astral-sh/uv:latest AS uv
FROM node:24-slim AS node24
FROM node:26-slim AS node26
FROM eclipse-temurin:8-jdk AS temurin8
FROM eclipse-temurin:25-jdk AS temurin25
FROM mysql:8.4 AS mysql

FROM debian:trixie-slim AS downloads
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        tar \
        unzip \
    && rm -rf /var/lib/apt/lists/*

FROM downloads AS tools
ARG TARGETARCH
ARG TOOLS_CACHE_BUST
WORKDIR /tmp/tools
RUN set -eu; \
    echo "Resolving latest tool releases: ${TOOLS_CACHE_BUST:-cache not busted}"; \
    case "$TARGETARCH" in \
        amd64|arm64) ;; \
        *) echo "Unsupported architecture: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    mkdir -p /out; \
    for project in muxcat barista; do \
        tag="$(curl -fsSL --retry 5 -o /dev/null -w '%{url_effective}' "https://github.com/ravenmk2/${project}/releases/latest")"; \
        tag="${tag##*/}"; \
        version="${tag#v}"; \
        case "$project" in \
            muxcat) asset="muxcat_${version}_linux_${TARGETARCH}.tar.gz" ;; \
            barista) asset="barista-${tag}-linux-${TARGETARCH}.tar.gz" ;; \
        esac; \
        base="https://github.com/ravenmk2/${project}/releases/download/${tag}"; \
        curl -fsSL --retry 5 -o "$asset" "$base/$asset"; \
        curl -fsSL --retry 5 -o "${project}-checksums.txt" "$base/checksums.txt"; \
        grep -F "  $asset" "${project}-checksums.txt" | sha256sum -c -; \
        tar -xzf "$asset" -C /out "$project"; \
    done

FROM downloads AS mat
ARG TARGETARCH
RUN set -eu; \
    case "$TARGETARCH" in \
        amd64) mat_arch=x86_64 ;; \
        arm64) mat_arch=aarch64 ;; \
        *) echo "Unsupported architecture: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    curl -fsSL --retry 5 -o /tmp/mat.zip \
        "https://download.eclipse.org/mat/1.17.0/rcp/MemoryAnalyzer-1.17.0.20260601-linux.gtk.${mat_arch}.zip"; \
    mkdir /out; \
    unzip -q /tmp/mat.zip -d /out; \
    mv /out/mat /out/eclipse-mat; \
    chmod +x /out/eclipse-mat/MemoryAnalyzer /out/eclipse-mat/ParseHeapDump.sh; \
    rm /tmp/mat.zip

FROM python:3.15-slim

RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        bash-completion \
        binutils \
        build-essential \
        ca-certificates \
        curl \
        dnsutils \
        fd-find \
        fontconfig \
        fzf \
        git \
        htop \
        iproute2 \
        jq \
        less \
        libatomic1 \
        libgtk-3-0t64 \
        libncurses6 \
        libssl3t64 \
        libstdc++6 \
        libtinfo6 \
        netcat-openbsd \
        openssh-client \
        p11-kit \
        pkg-config \
        procps \
        ripgrep \
        tree \
        tzdata \
        unzip \
        vim \
        wget \
        xz-utils \
        zip \
    && rm -rf /var/lib/apt/lists/*

COPY --from=uv /uv /uvx /usr/local/bin/
COPY --from=node24 /usr/local/ /opt/node-24/
COPY --from=node26 /usr/local/ /opt/node-26/
COPY --from=temurin8 /opt/java/openjdk/ /opt/temurin-8/
COPY --from=temurin25 /opt/java/openjdk/ /opt/temurin-25/
COPY --from=mysql /usr/bin/mysql /opt/mysql-client/bin/mysql
COPY --from=tools /out/muxcat /usr/local/bin/muxcat
COPY --from=tools /out/barista /usr/local/bin/barista
COPY --from=mat /out/eclipse-mat /opt/eclipse-mat

RUN set -eu; \
    for version in 24 26; do \
        rm -f "/opt/node-${version}/bin/docker-entrypoint.sh" \
            "/opt/node-${version}/bin/yarn" \
            "/opt/node-${version}/bin/yarnpkg"; \
        ln -sfn node "/opt/node-${version}/bin/nodejs"; \
    done; \
    ln -s /opt/mysql-client/bin/mysql /usr/local/bin/mysql; \
    ln -s /usr/bin/fdfind /usr/local/bin/fd

COPY --chmod=755 mat mat-parse dev-env-init /usr/local/bin/

ENV JAVA_HOME=/opt/temurin-25 \
    NODE_HOME=/opt/node-26 \
    PATH=/opt/node-26/bin:/opt/temurin-25/bin:/usr/local/bin:/usr/local/sbin:/usr/sbin:/usr/bin:/sbin:/bin

RUN set -eu; \
    python --version; \
    uv --version; \
    uvx --version; \
    node --version; \
    npm --version; \
    /opt/node-24/bin/node --version; \
    PATH="/opt/node-24/bin:$PATH" /opt/node-24/bin/npm --version; \
    java --version; \
    javac --version; \
    /opt/temurin-8/bin/java -version; \
    mysql --version; \
    muxcat --version; \
    barista --version; \
    test -x /opt/eclipse-mat/MemoryAnalyzer; \
    test -x /opt/eclipse-mat/ParseHeapDump.sh

WORKDIR /workspace
