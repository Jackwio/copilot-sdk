# 本機 CLI 設定

使用已在你機器上登入的 CLI 搭配 Copilot SDK。這是最簡單的設定—零驗證程式碼、零基礎設施。

**最適合：** 個人專案、原型、在地開發、學習 SDK。

## 運作方式

當你安裝 Copilot CLI 並登入後，憑證會儲存在系統鑰匙圈中。SDK 會自動啟動 CLI 作為子行程並使用這些憑證。

```mermaid
flowchart LR
    subgraph YourMachine["Your Machine"]
        App["Your App"] --> SDK["SDK Client"]
        SDK -- "stdio" --> CLI["Copilot CLI<br/>(auto-started)"]
        CLI --> Keychain["🔐 System Keychain<br/>(stored credentials)"]
    end
    CLI -- "API calls" --> Copilot["☁️ GitHub Copilot"]

    style YourMachine fill:#0d1117,stroke:#58a6ff,color:#c9d1d9
```

**主要特性：**
- CLI 由 SDK 自動啟動（不需額外設定）
- 驗證使用系統鑰匙圈中的已登入使用者憑證
- 透過 stdio（stdin/stdout）通訊—無需開放網路埠
- 工作階段僅存在於本機

## 快速開始

預設設定不需要任何選項：

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
const session = await client.createSession({ model: "gpt-4.1" });

const response = await session.sendAndWait({ prompt: "Hello!" });
console.log(response?.data.content);

await client.stop();
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
from copilot import CopilotClient

client = CopilotClient()
await client.start()

session = await client.create_session({"model": "gpt-4.1"})
response = await session.send_and_wait({"prompt": "Hello!"})
print(response.data.content)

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
	"fmt"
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

	session, _ := client.CreateSession(ctx, &copilot.SessionConfig{Model: "gpt-4.1"})
	response, _ := session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "Hello!"})
	fmt.Println(*response.Data.Content)
}
```
<!-- /docs-validate: hidden -->

```go
client := copilot.NewClient(nil)
if err := client.Start(ctx); err != nil {
    log.Fatal(err)
}
defer client.Stop()

session, _ := client.CreateSession(ctx, &copilot.SessionConfig{Model: "gpt-4.1"})
response, _ := session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "Hello!"})
fmt.Println(*response.Data.Content)
```

</details>

<details>
<summary><strong>.NET</strong></summary>

```csharp
await using var client = new CopilotClient();
await using var session = await client.CreateSessionAsync(
    new SessionConfig { Model = "gpt-4.1" });

var response = await session.SendAndWaitAsync(
    new MessageOptions { Prompt = "Hello!" });
Console.WriteLine(response?.Data.Content);
```

</details>

就這樣。SDK 會處理一切：啟動 CLI、驗證，以及管理工作階段。

## 底層發生了什麼

```mermaid
sequenceDiagram
    participant App as Your App
    participant SDK as SDK Client
    participant CLI as Copilot CLI
    participant GH as GitHub API

    App->>SDK: new CopilotClient()
    Note over SDK: Locates CLI binary

    App->>SDK: createSession()
    SDK->>CLI: Spawn process (stdio)
    CLI->>CLI: Load credentials from keychain
    CLI->>GH: Authenticate
    GH-->>CLI: ✅ Valid session
    CLI-->>SDK: Session created
    SDK-->>App: Session ready

    App->>SDK: sendAndWait("Hello!")
    SDK->>CLI: JSON-RPC request
    CLI->>GH: Model API call
    GH-->>CLI: Response
    CLI-->>SDK: JSON-RPC response
    SDK-->>App: Response data
```

## 設定選項

預設設定已足夠，但你也可自訂本機設定：

```typescript
const client = new CopilotClient({
    // Override CLI location (default: bundled with @github/copilot)
    cliPath: "/usr/local/bin/copilot",

    // Set log level for debugging
    logLevel: "debug",

    // Pass extra CLI arguments
    cliArgs: ["--disable-telemetry"],

    // Set working directory
    cwd: "/path/to/project",
});
```

## 使用環境變數

你也可以改用環境變數進行驗證，而不是鑰匙圈。這在 CI 或不想互動式登入時很有用。

```bash
# Set one of these (in priority order):
export COPILOT_GITHUB_TOKEN="gho_xxxx"   # Recommended
export GH_TOKEN="gho_xxxx"               # GitHub CLI compatible
export GITHUB_TOKEN="gho_xxxx"           # GitHub Actions compatible
```

SDK 會自動讀取這些設定—不需要修改程式碼。

## 管理工作階段

使用本機 CLI 時，工作階段預設為暫時性。若要建立可恢復的工作階段，請提供自訂工作階段 ID：

```typescript
// Create a named session
const session = await client.createSession({
    sessionId: "my-project-analysis",
    model: "gpt-4.1",
});

// Later, resume it
const resumed = await client.resumeSession("my-project-analysis");
```

工作階段狀態會儲存在 `~/.copilot/session-state/{sessionId}/`。

## 限制

| 限制 | 說明 |
|------------|---------|
| **單一使用者** | 憑證綁定於登入 CLI 的使用者 |
| **僅限本機** | CLI 與你的應用程式必須在同一台機器上 |
| **不支援多租戶** | 無法由一個 CLI 實例服務多位使用者 |
| **需要 CLI 登入** | 使用者必須先執行 `copilot` 並完成驗證 |

## 何時該升級配置

若你有以下需求，請改用更進階的設定：

| 需求 | 下一個指南 |
|------|-----------|
| 將應用程式交付給其他人使用 | [內嵌 CLI](./bundled-cli.md) |
| 多位使用者登入 | [GitHub OAuth](./github-oauth.md) |
| 在伺服器上執行 | [後端服務](./backend-services.md) |
| 使用自己的模型金鑰 | [BYOK](../auth/byok.md) |

## 下一步

- **[入門教學](../getting-started.md)** — 建立完整的互動式應用程式
- **[驗證文件](../auth/index.md)** — 完整的驗證方式說明
- **[工作階段持久化](../features/session-persistence.md)** — 進階工作階段管理
