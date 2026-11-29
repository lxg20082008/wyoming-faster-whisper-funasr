# wyoming-faster-whisper-funasr

Home Assistant 本地 STT（语音转文字）服务：基于 [OHF-Voice/wyoming-faster-whisper](https://github.com/OHF-Voice/wyoming-faster-whisper)，在官方 Dockerfile 基础上**额外打包 FunASR（SenseVoiceSmall）后端**，走标准 **Wyoming 协议**。

中文识别最强、完全离线、CPU 即可（Intel N100 上 10 秒音频约 0.1~0.5 秒）。

## 为什么需要这个仓库

官方标准镜像 `rhasspy/wyoming-whisper` 的 Dockerfile extras 缺 `funasr`（实测 `import funasr` 报 `ModuleNotFoundError`，静默回退 faster-whisper）；含 funasr 的 `ghcr.io/home-assistant/app-whisper` 是加载项专用（entrypoint `/init`，依赖 Supervisor），纯 docker 跑不了。故本仓库在官方 Dockerfile 的 extras 里补上 `funasr`，并用 GitHub Actions 自动 build 发布到 Docker Hub。

## 镜像

```
imno9999/wyoming-faster-whisper-funasr:latest
```

## 快速开始（docker compose）

```yaml
services:
  wyoming-stt:
    image: imno9999/wyoming-faster-whisper-funasr:latest
    container_name: wyoming-stt
    restart: unless-stopped
    network_mode: host
    volumes:
      - /opt/docker/wyoming-stt:/data
    command: ["--stt-library", "funasr", "--language", "zh"]
```

```bash
docker compose up -d
docker logs -f wyoming-stt   # 首次从 HuggingFace 下载 SenseVoiceSmall（约 900MB）
```

`docker ps` 显示 `healthy` 即就绪。

## HA 侧配置

1. 设置 → 设备与服务 → 添加集成 → **Wyoming Protocol** → 主机 `127.0.0.1`、端口 `10300`。
1. 设置 → 语音助手 → 语音小助手 → 编辑 → **语音转文字（STT）** 选 Wyoming STT。

## 手动 build

```bash
docker build -t wyoming-faster-whisper-funasr:3.9.1 .
```
