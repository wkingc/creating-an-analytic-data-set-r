FROM rocker/r-ver:4.6.2

RUN apt-get update && apt-get install -y --no-install-recommends \
        git openssh-client ripgrep sudo cmake libuv1-dev pandoc \
        libfontconfig1-dev libfreetype6-dev libfribidi-dev libharfbuzz-dev \
        libjpeg-dev libpng-dev libtiff-dev libxml2-dev fonts-dejavu-core \
    && rm -rf /var/lib/apt/lists/*

RUN /rocker_scripts/install_quarto.sh 1.10.18 && quarto --version

RUN useradd --create-home --shell /bin/bash vscode \
    && echo 'vscode ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/vscode \
    && chmod 0440 /etc/sudoers.d/vscode
USER vscode
ENV RENV_PATHS_ROOT=/home/vscode/.cache/renv \
    RENV_PATHS_LIBRARY=/home/vscode/renv-library

# Give the mounted package cache the same ownership as the container user.
RUN mkdir -p "$RENV_PATHS_ROOT"
