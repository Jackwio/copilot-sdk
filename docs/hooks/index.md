# 工作階段鉤子

鉤子可在對話生命週期的關鍵節點攔截並自訂 Copilot 工作階段行為。使用鉤子可以：

- **控制工具執行** - 核准、拒絕或修改工具呼叫
- **轉換結果** - 在處理前修改工具輸出
- **補充脈絡** - 在工作階段開始時注入額外資訊
- **處理錯誤** - 實作自訂錯誤處理
- **稽核與記錄** - 追蹤互動以符合合規要求

## 可用鉤子

| 鉤子 | 觸發時機 | 使用情境 |
|------|---------|----------|
| [`onPreToolUse`](./pre-tool-use.md) | 工具執行前 | 權限控制、參數驗證 |
| [`onPostToolUse`](./post-tool-use.md) | 工具執行後 | 結果轉換、記錄 |
| [`onUserPromptSubmitted`](./user-prompt-submitted.md) | 使用者送出訊息時 | 提示修改、過濾 |
| [`onSessionStart`](./session-lifecycle.md#session-start) | 工作階段開始 | 補充脈絡、設定工作階段 |
| [`onSessionEnd`](./session-lifecycle.md#session-end) | 工作階段結束 | 清理、分析 |
| [`onErrorOccurred`](./error-handling.md) | 發生錯誤時 | 自訂錯誤處理 |

## 快速開始

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();

const session = await client.createSession({
  hooks: {
    onPreToolUse: async (input) => {
      console.log(`Tool called: ${input.toolName}`);
      // Allow all tools
      return { permissionDecision: "allow" };
    },
    onPostToolUse: async (input) => {
      console.log(`Tool result: ${JSON.stringify(input.toolResult)}`);
      return null; // No modifications
    },
    onSessionStart: async (input) => {
      return { additionalContext: "User prefers concise answers." };
    },
  },
});
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
from copilot import CopilotClient

async def main():
    client = CopilotClient()
    await client.start()

    async def on_pre_tool_use(input_data, invocation):
        print(f"Tool called: {input_data['toolName']}")
        return {"permissionDecision": "allow"}

    async def on_post_tool_use(input_data, invocation):
        print(f"Tool result: {input_data['toolResult']}")
        return None

    async def on_session_start(input_data, invocation):
        return {"additionalContext": "User prefers concise answers."}

    session = await client.create_session({
        "hooks": {
            "on_pre_tool_use": on_pre_tool_use,
            "on_post_tool_use": on_post_tool_use,
            "on_session_start": on_session_start,
        }
    })
```

</details>

<details>
<summary><strong>Go</strong></summary>

```go
package main

import (
    "context"
    "fmt"
    copilot "github.com/github/copilot-sdk/go"
)

func main() {
    client := copilot.NewClient(nil)

    session, _ := client.CreateSession(context.Background(), &copilot.SessionConfig{
        Hooks: &copilot.SessionHooks{
            OnPreToolUse: func(input copilot.PreToolUseHookInput, inv copilot.HookInvocation) (*copilot.PreToolUseHookOutput, error) {
                fmt.Printf("Tool called: %s\n", input.ToolName)
                return &copilot.PreToolUseHookOutput{
                    PermissionDecision: "allow",
                }, nil
            },
            OnPostToolUse: func(input copilot.PostToolUseHookInput, inv copilot.HookInvocation) (*copilot.PostToolUseHookOutput, error) {
                fmt.Printf("Tool result: %v\n", input.ToolResult)
                return nil, nil
            },
            OnSessionStart: func(input copilot.SessionStartHookInput, inv copilot.HookInvocation) (*copilot.SessionStartHookOutput, error) {
                return &copilot.SessionStartHookOutput{
                    AdditionalContext: "User prefers concise answers.",
                }, nil
            },
        },
    })
    _ = session
}
```

</details>

<details>
<summary><strong>.NET</strong></summary>

```csharp
using GitHub.Copilot.SDK;

var client = new CopilotClient();

var session = await client.CreateSessionAsync(new SessionConfig
{
    Hooks = new SessionHooks
    {
        OnPreToolUse = (input, invocation) =>
        {
            Console.WriteLine($"Tool called: {input.ToolName}");
            return Task.FromResult<PreToolUseHookOutput?>(
                new PreToolUseHookOutput { PermissionDecision = "allow" }
            );
        },
        OnPostToolUse = (input, invocation) =>
        {
            Console.WriteLine($"Tool result: {input.ToolResult}");
            return Task.FromResult<PostToolUseHookOutput?>(null);
        },
        OnSessionStart = (input, invocation) =>
        {
            return Task.FromResult<SessionStartHookOutput?>(
                new SessionStartHookOutput { AdditionalContext = "User prefers concise answers." }
            );
        },
    },
});
```

</details>

## 鉤子呼叫脈絡

每個鉤子都會收到 `invocation` 參數，包含目前工作階段的脈絡資訊：

| 欄位 | 型別 | 說明 |
|-------|------|-------------|
| `sessionId` | string | 目前工作階段 ID |

這能讓鉤子維護狀態或執行與工作階段相關的邏輯。

## 常見模式

### 記錄所有工具呼叫

```typescript
const session = await client.createSession({
  hooks: {
    onPreToolUse: async (input) => {
      console.log(`[${new Date().toISOString()}] Tool: ${input.toolName}, Args: ${JSON.stringify(input.toolArgs)}`);
      return { permissionDecision: "allow" };
    },
    onPostToolUse: async (input) => {
      console.log(`[${new Date().toISOString()}] Result: ${JSON.stringify(input.toolResult)}`);
      return null;
    },
  },
});
```

### 阻擋危險工具

```typescript
const BLOCKED_TOOLS = ["shell", "bash", "exec"];

const session = await client.createSession({
  hooks: {
    onPreToolUse: async (input) => {
      if (BLOCKED_TOOLS.includes(input.toolName)) {
        return {
          permissionDecision: "deny",
          permissionDecisionReason: "Shell access is not permitted",
        };
      }
      return { permissionDecision: "allow" };
    },
  },
});
```

### 加入使用者脈絡

```typescript
const session = await client.createSession({
  hooks: {
    onSessionStart: async () => {
      const userPrefs = await loadUserPreferences();
      return {
        additionalContext: `User preferences: ${JSON.stringify(userPrefs)}`,
      };
    },
  },
});
```

## 鉤子指南

- **[工具使用前鉤子](./pre-tool-use.md)** - 控制工具執行權限
- **[工具使用後鉤子](./post-tool-use.md)** - 轉換工具結果
- **[使用者提示已送出鉤子](./user-prompt-submitted.md)** - 修改使用者提示
- **[工作階段生命週期鉤子](./session-lifecycle.md)** - 工作階段開始與結束
- **[錯誤處理鉤子](./error-handling.md)** - 自訂錯誤處理

## 另請參考

- [入門指南](../getting-started.md)
- [自訂工具](../getting-started.md#step-4-add-a-custom-tool)
- [除錯指南](../troubleshooting/debugging.md)
