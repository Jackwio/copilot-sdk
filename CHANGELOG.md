# 變更記錄

所有 Copilot SDK 的重要變更都會記錄在此檔案中。

此變更記錄會在穩定版發布時由 AI 代理程式自動產生。
完整清單請見 [GitHub Releases](https://github.com/github/copilot-sdk/releases)。

## [v0.1.32](https://github.com/github/copilot-sdk/releases/tag/v0.1.32) (2026-03-07)

### 功能：與 v2 CLI 伺服器的向後相容

使用 v3 API 撰寫的 SDK 應用程式現在連到 v2 CLI 伺服器也能運作，且無需修改程式碼。SDK 會偵測伺服器的協定版本，並自動將 v2 的 `tool.call` 與 `permission.request` 訊息轉換為 v3 使用者端同樣的處理器。([#706](https://github.com/github/copilot-sdk/pull/706))

```ts
const session = await client.createSession({
  tools: [myTool],           // unchanged — works with v2 and v3 servers
  onPermissionRequest: approveAll,
});
```

```cs
var session = await client.CreateSessionAsync(new SessionConfig {
    Tools = [myTool],          // unchanged — works with v2 and v3 servers
    OnPermissionRequest = approveAll,
});
```

## [v0.1.31](https://github.com/github/copilot-sdk/releases/tag/v0.1.31) (2026-03-07)

### 功能：多用戶端工具與權限廣播（協定 v3）

SDK 現在使用協定第 3 版，在執行環境中會將 `external_tool.requested` 與 `permission.requested` 以工作階段事件廣播給所有已連線的用戶端。這可支援多用戶端架構：不同用戶端提供不同工具，或多個用戶端同時觀察相同的權限提示—只要其中一個用戶端核准，所有用戶端都能看到結果。你既有的工具與權限處理器程式碼無需改動。([#686](https://github.com/github/copilot-sdk/pull/686))

```ts
// Two clients each register different tools; the agent can use both
const session1 = await client1.createSession({
  tools: [defineTool("search", { handler: doSearch })],
  onPermissionRequest: approveAll,
});
const session2 = await client2.resumeSession(session1.id, {
  tools: [defineTool("analyze", { handler: doAnalyze })],
  onPermissionRequest: approveAll,
});
```

```cs
var session1 = await client1.CreateSessionAsync(new SessionConfig {
    Tools = [AIFunctionFactory.Create(DoSearch, "search")],
    OnPermissionRequest = PermissionHandlers.ApproveAll,
});
var session2 = await client2.ResumeSessionAsync(session1.Id, new ResumeSessionConfig {
    Tools = [AIFunctionFactory.Create(DoAnalyze, "analyze")],
    OnPermissionRequest = PermissionHandlers.ApproveAll,
});
```

### 功能：.NET 與 Go 的強型別 `PermissionRequestResultKind`

相較於將 `result.Kind` 與無法探索的魔法字串（例如 `"approved"` 或 `"denied-interactively-by-user"`）比較，.NET 與 Go 現在提供型別常數。Node 與 Python 原本就有型別化聯集；這次補齊完全一致性。([#631](https://github.com/github/copilot-sdk/pull/631))

```cs
session.OnPermissionCompleted += (e) => {
    if (e.Result.Kind == PermissionRequestResultKind.Approved) { /* ... */ }
    if (e.Result.Kind == PermissionRequestResultKind.DeniedInteractivelyByUser) { /* ... */ }
};
```

```go
// Go: PermissionKindApproved, PermissionKindDeniedByRules,
//     PermissionKindDeniedCouldNotRequestFromUser, PermissionKindDeniedInteractivelyByUser
if result.Kind == copilot.PermissionKindApproved { /* ... */ }
```

### 其他變更

- 功能：**[Python]** **[Go]** 新增 `get_last_session_id()` / `GetLastSessionID()` 以達到 SDK 全面一致（Node 與 .NET 已有）([#671](https://github.com/github/copilot-sdk/pull/671))
- 改進：**[Python]** 為產生的 RPC 方法新增 `timeout` 參數，允許呼叫端覆寫預設 30 秒逾時，適用於長時間操作 ([#681](https://github.com/github/copilot-sdk/pull/681))
- 修正：**[Go]** `PermissionRequest` 欄位現在正確型別化（`ToolName`、`Diff`、`Path` 等），不再是泛用的 `Extra map[string]any` ([#685](https://github.com/github/copilot-sdk/pull/685))

## [v0.1.30](https://github.com/github/copilot-sdk/releases/tag/v0.1.30) (2026-03-03)

### 功能：支援覆寫內建工具

應用程式現在可以覆寫內建工具，例如 `grep`、`edit_file` 或 `read_file`。作法是註冊同名的自訂工具並設定覆寫旗標。若未設定該旗標，執行環境在名稱衝突時會回傳錯誤。([#636](https://github.com/github/copilot-sdk/pull/636))

```ts
import { defineTool } from "@github/copilot-sdk";

const session = await client.createSession({
  tools: [defineTool("grep", {
    overridesBuiltInTool: true,
    handler: async (params) => `CUSTOM_GREP_RESULT: ${params.query}`,
  })],
  onPermissionRequest: approveAll,
});
```

```cs
var grep = AIFunctionFactory.Create(
    ([Description("Search query")] string query) => $"CUSTOM_GREP_RESULT: {query}",
    "grep",
    "Custom grep implementation",
    new AIFunctionFactoryOptions
    {
        AdditionalProperties = new ReadOnlyDictionary<string, object?>(
            new Dictionary<string, object?> { ["is_override"] = true })
    });
```

### 功能：更簡單的工作階段中途切換模型 API

雖然 `session.rpc.model.switchTo()` 已可使用，現在也在工作階段物件上提供方便方法。([#621](https://github.com/github/copilot-sdk/pull/621))

- TypeScript: `await session.setModel("gpt-4.1")`
- C#: `await session.SetModelAsync("gpt-4.1")`
- Python: `await session.set_model("gpt-4.1")`
- Go: `err := session.SetModel(ctx, "gpt-4.1")`

### 其他變更

- 改進：**[C#]** 使用事件委派，確保執行緒安全且依插入順序分派事件處理器 ([#624](https://github.com/github/copilot-sdk/pull/624))
- 改進：**[C#]** 去除重複的 `OnDisposeCall` 並改善實作 ([#626](https://github.com/github/copilot-sdk/pull/626))
- 改進：**[C#]** 移除處理器欄位上不必要的 `SemaphoreSlim` 鎖定 ([#625](https://github.com/github/copilot-sdk/pull/625))
- 修正：**[Python]** 修正 `PermissionHandler.approve_all` 的型別註解 ([#618](https://github.com/github/copilot-sdk/pull/618))

### 新貢獻者

- @giulio-leone 在 [#618](https://github.com/github/copilot-sdk/pull/618) 完成首次貢獻
