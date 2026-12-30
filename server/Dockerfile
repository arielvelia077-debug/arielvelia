
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive
ENV DISPLAY=:99

RUN apt-get update && apt-get install -y \
    obs-studio \
    ffmpeg \
    xvfb \
    supervisor \
    ca-certificates \
    pulseaudio \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /streamcloud

COPY . /streamcloud

RUN mkdir -p /var/log/supervisor

CMD ["bash"]
