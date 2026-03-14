# 功能

這些指南涵蓋你可加入 Copilot SDK 應用程式的各項能力。每份指南都包含所有支援語言（TypeScript、Python、Go、.NET）的範例。

> **第一次使用 SDK？** 請先閱讀 [入門教學](../getting-started.md)，再回到這裡新增更多能力。

## 指南

| 功能 | 說明 |
|---|---|
| [鉤子](./hooks.md) | 攔截並自訂工作階段行為—控制工具執行、轉換結果、處理錯誤 |
| [自訂代理程式](./custom-agents.md) | 定義具有範圍限制工具與指示的專門化子代理程式 |
| [MCP 伺服器](./mcp.md) | 整合 Model Context Protocol 伺服器以存取外部工具 |
| [技能](./skills.md) | 從目錄載入可重用的提示模組 |
| [影像輸入](./image-input.md) | 以附件形式將影像送入工作階段 |
| [串流事件](./streaming-events.md) | 訂閱即時工作階段事件（40+ 種事件類型） |
| [導向與佇列](./steering-and-queueing.md) | 控制訊息傳遞—立即導向 vs. 依序佇列 |
| [工作階段持久化](./session-persistence.md) | 重啟後恢復工作階段、管理工作階段儲存 |

## 相關資源

- [鉤子參考](../hooks/index.md) — 各鉤子類型的詳細 API 參考
- [整合](../integrations/microsoft-agent-framework.md) — 與其他平台整合（MAF 等）
- [疑難排解](../troubleshooting/debugging.md) — 當事情不如預期時
- [相容性](../troubleshooting/compatibility.md) — SDK 與 CLI 功能矩陣
