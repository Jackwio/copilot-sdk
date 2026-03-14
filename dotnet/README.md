# Copilot SDK（.NET 版）

用於以程式方式控制 GitHub Copilot CLI 的 SDK。

> **注意：** 此 SDK 為技術預覽，可能會有破壞性變更。

## 安裝

```bash
dotnet add package GitHub.Copilot.SDK
```

## 執行範例

試試互動式聊天範例（從 repo 根目錄執行）：

```bash
cd dotnet/samples
dotnet run
```

## 快速開始

```csharp
using GitHub.Copilot.SDK;

// Create and start client
await using var client = new CopilotClient();
await client.StartAsync();

// Create a session
await using var session = await client.CreateSessionAsync(new SessionConfig
{
    Model = "gpt-5"
});

// Wait for response using session.idle event
var done = new TaskCompletionSource();

session.On(evt =>
{
    if (evt is AssistantMessageEvent msg)
    {
        Console.WriteLine(msg.Data.Content);
    }
    else if (evt is SessionIdleEvent)
    {
        done.SetResult();
    }
});

// Send a message and wait for completion
await session.SendAsync(new MessageOptions { Prompt = "What is 2+2?" });
await done.Task;
```

## API 參考

### CopilotClient

#### 建構子

```csharp
new CopilotClient(CopilotClientOptions? options = null)
```

**選項：**

- `CliPath` - CLI 可執行檔路徑（預設：PATH 中的 "copilot"）
- `CliArgs` - 在 SDK 管理的旗標之前追加的額外參數
- `CliUrl` - 既有 CLI 伺服器的連線 URL（例如：`"localhost:8080"`）。提供後用戶端不會啟動 CLI 行程。
- `Port` - 伺服器埠號（預設：0 表示隨機）
- `UseStdio` - 使用 stdio 傳輸而非 TCP（預設：true）
- `LogLevel` - 記錄層級（預設："info"）
- `AutoStart` - 自動啟動伺服器（預設：true）
- `Cwd` - CLI 行程的工作目錄
- `Environment` - 傳給 CLI 行程的環境變數
- `Logger` - SDK 記錄用的 `ILogger` 執行個體
- `GitHubToken` - 驗證用 GitHub 權杖。提供時會優先於其他驗證方式。
- `UseLoggedInUser` - 是否使用已登入使用者進行驗證（預設：true，但提供 `GitHubToken` 時為 false）。不可與 `CliUrl` 一起使用。
- `Telemetry` - CLI 行程的 OpenTelemetry 設定。提供後會啟用遙測—不需要額外旗標。詳見下方 [遙測](#遙測)。

#### 方法

##### `StartAsync(): Task`

啟動 CLI 伺服器並建立連線。

##### `StopAsync(): Task`

停止伺服器並關閉所有工作階段。若清理期間發生錯誤會拋出例外。

##### `ForceStopAsync(): Task`

不做優雅清理，強制停止 CLI 伺服器。當 `StopAsync()` 花太久時使用。

##### `CreateSessionAsync(SessionConfig? config = null): Task<CopilotSession>`

建立新的對話工作階段。

**設定：**

- `SessionId` - 自訂工作階段 ID
- `Model` - 使用的模型（"gpt-5"、"claude-sonnet-4.5" 等）
- `ReasoningEffort` - 支援此選項的模型之推理強度（"low"、"medium"、"high"、"xhigh"）。可用 `ListModelsAsync()` 檢查支援情況。
- `Tools` - 暴露給 CLI 的自訂工具
- `SystemMessage` - 系統訊息自訂
- `AvailableTools` - 允許使用的工具名稱清單
- `ExcludedTools` - 停用的工具名稱清單
- `Provider` - 自訂 API 供應商設定（BYOK）
- `Streaming` - 啟用回應分段串流（預設：false）
- `InfiniteSessions` - 設定自動脈絡壓縮（見下方）
- `OnUserInputRequest` - 代理程式要求使用者輸入時的處理器（啟用 ask_user 工具）。見 [使用者輸入請求](#使用者輸入請求) 章節。
- `Hooks` - 工作階段生命週期事件的鉤子處理器。見 [工作階段鉤子](#工作階段鉤子) 章節。

##### `ResumeSessionAsync(string sessionId, ResumeSessionConfig? config = null): Task<CopilotSession>`

恢復既有工作階段。若啟用無限工作階段，會回傳已填入 `WorkspacePath` 的工作階段。

##### `PingAsync(string? message = null): Task<PingResponse>`

Ping 伺服器以檢查連線。

##### `State: ConnectionState`

取得目前連線狀態。

##### `ListSessionsAsync(): Task<List<SessionMetadata>>`

列出所有可用工作階段。

##### `DeleteSessionAsync(string sessionId): Task`

刪除工作階段與其在磁碟上的資料。

##### `GetForegroundSessionIdAsync(): Task<string?>`

取得目前在 TUI 顯示的工作階段 ID。僅在連線至 TUI+server 模式（`--ui-server`）的伺服器時可用。

##### `SetForegroundSessionIdAsync(string sessionId): Task`

請求 TUI 切換顯示指定工作階段。僅在 TUI+server 模式可用。

##### `On(Action<SessionLifecycleEvent> handler): IDisposable`

訂閱所有工作階段生命週期事件。回傳的 `IDisposable` 在釋放時會取消訂閱。

```csharp
using var subscription = client.On(evt =>
{
    Console.WriteLine($"Session {evt.SessionId}: {evt.Type}");
});
```

##### `On(string eventType, Action<SessionLifecycleEvent> handler): IDisposable`

訂閱特定生命週期事件類型。使用 `SessionLifecycleEventTypes` 常數。

```csharp
using var subscription = client.On(SessionLifecycleEventTypes.Foreground, evt =>
{
    Console.WriteLine($"Session {evt.SessionId} is now in foreground");
});
```

**生命週期事件類型：**
- `SessionLifecycleEventTypes.Created` - 建立了新的工作階段
- `SessionLifecycleEventTypes.Deleted` - 工作階段已刪除
- `SessionLifecycleEventTypes.Updated` - 工作階段已更新
- `SessionLifecycleEventTypes.Foreground` - 工作階段成為 TUI 前景工作階段
- `SessionLifecycleEventTypes.Background` - 工作階段不再是前景工作階段

---

### CopilotSession

代表單一對話工作階段。

#### 屬性

- `SessionId` - 此工作階段的唯一識別碼
- `WorkspacePath` - 啟用無限工作階段時的工作階段工作區目錄路徑。包含 `checkpoints/`、`plan.md` 與 `files/` 子目錄。若停用無限工作階段則為 null。

#### 方法

##### `SendAsync(MessageOptions options): Task<string>`

送出訊息至工作階段。

**選項：**

- `Prompt` - 要送出的訊息/提示
- `Attachments` - 檔案附件
- `Mode` - 傳遞模式（"enqueue" 或 "immediate"）

回傳訊息 ID。

##### `On(SessionEventHandler handler): IDisposable`

訂閱工作階段事件。回傳可釋放的物件以取消訂閱。

```csharp
var subscription = session.On(evt =>
{
    Console.WriteLine($"Event: {evt.Type}");
});

// Later...
subscription.Dispose();
```

##### `AbortAsync(): Task`

中止此工作階段目前正在處理的訊息。

##### `GetMessagesAsync(): Task<IReadOnlyList<SessionEvent>>`

取得此工作階段的所有事件/訊息。

##### `DisposeAsync(): ValueTask`

關閉工作階段並釋放記憶體資源。磁碟上的工作階段資料會保留—可之後用 `ResumeSessionAsync()` 恢復。若要永久刪除資料，請使用 `client.DeleteSessionAsync()`。

```csharp
// Preferred: automatic cleanup via await using
await using var session = await client.CreateSessionAsync(config);
// session is automatically disposed when leaving scope

// Alternative: explicit dispose
var session2 = await client.CreateSessionAsync(config);
await session2.DisposeAsync();
```

---

## 事件類型

工作階段在處理期間會發出多種事件。每種事件類型都是繼承自 `SessionEvent` 的類別：

- `UserMessageEvent` - 已新增使用者訊息
- `AssistantMessageEvent` - 助手回應
- `ToolExecutionStartEvent` - 工具開始執行
- `ToolExecutionCompleteEvent` - 工具執行完成
- `SessionStartEvent` - 工作階段開始
- `SessionIdleEvent` - 工作階段閒置
- `SessionErrorEvent` - 發生工作階段錯誤
- 以及更多...

使用模式比對來處理特定事件類型：

```csharp
session.On(evt =>
{
    switch (evt)
    {
        case AssistantMessageEvent msg:
            Console.WriteLine(msg.Data.Content);
            break;
        case SessionErrorEvent err:
            Console.WriteLine($"Error: {err.Data.Message}");
            break;
    }
});
```

## 影像支援

SDK 透過 `Attachments` 參數支援影像附件。你可以提供檔案路徑來附加影像：

```csharp
await session.SendAsync(new MessageOptions
{
    Prompt = "What's in this image?",
    Attachments = new List<UserMessageDataAttachmentsItem>
    {
        new UserMessageDataAttachmentsItem
        {
            Type = UserMessageDataAttachmentsItemType.File,
            Path = "/path/to/image.jpg"
        }
    }
});
```

支援 JPG、PNG、GIF 等常見影像格式。代理程式的 `view` 工具也可以直接從檔案系統讀取影像，因此你也可以提問：

```csharp
await session.SendAsync(new MessageOptions { Prompt = "What does the most recent jpg in this directory portray?" });
```

## 串流

啟用串流可在產生回應時收到分段內容：

```csharp
var session = await client.CreateSessionAsync(new SessionConfig
{
    Model = "gpt-5",
    Streaming = true
});

// Use TaskCompletionSource to wait for completion
var done = new TaskCompletionSource();

session.On(evt =>
{
    switch (evt)
    {
        case AssistantMessageDeltaEvent delta:
            // Streaming message chunk - print incrementally
            Console.Write(delta.Data.DeltaContent);
            break;
        case AssistantReasoningDeltaEvent reasoningDelta:
            // Streaming reasoning chunk (if model supports reasoning)
            Console.Write(reasoningDelta.Data.DeltaContent);
            break;
        case AssistantMessageEvent msg:
            // Final message - complete content
            Console.WriteLine("\n--- Final message ---");
            Console.WriteLine(msg.Data.Content);
            break;
        case AssistantReasoningEvent reasoningEvt:
            // Final reasoning content (if model supports reasoning)
            Console.WriteLine("--- Reasoning ---");
            Console.WriteLine(reasoningEvt.Data.Content);
            break;
        case SessionIdleEvent:
            // Session finished processing
            done.SetResult();
            break;
    }
});

await session.SendAsync(new MessageOptions { Prompt = "Tell me a short story" });
await done.Task; // Wait for streaming to complete
```

當 `Streaming = true`：

- `AssistantMessageDeltaEvent` 事件會包含逐步文字的 `DeltaContent`
- `AssistantReasoningDeltaEvent` 事件會包含推理/思維鏈的 `DeltaContent`（視模型而定）
- 逐步累積 `DeltaContent` 以建立完整回應
- 最終的 `AssistantMessageEvent` 與 `AssistantReasoningEvent` 事件會包含完整內容

注意：`AssistantMessageEvent` 與 `AssistantReasoningEvent`（最終事件）會不論串流設定皆送出。

## 無限工作階段

預設情況下，工作階段使用 **無限工作階段**，透過背景壓縮自動管理脈絡視窗限制，並將狀態持久化到工作區目錄。

```csharp
// Default: infinite sessions enabled with default thresholds
var session = await client.CreateSessionAsync(new SessionConfig
{
    Model = "gpt-5"
});

// Access the workspace path for checkpoints and files
Console.WriteLine(session.WorkspacePath);
// => ~/.copilot/session-state/{sessionId}/

// Custom thresholds
var session = await client.CreateSessionAsync(new SessionConfig
{
    Model = "gpt-5",
    InfiniteSessions = new InfiniteSessionConfig
    {
        Enabled = true,
        BackgroundCompactionThreshold = 0.80, // Start compacting at 80% context usage
        BufferExhaustionThreshold = 0.95      // Block at 95% until compaction completes
    }
});

// Disable infinite sessions
var session = await client.CreateSessionAsync(new SessionConfig
{
    Model = "gpt-5",
    InfiniteSessions = new InfiniteSessionConfig { Enabled = false }
});
```

啟用後，工作階段會發出壓縮事件：

- `SessionCompactionStartEvent` - 開始背景壓縮
- `SessionCompactionCompleteEvent` - 壓縮完成（包含權杖數）

## 進階用法

### 手動控制伺服器

```csharp
var client = new CopilotClient(new CopilotClientOptions { AutoStart = false });

// Start manually
await client.StartAsync();

// Use client...

// Stop manually
await client.StopAsync();
```

### 工具

當模型需要你擁有的能力時，可讓 CLI 回呼你的行程。使用 Microsoft.Extensions.AI 的 `AIFunctionFactory.Create` 進行型別安全的工具定義：

```csharp
using Microsoft.Extensions.AI;
using System.ComponentModel;

var session = await client.CreateSessionAsync(new SessionConfig
{
    Model = "gpt-5",
    Tools = [
        AIFunctionFactory.Create(
            async ([Description("Issue identifier")] string id) => {
                var issue = await FetchIssueAsync(id);
                return issue;
            },
            "lookup_issue",
            "Fetch issue details from our tracker"),
    ]
});
```

當 Copilot 呼叫 `lookup_issue` 時，用戶端會自動執行你的處理器並回應 CLI。處理器可回傳任何可 JSON 序列化的值（會自動包裝），或回傳包裝 `ToolResultObject` 的 `ToolResultAIContent` 以完整控制結果中繼資料。

#### 覆寫內建工具

如果你註冊的工具與 CLI 內建工具同名（例如 `edit_file`、`read_file`），執行環境會回傳錯誤，除非你在工具的 `AdditionalProperties` 中明確設定 `is_override`。此旗標表示你要用自訂實作取代內建工具。

```csharp
var editFile = AIFunctionFactory.Create(
    async ([Description("File path")] string path, [Description("New content")] string content) => {
        // your logic
    },
    "edit_file",
    "Custom file editor with project-specific validation",
    new AIFunctionFactoryOptions
    {
        AdditionalProperties = new ReadOnlyDictionary<string, object?>(
            new Dictionary<string, object?> { ["is_override"] = true })
    });

var session = await client.CreateSessionAsync(new SessionConfig
{
    Model = "gpt-5",
    Tools = [editFile],
});
```

#### 跳過權限提示

在工具的 `AdditionalProperties` 設定 `skip_permission`，可讓工具在不觸發權限提示的情況下執行：

```csharp
var safeLookup = AIFunctionFactory.Create(
    async ([Description("Lookup ID")] string id) => {
        // your logic
    },
    "safe_lookup",
    "A read-only lookup that needs no confirmation",
    new AIFunctionFactoryOptions
    {
        AdditionalProperties = new ReadOnlyDictionary<string, object?>(
            new Dictionary<string, object?> { ["skip_permission"] = true })
    });
```

### 系統訊息自訂

使用工作階段設定中的 `SystemMessage` 來控制系統提示：

```csharp
var session = await client.CreateSessionAsync(new SessionConfig
{
    Model = "gpt-5",
    SystemMessage = new SystemMessageConfig
    {
        Mode = SystemMessageMode.Append,
        Content = @"
<workflow_rules>
- Always check for security vulnerabilities
- Suggest performance improvements when applicable
</workflow_rules>
"
    }
});
```

若需完全控制（移除所有防護欄），請使用 `Mode = SystemMessageMode.Replace`：

```csharp
var session = await client.CreateSessionAsync(new SessionConfig
{
    Model = "gpt-5",
    SystemMessage = new SystemMessageConfig
    {
        Mode = SystemMessageMode.Replace,
        Content = "You are a helpful assistant."
    }
});
```

### 多個工作階段

```csharp
var session1 = await client.CreateSessionAsync(new SessionConfig { Model = "gpt-5" });
var session2 = await client.CreateSessionAsync(new SessionConfig { Model = "claude-sonnet-4.5" });

// Both sessions are independent
await session1.SendAsync(new MessageOptions { Prompt = "Hello from session 1" });
await session2.SendAsync(new MessageOptions { Prompt = "Hello from session 2" });
```

### 檔案附件

```csharp
await session.SendAsync(new MessageOptions
{
    Prompt = "Analyze this file",
    Attachments = new List<UserMessageDataAttachmentsItem>
    {
        new UserMessageDataAttachmentsItem
        {
            Type = UserMessageDataAttachmentsItemType.File,
            Path = "/path/to/file.cs",
            DisplayName = "My File"
        }
    }
});
```

### BYOK（Bring Your Own Key）

使用自訂 API 供應商：

```csharp
var session = await client.CreateSessionAsync(new SessionConfig
{
    Provider = new ProviderConfig
    {
        Type = "openai",
        BaseUrl = "https://api.openai.com/v1",
        ApiKey = "your-api-key"
    }
});
```

## 遙測

SDK 支援 OpenTelemetry 用於分散式追蹤。提供 `Telemetry` 設定即可啟用追蹤匯出與自動 W3C Trace Context 傳播。

```csharp
var client = new CopilotClient(new CopilotClientOptions
{
    Telemetry = new TelemetryConfig
    {
        OtlpEndpoint = "http://localhost:4318",
    },
});
```

**TelemetryConfig 屬性：**

- `OtlpEndpoint` - OTLP HTTP 端點 URL
- `FilePath` - JSON-lines 追蹤輸出檔案路徑
- `ExporterType` - `"otlp-http"` 或 `"file"`
- `SourceName` - 儀表化範圍名稱
- `CaptureContent` - 是否擷取訊息內容

追蹤脈絡（`traceparent`/`tracestate`）會在 `CreateSessionAsync`、`ResumeSessionAsync` 與 `SendAsync` 呼叫時於 SDK 與 CLI 之間自動傳播，並在 CLI 呼叫工具處理器時向內傳遞。

無需額外相依套件 — 使用內建 `System.Diagnostics.Activity`。

## 使用者輸入請求

提供 `OnUserInputRequest` 處理器即可啟用 `ask_user` 工具，讓代理程式向使用者提問：

```csharp
var session = await client.CreateSessionAsync(new SessionConfig
{
    Model = "gpt-5",
    OnUserInputRequest = async (request, invocation) =>
    {
        // request.Question - The question to ask
        // request.Choices - Optional list of choices for multiple choice
        // request.AllowFreeform - Whether freeform input is allowed (default: true)

        Console.WriteLine($"Agent asks: {request.Question}");
        if (request.Choices?.Count > 0)
        {
            Console.WriteLine($"Choices: {string.Join(", ", request.Choices)}");
        }

        // Return the user's response
        return new UserInputResponse
        {
            Answer = "User's answer here",
            WasFreeform = true // Whether the answer was freeform (not from choices)
        };
    }
});
```

## 工作階段鉤子

透過在 `Hooks` 設定提供處理器，掛接工作階段生命週期事件：

```csharp
var session = await client.CreateSessionAsync(new SessionConfig
{
    Model = "gpt-5",
    Hooks = new SessionHooks
    {
        // Called before each tool execution
        OnPreToolUse = async (input, invocation) =>
        {
            Console.WriteLine($"About to run tool: {input.ToolName}");
            // Return permission decision and optionally modify args
            return new PreToolUseHookOutput
            {
                PermissionDecision = "allow", // "allow", "deny", or "ask"
                ModifiedArgs = input.ToolArgs, // Optionally modify tool arguments
                AdditionalContext = "Extra context for the model"
            };
        },

        // Called after each tool execution
        OnPostToolUse = async (input, invocation) =>
        {
            Console.WriteLine($"Tool {input.ToolName} completed");
            return new PostToolUseHookOutput
            {
                AdditionalContext = "Post-execution notes"
            };
        },

        // Called when user submits a prompt
        OnUserPromptSubmitted = async (input, invocation) =>
        {
            Console.WriteLine($"User prompt: {input.Prompt}");
            return new UserPromptSubmittedHookOutput
            {
                ModifiedPrompt = input.Prompt // Optionally modify the prompt
            };
        },

        // Called when session starts
        OnSessionStart = async (input, invocation) =>
        {
            Console.WriteLine($"Session started from: {input.Source}"); // "startup", "resume", "new"
            return new SessionStartHookOutput
            {
                AdditionalContext = "Session initialization context"
            };
        },

        // Called when session ends
        OnSessionEnd = async (input, invocation) =>
        {
            Console.WriteLine($"Session ended: {input.Reason}");
            return null;
        },

        // Called when an error occurs
        OnErrorOccurred = async (input, invocation) =>
        {
            Console.WriteLine($"Error in {input.ErrorContext}: {input.Error}");
            return new ErrorOccurredHookOutput
            {
                ErrorHandling = "retry" // "retry", "skip", or "abort"
            };
        }
    }
});
```

**可用鉤子：**

- `OnPreToolUse` - 在執行前攔截工具呼叫。可允許/拒絕或修改參數。
- `OnPostToolUse` - 在執行後處理工具結果。可修改結果或新增脈絡。
- `OnUserPromptSubmitted` - 攔截使用者提示。在處理前可修改提示內容。
- `OnSessionStart` - 工作階段開始或恢復時執行邏輯。
- `OnSessionEnd` - 工作階段結束時清理或記錄。
- `OnErrorOccurred` - 以重試/略過/中止策略處理錯誤。

## 錯誤處理

```csharp
try
{
    var session = await client.CreateSessionAsync();
    await session.SendAsync(new MessageOptions { Prompt = "Hello" });
}
catch (IOException ex)
{
    Console.Error.WriteLine($"Communication Error: {ex.Message}");
}
catch (Exception ex)
{
    Console.Error.WriteLine($"Error: {ex.Message}");
}
```

## 需求

- .NET 8.0 或更新版本
- 已安裝 GitHub Copilot CLI 並在 PATH 中可用（或提供自訂 `CliPath`）

## 授權

MIT
