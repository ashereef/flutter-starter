FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    curl git unzip xz-utils zip libglu1-mesa wget \
    ca-certificates chromium-browser \
    && rm -rf /var/lib/apt/lists/*

ENV CHROME_EXECUTABLE=/usr/bin/chromium-browser

ARG USERNAME=vscode
ARG USER_UID=1000
ARG USER_GID=$USER_UID

RUN groupadd --gid $USER_GID $USERNAME \
    && useradd --uid $USER_UID --gid $USER_GID -m $USERNAME \
    && apt-get update \
    && apt-get install -y sudo \
    && echo $USERNAME ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME \
    && rm -rf /var/lib/apt/lists/*

USER $USERNAME
WORKDIR /home/$USERNAME

RUN git clone https://github.com/flutter/flutter.git -b stable /home/$USERNAME/flutter

ENV PATH="/home/$USERNAME/flutter/bin:/home/$USERNAME/flutter/bin/cache/dart-sdk/bin:${PATH}"

RUN flutter precache --web \
    && flutter config --enable-web \
    && flutter config --no-analytics \
    && dart --disable-analytics

RUN flutter doctor -v

WORKDIR /workspaces
