
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    obs-studio \
    ffmpeg \
    xvfb \
    supervisor \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /streamcloud

COPY . /streamcloud

CMD ["bash"]

