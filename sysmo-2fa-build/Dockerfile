# Imagem de build do Sysmo 2FA.
# Gera Linux (AppImage/.deb) e Windows (instalador NSIS via cargo-xwin) sem instalar Rust no host.
# Base Ubuntu 22.04: glibc mais antiga, para o binário Linux rodar em distribuições mais velhas.
#
# Versão da imagem: <versão do Rust>-<revisão>, a mesma de S2FA_BUILD_IMAGE_TAG no .gitlab-ci.yml.
# Mudou este arquivo → suba a revisão (ou o Rust), publique a imagem e atualize o .gitlab-ci.yml.
FROM ubuntu:22.04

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

# Ferramentas que o Tauri usa para montar o AppImage, fixadas na imagem: o Tauri baixa o plugin de
# uma release "continuous" que o upstream substitui sem aviso. Aqui cada arquivo é conferido pelo
# SHA-256 oficial (o que o GitHub publica no próprio asset) e copiado para o cache do Tauri pelo
# scripts/ci/build.sh, então o Tauri não baixa nada. Atualizar = trocar URL/hash aqui (revisando a
# versão nova), publicar nova tag da imagem e atualizar scripts/tauri-tools.sha256.
ARG TAURI_TOOLS_SRC=https://github.com
ARG APPRUN_SHA256=f30140a43a0a59e46db21bdefdf749b9e9f2c6946e92afabbacf98b8ae73fb4f
ARG LINUXDEPLOY_SHA256=36a2d7e274d12e1050d0e9ecfe11d339ed54720b2bec464c286d53f8b07f5c62
# linuxdeploy-plugin-appimage, build "continuous" publicada em 01/12/2026 (Actions run 46669275166).
ARG LINUXDEPLOY_PLUGIN_APPIMAGE_SHA256=31e9f25d8f6169cd27cf443facf36232f95a47dd890b007adcda375cacc1b098
RUN set -eux; mkdir -p /opt/tauri-tools; cd /opt/tauri-tools; \
    curl -fsSL -o AppRun-x86_64 "$TAURI_TOOLS_SRC/tauri-apps/binary-releases/releases/download/apprun-old/AppRun-x86_64"; \
    curl -fsSL -o linuxdeploy-07333c6-x86_64.AppImage "$TAURI_TOOLS_SRC/tauri-apps/binary-releases/releases/download/linuxdeploy-07333c6/linuxdeploy-x86_64.AppImage"; \
    curl -fsSL -o linuxdeploy-plugin-appimage.AppImage "$TAURI_TOOLS_SRC/linuxdeploy/linuxdeploy-plugin-appimage/releases/download/continuous/linuxdeploy-plugin-appimage-x86_64.AppImage"; \
    printf '%s  %s\n' \
      "$APPRUN_SHA256" AppRun-x86_64 \
      "$LINUXDEPLOY_SHA256" linuxdeploy-07333c6-x86_64.AppImage \
      "$LINUXDEPLOY_PLUGIN_APPIMAGE_SHA256" linuxdeploy-plugin-appimage.AppImage | sha256sum -c -; \
    # Mesmo ajuste que o Tauri faz ao baixar: zera a marca "AI\x02" (bytes 8-10) do linuxdeploy,
    # para ele rodar sem FUSE. O resultado é o hash revisado em scripts/tauri-tools.sha256.
    dd if=/dev/zero of=linuxdeploy-07333c6-x86_64.AppImage bs=1 seek=8 count=3 conv=notrunc 2>/dev/null; \
    chmod 755 /opt/tauri-tools/*

# Caches (registry do cargo, SDK do Windows, npm) ficam num diretório montado do host.
ENV CARGO_HOME=/cache/cargo \
    XWIN_CACHE_DIR=/cache/xwin \
    npm_config_cache=/cache/npm \
    APPIMAGE_EXTRACT_AND_RUN=1 \
    HOME=/tmp/home

WORKDIR /work

# Versão da imagem no fim: trocar só a versão não refaz as camadas de cima.
LABEL org.opencontainers.image.title="sysmo-2fa-build" \
      org.opencontainers.image.version="1.100.0-2" \
      org.opencontainers.image.description="Build do Sysmo 2FA: Rust + Tauri 2 (Linux e Windows via cargo-xwin), Node, NSIS"
