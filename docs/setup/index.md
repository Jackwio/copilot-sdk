# 設定指南

這些指南將帶你依你的使用情境設定 Copilot SDK——從個人 side project 到服務數千名使用者的生產平台。

## 架構一覽

每個 Copilot SDK 整合都遵循相同的核心模式：你的應用程式與 SDK 溝通，SDK 透過 JSON-RPC 與 Copilot CLI 互動。不同設定之間的差異在於 **CLI 執行位置**、**使用者如何驗證** 以及 **如何管理工作階段**。

```mermaid
flowchart TB
    subgraph YourApp["Your Application"]
        SDK["SDK Client"]
    end

    subgraph CLI["Copilot CLI"]
        direction TB
        RPC["JSON-RPC Server"]
        Auth["Authentication"]
        Sessions["Session Manager"]
        Models["Model Provider"]
    end

    SDK -- "JSON-RPC<br/>(stdio or TCP)" --> RPC
    RPC --> Auth
    RPC --> Sessions
    Auth --> Models

    style YourApp fill:#0d1117,stroke:#58a6ff,color:#c9d1d9
    style CLI fill:#161b22,stroke:#3fb950,color:#c9d1d9
```

以下設定指南可協助你針對不同情境配置各層。

## 你是哪一種角色？

### 🧑‍💻 興趣開發者

你正在打造個人助理、side project 或實驗性應用程式。你想用最簡單的方式讓 Copilot 進入你的程式碼。

**從這裡開始：**
1. **[本機 CLI](./local-cli.md)** — 使用你機器上已登入的 CLI
2. **[內嵌 CLI](./bundled-cli.md)** — 將所有內容打包成獨立應用程式

### 🏢 內部應用程式開發者

你在為團隊或公司打造工具。使用者是員工，需要使用企業 GitHub 帳號或組織成員資格進行驗證。

**從這裡開始：**
1. **[GitHub OAuth](./github-oauth.md)** — 讓員工用 GitHub 帳號登入
2. **[後端服務](./backend-services.md)** — 在你的內部服務中執行 SDK

**若要擴充到單一伺服器以外：**
3. **[擴充與多租戶](./scaling.md)** — 處理多使用者與多服務

### 🚀 應用程式開發者（ISV）

你在為客戶打造產品。你需要處理使用者驗證——可以透過 GitHub，或自行管理身分。

**從這裡開始：**
1. **[GitHub OAuth](./github-oauth.md)** — 讓客戶用 GitHub 登入
2. **[BYOK](../auth/byok.md)** — 使用你自己的模型金鑰管理身分
3. **[後端服務](./backend-services.md)** — 以伺服器端程式碼驅動產品

**進入生產環境時：**
4. **[擴充與多租戶](./scaling.md)** — 可靠地服務大量客戶

### 🏗️ 平台開發者

你在平台中內嵌 Copilot——API、開發者工具或其他開發者要基於其構建的基礎設施。你需要對工作階段、擴充與多租戶有細緻控制。

**從這裡開始：**
1. **[後端服務](./backend-services.md)** — 核心伺服器端整合
2. **[擴充與多租戶](./scaling.md)** — 工作階段隔離、水平擴充、持久化

**依你的驗證模式選擇：**
3. **[GitHub OAuth](./github-oauth.md)** — 適用 GitHub 驗證使用者
4. **[BYOK](../auth/byok.md)** — 適用自管身分與模型存取

## 決策矩陣

用下表依需求找到最合適的指南：

| 需求 | 指南 |
|---------------|-------|
| 最簡單的設定 | [本機 CLI](./local-cli.md) |
| 打包成獨立 Copilot 應用程式 | [內嵌 CLI](./bundled-cli.md) |
| 使用者透過 GitHub 登入 | [GitHub OAuth](./github-oauth.md) |
| 使用你自己的模型金鑰（OpenAI、Azure 等） | [BYOK](../auth/byok.md) |
| 透過受控識別進行 Azure BYOK（無需 API 金鑰） | [Azure 受控識別](./azure-managed-identity.md) |
| 在伺服器上執行 SDK | [後端服務](./backend-services.md) |
| 服務多使用者 / 水平擴充 | [擴充與多租戶](./scaling.md) |

## 設定比較

```mermaid
flowchart LR
    subgraph Auth["Authentication"]
        A1["Signed-in CLI<br/>(local)"]
        A2["GitHub OAuth<br/>(multi-user)"]
        A3["Env Vars / Tokens<br/>(server)"]
        A4["BYOK<br/>(your keys)"]
    end

    subgraph Deploy["Deployment"]
        D1["Local Process<br/>(auto-managed)"]
        D2["Bundled Binary<br/>(shipped with app)"]
        D3["External Server<br/>(headless CLI)"]
    end

    subgraph Scale["Scaling"]
        S1["Single User<br/>(one CLI)"]
        S2["Multi-User<br/>(shared CLI)"]
        S3["Isolated<br/>(CLI per user)"]
    end

    A1 --> D1 --> S1
    A2 --> D3 --> S2
    A3 --> D3 --> S2
    A4 --> D2 --> S1
    A2 --> D3 --> S3
    A3 --> D3 --> S3

    style Auth fill:#0d1117,stroke:#58a6ff,color:#c9d1d9
    style Deploy fill:#0d1117,stroke:#3fb950,color:#c9d1d9
    style Scale fill:#0d1117,stroke:#f0883e,color:#c9d1d9
```

## 先決條件

所有指南都假設你已具備：

- **Copilot CLI** 已安裝（[安裝指南](https://docs.github.com/en/copilot/how-tos/set-up/install-copilot-cli)）
- **已安裝任一 SDK：**
  - Node.js：`npm install @github/copilot-sdk`
  - Python：`pip install github-copilot-sdk`
  - Go：`go get github.com/github/copilot-sdk/go`
  - .NET：`dotnet add package GitHub.Copilot.SDK`

如果你是第一次接觸，請先完成 **[入門教學](../getting-started.md)**，再回到這裡進行生產設定。

## 下一步

從上方的[決策矩陣](#決策矩陣)挑選符合你情境的指南，或從最接近你角色的描述開始。
