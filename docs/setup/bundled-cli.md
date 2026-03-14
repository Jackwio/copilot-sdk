# 內嵌 CLI 設定

將 Copilot CLI 與你的應用程式一起打包，使用者無需另外安裝或設定。你的應用程式會隨附所有必要內容。

**最適合：** 桌面應用程式、獨立工具、Electron 應用、可散佈的 CLI 工具。

## 運作方式

你不再依賴系統全域安裝的 CLI，而是將 CLI 二進位檔納入應用程式套件中。SDK 會透過 `cliPath` 指向你的內嵌版本。

```mermaid
flowchart TB
    subgraph Bundle["Your Distributed App"]
        App["Application Code"]
        SDK["SDK Client"]
        CLIBin["Copilot CLI Binary<br/>(bundled)"]
    end

    App --> SDK
    SDK -- "cliPath" --> CLIBin
    CLIBin -- "API calls" --> Copilot["☁️ GitHub Copilot"]

    style Bundle fill:#0d1117,stroke:#58a6ff,color:#c9d1d9
```

**主要特性：**
- CLI 二進位檔隨應用程式一起發布—不需額外安裝
- 你可掌控應用程式使用的 CLI 版本
- 使用者透過你的應用程式驗證（或使用環境變數 / BYOK）
- 工作階段依使用者在其機器上管理

## 架構：內嵌 vs. 已安裝

```mermaid
flowchart LR
    subgraph Installed["Standard Setup"]
        A1["Your App"] --> SDK1["SDK"]
        SDK1 --> CLI1["Global CLI<br/>(/usr/local/bin/copilot)"]
    end

    subgraph Bundled["Bundled Setup"]
        A2["Your App"] --> SDK2["SDK"]
        SDK2 --> CLI2["Bundled CLI<br/>(./vendor/copilot)"]
    end

    style Installed fill:#161b22,stroke:#8b949e,color:#c9d1d9
    style Bundled fill:#0d1117,stroke:#3fb950,color:#c9d1d9
```

## 設定

### 1. 將 CLI 加入你的專案

CLI 會隨 `@github/copilot` npm 套件發佈。你也可取得針對不同平台的二進位檔，以供發佈流程使用。

```bash
# The CLI is available from the @github/copilot package
npm install @github/copilot
```

### 2. 指向內嵌 CLI

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
import { CopilotClient } from "@github/copilot-sdk";
import path from "path";

const client = new CopilotClient({
    // Point to the CLI binary in your app bundle
    cliPath: path.join(__dirname, "vendor", "copilot"),
});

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
from pathlib import Path

client = CopilotClient({
    "cli_path": str(Path(__file__).parent / "vendor" / "copilot"),
})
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

	client := copilot.NewClient(&copilot.ClientOptions{
		CLIPath: "./vendor/copilot",
	})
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
client := copilot.NewClient(&copilot.ClientOptions{
    CLIPath:"./vendor/copilot",
})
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
var client = new CopilotClient(new CopilotClientOptions
{
    CliPath = Path.Combine(AppContext.BaseDirectory, "vendor", "copilot"),
});

await using var session = await client.CreateSessionAsync(
    new SessionConfig { Model = "gpt-4.1" });

var response = await session.SendAndWaitAsync(
    new MessageOptions { Prompt = "Hello!" });
Console.WriteLine(response?.Data.Content);
```

</details>

## 驗證策略

內嵌時，你需要決定使用者要如何驗證。以下是常見模式：

```mermaid
flowchart TB
    App["Bundled App"]

    App --> A["User signs in to CLI<br/>(keychain credentials)"]
    App --> B["App provides token<br/>(OAuth / env var)"]
    App --> C["BYOK<br/>(your own API keys)"]

    A --> Note1["User runs 'copilot' once<br/>to authenticate"]
    B --> Note2["Your app handles login<br/>and passes token"]
    C --> Note3["No GitHub auth needed<br/>Uses your model provider"]

    style App fill:#0d1117,stroke:#58a6ff,color:#c9d1d9
```

### 選項 A：使用者已登入的憑證（最簡單）

使用者只需登入 CLI 一次，你的內嵌應用程式就能使用該憑證。不需額外程式碼—這就是預設行為。

```typescript
const client = new CopilotClient({
    cliPath: path.join(__dirname, "vendor", "copilot"),
    // Default: uses signed-in user credentials
});
```

### 選項 B：透過環境變數提供權杖

發布應用程式時提供設定權杖的說明，或由程式碼設定：

```typescript
const client = new CopilotClient({
    cliPath: path.join(__dirname, "vendor", "copilot"),
    env: {
        COPILOT_GITHUB_TOKEN: getUserToken(),  // Your app provides the token
    },
});
```

### 選項 C：BYOK（不需 GitHub 驗證）

若你管理自己的模型供應商金鑰，使用者完全不需要 GitHub 帳號：

```typescript
const client = new CopilotClient({
    cliPath: path.join(__dirname, "vendor", "copilot"),
});

const session = await client.createSession({
    model: "gpt-4.1",
    provider: {
        type: "openai",
        baseUrl: "https://api.openai.com/v1",
        apiKey: process.env.OPENAI_API_KEY,
    },
});
```

完整細節請見 **[BYOK 指南](../auth/byok.md)**。

## 工作階段管理

內嵌應用通常會希望使用命名工作階段，讓使用者能恢復對話：

```typescript
const client = new CopilotClient({
    cliPath: path.join(__dirname, "vendor", "copilot"),
});

// Create a session tied to the user's project
const sessionId = `project-${projectName}`;
const session = await client.createSession({
    sessionId,
    model: "gpt-4.1",
});

// User closes app...
// Later, resume where they left off
const resumed = await client.resumeSession(sessionId);
```

工作階段狀態會持久化於 `~/.copilot/session-state/{sessionId}/`。

## 發佈模式

### 桌面應用程式（Electron、Tauri）

```mermaid
flowchart TB
    subgraph Electron["Desktop App Package"]
        UI["App UI"] --> Main["Main Process"]
        Main --> SDK["SDK Client"]
        SDK --> CLI["Copilot CLI<br/>(in app resources)"]
    end
    CLI --> Cloud["☁️ GitHub Copilot"]

    style Electron fill:#0d1117,stroke:#58a6ff,color:#c9d1d9
```

將 CLI 二進位檔放入應用程式資源目錄：

```typescript
import { app } from "electron";
import path from "path";

const cliPath = path.join(
    app.isPackaged ? process.resourcesPath : __dirname,
    "copilot"
);

const client = new CopilotClient({ cliPath });
```

### CLI 工具

針對可散佈的 CLI 工具，請相對於你的二進位檔解析路徑：

```typescript
import { fileURLToPath } from "url";
import path from "path";

const __dirname = path.dirname(fileURLToPath(import.meta.url));
const cliPath = path.join(__dirname, "..", "vendor", "copilot");

const client = new CopilotClient({ cliPath });
```

## 平台專用二進位檔

若需支援多平台發佈，請為每個平台提供對應二進位檔：

```
my-app/
├── vendor/
│   ├── copilot-darwin-arm64    # macOS Apple Silicon
│   ├── copilot-darwin-x64      # macOS Intel
│   ├── copilot-linux-x64       # Linux x64
│   └── copilot-win-x64.exe     # Windows x64
└── src/
    └── index.ts
```

```typescript
import os from "os";

function getCLIPath(): string {
    const platform = process.platform;   // "darwin", "linux", "win32"
    const arch = os.arch();              // "arm64", "x64"
    const ext = platform === "win32" ? ".exe" : "";
    const name = `copilot-${platform}-${arch}${ext}`;
    return path.join(__dirname, "vendor", name);
}

const client = new CopilotClient({
    cliPath: getCLIPath(),
});
```

## 限制

| 限制 | 說明 |
|------------|---------|
| **套件大小** | CLI 二進位檔會增加發佈大小 |
| **更新** | 你需在發佈週期中自行管理 CLI 版本更新 |
| **平台建置** | 每個作業系統/架構都需要對應二進位檔 |
| **單一使用者** | 每個內嵌 CLI 實例僅服務單一使用者 |

## 何時該升級配置

| 需求 | 下一個指南 |
|------|-----------|
| 使用者以 GitHub 帳號登入 | [GitHub OAuth](./github-oauth.md) |
| 在伺服器上執行而非使用者機器 | [後端服務](./backend-services.md) |
| 使用自己的模型金鑰 | [BYOK](../auth/byok.md) |

## 下一步

- **[BYOK 指南](../auth/byok.md)** — 使用自己的模型供應商金鑰
- **[工作階段持久化](../features/session-persistence.md)** — 進階工作階段管理
- **[入門教學](../getting-started.md)** — 建立完整應用程式
