# 影像輸入

將影像作為檔案附件送入 Copilot 工作階段。執行環境會從磁碟讀取檔案、在內部轉成 base64，並以影像內容區塊送到 LLM—不需要手動編碼。

## 概覽

```mermaid
sequenceDiagram
    participant App as Your App
    participant SDK as SDK Session
    participant RT as Copilot Runtime
    participant LLM as Vision Model

    App->>SDK: send({ prompt, attachments: [{ type: "file", path }] })
    SDK->>RT: JSON-RPC with file attachment
    RT->>RT: Read file from disk
    RT->>RT: Detect image, convert to base64
    RT->>RT: Resize if needed (model-specific limits)
    RT->>LLM: image_url content block (base64)
    LLM-->>RT: Response referencing the image
    RT-->>SDK: assistant.message events
    SDK-->>App: event stream
```

| 概念 | 說明 |
|---------|-------------|
| **檔案附件** | `type: "file"` 且 `path` 為磁碟上影像的絕對路徑 |
| **自動編碼** | 執行環境讀取影像、轉為 base64，並以 `image_url` 區塊送出 |
| **自動縮放** | 超出模型限制時會自動縮放或降低品質 |
| **視覺能力** | 模型需具備 `capabilities.supports.vision = true` 才能處理影像 |

## 快速開始

使用檔案附件類型將影像附加到任意訊息。路徑必須是磁碟上的絕對路徑。

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
await client.start();

const session = await client.createSession({
    model: "gpt-4.1",
    onPermissionRequest: async () => ({ kind: "approved" }),
});

await session.send({
    prompt: "Describe what you see in this image",
    attachments: [
        {
            type: "file",
            path: "/absolute/path/to/screenshot.png",
        },
    ],
});
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
from copilot import CopilotClient
from copilot.types import PermissionRequestResult

client = CopilotClient()
await client.start()

session = await client.create_session({
    "model": "gpt-4.1",
    "on_permission_request": lambda req, inv: PermissionRequestResult(kind="approved"),
})

await session.send({
    "prompt": "Describe what you see in this image",
    "attachments": [
        {
            "type": "file",
            "path": "/absolute/path/to/screenshot.png",
        },
    ],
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
	client.Start(ctx)

	session, _ := client.CreateSession(ctx, &copilot.SessionConfig{
		Model: "gpt-4.1",
		OnPermissionRequest: func(req copilot.PermissionRequest, inv copilot.PermissionInvocation) (copilot.PermissionRequestResult, error) {
			return copilot.PermissionRequestResult{Kind: copilot.PermissionRequestResultKindApproved}, nil
		},
	})

	path := "/absolute/path/to/screenshot.png"
	session.Send(ctx, copilot.MessageOptions{
		Prompt: "Describe what you see in this image",
		Attachments: []copilot.Attachment{
			{
				Type: copilot.File,
				Path: &path,
			},
		},
	})
}
```
<!-- /docs-validate: hidden -->

```go
ctx := context.Background()
client := copilot.NewClient(nil)
client.Start(ctx)

session, _ := client.CreateSession(ctx, &copilot.SessionConfig{
    Model: "gpt-4.1",
    OnPermissionRequest: func(req copilot.PermissionRequest, inv copilot.PermissionInvocation) (copilot.PermissionRequestResult, error) {
        return copilot.PermissionRequestResult{Kind: copilot.PermissionRequestResultKindApproved}, nil
    },
})

path := "/absolute/path/to/screenshot.png"
session.Send(ctx, copilot.MessageOptions{
    Prompt: "Describe what you see in this image",
    Attachments: []copilot.Attachment{
        {
            Type: copilot.File,
            Path: &path,
        },
    },
})
```

</details>

<details>
<summary><strong>.NET</strong></summary>

<!-- docs-validate: hidden -->
```csharp
using GitHub.Copilot.SDK;

public static class ImageInputExample
{
    public static async Task Main()
    {
        await using var client = new CopilotClient();
        await using var session = await client.CreateSessionAsync(new SessionConfig
        {
            Model = "gpt-4.1",
            OnPermissionRequest = (req, inv) =>
                Task.FromResult(new PermissionRequestResult { Kind = PermissionRequestResultKind.Approved }),
        });

        await session.SendAsync(new MessageOptions
        {
            Prompt = "Describe what you see in this image",
            Attachments = new List<UserMessageDataAttachmentsItem>
            {
                new UserMessageDataAttachmentsItemFile
                {
                    Path = "/absolute/path/to/screenshot.png",
                    DisplayName = "screenshot.png",
                },
            },
        });
    }
}
```
<!-- /docs-validate: hidden -->

```csharp
using GitHub.Copilot.SDK;

await using var client = new CopilotClient();
await using var session = await client.CreateSessionAsync(new SessionConfig
{
    Model = "gpt-4.1",
    OnPermissionRequest = (req, inv) =>
        Task.FromResult(new PermissionRequestResult { Kind = PermissionRequestResultKind.Approved }),
});

await session.SendAsync(new MessageOptions
{
    Prompt = "Describe what you see in this image",
    Attachments = new List<UserMessageDataAttachmentsItem>
    {
        new UserMessageDataAttachmentsItemFile
        {
            Path = "/absolute/path/to/screenshot.png",
            DisplayName = "screenshot.png",
        },
    },
});
```

</details>

## 支援格式

支援 JPG、PNG、GIF 等常見影像格式。執行環境會從磁碟讀取影像並視需要轉換，再送到 LLM。為取得最佳效果，建議使用 PNG 或 JPEG，這是最廣泛支援的格式。

模型的 `capabilities.limits.vision.supported_media_types` 欄位列出其接受的完整 MIME 類型。

## 自動處理

執行環境會自動處理影像以符合模型限制，不需手動縮放。

- 超出尺寸或大小限制的影像會自動縮放（保留長寬比）或降低品質。
- 若處理後仍無法符合限制，影像會被略過，不會送至 LLM。
- 模型的 `capabilities.limits.vision.max_prompt_image_size` 欄位表示最大影像大小（位元組）。

你可以在執行時透過模型能力物件檢查這些限制。為最佳體驗，請使用大小適中的 PNG 或 JPEG。

## 視覺模型能力

並非所有模型都支援視覺。送出影像前請先檢查模型能力。

### 能力欄位

| 欄位 | 型別 | 說明 |
|-------|------|-------------|
| `capabilities.supports.vision` | `boolean` | 模型是否可處理影像輸入 |
| `capabilities.limits.vision.supported_media_types` | `string[]` | 模型接受的 MIME 類型（例如 `{"image/png", "image/jpeg"}`） |
| `capabilities.limits.vision.max_prompt_images` | `number` | 每個提示可包含的最大影像數 |
| `capabilities.limits.vision.max_prompt_image_size` | `number` | 最大影像大小（位元組） |

### 視覺限制型別

<!-- docs-validate: hidden -->
```typescript
interface VisionCapabilities {
    vision?: {
        supported_media_types: string[];
        max_prompt_images: number;
        max_prompt_image_size: number; // bytes
    };
}
```
<!-- /docs-validate: hidden -->
```typescript
vision?: {
    supported_media_types: string[];
    max_prompt_images: number;
    max_prompt_image_size: number; // bytes
};
```

## 接收影像結果

當工具回傳影像（例如截圖或產生的圖表）時，結果會包含 `"image"` 內容區塊，內含 base64 編碼資料。

| 欄位 | 型別 | 說明 |
|-------|------|-------------|
| `type` | `"image"` | 內容區塊類型識別子 |
| `data` | `string` | Base64 編碼的影像資料 |
| `mimeType` | `string` | MIME 類型（例如 `"image/png"`） |

這些影像區塊會出現在 `tool.execution_complete` 事件結果中。完整事件生命週期請見 [串流事件](./streaming-events.md)。

## 小技巧與限制

| 建議 | 說明 |
|-----|---------|
| **直接使用 PNG 或 JPEG** | 避免轉換開銷—這些格式會原樣送到 LLM |
| **影像大小適中** | 太大可能會被降品質，造成重要細節流失 |
| **使用絕對路徑** | 執行環境從磁碟讀取檔案；相對路徑可能無法正確解析 |
| **先確認視覺支援** | 把影像送到不支援視覺的模型會浪費權杖在路徑上，卻無法理解影像 |
| **支援多張影像** | 可在同一則訊息中附加多個檔案，數量上限為模型 `max_prompt_images` |
| **程式碼內不需 base64** | 你只需提供檔案路徑—執行環境會處理編碼、縮放與格式轉換 |
| **不支援 SVG** | SVG 為文字型格式，不會被納入影像處理 |

## 另請參考

- [串流事件](./streaming-events.md) — 包含工具結果內容區塊的事件生命週期
- [導向與佇列](./steering-and-queueing.md) — 傳送含附件的後續訊息
