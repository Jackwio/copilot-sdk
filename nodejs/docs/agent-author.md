# 代理擴充套件撰寫指南

提供代理以程式化方式撰寫 Copilot CLI 擴充套件的精準逐步參考。

## 工作流程

### 步驟 1：產生擴充套件骨架

使用 `extensions_manage` 工具搭配 `operation: "scaffold"`：

```
extensions_manage({ operation: "scaffold", name: "my-extension" })
```

這會建立 `.github/extensions/my-extension/extension.mjs` 的可用骨架。
若要建立使用者範圍擴充套件（跨所有 repo 持續存在），請加入 `location: "user"`。

### 步驟 2：編輯擴充套件檔案

使用 `edit` 或 `create` 工具修改產生的 `extension.mjs`。檔案必須：
- 檔名為 `extension.mjs`（僅支援 `.mjs`）
- 使用 ES module 語法（`import`/`export`）
- 呼叫 `joinSession({ ... })`

### 步驟 3：重新載入擴充套件

```
extensions_reload({})
```

這會停止所有執行中的擴充套件並重新發現/啟動。新工具會在同一回合立即可用（mid-turn refresh）。

### 步驟 4：驗證

```
extensions_manage({ operation: "list" })
extensions_manage({ operation: "inspect", name: "my-extension" })
```

確認擴充套件已成功載入且未被標記為 "failed"。

---

## 檔案結構

```
.github/extensions/<name>/extension.mjs
```

探索規則：
- CLI 會從 git 根目錄起掃描 `.github/extensions/`
- 同時掃描使用者的 copilot 設定擴充目錄
- 僅檢查第一層子目錄（不遞迴）
- 每個子目錄必須包含 `extension.mjs`
- 專案擴充套件與使用者擴充套件撞名時，以專案版為準

---

## 最小骨架

```js
import { joinSession } from "@github/copilot-sdk/extension";

await joinSession({
    tools: [],                     // Optional — custom tools
    hooks: {},                     // Optional — lifecycle hooks
});
```

---

## 註冊工具

```js
tools: [
    {
        name: "tool_name",           // Required. Must be globally unique across all extensions.
        description: "What it does", // Required. Shown to the agent in tool descriptions.
        parameters: {                // Optional. JSON Schema for the arguments.
            type: "object",
            properties: {
                arg1: { type: "string", description: "..." },
            },
            required: ["arg1"],
        },
        handler: async (args, invocation) => {
            // args: parsed arguments matching the schema
            // invocation.sessionId: current session ID
            // invocation.toolCallId: unique call ID
            // invocation.toolName: this tool's name
            //
            // Return value: string or ToolResultObject
            //   string → treated as success
            //   { textResultForLlm, resultType } → structured result
            //     resultType: "success" | "failure" | "rejected" | "denied"
            return `Result: ${args.arg1}`;
        },
    },
]
```

**限制：**
- 工具名稱在所有已載入擴充套件中必須唯一。衝突會導致後載入的擴充套件無法啟動。
- Handler 必須回傳字串或 `{ textResultForLlm: string, resultType?: string }`。
- Handler 會收到 `(args, invocation)` — 第二個參數包含 `sessionId`、`toolCallId`、`toolName`。
- 使用 `session.log()` 將訊息呈現給使用者；不要用 `console.log()`（stdout 保留給 JSON-RPC）。

---

## 註冊鉤子

```js
hooks: {
    onUserPromptSubmitted: async (input, invocation) => { ... },
    onPreToolUse: async (input, invocation) => { ... },
    onPostToolUse: async (input, invocation) => { ... },
    onSessionStart: async (input, invocation) => { ... },
    onSessionEnd: async (input, invocation) => { ... },
    onErrorOccurred: async (input, invocation) => { ... },
}
```

所有鉤子輸入都包含 `timestamp`（unix ms）與 `cwd`（工作目錄）。
所有 handler 會收到 `invocation: { sessionId: string }` 作為第二個參數。
所有 handler 可回傳 `void`/`undefined`（不做處理）或輸出物件。

### onUserPromptSubmitted

**輸入：** `{ prompt: string, timestamp, cwd }`

**輸出（全部為選填）：**
| 欄位 | 型別 | 效果 |
|-------|------|--------|
| `modifiedPrompt` | `string` | 取代使用者提示 |
| `additionalContext` | `string` | 以隱藏脈絡附加給代理 |

### onPreToolUse

**輸入：** `{ toolName: string, toolArgs: unknown, timestamp, cwd }`

**輸出（全部為選填）：**
| 欄位 | 型別 | 效果 |
|-------|------|--------|
| `permissionDecision` | `"allow" \| "deny" \| "ask"` | 覆寫權限檢查 |
| `permissionDecisionReason` | `string` | 拒絕時顯示給使用者 |
| `modifiedArgs` | `unknown` | 取代工具引數 |
| `additionalContext` | `string` | 注入對話脈絡 |

### onPostToolUse

**輸入：** `{ toolName: string, toolArgs: unknown, toolResult: ToolResultObject, timestamp, cwd }`

**輸出（全部為選填）：**
| 欄位 | 型別 | 效果 |
|-------|------|--------|
| `modifiedResult` | `ToolResultObject` | 取代工具結果 |
| `additionalContext` | `string` | 注入對話脈絡 |

### onSessionStart

**輸入：** `{ source: "startup" \| "resume" \| "new", initialPrompt?: string, timestamp, cwd }`

**輸出（全部為選填）：**
| 欄位 | 型別 | 效果 |
|-------|------|--------|
| `additionalContext` | `string` | 作為初始脈絡注入 |

### onSessionEnd

**輸入：** `{ reason: "complete" \| "error" \| "abort" \| "timeout" \| "user_exit", finalMessage?: string, error?: string, timestamp, cwd }`

**輸出（全部為選填）：**
| 欄位 | 型別 | 效果 |
|-------|------|--------|
| `sessionSummary` | `string` | 用於工作階段持久化的摘要 |
| `cleanupActions` | `string[]` | 清理動作描述 |

### onErrorOccurred

**輸入：** `{ error: string, errorContext: "model_call" \| "tool_execution" \| "system" \| "user_input", recoverable: boolean, timestamp, cwd }`

**輸出（全部為選填）：**
| 欄位 | 型別 | 效果 |
|-------|------|--------|
| `errorHandling` | `"retry" \| "skip" \| "abort"` | 錯誤處理方式 |
| `retryCount` | `number` | 最大重試次數（errorHandling 為 "retry" 時） |
| `userNotification` | `string` | 顯示給使用者的訊息 |

---

## 工作階段物件

`joinSession()` 回傳的 `session` 提供：

### session.send(options)

以程式方式送出訊息：
```js
await session.send({ prompt: "Analyze the test results." });
await session.send({
    prompt: "Review this file",
    attachments: [{ type: "file", path: "./src/index.ts" }],
});
```

### session.sendAndWait(options, timeout?)

送出並等待代理完成（在 `session.idle` resolve）：
```js
const response = await session.sendAndWait({ prompt: "What is 2+2?" });
// response?.data.content contains the agent's reply
```

### session.log(message, options?)

寫入 CLI 時間軸：
```js
await session.log("Extension ready");
await session.log("Rate limit approaching", { level: "warning" });
await session.log("Connection failed", { level: "error" });
await session.log("Processing...", { ephemeral: true }); // transient, not persisted
```

### session.on(eventType, handler)

訂閱工作階段事件，回傳取消訂閱函式：
```js
const unsub = session.on("tool.execution_complete", (event) => {
    // event.data.toolName, event.data.success, event.data.result
});
```

### 主要事件類型

| 事件 | 主要資料欄位 |
|-------|----------------|
| `assistant.message` | `content`, `messageId` |
| `tool.execution_start` | `toolCallId`, `toolName`, `arguments` |
| `tool.execution_complete` | `toolCallId`, `toolName`, `success`, `result`, `error` |
| `user.message` | `content`, `attachments`, `source` |
| `session.idle` | `backgroundTasks` |
| `session.error` | `errorType`, `message`, `stack` |
| `permission.requested` | `requestId`, `permissionRequest.kind` |
| `session.shutdown` | `shutdownType`, `totalPremiumRequests` |

### session.workspacePath

工作階段工作區目錄路徑（checkpoints、plan.md、files/）。若未啟用無限工作階段，則為 `undefined`。

### session.rpc

存取所有工作階段 API 的低階型別化 RPC（模型、模式、計畫、工作區等）。

---

## 注意事項

- **stdout 保留給 JSON-RPC。** 不要使用 `console.log()` — 會破壞協定。請使用 `session.log()` 將訊息呈現給使用者。
- **工具名稱衝突會致命。** 若兩個擴充套件註冊同名工具，後載入的擴充套件會初始化失敗。
- **不要在 `onUserPromptSubmitted` 中同步呼叫 `session.send()`。** 使用 `setTimeout(() => session.send(...), 0)` 以避免無限迴圈。
- **擴充套件會在 `/clear` 時重新載入。** 任何記憶體狀態都會在工作階段間遺失。
- **僅支援 `.mjs`。** 尚未支援 TypeScript（`.ts`）。
- **Handler 的回傳值就是工具結果。** 回傳 `undefined` 會送出空成功；丟出例外則回傳失敗與錯誤訊息。
