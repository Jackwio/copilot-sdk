# MCP 伺服器除錯指南

本指南涵蓋在使用 Copilot SDK 時，針對 MCP（Model Context Protocol）伺服器的除錯技巧。

## 目錄

- [快速診斷](#quick-diagnostics)
- [獨立測試 MCP 伺服器](#testing-mcp-servers-independently)
- [常見問題](#common-issues)
- [平台特定問題](#platform-specific-issues)
- [進階除錯](#advanced-debugging)

---

## 快速診斷 {#quick-diagnostics}

### 檢查清單

深入排查前，先確認以下基本事項：

- [ ] MCP 伺服器可執行且可啟動
- [ ] 指令路徑正確（不確定時用絕對路徑）
- [ ] 工具已啟用（`tools: ["*"]` 或指定工具名稱）
- [ ] 伺服器正確實作 MCP 協定（會回應 `initialize`）
- [ ] 無防火牆/防毒阻擋行程（Windows）

### 啟用 MCP 除錯記錄

在 MCP 伺服器設定中加入環境變數：

```typescript
mcpServers: {
  "my-server": {
    type: "local",
    command: "/path/to/server",
    args: [],
    env: {
      MCP_DEBUG: "1",
      DEBUG: "*",
      NODE_DEBUG: "mcp",  // For Node.js MCP servers
    },
  },
}
```

---

## 獨立測試 MCP 伺服器 {#testing-mcp-servers-independently}

務必先在 SDK 之外測試 MCP 伺服器。

### 手動協定測試

透過 stdin 送出 `initialize` 請求：

```bash
# Unix/macOS
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}' | /path/to/your/mcp-server

# Windows (PowerShell)
'{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}' | C:\path\to\your\mcp-server.exe
```

**預期回應：**
```json
{"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2024-11-05","capabilities":{"tools":{}},"serverInfo":{"name":"your-server","version":"1.0"}}}
```

### 測試工具清單

初始化後，請求工具清單：

```bash
echo '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' | /path/to/your/mcp-server
```

**預期回應：**
```json
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"name":"my_tool","description":"Does something","inputSchema":{...}}]}}
```

### 互動測試腳本

建立互動式測試腳本來除錯 MCP 伺服器：

```bash
#!/bin/bash
# test-mcp.sh

SERVER="$1"

# Initialize
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}'

# Send initialized notification
echo '{"jsonrpc":"2.0","method":"notifications/initialized"}'

# List tools
echo '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'

# Keep stdin open
cat
```

使用方式：
```bash
./test-mcp.sh | /path/to/mcp-server
```

---

## 常見問題 {#common-issues}

### 伺服器無法啟動

**症狀：** 沒有工具出現，記錄也沒有錯誤。

**原因與解法：**

| 原因 | 解法 |
|-------|----------|
| 指令路徑錯誤 | 使用絕對路徑：`/usr/local/bin/server` |
| 缺少可執行權限 | 執行 `chmod +x /path/to/server` |
| 依賴缺失 | 使用 `ldd`（Linux）或手動執行確認 |
| 工作目錄問題 | 在設定中指定 `cwd` |

**手動執行除錯：**
```bash
# Run exactly what the SDK would run
cd /expected/working/dir
/path/to/command arg1 arg2
```

### 伺服器啟動但工具未出現

**症狀：** 伺服器行程在跑，但工具不可用。

**原因與解法：**

1. **設定中未啟用工具：**
   ```typescript
   mcpServers: {
     "server": {
       // ...
       tools: ["*"],  // Must be "*" or list of tool names
     },
   }
   ```

2. **伺服器未暴露工具：**
   - 手動用 `tools/list` 測試
   - 確認伺服器實作 `tools/list`

3. **初始化握手失敗：**
   - 伺服器必須正確回應 `initialize`
   - 伺服器必須處理 `notifications/initialized`

### 工具列出但從未被呼叫

**症狀：** 除錯記錄顯示工具存在，但模型未使用。

**原因與解法：**

1. **提示未明確需要工具：**
   ```typescript
   // Too vague
   await session.sendAndWait({ prompt: "What's the weather?" });
   
   // Better - explicitly mentions capability
   await session.sendAndWait({ 
     prompt: "Use the weather tool to get the current temperature in Seattle" 
   });
   ```

2. **工具描述不夠清楚：**
   ```typescript
   // Bad - model doesn't know when to use it
   { name: "do_thing", description: "Does a thing" }
   
   // Good - clear purpose
   { name: "get_weather", description: "Get current weather conditions for a city. Returns temperature, humidity, and conditions." }
   ```

3. **工具 schema 問題：**
   - 確保 `inputSchema` 為有效 JSON Schema
   - 必填欄位需在 `required` 陣列中

### 逾時錯誤

**症狀：** 出現 `MCP tool call timed out` 錯誤。

**解法：**

1. **提高逾時：**
   ```typescript
   mcpServers: {
     "slow-server": {
       // ...
       timeout: 300000,  // 5 minutes
     },
   }
   ```

2. **最佳化伺服器效能：**
   - 加入進度記錄以找出瓶頸
   - 考慮非同步操作
   - 檢查是否有阻塞 I/O

3. **長時間工具** 可視需求使用串流回應（若支援）。

### JSON-RPC 錯誤

**症狀：** 解析錯誤、無效請求等。

**常見原因：**

1. **伺服器錯誤輸出到 stdout：**
   - 除錯輸出寫到 stdout 而非 stderr
   - 額外換行或空白
   
   ```typescript
   // Wrong - pollutes stdout
   console.log("Debug info");
   
   // Correct - use stderr for debug
   console.error("Debug info");
   ```

2. **編碼問題：**
   - 確保 UTF-8
   - 無 BOM（Byte Order Mark）

3. **訊息框架：**
   - 每則訊息必須是完整 JSON 物件
   - 以換行分隔（每行一則訊息）

---

## 平台特定問題 {#platform-specific-issues}

### Windows

#### .NET 主控台應用程式 / 工具

<!-- docs-validate: hidden -->
```csharp
using GitHub.Copilot.SDK;

public static class McpDotnetConfigExample
{
    public static void Main()
    {
        var servers = new Dictionary<string, McpLocalServerConfig>
        {
            ["my-dotnet-server"] = new McpLocalServerConfig
            {
                Type = "local",
                Command = @"C:\Tools\MyServer\MyServer.exe",
                Args = new List<string>(),
                Cwd = @"C:\Tools\MyServer",
                Tools = new List<string> { "*" },
            },
            ["my-dotnet-tool"] = new McpLocalServerConfig
            {
                Type = "local",
                Command = "dotnet",
                Args = new List<string> { @"C:\Tools\MyTool\MyTool.dll" },
                Cwd = @"C:\Tools\MyTool",
                Tools = new List<string> { "*" },
            }
        };
    }
}
```
<!-- /docs-validate: hidden -->
```csharp
// Correct configuration for .NET exe
["my-dotnet-server"] = new McpLocalServerConfig
{
    Type = "local",
    Command = @"C:\Tools\MyServer\MyServer.exe",  // Full path with .exe
    Args = new List<string>(),
    Cwd = @"C:\Tools\MyServer",  // Set working directory
    Tools = new List<string> { "*" },
}

// For dotnet tool (DLL)
["my-dotnet-tool"] = new McpLocalServerConfig
{
    Type = "local", 
    Command = "dotnet",
    Args = new List<string> { @"C:\Tools\MyTool\MyTool.dll" },
    Cwd = @"C:\Tools\MyTool",
    Tools = new List<string> { "*" },
}
```

#### NPX 指令

<!-- docs-validate: hidden -->
```csharp
using GitHub.Copilot.SDK;

public static class McpNpxConfigExample
{
    public static void Main()
    {
        var servers = new Dictionary<string, McpLocalServerConfig>
        {
            ["filesystem"] = new McpLocalServerConfig
            {
                Type = "local",
                Command = "cmd",
                Args = new List<string> { "/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "C:\\allowed\\path" },
                Tools = new List<string> { "*" },
            }
        };
    }
}
```
<!-- /docs-validate: hidden -->
```csharp
// Windows needs cmd /c for npx
["filesystem"] = new McpLocalServerConfig
{
    Type = "local",
    Command = "cmd",
    Args = new List<string> { "/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "C:\\allowed\\path" },
    Tools = new List<string> { "*" },
}
```

#### 路徑問題

- 使用 raw 字串（`@"C:\path"`）或正斜線（`"C:/path"`）
- 盡量避免路徑包含空白
- 若不可避免，請確保正確引用

#### 防毒/防火牆

Windows Defender 或其他防毒可能會阻擋：
- 新的可執行檔
- 透過 stdin/stdout 通訊的行程

**解法：** 為 MCP 伺服器可執行檔加入排除。

### macOS

#### Gatekeeper 阻擋

```bash
# If server is blocked
xattr -d com.apple.quarantine /path/to/mcp-server
```

#### Homebrew 路徑

<!-- docs-validate: hidden -->
```typescript
import { MCPLocalServerConfig } from "@github/copilot-sdk";

const mcpServers: Record<string, MCPLocalServerConfig> = {
  "my-server": {
    command: "/opt/homebrew/bin/node",
    args: ["/path/to/server.js"],
    tools: ["*"],
  },
};
```
<!-- /docs-validate: hidden -->
```typescript
// GUI apps may not have /opt/homebrew in PATH
mcpServers: {
  "my-server": {
    command: "/opt/homebrew/bin/node",  // Full path
    args: ["/path/to/server.js"],
  },
}
```

### Linux

#### 權限問題

```bash
chmod +x /path/to/mcp-server
```

#### 缺少共享函式庫

```bash
# Check dependencies
ldd /path/to/mcp-server

# Install missing libraries
apt install libfoo  # Debian/Ubuntu
yum install libfoo  # RHEL/CentOS
```

---

## 進階除錯 {#advanced-debugging}

### 擷取所有 MCP 流量

建立封裝腳本以記錄所有通訊：

```bash
#!/bin/bash
# mcp-debug-wrapper.sh

LOG="/tmp/mcp-debug-$(date +%s).log"
ACTUAL_SERVER="$1"
shift

echo "=== MCP Debug Session ===" >> "$LOG"
echo "Server: $ACTUAL_SERVER" >> "$LOG"
echo "Args: $@" >> "$LOG"
echo "=========================" >> "$LOG"

# Tee stdin/stdout to log file
tee -a "$LOG" | "$ACTUAL_SERVER" "$@" 2>> "$LOG" | tee -a "$LOG"
```

使用方式：
```typescript
mcpServers: {
  "debug-server": {
    command: "/path/to/mcp-debug-wrapper.sh",
    args: ["/actual/server/path", "arg1", "arg2"],
  },
}
```

### 使用 MCP Inspector

使用官方 MCP Inspector 工具：

```bash
npx @modelcontextprotocol/inspector /path/to/your/mcp-server
```

它提供 Web UI 以便：
- 發送測試請求
- 檢視回應
- 檢查工具 schema

### 協定版本不相容

確認伺服器支援 SDK 使用的協定版本：

```json
// In initialize response, check protocolVersion
{"result":{"protocolVersion":"2024-11-05",...}}
```

若版本不一致，請更新 MCP 伺服器函式庫。

---

## 除錯檢查清單

開 issue 或求助時，請蒐集：

- [ ] SDK 語言與版本
- [ ] CLI 版本（`copilot --version`）
- [ ] MCP 伺服器類型（Node.js、Python、.NET、Go 等）
- [ ] 完整 MCP 伺服器設定（遮蔽機密）
- [ ] 手動 `initialize` 測試結果
- [ ] 手動 `tools/list` 測試結果  
- [ ] SDK 除錯記錄
- [ ] 任何錯誤訊息

## 另請參考

- [MCP 概覽](../features/mcp.md) - 設定與部署
- [一般除錯指南](./debugging.md) - SDK 整體除錯
- [MCP 規格](https://modelcontextprotocol.io/) - 官方協定文件
