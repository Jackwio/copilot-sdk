# Node.js/TypeScript 版 Copilot SDK

透過 JSON-RPC 以程式方式控制 GitHub Copilot CLI 的 TypeScript SDK。

> **注意：** 此 SDK 為技術預覽，可能會有破壞性變更。

## 安裝

```bash
npm install @github/copilot-sdk
```

## 執行範例

試試互動式聊天範例（從 repo 根目錄執行）：

```bash
cd nodejs
npm ci
npm run build
cd samples
npm install
npm start
```

## 快速開始

```typescript
import { CopilotClient } from "@github/copilot-sdk";

// Create and start client
const client = new CopilotClient();
await client.start();

// Create a session
const session = await client.createSession({
    model: "gpt-5",
});

// Wait for response using typed event handlers
const done = new Promise<void>((resolve) => {
    session.on("assistant.message", (event) => {
        console.log(event.data.content);
    });
    session.on("session.idle", () => {
        resolve();
    });
});

// Send a message and wait for completion
await session.send({ prompt: "What is 2+2?" });
await done;

// Clean up
await session.disconnect();
await client.stop();
```

工作階段也支援 `Symbol.asyncDispose`，可搭配 [`await using`](https://github.com/tc39/proposal-explicit-resource-management) 使用（TypeScript 5.2+/Node.js 18.0+）：

```typescript
await using session = await client.createSession({ model: "gpt-5" });
// session is automatically disconnected when leaving scope
```

## API 參考

### CopilotClient

#### 建構子

```typescript
new CopilotClient(options?: CopilotClientOptions)
```

**選項：**

- `cliPath?: string` - CLI 可執行檔路徑（預設：PATH 中的 "copilot"）
- `cliArgs?: string[]` - 在 SDK 管理的旗標之前追加的額外參數（例如使用 `node` 時的 `"./dist-cli/index.js"`）
- `cliUrl?: string` - 既有 CLI 伺服器的連線 URL（例如：`"localhost:8080"`、`"http://127.0.0.1:9000"` 或僅 `"8080"`）。提供後用戶端不會啟動 CLI 行程。
- `port?: number` - 伺服器埠號（預設：0 表示隨機）
- `useStdio?: boolean` - 使用 stdio 傳輸而非 TCP（預設：true）
- `logLevel?: string` - 記錄層級（預設："info"）
- `autoStart?: boolean` - 自動啟動伺服器（預設：true）
- `githubToken?: string` - 驗證用 GitHub 權杖。提供時會優先於其他驗證方式。
- `useLoggedInUser?: boolean` - 是否使用已登入使用者進行驗證（預設：true，但提供 `githubToken` 時為 false）。不可與 `cliUrl` 一起使用。
- `telemetry?: TelemetryConfig` - CLI 行程的 OpenTelemetry 設定。提供此物件即啟用遙測—不需要額外旗標。詳見下方 [遙測](#遙測)。
- `onGetTraceContext?: TraceContextProvider` - 進階：用於將應用程式自有的 OpenTelemetry span 連結到與 CLI span 相同的分散式追蹤的回呼。一般遙測收集不需要。詳見下方 [遙測](#遙測)。

#### 方法

##### `start(): Promise<void>`

啟動 CLI 伺服器並建立連線。

##### `stop(): Promise<Error[]>`

停止伺服器並關閉所有工作階段。回傳清理期間遇到的錯誤清單。

##### `forceStop(): Promise<void>`

不做優雅清理，強制停止 CLI 伺服器。當 `stop()` 花太久時使用。

##### `createSession(config?: SessionConfig): Promise<CopilotSession>`

建立新的對話工作階段。

**設定：**

- `sessionId?: string` - 自訂工作階段 ID。
- `model?: string` - 使用的模型（"gpt-5"、"claude-sonnet-4.5" 等）。**使用自訂供應商時為必填。**
- `reasoningEffort?: "low" | "medium" | "high" | "xhigh"` - 支援此選項的模型之推理強度。可用 `listModels()` 檢查支援情況。
- `tools?: Tool[]` - 暴露給 CLI 的自訂工具
- `systemMessage?: SystemMessageConfig` - 系統訊息自訂（見下方）
- `infiniteSessions?: InfiniteSessionConfig` - 設定自動脈絡壓縮（見下方）
- `provider?: ProviderConfig` - 自訂 API 供應商設定（BYOK - Bring Your Own Key）。見 [自訂供應商](#自訂供應商) 章節。
- `onUserInputRequest?: UserInputHandler` - 代理程式要求使用者輸入時的處理器。啟用 `ask_user` 工具。見 [使用者輸入請求](#使用者輸入請求) 章節。
- `hooks?: SessionHooks` - 工作階段生命週期事件的鉤子處理器。見 [工作階段鉤子](#工作階段鉤子) 章節。

##### `resumeSession(sessionId: string, config?: ResumeSessionConfig): Promise<CopilotSession>`

恢復既有工作階段。若啟用無限工作階段，會回傳已填入 `workspacePath` 的工作階段。

##### `ping(message?: string): Promise<{ message: string; timestamp: number }>`

Ping 伺服器以檢查連線。

##### `getState(): ConnectionState`

取得目前連線狀態。

##### `listSessions(filter?: SessionListFilter): Promise<SessionMetadata[]>`

列出所有可用工作階段。可選擇依工作目錄脈絡篩選。

**SessionMetadata：**

- `sessionId: string` - 工作階段唯一識別碼
- `startTime: Date` - 工作階段建立時間
- `modifiedTime: Date` - 工作階段最後修改時間
- `summary?: string` - 選用的工作階段摘要
- `isRemote: boolean` - 是否為遠端工作階段
- `context?: SessionContext` - 建立工作階段時的工作目錄脈絡

**SessionContext：**

- `cwd: string` - 建立工作階段的工作目錄
- `gitRoot?: string` - Git 儲存庫根目錄（若位於 Git repo 中）
- `repository?: string` - GitHub 儲存庫（"owner/repo" 格式）
- `branch?: string` - 目前 Git 分支

##### `deleteSession(sessionId: string): Promise<void>`

刪除工作階段與其在磁碟上的資料。

##### `getForegroundSessionId(): Promise<string | undefined>`

取得目前在 TUI 顯示的工作階段 ID。僅在連線至 TUI+server 模式（`--ui-server`）的伺服器時可用。

##### `setForegroundSessionId(sessionId: string): Promise<void>`

請求 TUI 切換顯示指定工作階段。僅在 TUI+server 模式可用。

##### `on(eventType: SessionLifecycleEventType, handler): () => void`

訂閱特定工作階段生命週期事件類型。回傳取消訂閱函式。

```typescript
const unsubscribe = client.on("session.foreground", (event) => {
    console.log(`Session ${event.sessionId} is now in foreground`);
});
```

##### `on(handler: SessionLifecycleHandler): () => void`

訂閱所有工作階段生命週期事件。回傳取消訂閱函式。

```typescript
const unsubscribe = client.on((event) => {
    console.log(`${event.type}: ${event.sessionId}`);
});
```

**生命週期事件類型：**
- `session.created` - 建立了新的工作階段
- `session.deleted` - 工作階段已刪除
- `session.updated` - 工作階段已更新（例如新增訊息）
- `session.foreground` - 工作階段成為 TUI 前景工作階段
- `session.background` - 工作階段不再是前景工作階段

---

### CopilotSession

代表單一對話工作階段。

#### 屬性

##### `sessionId: string`

此工作階段的唯一識別碼。

##### `workspacePath?: string`

啟用無限工作階段時的工作階段工作區目錄路徑。包含 `checkpoints/`、`plan.md` 與 `files/` 子目錄。若停用無限工作階段則為 undefined。

#### 方法

##### `send(options: MessageOptions): Promise<string>`

送出訊息至工作階段。訊息排入佇列後即回傳；使用事件處理器或 `sendAndWait()` 等待完成。

**選項：**

- `prompt: string` - 要送出的訊息/提示
- `attachments?: Array<{type, path, displayName}>` - 檔案附件
- `mode?: "enqueue" | "immediate"` - 傳遞模式

回傳訊息 ID。

##### `sendAndWait(options: MessageOptions, timeout?: number): Promise<AssistantMessageEvent | undefined>`

送出訊息並等待工作階段閒置。

**選項：**

- `prompt: string` - 要送出的訊息/提示
- `attachments?: Array<{type, path, displayName}>` - 檔案附件
- `mode?: "enqueue" | "immediate"` - 傳遞模式
- `timeout?: number` - 選用的逾時毫秒數

回傳最終的助手訊息事件，若未收到則為 undefined。

##### `on(eventType: string, handler: TypedSessionEventHandler): () => void`

訂閱特定事件類型。處理器會收到正確型別的事件。

```typescript
// Listen for specific event types with full type inference
session.on("assistant.message", (event) => {
    console.log(event.data.content); // TypeScript knows about event.data.content
});

session.on("session.idle", () => {
    console.log("Session is idle");
});

// Listen to streaming events
session.on("assistant.message_delta", (event) => {
    process.stdout.write(event.data.deltaContent);
});
```

##### `on(handler: SessionEventHandler): () => void`

訂閱所有工作階段事件。回傳取消訂閱函式。

```typescript
const unsubscribe = session.on((event) => {
    // Handle any event type
    console.log(event.type, event);
});

// Later...
unsubscribe();
```

##### `abort(): Promise<void>`

中止此工作階段目前正在處理的訊息。

##### `getMessages(): Promise<SessionEvent[]>`

取得此工作階段的所有事件/訊息。

##### `disconnect(): Promise<void>`

中斷工作階段並釋放資源。磁碟上的工作階段資料會保留以便之後恢復。

##### `destroy(): Promise<void>` *(deprecated)*

已淘汰—請改用 `disconnect()`。

---

## 事件類型

工作階段在處理期間會發出多種事件：

- `user.message` - 已新增使用者訊息
- `assistant.message` - 助手回應
- `assistant.message_delta` - 串流回應分段
- `tool.execution_start` - 工具開始執行
- `tool.execution_complete` - 工具執行完成
- 以及更多...

完整細節請參考原始碼中的 `SessionEvent` 型別。

## 影像支援

SDK 透過 `attachments` 參數支援影像附件。你可以提供檔案路徑來附加影像：

```typescript
await session.send({
    prompt: "What's in this image?",
    attachments: [
        {
            type: "file",
            path: "/path/to/image.jpg",
        },
    ],
});
```

支援 JPG、PNG、GIF 等常見影像格式。代理程式的 `view` 工具也可以直接從檔案系統讀取影像，因此你也可以提問：

```typescript
await session.send({ prompt: "What does the most recent jpg in this directory portray?" });
```

## 串流

啟用串流可在產生回應時收到助手分段內容：

```typescript
const session = await client.createSession({
    model: "gpt-5",
    streaming: true,
});

// Wait for completion using typed event handlers
const done = new Promise<void>((resolve) => {
    session.on("assistant.message_delta", (event) => {
        // Streaming message chunk - print incrementally
        process.stdout.write(event.data.deltaContent);
    });

    session.on("assistant.reasoning_delta", (event) => {
        // Streaming reasoning chunk (if model supports reasoning)
        process.stdout.write(event.data.deltaContent);
    });

    session.on("assistant.message", (event) => {
        // Final message - complete content
        console.log("\n--- Final message ---");
        console.log(event.data.content);
    });

    session.on("assistant.reasoning", (event) => {
        // Final reasoning content (if model supports reasoning)
        console.log("--- Reasoning ---");
        console.log(event.data.content);
    });

    session.on("session.idle", () => {
        // Session finished processing
        resolve();
    });
});

await session.send({ prompt: "Tell me a short story" });
await done; // Wait for streaming to complete
```

當 `streaming: true`：

- `assistant.message_delta` 事件會包含逐步文字的 `deltaContent`
- `assistant.reasoning_delta` 事件會包含推理/思維鏈的 `deltaContent`（視模型而定）
- 逐步累積 `deltaContent` 以建立完整回應
- 最終的 `assistant.message` 與 `assistant.reasoning` 事件會包含完整內容

注意：`assistant.message` 與 `assistant.reasoning`（最終事件）會不論串流設定皆送出。

## 進階用法

### 手動控制伺服器

```typescript
const client = new CopilotClient({ autoStart: false });

// Start manually
await client.start();

// Use client...

// Stop manually
await client.stop();
```

### 工具

當模型需要你擁有的能力時，可讓 CLI 回呼你的行程。使用 Zod schema 搭配 `defineTool` 進行型別安全的工具定義：

```ts
import { z } from "zod";
import { CopilotClient, defineTool } from "@github/copilot-sdk";

const session = await client.createSession({
    model: "gpt-5",
    tools: [
        defineTool("lookup_issue", {
            description: "Fetch issue details from our tracker",
            parameters: z.object({
                id: z.string().describe("Issue identifier"),
            }),
            handler: async ({ id }) => {
                const issue = await fetchIssue(id);
                return issue;
            },
        }),
    ],
});
```

當 Copilot 呼叫 `lookup_issue` 時，用戶端會自動執行你的處理器並回應 CLI。處理器可回傳任何可 JSON 序列化的值（會自動包裝）、簡單字串，或 `ToolResultObject` 以完整控制結果中繼資料。若不想使用 Zod，也支援原始 JSON schema。

#### 覆寫內建工具

如果你註冊的工具與 CLI 內建工具同名（例如 `edit_file`、`read_file`），SDK 會拋出錯誤，除非你明確設定 `overridesBuiltInTool: true`。此旗標表示你要用自訂實作取代內建工具。

```ts
defineTool("edit_file", {
    description: "Custom file editor with project-specific validation",
    parameters: z.object({ path: z.string(), content: z.string() }),
    overridesBuiltInTool: true,
    handler: async ({ path, content }) => { /* your logic */ },
})
```

#### 跳過權限提示

在工具定義中設定 `skipPermission: true`，可讓工具在不觸發權限提示的情況下執行：

```ts
defineTool("safe_lookup", {
    description: "A read-only lookup that needs no confirmation",
    parameters: z.object({ id: z.string() }),
    skipPermission: true,
    handler: async ({ id }) => { /* your logic */ },
})
```

### 系統訊息自訂

使用工作階段設定中的 `systemMessage` 來控制系統提示：

```typescript
const session = await client.createSession({
    model: "gpt-5",
    systemMessage: {
        content: `
<workflow_rules>
- Always check for security vulnerabilities
- Suggest performance improvements when applicable
</workflow_rules>
`,
    },
});
```

SDK 會自動注入環境脈絡、工具指示與安全防護欄。預設 CLI Persona 會保留，你提供的 `content` 會附加在 SDK 管理的區段之後。如需變更 Persona 或完整重寫提示，請使用 `mode: "replace"`。

若需完全控制（移除所有防護欄），請使用 `mode: "replace"`：

```typescript
const session = await client.createSession({
    model: "gpt-5",
    systemMessage: {
        mode: "replace",
        content: "You are a helpful assistant.",
    },
});
```

### 無限工作階段

預設情況下，工作階段使用 **無限工作階段**，透過背景壓縮自動管理脈絡視窗限制，並將狀態持久化到工作區目錄。

```typescript
// Default: infinite sessions enabled with default thresholds
const session = await client.createSession({ model: "gpt-5" });

// Access the workspace path for checkpoints and files
console.log(session.workspacePath);
// => ~/.copilot/session-state/{sessionId}/

// Custom thresholds
const session = await client.createSession({
    model: "gpt-5",
    infiniteSessions: {
        enabled: true,
        backgroundCompactionThreshold: 0.80, // Start compacting at 80% context usage
        bufferExhaustionThreshold: 0.95, // Block at 95% until compaction completes
    },
});

// Disable infinite sessions
const session = await client.createSession({
    model: "gpt-5",
    infiniteSessions: { enabled: false },
});
```

啟用後，工作階段會發出壓縮事件：

- `session.compaction_start` - 開始背景壓縮
- `session.compaction_complete` - 壓縮完成（包含權杖數）

### 多個工作階段

```typescript
const session1 = await client.createSession({ model: "gpt-5" });
const session2 = await client.createSession({ model: "claude-sonnet-4.5" });

// Both sessions are independent
await session1.sendAndWait({ prompt: "Hello from session 1" });
await session2.sendAndWait({ prompt: "Hello from session 2" });
```

### 自訂工作階段 ID

```typescript
const session = await client.createSession({
    sessionId: "my-custom-session-id",
    model: "gpt-5",
});
```

### 檔案附件

```typescript
await session.send({
    prompt: "Analyze this file",
    attachments: [
        {
            type: "file",
            path: "/path/to/file.js",
            displayName: "My File",
        },
    ],
});
```

### 自訂供應商

SDK 支援 OpenAI 相容的自訂 API 供應商（BYOK - Bring Your Own Key），包含像 Ollama 這類本地供應商。使用自訂供應商時，必須明確指定 `model`。

**ProviderConfig：**

- `type?: "openai" | "azure" | "anthropic"` - 供應商類型（預設："openai"）
- `baseUrl: string` - API endpoint URL（必填）
- `apiKey?: string` - API 金鑰（像 Ollama 這類本地供應商可不提供）
- `bearerToken?: string` - 驗證用 Bearer token（優先於 apiKey）
- `wireApi?: "completions" | "responses"` - OpenAI/Azure 的 API 格式（預設："completions"）
- `azure?.apiVersion?: string` - Azure API 版本（預設："2024-10-21"）

**Ollama 範例：**

```typescript
const session = await client.createSession({
    model: "deepseek-coder-v2:16b", // Required when using custom provider
    provider: {
        type: "openai",
        baseUrl: "http://localhost:11434/v1", // Ollama endpoint
        // apiKey not required for Ollama
    },
});

await session.sendAndWait({ prompt: "Hello!" });
```

**自訂 OpenAI 相容 API 範例：**

```typescript
const session = await client.createSession({
    model: "gpt-4",
    provider: {
        type: "openai",
        baseUrl: "https://my-api.example.com/v1",
        apiKey: process.env.MY_API_KEY,
    },
});
```

**Azure OpenAI 範例：**

```typescript
const session = await client.createSession({
    model: "gpt-4",
    provider: {
        type: "azure",  // Must be "azure" for Azure endpoints, NOT "openai"
        baseUrl: "https://my-resource.openai.azure.com",  // Just the host, no path
        apiKey: process.env.AZURE_OPENAI_KEY,
        azure: {
            apiVersion: "2024-10-21",
        },
    },
});
```

> **重要說明：**
> - 使用自訂供應商時，`model` 參數 **必填**。若未指定模型，SDK 會拋出錯誤。
> - Azure OpenAI endpoint（`*.openai.azure.com`）**必須** 使用 `type: "azure"`，不可使用 `type: "openai"`。
> - `baseUrl` 應只包含主機（例如 `https://my-resource.openai.azure.com`）。**不要** 在 URL 中加入 `/openai/v1` — SDK 會自動處理路徑建構。

## 遙測

SDK 支援 OpenTelemetry 進行分散式追蹤。提供 `telemetry` 設定即可啟用 CLI 行程的追蹤匯出—這已滿足多數使用者需求：

```typescript
const client = new CopilotClient({
  telemetry: {
    otlpEndpoint: "http://localhost:4318",
  },
});
```

只要這樣設定，CLI 就會針對每個工作階段、訊息與工具呼叫送出 span 到你的收集器。不需額外相依或設定。

**TelemetryConfig 選項：**

- `otlpEndpoint?: string` - OTLP HTTP 端點 URL
- `filePath?: string` - JSON-lines 追蹤輸出檔案路徑
- `exporterType?: string` - `"otlp-http"` 或 `"file"`
- `sourceName?: string` - 儀表化範圍名稱
- `captureContent?: boolean` - 是否擷取訊息內容

### 進階：追蹤脈絡傳播

> **一般遙測收集不需要此設定。** 上述 `telemetry` 設定已足以取得 CLI 的完整追蹤。

只有在你的應用程式建立自己的 OpenTelemetry span，且希望它們與 CLI span 出現在 **同一條分散式追蹤** 中時，才需要 `onGetTraceContext`。例如，讓「處理工具呼叫」的 span 嵌在 CLI 的「執行工具」span 之下，或將 SDK 呼叫顯示為你應用程式請求處理 span 的子節點。

若你的應用程式已使用 `@opentelemetry/api` 並希望做這樣的連結，可提供回呼：

```typescript
import { propagation, context } from "@opentelemetry/api";

const client = new CopilotClient({
  telemetry: { otlpEndpoint: "http://localhost:4318" },
  onGetTraceContext: () => {
    const carrier: Record<string, string> = {};
    propagation.inject(context.active(), carrier);
    return carrier;
  },
});
```

從 CLI 傳入的追蹤脈絡可在傳給工具處理器的 `ToolInvocation` 物件上取得，欄位為 `traceparent` 與 `tracestate`。完整串接範例請見 [OpenTelemetry 指南](../docs/observability/opentelemetry.md)。

## 使用者輸入請求

提供 `onUserInputRequest` 處理器即可啟用 `ask_user` 工具，讓代理程式向使用者提問：

```typescript
const session = await client.createSession({
    model: "gpt-5",
    onUserInputRequest: async (request, invocation) => {
        // request.question - The question to ask
        // request.choices - Optional array of choices for multiple choice
        // request.allowFreeform - Whether freeform input is allowed (default: true)

        console.log(`Agent asks: ${request.question}`);
        if (request.choices) {
            console.log(`Choices: ${request.choices.join(", ")}`);
        }

        // Return the user's response
        return {
            answer: "User's answer here",
            wasFreeform: true, // Whether the answer was freeform (not from choices)
        };
    },
});
```

## 工作階段鉤子

透過在 `hooks` 設定提供處理器，掛接工作階段生命週期事件：

```typescript
const session = await client.createSession({
    model: "gpt-5",
    hooks: {
        // Called before each tool execution
        onPreToolUse: async (input, invocation) => {
            console.log(`About to run tool: ${input.toolName}`);
            // Return permission decision and optionally modify args
            return {
                permissionDecision: "allow", // "allow", "deny", or "ask"
                modifiedArgs: input.toolArgs, // Optionally modify tool arguments
                additionalContext: "Extra context for the model",
            };
        },

        // Called after each tool execution
        onPostToolUse: async (input, invocation) => {
            console.log(`Tool ${input.toolName} completed`);
            // Optionally modify the result or add context
            return {
                additionalContext: "Post-execution notes",
            };
        },

        // Called when user submits a prompt
        onUserPromptSubmitted: async (input, invocation) => {
            console.log(`User prompt: ${input.prompt}`);
            return {
                modifiedPrompt: input.prompt, // Optionally modify the prompt
            };
        },

        // Called when session starts
        onSessionStart: async (input, invocation) => {
            console.log(`Session started from: ${input.source}`); // "startup", "resume", "new"
            return {
                additionalContext: "Session initialization context",
            };
        },

        // Called when session ends
        onSessionEnd: async (input, invocation) => {
            console.log(`Session ended: ${input.reason}`);
        },

        // Called when an error occurs
        onErrorOccurred: async (input, invocation) => {
            console.error(`Error in ${input.errorContext}: ${input.error}`);
            return {
                errorHandling: "retry", // "retry", "skip", or "abort"
            };
        },
    },
});
```

**可用鉤子：**

- `onPreToolUse` - 在執行前攔截工具呼叫。可允許/拒絕或修改參數。
- `onPostToolUse` - 在執行後處理工具結果。可修改結果或新增脈絡。
- `onUserPromptSubmitted` - 攔截使用者提示。在處理前可修改提示內容。
- `onSessionStart` - 工作階段開始或恢復時執行邏輯。
- `onSessionEnd` - 工作階段結束時清理或記錄。
- `onErrorOccurred` - 以重試/略過/中止策略處理錯誤。

## 錯誤處理

```typescript
try {
    const session = await client.createSession();
    await session.send({ prompt: "Hello" });
} catch (error) {
    console.error("Error:", error.message);
}
```

## 需求

- Node.js >= 18.0.0（或更新）
- 已安裝 GitHub Copilot CLI 並在 PATH 中可用（或提供自訂 `cliPath`）

## 授權

MIT
