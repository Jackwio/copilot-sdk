# 自訂技能

技能是可重用的提示模組，用來擴充 Copilot 能力。從目錄載入技能，讓 Copilot 在特定領域或工作流程具備專門能力。

## 概覽

技能是一個具名目錄，內含 `SKILL.md` 檔案—提供 Copilot 指示的 Markdown 文件。載入後，技能內容會被注入工作階段脈絡。

技能讓你能夠：
- 將領域專長封裝為可重用模組
- 在不同專案間共享專門行為
- 組織複雜的代理程式設定
- 依工作階段啟用/停用能力

## 載入技能

建立工作階段時指定包含技能的目錄：

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
const session = await client.createSession({
    model: "gpt-4.1",
    skillDirectories: [
        "./skills/code-review",
        "./skills/documentation",
    ],
    onPermissionRequest: async () => ({ kind: "approved" }),
});

// Copilot now has access to skills in those directories
await session.sendAndWait({ prompt: "Review this code for security issues" });
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
from copilot import CopilotClient
from copilot.types import PermissionRequestResult

async def main():
    client = CopilotClient()
    await client.start()

    session = await client.create_session({
        "model": "gpt-4.1",
        "skill_directories": [
            "./skills/code-review",
            "./skills/documentation",
        ],
        "on_permission_request": lambda req, inv: PermissionRequestResult(kind="approved"),
    })

    # Copilot now has access to skills in those directories
    await session.send_and_wait({"prompt": "Review this code for security issues"})

    await client.stop()
```

</details>

<details>
<summary><strong>Go</strong></summary>

```go
package main

import (
    "context"
    "log"
    copilot "github.com/github/copilot-sdk/go"
)

func main() {
    ctx := context.Background()
    client := copilot.NewClient(nil)
    if err := client.Start(ctx); err != nil {
        log.Fatal(err)
    }
    defer client.Stop()

    session, err := client.CreateSession(ctx, &copilot.SessionConfig{
        Model: "gpt-4.1",
        SkillDirectories: []string{
            "./skills/code-review",
            "./skills/documentation",
        },
        OnPermissionRequest: func(req copilot.PermissionRequest, inv copilot.PermissionInvocation) (copilot.PermissionRequestResult, error) {
            return copilot.PermissionRequestResult{Kind: copilot.PermissionRequestResultKindApproved}, nil
        },
    })
    if err != nil {
        log.Fatal(err)
    }

    // Copilot now has access to skills in those directories
    _, err = session.SendAndWait(ctx, copilot.MessageOptions{
        Prompt: "Review this code for security issues",
    })
    if err != nil {
        log.Fatal(err)
    }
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
    Model = "gpt-4.1",
    SkillDirectories = new List<string>
    {
        "./skills/code-review",
        "./skills/documentation",
    },
    OnPermissionRequest = (req, inv) =>
        Task.FromResult(new PermissionRequestResult { Kind = PermissionRequestResultKind.Approved }),
});

// Copilot now has access to skills in those directories
await session.SendAndWaitAsync(new MessageOptions
{
    Prompt = "Review this code for security issues"
});
```

</details>

## 停用技能

保留其他技能啟用的同時，停用特定技能：

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
const session = await client.createSession({
    skillDirectories: ["./skills"],
    disabledSkills: ["experimental-feature", "deprecated-tool"],
});
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
session = await client.create_session({
    "skill_directories": ["./skills"],
    "disabled_skills": ["experimental-feature", "deprecated-tool"],
})
```

</details>

<details>
<summary><strong>Go</strong></summary>

<!-- docs-validate: hidden -->
```go
package main

import (
	"context"
	copilot "github.com/github/copilot-sdk/go"
)

func main() {
	ctx := context.Background()
	client := copilot.NewClient(nil)

	session, _ := client.CreateSession(ctx, &copilot.SessionConfig{
		SkillDirectories: []string{"./skills"},
		DisabledSkills:   []string{"experimental-feature", "deprecated-tool"},
		OnPermissionRequest: func(req copilot.PermissionRequest, inv copilot.PermissionInvocation) (copilot.PermissionRequestResult, error) {
			return copilot.PermissionRequestResult{Kind: copilot.PermissionRequestResultKindApproved}, nil
		},
	})
	_ = session
}
```
<!-- /docs-validate: hidden -->

```go
session, _ := client.CreateSession(context.Background(), &copilot.SessionConfig{
    SkillDirectories: []string{"./skills"},
    DisabledSkills:   []string{"experimental-feature", "deprecated-tool"},
})
```

</details>

<details>
<summary><strong>.NET</strong></summary>

<!-- docs-validate: hidden -->
```csharp
using GitHub.Copilot.SDK;

public static class SkillsExample
{
    public static async Task Main()
    {
        await using var client = new CopilotClient();

        var session = await client.CreateSessionAsync(new SessionConfig
        {
            SkillDirectories = new List<string> { "./skills" },
            DisabledSkills = new List<string> { "experimental-feature", "deprecated-tool" },
            OnPermissionRequest = (req, inv) =>
                Task.FromResult(new PermissionRequestResult { Kind = PermissionRequestResultKind.Approved }),
        });
    }
}
```
<!-- /docs-validate: hidden -->

```csharp
var session = await client.CreateSessionAsync(new SessionConfig
{
    SkillDirectories = new List<string> { "./skills" },
    DisabledSkills = new List<string> { "experimental-feature", "deprecated-tool" },
});
```

</details>

## 技能目錄結構

每個技能是含 `SKILL.md` 檔案的具名子目錄：

```
skills/
├── code-review/
│   └── SKILL.md
└── documentation/
    └── SKILL.md
```

`skillDirectories` 選項指向父目錄（例如 `./skills`）。CLI 會在第一層子目錄中尋找 `SKILL.md`。

### SKILL.md 格式

`SKILL.md` 是帶有可選 YAML frontmatter 的 Markdown 文件：

```markdown
---
name: code-review
description: Specialized code review capabilities
---

# Code Review Guidelines

When reviewing code, always check for:

1. **Security vulnerabilities** - SQL injection, XSS, etc.
2. **Performance issues** - N+1 queries, memory leaks
3. **Code style** - Consistent formatting, naming conventions
4. **Test coverage** - Are critical paths tested?

Provide specific line-number references and suggested fixes.
```

frontmatter 欄位：
- **`name`** — 技能識別碼（用於 `disabledSkills` 選擇性停用）。若省略，使用目錄名稱。
- **`description`** — 技能簡短描述。

Markdown 內容會在技能載入時被注入工作階段脈絡。

## 設定選項

### SessionConfig 技能欄位

| 語言 | 欄位 | 型別 | 說明 |
|----------|-------|------|-------------|
| Node.js | `skillDirectories` | `string[]` | 載入技能的目錄 |
| Node.js | `disabledSkills` | `string[]` | 停用的技能 |
| Python | `skill_directories` | `list[str]` | 載入技能的目錄 |
| Python | `disabled_skills` | `list[str]` | 停用的技能 |
| Go | `SkillDirectories` | `[]string` | 載入技能的目錄 |
| Go | `DisabledSkills` | `[]string` | 停用的技能 |
| .NET | `SkillDirectories` | `List<string>` | 載入技能的目錄 |
| .NET | `DisabledSkills` | `List<string>` | 停用的技能 |

## 最佳實務

1. **依領域組織** - 將相關技能分組（例如 `skills/security/`、`skills/testing/`）

2. **使用 frontmatter** - 在 YAML frontmatter 中加入 `name` 與 `description` 以便辨識

3. **記錄相依性** - 註明技能需要的工具或 MCP 伺服器

4. **獨立測試技能** - 在合併前先驗證技能可運作

5. **使用相對路徑** - 讓技能在不同環境可攜

## 與其他功能搭配

### 技能 + 自訂代理程式

技能可與自訂代理程式並用：

```typescript
const session = await client.createSession({
    skillDirectories: ["./skills/security"],
    customAgents: [{
        name: "security-auditor",
        description: "Security-focused code reviewer",
        prompt: "Focus on OWASP Top 10 vulnerabilities",
    }],
    onPermissionRequest: async () => ({ kind: "approved" }),
});
```

### 技能 + MCP 伺服器

技能可補強 MCP 伺服器能力：

```typescript
const session = await client.createSession({
    skillDirectories: ["./skills/database"],
    mcpServers: {
        postgres: {
            type: "local",
            command: "npx",
            args: ["-y", "@modelcontextprotocol/server-postgres"],
            tools: ["*"],
        },
    },
    onPermissionRequest: async () => ({ kind: "approved" }),
});
```

## 疑難排解

### 技能未載入

1. **檢查路徑是否存在** - 確認技能目錄路徑正確，且子目錄包含 `SKILL.md`
2. **檢查權限** - 確保 SDK 可讀取目錄
3. **檢查 SKILL.md 格式** - 確認 Markdown 格式正確且 YAML frontmatter 語法有效
4. **啟用除錯記錄** - 設定 `logLevel: "debug"` 以查看技能載入記錄

### 技能衝突

若多個技能提供相互衝突的指示：
- 使用 `disabledSkills` 排除衝突技能
- 重新組織技能目錄以避免重疊

## 另請參考

- [自訂代理程式](../getting-started.md#create-custom-agents) - 定義專門 AI 角色
- [自訂工具](../getting-started.md#step-4-add-a-custom-tool) - 建立你的工具
- [MCP 伺服器](./mcp.md) - 連線外部工具供應商
