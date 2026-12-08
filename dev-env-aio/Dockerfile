FROM ghcr.io/astral-sh/uv:latest AS uv
FROM node:24-slim AS node24
FROM node:26-slim AS node26
FROM eclipse-temurin:8-jdk AS temurin8
FROM eclipse-temurin:25-jdk AS temurin25
FROM mysql:8.4 AS mysql

FROM debian:trixie-slim AS downloads
ARG TARGETARCH
RUN --mount=type=cache,id=downloads-apt-cache-${TARGETARCH},target=/var/cache/apt,sharing=locked \
    --mount=type=cache,id=downloads-apt-lists-${TARGETARCH},target=/var/lib/apt,sharing=locked \
    rm -f /etc/apt/apt.conf.d/docker-clean \
    && sed -i \
        -e 's|https\?://deb.debian.org|https://mirrors.aliyun.com|g' \
        -e 's|https\?://security.debian.org|https://mirrors.aliyun.com|g' \
        /etc/apt/sources.list.d/debian.sources \
    && echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache \
    && apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        tar \
        unzip

FROM downloads AS tools
ARG TARGETARCH
ARG TOOLS_CACHE_BUST
ARG TOOL_RELEASE_BASE_URL=https://github.com/ravenmk2
RUN --mount=type=cache,id=tools-${TARGETARCH},target=/var/cache/dev-env-aio-tools,sharing=locked \
    set -eu; \
    echo "Resolving latest tool releases: ${TOOLS_CACHE_BUST:-cache not busted}"; \
    case "$TARGETARCH" in \
        amd64|arm64) ;; \
        *) echo "Unsupported architecture: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    cache=/var/cache/dev-env-aio-tools; \
    mkdir -p /out; \
    for project in muxcat barista; do \
        tag="$(curl -fsSL --retry 5 -o /dev/null -w '%{url_effective}' "https://github.com/ravenmk2/${project}/releases/latest")"; \
        tag="${tag##*/}"; \
        version="${tag#v}"; \
        case "$project" in \
            muxcat) asset="muxcat_${version}_linux_${TARGETARCH}.tar.gz" ;; \
            barista) asset="barista-${tag}-linux-${TARGETARCH}.tar.gz" ;; \
        esac; \
        base="${TOOL_RELEASE_BASE_URL}/${project}/releases/download/${tag}"; \
        archive="${cache}/${asset}"; \
        checksums="${cache}/${project}-${tag}-checksums.txt"; \
        if [ ! -f "$archive" ]; then \
            curl -fsSL --retry 5 -o "${archive}.tmp" "$base/$asset"; \
            mv "${archive}.tmp" "$archive"; \
        fi; \
        if [ ! -f "$checksums" ]; then \
            curl -fsSL --retry 5 -o "${checksums}.tmp" "$base/checksums.txt"; \
            mv "${checksums}.tmp" "$checksums"; \
        fi; \
        (cd "$cache" && grep -F "  $asset" "$checksums" | sha256sum -c -); \
        tar -xzf "$archive" -C /out "$project"; \
    done

FROM downloads AS mat
ARG TARGETARCH
ARG MAT_DOWNLOAD_BASE_URL=https://download.eclipse.org/mat
RUN --mount=type=cache,id=mat-1.17.0-${TARGETARCH},target=/var/cache/dev-env-aio-mat,sharing=locked \
    set -eu; \
    case "$TARGETARCH" in \
        amd64) mat_arch=x86_64 ;; \
        arm64) mat_arch=aarch64 ;; \
        *) echo "Unsupported architecture: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    archive=/var/cache/dev-env-aio-mat/MemoryAnalyzer-1.17.0.20260601-linux.gtk.${mat_arch}.zip; \
    if [ ! -f "$archive" ]; then \
        curl -fsSL --retry 5 -o "${archive}.tmp" \
            "${MAT_DOWNLOAD_BASE_URL}/1.17.0/rcp/MemoryAnalyzer-1.17.0.20260601-linux.gtk.${mat_arch}.zip"; \
        mv "${archive}.tmp" "$archive"; \
    fi; \
    mkdir /out; \
    unzip -q "$archive" -d /out; \
    mv /out/mat /out/eclipse-mat; \
    chmod +x /out/eclipse-mat/MemoryAnalyzer /out/eclipse-mat/ParseHeapDump.sh

FROM downloads AS maven
ARG MAVEN_VERSION=3.10.2
ARG MAVEN_SHA512=57d2db6b37e7582119137ade544557bba741b29e62109ef81539a2bdfd6d0e641fdd5d8edb014af1816d0510deac6fac8f347433b3a1aa36316ba85aa77b8119
RUN --mount=type=cache,id=maven-${MAVEN_VERSION},target=/var/cache/dev-env-aio-maven,sharing=locked \
    set -eu; \
    cache=/var/cache/dev-env-aio-maven; \
    asset="apache-maven-${MAVEN_VERSION}-bin.tar.gz"; \
    archive="${cache}/${asset}"; \
    if [ ! -f "$archive" ]; then \
        curl -fsSL --retry 5 -o "${archive}.tmp" \
            "https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/${MAVEN_VERSION}/${asset}"; \
        mv "${archive}.tmp" "$archive"; \
    fi; \
    (cd "$cache" && echo "${MAVEN_SHA512}  ${asset}" | sha512sum -c -); \
    mkdir /out; \
    tar -xzf "$archive" -C /out; \
    mv "/out/apache-maven-${MAVEN_VERSION}" /out/maven

FROM downloads AS gradle
ARG GRADLE_VERSION=9.9.3
ARG GRADLE_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
ARG GRADLE_DOWNLOAD_BASE_URL=https://services.gradle.org/distributions
RUN --mount=type=cache,id=gradle-${GRADLE_VERSION},target=/var/cache/dev-env-aio-gradle,sharing=locked \
    set -eu; \
    cache=/var/cache/dev-env-aio-gradle; \
    asset="gradle-${GRADLE_VERSION}-bin.zip"; \
    archive="${cache}/${asset}"; \
    if [ ! -f "$archive" ]; then \
        curl -fsSL --retry 5 -o "${archive}.tmp" \
            "${GRADLE_DOWNLOAD_BASE_URL}/${asset}"; \
        mv "${archive}.tmp" "$archive"; \
    fi; \
    (cd "$cache" && echo "${GRADLE_SHA256}  ${asset}" | sha256sum -c -); \
    mkdir /out; \
    unzip -q "$archive" -d /out; \
    mv "/out/gradle-${GRADLE_VERSION}" /out/gradle

FROM python:3.15-slim
ARG TARGETARCH

RUN --mount=type=cache,id=runtime-apt-cache-${TARGETARCH},target=/var/cache/apt,sharing=locked \
    --mount=type=cache,id=runtime-apt-lists-${TARGETARCH},target=/var/lib/apt,sharing=locked \
    rm -f /etc/apt/apt.conf.d/docker-clean \
    && sed -i \
        -e 's|https\?://deb.debian.org|https://mirrors.aliyun.com|g' \
        -e 's|https\?://security.debian.org|https://mirrors.aliyun.com|g' \
        /etc/apt/sources.list.d/debian.sources \
    && echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache \
    && apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        bash-completion \
        binutils \
        build-essential \
        ca-certificates \
        curl \
        dnsutils \
        fd-find \
        ffmpeg \
        fontconfig \
        fzf \
        git \
        git-lfs \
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
    && git lfs install --system

COPY --from=mat /out/eclipse-mat /opt/eclipse-mat
COPY --from=maven /out/maven /opt/maven
COPY --from=gradle /out/gradle /opt/gradle
COPY --from=mysql /usr/bin/mysql /opt/mysql-client/bin/mysql
COPY --from=temurin8 /opt/java/openjdk/ /opt/temurin-8/
COPY --from=temurin25 /opt/java/openjdk/ /opt/temurin-25/
COPY --from=node24 /usr/local/ /opt/node-24/
COPY --from=node26 /usr/local/ /opt/node-26/
COPY --from=uv /uv /uvx /usr/local/bin/
COPY --from=tools /out/muxcat /out/barista /usr/local/bin/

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
    MAVEN_HOME=/opt/maven \
    GRADLE_HOME=/opt/gradle \
    NODE_HOME=/opt/node-26 \
    PATH=/opt/maven/bin:/opt/gradle/bin:/opt/node-26/bin:/opt/temurin-25/bin:/usr/local/bin:/usr/local/sbin:/usr/sbin:/usr/bin:/sbin:/bin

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
    mvn --version; \
    gradle --version; \
    git lfs version; \
    git config --system --get filter.lfs.process; \
    ffmpeg -version; \
    ffprobe -version; \
    mysql --version; \
    muxcat --version; \
    barista --version; \
    test -x /opt/eclipse-mat/MemoryAnalyzer; \
    test -x /opt/eclipse-mat/ParseHeapDump.sh

WORKDIR /workspace
