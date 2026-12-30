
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

CMD ["bash", "-lc", "mkdir -p /root/.config/obs-studio/basic/scenes && cp /streamcloud/server/obs/untitled.json /root/.config/obs-studio/basic/scenes/untitled.json && Xvfb :99 -screen 0 1920x1080x24 & sleep 3 && obs --collection untitled --profile Untitled --disable-shutdown-check"]
