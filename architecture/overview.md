# 🏗️ 架构总览

EchoSRT 采用**单进程异步架构**，以 FastAPI 为 Web 框架，通过 `asyncio.Queue` 驱动三级流水线，前端使用 Vue 3 (基于 CDN 全局引入的零构建方案) 和 Element Plus 构建，通过 WebSocket 全双工通信接收实时进度。

---

## 系统拓扑

```
┌─────────────────────────────────────────────┐
│  🖥️ Vue 3 + Element Plus (frontend/)        │
│  状态管理 │ 组件交互 │ API通信 │ WebSocket    │
└──────────────────┬──────────────────────────┘
                   ⬇
┌─────────────────────────────────────────────┐
│  ⚙️ FastAPI 应用 (app.py)                    │
│                                             │
│  1. API 路由层 (api/routers/)                │
│     config / tasks / ws                     │
│                                             │
│  2. 业务服务层 (api/services/)               │
│     config_service / dispatcher_service     │
│     workspace_svc                           │
│                                             │
│  3. 共享状态 (api/state.py)                  │
│     asyncio.Queue x3 / global_tasks_status  │
│     global_downloading_models               │
│                                             │
│  4. Worker 车间 (api/workers/)               │
│     extract / transcribe / translate         │
│                                             │
│  5. 核心引擎 (core/)                         │
│     audio_extractor / whisper_engine        │
│     translate.py / srt_formatter            │
│     api_transcribe (云端 ASR)               │
└──────────────────┬──────────────────────────┘
                   ⬇
┌─────────────────────────────────────────────┐
│  📁 文件系统 (workspace/)                    │
│  └── {task_id}/                             │
│      ├── video.mp4    (用户上传原始视频)      │
│      ├── audio.wav    (提取的音频流)          │
│      ├── original.srt (语音识别输出)          │
│      └── translated.srt (LLM 翻译输出)       │
└─────────────────────────────────────────────┘
```</div>

---

## 层级职责

| 层级 | 路径 | 职责 |
|------|------|------|
| **路由层** | `api/routers/` | 接收 HTTP 请求，参数校验，调用服务层 |
| **服务层** | `api/services/` | 业务逻辑编排：配置持久化、任务分发、工作区操作 |
| **状态层** | `api/state.py` | 全局共享数据结构：三个 `asyncio.Queue` + 两个 Dict |
| **Worker 层** | `api/workers/` | 守护协程，消费队列，驱动 `core/` 引擎 |
| **核心引擎** | `core/` | 纯 Python 模块：FFmpeg、faster-whisper、OpenAI API 翻译 |
| **前端** | `frontend/` | 基于 Vue 3 + Element Plus (CDN) 零构建方案，通过 WebSocket 全双工通信 |

---

## 数据流向

```
🎬 用户上传视频
      ⬇
🌐 POST /api/tasks  ───▶  用户指定 steps: ["extract", "transcribe", "translate"]
      ⬇
🚦 dispatcher_service  ───▶  路径消毒 + 防重复 + 代理测试 ➔ 推入 q_extract
      ⬇
🎵 worker_extract  ───▶  消费 q_extract ➔ FFmpeg 提取音频 ➔ 推入 q_transcribe
      ⬇
📝 worker_transcribe  ───▶  消费 q_transcribe ➔ 引擎分支 (本地/云端) ➔ 推入 q_translate
      ⬇
🌍 worker_translate  ───▶  消费 q_translate ➔ LLM API 翻译 ➔ completed

  📡 WebSocket 全局进度广播：
     以上每一步状态的扭转，均会同步通过 api/ws_manager.py 向前端推送实时进度。
```</div>

---

## 关键设计决策

<details>
<summary><b>1. 单进程多协程 vs 多进程</b></summary>

EchoSRT 选择 **单进程 + asyncio 协程** 而非 Celery/RQ 等多进程方案：

- **CPU 密集操作**（Whisper 推理）通过 `loop.run_in_executor()` 跑在线程池中，释放 GIL 后 Python 线程可并行（C 扩展）
- **I/O 密集操作**（LLM API 调用）天生适合 async/await
- 部署简单：一条 `python app.py` 即可，无需额外的 broker/worker 进程
- 配置热加载：全局 Dict 共享状态，无需序列化到 Redis
</details>

<details>
<summary><b>2. 队列驱动的流水线</b></summary>

三个 `asyncio.Queue` 构成无锁生产者-消费者模型：

```python
# api/state.py
q_extract = asyncio.Queue()      # extract worker → transcribe worker
q_transcribe = asyncio.Queue()   # transcribe worker → translate worker
q_translate = asyncio.Queue()    # translate worker → 完成
```

每个 Worker 是独立的守护协程，通过 `queue.task_done()` 标记完成，支持优雅关闭。
</details>

<details>
<summary><b>3. 基于 Vue 3 的前端无构建方案</b></summary>

EchoSRT 的前端采用 Vue 3 和 Element Plus 构建，通过 CDN 全局引入，实现了原生无构建方案。

好处：极简部署、免安装 Node.js、开箱即用，通过 `app.py` 直接作为静态资源伺服。
</details>

<details>
<summary><b>4. 静态文件服务与前端挂载</b></summary>

`app.py` 中通过 `Mount` 将 `/` 路径挂载到 `frontend/` 目录：

```python
app.mount("/", StaticFiles(directory="frontend", html=True), name="frontend")
```

`html=True` 使 404 请求回退到 `index.html`，支持前端单页应用。
</details>

---

## 启动模式

EchoSRT 通过 `app.py` 启动 FastAPI 服务与后台 Worker 管道，支持多任务并发与 Web UI，共享 `core/` 引擎层。

```
app.py ──启动──▶ uvicorn(app, port=8000)
    │
    ├── 1. 初始化 workspace/ 目录
    ├── 2. 加载 config.json（若存在）
    ├── 3. 启动 Worker 守护协程 × 3（后台任务车间）
    └── 4. 开始监听 HTTP 请求
```

详见 [流水线引擎](./pipeline) 和 [状态管理](./state-management)。
