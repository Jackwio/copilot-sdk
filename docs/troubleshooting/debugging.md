# 除錯指南

本指南涵蓋 Copilot SDK 在所有支援語言中的常見問題與除錯方法。

## 目錄

- [啟用除錯記錄](#enable-debug-logging)
- [常見問題](#common-issues)
- [MCP 伺服器除錯](#mcp-server-debugging)
- [連線問題](#connection-issues)
- [工具執行問題](#tool-execution-issues)
- [平台特定問題](#platform-specific-issues)

---

## 啟用除錯記錄 {#enable-debug-logging}

除錯第一步是啟用詳細記錄，以便看到底層發生的事情。

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient({
  logLevel: "debug",  // Options: "none", "error", "warning", "info", "debug", "all"
});
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
from copilot import CopilotClient

client = CopilotClient({"log_level": "debug"})
```

</details>

<details>
<summary><strong>Go</strong></summary>

<!-- docs-validate: hidden -->
```go
package main

import copilot "github.com/github/copilot-sdk/go"

func main() {
	client := copilot.NewClient(&copilot.ClientOptions{
		LogLevel: "debug",
	})
	_ = client
}
```
<!-- /docs-validate: hidden -->

```go
import copilot "github.com/github/copilot-sdk/go"

client := copilot.NewClient(&copilot.ClientOptions{
    LogLevel: "debug",
})
```

</details>

<details>
<summary><strong>.NET</strong></summary>

<!-- docs-validate: skip -->

```csharp
using GitHub.Copilot.SDK;
using Microsoft.Extensions.Logging;

// Using ILogger
var loggerFactory = LoggerFactory.Create(builder =>
{
    builder.SetMinimumLevel(LogLevel.Debug);
    builder.AddConsole();
});

var client = new CopilotClient(new CopilotClientOptions
{
    LogLevel = "debug",
    Logger = loggerFactory.CreateLogger<CopilotClient>()
});
```

</details>

### 記錄目錄

CLI 會把記錄寫入目錄。你可以指定自訂位置：

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
const client = new CopilotClient({
  cliArgs: ["--log-dir", "/path/to/logs"],
});
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
# The Python SDK does not currently support passing extra CLI arguments.
# Logs are written to the default location or can be configured via
# the CLI when running in server mode.
```

> **注意：** Python SDK 的記錄設定能力有限。若需要進階記錄，請手動以 `--log-dir` 執行 CLI，並透過 `cli_url` 連線。

</details>

<details>
<summary><strong>Go</strong></summary>

<!-- docs-validate: hidden -->
```go
package main

func main() {
	// The Go SDK does not currently support passing extra CLI arguments.
	// For custom log directories, run the CLI manually with --log-dir
	// and connect via CLIUrl option.
}
```
<!-- /docs-validate: hidden -->

```go
// The Go SDK does not currently support passing extra CLI arguments.
// For custom log directories, run the CLI manually with --log-dir
// and connect via CLIUrl option.
```

</details>

<details>
<summary><strong>.NET</strong></summary>

```csharp
var client = new CopilotClient(new CopilotClientOptions
{
    CliArgs = new[] { "--log-dir", "/path/to/logs" }
});
```

</details>

---

## 常見問題 {#common-issues}

### 找不到 CLI（"CLI not found" / "copilot: command not found"）

**原因：** Copilot CLI 未安裝或不在 PATH 中。

**解法：**

1. 安裝 CLI：[安裝指南](https://docs.github.com/en/copilot/how-tos/set-up/install-copilot-cli)

2. 驗證安裝：
   ```bash
   copilot --version
   ```

3. 或指定完整路徑：

   <details open>
   <summary><strong>Node.js</strong></summary>

   ```typescript
   const client = new CopilotClient({
     cliPath: "/usr/local/bin/copilot",
   });
   ```
   </details>

   <details>
   <summary><strong>Python</strong></summary>

   ```python
   client = CopilotClient({"cli_path": "/usr/local/bin/copilot"})
   ```
   </details>

   <details>
   <summary><strong>Go</strong></summary>

   ```go
   client := copilot.NewClient(&copilot.ClientOptions{
       CLIPath: "/usr/local/bin/copilot",
   })
   ```
   </details>

   <details>
   <summary><strong>.NET</strong></summary>

   ```csharp
   var client = new CopilotClient(new CopilotClientOptions
   {
       CliPath = "/usr/local/bin/copilot"
   });
   ```
   </details>

### 未完成驗證（"Not authenticated"）

**原因：** CLI 尚未使用 GitHub 驗證。

**解法：**

1. 驗證 CLI：
   ```bash
   copilot auth login
   ```

2. 或以程式方式提供權杖：

   <details open>
   <summary><strong>Node.js</strong></summary>

   ```typescript
   const client = new CopilotClient({
     githubToken: process.env.GITHUB_TOKEN,
   });
   ```
   </details>

   <details>
   <summary><strong>Python</strong></summary>

   ```python
   import os
   client = CopilotClient({"github_token": os.environ.get("GITHUB_TOKEN")})
   ```
   </details>

   <details>
   <summary><strong>Go</strong></summary>

   ```go
   client := copilot.NewClient(&copilot.ClientOptions{
       GithubToken: os.Getenv("GITHUB_TOKEN"),
   })
   ```
   </details>

   <details>
   <summary><strong>.NET</strong></summary>

   ```csharp
   var client = new CopilotClient(new CopilotClientOptions
   {
       GithubToken = Environment.GetEnvironmentVariable("GITHUB_TOKEN")
   });
   ```
   </details>

### 找不到工作階段（"Session not found"）

**原因：** 嘗試使用已被銷毀或不存在的工作階段。

**解法：**

1. 確認你沒有在 `disconnect()` 之後呼叫方法：
   ```typescript
   await session.disconnect();
   // Don't use session after this!
   ```

2. 若要恢復工作階段，先確認該 ID 存在：
   ```typescript
   const sessions = await client.listSessions();
   console.log("Available sessions:", sessions);
   ```

### 連線被拒（"Connection refused" / "ECONNREFUSED"）

**原因：** CLI 伺服器行程崩潰或無法啟動。

**解法：**

1. 確認 CLI 可獨立執行：
   ```bash
   copilot --server --stdio
   ```

2. 若使用 TCP 模式，檢查埠號衝突：
   ```typescript
   const client = new CopilotClient({
     useStdio: false,
     port: 0,  // Use random available port
   });
   ```

---

## MCP 伺服器除錯 {#mcp-server-debugging}

MCP（Model Context Protocol）伺服器可能較難除錯。請參考專門的 **[MCP 除錯指南](./mcp-debugging.md)**。

### MCP 快速檢查清單

- [ ] MCP 伺服器可執行且可獨立運作
- [ ] 指令路徑正確（必要時使用絕對路徑）
- [ ] 工具已啟用：`tools: ["*"]`
- [ ] 伺服器能正確回應 `initialize`
- [ ] 需要時已設定工作目錄（`cwd`）

### 測試 MCP 伺服器

在整合 SDK 前，先確認 MCP 伺服器可運作：

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}' | /path/to/your/mcp-server
```

更多細節請見 [MCP 除錯指南](./mcp-debugging.md)。

---

## 連線問題 {#connection-issues}

### Stdio vs TCP 模式

SDK 支援兩種傳輸模式：

| 模式 | 說明 | 使用情境 |
|------|-------------|----------|
| **Stdio**（預設） | CLI 以子行程執行，透過管道通訊 | 本機開發、單一行程 |
| **TCP** | CLI 獨立執行，透過 TCP socket 通訊 | 多用戶端、遠端 CLI |

**Stdio 模式（預設）：**
```typescript
const client = new CopilotClient({
  useStdio: true,  // This is the default
});
```

**TCP 模式：**
```typescript
const client = new CopilotClient({
  useStdio: false,
  port: 8080,  // Or 0 for random port
});
```

**連線到既有伺服器：**
```typescript
const client = new CopilotClient({
  cliUrl: "localhost:8080",  // Connect to running server
});
```

### 診斷連線失敗

1. **檢查用戶端狀態：**
   ```typescript
   console.log("Connection state:", client.getState());
   // Should be "connected" after start()
   ```

2. **監聽狀態變更：**
   ```typescript
   client.on("stateChange", (state) => {
     console.log("State changed to:", state);
   });
   ```

3. **確認 CLI 行程正在執行：**
   ```bash
   # Check for copilot processes
   ps aux | grep copilot
   ```

---

## 工具執行問題 {#tool-execution-issues}

### 自訂工具未被呼叫

1. **確認工具已註冊：**
   ```typescript
   const session = await client.createSession({
     tools: [myTool],
   });
   
   // Check registered tools
   console.log("Registered tools:", session.getTools?.());
   ```

2. **檢查工具 schema 是否為合法 JSON Schema：**
   ```typescript
   const myTool = {
     name: "get_weather",
     description: "Get weather for a location",
     parameters: {
       type: "object",
       properties: {
         location: { type: "string", description: "City name" },
       },
       required: ["location"],
     },
     handler: async (args) => {
       return { temperature: 72 };
     },
   };
   ```

3. **確認 handler 回傳有效結果：**
   ```typescript
   handler: async (args) => {
     // Must return something JSON-serializable
     return { success: true, data: "result" };
     
     // Don't return undefined or non-serializable objects
   }
   ```

### 工具錯誤未顯示

訂閱錯誤事件：

```typescript
session.on("tool.execution_error", (event) => {
  console.error("Tool error:", event.data);
});

session.on("error", (event) => {
  console.error("Session error:", event.data);
});
```

---

## 平台特定問題 {#platform-specific-issues}

### Windows

1. **路徑分隔符：** 使用 raw string 或斜線：
   ```csharp
   CliPath = @"C:\Program Files\GitHub\copilot.exe"
   // or
   CliPath = "C:/Program Files/GitHub/copilot.exe"
   ```

2. **PATHEXT 解析：** SDK 會自動處理；若仍有問題：
   ```csharp
   // Explicitly specify .exe
   Command = "myserver.exe"  // Not just "myserver"
   ```

3. **主控台編碼：** 確保 UTF-8 以正確處理 JSON：
   ```csharp
   Console.OutputEncoding = System.Text.Encoding.UTF8;
   ```

### macOS

1. **Gatekeeper 問題：** 若 CLI 被封鎖：
   ```bash
   xattr -d com.apple.quarantine /path/to/copilot
   ```

2. **GUI App 的 PATH 問題：** GUI 應用程式可能不會繼承 shell PATH：
   ```typescript
   const client = new CopilotClient({
     cliPath: "/opt/homebrew/bin/copilot",  // Full path
   });
   ```

### Linux

1. **權限問題：**
   ```bash
   chmod +x /path/to/copilot
   ```

2. **缺少函式庫：** 檢查必要的共享函式庫：
   ```bash
   ldd /path/to/copilot
   ```

---

## 尋求協助

若仍卡住：

1. **收集除錯資訊：**
   - SDK 版本
   - CLI 版本（`copilot --version`）
   - 作業系統
   - 除錯記錄
   - 最小重現程式碼

2. **搜尋既有議題：** [GitHub Issues](https://github.com/github/copilot-sdk/issues)

3. **開新 issue** 並附上上述資訊

## 另請參考

- [入門指南](../getting-started.md)
- [MCP 概覽](../features/mcp.md) - MCP 設定與部署
- [MCP 除錯指南](./mcp-debugging.md) - MCP 詳細疑難排解
- [API 參考](https://github.com/github/copilot-sdk)
