# Copilot CLI 擴充套件

擴充套件可為 Copilot CLI 加入自訂工具、鉤子與行為。它們以獨立的 Node.js 行程執行，透過 stdio 的 JSON-RPC 與 CLI 通訊。

## 擴充套件如何運作

```
┌─────────────────────┐          JSON-RPC / stdio           ┌──────────────────────┐
│   Copilot CLI        │ ◄──────────────────────────────────► │  Extension Process   │
│   (parent process)   │    tool calls, events, hooks        │  (forked child)      │
│                      │                                      │                      │
│  • Discovers exts    │                                      │  • Registers tools   │
│  • Forks processes   │                                      │  • Registers hooks   │
│  • Routes tool calls │                                      │  • Listens to events │
│  • Manages lifecycle │                                      │  • Uses SDK APIs     │
└─────────────────────┘                                      └──────────────────────┘
```

1. **Discovery**：CLI 會掃描 `.github/extensions/`（專案）與使用者的 copilot 設定擴充目錄，尋找包含 `extension.mjs` 的子目錄。
2. **Launch**：每個擴充套件會以子行程形式 fork，並透過自動模組解析器提供 `@github/copilot-sdk`。
3. **Connection**：擴充套件呼叫 `joinSession()`，透過 stdio 建立 JSON-RPC 連線並附掛到使用者目前的前景工作階段。
4. **Registration**：在工作階段選項中宣告的工具與鉤子會註冊到 CLI，並可供代理使用。
5. **Lifecycle**：執行 `/clear`（或前景工作階段被取代）時會重新載入擴充套件；CLI 結束時會停止擴充套件（先 SIGTERM，5 秒後 SIGKILL）。

## 檔案結構

```
.github/extensions/
  my-extension/
    extension.mjs      ← Entry point (required, must be .mjs)
```

- 僅支援 `.mjs` 檔案（ES modules）。檔名必須為 `extension.mjs`。
- 每個擴充套件都位於自己的子目錄。
- `@github/copilot-sdk` 會自動解析匯入，不需要安裝。

## SDK

擴充套件透過 `@github/copilot-sdk` 與 CLI 互動：

```js
import { joinSession } from "@github/copilot-sdk/extension";

const session = await joinSession({
    tools: [
        /* ... */
    ],
    hooks: {
        /* ... */
    },
});
```

`session` 物件提供送訊息、寫入時間軸、訂閱事件以及存取 RPC API 等方法。完整型別請參考 SDK 套件中的 `.d.ts` 檔案。

## 延伸閱讀

- `examples.md` — 工具、鉤子、事件與完整擴充套件的實用範例
- `agent-author.md` — 代理以程式化方式撰寫擴充套件的逐步流程
