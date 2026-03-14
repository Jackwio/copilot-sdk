# 驗證

GitHub Copilot SDK 支援多種驗證方式，以符合不同使用情境。請選擇最符合你部署場景的方法。

## 驗證方式

| 方法 | 使用情境 | 是否需要 Copilot 訂閱 |
|--------|----------|-------------------------------|
| [GitHub 已登入使用者](#github-已登入使用者) | 使用者透過 GitHub 登入的互動式應用 | 是 |
| [GitHub OAuth App](#oauth-github-app) | 透過 OAuth 代表使用者行為的應用 | 是 |
| [環境變數](#環境變數) | CI/CD、自動化、伺服器對伺服器 | 是 |
| [BYOK (Bring Your Own Key)](./byok.md) | 使用你自己的 API 金鑰（Azure AI Foundry、OpenAI 等） | 否 |

## GitHub 已登入使用者

這是以互動方式執行 Copilot CLI 時的預設驗證方式。使用者透過 GitHub OAuth 裝置流程驗證，SDK 會使用其儲存的憑證。

**運作方式：**
1. 使用者執行 `copilot` CLI 並透過 GitHub OAuth 登入
2. 憑證安全地儲存在系統鑰匙圈
3. SDK 自動使用已儲存的憑證

**SDK 設定：**

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
import { CopilotClient } from "@github/copilot-sdk";

// Default: uses logged-in user credentials
const client = new CopilotClient();
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
from copilot import CopilotClient

# Default: uses logged-in user credentials
client = CopilotClient()
await client.start()
```

</details>

<details>
<summary><strong>Go</strong></summary>

<!-- docs-validate: hidden -->
```go
package main

import copilot "github.com/github/copilot-sdk/go"

func main() {
	// Default: uses logged-in user credentials
	client := copilot.NewClient(nil)
	_ = client
}
```
<!-- /docs-validate: hidden -->

```go
import copilot "github.com/github/copilot-sdk/go"

// Default: uses logged-in user credentials
client := copilot.NewClient(nil)
```

</details>

<details>
<summary><strong>.NET</strong></summary>

```csharp
using GitHub.Copilot.SDK;

// Default: uses logged-in user credentials
await using var client = new CopilotClient();
```

</details>

**適用情境：**
- 使用者直接互動的桌面應用程式
- 開發與測試環境
- 任何可互動登入的情境

## GitHub OAuth App 驗證

使用 GitHub OAuth App 讓使用者透過你的應用程式驗證，並將其憑證傳給 SDK。這讓你的應用程式可以代表授權使用者發出 Copilot API 請求。

**運作方式：**
1. 使用者授權你的 GitHub OAuth App
2. 你的應用程式取得使用者存取權杖（`gho_` 或 `ghu_` 前綴）
3. 透過 `githubToken` 選項將權杖傳給 SDK

**SDK 設定：**

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient({
    githubToken: userAccessToken,  // Token from OAuth flow
    useLoggedInUser: false,        // Don't use stored CLI credentials
});
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
from copilot import CopilotClient

client = CopilotClient({
    "github_token": user_access_token,  # Token from OAuth flow
    "use_logged_in_user": False,        # Don't use stored CLI credentials
})
await client.start()
```

</details>

<details>
<summary><strong>Go</strong></summary>

<!-- docs-validate: hidden -->
```go
package main

import copilot "github.com/github/copilot-sdk/go"

func main() {
	userAccessToken := "token"
	client := copilot.NewClient(&copilot.ClientOptions{
		GitHubToken:     userAccessToken,
		UseLoggedInUser: copilot.Bool(false),
	})
	_ = client
}
```
<!-- /docs-validate: hidden -->

```go
import copilot "github.com/github/copilot-sdk/go"

client := copilot.NewClient(&copilot.ClientOptions{
    GithubToken:     userAccessToken,   // Token from OAuth flow
    UseLoggedInUser: copilot.Bool(false), // Don't use stored CLI credentials
})
```

</details>

<details>
<summary><strong>.NET</strong></summary>

<!-- docs-validate: hidden -->
```csharp
using GitHub.Copilot.SDK;

var userAccessToken = "token";
await using var client = new CopilotClient(new CopilotClientOptions
{
    GithubToken = userAccessToken,
    UseLoggedInUser = false,
});
```
<!-- /docs-validate: hidden -->

```csharp
using GitHub.Copilot.SDK;

await using var client = new CopilotClient(new CopilotClientOptions
{
    GithubToken = userAccessToken,     // Token from OAuth flow
    UseLoggedInUser = false,           // Don't use stored CLI credentials
});
```

</details>

**支援的權杖類型：**
- `gho_` - OAuth 使用者存取權杖
- `ghu_` - GitHub App 使用者存取權杖  
- `github_pat_` - 細粒度 Personal Access Token

**不支援：**
- `ghp_` - 傳統 Personal Access Token（已淘汰）

**適用情境：**
- 使用者透過 GitHub 登入的 Web 應用程式
- 建立在 Copilot 之上的 SaaS 應用
- 需要代表不同使用者發出請求的多使用者應用

## 環境變數

在自動化、CI/CD 流水線與伺服器對伺服器情境中，可使用環境變數進行驗證。

**支援的環境變數（依優先順序）：**
1. `COPILOT_GITHUB_TOKEN` - 建議用於明確的 Copilot 使用情境
2. `GH_TOKEN` - 與 GitHub CLI 相容
3. `GITHUB_TOKEN` - 與 GitHub Actions 相容

**運作方式：**
1. 設定其中一個支援的環境變數並提供有效權杖
2. SDK 會自動偵測並使用該權杖

**SDK 設定：**

不需要修改程式碼—SDK 會自動偵測環境變數：

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
import { CopilotClient } from "@github/copilot-sdk";

// Token is read from environment variable automatically
const client = new CopilotClient();
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
from copilot import CopilotClient

# Token is read from environment variable automatically
client = CopilotClient()
await client.start()
```

</details>

**適用情境：**
- CI/CD 流水線（GitHub Actions、Jenkins 等）
- 自動化測試
- 使用服務帳號的伺服器端應用
- 不想使用互動登入的開發情境

## BYOK（Bring Your Own Key）

BYOK 讓你使用自己的模型供應商 API 金鑰（如 Azure AI Foundry、OpenAI 或 Anthropic）。這完全繞過 GitHub Copilot 驗證。

**主要優點：**
- 不需要 GitHub Copilot 訂閱
- 可使用企業模型部署
- 直接向模型供應商計費
- 支援 Azure AI Foundry、OpenAI、Anthropic 與 OpenAI 相容 endpoint

**完整細節請參考 [BYOK 文件](./byok.md)**，包含：
- Azure AI Foundry 設定
- 供應商設定選項
- 限制與注意事項
- 完整程式碼範例

## 驗證優先順序

當有多種驗證方式可用時，SDK 會依下列優先順序使用：

1. **明確指定 `githubToken`** - 直接傳給 SDK 建構子的權杖
2. **HMAC 金鑰** - `CAPI_HMAC_KEY` 或 `COPILOT_HMAC_KEY` 環境變數
3. **直接 API 權杖** - `COPILOT_API_URL` 搭配 `GITHUB_COPILOT_API_TOKEN`
4. **環境變數權杖** - `COPILOT_GITHUB_TOKEN` → `GH_TOKEN` → `GITHUB_TOKEN`
5. **已儲存的 OAuth 憑證** - 先前 `copilot` CLI 登入取得
6. **GitHub CLI** - `gh auth` 憑證

## 停用自動登入

若要避免 SDK 自動使用已儲存的憑證或 `gh` CLI 驗證，請使用 `useLoggedInUser: false`：

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
const client = new CopilotClient({
    useLoggedInUser: false,  // Only use explicit tokens
});
```

</details>

<details>
<summary><strong>Python</strong></summary>

<!-- docs-validate: hidden -->
```python
from copilot import CopilotClient

client = CopilotClient({
    "use_logged_in_user": False,
})
```
<!-- /docs-validate: hidden -->

```python
client = CopilotClient({
    "use_logged_in_user": False,  # Only use explicit tokens
})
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
		UseLoggedInUser: copilot.Bool(false),
	})
	_ = client
}
```
<!-- /docs-validate: hidden -->

```go
client := copilot.NewClient(&copilot.ClientOptions{
    UseLoggedInUser: copilot.Bool(false),  // Only use explicit tokens
})
```

</details>

<details>
<summary><strong>.NET</strong></summary>

```csharp
await using var client = new CopilotClient(new CopilotClientOptions
{
    UseLoggedInUser = false,  // Only use explicit tokens
});
```

</details>

## 下一步

- [BYOK 文件](./byok.md) - 了解如何使用自己的 API 金鑰
- [入門指南](../getting-started.md) - 建立你的第一個 Copilot 應用程式
- [MCP 伺服器](../features/mcp.md) - 連線至外部工具
