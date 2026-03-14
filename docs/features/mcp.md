# 在 GitHub Copilot SDK 中使用 MCP 伺服器

Copilot SDK 可整合 **MCP 伺服器**（Model Context Protocol），以外部工具擴充助理能力。MCP 伺服器以獨立行程執行，對外提供 Copilot 可在對話中呼叫的工具（函式）。

> **注意：** 這是持續演進的功能。最新討論請見 [issue #36](https://github.com/github/copilot-sdk/issues/36)。

## 什麼是 MCP？

[Model Context Protocol（MCP）](https://modelcontextprotocol.io/) 是一個開放標準，用於讓 AI 助理連結外部工具與資料來源。MCP 伺服器可以：

- 執行程式碼或腳本
- 查詢資料庫
- 存取檔案系統
- 呼叫外部 API
- 以及更多

## 伺服器類型

SDK 支援兩種類型的 MCP 伺服器：

| 類型 | 說明 | 使用情境 |
|------|-------------|----------|
| **Local/Stdio** | 以子行程執行，透過 stdin/stdout 通訊 | 本地工具、檔案存取、自訂腳本 |
| **HTTP/SSE** | 透過 HTTP 存取的遠端伺服器 | 共享服務、雲端託管工具 |

## 設定

### Node.js / TypeScript

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
const session = await client.createSession({
    model: "gpt-5",
    mcpServers: {
        // Local MCP server (stdio)
        "my-local-server": {
            type: "local",
            command: "node",
            args: ["./mcp-server.js"],
            env: { DEBUG: "true" },
            cwd: "./servers",
            tools: ["*"],  // "*" = all tools, [] = none, or list specific tools
            timeout: 30000,
        },
        // Remote MCP server (HTTP)
        "github": {
            type: "http",
            url: "https://api.githubcopilot.com/mcp/",
            headers: { "Authorization": "Bearer ${TOKEN}" },
            tools: ["*"],
        },
    },
});
```

### Python

```python
import asyncio
from copilot import CopilotClient

async def main():
    client = CopilotClient()
    await client.start()

    session = await client.create_session({
        "model": "gpt-5",
        "mcp_servers": {
            # Local MCP server (stdio)
            "my-local-server": {
                "type": "local",
                "command": "python",
                "args": ["./mcp_server.py"],
                "env": {"DEBUG": "true"},
                "cwd": "./servers",
                "tools": ["*"],
                "timeout": 30000,
            },
            # Remote MCP server (HTTP)
            "github": {
                "type": "http",
                "url": "https://api.githubcopilot.com/mcp/",
                "headers": {"Authorization": "Bearer ${TOKEN}"},
                "tools": ["*"],
            },
        },
    })

    response = await session.send_and_wait({
        "prompt": "List my recent GitHub notifications"
    })
    print(response.data.content)

    await client.stop()

asyncio.run(main())
```

### Go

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

    // MCPServerConfig is map[string]any for flexibility
    session, err := client.CreateSession(ctx, &copilot.SessionConfig{
        Model: "gpt-5",
        MCPServers: map[string]copilot.MCPServerConfig{
            "my-local-server": {
                "type":    "local",
                "command": "node",
                "args":    []string{"./mcp-server.js"},
                "tools":   []string{"*"},
            },
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    defer session.Disconnect()

    // Use the session...
}
```

### .NET

```csharp
using GitHub.Copilot.SDK;

await using var client = new CopilotClient();
await using var session = await client.CreateSessionAsync(new SessionConfig
{
    Model = "gpt-5",
    McpServers = new Dictionary<string, object>
    {
        ["my-local-server"] = new McpLocalServerConfig
        {
            Type = "local",
            Command = "node",
            Args = new List<string> { "./mcp-server.js" },
            Tools = new List<string> { "*" },
        },
    },
});
```

## 快速開始：檔案系統 MCP 伺服器

以下是使用官方 [`@modelcontextprotocol/server-filesystem`](https://www.npmjs.com/package/@modelcontextprotocol/server-filesystem) MCP 伺服器的完整範例：

```typescript
import { CopilotClient } from "@github/copilot-sdk";

async function main() {
    const client = new CopilotClient();

    // Create session with filesystem MCP server
    const session = await client.createSession({
        mcpServers: {
            filesystem: {
                type: "local",
                command: "npx",
                args: ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"],
                tools: ["*"],
            },
        },
    });

    console.log("Session created:", session.sessionId);

    // The model can now use filesystem tools
    const result = await session.sendAndWait({
        prompt: "List the files in the allowed directory",
    });

    console.log("Response:", result?.data?.content);

    await session.disconnect();
    await client.stop();
}

main();
```

**輸出：**
```
Session created: 18b3482b-bcba-40ba-9f02-ad2ac949a59a
Response: The allowed directory is `/tmp`, which contains various files
and subdirectories including temporary system files, log files, and
directories for different applications.
```

> **提示：** 你可以使用 [MCP 伺服器目錄](https://github.com/modelcontextprotocol/servers) 中的任何 MCP 伺服器。常見選項包含 `@modelcontextprotocol/server-github`、`@modelcontextprotocol/server-sqlite`、`@modelcontextprotocol/server-puppeteer`。

## 設定選項

### Local/Stdio 伺服器

| 屬性 | 型別 | 必填 | 說明 |
|----------|------|----------|-------------|
| `type` | `"local"` 或 `"stdio"` | 否 | 伺服器類型（預設為 local） |
| `command` | `string` | 是 | 執行指令 |
| `args` | `string[]` | 是 | 指令參數 |
| `env` | `object` | 否 | 環境變數 |
| `cwd` | `string` | 否 | 工作目錄 |
| `tools` | `string[]` | 否 | 要啟用的工具（`["*"]` 表示全部、`[]` 表示無） |
| `timeout` | `number` | 否 | 逾時毫秒數 |

### 遠端伺服器（HTTP/SSE）

| 屬性 | 型別 | 必填 | 說明 |
|----------|------|----------|-------------|
| `type` | `"http"` 或 `"sse"` | 是 | 伺服器類型 |
| `url` | `string` | 是 | 伺服器 URL |
| `headers` | `object` | 否 | HTTP 標頭（例如驗證用） |
| `tools` | `string[]` | 否 | 要啟用的工具 |
| `timeout` | `number` | 否 | 逾時毫秒數 |

## 疑難排解

### 工具未出現或未被呼叫

1. **確認 MCP 伺服器能正常啟動**
   - 檢查指令與參數是否正確
   - 確認伺服器行程沒有在啟動時崩潰
   - 查看 stderr 是否有錯誤輸出

2. **檢查工具設定**
   - 確認 `tools` 設為 `"*"` 或包含你需要的工具
   - 空陣列 `[]` 表示未啟用任何工具

3. **確認遠端伺服器連線**
   - 確保 URL 可存取
   - 檢查驗證標頭是否正確

### 常見問題

| 問題 | 解法 |
|-------|----------|
| "MCP server not found" | 確認指令路徑正確且可執行 |
| "Connection refused"（HTTP） | 檢查 URL 並確認伺服器正在執行 |
| "Timeout" 錯誤 | 增加 `timeout` 或檢查伺服器效能 |
| 工具可用但未被呼叫 | 確保提示明確需要該工具功能 |

詳細除錯請參考 **[MCP 除錯指南](../troubleshooting/mcp-debugging.md)**。

## 相關資源

- [Model Context Protocol 規格](https://modelcontextprotocol.io/)
- [MCP 伺服器目錄](https://github.com/modelcontextprotocol/servers) - 社群 MCP 伺服器
- [GitHub MCP 伺服器](https://github.com/github/github-mcp-server) - 官方 GitHub MCP 伺服器
- [入門指南](../getting-started.md) - SDK 基礎與自訂工具
- [General Debugging Guide](.../troubleshooting/mcp-debugging.md) - SDK 全域除錯

## 另請參考

- [MCP 除錯指南](../troubleshooting/mcp-debugging.md) - 詳細 MCP 除錯
- [Issue #9](https://github.com/github/copilot-sdk/issues/9) - MCP 工具使用的原始問題
- [Issue #36](https://github.com/github/copilot-sdk/issues/36) - MCP 文件追蹤議題
