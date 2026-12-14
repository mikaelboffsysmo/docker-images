# Imagem de build do Sysmo 2FA.
# Gera Linux (AppImage/.deb) e Windows (instalador NSIS via cargo-xwin) sem instalar Rust no host.
# Base Ubuntu 22.04: glibc mais antiga, para o binário Linux rodar em distribuições mais velhas.
#
# Versão da imagem: <versão do Rust>-<revisão>, a mesma de S2FA_BUILD_IMAGE_TAG no .gitlab-ci.yml.
# Mudou este arquivo → suba a revisão (ou o Rust), publique a imagem e atualize o .gitlab-ci.yml.
FROM ubuntu:22.04

LABEL org.opencontainers.image.title="sysmo-2fa-build" \
      org.opencontainers.image.version="1.100.0-1" \
      org.opencontainers.image.description="Build do Sysmo 2FA: Rust + Tauri 2 (Linux e Windows via cargo-xwin), Node, NSIS"

ARG DEBIAN_FRONTEND=noninteractive
ARG RUST_VERSION=1.100.0
ARG NODE_MAJOR=22

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential pkg-config curl wget file ca-certificates git unzip xz-utils \
      libwebkit2gtk-4.1-dev libgtk-3-dev libayatana-appindicator3-dev librsvg2-dev \
      libxdo-dev libssl-dev libdbus-1-dev \
      nsis lld llvm clang \
      xdg-utils fuse libfuse2 \
    && rm -rf /var/lib/apt/lists/*

# Node.js (frontend + Tauri CLI via npm)
RUN curl -fsSL https://deb.nodesource.com/setup_${NODE_MAJOR}.x | bash - \
    && apt-get install -y --no-install-recommends nodejs \
    && rm -rf /var/lib/apt/lists/*

# Rust
ENV RUSTUP_HOME=/usr/local/rustup \
    PATH=/usr/local/cargo/bin:/usr/lib/llvm-14/bin:$PATH
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \
      | CARGO_HOME=/usr/local/cargo sh -s -- -y --profile minimal --default-toolchain ${RUST_VERSION} \
    && CARGO_HOME=/usr/local/cargo rustup component add clippy rustfmt \
    && CARGO_HOME=/usr/local/cargo rustup target add x86_64-pc-windows-msvc \
    && CARGO_HOME=/usr/local/cargo cargo install --locked cargo-xwin cargo-audit cargo-deny \
    && rm -rf /usr/local/cargo/registry /usr/local/cargo/git \
    && chmod -R a+rX /usr/local/cargo /usr/local/rustup

# NSIS recente (o 3.08 do Ubuntu 22.04 não tem os includes que o instalador do Tauri usa).
# Compila só o makensis para Linux e usa os dados (Stubs, Plugins, Include) do pacote oficial.
ARG NSIS_VERSION=3.11
# SHA-256 dos arquivos oficiais (MD5 conferidos com o RSS do projeto NSIS no SourceForge em
# 03/12/2026: zip b7c063bee3afc8127dca0fd64c4e22ce, src 63bdc1b7676c96486532c98c0b4d2fb5).
ARG NSIS_ZIP_SHA256=c7d27f780ddb6cffb4730138cd1591e841f4b7edb155856901cdf5f214394fa1
ARG NSIS_SRC_SHA256=19e72062676ebdc67c11dc032ba80b979cdbffd3886c60b04bb442cdd401ff4b
RUN apt-get update && apt-get install -y --no-install-recommends scons zlib1g-dev bzip2 \
    && rm -rf /var/lib/apt/lists/* \
    && apt-get purge -y nsis nsis-common || true
RUN set -eux; cd /tmp; \
    base="https://downloads.sourceforge.net/project/nsis/NSIS%203/${NSIS_VERSION}"; \
    curl -fsSL -o src.tar.bz2 "$base/nsis-${NSIS_VERSION}-src.tar.bz2"; \
    curl -fsSL -o nsis.zip "$base/nsis-${NSIS_VERSION}.zip"; \
    echo "${NSIS_SRC_SHA256}  src.tar.bz2" | sha256sum -c -; \
    echo "${NSIS_ZIP_SHA256}  nsis.zip" | sha256sum -c -; \
    tar xjf src.tar.bz2; unzip -q nsis.zip; \
    cd "nsis-${NSIS_VERSION}-src"; \
    scons -j4 SKIPSTUBS=all SKIPPLUGINS=all SKIPUTILS=all SKIPMISC=all NSIS_CONFIG_CONST_DATA_PATH=no makensis >/dev/null; \
    mkdir -p /opt/nsis; cp -r "/tmp/nsis-${NSIS_VERSION}/." /opt/nsis/; \
    mkdir -p /opt/nsis/Bin; cp build/urelease/makensis/makensis /opt/nsis/Bin/makensis; \
    printf '#!/bin/sh\nexec /opt/nsis/Bin/makensis "$@"\n' > /usr/local/bin/makensis; chmod 755 /usr/local/bin/makensis; \
    chmod -R a+rX /opt/nsis; cd /; rm -rf /tmp/*; \
    makensis -VERSION

# Caches (registry do cargo, SDK do Windows, npm) ficam num diretório montado do host.
ENV CARGO_HOME=/cache/cargo \
    XWIN_CACHE_DIR=/cache/xwin \
    npm_config_cache=/cache/npm \
    APPIMAGE_EXTRACT_AND_RUN=1 \
    HOME=/tmp/home

WORKDIR /work
