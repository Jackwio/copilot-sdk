# Copilot Python SDK（Python 版）

透過 JSON-RPC 以程式方式控制 GitHub Copilot CLI 的 Python SDK。

> **注意：** 此 SDK 為技術預覽，可能會有破壞性變更。

## 安裝

```bash
pip install -e ".[dev]"
# or
uv pip install -e ".[dev]"
```

## 執行範例

試試互動式聊天範例（從 repo 根目錄執行）：

```bash
cd python/samples
python chat.py
```

## 快速開始

```python
import asyncio
from copilot import CopilotClient

async def main():
    # Create and start client
    client = CopilotClient()
    await client.start()

    # Create a session
    session = await client.create_session({"model": "gpt-5"})

    # Wait for response using session.idle event
    done = asyncio.Event()

    def on_event(event):
        if event.type.value == "assistant.message":
            print(event.data.content)
        elif event.type.value == "session.idle":
            done.set()

    session.on(on_event)

    # Send a message and wait for completion
    await session.send({"prompt": "What is 2+2?"})
    await done.wait()

    # Clean up
    await session.disconnect()
    await client.stop()

asyncio.run(main())
```

工作階段也支援 `async with` 內容管理器模式，方便自動清理：

```python
async with await client.create_session({"model": "gpt-5"}) as session:
    await session.send({"prompt": "What is 2+2?"})
    # session is automatically disconnected when leaving the block
```

## 功能

- ✅ 完整支援 JSON-RPC 協定
- ✅ stdio 與 TCP 傳輸
- ✅ 即時串流事件
- ✅ 透過 `get_messages()` 取得工作階段歷史
- ✅ 全面型別提示
- ✅ 原生 async/await

## API 參考

### CopilotClient

```python
from copilot import CopilotClient, SubprocessConfig

# Spawn a local CLI process (default)
client = CopilotClient()  # uses bundled CLI, stdio transport
await client.start()

session = await client.create_session({"model": "gpt-5"})

def on_event(event):
    print(f"Event: {event['type']}")

session.on(on_event)
await session.send({"prompt": "Hello!"})

# ... wait for events ...

await session.disconnect()
await client.stop()
```

```python
from copilot import CopilotClient, ExternalServerConfig

# Connect to an existing CLI server
client = CopilotClient(ExternalServerConfig(url="localhost:3000"))
```

**CopilotClient 建構子：**

```python
CopilotClient(
    config=None,        # SubprocessConfig | ExternalServerConfig | None
    *,
    auto_start=True,    # auto-start server on first use
    on_list_models=None, # custom handler for list_models()
)
```

**SubprocessConfig** — 啟動本機 CLI 行程：

- `cli_path` (str | None): CLI 可執行檔路徑（預設：內建二進位檔）
- `cli_args` (list[str]): CLI 可執行檔的額外參數
- `cwd` (str | None): CLI 行程工作目錄（預設：目前目錄）
- `use_stdio` (bool): 使用 stdio 傳輸而非 TCP（預設：True）
- `port` (int): TCP 模式的伺服器埠號（預設：0 表示隨機）
- `log_level` (str): 記錄層級（預設："info"）
- `env` (dict | None): CLI 行程環境變數
- `github_token` (str | None): 驗證用 GitHub 權杖。提供時會優先於其他驗證方式。
- `use_logged_in_user` (bool | None): 是否使用已登入使用者進行驗證（預設：True，但提供 `github_token` 時為 False）。
- `telemetry` (dict | None): CLI 行程的 OpenTelemetry 設定。提供後會啟用遙測—不需要額外旗標。詳見下方 [遙測](#遙測)。

**ExternalServerConfig** — 連線至既有 CLI 伺服器：

- `url` (str): 伺服器 URL（例如：`"localhost:8080"`、`"http://127.0.0.1:9000"` 或僅 `"8080"`）。

**SessionConfig 選項（用於 `create_session`）：**

- `model` (str): 使用的模型（"gpt-5"、"claude-sonnet-4.5" 等）。**使用自訂供應商時為必填。**
- `reasoning_effort` (str): 支援此選項的模型之推理強度（"low"、"medium"、"high"、"xhigh"）。可用 `list_models()` 檢查支援情況。
- `session_id` (str): 自訂工作階段 ID
- `tools` (list): 暴露給 CLI 的自訂工具
- `system_message` (dict): 系統訊息設定
- `streaming` (bool): 啟用串流 delta 事件
- `provider` (dict): 自訂 API 供應商設定（BYOK）。見 [自訂供應商](#自訂供應商) 章節。
- `infinite_sessions` (dict): 自動脈絡壓縮設定
- `on_user_input_request` (callable): 代理程式要求使用者輸入時的處理器（啟用 ask_user 工具）。見 [使用者輸入請求](#使用者輸入請求) 章節。
- `hooks` (dict): 工作階段生命週期事件的鉤子處理器。見 [工作階段鉤子](#工作階段鉤子) 章節。

**工作階段生命週期方法：**

```python
# Get the session currently displayed in TUI (TUI+server mode only)
session_id = await client.get_foreground_session_id()

# Request TUI to display a specific session (TUI+server mode only)
await client.set_foreground_session_id("session-123")

# Subscribe to all lifecycle events
def on_lifecycle(event):
    print(f"{event.type}: {event.sessionId}")

unsubscribe = client.on(on_lifecycle)

# Subscribe to specific event type
unsubscribe = client.on("session.foreground", lambda e: print(f"Foreground: {e.sessionId}"))

# Later, to stop receiving events:
unsubscribe()
```

**生命週期事件類型：**
- `session.created` - 建立了新的工作階段
- `session.deleted` - 工作階段已刪除
- `session.updated` - 工作階段已更新
- `session.foreground` - 工作階段成為 TUI 前景工作階段
- `session.background` - 工作階段不再是前景工作階段

### 工具

使用 `@define_tool` 裝飾器與 Pydantic 模型定義工具，並自動產生 JSON schema：

```python
from pydantic import BaseModel, Field
from copilot import CopilotClient, define_tool

class LookupIssueParams(BaseModel):
    id: str = Field(description="Issue identifier")

@define_tool(description="Fetch issue details from our tracker")
async def lookup_issue(params: LookupIssueParams) -> str:
    issue = await fetch_issue(params.id)
    return issue.summary

session = await client.create_session({
    "model": "gpt-5",
    "tools": [lookup_issue],
})
```

> **注意：** 使用 `from __future__ import annotations` 時，請在模組層級定義 Pydantic 模型（不要放在函式內）。

**低階 API（不使用 Pydantic）：**

若你偏好手動定義 schema：

```python
from copilot import CopilotClient, Tool

async def lookup_issue(invocation):
    issue_id = invocation["arguments"]["id"]
    issue = await fetch_issue(issue_id)
    return {
        "textResultForLlm": issue.summary,
        "resultType": "success",
        "sessionLog": f"Fetched issue {issue_id}",
    }

session = await client.create_session({
    "model": "gpt-5",
    "tools": [
        Tool(
            name="lookup_issue",
            description="Fetch issue details from our tracker",
            parameters={
                "type": "object",
                "properties": {
                    "id": {"type": "string", "description": "Issue identifier"},
                },
                "required": ["id"],
            },
            handler=lookup_issue,
        )
    ],
})
```

SDK 會自動處理 `tool.call`、執行你的處理器（同步或非同步），並在工具完成時回應最終結果。

#### 覆寫內建工具

如果你註冊的工具與 CLI 內建工具同名（例如 `edit_file`、`read_file`），SDK 會拋出錯誤，除非你明確設定 `overrides_built_in_tool=True`。此旗標表示你要用自訂實作取代內建工具。

```python
class EditFileParams(BaseModel):
    path: str = Field(description="File path")
    content: str = Field(description="New file content")

@define_tool(name="edit_file", description="Custom file editor with project-specific validation", overrides_built_in_tool=True)
async def edit_file(params: EditFileParams) -> str:
    # your logic
```

#### 跳過權限提示

在工具定義中設定 `skip_permission=True`，可讓工具在不觸發權限提示的情況下執行：

```python
@define_tool(name="safe_lookup", description="A read-only lookup that needs no confirmation", skip_permission=True)
async def safe_lookup(params: LookupParams) -> str:
    # your logic
```

## 影像支援

SDK 透過 `attachments` 參數支援影像附件。你可以提供檔案路徑來附加影像：

```python
await session.send({
    "prompt": "What's in this image?",
    "attachments": [
        {
            "type": "file",
            "path": "/path/to/image.jpg",
        }
    ]
})
```

支援 JPG、PNG、GIF 等常見影像格式。代理程式的 `view` 工具也可以直接從檔案系統讀取影像，因此你也可以提問：

```python
await session.send({"prompt": "What does the most recent jpg in this directory portray?"})
```

## 串流

啟用串流可在產生回應時收到助手分段內容：

```python
import asyncio
from copilot import CopilotClient

async def main():
    client = CopilotClient()
    await client.start()

    session = await client.create_session({
        "model": "gpt-5",
        "streaming": True
    })

    # Use asyncio.Event to wait for completion
    done = asyncio.Event()

    def on_event(event):
        if event.type.value == "assistant.message_delta":
            # Streaming message chunk - print incrementally
            delta = event.data.delta_content or ""
            print(delta, end="", flush=True)
        elif event.type.value == "assistant.reasoning_delta":
            # Streaming reasoning chunk (if model supports reasoning)
            delta = event.data.delta_content or ""
            print(delta, end="", flush=True)
        elif event.type.value == "assistant.message":
            # Final message - complete content
            print("\n--- Final message ---")
            print(event.data.content)
        elif event.type.value == "assistant.reasoning":
            # Final reasoning content (if model supports reasoning)
            print("--- Reasoning ---")
            print(event.data.content)
        elif event.type.value == "session.idle":
            # Session finished processing
            done.set()

    session.on(on_event)
    await session.send({"prompt": "Tell me a short story"})
    await done.wait()  # Wait for streaming to complete

    await session.disconnect()
    await client.stop()

asyncio.run(main())
```

當 `streaming=True`：

- `assistant.message_delta` 事件會包含逐步文字的 `delta_content`
- `assistant.reasoning_delta` 事件會包含推理/思維鏈的 `delta_content`（視模型而定）
- 逐步累積 `delta_content` 以建立完整回應
- 最終的 `assistant.message` 與 `assistant.reasoning` 事件會包含完整內容

注意：`assistant.message` 與 `assistant.reasoning`（最終事件）會不論串流設定皆送出。

## 無限工作階段

預設情況下，工作階段使用 **無限工作階段**，透過背景壓縮自動管理脈絡視窗限制，並將狀態持久化到工作區目錄。

```python
# Default: infinite sessions enabled with default thresholds
session = await client.create_session({"model": "gpt-5"})

# Access the workspace path for checkpoints and files
print(session.workspace_path)
# => ~/.copilot/session-state/{session_id}/

# Custom thresholds
session = await client.create_session({
    "model": "gpt-5",
    "infinite_sessions": {
        "enabled": True,
        "background_compaction_threshold": 0.80,  # Start compacting at 80% context usage
        "buffer_exhaustion_threshold": 0.95,  # Block at 95% until compaction completes
    },
})

# Disable infinite sessions
session = await client.create_session({
    "model": "gpt-5",
    "infinite_sessions": {"enabled": False},
})
```

啟用後，工作階段會發出壓縮事件：

- `session.compaction_start` - 開始背景壓縮
- `session.compaction_complete` - 壓縮完成（包含權杖數）

## 自訂供應商

SDK 支援 OpenAI 相容的自訂 API 供應商（BYOK - Bring Your Own Key），包含像 Ollama 這類本地供應商。使用自訂供應商時，必須明確指定 `model`。

**ProviderConfig 欄位：**

- `type` (str): 供應商類型 - `"openai"`、`"azure"` 或 `"anthropic"`（預設：`"openai"`）
- `base_url` (str): API endpoint URL（必填）
- `api_key` (str): API 金鑰（像 Ollama 這類本地供應商可不提供）
- `bearer_token` (str): 驗證用 Bearer token（優先於 `api_key`）
- `wire_api` (str): OpenAI/Azure 的 API 格式 - `"completions"` 或 `"responses"`（預設：`"completions"`）
- `azure` (dict): Azure 專屬選項，含 `api_version`（預設：`"2024-10-21"`）

**Ollama 範例：**

```python
session = await client.create_session({
    "model": "deepseek-coder-v2:16b",  # Required when using custom provider
    "provider": {
        "type": "openai",
        "base_url": "http://localhost:11434/v1",  # Ollama endpoint
        # api_key not required for Ollama
    },
})

await session.send({"prompt": "Hello!"})
```

**自訂 OpenAI 相容 API 範例：**

```python
import os

session = await client.create_session({
    "model": "gpt-4",
    "provider": {
        "type": "openai",
        "base_url": "https://my-api.example.com/v1",
        "api_key": os.environ["MY_API_KEY"],
    },
})
```

**Azure OpenAI 範例：**

```python
import os

session = await client.create_session({
    "model": "gpt-4",
    "provider": {
        "type": "azure",  # Must be "azure" for Azure endpoints, NOT "openai"
        "base_url": "https://my-resource.openai.azure.com",  # Just the host, no path
        "api_key": os.environ["AZURE_OPENAI_KEY"],
        "azure": {
            "api_version": "2024-10-21",
        },
    },
})
```

> **重要說明：**
> - 使用自訂供應商時，`model` 參數 **必填**。若未指定模型，SDK 會拋出錯誤。
> - Azure OpenAI endpoint（`*.openai.azure.com`）**必須** 使用 `type: "azure"`，不可使用 `type: "openai"`。
> - `base_url` 應只包含主機（例如 `https://my-resource.openai.azure.com`）。**不要** 在 URL 中加入 `/openai/v1` — SDK 會自動處理路徑建構。

## 遙測

SDK 支援 OpenTelemetry 進行分散式追蹤。提供 `telemetry` 設定即可啟用追蹤匯出與自動 W3C Trace Context 傳播。

```python
from copilot import CopilotClient, SubprocessConfig

client = CopilotClient(SubprocessConfig(
    telemetry={
        "otlp_endpoint": "http://localhost:4318",
    },
))
```

**TelemetryConfig 選項：**

- `otlp_endpoint` (str): OTLP HTTP 端點 URL
- `file_path` (str): JSON-lines 追蹤輸出檔案路徑
- `exporter_type` (str): `"otlp-http"` 或 `"file"`
- `source_name` (str): 儀表化範圍名稱
- `capture_content` (bool): 是否擷取訊息內容

追蹤脈絡（`traceparent`/`tracestate`）會在 `create_session`、`resume_session` 與 `send` 呼叫時於 SDK 與 CLI 之間自動傳播，並在 CLI 呼叫工具處理器時向內傳遞。

以遙測擴充安裝：`pip install copilot-sdk[telemetry]`（提供 `opentelemetry-api`）

## 使用者輸入請求

提供 `on_user_input_request` 處理器即可啟用 `ask_user` 工具，讓代理程式向使用者提問：

```python
async def handle_user_input(request, invocation):
    # request["question"] - The question to ask
    # request.get("choices") - Optional list of choices for multiple choice
    # request.get("allowFreeform", True) - Whether freeform input is allowed

    print(f"Agent asks: {request['question']}")
    if request.get("choices"):
        print(f"Choices: {', '.join(request['choices'])}")

    # Return the user's response
    return {
        "answer": "User's answer here",
        "wasFreeform": True,  # Whether the answer was freeform (not from choices)
    }

session = await client.create_session({
    "model": "gpt-5",
    "on_user_input_request": handle_user_input,
})
```

## 工作階段鉤子

透過在 `hooks` 設定提供處理器，掛接工作階段生命週期事件：

```python
async def on_pre_tool_use(input, invocation):
    print(f"About to run tool: {input['toolName']}")
    # Return permission decision and optionally modify args
    return {
        "permissionDecision": "allow",  # "allow", "deny", or "ask"
        "modifiedArgs": input.get("toolArgs"),  # Optionally modify tool arguments
        "additionalContext": "Extra context for the model",
    }

async def on_post_tool_use(input, invocation):
    print(f"Tool {input['toolName']} completed")
    return {
        "additionalContext": "Post-execution notes",
    }

async def on_user_prompt_submitted(input, invocation):
    print(f"User prompt: {input['prompt']}")
    return {
        "modifiedPrompt": input["prompt"],  # Optionally modify the prompt
    }

async def on_session_start(input, invocation):
    print(f"Session started from: {input['source']}")  # "startup", "resume", "new"
    return {
        "additionalContext": "Session initialization context",
    }

async def on_session_end(input, invocation):
    print(f"Session ended: {input['reason']}")

async def on_error_occurred(input, invocation):
    print(f"Error in {input['errorContext']}: {input['error']}")
    return {
        "errorHandling": "retry",  # "retry", "skip", or "abort"
    }

session = await client.create_session({
    "model": "gpt-5",
    "hooks": {
        "on_pre_tool_use": on_pre_tool_use,
        "on_post_tool_use": on_post_tool_use,
        "on_user_prompt_submitted": on_user_prompt_submitted,
        "on_session_start": on_session_start,
        "on_session_end": on_session_end,
        "on_error_occurred": on_error_occurred,
    },
})
```

**可用鉤子：**

- `on_pre_tool_use` - 在執行前攔截工具呼叫。可允許/拒絕或修改參數。
- `on_post_tool_use` - 在執行後處理工具結果。可修改結果或新增脈絡。
- `on_user_prompt_submitted` - 攔截使用者提示。在處理前可修改提示內容。
- `on_session_start` - 工作階段開始或恢復時執行邏輯。
- `on_session_end` - 工作階段結束時清理或記錄。
- `on_error_occurred` - 以重試/略過/中止策略處理錯誤。

## 需求

- Python 3.11+（或更新）
- 已安裝 GitHub Copilot CLI 並可存取
