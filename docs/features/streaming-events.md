# 串流工作階段事件

Copilot 代理程式的每個動作—思考、寫程式、執行工具—都會發出 **工作階段事件**，你可以訂閱這些事件。本指南提供每個事件類型的欄位級參考，讓你不必閱讀 SDK 原始碼就能精準了解資料內容。

## 概覽

當在工作階段設定 `streaming: true` 時，SDK 會即時發出 **暫時性** 事件（增量、進度更新）與 **持久化** 事件（完整訊息、工具結果）。所有事件都有共同封裝，並帶有 `data` 負載，其結構依事件 `type` 而定。

```mermaid
sequenceDiagram
    participant App as Your App
    participant SDK as SDK Session
    participant Agent as Copilot Agent

    App->>SDK: send({ prompt })
    SDK->>Agent: JSON-RPC

    Agent-->>SDK: assistant.turn_start
    SDK-->>App: event

    loop Streaming response
        Agent-->>SDK: assistant.message_delta (ephemeral)
        SDK-->>App: event
    end

    Agent-->>SDK: assistant.message
    SDK-->>App: event

    loop Tool execution
        Agent-->>SDK: tool.execution_start
        SDK-->>App: event
        Agent-->>SDK: tool.execution_complete
        SDK-->>App: event
    end

    Agent-->>SDK: assistant.turn_end
    SDK-->>App: event

    Agent-->>SDK: session.idle (ephemeral)
    SDK-->>App: event
```

| 概念 | 說明 |
|---------|-------------|
| **暫時性事件** | 暫時性；即時串流但 **不** 會持久化到工作階段記錄。恢復工作階段時不會重播。 |
| **持久化事件** | 會儲存在磁碟上的工作階段事件記錄。恢復工作階段時會重播。 |
| **增量事件** | 暫時性的串流片段（文字或推理）。累積增量可拼出完整內容。 |
| **`parentId` 鏈** | 每個事件的 `parentId` 指向前一個事件，形成可遍歷的鏈結列表。 |

## 事件封裝

每個工作階段事件不論類型都包含下列欄位：

| 欄位 | 型別 | 說明 |
|-------|------|-------------|
| `id` | `string`（UUID v4） | 事件唯一識別碼 |
| `timestamp` | `string`（ISO 8601） | 事件建立時間 |
| `parentId` | `string \| null` | 鏈中的前一事件 ID；第一個事件為 `null` |
| `ephemeral` | `boolean?` | 暫時性事件為 `true`；持久化事件為缺省或 `false` |
| `type` | `string` | 事件類型識別子（見下方表格） |
| `data` | `object` | 事件專屬負載 |

## 訂閱事件

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
// All events
session.on((event) => {
    console.log(event.type, event.data);
});

// Specific event type — data is narrowed automatically
session.on("assistant.message_delta", (event) => {
    process.stdout.write(event.data.deltaContent);
});
```

</details>

<details>
<summary><strong>Python</strong></summary>

<!-- docs-validate: hidden -->
```python
from copilot import CopilotClient
from copilot.generated.session_events import SessionEventType

client = CopilotClient()

session = None  # assume session is created elsewhere

def handle(event):
    if event.type == SessionEventType.ASSISTANT_MESSAGE_DELTA:
        print(event.data.delta_content, end="", flush=True)

# session.on(handle)
```
<!-- /docs-validate: hidden -->

```python
from copilot.generated.session_events import SessionEventType

def handle(event):
    if event.type == SessionEventType.ASSISTANT_MESSAGE_DELTA:
        print(event.data.delta_content, end="", flush=True)

session.on(handle)
```

</details>

<details>
<summary><strong>Go</strong></summary>

<!-- docs-validate: hidden -->
```go
package main

import (
	"context"
	"fmt"
	copilot "github.com/github/copilot-sdk/go"
)

func main() {
	ctx := context.Background()
	client := copilot.NewClient(nil)

	session, _ := client.CreateSession(ctx, &copilot.SessionConfig{
		Model:     "gpt-4.1",
		Streaming: true,
		OnPermissionRequest: func(req copilot.PermissionRequest, inv copilot.PermissionInvocation) (copilot.PermissionRequestResult, error) {
			return copilot.PermissionRequestResult{Kind: copilot.PermissionRequestResultKindApproved}, nil
		},
	})

	session.On(func(event copilot.SessionEvent) {
		if event.Type == "assistant.message_delta" {
			fmt.Print(*event.Data.DeltaContent)
		}
	})
	_ = session
}
```
<!-- /docs-validate: hidden -->

```go
session.On(func(event copilot.SessionEvent) {
    if event.Type == "assistant.message_delta" {
        fmt.Print(*event.Data.DeltaContent)
    }
})
```

</details>

<details>
<summary><strong>.NET</strong></summary>

<!-- docs-validate: hidden -->
```csharp
using GitHub.Copilot.SDK;

public static class StreamingEventsExample
{
    public static async Task Example(CopilotSession session)
    {
        session.On(evt =>
        {
            if (evt is AssistantMessageDeltaEvent delta)
            {
                Console.Write(delta.Data.DeltaContent);
            }
        });
    }
}
```
<!-- /docs-validate: hidden -->

```csharp
session.On(evt =>
{
    if (evt is AssistantMessageDeltaEvent delta)
    {
        Console.Write(delta.Data.DeltaContent);
    }
});
```

</details>

> **提示（Python / Go）：** 這些 SDK 使用單一 `Data` 類別/結構，所有可能欄位皆為可選/可為 null。只有下表列出的欄位會在各事件類型中填入，其餘為 `None` / `nil`。
>
> **提示（.NET）：** .NET SDK 針對每個事件使用獨立且強型別的資料類別（例如 `AssistantMessageDeltaData`），每個類型只會包含相關欄位。
>
> **提示（TypeScript）：** TypeScript SDK 使用可判別聯集—當你匹配 `event.type` 時，`data` 負載會自動收斂成正確結構。

---

## 助手事件

這些事件追蹤代理程式回應生命週期—從回合開始、串流分段到最終訊息。

### `assistant.turn_start`

當代理程式開始處理回合時發出。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `turnId` | `string` | ✅ | 回合識別碼（通常是回合號碼字串） |
| `interactionId` | `string` | | 用於遙測關聯的 CAPI 互動 ID |

### `assistant.intent`

暫時性。代理程式目前正在做什麼的簡短描述，會隨工作更新。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `intent` | `string` | ✅ | 人類可讀的意圖（例如 "Exploring codebase"） |

### `assistant.reasoning`

模型完整的延伸思考區塊。推理完成後發出。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `reasoningId` | `string` | ✅ | 此推理區塊的唯一識別碼 |
| `content` | `string` | ✅ | 完整的延伸思考文字 |

### `assistant.reasoning_delta`

暫時性。模型延伸思考的增量片段，即時串流。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `reasoningId` | `string` | ✅ | 對應的 `assistant.reasoning` 事件 |
| `deltaContent` | `string` | ✅ | 要附加到推理內容的文字片段 |

### `assistant.message`

此 LLM 呼叫的完整助手回應。可能包含工具呼叫請求。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `messageId` | `string` | ✅ | 此訊息的唯一識別碼 |
| `content` | `string` | ✅ | 助手的文字回應 |
| `toolRequests` | `ToolRequest[]` | | 助手想要呼叫的工具（見下方） |
| `reasoningOpaque` | `string` | | 加密的延伸思考（Anthropic 模型）；綁定工作階段 |
| `reasoningText` | `string` | | 延伸思考的可讀文字 |
| `encryptedContent` | `string` | | 加密的推理內容（OpenAI 模型）；綁定工作階段 |
| `phase` | `string` | | 生成階段（例如 `"thinking"` 或 `"response"`） |
| `outputTokens` | `number` | | API 回應的實際輸出權杖數 |
| `interactionId` | `string` | | 用於遙測的 CAPI 互動 ID |
| `parentToolCallId` | `string` | | 當此訊息源自子代理程式時會設定 |

**`ToolRequest` 欄位：**

| 欄位 | 型別 | 必填 | 說明 |
|-------|------|----------|-------------|
| `toolCallId` | `string` | ✅ | 此工具呼叫的唯一 ID |
| `name` | `string` | ✅ | 工具名稱（例如 `"bash"`、`"edit"`、`"grep"`） |
| `arguments` | `object` | | 解析後的工具參數 |
| `type` | `"function" \| "custom"` | | 呼叫類型；缺省時預設 `"function"` |

### `assistant.message_delta`

暫時性。助手文字回應的增量片段，即時串流。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `messageId` | `string` | ✅ | 對應的 `assistant.message` 事件 |
| `deltaContent` | `string` | ✅ | 要附加到訊息的文字片段 |
| `parentToolCallId` | `string` | | 當源自子代理程式時會設定 |

### `assistant.turn_end`

當代理程式完成回合（所有工具執行完成、最終回應已送出）時發出。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `turnId` | `string` | ✅ | 對應的 `assistant.turn_start` 事件 |

### `assistant.usage`

暫時性。單次 API 呼叫的權杖使用與成本資訊。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `model` | `string` | ✅ | 模型識別碼（例如 `"gpt-4.1"`） |
| `inputTokens` | `number` | | 輸入權杖數 |
| `outputTokens` | `number` | | 輸出權杖數 |
| `cacheReadTokens` | `number` | | 從提示快取讀取的權杖數 |
| `cacheWriteTokens` | `number` | | 寫入提示快取的權杖數 |
| `cost` | `number` | | 計費用模型倍率成本 |
| `duration` | `number` | | API 呼叫時間（毫秒） |
| `initiator` | `string` | | 觸發此呼叫的來源（例如 `"sub-agent"`）；使用者觸發時通常缺省 |
| `apiCallId` | `string` | | 供應商的完成 ID（例如 `chatcmpl-abc123`） |
| `providerCallId` | `string` | | GitHub 請求追蹤 ID（`x-github-request-id`） |
| `parentToolCallId` | `string` | | 當使用量源自子代理程式時會設定 |
| `quotaSnapshots` | `Record<string, QuotaSnapshot>` | | 各配額資源使用量，依配額識別碼索引 |
| `copilotUsage` | `CopilotUsage` | | API 回傳的細項權杖成本拆分 |

### `assistant.streaming_delta`

暫時性。低階網路進度指標—已從串流 API 回應接收的總位元組數。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `totalResponseSizeBytes` | `number` | ✅ | 目前累積接收位元組數 |

---

## 工具執行事件

這些事件追蹤每次工具呼叫的完整生命週期—從模型請求工具呼叫、執行到完成。

### `tool.execution_start`

工具開始執行時發出。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `toolCallId` | `string` | ✅ | 此工具呼叫的唯一識別碼 |
| `toolName` | `string` | ✅ | 工具名稱（例如 `"bash"`、`"edit"`、`"grep"`） |
| `arguments` | `object` | | 傳給工具的解析後參數 |
| `mcpServerName` | `string` | | 工具由 MCP 伺服器提供時的 MCP 伺服器名稱 |
| `mcpToolName` | `string` | | MCP 伺服器上的原始工具名稱 |
| `parentToolCallId` | `string` | | 當由子代理程式呼叫時會設定 |

### `tool.execution_partial_result`

暫時性。正在執行的工具之增量輸出（例如串流的 bash 輸出）。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `toolCallId` | `string` | ✅ | 對應的 `tool.execution_start` |
| `partialOutput` | `string` | ✅ | 增量輸出片段 |

### `tool.execution_progress`

暫時性。執行中的工具所回報的可讀進度狀態（例如 MCP 伺服器進度通知）。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `toolCallId` | `string` | ✅ | 對應的 `tool.execution_start` |
| `progressMessage` | `string` | ✅ | 進度狀態訊息 |

### `tool.execution_complete`

工具執行完成時發出—成功或失敗。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `toolCallId` | `string` | ✅ | 對應的 `tool.execution_start` |
| `success` | `boolean` | ✅ | 執行是否成功 |
| `model` | `string` | | 生成此工具呼叫的模型 |
| `interactionId` | `string` | | CAPI 互動 ID |
| `isUserRequested` | `boolean` | | 使用者明確要求此工具呼叫時為 `true` |
| `result` | `Result` | | 成功時包含（見下方） |
| `error` | `{ message, code? }` | | 失敗時包含 |
| `toolTelemetry` | `object` | | 工具專屬遙測（例如 CodeQL 檢查數量） |
| `parentToolCallId` | `string` | | 當由子代理程式呼叫時會設定 |

**`Result` 欄位：**

| 欄位 | 型別 | 必填 | 說明 |
|-------|------|----------|-------------|
| `content` | `string` | ✅ | 傳給 LLM 的精簡結果（可能為節省權杖而截斷） |
| `detailedContent` | `string` | | 供顯示的完整結果，保留完整內容如 diff |
| `contents` | `ContentBlock[]` | | 結構化內容區塊（文字、終端、影像、音訊、資源） |

### `tool.user_requested`

使用者明確要求工具呼叫（而非模型自行選擇）時發出。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `toolCallId` | `string` | ✅ | 此工具呼叫的唯一識別碼 |
| `toolName` | `string` | ✅ | 使用者想要呼叫的工具名稱 |
| `arguments` | `object` | | 呼叫參數 |

---

## 工作階段生命週期事件

### `session.idle`

暫時性。代理程式已完成所有處理並準備接收下一則訊息。這是回合完整結束的訊號。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `backgroundTasks` | `BackgroundTasks` | | 代理程式轉為閒置時仍在執行的背景代理/殼層 |

### `session.error`

工作階段處理時發生錯誤。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `errorType` | `string` | ✅ | 錯誤類別（例如 `"authentication"`、`"quota"`、`"rate_limit"`） |
| `message` | `string` | ✅ | 人類可讀的錯誤訊息 |
| `stack` | `string` | | 錯誤堆疊追蹤 |
| `statusCode` | `number` | | 上游請求的 HTTP 狀態碼 |
| `providerCallId` | `string` | | 供伺服器端記錄關聯的 GitHub 請求追蹤 ID |

### `session.compaction_start`

開始進行脈絡壓縮。**資料負載為空（`{}`）**。

### `session.compaction_complete`

脈絡壓縮完成。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `success` | `boolean` | ✅ | 壓縮是否成功 |
| `error` | `string` | | 壓縮失敗時的錯誤訊息 |
| `preCompactionTokens` | `number` | | 壓縮前權杖數 |
| `postCompactionTokens` | `number` | | 壓縮後權杖數 |
| `preCompactionMessagesLength` | `number` | | 壓縮前訊息數 |
| `messagesRemoved` | `number` | | 移除的訊息數 |
| `tokensRemoved` | `number` | | 移除的權杖數 |
| `summaryContent` | `string` | | LLM 產生的壓縮摘要 |
| `checkpointNumber` | `number` | | 為恢復建立的檢查點序號 |
| `checkpointPath` | `string` | | 檢查點儲存路徑 |
| `compactionTokensUsed` | `{ input, output, cachedInput }` | | 壓縮 LLM 呼叫的權杖使用量 |
| `requestId` | `string` | | 壓縮呼叫的 GitHub 請求追蹤 ID |

### `session.title_changed`

暫時性。工作階段自動產生的標題已更新。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `title` | `string` | ✅ | 新的工作階段標題 |

### `session.context_changed`

工作階段工作目錄或儲存庫脈絡變更。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `cwd` | `string` | ✅ | 目前工作目錄 |
| `gitRoot` | `string` | | Git 儲存庫根目錄 |
| `repository` | `string` | | 儲存庫（`"owner/name"` 格式） |
| `branch` | `string` | | 目前 Git 分支 |

### `session.usage_info`

暫時性。脈絡視窗使用量快照。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `tokenLimit` | `number` | ✅ | 模型脈絡視窗最大權杖數 |
| `currentTokens` | `number` | ✅ | 目前脈絡視窗內權杖數 |
| `messagesLength` | `number` | ✅ | 目前對話訊息數 |

### `session.task_complete`

代理程式已完成指派任務。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `summary` | `string` | | 完成任務摘要 |

### `session.shutdown`

工作階段已結束。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `shutdownType` | `"routine" \| "error"` | ✅ | 正常關閉或當機 |
| `errorReason` | `string` | | `shutdownType` 為 `"error"` 時的錯誤描述 |
| `totalPremiumRequests` | `number` | ✅ | 使用的進階 API 請求總數 |
| `totalApiDurationMs` | `number` | ✅ | API 呼叫累計時間（毫秒） |
| `sessionStartTime` | `number` | ✅ | 工作階段開始時間 Unix timestamp（毫秒） |
| `codeChanges` | `{ linesAdded, linesRemoved, filesModified }` | ✅ | 程式碼變更彙總指標 |
| `modelMetrics` | `Record<string, ModelMetric>` | ✅ | 各模型使用量拆分 |
| `currentModel` | `string` | | 結束時所選模型 |

---

## 權限與使用者輸入事件

當代理程式需要使用者核准或輸入才能繼續時，會發出這些事件。

### `permission.requested`

暫時性。代理程式需要權限以執行操作（執行指令、寫檔案等）。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `requestId` | `string` | ✅ | 用於 `session.respondToPermission()` 回應 |
| `permissionRequest` | `PermissionRequest` | ✅ | 權限請求細節 |

`permissionRequest` 是以 `kind` 為辨識的可判別聯集：

| `kind` | 關鍵欄位 | 說明 |
|--------|------------|-------------|
| `"shell"` | `fullCommandText`, `intention`, `commands[]`, `possiblePaths[]` | 執行 shell 指令 |
| `"write"` | `fileName`, `diff`, `intention`, `newFileContents?` | 寫入/修改檔案 |
| `"read"` | `path`, `intention` | 讀取檔案或目錄 |
| `"mcp"` | `serverName`, `toolName`, `toolTitle`, `args?`, `readOnly` | 呼叫 MCP 工具 |
| `"url"` | `url`, `intention` | 取得 URL |
| `"memory"` | `subject`, `fact`, `citations` | 儲存記憶 |
| `"custom-tool"` | `toolName`, `toolDescription`, `args?` | 呼叫自訂工具 |

所有 `kind` 變體也包含可選的 `toolCallId`，可連回觸發此請求的工具呼叫。

### `permission.completed`

暫時性。權限請求已被處理。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `requestId` | `string` | ✅ | 對應的 `permission.requested` |
| `result.kind` | `string` | ✅ | 其中之一：`"approved"`、`"denied-by-rules"`、`"denied-interactively-by-user"`、`"denied-no-approval-rule-and-could-not-request-from-user"`、`"denied-by-content-exclusion-policy"` |

### `user_input.requested`

暫時性。代理程式向使用者提問。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `requestId` | `string` | ✅ | 用於 `session.respondToUserInput()` 回應 |
| `question` | `string` | ✅ | 要呈現給使用者的問題 |
| `choices` | `string[]` | | 使用者的預設選項 |
| `allowFreeform` | `boolean` | | 是否允許自由輸入文字 |

### `user_input.completed`

暫時性。使用者輸入請求已被處理。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `requestId` | `string` | ✅ | 對應的 `user_input.requested` |

### `elicitation.requested`

暫時性。代理程式需要使用者填寫結構化表單（MCP elicitation 協定）。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `requestId` | `string` | ✅ | 用於 `session.respondToElicitation()` 回應 |
| `message` | `string` | ✅ | 所需資訊的描述 |
| `mode` | `"form"` | | Elicitation 模式（目前僅 `"form"`） |
| `requestedSchema` | `{ type: "object", properties, required? }` | ✅ | 描述表單欄位的 JSON Schema |

### `elicitation.completed`

暫時性。Elicitation 請求已被處理。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `requestId` | `string` | ✅ | 對應的 `elicitation.requested` |

---

## 子代理程式與技能事件

### `subagent.started`

自訂代理程式被呼叫為子代理程式。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `toolCallId` | `string` | ✅ | 產生此子代理程式的父工具呼叫 |
| `agentName` | `string` | ✅ | 子代理程式內部名稱 |
| `agentDisplayName` | `string` | ✅ | 顯示名稱 |
| `agentDescription` | `string` | ✅ | 子代理程式用途描述 |

### `subagent.completed`

子代理程式成功完成。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `toolCallId` | `string` | ✅ | 對應的 `subagent.started` |
| `agentName` | `string` | ✅ | 內部名稱 |
| `agentDisplayName` | `string` | ✅ | 顯示名稱 |

### `subagent.failed`

子代理程式發生錯誤。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `toolCallId` | `string` | ✅ | 對應的 `subagent.started` |
| `agentName` | `string` | ✅ | 內部名稱 |
| `agentDisplayName` | `string` | ✅ | 顯示名稱 |
| `error` | `string` | ✅ | 錯誤訊息 |

### `subagent.selected`

自訂代理程式被選擇（推斷）來處理目前請求。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `agentName` | `string` | ✅ | 被選擇代理程式的內部名稱 |
| `agentDisplayName` | `string` | ✅ | 顯示名稱 |
| `tools` | `string[] \| null` | ✅ | 可用工具名稱；`null` 表示全部工具 |

### `subagent.deselected`

自訂代理程式被取消選擇，返回預設代理程式。**資料負載為空（`{}`）**。

### `skill.invoked`

當前對話啟用了技能。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `name` | `string` | ✅ | 技能名稱 |
| `path` | `string` | ✅ | SKILL.md 定義檔路徑 |
| `content` | `string` | ✅ | 注入對話的完整技能內容 |
| `allowedTools` | `string[]` | | 技能生效期間自動核准的工具 |
| `pluginName` | `string` | | 來源外掛名稱 |
| `pluginVersion` | `string` | | 外掛版本 |

---

## 其他事件

### `abort`

當前回合被中止。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `reason` | `string` | ✅ | 中止原因（例如 `"user initiated"`） |

### `user.message`

使用者送出訊息。會記錄於工作階段時間軸。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `content` | `string` | ✅ | 使用者訊息文字 |
| `transformedContent` | `string` | | 預處理後的轉換內容 |
| `attachments` | `Attachment[]` | | 檔案、目錄、選取區或 GitHub 參考附件 |
| `source` | `string` | | 訊息來源識別碼 |
| `agentMode` | `string` | | 代理模式：`"interactive"`、`"plan"`、`"autopilot"` 或 `"shell"` |
| `interactionId` | `string` | | CAPI 互動 ID |

### `system.message`

系統或開發者提示被注入對話。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `content` | `string` | ✅ | 提示文字 |
| `role` | `"system" \| "developer"` | ✅ | 訊息角色 |
| `name` | `string` | | 來源識別碼 |
| `metadata` | `{ promptVersion?, variables? }` | | 提示模板中繼資料 |

### `external_tool.requested`

暫時性。代理程式想呼叫外部工具（由 SDK 使用者提供）。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `requestId` | `string` | ✅ | 用於 `session.respondToExternalTool()` 回應 |
| `sessionId` | `string` | ✅ | 此請求所屬工作階段 |
| `toolCallId` | `string` | ✅ | 此呼叫的工具呼叫 ID |
| `toolName` | `string` | ✅ | 外部工具名稱 |
| `arguments` | `object` | | 工具參數 |

### `external_tool.completed`

暫時性。外部工具請求已處理完成。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `requestId` | `string` | ✅ | 對應的 `external_tool.requested` |

### `exit_plan_mode.requested`

暫時性。代理程式已建立計畫並希望退出計畫模式。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `requestId` | `string` | ✅ | 用於 `session.respondToExitPlanMode()` 回應 |
| `summary` | `string` | ✅ | 計畫摘要 |
| `planContent` | `string` | ✅ | 完整計畫檔案內容 |
| `actions` | `string[]` | ✅ | 可用的使用者動作（例如核准、編輯、拒絕） |
| `recommendedAction` | `string` | ✅ | 建議動作 |

### `exit_plan_mode.completed`

暫時性。退出計畫模式的請求已處理完成。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `requestId` | `string` | ✅ | 對應的 `exit_plan_mode.requested` |

### `command.queued`

暫時性。斜線指令已排入佇列執行。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `requestId` | `string` | ✅ | 用於 `session.respondToQueuedCommand()` 回應 |
| `command` | `string` | ✅ | 斜線指令文字（例如 `/help`、`/clear`） |

### `command.completed`

暫時性。佇列指令已處理完成。

| 資料欄位 | 型別 | 必填 | 說明 |
|------------|------|----------|-------------|
| `requestId` | `string` | ✅ | 對應的 `command.queued` |

---

## 快速參考：代理回合流程

典型的代理回合會依序發出以下事件：

```
assistant.turn_start          → Turn begins
├── assistant.intent          → What the agent plans to do (ephemeral)
├── assistant.reasoning_delta → Streaming thinking chunks (ephemeral, repeated)
├── assistant.reasoning       → Complete thinking block
├── assistant.message_delta   → Streaming response chunks (ephemeral, repeated)
├── assistant.message         → Complete response (may include toolRequests)
├── assistant.usage           → Token usage for this API call (ephemeral)
│
├── [If tools were requested:]
│   ├── permission.requested  → Needs user approval (ephemeral)
│   ├── permission.completed  → Approval result (ephemeral)
│   ├── tool.execution_start  → Tool begins
│   ├── tool.execution_partial_result  → Streaming tool output (ephemeral, repeated)
│   ├── tool.execution_progress        → Progress updates (ephemeral, repeated)
│   ├── tool.execution_complete        → Tool finished
│   │
│   └── [Agent loops: more reasoning → message → tool calls...]
│
assistant.turn_end            → Turn complete
session.idle                  → Ready for next message (ephemeral)
```

## 事件類型一覽

| 事件類型 | 暫時性 | 類別 | 主要資料欄位 |
|------------|-----------|----------|-----------------|
| `assistant.turn_start` | | Assistant | `turnId`, `interactionId?` |
| `assistant.intent` | ✅ | Assistant | `intent` |
| `assistant.reasoning` | | Assistant | `reasoningId`, `content` |
| `assistant.reasoning_delta` | ✅ | Assistant | `reasoningId`, `deltaContent` |
| `assistant.streaming_delta` | ✅ | Assistant | `totalResponseSizeBytes` |
| `assistant.message` | | Assistant | `messageId`, `content`, `toolRequests?`, `outputTokens?`, `phase?` |
| `assistant.message_delta` | ✅ | Assistant | `messageId`, `deltaContent`, `parentToolCallId?` |
| `assistant.turn_end` | | Assistant | `turnId` |
| `assistant.usage` | ✅ | Assistant | `model`, `inputTokens?`, `outputTokens?`, `cost?`, `duration?` |
| `tool.user_requested` | | Tool | `toolCallId`, `toolName`, `arguments?` |
| `tool.execution_start` | | Tool | `toolCallId`, `toolName`, `arguments?`, `mcpServerName?` |
| `tool.execution_partial_result` | ✅ | Tool | `toolCallId`, `partialOutput` |
| `tool.execution_progress` | ✅ | Tool | `toolCallId`, `progressMessage` |
| `tool.execution_complete` | | Tool | `toolCallId`, `success`, `result?`, `error?` |
| `session.idle` | ✅ | Session | `backgroundTasks?` |
| `session.error` | | Session | `errorType`, `message`, `statusCode?` |
| `session.compaction_start` | | Session | *(empty)* |
| `session.compaction_complete` | | Session | `success`, `preCompactionTokens?`, `summaryContent?` |
| `session.title_changed` | ✅ | Session | `title` |
| `session.context_changed` | | Session | `cwd`, `gitRoot?`, `repository?`, `branch?` |
| `session.usage_info` | ✅ | Session | `tokenLimit`, `currentTokens`, `messagesLength` |
| `session.task_complete` | | Session | `summary?` |
| `session.shutdown` | | Session | `shutdownType`, `codeChanges`, `modelMetrics` |
| `permission.requested` | ✅ | Permission | `requestId`, `permissionRequest` |
| `permission.completed` | ✅ | Permission | `requestId`, `result.kind` |
| `user_input.requested` | ✅ | User Input | `requestId`, `question`, `choices?` |
| `user_input.completed` | ✅ | User Input | `requestId` |
| `elicitation.requested` | ✅ | User Input | `requestId`, `message`, `requestedSchema` |
| `elicitation.completed` | ✅ | User Input | `requestId` |
| `subagent.started` | | Sub-Agent | `toolCallId`, `agentName`, `agentDisplayName` |
| `subagent.completed` | | Sub-Agent | `toolCallId`, `agentName`, `agentDisplayName` |
| `subagent.failed` | | Sub-Agent | `toolCallId`, `agentName`, `error` |
| `subagent.selected` | | Sub-Agent | `agentName`, `agentDisplayName`, `tools` |
| `subagent.deselected` | | Sub-Agent | *(empty)* |
| `skill.invoked` | | Skill | `name`, `path`, `content`, `allowedTools?` |
| `abort` | | Control | `reason` |
| `user.message` | | User | `content`, `attachments?`, `agentMode?` |
| `system.message` | | System | `content`, `role` |
| `external_tool.requested` | ✅ | External Tool | `requestId`, `toolName`, `arguments?` |
| `external_tool.completed` | ✅ | External Tool | `requestId` |
| `command.queued` | ✅ | Command | `requestId`, `command` |
| `command.completed` | ✅ | Command | `requestId` |
| `exit_plan_mode.requested` | ✅ | Plan Mode | `requestId`, `summary`, `planContent`, `actions` |
| `exit_plan_mode.completed` | ✅ | Plan Mode | `requestId` |
