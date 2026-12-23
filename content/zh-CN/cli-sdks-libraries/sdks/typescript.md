---
title: TypeScript SDK
url: https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/typescript
description: 为 Node.js、Deno、Bun 和浏览器环境安装和配置 Anthropic TypeScript SDK
---

此库提供了从 TypeScript 或 JavaScript 便捷访问 Claude API 的方式。

<Info>
  本页介绍 TypeScript SDK 特有的内容。要使用 Claude 的功能（例如工具和结构化输出），请参阅[功能概览](https://platform.claude.com/docs/zh-CN/build-with-claude/overview)中的指南。有关每个 API 方法和参数，请参阅 [TypeScript API 参考](https://platform.claude.com/docs/zh-CN/api/typescript)。
</Info>

## 安装

```bash
npm install @anthropic-ai/sdk
```

## 要求

支持 TypeScript >= 5.0。

支持以下运行时：

* Node.js 20 LTS 或更高版本（[非 EOL](https://endoflife.date/nodejs)）。
* Deno v1.28.0 或更高版本。
* Bun 1.0 或更高版本。
* Cloudflare Workers。
* Vercel Edge Runtime。
* Jest 28 或更高版本，使用 `"node"` 环境（目前不支持 `"jsdom"`）。
* Nitro v2.6 或更高版本。
* Web 浏览器：默认禁用，以避免暴露您的 API 凭据（请参阅[浏览器使用](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/typescript#runtime-support)）。

请注意，目前不支持 React Native。

如果您对其他运行时环境感兴趣，请在 [GitHub 仓库](https://github.com/anthropics/anthropic-sdk-typescript)上提交 issue 或为现有 issue 投票。

## 用法

```typescript
const client = new Anthropic({
  apiKey: process.env["ANTHROPIC_API_KEY"] // This is the default and can be omitted
});

const message = await client.messages.create({
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude" }],
  model: "claude-opus-5-6"
});

for (const block of message.content) {
  if (block.type === "text") {
    console.log(block.text);
  }
}
```

有关包括 Workload Identity Federation（工作负载身份联合）在内的身份验证选项，请参阅[身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/authentication)。如果您的 API 密钥是限定到组织的[个人或服务账户密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-types)，请在 `anthropic-workspace-id` 请求标头中设置工作区 ID。有关此 SDK 的按请求设置选项，请参阅开发者 API 密钥页面上的[选择工作区](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#select-a-workspace)。

## 请求和响应类型

此库包含所有请求参数和响应字段的 TypeScript 定义。您可以按如下方式导入和使用它们：

```typescript
const client = new Anthropic({
  apiKey: process.env["ANTHROPIC_API_KEY"] // This is the default and can be omitted
});

const params: Anthropic.MessageCreateParams = {
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude" }],
  model: "claude-opus-5-6"
};
const message: Anthropic.Message = await client.messages.create(params);
```

每个方法、请求参数和响应字段的文档都可以在文档字符串中找到，并且在大多数现代编辑器中悬停时会显示。

## 计算令牌

您可以通过 `usage` 响应属性查看给定请求的确切用量，例如：

```typescript
const message = await client.messages.create({
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude" }],
  model: "claude-opus-5-6"
});
console.log(message.usage);
// { input_tokens: 25, output_tokens: 13 }
```

## 流式传输响应

SDK 支持使用 “Server-Sent Events”（服务器发送事件），即 SSE，进行 “streaming”（流式传输）响应。

```typescript
const client = new Anthropic();

const stream = await client.messages.create({
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude" }],
  model: "claude-opus-5-6",
  stream: true
});
for await (const messageStreamEvent of stream) {
  console.log(messageStreamEvent.type);
}
```

如果您需要取消流，可以从循环中 `break` 或调用 `stream.controller.abort()`。

## 流式传输辅助工具

此库为流式传输消息提供了多种便利功能，例如：

```typescript
const anthropic = new Anthropic();

const stream = anthropic.messages
  .stream({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [
      {
        role: "user",
        content: "Say hello there!"
      }
    ]
  })
  .on("text", (text) => {
    console.log(text);
  });

const message = await stream.finalMessage();
console.log(message);
```

使用 `client.messages.stream(...)` 进行流式传输会提供各种便捷的辅助工具，包括事件处理程序和累积功能。

或者，您可以使用 `client.messages.create({ ..., stream: true })`，它只返回流中事件的异步可迭代对象，因此占用更少的内存（它不会为您构建最终的消息对象）。

## 工具辅助工具

此 SDK 提供了在 Messages API 中创建和运行工具的辅助函数。您可以使用 Zod schema 或 JSON Schema 来描述工具的输入。然后，您可以使用 `client.beta.messages.toolRunner()` 方法运行这些工具。此方法负责将所选模型生成的输入传递给正确的工具，并将结果传回模型。

有关 “tool use”（工具使用）的更多详细信息，请参阅[使用 Claude 进行工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/overview)。要使用此 SDK 运行浏览器使用工具或计算机使用工具，请参阅[使用 SDK 工具集进行浏览器和计算机使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/browser-use-sdk)。

```typescript
import { betaZodTool } from "@anthropic-ai/sdk/helpers/beta/zod";
import { z } from "zod";

const anthropic = new Anthropic();

const weatherTool = betaZodTool({
  name: "get_weather",
  inputSchema: z.object({
    location: z.string()
  }),
  description: "Get the current weather in a given location",
  run: (input) => {
    return `The weather in ${input.location} is foggy and 60°F`;
  }
});

const finalMessage = await anthropic.beta.messages.toolRunner({
  model: "claude-opus-5-6",
  max_tokens: 1000,
  messages: [{ role: "user", content: "What is the weather in San Francisco?" }],
  tools: [weatherTool]
});

console.log(finalMessage.content);
```

### 工具错误

要将工具中的错误报告回模型，请从 `run` 函数中抛出 `ToolError`。请向其传递字符串或文本块，因为 API 会拒绝包含任何其他内容的错误结果：

```typescript
import { betaZodTool } from "@anthropic-ai/sdk/helpers/beta/zod";
import { ToolError } from "@anthropic-ai/sdk/resources/beta/messages";
import { z } from "zod";

const screenshotTool = betaZodTool({
  name: "take_screenshot",
  inputSchema: z.object({ url: z.string() }),
  description: "Take a screenshot of a webpage",
  run: async (input) => {
    if (!isValidUrl(input.url)) {
      throw new ToolError(`Invalid URL: ${input.url}`);
    }
    const result = await takeScreenshot(input.url);
    if (result.error) {
      throw new ToolError(`Failed to load page: ${result.error}`);
    }
    return [
      {
        type: "image",
        source: { type: "base64", data: result.screenshot, media_type: "image/png" }
      }
    ];
  }
});
```

如果抛出的是普通 `Error`，其消息将被转换为文本内容块。

要向模型展示失败情况的图像，请从 `run` 返回该图像，而不是抛出错误。

## 工具使用

此 SDK 支持工具使用，也称为 “function calling”（函数调用）。有关更多详细信息，请参阅[使用 Claude 进行工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/overview)。

## MCP 辅助工具

此 SDK 提供了用于与 [“Model Context Protocol”，即 MCP](https://modelcontextprotocol.io/) 服务器集成的辅助工具。这些辅助工具将 MCP 类型转换为 Claude API 类型，从而在使用 MCP 工具、提示和资源时减少样板代码。

<Tip>
  Claude API 还支持 [`mcp_servers` 参数](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector)，让 Claude 可以直接连接到远程 MCP 服务器。当您拥有可通过 URL 访问的远程服务器且只需要工具支持时，请使用 `mcp_servers`。当您需要本地 MCP 服务器、提示、资源或对 MCP 连接进行更多控制时，请使用 MCP 辅助工具。
</Tip>

```typescript
import {
  mcpTools,
  mcpMessages,
  mcpResourceToContent,
  mcpResourceToFile
} from "@anthropic-ai/sdk/helpers/beta/mcp";
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";

const anthropic = new Anthropic();

// 连接到 MCP 服务器
const transport = new StdioClientTransport({ command: "mcp-server", args: [] });
const mcpClient = new Client({ name: "my-client", version: "1.0.0" });
await mcpClient.connect(transport);

// 使用 MCP 提示
const { messages } = await mcpClient.getPrompt({ name: "my-prompt" });
const response = await anthropic.beta.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  messages: mcpMessages(messages)
});
console.log(response.content);

// 通过 toolRunner 使用 MCP 工具
const { tools } = await mcpClient.listTools();
const finalMessage = await anthropic.beta.messages.toolRunner({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Use the available tools" }],
  tools: mcpTools(tools, mcpClient)
});
console.log(finalMessage.content);

// 将 MCP 资源用作内容
const resource = await mcpClient.readResource({ uri: "file:///path/to/doc.txt" });
await anthropic.beta.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  messages: [
    {
      role: "user",
      content: [
        mcpResourceToContent(resource),
        { type: "text", text: "Summarize this document" }
      ]
    }
  ]
});

// 将 MCP 资源作为文件上传
const fileResource = await mcpClient.readResource({ uri: "file:///path/to/data.json" });
await anthropic.files.upload({ file: mcpResourceToFile(fileResource) });
```

### MCP 错误处理

如果 Claude API 不支持某个值（例如资源链接或不受支持的 MIME 类型），`mcpMessages()` 和 `mcpResourceToContent()` 会抛出 `UnsupportedMCPValueError`。如果来自 `mcpTools()` 的工具返回此类值，`toolRunner()` 则会改为向 Claude 发送一个带有 `is_error: true` 的工具结果。`mcpResourceToFile()` 接受任何 MIME 类型。

## 消息批处理

此 SDK 在 `client.messages.batches` 命名空间下支持[批处理](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing)。

### 创建批处理

Message Batches 接受一个请求数组，其中每个对象都有一个 `custom_id` 标识符，以及与标准 Messages API 完全相同的请求 `params`：

```typescript
const batch = await client.messages.batches.create({
  requests: [
    {
      custom_id: "my-first-request",
      params: {
        model: "claude-opus-5-6",
        max_tokens: 1024,
        messages: [{ role: "user", content: "Hello, world" }]
      }
    },
    {
      custom_id: "my-second-request",
      params: {
        model: "claude-opus-5-6",
        max_tokens: 1024,
        messages: [{ role: "user", content: "Hi again, friend" }]
      }
    }
  ]
});
```

### 获取批处理结果

当消息批次处理完成（由 `.processing_status === 'ended'` 表示）后，您可以使用 `.batches.results()` 访问结果：

```typescript
const results = await client.messages.batches.results(batch.id);
for await (const entry of results) {
  if (entry.result.type === "succeeded") {
    console.log(entry.result.message.content);
  }
}
```

## 文件上传

与文件上传对应的请求参数可以以多种不同形式传递：

* `File`
* 来自内置 `fetch` 的 `Response`
* `fs.ReadStream`
* `toFile` 辅助函数的返回值

对于您直接传递的 `File` 或 `Response`，SDK 会发送该对象已有的内容类型。对于没有类型的上传（例如流），SDK 会以 `application/octet-stream` 发送。要自行选择类型，请在 `toFile()` 或 `new File()` 中设置 `type`，就像本示例中的大多数上传那样：

```typescript
import fs from "node:fs";
import Anthropic, { toFile } from "@anthropic-ai/sdk";

const client = new Anthropic();

// 如果您可以使用 Node `fs`，请使用 `fs.createReadStream()`：
await client.files.upload({
  file: await toFile(fs.createReadStream("/path/to/file"), undefined, {
    type: "application/json"
  })
});

// 或者，如果您可以使用 Web `File` API，则可以传入 `File` 实例：
await client.files.upload({
  file: new File(["my bytes"], "file.txt", { type: "text/plain" })
});
// 您也可以传入 `fetch` `Response`：
await client.files.upload({
  file: await fetch("https://somesite/file")
});

// 或者传入 `Buffer` / `Uint8Array`
await client.files.upload({
  file: await toFile(Buffer.from("my bytes"), "file", { type: "text/plain" })
});
await client.files.upload({
  file: await toFile(new Uint8Array([0, 1, 2]), "file", { type: "text/plain" })
});
```

## 处理错误

当 SDK 无法连接到 API，或者 API 返回错误响应（4xx 或 5xx）时，会抛出 `Anthropic.APIError` 的子类。[SDK 错误类型](https://platform.claude.com/docs/zh-CN/api/errors#sdk-error-types)列出了这些类，[处理错误](https://platform.claude.com/docs/zh-CN/api/handle-errors)介绍了如何捕获它们。

错误的 `status` 和 `headers` 属性保存响应的状态码和响应头（例如，`err.headers?.get("retry-after")`）。如果没有响应，两者均为 `undefined`。

有两种错误并非来自连接失败或错误响应。对 `APIError` 的检查会匹配第一种，但不会匹配第二种：

* **`APIUserAbortError`：** 您使用 `signal` 请求选项（一个 `AbortSignal`）中止了请求，或者在 [`client.messages.stream()` 流](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/typescript#streaming-helpers)上调用了 `abort()`。
* **`AnthropicError`：** SDK 本身出现故障。例如，它拒绝了一个长时间的非流式请求（请参阅[长时间请求](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/typescript#long-requests)）。`AnthropicError` 是 `APIError` 的父类。

## 请求 ID

大多数方法（例如 `client.messages.create()`）会返回一个带有 `_request_id` 属性的对象。SDK 根据 `request-id` 响应头设置该属性。向 Anthropic 报告请求时，请附上它。

```typescript
const message = await client.messages.create({
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude" }],
  model: "claude-opus-5-6"
});
console.log(message._request_id); // req_018EeWyXxfu5pfWkrYcMdjWG
```

请在顶层对象上读取 `_request_id`。嵌套对象以及从流构建的消息不具有该属性。对于来自 `client.messages.stream()` 的流，请在 `text` 事件处理程序中或在 `await stream.finalMessage()` 之后读取 `stream.request_id`。有关 `stream: true`、错误和其他结果，请参阅 API 错误页面的[请求 ID](https://platform.claude.com/docs/zh-CN/api/errors#request-id)部分。

## 重试

默认情况下，SDK 会对某些错误最多重试两次（总共三次尝试）。 它会重试连接错误、超时、408 Request Timeout、409 Conflict、429 Too Many Requests 以及 5xx 服务器错误。

如果响应带有 `x-should-retry` 响应头（`true` 或 `false`），SDK 会遵循该响应头而不是状态码。在两次尝试之间，SDK 会按照 `retry-after` 响应头指示的时长等待，或者采用短暂的指数退避。

使用 `maxRetries` 选项来配置或禁用重试：

```typescript
// 为所有请求配置默认值：
const client = new Anthropic({
  maxRetries: 0 // default is 2
});

// 或者，按请求单独配置：
await client.messages.create(
  {
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    model: "claude-opus-5-6"
  },
  { maxRetries: 5 }
);
```

## 超时

默认情况下，请求在 10 分钟后超时。您可以使用 `timeout` 选项进行配置：

```typescript
// 为所有请求配置默认值：
const client = new Anthropic({
  timeout: 60 * 1000 // 1 minute for each attempt
});

// 按请求覆盖：
await client.messages.create(
  {
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    model: "claude-opus-5-6"
  },
  { timeout: 120 * 1000 }
);
```

`timeout` 选项以毫秒为单位，限制每次尝试可以花费的时长。其涵盖的范围取决于请求类型：

* **非流式请求：** API 在响应完成时才发送响应头，因此该限制涵盖 Claude 响应所需的全部时间。该限制还涵盖读取响应体的时间。
* **流式请求或文件下载：** 该限制仅涵盖等待响应头的时间。它不会结束已开始的流。要取消流，请参阅[流式传输响应](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/typescript#streaming-responses)部分。

如果某次尝试超过 `timeout`，SDK 会[重试该请求](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/typescript#retries)，默认重试两次。如果最后一次尝试也超时，SDK 会抛出 `APIConnectionTimeoutError`，它是 `APIConnectionError` 的子类。

设置 `timeout` 还会关闭 SDK 对[长时间请求](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/typescript#long-requests)的检查。

默认情况下，已开始的流如果 5 分钟内没有数据就会失败。要更改此限制，请在客户端或请求上设置 `streamIdleTimeout`（以毫秒为单位，或设为 `null` 表示不限制）。

在 Node.js 上，`fetch` 有其自身的 5 分钟限制，因此以下代码会同时提高这两个限制：

```typescript
import { Agent } from "undici"; // version 7

const client = new Anthropic({
  streamIdleTimeout: 15 * 60 * 1000, // 15 minutes
  fetchOptions: { dispatcher: new Agent({ bodyTimeout: 15 * 60 * 1000 }) } // Node's own limit
});
```

## 长时间请求

<Warning>
  对于运行时间较长的请求，请考虑使用[流式 Messages API](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/typescript#streaming-responses)。
</Warning>

避免在不使用流式传输的情况下设置较大的 `max_tokens` 值。 某些网络可能会在一段时间后断开空闲连接，这 可能导致请求失败或在未收到 Anthropic 响应的情况下[超时](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/typescript#timeouts)。

SDK 使用 `max_tokens` 来估算非流式 Messages 请求可能需要的时长。如果 `max_tokens` 大于 21,333，估算值将超过 10 分钟。此时 SDK 会抛出 `AnthropicError`，并且不会发送该请求。要避免此错误，请执行以下操作之一：

* **流式传输响应（推荐）：** 要获取完整消息，请调用 `client.messages.stream()`，然后调用 `finalMessage()`（请参阅[流式传输辅助工具](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/typescript#streaming-helpers)部分）。要自行读取事件，请改为传递 `stream: true`。
* **降低 `max_tokens`：** 使用 21,333 或更小的值。
* **设置超时：** 在客户端或请求上设置任何 `timeout` 值都会关闭此检查。仅当您无法使用流式传输或降低 `max_tokens` 时才选择此方式。

## 自动分页

Claude API 中的列表方法是分页的。 您可以使用 `for await ... of` 语法遍历所有页面中的项目：

```typescript
async function fetchAllMessageBatches() {
  const allMessageBatches = [];
  // 根据需要自动获取更多页面。
  for await (const messageBatch of client.messages.batches.list({ limit: 20 })) {
    allMessageBatches.push(messageBatch);
  }
  return allMessageBatches;
}
```

或者，您可以一次请求一个页面：

```typescript
let page = await client.messages.batches.list({ limit: 20 });
for (const messageBatch of page.data) {
  console.log(messageBatch);
}

// 提供了便捷方法用于手动分页：
while (page.hasNextPage()) {
  page = await page.getNextPage();
  // ...
}
```

## 默认请求头

SDK 会自动发送 `anthropic-version` 请求头，其值设置为此 SDK 主版本对应的 API 版本（请参阅[语义化版本控制](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/typescript#semantic-versioning)）。

如有需要，您可以通过按请求设置默认请求头来覆盖它。

请注意，这样做可能会导致 SDK 中出现不正确的类型以及其他意外或未定义的行为。

```typescript
const client = new Anthropic();

const message = await client.messages.create(
  {
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    model: "claude-opus-5-6"
  },
  { headers: { "anthropic-version": "My-Custom-Value" } }
);
```

## 高级用法

### 访问原始 Response 数据（例如，请求头）

大多数方法返回一个 promise（即 `APIPromise`）。要获取来自 `fetch()` 的原始 `Response`，请在其上调用以下方法之一：

* **`.asResponse()`：** 在成功响应的响应头到达后立即返回。它不会读取响应体，因此您可以编写自定义解析或流式传输逻辑。
* **`.withResponse()`：** 返回原始 `Response` 以及解析后的数据。在返回之前，它会读取并解析响应体，但 `stream: true` 或文件下载除外，此时 `data` 是未读取的流或 `Response`。

```typescript
const client = new Anthropic();

const response = await client.messages
  .create({
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    model: "claude-opus-5-6"
  })
  .asResponse();
console.log(response.headers.get("X-My-Header"));
console.log(response.statusText); // access the underlying Response object

const { data: message, response: raw } = await client.messages
  .create({
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    model: "claude-opus-5-6"
  })
  .withResponse();
console.log(raw.headers.get("X-My-Header"));
console.log(message.content);
```

对于错误状态，这两个方法都会抛出 `APIError`。

诸如 `client.messages.stream()` 和 `client.beta.messages.toolRunner()` 之类的辅助工具不返回 `APIPromise`，因此您无法在它们上调用 `.asResponse()`。要读取 `client.messages.stream()` 的响应头，请在流上调用 `.withResponse()`。对于 `client.beta.messages.toolRunner()`，请使用 [SDK 中间件](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/middleware)。

### 日志记录

<Warning>
  所有日志消息仅用于调试目的。日志消息的格式和内容 可能会在不同版本之间发生变化。
</Warning>

#### 日志级别

您可以通过两种方式配置日志级别：

1. 通过 `ANTHROPIC_LOG` 环境变量
2. 通过 `logLevel` 客户端选项（如果设置，将覆盖环境变量）

```typescript
const client = new Anthropic({
  logLevel: "debug" // Show all log messages
});
```

可用的日志级别，从最详细到最简略：

* `'debug'` - 显示调试消息、信息、警告和错误
* `'info'` - 显示信息消息、警告和错误
* `'warn'` - 显示警告和错误（默认）
* `'error'` - 仅显示错误
* `'off'` - 不显示任何日志消息

在 `'debug'` 级别，SDK 会记录 HTTP 请求和响应，包括请求头和大多数正文。它不会记录以下正文：

* 文件上传和下载
* 流式响应，但 SDK 无法解析的事件除外
* SDK 会重试的错误响应

SDK 会隐去某些与身份验证相关的请求头（例如 `authorization` 和 `x-api-key`），但请求体和响应体中的敏感数据仍可能可见。

弃用警告可能出现在任何级别，包括 `'off'`。对于有关已弃用模型或 `thinking` 设置的警告，即使您设置了自定义日志记录器，SDK 也会使用 `console.warn`。

#### 自定义日志记录器

默认情况下，此库将日志输出到 `globalThis.console`。您也可以提供自定义日志记录器。 大多数日志库都受支持，包括 [pino](https://www.npmjs.com/package/pino)、[winston](https://www.npmjs.com/package/winston)、[bunyan](https://www.npmjs.com/package/bunyan)、[consola](https://www.npmjs.com/package/consola)、[signale](https://www.npmjs.com/package/signale) 和 [@std/log](https://jsr.io/@std/log)。如果您的日志记录器无法正常工作，请提交 issue。

`logLevel` 选项仍会筛选 SDK 发送到您的日志记录器的消息，而日志记录器自身的级别还可能隐藏更多消息。

能否看到请求头和正文取决于日志记录器：

* **某些日志记录器（例如 pino）：** 它们只打印消息文本。
* **默认日志记录器：** 它会打印请求头和正文，但 Node.js 和 Bun 会缩短嵌套值。例如，`messages` 会显示为 `[Array]`。

```typescript
import pino from "pino";

const logger = pino({ level: "debug" }); // The default level, "info", hides debug messages

const client = new Anthropic({
  logger: logger.child({ name: "Anthropic" }),
  logLevel: "debug" // Send all messages to pino
});
```

### OpenTelemetry 追踪

当您的应用程序注册 OpenTelemetry tracer provider 时，SDK 会为其发送的每个请求发出一个 span。要将这些 span 发送到您的可观测性平台，请参阅[在 Anthropic SDK 中设置 OpenTelemetry](https://platform.claude.com/docs/zh-CN/manage-claude/opentelemetry/sdk)。

### 发出自定义/未记录的请求

此库具有类型定义，便于访问已记录的 API。如果您需要访问未记录的 端点、参数或响应属性，仍然可以使用此库。

#### 未记录的端点

要向未记录的端点发出请求，您可以使用 `client.get`、`client.post` 和其他 HTTP 动词。 发出这些请求时，客户端上的选项（例如重试）会被遵循。

```typescript
await client.post("/some/path", {
  body: { some_prop: "foo" },
  query: { some_query_arg: "bar" }
});
```

#### 未记录的请求参数

要使用未记录的参数发起请求，您可以在未记录的参数上使用 `// @ts-expect-error`。 此库不会在运行时验证请求是否与类型匹配。

```typescript
client.messages.create({
  // ...
  // @ts-expect-error baz is not yet public
  baz: "undocumented option"
});
```

额外参数通常放在 `GET` 请求的查询字符串中，或放在 `POST` 请求的请求体中。对于 `DELETE` 请求以及本身没有查询或请求体参数的调用（例如 `client.messages.batches.retrieve()`），SDK 会静默丢弃 这些参数。

对于这些调用，请将 `query` 或 `body` 请求选项作为最后一个参数传递，例如 `client.messages.batches.retrieve(id, {}, { query: { baz: "value" } })`。`query` 会替换该方法发送的所有查询参数， 因此也请将它们包含在内。`body` 会替换整个请求体，因此在 `client.messages.create()` 上它会丢弃 `model` 和 `messages`。要添加请求头，请使用 `headers` 选项。

#### 未记录的响应属性

要访问未记录的响应属性，请在响应对象上使用 `// @ts-expect-error`，或将其转换为所需的 类型。SDK 不会验证或剥离 API 响应中的额外属性。

### 自定义 fetch 客户端

默认情况下，此库要求定义全局 `fetch` 函数。

如果您想使用不同的 `fetch` 函数，可以对全局对象进行 polyfill：

```typescript
import fetch from "my-fetch";

globalThis.fetch = fetch;
```

或者将其传递给客户端：

```typescript
import fetch from "my-fetch";

const client = new Anthropic({ fetch });
```

### Fetch 选项

如果您想在不覆盖 `fetch` 函数的情况下设置自定义 `fetch` 选项，可以在创建客户端或发出请求时提供 `fetchOptions` 对象。（特定于请求的选项会覆盖客户端选项。）

```typescript
const client = new Anthropic({
  fetchOptions: {
    // `RequestInit` 选项
  }
});
```

### 配置代理

要修改代理行为，您可以提供自定义 `fetchOptions`，为请求添加特定于运行时的代理 选项：

<Tabs>
  <Tab title="Node.js">
    安装提供 `ProxyAgent` 的 `undici` 7：

    ```bash
    npm install undici@7
    ```

    ```typescript
    import * as undici from "undici";

    const proxyAgent = new undici.ProxyAgent("http://localhost:8888");
    const client = new Anthropic({
      fetchOptions: {
        dispatcher: proxyAgent
      }
    });
    ```

    在 Node.js 22 和 24 上，`undici` 8 中的 `ProxyAgent` 无法与 SDK 使用的内置 `fetch` 配合使用。
  </Tab>

  <Tab title="Bun">
    ```typescript
    const client = new Anthropic({
      fetchOptions: {
        proxy: "http://localhost:8888"
      }
    });
    ```
  </Tab>

  <Tab title="Deno">
    ```typescript
    import Anthropic from "npm:@anthropic-ai/sdk";

    const httpClient = Deno.createHttpClient({ proxy: { url: "http://localhost:8888" } });
    const client = new Anthropic({
      fetchOptions: {
        client: httpClient
      }
    });
    ```
  </Tab>
</Tabs>

## Beta 功能

Beta 功能在正式发布之前提供，以便获取早期反馈并测试新功能。您可以在[功能概览](https://platform.claude.com/docs/zh-CN/build-with-claude/overview)中查看 Claude 所有功能和工具的可用性。

您可以通过客户端的 `beta` 属性访问大多数 beta API 功能。要启用特定的 beta 功能，您需要在创建消息时将相应的 [beta 请求头](https://platform.claude.com/docs/zh-CN/api/beta-headers)添加到 `betas` 字段中。

例如，要启用[上下文编辑](https://platform.claude.com/docs/zh-CN/build-with-claude/context-editing)：

```typescript
const client = new Anthropic();
const response = await client.beta.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude" }],
  betas: ["context-management-2025-06-27"]
});
```

## 浏览器使用

请从您自己的后端调用 Claude API，而不是从在浏览器中运行的代码调用，即使是内部工具也是如此。任何能够打开您网页的人都可以从其代码中复制凭据，然后将其用于该凭据所允许的任何操作（请参阅 [API 密钥最佳实践](https://support.claude.com/en/articles/9767949-api-key-best-practices-keeping-your-keys-safe-and-secure)）。

要在您自己计算机上的浏览器中进行开发或调试，请使用[限定于单个工作区](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#scope)且不包含任何生产数据的开发者 API 密钥，并在创建密钥时设置较短的[密钥过期](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-expiration)时间。

要启用浏览器支持，请将 `dangerouslyAllowBrowser` 客户端选项设置为 `true`。某些组织和工作区设置（例如 “zero data retention”（零数据保留），即 ZDR）仍会以 401 错误阻止浏览器请求。请参阅身份验证页面上的[基于浏览器的应用程序](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#browser-based-applications)。

## 平台集成

<Note>
  有关包含代码示例的详细平台设置指南，请参阅：

  * [Amazon Bedrock（`bedrock-mantle`）](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)
  * [Amazon Bedrock（`bedrock-runtime`）](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)
  * [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)
  * [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)
  * [Microsoft Foundry](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

  另请参阅 [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)。
</Note>

TypeScript SDK 支持以下平台：

* **Claude Models on Google Cloud (Google managed)：** `npm install @anthropic-ai/vertex-sdk`：提供 `AnthropicVertex` 客户端
* **Bedrock：** `npm install @anthropic-ai/bedrock-sdk`：提供 `AnthropicBedrockMantle` 客户端，以及用于 `bedrock-runtime` 路径的 `AnthropicBedrock`
* **Claude Platform on AWS：** `npm install @anthropic-ai/aws-sdk`：提供 `AnthropicAws` 客户端。将 `workspaceId` 传递给构造函数或设置 `ANTHROPIC_AWS_WORKSPACE_ID` 环境变量。以 beta 形式提供。
* **Foundry：** `npm install @anthropic-ai/foundry-sdk`：提供 `AnthropicFoundry` 客户端

请将 `AnthropicBedrockMantle` 与 `bedrock-mantle` 端点配合使用，将 `AnthropicBedrock` 与 `bedrock-runtime` 端点上的 `InvokeModel` API 配合使用。

TypeScript SDK 还通过 `AnthropicGoogleCloud` 客户端支持 Claude Models on Google Cloud (Anthropic managed)。该客户端目前处于 beta 阶段。要安装它，请运行 `npm install @anthropic-ai/google-cloud-sdk`。请将 `workspaceId` 传递给构造函数，或设置 `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID` 环境变量。有关客户端如何解析工作区 ID，请参阅[项目、位置和工作区解析](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#project-location-and-workspace-resolution)。

## 语义化版本控制

此软件包通常遵循 [SemVer](https://semver.org/spec/v2.0.0.html) 约定，但某些向后不兼容的更改可能会作为次要版本发布：

1. 仅影响静态类型而不破坏运行时行为的更改。
2. 对库内部实现的更改，这些内部实现在技术上是公开的，但并非为外部使用而设计或记录。
3. 预计在实践中不会影响绝大多数用户的更改。

我们非常重视向后兼容性，以确保您可以获得顺畅的升级体验。

对 Claude API 的每个请求都使用一个 API 版本。使用此 SDK 时，您的请求会使用 SDK 主版本发布时的当前 API 版本，因此您需要通过升级到新的主版本来迁移到新的 API 版本。版本 1.0.0 是首个使用 `2026-10-21` 的版本。有关如何升级，请参阅[迁移到 API 版本 2026-10-21](https://platform.claude.com/docs/zh-CN/api/migration-2026-10-21#upgrade)。

## 常见问题

请参阅 [GitHub 仓库](https://github.com/anthropics/anthropic-sdk-typescript)获取常见问题解答、issue 和社区支持。

## 其他资源

* [GitHub 仓库](https://github.com/anthropics/anthropic-sdk-typescript)
* [TypeScript API 参考](https://platform.claude.com/docs/zh-CN/api/typescript)
* [流式传输消息](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming)
* [使用 Claude 进行工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/overview)
