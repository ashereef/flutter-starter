FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    curl git unzip xz-utils zip wget \
    ca-certificates sudo \
    && rm -rf /var/lib/apt/lists/*

# Use the existing ubuntu user (UID/GID 1000)
RUN echo "ubuntu ALL=(root) NOPASSWD:ALL" > /etc/sudoers.d/ubuntu \
    && chmod 0440 /etc/sudoers.d/ubuntu

USER ubuntu
WORKDIR /home/ubuntu

RUN git clone https://github.com/flutter/flutter.git -b stable /home/ubuntu/flutter

ENV PATH="/home/ubuntu/flutter/bin:/home/ubuntu/flutter/bin/cache/dart-sdk/bin:${PATH}"

RUN flutter precache --web \
    && flutter config --enable-web \
    && flutter config --no-analytics \
    && dart --disable-analytics

RUN flutter doctor -v

WORKDIR /workspaces
