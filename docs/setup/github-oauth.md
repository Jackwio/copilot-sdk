# GitHub OAuth 設定

讓使用者以 GitHub 帳號驗證，透過你的應用程式使用 Copilot。支援個人帳號、組織成員與企業身分。

**最適合：** 多使用者應用、具組織存取控制的內部工具、SaaS 產品、使用者擁有 GitHub 帳號的應用程式。

## 運作方式

你建立 GitHub OAuth App（或 GitHub App），使用者授權後，你將其存取權杖傳給 SDK。Copilot 請求會以每位已驗證使用者的身分發送，並使用其 Copilot 訂閱。

```mermaid
sequenceDiagram
    participant User
    participant App as Your App
    participant GH as GitHub
    participant SDK as SDK Client
    participant CLI as Copilot CLI
    participant API as Copilot API

    User->>App: Click "Sign in with GitHub"
    App->>GH: Redirect to OAuth authorize
    GH->>User: "Authorize this app?"
    User->>GH: Approve
    GH->>App: Authorization code
    App->>GH: Exchange code for token
    GH-->>App: Access token (gho_xxx)

    App->>SDK: Create client with token
    SDK->>CLI: Start with githubToken
    CLI->>API: Request (as user)
    API-->>CLI: Response
    CLI-->>SDK: Result
    SDK-->>App: Display to user
```

**主要特性：**
- 每位使用者以自己的 GitHub 帳號驗證
- Copilot 使用量會計入各使用者的訂閱
- 支援 GitHub 組織與企業帳號
- 你的應用程式不需管理模型 API 金鑰—全部由 GitHub 負責

## 架構

```mermaid
flowchart TB
    subgraph Users["Users"]
        U1["👤 User A<br/>(Org Member)"]
        U2["👤 User B<br/>(Enterprise)"]
        U3["👤 User C<br/>(Personal)"]
    end

    subgraph App["Your Application"]
        OAuth["OAuth Flow"]
        TokenStore["Token Store"]
        SDK["SDK Client(s)"]
    end

    subgraph CLI["Copilot CLI"]
        RPC["JSON-RPC"]
    end

    U1 --> OAuth
    U2 --> OAuth
    U3 --> OAuth
    OAuth --> TokenStore
    TokenStore --> SDK
    SDK --> RPC
    RPC --> Copilot["☁️ GitHub Copilot"]

    style Users fill:#161b22,stroke:#8b949e,color:#c9d1d9
    style App fill:#0d1117,stroke:#58a6ff,color:#c9d1d9
    style CLI fill:#0d1117,stroke:#3fb950,color:#c9d1d9
```

## 步驟 1：建立 GitHub OAuth App

1. 前往 **GitHub Settings → Developer Settings → OAuth Apps → New OAuth App**
   （若為組織：**Organization Settings → Developer Settings**）

2. 填寫：
   - **Application name**：你的應用程式名稱
   - **Homepage URL**：你的應用程式網址
   - **Authorization callback URL**：你的 OAuth callback 端點（例如 `https://yourapp.com/auth/callback`）

3. 記下你的 **Client ID** 並建立 **Client Secret**

> **GitHub App 與 OAuth App：** 兩者皆可使用。GitHub App 提供更細緻的權限，建議新專案採用；OAuth App 設定較簡單。從 SDK 的角度看，權杖流程相同。

## 步驟 2：實作 OAuth 流程

你的應用程式需處理標準 GitHub OAuth 流程。以下是伺服器端的權杖交換：

```typescript
// Server-side: Exchange authorization code for user token
async function handleOAuthCallback(code: string): Promise<string> {
    const response = await fetch("https://github.com/login/oauth/access_token", {
        method: "POST",
        headers: {
            "Content-Type": "application/json",
            Accept: "application/json",
        },
        body: JSON.stringify({
            client_id: process.env.GITHUB_CLIENT_ID,
            client_secret: process.env.GITHUB_CLIENT_SECRET,
            code,
        }),
    });

    const data = await response.json();
    return data.access_token; // gho_xxxx or ghu_xxxx
}
```

## 步驟 3：把權杖傳給 SDK

為每位已驗證使用者建立 SDK 用戶端並傳入權杖：

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
import { CopilotClient } from "@github/copilot-sdk";

// Create a client for an authenticated user
function createClientForUser(userToken: string): CopilotClient {
    return new CopilotClient({
        githubToken: userToken,
        useLoggedInUser: false,  // Don't fall back to CLI login
    });
}

// Usage
const client = createClientForUser("gho_user_access_token");
const session = await client.createSession({
    sessionId: `user-${userId}-session`,
    model: "gpt-4.1",
});

const response = await session.sendAndWait({ prompt: "Hello!" });
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
from copilot import CopilotClient

def create_client_for_user(user_token: str) -> CopilotClient:
    return CopilotClient({
        "github_token": user_token,
        "use_logged_in_user": False,
    })

# Usage
client = create_client_for_user("gho_user_access_token")
await client.start()

session = await client.create_session({
    "session_id": f"user-{user_id}-session",
    "model": "gpt-4.1",
})

response = await session.send_and_wait({"prompt": "Hello!"})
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
	copilot "github.com/github/copilot-sdk/go"
)

func createClientForUser(userToken string) *copilot.Client {
	return copilot.NewClient(&copilot.ClientOptions{
		GitHubToken:     userToken,
		UseLoggedInUser: copilot.Bool(false),
	})
}

func main() {
	ctx := context.Background()
	userID := "user1"

	client := createClientForUser("gho_user_access_token")
	client.Start(ctx)
	defer client.Stop()

	session, _ := client.CreateSession(ctx, &copilot.SessionConfig{
		SessionID: fmt.Sprintf("user-%s-session", userID),
		Model:     "gpt-4.1",
	})
	response, _ := session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "Hello!"})
	_ = response
}
```
<!-- /docs-validate: hidden -->

```go
func createClientForUser(userToken string) *copilot.Client {
    return copilot.NewClient(&copilot.ClientOptions{
        GithubToken:     userToken,
        UseLoggedInUser: copilot.Bool(false),
    })
}

// Usage
client := createClientForUser("gho_user_access_token")
client.Start(ctx)
defer client.Stop()

session, _ := client.CreateSession(ctx, &copilot.SessionConfig{
    SessionID: fmt.Sprintf("user-%s-session", userID),
    Model:     "gpt-4.1",
})
response, _ := session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "Hello!"})
```

</details>

<details>
<summary><strong>.NET</strong></summary>

<!-- docs-validate: hidden -->
```csharp
using GitHub.Copilot.SDK;

CopilotClient CreateClientForUser(string userToken) =>
    new CopilotClient(new CopilotClientOptions
    {
        GithubToken = userToken,
        UseLoggedInUser = false,
    });

var userId = "user1";

await using var client = CreateClientForUser("gho_user_access_token");
await using var session = await client.CreateSessionAsync(new SessionConfig
{
    SessionId = $"user-{userId}-session",
    Model = "gpt-4.1",
});

var response = await session.SendAndWaitAsync(
    new MessageOptions { Prompt = "Hello!" });
```
<!-- /docs-validate: hidden -->

```csharp
CopilotClient CreateClientForUser(string userToken) =>
    new CopilotClient(new CopilotClientOptions
    {
        GithubToken = userToken,
        UseLoggedInUser = false,
    });

// Usage
await using var client = CreateClientForUser("gho_user_access_token");
await using var session = await client.CreateSessionAsync(new SessionConfig
{
    SessionId = $"user-{userId}-session",
    Model = "gpt-4.1",
});

var response = await session.SendAndWaitAsync(
    new MessageOptions { Prompt = "Hello!" });
```

</details>

## 企業與組織存取

GitHub OAuth 天然支援企業情境。使用者以 GitHub 驗證時，其組織成員資格與企業關聯會一併帶入。

```mermaid
flowchart TB
    subgraph Enterprise["GitHub Enterprise"]
        Org1["Org: Engineering"]
        Org2["Org: Data Science"]
    end

    subgraph Users
        U1["👤 Alice<br/>(Engineering)"]
        U2["👤 Bob<br/>(Data Science)"]
    end

    U1 -.->|member| Org1
    U2 -.->|member| Org2

    subgraph App["Your Internal App"]
        OAuth["OAuth + Org Check"]
        SDK["SDK Client"]
    end

    U1 --> OAuth
    U2 --> OAuth
    OAuth -->|"Verify org membership"| GH["GitHub API"]
    OAuth --> SDK

    style Enterprise fill:#161b22,stroke:#f0883e,color:#c9d1d9
    style App fill:#0d1117,stroke:#58a6ff,color:#c9d1d9
```

### 驗證組織成員資格

OAuth 後，檢查使用者是否屬於你的組織：

```typescript
async function verifyOrgMembership(
    token: string,
    requiredOrg: string
): Promise<boolean> {
    const response = await fetch("https://api.github.com/user/orgs", {
        headers: { Authorization: `Bearer ${token}` },
    });
    const orgs = await response.json();
    return orgs.some((org: any) => org.login === requiredOrg);
}

// In your auth flow
const token = await handleOAuthCallback(code);
if (!await verifyOrgMembership(token, "my-company")) {
    throw new Error("User is not a member of the required organization");
}
const client = createClientForUser(token);
```

### 企業受控使用者（EMU）

對於 GitHub Enterprise Managed Users，流程相同—EMU 使用者和一般使用者一樣透過 GitHub OAuth 驗證。其企業政策（IP 限制、SAML SSO）由 GitHub 自動套用。

```typescript
// No special SDK configuration needed for EMU
// Enterprise policies are enforced server-side by GitHub
const client = new CopilotClient({
    githubToken: emuUserToken,  // Works the same as regular tokens
    useLoggedInUser: false,
});
```

## 支援的權杖類型

| 權杖前綴 | 來源 | 可用？ |
|-------------|--------|--------|
| `gho_` | OAuth 使用者存取權杖 | ✅ |
| `ghu_` | GitHub App 使用者存取權杖 | ✅ |
| `github_pat_` | 細粒度 Personal Access Token | ✅ |
| `ghp_` | 傳統 Personal Access Token | ❌（已淘汰） |

## 權杖生命週期

```mermaid
flowchart LR
    A["User authorizes"] --> B["Token issued<br/>(gho_xxx)"]
    B --> C{"Token valid?"}
    C -->|Yes| D["SDK uses token"]
    C -->|No| E["Refresh or<br/>re-authorize"]
    E --> B
    D --> F{"User revokes<br/>or token expires?"}
    F -->|Yes| E
    F -->|No| D

    style A fill:#0d1117,stroke:#3fb950,color:#c9d1d9
    style E fill:#0d1117,stroke:#f0883e,color:#c9d1d9
```

**重要：** 你的應用程式需要負責權杖儲存、刷新與過期處理。SDK 只會使用你提供的權杖—不會管理 OAuth 生命週期。

### 權杖刷新模式

```typescript
async function getOrRefreshToken(userId: string): Promise<string> {
    const stored = await tokenStore.get(userId);

    if (stored && !isExpired(stored)) {
        return stored.accessToken;
    }

    if (stored?.refreshToken) {
        const refreshed = await refreshGitHubToken(stored.refreshToken);
        await tokenStore.set(userId, refreshed);
        return refreshed.accessToken;
    }

    throw new Error("User must re-authenticate");
}
```

## 多使用者模式

### 每位使用者一個用戶端（建議）

每位使用者使用自己的 SDK 用戶端與權杖。提供最佳隔離性。

```typescript
const clients = new Map<string, CopilotClient>();

function getClientForUser(userId: string, token: string): CopilotClient {
    if (!clients.has(userId)) {
        clients.set(userId, new CopilotClient({
            githubToken: token,
            useLoggedInUser: false,
        }));
    }
    return clients.get(userId)!;
}
```

### 共享 CLI，按請求傳遞權杖

若要降低資源使用量，可執行單一外部 CLI 伺服器並為每個工作階段傳入權杖。此模式請見 [後端服務](./backend-services.md)。

## 限制

| 限制 | 說明 |
|------------|---------|
| **需要 Copilot 訂閱** | 每位使用者都需具備有效的 Copilot 訂閱 |
| **權杖管理由你負責** | 儲存、刷新與過期處理 |
| **需要 GitHub 帳號** | 使用者必須擁有 GitHub 帳號 |
| **每位使用者有速率限制** | 受各使用者的 Copilot 速率限制影響 |

## 何時該升級配置

| 需求 | 下一個指南 |
|------|-----------|
| 使用者沒有 GitHub 帳號 | [BYOK](../auth/byok.md) |
| 在伺服器上執行 SDK | [後端服務](./backend-services.md) |
| 處理大量並行使用者 | [擴充與多租戶](./scaling.md) |

## 下一步

- **[驗證文件](../auth/index.md)** — 完整驗證方式參考
- **[後端服務](./backend-services.md)** — 伺服器端執行 SDK
- **[擴充與多租戶](./scaling.md)** — 大規模使用者處理
