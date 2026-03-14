# BYOK（Bring Your Own Key）

BYOK 讓你使用模型供應商的 API 金鑰來搭配 Copilot SDK，並繞過 GitHub Copilot 驗證。這對企業部署、自訂模型託管，或想直接向模型供應商計費時很有用。

## 支援的供應商

| 供應商 | Type 值 | 備註 |
|----------|------------|-------|
| OpenAI | `"openai"` | OpenAI API 與 OpenAI 相容 endpoint |
| Azure OpenAI / Azure AI Foundry | `"azure"` | Azure 託管模型 |
| Anthropic | `"anthropic"` | Claude 模型 |
| Ollama | `"openai"` | 透過 OpenAI 相容 API 的本地模型 |
| Microsoft Foundry Local | `"openai"` | 透過 OpenAI 相容 API 在裝置本機執行 AI 模型 |
| 其他 OpenAI 相容 | `"openai"` | vLLM、LiteLLM 等 |

## 快速開始：Azure AI Foundry

Azure AI Foundry（前身 Azure OpenAI）是企業常見的 BYOK 目標。以下為完整範例：

<details open>
<summary><strong>Python</strong></summary>

```python
import asyncio
import os
from copilot import CopilotClient

FOUNDRY_MODEL_URL = "https://your-resource.openai.azure.com/openai/v1/"
# Set FOUNDRY_API_KEY environment variable

async def main():
    client = CopilotClient()
    await client.start()

    session = await client.create_session({
        "model": "gpt-5.2-codex",  # Your deployment name
        "provider": {
            "type": "openai",
            "base_url": FOUNDRY_MODEL_URL,
            "wire_api": "responses",  # Use "completions" for older models
            "api_key": os.environ["FOUNDRY_API_KEY"],
        },
    })

    done = asyncio.Event()

    def on_event(event):
        if event.type.value == "assistant.message":
            print(event.data.content)
        elif event.type.value == "session.idle":
            done.set()

    session.on(on_event)
    await session.send({"prompt": "What is 2+2?"})
    await done.wait()

    await session.disconnect()
    await client.stop()

asyncio.run(main())
```

</details>

<details>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const FOUNDRY_MODEL_URL = "https://your-resource.openai.azure.com/openai/v1/";

const client = new CopilotClient();
const session = await client.createSession({
    model: "gpt-5.2-codex",  // Your deployment name
    provider: {
        type: "openai",
        baseUrl: FOUNDRY_MODEL_URL,
        wireApi: "responses",  // Use "completions" for older models
        apiKey: process.env.FOUNDRY_API_KEY,
    },
});

session.on("assistant.message", (event) => {
    console.log(event.data.content);
});

await session.sendAndWait({ prompt: "What is 2+2?" });
await client.stop();
```

</details>

<details>
<summary><strong>Go</strong></summary>

```go
package main

import (
    "context"
    "fmt"
    "os"
    copilot "github.com/github/copilot-sdk/go"
)

func main() {
    ctx := context.Background()
    client := copilot.NewClient(nil)
    if err := client.Start(ctx); err != nil {
        panic(err)
    }
    defer client.Stop()

    session, err := client.CreateSession(ctx, &copilot.SessionConfig{
        Model: "gpt-5.2-codex",  // Your deployment name
        Provider: &copilot.ProviderConfig{
            Type:    "openai",
            BaseURL: "https://your-resource.openai.azure.com/openai/v1/",
            WireApi: "responses",  // Use "completions" for older models
            APIKey:  os.Getenv("FOUNDRY_API_KEY"),
        },
    })
    if err != nil {
        panic(err)
    }

    response, err := session.SendAndWait(ctx, copilot.MessageOptions{
        Prompt: "What is 2+2?",
    })
    if err != nil {
        panic(err)
    }

    fmt.Println(*response.Data.Content)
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
    Model = "gpt-5.2-codex",  // Your deployment name
    Provider = new ProviderConfig
    {
        Type = "openai",
        BaseUrl = "https://your-resource.openai.azure.com/openai/v1/",
        WireApi = "responses",  // Use "completions" for older models
        ApiKey = Environment.GetEnvironmentVariable("FOUNDRY_API_KEY"),
    },
});

var response = await session.SendAndWaitAsync(new MessageOptions
{
    Prompt = "What is 2+2?",
});
Console.WriteLine(response?.Data.Content);
```

</details>

## 供應商設定參考

### ProviderConfig 欄位

| 欄位 | 型別 | 說明 |
|-------|------|-------------|
| `type` | `"openai"` \| `"azure"` \| `"anthropic"` | 供應商類型（預設：`"openai"`） |
| `baseUrl` / `base_url` | string | **必填。** API endpoint URL |
| `apiKey` / `api_key` | string | API 金鑰（像 Ollama 這類本地供應商可不提供） |
| `bearerToken` / `bearer_token` | string | Bearer token 驗證（優先於 apiKey） |
| `wireApi` / `wire_api` | `"completions"` \| `"responses"` | API 格式（預設：`"completions"`） |
| `azure.apiVersion` / `azure.api_version` | string | Azure API 版本（預設：`"2024-10-21"`） |

### Wire API 格式

`wireApi` 設定決定使用哪種 OpenAI API 格式：

- **`"completions"`**（預設）- Chat Completions API（`/chat/completions`）。適用多數模型。
- **`"responses"`** - Responses API。適用支援新版 responses 格式的 GPT-5 系列模型。

### 各類型注意事項

**OpenAI（`type: "openai"`）**
- 適用 OpenAI API 與任何 OpenAI 相容 endpoint
- `baseUrl` 應包含完整路徑（例如 `https://api.openai.com/v1`）

**Azure（`type: "azure"`）**
- 適用原生 Azure OpenAI endpoint
- `baseUrl` 應僅包含主機（例如 `https://my-resource.openai.azure.com`）
- 不要在 URL 中包含 `/openai/v1`—SDK 會自動處理路徑

**Anthropic（`type: "anthropic"`）**
- 適用直接存取 Anthropic API
- 使用 Claude 專屬 API 格式

## 設定範例

### OpenAI 直連

```typescript
provider: {
    type: "openai",
    baseUrl: "https://api.openai.com/v1",
    apiKey: process.env.OPENAI_API_KEY,
}
```

### Azure OpenAI（原生 Azure Endpoint）

針對 `*.openai.azure.com` endpoint 使用 `type: "azure"`：

```typescript
provider: {
    type: "azure",
    baseUrl: "https://my-resource.openai.azure.com",  // Just the host
    apiKey: process.env.AZURE_OPENAI_KEY,
    azure: {
        apiVersion: "2024-10-21",
    },
}
```

### Azure AI Foundry（OpenAI 相容 Endpoint）

若 Azure AI Foundry 部署提供 `/openai/v1/` endpoint，請使用 `type: "openai"`：

```typescript
provider: {
    type: "openai",
    baseUrl: "https://your-resource.openai.azure.com/openai/v1/",
    apiKey: process.env.FOUNDRY_API_KEY,
    wireApi: "responses",  // For GPT-5 series models
}
```

### Ollama（本地）

```typescript
provider: {
    type: "openai",
    baseUrl: "http://localhost:11434/v1",
    // No apiKey needed for local Ollama
}
```

### Microsoft Foundry Local

[Microsoft Foundry Local](https://foundrylocal.ai) 可讓你在裝置本機以 OpenAI 相容 API 執行 AI 模型。請透過 Foundry Local CLI 安裝後，將 SDK 指向本機 endpoint：

```typescript
provider: {
    type: "openai",
    baseUrl: "http://localhost:<PORT>/v1",
    // No apiKey needed for local Foundry Local
}
```

> **注意：** Foundry Local 使用 **動態埠** — 埠號不是固定的。請使用 `foundry service status` 確認服務目前正在監聽的埠號，然後在 `baseUrl` 中使用該埠號。

開始使用 Foundry Local：

```bash
# Windows: Install Foundry Local CLI (requires winget)
winget install Microsoft.FoundryLocal

# macOS / Linux: see https://foundrylocal.ai for installation instructions
# List available models
foundry model list

# Run a model (starts the local server automatically)
foundry model run phi-4-mini

# Check the port the service is running on
foundry service status
```

### Anthropic

```typescript
provider: {
    type: "anthropic",
    baseUrl: "https://api.anthropic.com",
    apiKey: process.env.ANTHROPIC_API_KEY,
}
```

### Bearer Token 驗證

有些供應商需要使用 bearer token 而非 API 金鑰：

```typescript
provider: {
    type: "openai",
    baseUrl: "https://my-custom-endpoint.example.com/v1",
    bearerToken: process.env.MY_BEARER_TOKEN,  // Sets Authorization header
}
```

> **注意：** `bearerToken` 僅接受 **固定字串權杖**。SDK 不會自動刷新此權杖。若權杖過期，請求會失敗，必須用新的權杖建立新工作階段。

## 自訂模型清單

使用 BYOK 時，CLI 伺服器可能不知道供應商支援哪些模型。你可以在用戶端層級提供自訂 `onListModels` 處理器，讓 `client.listModels()` 以標準 `ModelInfo` 格式回傳供應商模型，便於下游消費者發現可用模型，而無需查詢 CLI。

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
import { CopilotClient } from "@github/copilot-sdk";
import type { ModelInfo } from "@github/copilot-sdk";

const client = new CopilotClient({
    onListModels: () => [
        {
            id: "my-custom-model",
            name: "My Custom Model",
            capabilities: {
                supports: { vision: false, reasoningEffort: false },
                limits: { max_context_window_tokens: 128000 },
            },
        },
    ],
});
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
from copilot import CopilotClient
from copilot.types import ModelInfo, ModelCapabilities, ModelSupports, ModelLimits

client = CopilotClient({
    "on_list_models": lambda: [
        ModelInfo(
            id="my-custom-model",
            name="My Custom Model",
            capabilities=ModelCapabilities(
                supports=ModelSupports(vision=False, reasoning_effort=False),
                limits=ModelLimits(max_context_window_tokens=128000),
            ),
        )
    ],
})
```

</details>

<details>
<summary><strong>Go</strong></summary>

```go
package main

import (
    "context"
    copilot "github.com/github/copilot-sdk/go"
)

func main() {
    client := copilot.NewClient(&copilot.ClientOptions{
        OnListModels: func(ctx context.Context) ([]copilot.ModelInfo, error) {
            return []copilot.ModelInfo{
                {
                    ID:   "my-custom-model",
                    Name: "My Custom Model",
                    Capabilities: copilot.ModelCapabilities{
                        Supports: copilot.ModelSupports{Vision: false, ReasoningEffort: false},
                        Limits:   copilot.ModelLimits{MaxContextWindowTokens: 128000},
                    },
                },
            }, nil
        },
    })
    _ = client
}
```

</details>

<details>
<summary><strong>.NET</strong></summary>

```csharp
using GitHub.Copilot.SDK;

var client = new CopilotClient(new CopilotClientOptions
{
    OnListModels = (ct) => Task.FromResult(new List<ModelInfo>
    {
        new()
        {
            Id = "my-custom-model",
            Name = "My Custom Model",
            Capabilities = new ModelCapabilities
            {
                Supports = new ModelSupports { Vision = false, ReasoningEffort = false },
                Limits = new ModelLimits { MaxContextWindowTokens = 128000 }
            }
        }
    })
});
```

</details>

結果在第一次呼叫後會快取，與預設行為相同。此處理器會完全取代 CLI 的 `models.list` RPC—不會回退到伺服器。

## 限制

使用 BYOK 時，請注意以下限制：

### 身分限制

BYOK 驗證只支援 **靜態憑證**。以下身分提供者 **不支援**：

- ❌ **Microsoft Entra ID（Azure AD）** - 不支援 Entra 受控識別或服務主體
- ❌ **第三方身分提供者** - 不支援 OIDC、SAML 或其他聯邦身分
- ❌ **受控識別** - 不支援 Azure 受控識別

你必須使用你自行管理的 API 金鑰或固定 bearer token。

**為何不支援 Entra ID？** Entra ID 雖會核發 bearer token，但其效期短（通常 1 小時）且需透過 Azure Identity SDK 自動刷新。`bearerToken` 選項只能接受固定字串—SDK 沒有回呼機制來取得新權杖。對於需要 Entra 驗證的長時間工作負載，你必須自行實作權杖刷新邏輯並用新權杖建立新工作階段。

### 功能限制

部分 Copilot 功能在 BYOK 下可能表現不同：

- **模型可用性** - 僅能使用供應商支援的模型
- **速率限制** - 受供應商速率限制影響，而非 Copilot
- **使用量追蹤** - 由供應商追蹤，而非 GitHub Copilot
- **進階請求** - 不會計入 Copilot 進階請求配額

### 供應商限制

| 供應商 | 限制 |
|----------|-------------|
| Azure AI Foundry | 不支援 Entra ID 驗證；必須使用 API 金鑰 |
| Ollama | 無 API 金鑰；僅本機；模型支援依情況而定 |
| [Microsoft Foundry Local](https://foundrylocal.ai) | 僅本機；模型可用性取決於裝置硬體；不需 API 金鑰 |
| OpenAI | 受 OpenAI 速率限制與配額影響 |

## 疑難排解

### "Model not specified" 錯誤

使用 BYOK 時，`model` 參數 **必填**：

```typescript
// ❌ Error: Model required with custom provider
const session = await client.createSession({
    provider: { type: "openai", baseUrl: "..." },
});

// ✅ Correct: Model specified
const session = await client.createSession({
    model: "gpt-4",  // Required!
    provider: { type: "openai", baseUrl: "..." },
});
```

### Azure Endpoint 類型混淆

針對 Azure OpenAI endpoint（`*.openai.azure.com`），請使用正確的 type：

<!-- docs-validate: hidden -->
```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
const session = await client.createSession({
    model: "gpt-4.1",
    provider: {
        type: "azure",
        baseUrl: "https://my-resource.openai.azure.com",
    },
});
```
<!-- /docs-validate: hidden -->

```typescript
// ❌ Wrong: Using "openai" type with native Azure endpoint
provider: {
    type: "openai",  // This won't work correctly
    baseUrl: "https://my-resource.openai.azure.com",
}

// ✅ Correct: Using "azure" type
provider: {
    type: "azure",
    baseUrl: "https://my-resource.openai.azure.com",
}
```

然而，如果你的 Azure AI Foundry 部署提供 OpenAI 相容的 endpoint 路徑（例如 `/openai/v1/`），請使用 `type: "openai"`：

<!-- docs-validate: hidden -->
```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
const session = await client.createSession({
    model: "gpt-4.1",
    provider: {
        type: "openai",
        baseUrl: "https://your-resource.openai.azure.com/openai/v1/",
    },
});
```
<!-- /docs-validate: hidden -->

```typescript
// ✅ Correct: OpenAI-compatible Azure AI Foundry endpoint
provider: {
    type: "openai",
    baseUrl: "https://your-resource.openai.azure.com/openai/v1/",
}
```

### 連線被拒（Ollama）

請確認 Ollama 正在執行且可存取：

```bash
# Check Ollama is running
curl http://localhost:11434/v1/models

# Start Ollama if not running
ollama serve
```

### 連線被拒（Foundry Local）

Foundry Local 使用動態埠，重啟後可能變更。請確認目前埠號：

```bash
# Check the service status and port
foundry service status
```

更新 `baseUrl` 以符合輸出顯示的埠號。若服務未執行，請啟動模型以啟動服務：

```bash
foundry model run phi-4-mini
```

### 驗證失敗

1. 確認 API 金鑰正確且未過期
2. 確認 `baseUrl` 格式符合供應商要求
3. 若使用 bearer token，請確保提供完整權杖（非僅前綴）

## 下一步

- [驗證總覽](./index.md) - 了解所有驗證方式
- [入門指南](../getting-started.md) - 建立你的第一個 Copilot 應用程式
