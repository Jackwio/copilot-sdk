# 工作階段恢復與持久化

本指南帶你了解 SDK 的工作階段持久化能力—如何暫停工作、稍後恢復，以及在生產環境中管理工作階段。

## 工作階段如何運作

建立工作階段時，Copilot CLI 會維護對話歷史、工具狀態與規劃脈絡。預設狀態只存在記憶體中，工作階段結束就會消失。啟用持久化後，你可以在重啟、容器遷移，甚至不同用戶端實例之間恢復工作階段。

```mermaid
flowchart LR
    A[🆕 Create] --> B[⚡ Active] --> C[💾 Paused] --> D[🔄 Resume]
    D --> B
```

| 狀態 | 發生什麼 |
|-------|--------------|
| **Create** | 指派 `session_id` |
| **Active** | 發送提示、工具呼叫、回應 |
| **Paused** | 狀態儲存到磁碟 |
| **Resume** | 從磁碟載入狀態 |

## 快速開始：建立可恢復工作階段

可恢復工作階段的關鍵是提供你自己的 `session_id`。若未提供，SDK 會產生隨機 ID，之後無法恢復該工作階段。

### TypeScript

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();

// Create a session with a meaningful ID
const session = await client.createSession({
  sessionId: "user-123-task-456",
  model: "gpt-5.2-codex",
});

// Do some work...
await session.sendAndWait({ prompt: "Analyze my codebase" });

// Session state is automatically persisted
// You can safely close the client
```

### Python

```python
from copilot import CopilotClient

client = CopilotClient()
await client.start()

# Create a session with a meaningful ID
session = await client.create_session({
    "session_id": "user-123-task-456",
    "model": "gpt-5.2-codex",
})

# Do some work...
await session.send_and_wait({"prompt": "Analyze my codebase"})

# Session state is automatically persisted
```

### Go

<!-- docs-validate: hidden -->
```go
package main

import (
	"context"
	copilot "github.com/github/copilot-sdk/go"
)

func main() {
	ctx := context.Background()
	client := copilot.NewClient(nil)

	session, _ := client.CreateSession(ctx, &copilot.SessionConfig{
		SessionID: "user-123-task-456",
		Model:     "gpt-5.2-codex",
		OnPermissionRequest: func(req copilot.PermissionRequest, inv copilot.PermissionInvocation) (copilot.PermissionRequestResult, error) {
			return copilot.PermissionRequestResult{Kind: copilot.PermissionRequestResultKindApproved}, nil
		},
	})

	session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "Analyze my codebase"})
	_ = session
}
```
<!-- /docs-validate: hidden -->

```go
ctx := context.Background()
client := copilot.NewClient(nil)

// Create a session with a meaningful ID
session, _ := client.CreateSession(ctx, &copilot.SessionConfig{
    SessionID: "user-123-task-456",
    Model:     "gpt-5.2-codex",
})

// Do some work...
session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "Analyze my codebase"})

// Session state is automatically persisted
```

### C# (.NET)

```csharp
using GitHub.Copilot.SDK;

var client = new CopilotClient();

// Create a session with a meaningful ID
var session = await client.CreateSessionAsync(new SessionConfig
{
    SessionId = "user-123-task-456",
    Model = "gpt-5.2-codex",
});

// Do some work...
await session.SendAndWaitAsync(new MessageOptions { Prompt = "Analyze my codebase" });

// Session state is automatically persisted
```

## 恢復工作階段

之後—幾分鐘、幾小時甚至幾天—你都可以從中斷處繼續。

```mermaid
flowchart LR
    subgraph Day1["Day 1"]
        A1[Client A:<br/>createSession] --> A2[Work...]
    end
    
    A2 --> S[(💾 Storage:<br/>~/.copilot/session-state/)]
    S --> B1
    
    subgraph Day2["Day 2"]
        B1[Client B:<br/>resumeSession] --> B2[Continue]
    end
```

### TypeScript

```typescript
// Resume from a different client instance (or after restart)
const session = await client.resumeSession("user-123-task-456");

// Continue where you left off
await session.sendAndWait({ prompt: "What did we discuss earlier?" });
```

### Python

```python
# Resume from a different client instance (or after restart)
session = await client.resume_session("user-123-task-456")

# Continue where you left off
await session.send_and_wait({"prompt": "What did we discuss earlier?"})
```

### Go

<!-- docs-validate: hidden -->
```go
package main

import (
	"context"
	copilot "github.com/github/copilot-sdk/go"
)

func main() {
	ctx := context.Background()
	client := copilot.NewClient(nil)

	session, _ := client.ResumeSession(ctx, "user-123-task-456", nil)

	session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "What did we discuss earlier?"})
	_ = session
}
```
<!-- /docs-validate: hidden -->

```go
ctx := context.Background()

// Resume from a different client instance (or after restart)
session, _ := client.ResumeSession(ctx, "user-123-task-456", nil)

// Continue where you left off
session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "What did we discuss earlier?"})
```

### C# (.NET)

<!-- docs-validate: hidden -->
```csharp
using GitHub.Copilot.SDK;

public static class ResumeSessionExample
{
    public static async Task Main()
    {
        await using var client = new CopilotClient();

        var session = await client.ResumeSessionAsync("user-123-task-456", new ResumeSessionConfig
        {
            OnPermissionRequest = (req, inv) =>
                Task.FromResult(new PermissionRequestResult { Kind = PermissionRequestResultKind.Approved }),
        });

        await session.SendAndWaitAsync(new MessageOptions { Prompt = "What did we discuss earlier?" });
    }
}
```
<!-- /docs-validate: hidden -->

```csharp
// Resume from a different client instance (or after restart)
var session = await client.ResumeSessionAsync("user-123-task-456");

// Continue where you left off
await session.SendAndWaitAsync(new MessageOptions { Prompt = "What did we discuss earlier?" });
```

## 恢復選項

恢復工作階段時，你可以選擇重新設定多項參數。當你需要更換模型、更新工具設定或修改行為時特別有用。

| 選項 | 說明 |
|--------|-------------|
| `model` | 變更恢復後工作階段的模型 |
| `systemMessage` | 覆寫或擴充系統提示 |
| `availableTools` | 限制可用工具 |
| `excludedTools` | 停用特定工具 |
| `provider` | 重新提供 BYOK 憑證（BYOK 工作階段必填） |
| `reasoningEffort` | 調整推理強度 |
| `streaming` | 啟用/停用串流回應 |
| `workingDirectory` | 變更工作目錄 |
| `configDir` | 覆寫設定目錄 |
| `mcpServers` | 設定 MCP 伺服器 |
| `customAgents` | 設定自訂代理程式 |
| `agent` | 以名稱預選自訂代理程式 |
| `skillDirectories` | 載入技能的目錄 |
| `disabledSkills` | 停用的技能 |
| `infiniteSessions` | 設定無限工作階段行為 |

### 範例：在恢復時更換模型

```typescript
// Resume with a different model
const session = await client.resumeSession("user-123-task-456", {
  model: "claude-sonnet-4",  // Switch to a different model
  reasoningEffort: "high",   // Increase reasoning effort
});
```

## 在恢復工作階段時使用 BYOK（Bring Your Own Key）

使用自有 API 金鑰時，恢復時必須再次提供供應商設定。出於安全考量，API 金鑰不會持久化到磁碟。

```typescript
// Original session with BYOK
const session = await client.createSession({
  sessionId: "user-123-task-456",
  model: "gpt-5.2-codex",
  provider: {
    type: "azure",
    endpoint: "https://my-resource.openai.azure.com",
    apiKey: process.env.AZURE_OPENAI_KEY,
    deploymentId: "my-gpt-deployment",
  },
});

// When resuming, you MUST re-provide the provider config
const resumed = await client.resumeSession("user-123-task-456", {
  provider: {
    type: "azure",
    endpoint: "https://my-resource.openai.azure.com",
    apiKey: process.env.AZURE_OPENAI_KEY,  // Required again
    deploymentId: "my-gpt-deployment",
  },
});
```

## 會持久化哪些內容？

工作階段狀態會儲存在 `~/.copilot/session-state/{sessionId}/`：

```
~/.copilot/session-state/
└── user-123-task-456/
    ├── checkpoints/           # Conversation history snapshots
    │   ├── 001.json          # Initial state
    │   ├── 002.json          # After first interaction
    │   └── ...               # Incremental checkpoints
    ├── plan.md               # Agent's planning state (if any)
    └── files/                # Session artifacts
        ├── analysis.md       # Files the agent created
        └── notes.txt         # Working documents
```

| 資料 | 是否持久化 | 說明 |
|------|------------|-------|
| 對話歷史 | ✅ 是 | 完整訊息串 |
| 工具呼叫結果 | ✅ 是 | 快取以供脈絡使用 |
| 代理程式規劃狀態 | ✅ 是 | `plan.md` 檔案 |
| 工作階段產出物 | ✅ 是 | 位於 `files/` 目錄 |
| 供應商/API 金鑰 | ❌ 否 | 安全考量：需再次提供 |
| 記憶體內工具狀態 | ❌ 否 | 工具應設計為無狀態 |

## 工作階段 ID 最佳實務

選擇能編碼擁有者與用途的工作階段 ID，讓稽核與清理更容易。

| 模式 | 範例 | 使用情境 |
|---------|---------|----------|
| ❌ `abc123` | 隨機 ID | 難稽核、無擁有者資訊 |
| ✅ `user-{userId}-{taskId}` | `user-alice-pr-review-42` | 多使用者應用 |
| ✅ `tenant-{tenantId}-{workflow}` | `tenant-acme-onboarding` | 多租戶 SaaS |
| ✅ `{userId}-{taskId}-{timestamp}` | `alice-deploy-1706932800` | 依時間清理 |

**結構化 ID 的優點：**
- 易於稽核：「列出使用者 alice 的所有工作階段」
- 易於清理：「刪除超過 X 的工作階段」
- 自然存取控制：可從工作階段 ID 解析出使用者 ID

### 範例：產生工作階段 ID

```typescript
function createSessionId(userId: string, taskType: string): string {
  const timestamp = Date.now();
  return `${userId}-${taskType}-${timestamp}`;
}

const sessionId = createSessionId("alice", "code-review");
// → "alice-code-review-1706932800000"
```

```python
import time

def create_session_id(user_id: str, task_type: str) -> str:
    timestamp = int(time.time())
    return f"{user_id}-{task_type}-{timestamp}"

session_id = create_session_id("alice", "code-review")
# → "alice-code-review-1706932800"
```

## 管理工作階段生命週期

### 列出活躍工作階段

```typescript
// List all sessions
const sessions = await client.listSessions();
console.log(`Found ${sessions.length} sessions`);

for (const session of sessions) {
  console.log(`- ${session.sessionId} (created: ${session.createdAt})`);
}

// Filter sessions by repository
const repoSessions = await client.listSessions({ repository: "owner/repo" });
```

### 清理舊工作階段

```typescript
async function cleanupExpiredSessions(maxAgeMs: number) {
  const sessions = await client.listSessions();
  const now = Date.now();
  
  for (const session of sessions) {
    const age = now - new Date(session.createdAt).getTime();
    if (age > maxAgeMs) {
      await client.deleteSession(session.sessionId);
      console.log(`Deleted expired session: ${session.sessionId}`);
    }
  }
}

// Clean up sessions older than 24 hours
await cleanupExpiredSessions(24 * 60 * 60 * 1000);
```

### 中斷工作階段連線（`disconnect`）

當任務完成時，請明確中斷工作階段，而不是等待逾時。這會釋放記憶體資源，但 **保留磁碟上的工作階段資料**，因此之後仍可恢復：

```typescript
try {
  // Do work...
  await session.sendAndWait({ prompt: "Complete the task" });
  
  // Task complete — release in-memory resources (session can be resumed later)
  await session.disconnect();
} catch (error) {
  // Clean up even on error
  await session.disconnect();
  throw error;
}
```

各 SDK 也提供語言慣用的自動清理模式：

| 語言 | 模式 | 範例 |
|----------|---------|---------|
| **TypeScript** | `Symbol.asyncDispose` | `await using session = await client.createSession(config);` |
| **Python** | `async with` 內容管理器 | `async with await client.create_session(config) as session:` |
| **C#** | `IAsyncDisposable` | `await using var session = await client.CreateSessionAsync(config);` |
| **Go** | `defer` | `defer session.Disconnect()` |

> **注意：** `destroy()` 已被 `disconnect()` 取代。現有使用 `destroy()` 的程式碼仍可運作，但建議遷移。

### 永久刪除工作階段（`deleteSession`）

若要永久移除工作階段及其所有磁碟資料（對話歷史、規劃狀態、產出物），請使用 `deleteSession`。此操作不可逆—刪除後 **無法** 恢復：

```typescript
// Permanently remove session data
await client.deleteSession("user-123-task-456");
```

> **`disconnect()` vs `deleteSession()`：** `disconnect()` 釋放記憶體資源但保留磁碟資料，以便稍後恢復。`deleteSession()` 會永久移除所有資料（含磁碟檔案）。

## 自動清理：閒置逾時

CLI 內建 30 分鐘閒置逾時。沒有活動的工作階段會被自動清理：

```mermaid
flowchart LR
    A["⚡ Last Activity"] --> B["⏳ 25 min<br/>timeout_warning"] --> C["🧹 30 min<br/>destroyed"]
```

監聽閒置事件以了解工作何時完成：

```typescript
session.on("session.idle", (event) => {
  console.log(`Session idle for ${event.idleDurationMs}ms`);
});
```

## 部署模式

### 模式 1：每位使用者一個 CLI 伺服器（建議）

最適合：強隔離、多租戶環境、Azure 動態工作階段（Azure Dynamic Sessions）。

```mermaid
flowchart LR
    subgraph Users[" "]
        UA[User A] --> CA[CLI A]
        UB[User B] --> CB[CLI B]
        UC[User C] --> CC[CLI C]
    end
    CA --> SA[(Storage A)]
    CB --> SB[(Storage B)]
    CC --> SC[(Storage C)]
```

**優點：** ✅ 完整隔離 | ✅ 安全簡單 | ✅ 易於擴充

### 模式 2：共享 CLI 伺服器（資源效率高）

最適合：內部工具、信任環境、資源受限部署。

```mermaid
flowchart LR
    UA[User A] --> CLI
    UB[User B] --> CLI
    UC[User C] --> CLI
    CLI[🖥️ Shared CLI] --> SA[Session A]
    CLI --> SB[Session B]
    CLI --> SC[Session C]
```

**要求：**
- ⚠️ 每位使用者需唯一工作階段 ID
- ⚠️ 應用層存取控制
- ⚠️ 操作前驗證工作階段 ID

```typescript
// Application-level access control for shared CLI
async function resumeSessionWithAuth(
  client: CopilotClient,
  sessionId: string,
  currentUserId: string
): Promise<Session> {
  // Parse user from session ID
  const [sessionUserId] = sessionId.split("-");
  
  if (sessionUserId !== currentUserId) {
    throw new Error("Access denied: session belongs to another user");
  }
  
  return client.resumeSession(sessionId);
}
```

## Azure 動態工作階段（Azure Dynamic Sessions）

針對可無伺服器/容器部署、容器可能重啟或遷移的情境：

### 掛載持久化儲存

工作階段狀態目錄必須掛載到持久化儲存：

```yaml
# Azure Container Instance example
containers:
  - name: copilot-agent
    image: my-agent:latest
    volumeMounts:
      - name: session-storage
        mountPath: /home/app/.copilot/session-state

volumes:
  - name: session-storage
    azureFile:
      shareName: copilot-sessions
      storageAccountName: myaccount
```

```mermaid
flowchart LR
    subgraph Before["Container A"]
        CLI1[CLI + Session X]
    end
    
    CLI1 --> |persist| Azure[(☁️ Azure File Share)]
    Azure --> |restore| CLI2
    
    subgraph After["Container B (restart)"]
        CLI2[CLI + Session X]
    end
```

**工作階段可跨容器重啟存活！**

## 長流程的無限工作階段

對可能超出脈絡限制的工作流程，可啟用無限工作階段與自動壓縮：

```typescript
const session = await client.createSession({
  sessionId: "long-workflow-123",
  infiniteSessions: {
    enabled: true,
    backgroundCompactionThreshold: 0.80,  // Start compaction at 80% context
    bufferExhaustionThreshold: 0.95,      // Block at 95% if needed
  },
});
```

> **注意：** 門檻是脈絡使用率（0.0-1.0），不是絕對權杖數。詳情請見 [相容性指南](../troubleshooting/compatibility.md)。

## 限制與注意事項

| 限制 | 說明 | 緩解方式 |
|------------|-------------|------------|
| **BYOK 需重新驗證** | API 金鑰不會持久化 | 將金鑰存放在秘密管理服務中；恢復時再提供 |
| **可寫入儲存** | `~/.copilot/session-state/` 必須可寫 | 容器中掛載持久化磁碟 |
| **無工作階段鎖定** | 同一工作階段的並行存取行為未定義 | 實作應用層鎖定或佇列 |
| **工具狀態不持久化** | 記憶體內工具狀態會遺失 | 將工具設計為無狀態或自行持久化 |

### 處理並行存取

SDK 沒有內建工作階段鎖定。若多個用戶端可能同時存取同一工作階段：

```typescript
// Option 1: Application-level locking with Redis
import Redis from "ioredis";

const redis = new Redis();

async function withSessionLock<T>(
  sessionId: string,
  fn: () => Promise<T>
): Promise<T> {
  const lockKey = `session-lock:${sessionId}`;
  const acquired = await redis.set(lockKey, "locked", "NX", "EX", 300);
  
  if (!acquired) {
    throw new Error("Session is in use by another client");
  }
  
  try {
    return await fn();
  } finally {
    await redis.del(lockKey);
  }
}

// Usage
await withSessionLock("user-123-task-456", async () => {
  const session = await client.resumeSession("user-123-task-456");
  await session.sendAndWait({ prompt: "Continue the task" });
});
```

## 摘要

| 功能 | 使用方式 |
|---------|------------|
| **建立可恢復工作階段** | 提供自訂 `sessionId` |
| **恢復工作階段** | `client.resumeSession(sessionId)` |
| **BYOK 恢復** | 重新提供 `provider` 設定 |
| **列出工作階段** | `client.listSessions(filter?)` |
| **中斷活躍工作階段** | `session.disconnect()` — 釋放記憶體資源；保留磁碟資料以便恢復 |
| **永久刪除工作階段** | `client.deleteSession(sessionId)` — 永久移除磁碟上所有資料；不可恢復 |
| **容器化部署** | 將 `~/.copilot/session-state/` 掛載到持久化儲存 |

## 下一步

- [鉤子總覽](../hooks/index.md) - 用鉤子自訂工作階段行為
- [相容性指南](../troubleshooting/compatibility.md) - SDK 與 CLI 功能比較
- [除錯指南](../troubleshooting/debugging.md) - 排查工作階段問題
