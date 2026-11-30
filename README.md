# wyoming-faster-whisper-funasr

Home Assistant 本地 STT（语音转文字）服务：基于 [OHF-Voice/wyoming-faster-whisper](https://github.com/OHF-Voice/wyoming-faster-whisper)，在官方 Dockerfile 基础上**额外打包 FunASR（SenseVoiceSmall）后端**，走标准 **Wyoming 协议**。

中文识别最强、完全离线、CPU 即可（Intel N100 上 10 秒音频约 0.1~0.5 秒）。

## 架构

镜像构建源是 fork 仓库 [lxg20082008/wyoming-faster-whisper](https://github.com/lxg20082008/wyoming-faster-whisper)（真相源，含 funasr 改动 + release tag），本仓库只负责把 fork 的代码打成 Docker 镜像：

```
上游 OHF-Voice/wyoming-faster-whisper   ← PR #160 待合并
        ↑ fork
lxg20082008/wyoming-faster-whisper      ← 真相源（funasr + release tag）
        ↑ checkout（本仓库 build.yml）
wyoming-faster-whisper-funasr           ← 本仓库，构建 imno9999/... 镜像
```

## 为什么需要这个仓库

官方标准镜像 `rhasspy/wyoming-whisper` 的 Dockerfile extras 缺 `funasr`（实测 `import funasr` 报 `ModuleNotFoundError`，静默回退 faster-whisper）；含 funasr 的 `ghcr.io/home-assistant/app-whisper` 是加载项专用（entrypoint `/init`，依赖 Supervisor），纯 docker 跑不了。

已在 fork 仓库的 Dockerfile extras 补上 `funasr`，并向上游提交 [PR #160](https://github.com/OHF-Voice/wyoming-faster-whisper/pull/160)。PR 合并前，由本仓库基于 fork 代码构建镜像；PR 合并 + 上游发新 release 后，可直接改用官方镜像 `rhasspy/wyoming-whisper`，本仓库与 fork 仓库一起退役。

## 镜像

镜像 tag 与上游 release tag 一致：

| tag | 说明 |
| --- | --- |
| `latest` | 最新 |
| `v3.9.1` 等 | 与上游 release tag 一一对应 |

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
      - ./data:/data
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

## 自动构建

- **build.yml**：push main 构建 `latest`；push tag（如 `v3.9.1`）构建对应版本 + `latest`，代码源 checkout fork 仓库。
- **sync-fork-release.yml**：每小时检测 fork 仓库最新 release，发现新 tag 就用 `SYNC_PAT` 在本仓库打同名 tag，自动触发对应版本构建。

## 手动 build

```bash
git clone https://github.com/lxg20082008/wyoming-faster-whisper.git
cd wyoming-faster-whisper
docker build -t wyoming-faster-whisper-funasr:latest .
```
