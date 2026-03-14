# GitHub Copilot SDK 文件

歡迎來到 GitHub Copilot SDK 文件。無論你是在打造第一個 Copilot 驅動的應用程式，或是部署到生產環境，都能在這裡找到所需資訊。

## 從哪裡開始

| 我想要... | 前往 |
|---|---|
| **建立第一個應用程式** | [入門指南](./getting-started.md) — 端到端教學，含串流與自訂工具 |
| **進行生產環境設定** | [設定指南](./setup/index.md) — 架構、部署模式、擴充 |
| **設定驗證** | [驗證](./auth/index.md) — GitHub OAuth、環境變數、BYOK |
| **為應用程式新增功能** | [功能](./features/index.md) — 鉤子、自訂代理程式、MCP、技能等 |
| **除錯問題** | [疑難排解](./troubleshooting/debugging.md) — 常見問題與解法 |

## 文件地圖

### [入門指南](./getting-started.md)

一步一步帶你從零到可運作的 Copilot 應用程式，包含串流回應與自訂工具。

### [設定](./setup/index.md)

如何針對你的使用情境設定與部署 SDK。

- [本機 CLI](./setup/local-cli.md) — 最簡單路徑，使用你已登入的 CLI
- [內嵌 CLI](./setup/bundled-cli.md) — 隨你的應用程式一起部署 CLI
- [後端服務](./setup/backend-services.md) — 伺服器端使用無頭 CLI 走 TCP
- [GitHub OAuth](./setup/github-oauth.md) — 實作 OAuth 流程
- [Azure 受控識別](./setup/azure-managed-identity.md) — 使用 Azure AI Foundry 的 BYOK
- [擴充與多租戶](./setup/scaling.md) — 水平擴充與隔離模式

### [驗證](./auth/index.md)

設定使用者與服務如何與 Copilot 驗證。

- [驗證總覽](./auth/index.md) — 方法、優先順序與範例
- [Bring Your Own Key (BYOK)](./auth/byok.md) — 使用你自己的 OpenAI、Azure、Anthropic 等 API 金鑰

### [功能](./features/index.md)

使用 SDK 能力打造功能的指南。

- [鉤子](./features/hooks.md) — 攔截並自訂工作階段行為
- [自訂代理程式](./features/custom-agents.md) — 定義專門化子代理程式
- [MCP 伺服器](./features/mcp.md) — 整合 Model Context Protocol 伺服器
- [技能](./features/skills.md) — 載入可重用的提示模組
- [影像輸入](./features/image-input.md) — 將影像作為附件送入工作階段
- [串流事件](./features/streaming-events.md) — 即時事件參考
- [導向與佇列](./features/steering-and-queueing.md) — 訊息傳遞模式
- [工作階段持久化](./features/session-persistence.md) — 在重啟後恢復工作階段

### [鉤子參考](./hooks/index.md)

每種工作階段鉤子的詳細 API 參考。

- [工具使用前](./hooks/pre-tool-use.md) — 核准、拒絕或修改工具呼叫
- [工具使用後](./hooks/post-tool-use.md) — 轉換工具結果
- [使用者提示已送出](./hooks/user-prompt-submitted.md) — 修改或過濾使用者訊息
- [工作階段生命週期](./hooks/session-lifecycle.md) — 工作階段開始與結束
- [錯誤處理](./hooks/error-handling.md) — 自訂錯誤處理

### [疑難排解](./troubleshooting/debugging.md)

- [除錯指南](./troubleshooting/debugging.md) — 常見問題與解法
- [MCP 除錯](./troubleshooting/mcp-debugging.md) — MCP 專屬疑難排解
- [相容性](./troubleshooting/compatibility.md) — SDK 與 CLI 功能矩陣

### [可觀測性](./observability/opentelemetry.md)

- [OpenTelemetry 儀表化](./observability/opentelemetry.md) — 內建 TelemetryConfig、追蹤脈絡傳播與應用程式層級追蹤

### [整合](./integrations/microsoft-agent-framework.md)

使用 SDK 與其他平台與框架整合的指南。

- [Microsoft Agent Framework](./integrations/microsoft-agent-framework.md) — MAF 多代理工作流程
