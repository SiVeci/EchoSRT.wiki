# <img src="icons/globe.svg" width="20" height="20" style="vertical-align:-3px"> LLM 翻译

EchoSRT 集成 LLM（大语言模型）实现字幕翻译，支持任意 OpenAI 兼容的 Chat Completions API，将 `original.srt` 翻译为目标语言并输出 `translated.srt`。翻译引擎支持异步并发批量处理，可在保持字幕时间轴完整的前提下高效翻译长视频字幕。

---

## 翻译架构

```mermaid
flowchart TD
    Input(["⇩ 输入:<br/>original.srt"]) --> Main

    subgraph Module ["◈ core/translate.py"]
        direction TB
        Main["⚡ run_llm_translation()<br/>(核心调度函数)"]
        
        Step1["✎ parse_srt()<br/>解析 SRT 为独立字幕块"]
        Step2["↻ translate_batch()<br/>异步并发翻译单个批次"]
        Step3["▶ asyncio.gather()<br/>N 个 Worker 并行处理"]
        
        Main --- Step1
        Main --- Step2
        Main --- Step3
    end

    Main --> Output(["⇧ 输出:<br/>translated.srt"])

    Models[/"✦ 支持模型:<br/>OpenAI / DeepSeek / Claude / Ollama / ..."/] -. "调用 API" .-> Step2
        LocalEngine[/"✺ 本地引擎:<br/>llama.cpp (GGUF)"/] -.-> GLock{{"🔒 gpu_lock<br/>显存互斥"}}
        GLock -. "排队获取" .-> Step2
        WhisperLocal[/"✎ 本地 Whisper<br/>优先占用"/] -. "优先级更高" .-> GLock

        style Input fill:#f4f4f4,stroke:#666,stroke-width:2px
        style Output fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
        style Module fill:#f6f8fa,stroke:#d1d5da,stroke-width:2px
        style Main fill:#e6f3ff,stroke:#0366d6,stroke-width:2px
        style Models fill:#fff8e1,stroke:#ffb300,stroke-width:2px
        style LocalEngine fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
        style GLock fill:#ffebee,stroke:#d32f2f,stroke-width:2px
        style WhisperLocal fill:#fff8e1,stroke:#ffb300,stroke-width:2px
    ```

    ## 翻译流程详解

    ### 第一阶段：SRT 解析

    每个元素是一个完整的 SRT 块（序号 + 时间轴 + 文本）。系统会自动处理换行符并清洗 DeepSeek R1 等模型的思考标签。

    ### 第二阶段：分批与上下文注入

    系统会将字幕分批发送给大模型，并自动注入上一批的结尾作为上下文参考，以确保翻译的连贯性。

    ### 第三阶段：异步并发翻译

    通过 `Semaphore` 严格控制并发数，防止触发 API 限流。对于本地模型，翻译请求会被有序下发至本地推理引擎。

    ## 翻译引擎选择 (v1.3.0)

    EchoSRT 现在支持两种翻译模式，可在“翻译设置”面板顶部的 **引擎类型** 中切换。

    ### 1. API 模式 (云端 API)

    支持任何实现 `/v1/chat/completions` 端点的服务。

    | 参数 | 说明 |
    |------|------|
    | `API Base URL` | 兼容 OpenAI 格式的接口地址。 |
    | `API Key` | 您的 API 访问密钥。 |
    | `Model Name` | 模型名称（如 gpt-4o, deepseek-chat）。支持点击刷新图标自动拉取。 |
    | `并发请求数` | 同时进行的翻译请求数。注意不要超过 API 提供商的限制。 |

    ### 2. 本地模式 (Local llama.cpp)

    使用 `llama-cpp-python` 驱动本地 GGUF 模型，无需网络连接，完全隐私。

    | 参数 | 说明 |
    |------|------|
    | `模型路径` | `.gguf` 模型文件的绝对路径。 |
    | `GPU 层数` | 卸载到 GPU 的层数。显存足够时建议设为 -1 (全部卸载)。 |
    | `上下文窗口` | 模型处理的最大 Token 数（如 4096, 8192）。 |
    | `空闲卸载` | 任务结束后多长时间自动释放显存（秒）。 |

    ### GPU 显存互斥机制 (v1.3.0)

    当同时使用**本地 Whisper 识别**和**本地 LLM 翻译**时，两者共享同一块 GPU 显存。EchoSRT 通过以下机制防止 OOM：

    1. **显存互斥锁** (`gpu_lock`)：识别和翻译任务通过 `asyncio.Lock` 串行使用 GPU。
    2. **识别优先调度**：翻译任务在获取锁前，会检查是否有本地 ASR 任务在等待/执行中，如有则主动退让。
    3. **UNLOAD 指令**：翻译任务获取锁后，向 Whisper 子进程发送卸载指令，等待显存释放确认后再加载 LLM。
    4. **配置开关**：在"全局设置" → `vram_mutual_exclusion` 控制是否启用（默认开启）。

    > **注意**：如果只使用云端 API 模式（不涉及本地 GPU 推理），此机制不会触发。

    ## 兼容的 LLM 服务 (API 模式)

点击方案选择器右侧的“设置”按钮，可以执行以下操作：
- **新增方案**：克隆当前配置。
- **重命名**：为当前配置取一个直观的名字。
- **删除**：移除不再使用的配置。

## 兼容的 LLM 服务

任何实现 `/v1/chat/completions` 端点的服务均可使用：
- OpenAI 官方
- DeepSeek
- SiliconFlow
- Groq / OpenRouter
- 本地自建 (Ollama / vLLM)

## 最佳实践

1. **翻译质量**：优先选择强模型（如 DeepSeek-V3），批次大小设为 50 左右。
2. **翻译速度**：对于低延迟服务（如 Groq），可适当增加并发数至 5-8。
3. **格式修复**：如果发现模型输出了多余的 Markdown 代码块，系统会自动进行清洗。

## 故障排除

- **429 报错**：触发了 API 限流，请减小并发请求数。
- **401 报错**：API Key 无效或过期。
- **500 报错**：服务商端异常，请尝试切换至备用方案。