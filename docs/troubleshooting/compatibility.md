# SDK 與 CLI 相容性

本文件說明哪些 Copilot CLI 功能可透過 SDK 使用，哪些為 CLI 專用。

## 概覽

Copilot SDK 透過 JSON-RPC 協定與 CLI 溝通。功能必須在此協定中明確暴露，才能在 SDK 使用。許多互動式 CLI 功能與終端機緊密相關，無法以程式方式使用。

## 功能對照

### ✅ SDK 可用

| 功能 | SDK 方法 | 備註 |
|---------|------------|-------|
| **工作階段管理** | | |
| 建立工作階段 | `createSession()` | 完整設定支援 |
| 恢復工作階段 | `resumeSession()` | 搭配無限工作階段工作區 |
| 中斷工作階段 | `disconnect()` | 釋放記憶體內資源 |
| 銷毀工作階段（已淘汰） | `destroy()` | 改用 `disconnect()` |
| 刪除工作階段 | `deleteSession()` | 從儲存中移除 |
| 列出工作階段 | `listSessions()` | 所有已儲存的工作階段 |
| 取得最後一個工作階段 | `getLastSessionId()` | 快速恢復使用 |
| 取得前景工作階段 | `getForegroundSessionId()` | 多工作階段協調 |
| 設定前景工作階段 | `setForegroundSessionId()` | 多工作階段協調 |
| **訊息** | | |
| 送出訊息 | `send()` | 含附件 |
| 送出並等待 | `sendAndWait()` | 阻塞直到完成 |
| 導向（immediate 模式） | `send({ mode: "immediate" })` | 中途插入但不終止回合 |
| 佇列（enqueue 模式） | `send({ mode: "enqueue" })` | 緩衝後依序處理（預設） |
| 檔案附件 | `send({ attachments: [{ type: "file", path }] })` | 影像自動編碼與縮放 |
| 目錄附件 | `send({ attachments: [{ type: "directory", path }] })` | 附加目錄脈絡 |
| 取得歷史 | `getMessages()` | 所有工作階段事件 |
| 中止 | `abort()` | 取消進行中的請求 |
| **工具** | | |
| 註冊自訂工具 | `registerTools()` | 完整 JSON Schema 支援 |
| 工具權限控制 | `onPreToolUse` 鉤子 | 允許/拒絕/詢問 |
| 修改工具結果 | `onPostToolUse` 鉤子 | 轉換結果 |
| 可用/排除工具 | `availableTools`, `excludedTools` 設定 | 篩選工具 |
| **模型** | | |
| 列出模型 | `listModels()` | 含能力、計費、政策 |
| 設定模型（建立時） | 工作階段設定中的 `model` | 每個工作階段 |
| 切換模型（進行中） | `session.setModel()` | 也可用 `session.rpc.model.switchTo()` |
| 取得目前模型 | `session.rpc.model.getCurrent()` | 查詢使用中模型 |
| 推理強度 | `reasoningEffort` 設定 | 限支援模型 |
| **代理模式** | | |
| 取得目前模式 | `session.rpc.mode.get()` | 回傳目前模式 |
| 設定模式 | `session.rpc.mode.set()` | 在模式間切換 |
| **計畫管理** | | |
| 讀取計畫 | `session.rpc.plan.read()` | 取得 plan.md 內容與路徑 |
| 更新計畫 | `session.rpc.plan.update()` | 寫入 plan.md 內容 |
| 刪除計畫 | `session.rpc.plan.delete()` | 移除 plan.md |
| **工作區檔案** | | |
| 列出工作區檔案 | `session.rpc.workspace.listFiles()` | 工作階段工作區中的檔案 |
| 讀取工作區檔案 | `session.rpc.workspace.readFile()` | 讀取檔案內容 |
| 建立工作區檔案 | `session.rpc.workspace.createFile()` | 在工作區建立檔案 |
| **驗證** | | |
| 取得驗證狀態 | `getAuthStatus()` | 檢查登入狀態 |
| 使用權杖 | `githubToken` 選項 | 程式化驗證 |
| **連線** | | |
| Ping | `client.ping()` | 健康檢查與伺服器時間戳 |
| 取得伺服器狀態 | `client.getStatus()` | 協定版本與伺服器資訊 |
| **MCP 伺服器** | | |
| 本機/stdio 伺服器 | `mcpServers` 設定 | 啟動行程 |
| 遠端 HTTP/SSE | `mcpServers` 設定 | 連線到服務 |
| **鉤子** | | |
| 工具使用前 | `onPreToolUse` | 權限、修改參數 |
| 工具使用後 | `onPostToolUse` | 修改結果 |
| 使用者提示 | `onUserPromptSubmitted` | 修改提示 |
| 工作階段開始/結束 | `onSessionStart`, `onSessionEnd` | 生命週期含來源/原因 |
| 錯誤處理 | `onErrorOccurred` | 自訂處理 |
| **事件** | | |
| 所有工作階段事件 | `on()`, `once()` | 40+ 種事件類型 |
| 串流 | `streaming: true` | delta 事件 |
| **工作階段設定** | | |
| 自訂代理 | `customAgents` 設定 | 定義專門化代理 |
| 系統訊息 | `systemMessage` 設定 | 附加或取代 |
| 自訂供應商 | `provider` 設定 | BYOK 支援 |
| 無限工作階段 | `infiniteSessions` 設定 | 自動壓縮 |
| 權限處理器 | `onPermissionRequest` | 核准/拒絕請求 |
| 使用者輸入處理器 | `onUserInputRequest` | 處理 ask_user |
| 技能 | `skillDirectories` 設定 | 自訂技能 |
| 停用技能 | `disabledSkills` 設定 | 停用指定技能 |
| 設定目錄 | `configDir` 設定 | 覆寫預設設定位置 |
| 用戶端名稱 | `clientName` 設定 | 在 User-Agent 中標識應用程式 |
| 工作目錄 | `workingDirectory` 設定 | 設定工作階段 cwd |
| **實驗性** | | |
| 代理管理 | `session.rpc.agent.*` | 列出、選擇、取消選擇、取得目前代理 |
| Fleet 模式 | `session.rpc.fleet.start()` | 平行子代理執行 |
| 手動壓縮 | `session.rpc.compaction.compact()` | 觸發即時壓縮 |

### ❌ SDK 不支援（僅 CLI）

| 功能 | CLI 指令/選項 | 原因 |
|---------|-------------------|--------|
| **工作階段匯出** | | |
| 匯出到檔案 | `--share`, `/share` | 未納入協定 |
| 匯出到 gist | `--share-gist`, `/share gist` | 未納入協定 |
| **互動式 UI** | | |
| Slash 指令 | `/help`, `/clear`, `/exit`, etc. | 僅 TUI |
| 代理選擇對話框 | `/agent` | 互動式 UI |
| Diff 模式對話框 | `/diff` | 互動式 UI |
| 回饋對話框 | `/feedback` | 互動式 UI |
| 主題選擇器 | `/theme` | 終端機 UI |
| 模型選擇器 | `/model` | 互動式 UI（改用 SDK `setModel()`） |
| 複製到剪貼簿 | `/copy` | 終端機特有 |
| 脈絡管理 | `/context` | 互動式 UI |
| **研究與歷史** | | |
| 深度研究 | `/research` | TUI 工作流程含網路搜尋 |
| 工作階段歷史工具 | `/chronicle` | 站立會議、提示、改進、重建索引 |
| **終端機功能** | | |
| 彩色輸出 | `--no-color` | 終端機特有 |
| 螢幕閱讀模式 | `--screen-reader` | 無障礙功能 |
| 豐富 diff 呈現 | `--plain-diff` | 終端機渲染 |
| 啟動橫幅 | `--banner` | 視覺元素 |
| Streamer 模式 | `/streamer-mode` | TUI 顯示模式 |
| 交替螢幕緩衝 | `--alt-screen`, `--no-alt-screen` | 終端機渲染 |
| 滑鼠支援 | `--mouse`, `--no-mouse` | 終端機輸入 |
| **路徑/權限捷徑** | | |
| 允許所有路徑 | `--allow-all-paths` | 使用權限處理器 |
| 允許所有 URL | `--allow-all-urls` | 使用權限處理器 |
| 允許所有權限 | `--yolo`, `--allow-all`, `/allow-all` | 使用權限處理器 |
| 工具細粒度權限 | `--allow-tool`, `--deny-tool` | 使用 `onPreToolUse` 鉤子 |
| URL 存取控制 | `--allow-url`, `--deny-url` | 使用權限處理器 |
| 重設允許工具 | `/reset-allowed-tools` | TUI 指令 |
| **目錄管理** | | |
| 加入目錄 | `/add-dir`, `--add-dir` | 於工作階段設定 |
| 列出目錄 | `/list-dirs` | TUI 指令 |
| 變更目錄 | `/cwd` | TUI 指令 |
| **外掛/MCP 管理** | | |
| 外掛指令 | `/plugin` | 互動式管理 |
| MCP 伺服器管理 | `/mcp` | 互動式 UI |
| **帳號管理** | | |
| 登入流程 | `/login`, `copilot auth login` | OAuth 裝置流程 |
| 登出 | `/logout`, `copilot auth logout` | 直接 CLI |
| 使用者資訊 | `/user` | TUI 指令 |
| **工作階段操作** | | |
| 清除對話 | `/clear` | 僅 TUI |
| 計畫檢視 | `/plan` | 僅 TUI（改用 SDK `session.rpc.plan.*`） |
| 工作階段管理 | `/session`, `/resume`, `/rename` | TUI 工作流程 |
| Fleet 模式（互動） | `/fleet` | 僅 TUI（改用 SDK `session.rpc.fleet.start()`） |
| **技能管理** | | |
| 管理技能 | `/skills` | 互動式 UI |
| **任務管理** | | |
| 檢視背景任務 | `/tasks` | TUI 指令 |
| **使用量與統計** | | |
| 權杖使用量 | `/usage` | 訂閱 usage 事件 |
| **程式碼審查** | | |
| 審查變更 | `/review` | TUI 指令 |
| **委派** | | |
| 委派到 PR | `/delegate` | TUI 工作流程 |
| **終端機設定** | | |
| Shell 整合 | `/terminal-setup` | Shell 特有 |
| **開發** | | |
| 切換實驗性 | `/experimental`, `--experimental` | 執行期旗標 |
| 自訂指示控制 | `--no-custom-instructions` | CLI 旗標 |
| 診斷工作階段 | `/diagnose` | TUI 指令 |
| 檢視/管理指示 | `/instructions` | TUI 指令 |
| 收集除錯紀錄 | `/collect-debug-logs` | 診斷工具 |
| 重新索引工作區 | `/reindex` | TUI 指令 |
| IDE 整合 | `/ide` | IDE 專屬流程 |
| **非互動模式** | | |
| Prompt 模式 | `-p`, `--prompt` | 單次執行 |
| 互動式 Prompt | `-i`, `--interactive` | 自動執行後進入互動 |
| 安靜輸出 | `-s`, `--silent` | 便於腳本 |
| 繼續工作階段 | `--continue` | 恢復最近一次 |
| 代理選擇 | `--agent <agent>` | CLI 旗標 |

## 替代方案

### 工作階段匯出

`--share` 選項無法透過 SDK 使用。可用替代方案：

1. **手動收集事件** - 訂閱工作階段事件並自行建立匯出：
   ```typescript
   const events: SessionEvent[] = [];
   session.on((event) => events.push(event));
   // ... after conversation ...
   const messages = await session.getMessages();
   // Format as markdown yourself
   ```

2. **直接使用 CLI 匯出** - 以 `--share` 執行 CLI 進行單次匯出。

### 權限控制

SDK 採用 **預設拒絕** 的權限模型。所有權限請求（檔案寫入、shell 指令、URL 擷取等）都會被拒絕，除非你的應用程式提供 `onPermissionRequest` 處理器。

請用權限處理器取代 `--allow-all-paths` 或 `--yolo`：

```typescript
const session = await client.createSession({
  onPermissionRequest: approveAll,
});
```

### 權杖使用量追蹤

取代 `/usage`，請訂閱 usage 事件：

```typescript
session.on("assistant.usage", (event) => {
  console.log("Tokens used:", {
    input: event.data.inputTokens,
    output: event.data.outputTokens,
  });
});
```

### 脈絡壓縮

取代 `/compact`，請設定自動壓縮或手動觸發：

```typescript
// Automatic compaction via config
const session = await client.createSession({
  infiniteSessions: {
    enabled: true,
    backgroundCompactionThreshold: 0.80,  // Start background compaction at 80% context utilization
    bufferExhaustionThreshold: 0.95,      // Block and compact at 95% context utilization
  },
});

// Manual compaction (experimental)
const result = await session.rpc.compaction.compact();
console.log(`Removed ${result.tokensRemoved} tokens, ${result.messagesRemoved} messages`);
```

> **注意：** 門檻是脈絡使用率（0.0-1.0），不是絕對權杖數。

### 計畫管理

以程式方式讀寫工作階段計畫：

```typescript
// Read the current plan
const plan = await session.rpc.plan.read();
if (plan.exists) {
  console.log(plan.content);
}

// Update the plan
await session.rpc.plan.update({ content: "# My Plan\n- Step 1\n- Step 2" });

// Delete the plan
await session.rpc.plan.delete();
```

### 訊息導向

在不終止目前 LLM 回合的情況下插入訊息：

```typescript
// Steer the agent mid-turn
await session.send({ prompt: "Focus on error handling first", mode: "immediate" });

// Default: enqueue for next turn
await session.send({ prompt: "Next, add tests" });
```

## 協定限制

SDK 只能存取 CLI 的 JSON-RPC 協定所暴露的功能。若你需要未提供的 CLI 功能：

1. **先找替代方案** - 很多功能已有 SDK 等價方案（見上方替代方案）
2. **直接使用 CLI** - 單次操作可直接呼叫 CLI
3. **提出需求** - 開 issue 請求協定支援

## 版本相容性

| SDK 協定範圍 | CLI 協定版本 | 相容性 |
|--------------------|---------------------|---------------|
| v2–v3 | v3 | 完整支援 |
| v2–v3 | v2 | 透過自動 v2 轉接器支援 |

SDK 會在啟動時與 CLI 協商協定版本。SDK 支援第 2 到第 3 版協定。連線到 v2 CLI 伺服器時，SDK 會自動將 `tool.call` 與 `permission.request` 訊息轉換為 v3 的事件模型 — 不需要修改程式碼。

執行階段查詢版本：

```typescript
const status = await client.getStatus();
console.log("Protocol version:", status.protocolVersion);
```

## 另請參考

- [入門指南](../getting-started.md)
- [鉤子文件](../hooks/index.md)
- [MCP 伺服器指南](../features/mcp.md)
- [除錯指南](./debugging.md)
