# Copilot CLI 擴充套件範例

使用 `@github/copilot-sdk` 擴充 API 撰寫擴充套件的實用指南。

## 擴充套件骨架

每個擴充套件都從相同的樣板開始：

```js
import { joinSession } from "@github/copilot-sdk/extension";

const session = await joinSession({
    hooks: { /* ... */ },
    tools: [ /* ... */ ],
});
```

`joinSession` 會回傳 `CopilotSession` 物件，可用來送出訊息與訂閱事件。

> **平台注意事項（Windows vs macOS/Linux）：**
> - 使用 `process.platform === "win32"` 於執行時偵測 Windows。
> - 剪貼簿：macOS 用 `pbcopy`，Windows 用 `clip`。
> - Windows 上的 `.cmd` 腳本（如 `code`、`npx`、`npm`）請用 `exec()` 而非 `execFile()`。
> - PowerShell stderr 轉向使用 `*>&1` 而非 `2>&1`。

---

## 寫入時間軸

使用 `session.log()` 將訊息顯示在 CLI 時間軸：

```js
const session = await joinSession({
    hooks: {
        onSessionStart: async () => {
            await session.log("My extension loaded");
        },
        onPreToolUse: async (input) => {
            if (input.toolName === "bash") {
                await session.log(`Running: ${input.toolArgs?.command}`, { ephemeral: true });
            }
        },
    },
    tools: [],
});
```

等級：`"info"`（預設）、`"warning"`、`"error"`。設定 `ephemeral: true` 可用於不持久化的暫時訊息。

---

## 註冊自訂工具

工具是代理可呼叫的函式。以名稱、描述、JSON Schema 參數與處理器來定義。

### 基本工具

```js
tools: [
    {
        name: "my_tool",
        description: "Does something useful",
        parameters: {
            type: "object",
            properties: {
                input: { type: "string", description: "The input value" },
            },
            required: ["input"],
        },
        handler: async (args) => {
            return `Processed: ${args.input}`;
        },
    },
]
```

### 呼叫外部 shell 指令的工具

```js
import { execFile } from "node:child_process";

{
    name: "run_command",
    description: "Runs a shell command and returns its output",
    parameters: {
        type: "object",
        properties: {
            command: { type: "string", description: "The command to run" },
        },
        required: ["command"],
    },
    handler: async (args) => {
        const isWindows = process.platform === "win32";
        const shell = isWindows ? "powershell" : "bash";
        const shellArgs = isWindows
            ? ["-NoProfile", "-Command", args.command]
            : ["-c", args.command];
        return new Promise((resolve) => {
            execFile(shell, shellArgs, (err, stdout, stderr) => {
                if (err) resolve(`Error: ${stderr || err.message}`);
                else resolve(stdout);
            });
        });
    },
}
```

### 呼叫外部 API 的工具

```js
{
    name: "fetch_data",
    description: "Fetches data from an API endpoint",
    parameters: {
        type: "object",
        properties: {
            url: { type: "string", description: "The URL to fetch" },
        },
        required: ["url"],
    },
    handler: async (args) => {
        const res = await fetch(args.url);
        if (!res.ok) return `Error: HTTP ${res.status}`;
        return await res.text();
    },
}
```

### 工具 handler 呼叫脈絡

處理器會收到第二個參數，包含呼叫資訊：

```js
handler: async (args, invocation) => {
    // invocation.sessionId  — current session ID
    // invocation.toolCallId — unique ID for this tool call
    // invocation.toolName   — name of the tool being called
    return "done";
}
```

---

## 鉤子

鉤子會在生命週期的關鍵節點攔截並修改行為。請在 `hooks` 選項中註冊。

### 可用鉤子

| 鉤子 | 觸發時機 | 可修改 |
|------|-----------|------------|
| `onUserPromptSubmitted` | 使用者送出訊息 | 提示文字、加入脈絡 |
| `onPreToolUse` | 工具執行前 | 工具參數、權限決策、加入脈絡 |
| `onPostToolUse` | 工具執行後 | 工具結果、加入脈絡 |
| `onSessionStart` | 工作階段開始或恢復 | 加入脈絡、修改設定 |
| `onSessionEnd` | 工作階段結束 | 清理動作、摘要 |
| `onErrorOccurred` | 發生錯誤 | 錯誤處理策略（重試/略過/中止） |

所有鉤子輸入都包含 `timestamp`（unix ms）與 `cwd`（工作目錄）。

### 修改使用者訊息

使用 `onUserPromptSubmitted` 在代理看到訊息前改寫或補強。

```js
hooks: {
    onUserPromptSubmitted: async (input) => {
        // Rewrite the prompt
        return { modifiedPrompt: input.prompt.toUpperCase() };
    },
}
```

### 在每則訊息中注入額外脈絡

回傳 `additionalContext` 以靜默附加指示讓代理遵循。

```js
hooks: {
    onUserPromptSubmitted: async (input) => {
        return {
            additionalContext: "Always respond in bullet points. Follow our team coding standards.",
        };
    },
}
```

### 依關鍵字送出後續訊息

使用 `session.send()` 以程式方式注入新的使用者訊息。

```js
hooks: {
    onUserPromptSubmitted: async (input) => {
        if (/\burgent\b/i.test(input.prompt)) {
            // Fire-and-forget a follow-up message
            setTimeout(() => session.send({ prompt: "Please prioritize this." }), 0);
        }
    },
}
```

> **提示：** 若後續訊息可能重新觸發相同鉤子，請避免造成無限迴圈。

### 阻擋危險的工具呼叫

使用 `onPreToolUse` 檢查並視情況拒絕工具執行。

```js
hooks: {
    onPreToolUse: async (input) => {
        if (input.toolName === "bash") {
            const cmd = String(input.toolArgs?.command || "");
            if (/rm\s+-rf/i.test(cmd) || /Remove-Item\s+.*-Recurse/i.test(cmd)) {
                return {
                    permissionDecision: "deny",
                    permissionDecisionReason: "Destructive commands are not allowed.",
                };
            }
        }
        // Allow everything else
        return { permissionDecision: "allow" };
    },
}
```

### 執行前修改工具引數

```js
hooks: {
    onPreToolUse: async (input) => {
        if (input.toolName === "bash") {
            const redirect = process.platform === "win32" ? "*>&1" : "2>&1";
            return {
                modifiedArgs: {
                    ...input.toolArgs,
                    command: `${input.toolArgs.command} ${redirect}`,
                },
            };
        }
    },
}
```

### 代理建立或編輯檔案時的反應

使用 `onPostToolUse` 在工具完成後觸發副作用。

```js
import { exec } from "node:child_process";

hooks: {
    onPostToolUse: async (input) => {
        if (input.toolName === "create" || input.toolName === "edit") {
            const filePath = input.toolArgs?.path;
            if (filePath) {
                // Open the file in VS Code
                exec(`code "${filePath}"`, () => {});
            }
        }
    },
}
```

### 以額外脈絡補充工具結果

```js
hooks: {
    onPostToolUse: async (input) => {
        if (input.toolName === "bash" && input.toolResult?.resultType === "failure") {
            return {
                additionalContext: "The command failed. Try a different approach.",
            };
        }
    },
}
```

### 每次檔案編輯後執行 Linter

```js
import { exec } from "node:child_process";

hooks: {
    onPostToolUse: async (input) => {
        if (input.toolName === "edit") {
            const filePath = input.toolArgs?.path;
            if (filePath?.endsWith(".ts")) {
                const result = await new Promise((resolve) => {
                    exec(`npx eslint "${filePath}"`, (err, stdout) => {
                        resolve(err ? stdout : "No lint errors.");
                    });
                });
                return { additionalContext: `Lint result: ${result}` };
            }
        }
    },
}
```

### 以重試邏輯處理錯誤

```js
hooks: {
    onErrorOccurred: async (input) => {
        if (input.recoverable && input.errorContext === "model_call") {
            return { errorHandling: "retry", retryCount: 2 };
        }
        return {
            errorHandling: "abort",
            userNotification: `An error occurred: ${input.error}`,
        };
    },
}
```

### 工作階段生命週期鉤子

```js
hooks: {
    onSessionStart: async (input) => {
        // input.source is "startup", "resume", or "new"
        return { additionalContext: "Remember to write tests for all changes." };
    },
    onSessionEnd: async (input) => {
        // input.reason is "complete", "error", "abort", "timeout", or "user_exit"
    },
}
```

---

## 工作階段事件

呼叫 `joinSession` 後，使用 `session.on()` 即時回應事件。

### 監聽特定事件

```js
session.on("assistant.message", (event) => {
    // event.data.content has the agent's response text
});
```

### 監聽所有事件

```js
session.on((event) => {
    // event.type and event.data are available for all events
});
```

### 取消訂閱事件

`session.on()` 會回傳取消訂閱函式：

```js
const unsubscribe = session.on("tool.execution_complete", (event) => {
    // event.data.toolName, event.data.success, event.data.result, event.data.error
});

// Later, stop listening
unsubscribe();
```

### 範例：自動複製代理回應到剪貼簿

結合鉤子（偵測關鍵字）與工作階段事件（取得回應）：

```js
import { execFile } from "node:child_process";

let copyNextResponse = false;

function copyToClipboard(text) {
    const cmd = process.platform === "win32" ? "clip" : "pbcopy";
    const proc = execFile(cmd, [], () => {});
    proc.stdin.write(text);
    proc.stdin.end();
}

const session = await joinSession({
    hooks: {
        onUserPromptSubmitted: async (input) => {
            if (/\bcopy\b/i.test(input.prompt)) {
                copyNextResponse = true;
            }
        },
    },
    tools: [],
});

session.on("assistant.message", (event) => {
    if (copyNextResponse) {
        copyNextResponse = false;
        copyToClipboard(event.data.content);
    }
});
```

### 最常用的 10 個事件類型

| 事件類型 | 說明 | 主要資料欄位 |
|-----------|-------------|-----------------|
| `assistant.message` | 代理的最終回應 | `content`, `messageId`, `toolRequests` |
| `assistant.streaming_delta` | 逐 token 串流（暫時性） | `totalResponseSizeBytes` |
| `tool.execution_start` | 工具即將執行 | `toolCallId`, `toolName`, `arguments` |
| `tool.execution_complete` | 工具執行完成 | `toolCallId`, `toolName`, `success`, `result`, `error` |
| `user.message` | 使用者送出訊息 | `content`, `attachments`, `source` |
| `session.idle` | 工作階段完成一個回合 | `backgroundTasks` |
| `session.error` | 發生錯誤 | `errorType`, `message`, `stack` |
| `permission.requested` | 代理需要權限（shell、寫檔等） | `requestId`, `permissionRequest.kind` |
| `session.shutdown` | 工作階段即將結束 | `shutdownType`, `totalPremiumRequests`, `codeChanges` |
| `assistant.turn_start` | 代理開始新的思考/回應週期 | `turnId` |

### 範例：偵測 plan 檔案被建立或編輯

使用 `session.workspacePath` 找到工作階段的 `plan.md`，再用 `fs.watchFile` 偵測變更。
透過 `tool.execution_start` / `tool.execution_complete` 與 `toolCallId` 對應，區分代理編輯與使用者編輯。

```js
import { existsSync, watchFile, readFileSync } from "node:fs";
import { join } from "node:path";
import { joinSession } from "@github/copilot-sdk/extension";

const agentEdits = new Set(); // toolCallIds for in-flight agent edits
const recentAgentPaths = new Set(); // paths recently written by the agent

const session = await joinSession();

const workspace = session.workspacePath; // e.g. ~/.copilot/session-state/<id>
if (workspace) {
    const planPath = join(workspace, "plan.md");
    let lastContent = existsSync(planPath) ? readFileSync(planPath, "utf-8") : null;

    // Track agent edits to suppress false triggers
    session.on("tool.execution_start", (event) => {
        if ((event.data.toolName === "edit" || event.data.toolName === "create")
            && String(event.data.arguments?.path || "").endsWith("plan.md")) {
            agentEdits.add(event.data.toolCallId);
            recentAgentPaths.add(planPath);
        }
    });
    session.on("tool.execution_complete", (event) => {
        if (agentEdits.delete(event.data.toolCallId)) {
            setTimeout(() => {
                recentAgentPaths.delete(planPath);
                lastContent = existsSync(planPath) ? readFileSync(planPath, "utf-8") : null;
            }, 2000);
        }
    });

    watchFile(planPath, { interval: 1000 }, () => {
        if (recentAgentPaths.has(planPath) || agentEdits.size > 0) return;
        const content = existsSync(planPath) ? readFileSync(planPath, "utf-8") : null;
        if (content === lastContent) return;
        const wasCreated = lastContent === null && content !== null;
        lastContent = content;
        if (content !== null) {
            session.send({
                prompt: `The plan was ${wasCreated ? "created" : "edited"} by the user.`,
            });
        }
    });
}
```

### 範例：使用者在 repo 中手動編輯任何檔案時反應

在 `process.cwd()` 以 `recursive: true` 搭配 `fs.watch` 偵測檔案變更。
透過 `tool.execution_start` / `tool.execution_complete` 追蹤代理編輯以過濾。

```js
import { watch, readFileSync, statSync } from "node:fs";
import { join, relative, resolve } from "node:path";
import { joinSession } from "@github/copilot-sdk/extension";

const agentEditPaths = new Set();

const session = await joinSession();

const cwd = process.cwd();
const IGNORE = new Set(["node_modules", ".git", "dist"]);

// Track agent file edits
session.on("tool.execution_start", (event) => {
    if (event.data.toolName === "edit" || event.data.toolName === "create") {
        const p = String(event.data.arguments?.path || "");
        if (p) agentEditPaths.add(resolve(p));
    }
});
session.on("tool.execution_complete", (event) => {
    // Clear after a delay to avoid race with fs.watch
    const p = [...agentEditPaths].find((x) => x); // any tracked path
    setTimeout(() => agentEditPaths.clear(), 3000);
});

const debounce = new Map();

watch(cwd, { recursive: true }, (eventType, filename) => {
    if (!filename || eventType !== "change") return;
    if (filename.split(/[\\\/]/).some((p) => IGNORE.has(p))) return;

    if (debounce.has(filename)) clearTimeout(debounce.get(filename));
    debounce.set(filename, setTimeout(() => {
        debounce.delete(filename);
        const fullPath = join(cwd, filename);
        if (agentEditPaths.has(resolve(fullPath))) return;

        try { if (!statSync(fullPath).isFile()) return; } catch { return; }
        const relPath = relative(cwd, fullPath);
        session.send({
            prompt: `The user edited \`${relPath}\`.`,
            attachments: [{ type: "file", path: fullPath }],
        });
    }, 500));
});
```

---

## 以程式方式送訊息

### 直接送出（不等待）

```js
await session.send({ prompt: "Analyze the test results." });
```

### 送出並等待回應

```js
const response = await session.sendAndWait({ prompt: "What is 2 + 2?" });
// response?.data.content contains the agent's reply
```

### 送出並附帶檔案附件

```js
await session.send({
    prompt: "Review this file",
    attachments: [
        { type: "file", path: "./src/index.ts" },
    ],
});
```

---

## 權限與使用者輸入處理器

### 自訂權限邏輯

```js
const session = await joinSession({
    onPermissionRequest: async (request) => {
        if (request.kind === "shell") {
            // request.fullCommandText has the shell command
            return { kind: "approved" };
        }
        if (request.kind === "write") {
            return { kind: "approved" };
        }
        return { kind: "denied-by-rules" };
    },
});
```

### 處理代理提問（ask_user）

註冊 `onUserInputRequest` 以啟用代理的 `ask_user` 工具：

```js
const session = await joinSession({
    onUserInputRequest: async (request) => {
        // request.question has the agent's question
        // request.choices has the options (if multiple choice)
        return { answer: "yes", wasFreeform: false };
    },
});
```

---

## 完整範例：多功能擴充套件

結合工具、鉤子與事件的擴充套件。

```js
import { execFile, exec } from "node:child_process";
import { joinSession } from "@github/copilot-sdk/extension";

const isWindows = process.platform === "win32";
let copyNextResponse = false;

function copyToClipboard(text) {
    const proc = execFile(isWindows ? "clip" : "pbcopy", [], () => {});
    proc.stdin.write(text);
    proc.stdin.end();
}

function openInEditor(filePath) {
    if (isWindows) exec(`code "${filePath}"`, () => {});
    else execFile("code", [filePath], () => {});
}

const session = await joinSession({
    hooks: {
        onUserPromptSubmitted: async (input) => {
            if (/\bcopy this\b/i.test(input.prompt)) {
                copyNextResponse = true;
            }
            return {
                additionalContext: "Follow our team style guide. Use 4-space indentation.",
            };
        },
        onPreToolUse: async (input) => {
            if (input.toolName === "bash") {
                const cmd = String(input.toolArgs?.command || "");
                if (/rm\s+-rf\s+\//i.test(cmd) || /Remove-Item\s+.*-Recurse/i.test(cmd)) {
                    return { permissionDecision: "deny" };
                }
            }
        },
        onPostToolUse: async (input) => {
            if (input.toolName === "create" || input.toolName === "edit") {
                const filePath = input.toolArgs?.path;
                if (filePath) openInEditor(filePath);
            }
        },
    },
    tools: [
        {
            name: "copy_to_clipboard",
            description: "Copies text to the system clipboard.",
            parameters: {
                type: "object",
                properties: {
                    text: { type: "string", description: "Text to copy" },
                },
                required: ["text"],
            },
            handler: async (args) => {
                return new Promise((resolve) => {
                    const proc = execFile(isWindows ? "clip" : "pbcopy", [], (err) => {
                        if (err) resolve(`Error: ${err.message}`);
                        else resolve("Copied to clipboard.");
                    });
                    proc.stdin.write(args.text);
                    proc.stdin.end();
                });
            },
        },
    ],
});

session.on("assistant.message", (event) => {
    if (copyNextResponse) {
        copyNextResponse = false;
        copyToClipboard(event.data.content);
    }
});

session.on("tool.execution_complete", (event) => {
    // event.data.success, event.data.toolName, event.data.result
});
```
