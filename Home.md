# EchoSRT — 字幕工作台 (v1.2.2)

**EchoSRT** 是一套高效的自动化视频翻译字幕流水线。它以 **FFmpeg + faster-whisper + LLM** 为核心引擎，提供从视频上传、媒体库扫描到字幕下载的一站式工作流方案。

---

## 核心功能

| 模块 | 能力 | 技术实现 |
|------|------|----------|
| <svg width="16" height="16" viewBox="0 0 16 16" style="vertical-align:-2px"><path d="M1.5 5.5h3l4-4v13l-4-4h-3zM11 4a5 5 0 010 8M13 1.5a9 9 0 010 13" fill="none" stroke="#5c6bc0" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>&nbsp;**音频提取** | 从视频中提取 16kHz/mono WAV，支持音轨选择与时间段裁剪 | FFmpeg (`-map`, `-ss`, `-to`) |
| <svg width="16" height="16" viewBox="0 0 16 16" style="vertical-align:-2px"><path d="M5 1.5a3 3 0 016 0v5a3 3 0 01-6 0zM3 7a5 5 0 0010 0M8 12v2.5" fill="none" stroke="#5c6bc0" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>&nbsp;**语音识别** | 本地 faster-whisper (CTranslate2) + 云端 OpenAI 兼容 API 双引擎 | `whisper_engine.py` / `api_transcribe.py` |
| <svg width="16" height="16" viewBox="0 0 16 16" style="vertical-align:-2px"><path d="M8 1.5a6.5 6.5 0 100 13 6.5 6.5 0 000-13zM1.5 8h13M8 1.5a10 4.5 0 010 13" fill="none" stroke="#5c6bc0" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>&nbsp;**字幕翻译** | LLM 异步并发翻译，支持上下文拼接防断档 | `translate.py` (asyncio + Semaphore) |
| <svg width="16" height="16" viewBox="0 0 16 16" style="vertical-align:-2px"><path d="M10 3.5a4 4 0 010 5.65L8.6 10.5M6 12.5a4 4 0 010-5.65L7.4 5.5" fill="none" stroke="#5c6bc0" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>&nbsp;**实时监控** | WebSocket 全双工通信与状态同步，流式传输进度可视化 | `ws_manager.py` |
| <svg width="16" height="16" viewBox="0 0 16 16" style="vertical-align:-2px"><path d="M1.5 5l6.5-3.5L14.5 5M1.5 5v6l6.5 3.5M14.5 5v6L8 14.5M1.5 5l6.5 3.5M14.5 5L8 8.5M8 8.5v6" fill="none" stroke="#5c6bc0" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>&nbsp;**一键部署** | 基于 Docker Compose 的标准化部署，支持 CUDA/NVIDIA GPU 加速 | `docker-compose.yml` + `Dockerfile.gpu` |

---

## <svg width="20" height="20" viewBox="0 0 16 16" style="vertical-align:-3px"><path d="M1.5 4l6.5-3 6.5 3M1.5 8l6.5 3 6.5-3M1.5 12l6.5 3 6.5-3" fill="none" stroke="#5c6bc0" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg> 技术栈一览

| 架构层 | 技术选型 |
| :--- | :--- |
| **前端** | Vue 3 + Element Plus |
| **后端** | FastAPI (Python 3.9 - 3.13) + asyncio |
| **引擎** | FFmpeg + faster-whisper (CTranslate2) + OpenAI SDK |
| **通信** | REST API + WebSocket |
| **部署** | Docker / Docker Compose + NVIDIA Container Toolkit |

---

## <svg width="20" height="20" viewBox="0 0 16 16" style="vertical-align:-3px"><path d="M4.5 2.5l9 5.5-9 5.5v-11z" fill="none" stroke="#5c6bc0" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg> 适用场景

- **个人创作者**：为 YouTube/Bilibili 视频制作高质量双语字幕
- **字幕组**：批量处理剧集，自动化提取→识别→翻译全流程
- **研究者**：语音识别模型评测、翻译质量对比
- **NAS 用户**：通过 Docker 部署在群晖/Unraid/TrueNAS 上 7×24 运行

---

## <svg width="20" height="20" viewBox="0 0 16 16" style="vertical-align:-3px"><path d="M2.5 2.5h5l2 2 2-2h2v11h-2l-2-2-2 2h-5zM8 4.5v9" fill="none" stroke="#5c6bc0" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg> 文档导航

| 章节 | 说明 |
|------|------|
| [入门指南](安装指南) | 安装、快速上手、配置详解 |
| [用户指南](音频提取) | 工作区管理、音频提取、语音识别、翻译、下载 |
| [架构设计](架构总览) | 架构全景、流水线调度、WebSocket 通信、状态管理 |
| [API 参考](RESTAPI参考) | REST API 端点文档、WebSocket 消息格式 |
| [部署运维](Docker部署) | Docker 部署、GPU 配置、NAS 指南、代理方案 |
| [开发贡献](项目结构) | 项目结构、贡献指南、更新日志 |

---

## <svg width="20" height="20" viewBox="0 0 16 16" style="vertical-align:-3px"><path d="M8.5 1.5l-5 8h3l-1 5 5-8h-3l1-5z" fill="none" stroke="#5c6bc0" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg> 快速开始

```bash
# 1. 克隆仓库
git clone https://github.com/SiVeci/EchoSRT.git
cd EchoSRT

# 2. Docker Compose 一键启动
docker compose up -d

# 3. 访问 Web UI
open http://localhost:8000
```

详细步骤请参阅 [快速上手](快速上手)。
