# 使用 BYOK 的 Azure 受控識別

Copilot SDK 的 [BYOK 模式](../auth/byok.md) 接受靜態 API 金鑰，但 Azure 部署通常改用 **受控識別**（Entra ID）而非長期金鑰。由於 SDK 尚未原生支援 Entra ID 驗證，你可以透過 `bearer_token` 供應商設定欄位使用短期 bearer token。

本指南示範如何使用 [Azure Identity](https://learn.microsoft.com/python/api/azure-identity/azure.identity.defaultazurecredential) 的 `DefaultAzureCredential`，透過 Copilot SDK 驗證並使用 Azure AI Foundry 模型。

## 運作方式

Azure AI Foundry 的 OpenAI 相容 endpoint 可接受 Entra ID 的 bearer token 取代靜態 API 金鑰。流程如下：

1. 使用 `DefaultAzureCredential` 取得 `https://cognitiveservices.azure.com/.default` scope 的權杖
2. 將權杖作為 BYOK 供應商設定中的 `bearer_token`
3. 權杖到期前刷新（通常有效期約 1 小時）

```mermaid
sequenceDiagram
    participant App as Your Application
    participant AAD as Entra ID
    participant SDK as Copilot SDK
    participant Foundry as Azure AI Foundry

    App->>AAD: DefaultAzureCredential.get_token()
    AAD-->>App: Bearer token (~1hr)
    App->>SDK: create_session(provider={bearer_token: token})
    SDK->>Foundry: Request with Authorization: Bearer <token>
    Foundry-->>SDK: Model response
    SDK-->>App: Session events
```

## Python 範例

### 先決條件

```bash
pip install github-copilot-sdk azure-identity
```

### 基本用法

```python
import asyncio
import os

from azure.identity import DefaultAzureCredential
from copilot import CopilotClient, ProviderConfig, SessionConfig

COGNITIVE_SERVICES_SCOPE = "https://cognitiveservices.azure.com/.default"


async def main():
    # Get a token using Managed Identity, Azure CLI, or other credential chain
    credential = DefaultAzureCredential()
    token = credential.get_token(COGNITIVE_SERVICES_SCOPE).token

    foundry_url = os.environ["AZURE_AI_FOUNDRY_RESOURCE_URL"]

    client = CopilotClient()
    await client.start()

    session = await client.create_session(
        SessionConfig(
            model="gpt-4.1",
            provider=ProviderConfig(
                type="openai",
                base_url=f"{foundry_url.rstrip('/')}/openai/v1/",
                bearer_token=token,  # Short-lived bearer token
                wire_api="responses",
            ),
        )
    )

    response = await session.send_and_wait({"prompt": "Hello from Managed Identity!"})
    print(response.data.content)

    await client.stop()


asyncio.run(main())
```

### 長時間執行應用的權杖刷新

Bearer token 會過期（通常約 1 小時）。對於伺服器或長時間執行的代理程式，請在建立每個工作階段前刷新權杖：

```python
from azure.identity import DefaultAzureCredential
from copilot import CopilotClient, ProviderConfig, SessionConfig

COGNITIVE_SERVICES_SCOPE = "https://cognitiveservices.azure.com/.default"


class ManagedIdentityCopilotAgent:
    """Copilot agent that refreshes Entra ID tokens for Azure AI Foundry."""

    def __init__(self, foundry_url: str, model: str = "gpt-4.1"):
        self.foundry_url = foundry_url.rstrip("/")
        self.model = model
        self.credential = DefaultAzureCredential()
        self.client = CopilotClient()

    def _get_session_config(self) -> SessionConfig:
        """Build a SessionConfig with a fresh bearer token."""
        token = self.credential.get_token(COGNITIVE_SERVICES_SCOPE).token
        return SessionConfig(
            model=self.model,
            provider=ProviderConfig(
                type="openai",
                base_url=f"{self.foundry_url}/openai/v1/",
                bearer_token=token,
                wire_api="responses",
            ),
        )

    async def chat(self, prompt: str) -> str:
        """Send a prompt and return the response text."""
        # Fresh token for each session
        config = self._get_session_config()
        session = await self.client.create_session(config)

        response = await session.send_and_wait({"prompt": prompt})
        await session.disconnect()

        return response.data.content if response else ""
```

## Node.js / TypeScript 範例

<!-- docs-validate: skip -->
```typescript
import { DefaultAzureCredential } from "@azure/identity";
import { CopilotClient } from "@github/copilot-sdk";

const credential = new DefaultAzureCredential();
const tokenResponse = await credential.getToken(
  "https://cognitiveservices.azure.com/.default"
);

const client = new CopilotClient();

const session = await client.createSession({
  model: "gpt-4.1",
  provider: {
    type: "openai",
    baseUrl: `${process.env.AZURE_AI_FOUNDRY_RESOURCE_URL}/openai/v1/`,
    bearerToken: tokenResponse.token,
    wireApi: "responses",
  },
});

const response = await session.sendAndWait({ prompt: "Hello!" });
console.log(response?.data.content);

await client.stop();
```

## .NET 範例

<!-- docs-validate: skip -->
```csharp
using Azure.Identity;
using GitHub.Copilot;

var credential = new DefaultAzureCredential();
var token = await credential.GetTokenAsync(
    new Azure.Core.TokenRequestContext(
        new[] { "https://cognitiveservices.azure.com/.default" }));

await using var client = new CopilotClient();
var foundryUrl = Environment.GetEnvironmentVariable("AZURE_AI_FOUNDRY_RESOURCE_URL");

await using var session = await client.CreateSessionAsync(new SessionConfig
{
    Model = "gpt-4.1",
    Provider = new ProviderConfig
    {
        Type = "openai",
        BaseUrl = $"{foundryUrl!.TrimEnd('/')}/openai/v1/",
        BearerToken = token.Token,
        WireApi = "responses",
    },
});

var response = await session.SendAndWaitAsync(
    new MessageOptions { Prompt = "Hello from Managed Identity!" });
Console.WriteLine(response?.Data.Content);
```

## 環境設定

| 變數 | 說明 | 範例 |
|----------|-------------|---------|
| `AZURE_AI_FOUNDRY_RESOURCE_URL` | 你的 Azure AI Foundry 資源 URL | `https://myresource.openai.azure.com` |

不需要 API 金鑰環境變數—驗證由 `DefaultAzureCredential` 處理，會自動支援：

- **受控識別**（系統指派或使用者指派）— 適用於 Azure 上的應用程式
- **Azure CLI**（`az login`）— 適用於本機開發
- **環境變數**（`AZURE_CLIENT_ID`、`AZURE_TENANT_ID`、`AZURE_CLIENT_SECRET`）— 適用於服務主體
- **工作負載識別** — 適用於 Kubernetes
