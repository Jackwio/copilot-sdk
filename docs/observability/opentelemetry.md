# Copilot SDK 的 OpenTelemetry 儀表化

本指南說明如何在你的 Copilot SDK 應用程式加入 OpenTelemetry 追蹤。

## 內建遙測支援

SDK 內建支援在 CLI 行程上設定 OpenTelemetry，並在 SDK 與 CLI 之間傳播 W3C Trace Context。建立用戶端時提供 `TelemetryConfig` 以啟用：

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

<!-- docs-validate: skip -->
```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient({
  telemetry: {
    otlpEndpoint: "http://localhost:4318",
  },
});
```

</details>

<details>
<summary><strong>Python</strong></summary>

<!-- docs-validate: skip -->
```python
from copilot import CopilotClient, SubprocessConfig

client = CopilotClient(SubprocessConfig(
    telemetry={
        "otlp_endpoint": "http://localhost:4318",
    },
))
```

</details>

<details>
<summary><strong>Go</strong></summary>

<!-- docs-validate: skip -->
```go
client, err := copilot.NewClient(copilot.ClientOptions{
    Telemetry: &copilot.TelemetryConfig{
        OTLPEndpoint: "http://localhost:4318",
    },
})
```

</details>

<details>
<summary><strong>.NET</strong></summary>

<!-- docs-validate: skip -->
```csharp
var client = new CopilotClient(new CopilotClientOptions
{
    Telemetry = new TelemetryConfig
    {
        OtlpEndpoint = "http://localhost:4318",
    },
});
```

</details>

### TelemetryConfig 選項

| 選項 | Node.js | Python | Go | .NET | 說明 |
|---|---|---|---|---|---|
| OTLP 端點 | `otlpEndpoint` | `otlp_endpoint` | `OTLPEndpoint` | `OtlpEndpoint` | OTLP HTTP 端點 URL |
| 檔案路徑 | `filePath` | `file_path` | `FilePath` | `FilePath` | JSON Lines 追蹤輸出的檔案路徑 |
| 匯出器類型 | `exporterType` | `exporter_type` | `ExporterType` | `ExporterType` | `"otlp-http"` 或 `"file"` |
| 來源名稱 | `sourceName` | `source_name` | `SourceName` | `SourceName` | 儀表化範圍名稱 |
| 擷取內容 | `captureContent` | `capture_content` | `CaptureContent` | `CaptureContent` | 是否擷取訊息內容 |

### 追蹤脈絡傳播

> **多數使用者不需要這段。** 上方的 `TelemetryConfig` 足以收集 CLI 的追蹤資訊。本節的追蹤脈絡傳播屬於 **進階功能**，適用於自行建立 OpenTelemetry span，並希望與 CLI 的 span 出現在 **同一條分散式追蹤** 的應用程式。

SDK 可在 JSON-RPC 負載上傳播 W3C Trace Context（`traceparent`/`tracestate`），讓你的應用程式 span 與 CLI 的 span 串在同一條分散式追蹤中。這在你想看到「處理工具呼叫」的 span 嵌在 CLI 的「執行工具」span 之下，或讓 SDK 呼叫成為你的請求處理 span 子節點時很有用。

#### SDK → CLI（出站）

對於 **Node.js**，請在用戶端選項提供 `onGetTraceContext` 回呼。這只在你的應用程式已使用 `@opentelemetry/api` 且你想把 span 與 CLI 的 span 連結時才需要。SDK 會在 `session.create`、`session.resume`、`session.send` RPC 前呼叫此回呼：

<!-- docs-validate: skip -->
```typescript
import { CopilotClient } from "@github/copilot-sdk";
import { propagation, context } from "@opentelemetry/api";

const client = new CopilotClient({
  telemetry: { otlpEndpoint: "http://localhost:4318" },
  onGetTraceContext: () => {
    const carrier: Record<string, string> = {};
    propagation.inject(context.active(), carrier);
    return carrier; // { traceparent: "00-...", tracestate: "..." }
  },
});
```

對於 **Python**、**Go** 與 **.NET**，當各自的 OpenTelemetry/Activity API 設定完成後，追蹤脈絡會自動注入，不需額外回呼。

#### CLI → SDK（入站）

當 CLI 呼叫工具處理器時，CLI span 的 `traceparent` 與 `tracestate` 會在所有語言中提供：

- **Go**：`ToolInvocation.TraceContext` 欄位是已還原追蹤的 `context.Context`，可直接作為 span 的 parent。
- **Python**：透過 `trace_context()` 在處理器周圍自動還原脈絡，子 span 會自動成為 CLI span 的子節點。
- **.NET**：透過 `RestoreTraceContext()` 自動還原脈絡，子 `Activity` 會自動成為 CLI span 的子節點。
- **Node.js**：SDK 沒有 OpenTelemetry 相依套件，`traceparent` 與 `tracestate` 會以原始字串形式放在 `ToolInvocation` 物件上；需要時請手動還原脈絡：

<!-- docs-validate: skip -->
```typescript
import { propagation, context, trace } from "@opentelemetry/api";

session.registerTool(myTool, async (args, invocation) => {
  // Restore the CLI's trace context as the active context
  const carrier = {
    traceparent: invocation.traceparent,
    tracestate: invocation.tracestate,
  };
  const parentCtx = propagation.extract(context.active(), carrier);

  // Create a child span under the CLI's span
  const tracer = trace.getTracer("my-app");
  return context.with(parentCtx, () =>
    tracer.startActiveSpan("my-tool", async (span) => {
      try {
        const result = await doWork(args);
        return result;
      } finally {
        span.end();
      }
    })
  );
});
```

### 各語言相依套件

| 語言 | 相依套件 | 備註 |
|---|---|---|
| Node.js | — | 無相依套件；出站傳播請提供 `onGetTraceContext` 回呼 |
| Python | `opentelemetry-api` | 以 `pip install copilot-sdk[telemetry]` 安裝 |
| Go | `go.opentelemetry.io/otel` | 必要相依套件 |
| .NET | — | 使用內建 `System.Diagnostics.Activity` |

## 應用程式層級儀表化

本指南剩餘部分示範如何依 GenAI 語意慣例，在 SDK 操作周圍加入你自己的 OpenTelemetry span。這與上方的 `TelemetryConfig` 互補 — 你可以同時使用。

## 概覽

Copilot SDK 會在代理處理請求期間送出工作階段事件。你可以把這些事件轉成 OpenTelemetry span 與屬性，遵循 [OpenTelemetry GenAI Semantic Conventions v1.34.0](https://opentelemetry.io/docs/specs/semconv/gen-ai/) 的語意慣例。

## 安裝

```bash
pip install opentelemetry-sdk opentelemetry-api
```

若要輸出到觀測後端：

```bash
# Console output
pip install opentelemetry-sdk

# Azure Monitor
pip install azure-monitor-opentelemetry

# OTLP (Jaeger, Prometheus, etc.)
pip install opentelemetry-exporter-otlp
```

## 基本設定

### 1. 初始化 OpenTelemetry

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor, ConsoleSpanExporter

# Setup tracer provider
tracer_provider = TracerProvider()
trace.set_tracer_provider(tracer_provider)

# Add exporter (console example)
span_exporter = ConsoleSpanExporter()
tracer_provider.add_span_processor(SimpleSpanProcessor(span_exporter))

# Get a tracer
tracer = trace.get_tracer(__name__)
```

### 2. 在代理作業周圍建立 Span

```python
from copilot import CopilotClient, PermissionHandler
from copilot.generated.session_events import SessionEventType
from opentelemetry import trace, context
from opentelemetry.trace import SpanKind

# Initialize client and start the CLI server
client = CopilotClient()
await client.start()

tracer = trace.get_tracer(__name__)

# Create a span for the agent invocation
span_attrs = {
    "gen_ai.operation.name": "invoke_agent",
    "gen_ai.provider.name": "github.copilot",
    "gen_ai.agent.name": "my-agent",
    "gen_ai.request.model": "gpt-5",
}

span = tracer.start_span(
    name="invoke_agent my-agent",
    kind=SpanKind.CLIENT,
    attributes=span_attrs
)
token = context.attach(trace.set_span_in_context(span))

try:
    # Create a session (model is set here, not on the client)
    session = await client.create_session({
        "model": "gpt-5",
        "on_permission_request": PermissionHandler.approve_all,
    })

    # Subscribe to events via callback
    def handle_event(event):
        if event.type == SessionEventType.ASSISTANT_USAGE:
            if event.data.model:
                span.set_attribute("gen_ai.response.model", event.data.model)

    unsubscribe = session.on(handle_event)

    # Send a message (returns a message ID)
    await session.send({"prompt": "Hello, world!"})

    # Or send and wait for the session to become idle
    response = await session.send_and_wait({"prompt": "Hello, world!"})
finally:
    context.detach(token)
    span.end()
    await client.stop()
```

## Copilot SDK 事件到 GenAI 屬性對照

Copilot SDK 會在代理執行期間送出 `SessionEventType` 事件。使用 `session.on(handler)` 訂閱事件，該方法會回傳取消訂閱的函式。以下示範如何把事件對應到 GenAI 語意慣例屬性：

### 核心工作階段事件

| SessionEventType | GenAI 屬性 | 說明 |
|------------------|------------------|-------------|
| `SESSION_START` | - | 工作階段初始化（標記 span 開始） |
| `SESSION_IDLE` | - | 工作階段完成（標記 span 結束） |
| `SESSION_ERROR` | `error.type`, `error.message` | 發生錯誤 |

### 助理事件

| SessionEventType | GenAI 屬性 | 說明 |
|------------------|------------------|-------------|
| `ASSISTANT_TURN_START` | - | 助理開始處理 |
| `ASSISTANT_TURN_END` | - | 助理完成處理 |
| `ASSISTANT_MESSAGE` | `gen_ai.output.messages` (event) | 完整內容的最終助理訊息 |
| `ASSISTANT_MESSAGE_DELTA` | - | 串流訊息片段（可選追蹤） |
| `ASSISTANT_USAGE` | `gen_ai.usage.input_tokens`<br>`gen_ai.usage.output_tokens`<br>`gen_ai.response.model` | 權杖使用量與模型資訊 |
| `ASSISTANT_REASONING` | - | 推理內容（可選追蹤） |
| `ASSISTANT_INTENT` | - | 助理理解的意圖 |

### 工具執行事件

| SessionEventType | GenAI 屬性 / Span | 說明 |
|------------------|-------------------------|-------------|
| `TOOL_EXECUTION_START` | 建立子 span：<br>- `gen_ai.tool.name`<br>- `gen_ai.tool.call.id`<br>- `gen_ai.operation.name`: `execute_tool`<br>- `gen_ai.tool.call.arguments`（需明確啟用） | 工具執行開始 |
| `TOOL_EXECUTION_COMPLETE` | 在子 span 上：<br>- `gen_ai.tool.call.result`（需明確啟用）<br>- `error.type`（若失敗）<br>結束子 span | 工具執行完成 |
| `TOOL_EXECUTION_PARTIAL_RESULT` | - | 串流工具結果 |

### 模型與脈絡事件

| SessionEventType | GenAI 屬性 | 說明 |
|------------------|------------------|-------------|
| `SESSION_MODEL_CHANGE` | `gen_ai.request.model` | 工作階段中的模型變更 |
| `SESSION_CONTEXT_CHANGED` | - | 脈絡視窗變更 |
| `SESSION_TRUNCATION` | - | 脈絡被截斷 |

## 詳細事件對照範例

### ASSISTANT_USAGE 事件

收到 `ASSISTANT_USAGE` 事件時，擷取權杖使用量：

```python
from copilot.generated.session_events import SessionEventType

def handle_usage(event):
    if event.type == SessionEventType.ASSISTANT_USAGE:
        data = event.data
        if data.model:
            span.set_attribute("gen_ai.response.model", data.model)
        if data.input_tokens is not None:
            span.set_attribute("gen_ai.usage.input_tokens", int(data.input_tokens))
        if data.output_tokens is not None:
            span.set_attribute("gen_ai.usage.output_tokens", int(data.output_tokens))

unsubscribe = session.on(handle_usage)
await session.send({"prompt": "Hello"})
```

**事件資料結構：**
<!-- docs-validate: hidden -->
```python
from dataclasses import dataclass

@dataclass
class Usage:
    input_tokens: float
    output_tokens: float
    cache_read_tokens: float
    cache_write_tokens: float
```
<!-- /docs-validate: hidden -->
```python
@dataclass
class Usage:
    input_tokens: float
    output_tokens: float
    cache_read_tokens: float
    cache_write_tokens: float
```

**對應到 GenAI 屬性：**
- `input_tokens` → `gen_ai.usage.input_tokens`
- `output_tokens` → `gen_ai.usage.output_tokens`
- 回應模型 → `gen_ai.response.model`

### TOOL_EXECUTION_START / COMPLETE 事件

為每次工具執行建立子 span：

```python
from opentelemetry.trace import SpanKind
import json

# Dictionary to track active tool spans
tool_spans = {}

def handle_tool_events(event):
    data = event.data

    if event.type == SessionEventType.TOOL_EXECUTION_START and data:
        call_id = data.tool_call_id or str(uuid.uuid4())
        tool_name = data.tool_name or "unknown"

        tool_attrs = {
            "gen_ai.tool.name": tool_name,
            "gen_ai.operation.name": "execute_tool",
        }

        if call_id:
            tool_attrs["gen_ai.tool.call.id"] = call_id

        # Optional: include tool arguments (may contain sensitive data)
        if data.arguments is not None:
            try:
                tool_attrs["gen_ai.tool.call.arguments"] = json.dumps(data.arguments)
            except Exception:
                tool_attrs["gen_ai.tool.call.arguments"] = str(data.arguments)

        tool_span = tracer.start_span(
            name=f"execute_tool {tool_name}",
            kind=SpanKind.CLIENT,
            attributes=tool_attrs
        )
        tool_token = context.attach(trace.set_span_in_context(tool_span))
        tool_spans[call_id] = (tool_span, tool_token)

    elif event.type == SessionEventType.TOOL_EXECUTION_COMPLETE and data:
        call_id = data.tool_call_id
        entry = tool_spans.pop(call_id, None) if call_id else None

        if entry:
            tool_span, tool_token = entry

            # Optional: include tool result (may contain sensitive data)
            if data.result is not None:
                try:
                    result_str = json.dumps(data.result)
                except Exception:
                    result_str = str(data.result)
                # Truncate to 512 chars to avoid huge spans
                tool_span.set_attribute("gen_ai.tool.call.result", result_str[:512])

            # Mark as error if tool failed
            if hasattr(data, "success") and data.success is False:
                tool_span.set_attribute("error.type", "tool_error")

            context.detach(tool_token)
            tool_span.end()

unsubscribe = session.on(handle_tool_events)
await session.send({"prompt": "What's the weather?"})
```

**工具事件資料：**
- `tool_call_id` → `gen_ai.tool.call.id`
- `tool_name` → `gen_ai.tool.name`
- `arguments` → `gen_ai.tool.call.arguments`（需明確啟用）
- `result` → `gen_ai.tool.call.result`（需明確啟用）

### ASSISTANT_MESSAGE 事件

把最終訊息記錄為 span event：

```python
def handle_message(event):
    if event.type == SessionEventType.ASSISTANT_MESSAGE and event.data:
        if event.data.content:
            # Add as a span event (opt-in for content recording)
            span.add_event(
                "gen_ai.output.messages",
                attributes={
                    "gen_ai.event.content": json.dumps({
                        "role": "assistant",
                        "content": event.data.content
                    })
                }
            )

unsubscribe = session.on(handle_message)
await session.send({"prompt": "Tell me a joke"})
```

## 完整範例

```python
import asyncio
import json
import uuid
from copilot import CopilotClient, PermissionHandler
from copilot.generated.session_events import SessionEventType
from opentelemetry import trace, context
from opentelemetry.trace import SpanKind
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor, ConsoleSpanExporter

# Setup OpenTelemetry
tracer_provider = TracerProvider()
trace.set_tracer_provider(tracer_provider)
tracer_provider.add_span_processor(SimpleSpanProcessor(ConsoleSpanExporter()))
tracer = trace.get_tracer(__name__)

async def invoke_agent(prompt: str):
    """Invoke agent with full OpenTelemetry instrumentation."""

    # Create main span
    span_attrs = {
        "gen_ai.operation.name": "invoke_agent",
        "gen_ai.provider.name": "github.copilot",
        "gen_ai.agent.name": "example-agent",
        "gen_ai.request.model": "gpt-5",
    }

    span = tracer.start_span(
        name="invoke_agent example-agent",
        kind=SpanKind.CLIENT,
        attributes=span_attrs
    )
    token = context.attach(trace.set_span_in_context(span))
    tool_spans = {}

    try:
        client = CopilotClient()
        await client.start()

        session = await client.create_session({
            "model": "gpt-5",
            "on_permission_request": PermissionHandler.approve_all,
        })

        # Subscribe to events via callback
        def handle_event(event):
            data = event.data

            # Handle usage events
            if event.type == SessionEventType.ASSISTANT_USAGE and data:
                if data.model:
                    span.set_attribute("gen_ai.response.model", data.model)
                if data.input_tokens is not None:
                    span.set_attribute("gen_ai.usage.input_tokens", int(data.input_tokens))
                if data.output_tokens is not None:
                    span.set_attribute("gen_ai.usage.output_tokens", int(data.output_tokens))

            # Handle tool execution
            elif event.type == SessionEventType.TOOL_EXECUTION_START and data:
                call_id = data.tool_call_id or str(uuid.uuid4())
                tool_name = data.tool_name or "unknown"

                tool_attrs = {
                    "gen_ai.tool.name": tool_name,
                    "gen_ai.operation.name": "execute_tool",
                    "gen_ai.tool.call.id": call_id,
                }

                tool_span = tracer.start_span(
                    name=f"execute_tool {tool_name}",
                    kind=SpanKind.CLIENT,
                    attributes=tool_attrs
                )
                tool_token = context.attach(trace.set_span_in_context(tool_span))
                tool_spans[call_id] = (tool_span, tool_token)

            elif event.type == SessionEventType.TOOL_EXECUTION_COMPLETE and data:
                call_id = data.tool_call_id
                entry = tool_spans.pop(call_id, None) if call_id else None
                if entry:
                    tool_span, tool_token = entry
                    context.detach(tool_token)
                    tool_span.end()

            # Capture final message
            elif event.type == SessionEventType.ASSISTANT_MESSAGE and data:
                if data.content:
                    print(f"Assistant: {data.content}")

        unsubscribe = session.on(handle_event)

        # Send message and wait for completion
        response = await session.send_and_wait({"prompt": prompt})

        span.set_attribute("gen_ai.response.finish_reasons", ["stop"])
        unsubscribe()

    except Exception as e:
        span.set_attribute("error.type", type(e).__name__)
        raise
    finally:
        # Clean up any unclosed tool spans
        for call_id, (tool_span, tool_token) in tool_spans.items():
            tool_span.set_attribute("error.type", "stream_aborted")
            context.detach(tool_token)
            tool_span.end()

        context.detach(token)
        span.end()
        await client.stop()

# Run
asyncio.run(invoke_agent("What's 2+2?"))
```

## 必要的 Span 屬性

依 OpenTelemetry GenAI 語意慣例規範，下列屬性 **必須** 出現在代理呼叫 span：

| 屬性 | 說明 | 範例 |
|-----------|-------------|---------|
| `gen_ai.operation.name` | 操作類型 | `invoke_agent`, `chat`, `execute_tool` |
| `gen_ai.provider.name` | 供應者識別 | `github.copilot` |
| `gen_ai.request.model` | 請求使用的模型 | `gpt-5`, `gpt-4.1` |

## 建議的 Span 屬性

為了更好的可觀測性，建議加入下列屬性：

| 屬性 | 說明 |
|-----------|-------------|
| `gen_ai.agent.id` | 代理唯一識別碼 |
| `gen_ai.agent.name` | 人類可讀的代理名稱 |
| `gen_ai.response.model` | 回應實際使用的模型 |
| `gen_ai.usage.input_tokens` | 消耗的輸入權杖 |
| `gen_ai.usage.output_tokens` | 產生的輸出權杖 |
| `gen_ai.response.finish_reasons` | 完成原因（例如 `"stop"`） |

## 內容記錄

記錄訊息內容與工具引數/結果是 **可選** 的，且可能包含敏感資料，請採用明確啟用。

### 環境變數控制

```bash
# Enable content recording
export OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true
```

### 執行階段檢查

<!-- docs-validate: hidden -->
```python
import os
from typing import Any

span: Any = None
event: Any = None

def should_record_content():
    return os.getenv("OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT", "false").lower() == "true"

if should_record_content() and event.data.content:
    span.add_event("gen_ai.output.messages", ...)
```
<!-- /docs-validate: hidden -->
```python
import os

def should_record_content():
    return os.getenv("OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT", "false").lower() == "true"

# Only add content if enabled
if should_record_content() and event.data.content:
    span.add_event("gen_ai.output.messages", ...)
```

## MCP（Model Context Protocol）工具慣例

對於 MCP 工具，請依 [OpenTelemetry MCP 語意慣例](https://opentelemetry.io/docs/specs/semconv/gen-ai/mcp/) 補充下列屬性：

<!-- docs-validate: hidden -->
```python
from typing import Any

data: Any = None
session: Any = None

tool_attrs = {
    "mcp.method.name": "tools/call",
    "mcp.server.name": data.mcp_server_name,
    "mcp.session.id": session.session_id,
    "gen_ai.tool.name": data.mcp_tool_name,
    "gen_ai.operation.name": "execute_tool",
    "network.transport": "pipe",
}
```
<!-- /docs-validate: hidden -->
```python
tool_attrs = {
    # Required
    "mcp.method.name": "tools/call",
    
    # Recommended
    "mcp.server.name": data.mcp_server_name,
    "mcp.session.id": session.session_id,
    
    # GenAI attributes
    "gen_ai.tool.name": data.mcp_tool_name,
    "gen_ai.operation.name": "execute_tool",
    "network.transport": "pipe",  # Copilot SDK uses stdio
}
```

## Span 命名慣例

請遵循以下 span 命名模式：

| 操作 | Span 命名模式 | 範例 |
|-----------|-------------------|---------|
| 代理呼叫 | `invoke_agent {agent_name}` | `invoke_agent weather-bot` |
| 對話 | `chat` | `chat` |
| 工具執行 | `execute_tool {tool_name}` | `execute_tool fetch_weather` |
| MCP 工具 | `tools/call {tool_name}` | `tools/call read_file` |

## 指標

你也可以輸出權杖使用量與操作耗時的指標：

```python
from opentelemetry import metrics
from opentelemetry.sdk.metrics import MeterProvider
from opentelemetry.sdk.metrics.export import ConsoleMetricExporter, PeriodicExportingMetricReader

# Setup metrics
reader = PeriodicExportingMetricReader(ConsoleMetricExporter())
provider = MeterProvider(metric_readers=[reader])
metrics.set_meter_provider(provider)

meter = metrics.get_meter(__name__)

# Create metrics
operation_duration = meter.create_histogram(
    name="gen_ai.client.operation.duration",
    description="Duration of GenAI operations",
    unit="ms"
)

token_usage = meter.create_counter(
    name="gen_ai.client.token.usage",
    description="Token usage count"
)

# Record metrics
operation_duration.record(123.45, attributes={
    "gen_ai.operation.name": "invoke_agent",
    "gen_ai.request.model": "gpt-5",
})

token_usage.add(150, attributes={
    "gen_ai.token.type": "input",
    "gen_ai.operation.name": "invoke_agent",
})
```

## Azure Monitor 整合

若要在正式環境使用 Azure Monitor 進行可觀測性：

```python
from azure.monitor.opentelemetry import configure_azure_monitor

# Enable Azure Monitor
connection_string = "InstrumentationKey=..."
configure_azure_monitor(connection_string=connection_string)

# Your instrumented code here
```

在 Azure 入口網站的 Application Insights 資源中查看 Tracing。

## 最佳實務

1. **務必結束 span**：使用 try/finally 以確保即使出錯也會結束 span
2. **設定錯誤屬性**：發生例外時，設定 `error.type`，必要時加上 `error.message`
3. **工具使用子 span**：為每次工具執行建立獨立 span
4. **內容需明確啟用**：只有在明確啟用時才記錄訊息內容與工具引數
5. **截斷過大值**：將工具結果與引數限制在合理大小（例如 512 字元）
6. **設定完成原因**：操作成功完成時，務必設定 `gen_ai.response.finish_reasons`
7. **包含模型資訊**：同時記錄請求與回應模型名稱

## 疑難排解

### 沒有出現 Span

1. 確認已設定 tracer provider：`trace.set_tracer_provider(provider)`
2. 加入 span processor：`provider.add_span_processor(SimpleSpanProcessor(exporter))`
3. 確保 span 已結束：檢查是否漏掉 `span.end()`

### 工具 Span 沒有成為子節點

確認工具 span 有附掛到父脈絡：
<!-- docs-validate: hidden -->
```python
from opentelemetry import trace, context
from opentelemetry.trace import SpanKind

tracer = trace.get_tracer(__name__)
tool_span = tracer.start_span("test", kind=SpanKind.CLIENT)
tool_token = context.attach(trace.set_span_in_context(tool_span))
```
<!-- /docs-validate: hidden -->
```python
tool_token = context.attach(trace.set_span_in_context(tool_span))
```

### 非同步程式碼中的脈絡警告

你可能會在非同步串流程式碼中看到 "Failed to detach context" 警告。這是預期行為，不影響追蹤正確性。

## 參考資料

- [OpenTelemetry GenAI 語意慣例](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [OpenTelemetry MCP 語意慣例](https://opentelemetry.io/docs/specs/semconv/gen-ai/mcp/)
- [OpenTelemetry Python SDK](https://opentelemetry.io/docs/instrumentation/python/)
- [GenAI Semantic Conventions v1.34.0](https://opentelemetry.io/schemas/1.34.0)
- [Copilot SDK 文件](https://github.com/github/copilot-sdk)
