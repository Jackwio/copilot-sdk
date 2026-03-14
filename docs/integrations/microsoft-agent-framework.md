# Microsoft Agent Framework 整合

在 [Microsoft Agent Framework](https://devblogs.microsoft.com/semantic-kernel/build-ai-agents-with-github-copilot-sdk-and-microsoft-agent-framework/)（MAF）中將 Copilot SDK 作為代理供應者，與 Azure OpenAI、Anthropic 等其他供應者一起編排多代理工作流程。

## 概覽

Microsoft Agent Framework 是 Semantic Kernel 與 AutoGen 的統一繼任者，提供建置、編排與部署 AI 代理的標準介面。專用整合套件讓你把 Copilot SDK 用戶端包裝成一級 MAF 代理，可與框架內任何其他代理供應者互換使用。

| 概念 | 說明 |
|---------|-------------|
| **Microsoft Agent Framework** | .NET 與 Python 的單代理/多代理編排開源框架 |
| **Agent provider** | 提供代理能力的後端（Copilot、Azure OpenAI、Anthropic 等） |
| **Orchestrator** | 協調代理在序列、並行或交接流程中的 MAF 元件 |
| **A2A protocol** | 框架支援的代理對代理通訊標準 |

> **注意：** MAF 整合套件提供 **.NET** 與 **Python** 版本。TypeScript 與 Go 請直接使用 Copilot SDK — 標準 SDK API 已提供工具呼叫、串流與自訂代理。

## 先決條件

開始前請確認具備：

- 已可運作的 [Copilot SDK 設定](../getting-started.md)（你偏好的語言）
- GitHub Copilot 訂閱（個人、商務或企業）
- 已安裝 Copilot CLI，或可透過 SDK 的內嵌 CLI 使用

## 安裝

安裝 Copilot SDK 與對應語言的 MAF 整合套件：

<details open>
<summary><strong>.NET</strong></summary>

```shell
dotnet add package GitHub.Copilot.SDK
dotnet add package Microsoft.Agents.AI.GitHub.Copilot --prerelease
```

</details>

<details>
<summary><strong>Python</strong></summary>

```shell
pip install copilot-sdk agent-framework-github-copilot
```

</details>

## 基本用法

使用單一方法呼叫即可將 Copilot SDK 用戶端包裝為 MAF 代理。產生的代理符合框架標準介面，可在任何需要 MAF 代理的地方使用。

<details open>
<summary><strong>.NET</strong></summary>

<!-- docs-validate: skip -->
```csharp
using GitHub.Copilot.SDK;
using Microsoft.Agents.AI;

await using var copilotClient = new CopilotClient();
await copilotClient.StartAsync();

// Wrap as a MAF agent
AIAgent agent = copilotClient.AsAIAgent();

// Use the standard MAF interface
string response = await agent.RunAsync("Explain how dependency injection works in ASP.NET Core");
Console.WriteLine(response);
```

</details>

<details>
<summary><strong>Python</strong></summary>

<!-- docs-validate: skip -->
```python
from agent_framework.github import GitHubCopilotAgent

async def main():
    agent = GitHubCopilotAgent(
        default_options={
            "instructions": "You are a helpful coding assistant.",
        }
    )

    async with agent:
        result = await agent.run("Explain how dependency injection works in FastAPI")
        print(result)
```

</details>

## 加入自訂工具

使用自訂函式工具擴充 Copilot 代理。透過標準 Copilot SDK 定義的工具，會在代理於 MAF 內執行時自動可用。

<details open>
<summary><strong>.NET</strong></summary>

<!-- docs-validate: skip -->
```csharp
using GitHub.Copilot.SDK;
using Microsoft.Extensions.AI;
using Microsoft.Agents.AI;

// Define a custom tool
AIFunction weatherTool = AIFunctionFactory.Create(
    (string location) => $"The weather in {location} is sunny with a high of 25°C.",
    "GetWeather",
    "Get the current weather for a given location."
);

await using var copilotClient = new CopilotClient();
await copilotClient.StartAsync();

// Create agent with tools
AIAgent agent = copilotClient.AsAIAgent(new AIAgentOptions
{
    Tools = new[] { weatherTool },
});

string response = await agent.RunAsync("What's the weather like in Seattle?");
Console.WriteLine(response);
```

</details>

<details>
<summary><strong>Python</strong></summary>

<!-- docs-validate: skip -->
```python
from agent_framework.github import GitHubCopilotAgent

def get_weather(location: str) -> str:
    """Get the current weather for a given location."""
    return f"The weather in {location} is sunny with a high of 25°C."

async def main():
    agent = GitHubCopilotAgent(
        default_options={
            "instructions": "You are a helpful assistant with access to weather data.",
        },
        tools=[get_weather],
    )

    async with agent:
        result = await agent.run("What's the weather like in Seattle?")
        print(result)
```

</details>

你也可以將 Copilot SDK 的原生工具定義與 MAF 工具並用：

<details open>
<summary><strong>Node.js / TypeScript (standalone SDK)</strong></summary>

```typescript
import { CopilotClient, DefineTool } from "@github/copilot-sdk";

const getWeather = DefineTool({
    name: "GetWeather",
    description: "Get the current weather for a given location.",
    parameters: { location: { type: "string", description: "City name" } },
    execute: async ({ location }) => `The weather in ${location} is sunny, 25°C.`,
});

const client = new CopilotClient();
const session = await client.createSession({
    model: "gpt-4.1",
    tools: [getWeather],
    onPermissionRequest: async () => ({ kind: "approved" }),
});

await session.sendAndWait({ prompt: "What's the weather like in Seattle?" });
```

</details>

## 多代理工作流程

MAF 整合的主要價值是讓 Copilot 能與其他代理供應者一起編排工作流程。使用框架內建的編排器建立管線，讓不同代理負責不同步驟。

### 序列式工作流程

依序執行代理，把上一個的輸出傳給下一個：

<details open>
<summary><strong>.NET</strong></summary>

<!-- docs-validate: skip -->
```csharp
using GitHub.Copilot.SDK;
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Orchestration;

await using var copilotClient = new CopilotClient();
await copilotClient.StartAsync();

// Copilot agent for code review
AIAgent reviewer = copilotClient.AsAIAgent(new AIAgentOptions
{
    Instructions = "You review code for bugs, security issues, and best practices. Be thorough.",
});

// Azure OpenAI agent for generating documentation
AIAgent documentor = AIAgent.FromOpenAI(new OpenAIAgentOptions
{
    Model = "gpt-4.1",
    Instructions = "You write clear, concise documentation for code changes.",
});

// Compose in a sequential pipeline
var pipeline = new SequentialOrchestrator(new[] { reviewer, documentor });

string result = await pipeline.RunAsync(
    "Review and document this pull request: added retry logic to the HTTP client"
);
Console.WriteLine(result);
```

</details>

<details>
<summary><strong>Python</strong></summary>

<!-- docs-validate: skip -->
```python
from agent_framework.github import GitHubCopilotAgent
from agent_framework.openai import OpenAIAgent
from agent_framework.orchestration import SequentialOrchestrator

async def main():
    # Copilot agent for code review
    reviewer = GitHubCopilotAgent(
        default_options={
            "instructions": "You review code for bugs, security issues, and best practices.",
        }
    )

    # OpenAI agent for documentation
    documentor = OpenAIAgent(
        model="gpt-4.1",
        instructions="You write clear, concise documentation for code changes.",
    )

    # Compose in a sequential pipeline
    pipeline = SequentialOrchestrator(agents=[reviewer, documentor])

    async with pipeline:
        result = await pipeline.run(
            "Review and document this PR: added retry logic to the HTTP client"
        )
        print(result)
```

</details>

### 並行工作流程

平行執行多個代理並彙整結果：

<details open>
<summary><strong>.NET</strong></summary>

<!-- docs-validate: skip -->
```csharp
using GitHub.Copilot.SDK;
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Orchestration;

await using var copilotClient = new CopilotClient();
await copilotClient.StartAsync();

AIAgent securityReviewer = copilotClient.AsAIAgent(new AIAgentOptions
{
    Instructions = "Focus exclusively on security vulnerabilities and risks.",
});

AIAgent performanceReviewer = copilotClient.AsAIAgent(new AIAgentOptions
{
    Instructions = "Focus exclusively on performance bottlenecks and optimization opportunities.",
});

// Run both reviews concurrently
var concurrent = new ConcurrentOrchestrator(new[] { securityReviewer, performanceReviewer });

string combinedResult = await concurrent.RunAsync(
    "Analyze this database query module for issues"
);
Console.WriteLine(combinedResult);
```

</details>

## 串流回應

在建置互動式應用程式時，可串流代理回應以即時顯示輸出。MAF 整合會保留 Copilot SDK 的串流能力。

<details open>
<summary><strong>.NET</strong></summary>

<!-- docs-validate: skip -->
```csharp
using GitHub.Copilot.SDK;
using Microsoft.Agents.AI;

await using var copilotClient = new CopilotClient();
await copilotClient.StartAsync();

AIAgent agent = copilotClient.AsAIAgent(new AIAgentOptions
{
    Streaming = true,
});

await foreach (var chunk in agent.RunStreamingAsync("Write a quicksort implementation in C#"))
{
    Console.Write(chunk);
}
Console.WriteLine();
```

</details>

<details>
<summary><strong>Python</strong></summary>

<!-- docs-validate: skip -->
```python
from agent_framework.github import GitHubCopilotAgent

async def main():
    agent = GitHubCopilotAgent(
        default_options={"streaming": True}
    )

    async with agent:
        async for chunk in agent.run_streaming("Write a quicksort in Python"):
            print(chunk, end="", flush=True)
        print()
```

</details>

你也可以不透過 MAF、直接用 Copilot SDK 進行串流：

<details open>
<summary><strong>Node.js / TypeScript (standalone SDK)</strong></summary>

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
const session = await client.createSession({
    model: "gpt-4.1",
    streaming: true,
    onPermissionRequest: async () => ({ kind: "approved" }),
});

session.on("assistant.message_delta", (event) => {
    process.stdout.write(event.data.delta ?? "");
});

await session.sendAndWait({ prompt: "Write a quicksort implementation in TypeScript" });
```

</details>

## 設定參考

### MAF 代理選項

| 屬性 | 型別 | 說明 |
|----------|------|-------------|
| `Instructions` / `instructions` | `string` | 代理的系統提示 |
| `Tools` / `tools` | `AIFunction[]` / `list` | 代理可用的自訂函式工具 |
| `Streaming` / `streaming` | `bool` | 啟用串流回應 |
| `Model` / `model` | `string` | 覆寫預設模型 |

### Copilot SDK 選項（透傳）

建立底層 Copilot 用戶端時，所有標準 [SessionConfig](../getting-started.md) 選項仍可用。MAF 包裝層會在底層委派給 SDK：

| SDK 功能 | MAF 支援 |
|-------------|-------------|
| 自訂工具（`DefineTool` / `AIFunctionFactory`） | ✅ 與 MAF 工具合併 |
| MCP 伺服器 | ✅ 於 SDK 用戶端設定 |
| 自訂代理 / 子代理 | ✅ 可在 Copilot 代理中使用 |
| 無限工作階段 | ✅ 於 SDK 用戶端設定 |
| 模型選擇 | ✅ 每個代理或每次呼叫可覆寫 |
| 串流 | ✅ 完整 delta 事件支援 |

## 最佳實務

### 選擇合適的整合層級

當你需要在編排流程中將 Copilot 與其他供應者組合時，使用 MAF 包裝層。若你的應用程式只使用 Copilot，獨立 SDK 更簡單且控制力更完整：

```typescript
// Standalone SDK — full control, simpler setup
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
const session = await client.createSession({
    model: "gpt-4.1",
    onPermissionRequest: async () => ({ kind: "approved" }),
});
const response = await session.sendAndWait({ prompt: "Explain this code" });
```

### 讓代理保持聚焦

建立多代理工作流程時，為每個代理指定清楚的角色與指示，避免職責重疊：

```typescript
// ❌ Too vague — overlapping roles
const agents = [
    { instructions: "Help with code" },
    { instructions: "Assist with programming" },
];

// ✅ Focused — clear separation of concerns
const agents = [
    { instructions: "Review code for security vulnerabilities. Flag SQL injection, XSS, and auth issues." },
    { instructions: "Optimize code performance. Focus on algorithmic complexity and memory usage." },
];
```

### 在編排層處理錯誤

為代理呼叫加上錯誤處理，尤其是多代理工作流程中，一個代理失敗不應阻斷整個管線：

<!-- docs-validate: skip -->
```csharp
try
{
    string result = await pipeline.RunAsync("Analyze this module");
    Console.WriteLine(result);
}
catch (AgentException ex)
{
    Console.Error.WriteLine($"Agent {ex.AgentName} failed: {ex.Message}");
    // Fall back to single-agent mode or retry
}
```

## 另請參考

- [入門指南](../getting-started.md) — Copilot SDK 初始設定
- [自訂代理](../features/custom-agents.md) — 在 SDK 內定義專門化子代理
- [自訂技能](../features/skills.md) — 可重用提示模組
- [Microsoft Agent Framework 文件](https://learn.microsoft.com/en-us/agent-framework/agents/providers/github-copilot) — Copilot 供應者官方 MAF 文件
- [部落格：使用 GitHub Copilot SDK 與 Microsoft Agent Framework 建立 AI 代理](https://devblogs.microsoft.com/semantic-kernel/build-ai-agents-with-github-copilot-sdk-and-microsoft-agent-framework/)
