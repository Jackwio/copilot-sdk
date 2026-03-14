# 導向與佇列

有兩種互動模式可在代理程式已在處理時送入訊息：**導向（steering）** 可在同一回合中轉向代理程式，**佇列（queueing）** 則會把訊息緩衝，等目前回合結束後依序處理。

## 概覽

當工作階段正在處理回合時，新的訊息可透過 `MessageOptions` 的 `mode` 欄位以兩種模式送入：

| 模式 | 行為 | 使用情境 |
|------|----------|----------|
| `"immediate"`（導向） | 注入 **當前** LLM 回合 | 「其實別建立那個檔案—用另一種方式」 |
| `"enqueue"`（佇列） | 佇列並於當前回合結束後依序處理 | 「完成後也順便修測試」 |

```mermaid
sequenceDiagram
    participant U as User
    participant S as Session
    participant LLM as Agent

    U->>S: send({ prompt: "Refactor auth" })
    S->>LLM: Turn starts

    Note over U,LLM: Agent is busy...

    U->>S: send({ prompt: "Use JWT instead", mode: "immediate" })
    S-->>LLM: Injected into current turn (steering)

    U->>S: send({ prompt: "Then update the docs", mode: "enqueue" })
    S-->>S: Queued for next turn

    LLM->>S: Turn completes (incorporates steering)
    S->>LLM: Processes queued message
    LLM->>S: Turn completes
```

## 導向（Immediate 模式）

導向會將訊息直接注入代理程式的當前回合。代理程式會即時看到訊息並調整回應—適合在不中止回合的情況下修正方向。

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
await client.start();

const session = await client.createSession({
    model: "gpt-4.1",
    onPermissionRequest: async () => ({ kind: "approved" }),
});

// Start a long-running task
const msgId = await session.send({
    prompt: "Refactor the authentication module to use sessions",
});

// While the agent is working, steer it
await session.send({
    prompt: "Actually, use JWT tokens instead of sessions",
    mode: "immediate",
});
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
from copilot import CopilotClient
from copilot.types import PermissionRequestResult

async def main():
    client = CopilotClient()
    await client.start()

    session = await client.create_session({
        "model": "gpt-4.1",
        "on_permission_request": lambda req, inv: PermissionRequestResult(kind="approved"),
    })

    # Start a long-running task
    msg_id = await session.send({
        "prompt": "Refactor the authentication module to use sessions",
    })

    # While the agent is working, steer it
    await session.send({
        "prompt": "Actually, use JWT tokens instead of sessions",
        "mode": "immediate",
    })

    await client.stop()
```

</details>

<details>
<summary><strong>Go</strong></summary>

```go
package main

import (
    "context"
    "log"
    copilot "github.com/github/copilot-sdk/go"
)

func main() {
    ctx := context.Background()
    client := copilot.NewClient(nil)
    if err := client.Start(ctx); err != nil {
        log.Fatal(err)
    }
    defer client.Stop()

    session, err := client.CreateSession(ctx, &copilot.SessionConfig{
        Model: "gpt-4.1",
        OnPermissionRequest: func(req copilot.PermissionRequest, inv copilot.PermissionInvocation) (copilot.PermissionRequestResult, error) {
            return copilot.PermissionRequestResult{Kind: copilot.PermissionRequestResultKindApproved}, nil
        },
    })
    if err != nil {
        log.Fatal(err)
    }

    // Start a long-running task
    _, err = session.Send(ctx, copilot.MessageOptions{
        Prompt: "Refactor the authentication module to use sessions",
    })
    if err != nil {
        log.Fatal(err)
    }

    // While the agent is working, steer it
    _, err = session.Send(ctx, copilot.MessageOptions{
        Prompt: "Actually, use JWT tokens instead of sessions",
        Mode:   "immediate",
    })
    if err != nil {
        log.Fatal(err)
    }
}
```

</details>

<details>
<summary><strong>.NET</strong></summary>

```csharp
using GitHub.Copilot.SDK;

await using var client = new CopilotClient();
await using var session = await client.CreateSessionAsync(new SessionConfig
{
    Model = "gpt-4.1",
    OnPermissionRequest = (req, inv) =>
        Task.FromResult(new PermissionRequestResult { Kind = PermissionRequestResultKind.Approved }),
});

// Start a long-running task
var msgId = await session.SendAsync(new MessageOptions
{
    Prompt = "Refactor the authentication module to use sessions"
});

// While the agent is working, steer it
await session.SendAsync(new MessageOptions
{
    Prompt = "Actually, use JWT tokens instead of sessions",
    Mode = "immediate"
});
```

</details>

### 導向在內部如何運作

1. 訊息會加入執行環境的 `ImmediatePromptProcessor` 佇列
2. 在當前回合的下一個 LLM 請求前，處理器會把訊息注入對話
3. 代理程式將導向訊息視為新的使用者訊息並調整回應
4. 若回合在導向訊息處理前就完成，訊息會自動移至一般佇列，於下一回合處理

> **注意：** 導向訊息在當前回合為 best-effort。若代理程式已提交工具呼叫，導向會在該呼叫完成後生效，但仍在同一回合內。

## 佇列（Enqueue 模式）

佇列會在目前回合完成後依序處理訊息。每個佇列訊息會啟動自己的完整回合。這是預設模式—若省略 `mode`，SDK 會使用 `"enqueue"`。

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
await client.start();

const session = await client.createSession({
    model: "gpt-4.1",
    onPermissionRequest: async () => ({ kind: "approved" }),
});

// Send an initial task
await session.send({ prompt: "Set up the project structure" });

// Queue follow-up tasks while the agent is busy
await session.send({
    prompt: "Add unit tests for the auth module",
    mode: "enqueue",
});

await session.send({
    prompt: "Update the README with setup instructions",
    mode: "enqueue",
});

// Messages are processed in FIFO order after each turn completes
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
from copilot import CopilotClient
from copilot.types import PermissionRequestResult

async def main():
    client = CopilotClient()
    await client.start()

    session = await client.create_session({
        "model": "gpt-4.1",
        "on_permission_request": lambda req, inv: PermissionRequestResult(kind="approved"),
    })

    # Send an initial task
    await session.send({"prompt": "Set up the project structure"})

    # Queue follow-up tasks while the agent is busy
    await session.send({
        "prompt": "Add unit tests for the auth module",
        "mode": "enqueue",
    })

    await session.send({
        "prompt": "Update the README with setup instructions",
        "mode": "enqueue",
    })

    # Messages are processed in FIFO order after each turn completes
    await client.stop()
```

</details>

<details>
<summary><strong>Go</strong></summary>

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
	client.Start(ctx)

	session, _ := client.CreateSession(ctx, &copilot.SessionConfig{
		Model: "gpt-4.1",
		OnPermissionRequest: func(req copilot.PermissionRequest, inv copilot.PermissionInvocation) (copilot.PermissionRequestResult, error) {
			return copilot.PermissionRequestResult{Kind: copilot.PermissionRequestResultKindApproved}, nil
		},
	})

	session.Send(ctx, copilot.MessageOptions{
		Prompt: "Set up the project structure",
	})

	session.Send(ctx, copilot.MessageOptions{
		Prompt: "Add unit tests for the auth module",
		Mode:   "enqueue",
	})

	session.Send(ctx, copilot.MessageOptions{
		Prompt: "Update the README with setup instructions",
		Mode:   "enqueue",
	})
}
```
<!-- /docs-validate: hidden -->

```go
// Send an initial task
session.Send(ctx, copilot.MessageOptions{
    Prompt: "Set up the project structure",
})

// Queue follow-up tasks while the agent is busy
session.Send(ctx, copilot.MessageOptions{
    Prompt: "Add unit tests for the auth module",
    Mode:   "enqueue",
})

session.Send(ctx, copilot.MessageOptions{
    Prompt: "Update the README with setup instructions",
    Mode:   "enqueue",
})

// Messages are processed in FIFO order after each turn completes
```

</details>

<details>
<summary><strong>.NET</strong></summary>

<!-- docs-validate: hidden -->
```csharp
using GitHub.Copilot.SDK;

public static class QueueingExample
{
    public static async Task Main()
    {
        await using var client = new CopilotClient();
        await using var session = await client.CreateSessionAsync(new SessionConfig
        {
            Model = "gpt-4.1",
            OnPermissionRequest = (req, inv) =>
                Task.FromResult(new PermissionRequestResult { Kind = PermissionRequestResultKind.Approved }),
        });

        await session.SendAsync(new MessageOptions
        {
            Prompt = "Set up the project structure"
        });

        await session.SendAsync(new MessageOptions
        {
            Prompt = "Add unit tests for the auth module",
            Mode = "enqueue"
        });

        await session.SendAsync(new MessageOptions
        {
            Prompt = "Update the README with setup instructions",
            Mode = "enqueue"
        });
    }
}
```
<!-- /docs-validate: hidden -->

```csharp
// Send an initial task
await session.SendAsync(new MessageOptions
{
    Prompt = "Set up the project structure"
});

// Queue follow-up tasks while the agent is busy
await session.SendAsync(new MessageOptions
{
    Prompt = "Add unit tests for the auth module",
    Mode = "enqueue"
});

await session.SendAsync(new MessageOptions
{
    Prompt = "Update the README with setup instructions",
    Mode = "enqueue"
});

// Messages are processed in FIFO order after each turn completes
```

</details>

### 佇列在內部如何運作

1. 訊息以 `QueuedItem` 加入工作階段的 `itemQueue`
2. 當目前回合完成且工作階段閒置時，`processQueuedItems()` 會執行
3. 依 FIFO 順序取出訊息—每則訊息會觸發完整代理回合
4. 若回合結束時仍有導向訊息待處理，會移到佇列前端
5. 持續處理直到佇列清空，接著工作階段送出 idle 事件

## 組合導向與佇列

你可以在同一個工作階段同時使用兩種模式。導向影響當前回合，而佇列訊息則等待下一回合：

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
const session = await client.createSession({
    model: "gpt-4.1",
    onPermissionRequest: async () => ({ kind: "approved" }),
});

// Start a task
await session.send({ prompt: "Refactor the database layer" });

// Steer the current work
await session.send({
    prompt: "Make sure to keep backwards compatibility with the v1 API",
    mode: "immediate",
});

// Queue a follow-up for after this turn
await session.send({
    prompt: "Now add migration scripts for the schema changes",
    mode: "enqueue",
});
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
session = await client.create_session({
    "model": "gpt-4.1",
    "on_permission_request": lambda req, inv: PermissionRequestResult(kind="approved"),
})

# Start a task
await session.send({"prompt": "Refactor the database layer"})

# Steer the current work
await session.send({
    "prompt": "Make sure to keep backwards compatibility with the v1 API",
    "mode": "immediate",
})

# Queue a follow-up for after this turn
await session.send({
    "prompt": "Now add migration scripts for the schema changes",
    "mode": "enqueue",
})
```

</details>

## 導向與佇列如何選擇

| 情境 | 模式 | 原因 |
|----------|---------|-----|
| 代理程式走錯方向 | **導向** | 在不失去進度的情況下修正當前回合 |
| 你想到代理程式也應該做的事 | **佇列** | 不干擾目前工作；下一回合執行 |
| 代理程式即將犯錯 | **導向** | 在錯誤提交前介入 |
| 想串接多個任務 | **佇列** | FIFO 順序可預期的執行 |
| 想為當前任務補充脈絡 | **導向** | 代理程式會納入當前推理 |
| 想批次處理不相關請求 | **佇列** | 每個請求各自完整回合、脈絡清楚 |

## 以導向與佇列打造 UI

以下是建置互動式 UI 的模式，支援兩種送訊息方式：

```typescript
import { CopilotClient, CopilotSession } from "@github/copilot-sdk";

interface PendingMessage {
    prompt: string;
    mode: "immediate" | "enqueue";
    sentAt: Date;
}

class InteractiveChat {
    private session: CopilotSession;
    private isProcessing = false;
    private pendingMessages: PendingMessage[] = [];

    constructor(session: CopilotSession) {
        this.session = session;

        session.on((event) => {
            if (event.type === "session.idle") {
                this.isProcessing = false;
                this.onIdle();
            }
            if (event.type === "assistant.message") {
                this.renderMessage(event);
            }
        });
    }

    async sendMessage(prompt: string): Promise<void> {
        if (!this.isProcessing) {
            this.isProcessing = true;
            await this.session.send({ prompt });
            return;
        }

        // Session is busy — let the user choose how to deliver
        // Your UI would present this choice (e.g., buttons, keyboard shortcuts)
    }

    async steer(prompt: string): Promise<void> {
        this.pendingMessages.push({
            prompt,
            mode: "immediate",
            sentAt: new Date(),
        });
        await this.session.send({ prompt, mode: "immediate" });
    }

    async enqueue(prompt: string): Promise<void> {
        this.pendingMessages.push({
            prompt,
            mode: "enqueue",
            sentAt: new Date(),
        });
        await this.session.send({ prompt, mode: "enqueue" });
    }

    private onIdle(): void {
        this.pendingMessages = [];
        // Update UI to show session is ready for new input
    }

    private renderMessage(event: unknown): void {
        // Render assistant message in your UI
    }
}
```

## API 參考

### MessageOptions

| 語言 | 欄位 | 型別 | 預設 | 說明 |
|----------|-------|------|---------|-------------|
| Node.js | `mode` | `"enqueue" \| "immediate"` | `"enqueue"` | 訊息傳遞模式 |
| Python | `mode` | `Literal["enqueue", "immediate"]` | `"enqueue"` | 訊息傳遞模式 |
| Go | `Mode` | `string` | `"enqueue"` | 訊息傳遞模式 |
| .NET | `Mode` | `string?` | `"enqueue"` | 訊息傳遞模式 |

### 傳遞模式

| 模式 | 效果 | 進行中回合 | 閒置時 |
|------|--------|-------------------|-------------|
| `"enqueue"` | 佇列至下一回合 | 在 FIFO 佇列中等待 | 立即啟動新回合 |
| `"immediate"` | 注入當前回合 | 在下一次 LLM 呼叫前注入 | 立即啟動新回合 |

> **注意：** 工作階段閒置（未處理）時，兩種模式行為相同—訊息會立刻啟動新回合。

## 最佳實務

1. **預設使用佇列** — 多數訊息請用 `"enqueue"`（或省略 `mode`）。它可預期且不會干擾進行中的工作。

2. **導向僅用於修正** — 當代理程式正走錯方向且你需要在它走遠前介入時，使用 `"immediate"`。

3. **導向訊息要簡潔** — 代理程式需要快速理解修正方向。過長或過複雜的導向訊息可能混淆當前脈絡。

4. **避免過度導向** — 連續快速導向可能降低回合品質。若需要大幅改變方向，考慮中止回合並重新開始。

5. **在 UI 顯示佇列狀態** — 顯示排隊訊息數量，讓使用者知道等待中項目。監聽 idle 事件以清除顯示。

6. **處理導向轉佇列的回退** — 若導向訊息在回合結束後才到達，會自動移入佇列。請讓 UI 反映此轉換。

## 另請參考

- [入門指南](../getting-started.md) — 設定工作階段並送出訊息
- [自訂代理程式](./custom-agents.md) — 定義具範圍限制工具的專門代理程式
- [工作階段鉤子](../hooks/index.md) — 回應工作階段生命週期事件
- [工作階段持久化](./session-persistence.md) — 重啟後恢復工作階段
