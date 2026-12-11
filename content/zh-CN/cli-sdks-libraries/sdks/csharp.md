---
title: C# SDK
url: https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/csharp
description: 为 .NET 应用程序安装和配置 Anthropic C# SDK，并集成 IChatClient
---

Anthropic C# SDK 为使用 C# 编写的应用程序提供了便捷访问 Claude API 的方式。

<Info>
  本页介绍 C# SDK 特有的内容。要使用 Claude 的功能（例如工具和结构化输出），请参阅[功能概览](https://platform.claude.com/docs/zh-CN/build-with-claude/overview)中的指南。有关每个 API 方法和参数，请参阅 [C# API 参考](https://platform.claude.com/docs/zh-CN/api/csharp)。
</Info>

<Warning>
  从版本 10+ 开始，`Anthropic` 包现在是 Anthropic 官方的 C# SDK。3.X 及以下的包版本此前用于 tryAGI 社区构建的 SDK，该 SDK 已迁移至 [`tryAGI.Anthropic`](https://www.nuget.org/packages/tryagi.Anthropic/)。如果您需要在项目中继续使用之前的客户端，请将包引用更新为 `tryAGI.Anthropic`。
</Warning>

## 安装

从 [NuGet](https://www.nuget.org/packages/Anthropic) 安装该包：

```bash
dotnet add package Anthropic
```

## 要求

此库需要 .NET Standard 2.0 或更高版本。

## 用法

```csharp
using System;
using Anthropic;
using Anthropic.Models.Messages;

AnthropicClient client = new();

MessageCreateParams parameters = new()
{
    MaxTokens = 1024,
    Messages = [new UserMessageParam { Content = "Hello, Claude" }],
    Model = Model.ClaudeOpus5_5,
};

var message = await client.Messages.Create(parameters);

foreach (var block in message.Content)
{
    if (block.TryPickText(out var textBlock))
    {
        Console.WriteLine(textBlock.Text);
    }
}
```

有关包括 Workload Identity Federation（工作负载身份联合）在内的身份验证选项，请参阅[身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/authentication)。如果您的 API 密钥是限定到组织的[个人或服务账户密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-types)，请在 `anthropic-workspace-id` 请求标头中设置工作区 ID。有关此 SDK 的按请求设置选项，请参阅开发者 API 密钥页面上的[选择工作区](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#select-a-workspace)。

## 客户端配置

使用环境变量配置客户端：

```csharp
using Anthropic;

// 使用 ANTHROPIC_API_KEY、ANTHROPIC_AUTH_TOKEN 和 ANTHROPIC_BASE_URL 环境变量进行配置
AnthropicClient client = new();
```

或手动配置：

```csharp
using Anthropic;

AnthropicClient client = new() { ApiKey = "my-anthropic-api-key" };
```

或结合使用这两种方法。

此表中的选项用于设置凭据和基础 URL。其他章节介绍了更多选项，例如[请求超时](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/csharp#timeouts)和[重试设置](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/csharp#retries)。

| 属性 | 环境变量 | 默认值 |
| ----- | ----- | ----- |
| `ApiKey` | `ANTHROPIC_API_KEY` | 无 |
| `AuthToken` | `ANTHROPIC_AUTH_TOKEN` | 无 |
| `BaseUrl` | `ANTHROPIC_BASE_URL` | `"https://api.anthropic.com"` |

要调用 API，客户端需要一个凭据。如果没有凭据，API 会返回 401 错误。客户端可以从 [CLI 登录](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication)或[工作负载身份联合](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation)中获取凭据，因此您不必通过这些选项设置凭据。

要自行传递凭据，请将 `AuthToken` 设置为访问令牌（例如由身份联合签发的令牌），或将 `ApiKey` 设置为[开发者 API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys)。有关哪个来源优先，请参阅 SDK 的[凭据优先级](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#credential-precedence)。

### 修改配置

要临时使用修改后的客户端配置，同时复用相同的连接池和线程池，请在任意客户端或服务上调用 `WithOptions`：

```csharp
using System;

var message = await client
    .WithOptions(options =>
        options with
        {
            BaseUrl = "https://example.com",
            Timeout = TimeSpan.FromSeconds(42),
        }
    )
    .Messages.Create(parameters);

Console.WriteLine(message);
```

您可以使用 [`with` 表达式](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/with-expression)来构造修改后的选项。

`WithOptions` 方法不会影响原始客户端或服务。

## 流式传输

“Streaming”（流式传输）：SDK 定义了返回响应"块"（chunk）流的方法，每个块在到达后即可单独处理，而无需等待完整响应。流式传输方法通常对应 [SSE](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events) 或 [JSONL](https://jsonlines.org) 响应。

流式传输方法的名称中始终带有 `Streaming` 后缀，即使它没有非流式传输的变体。

这些流式传输方法返回 [`IAsyncEnumerable`](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.iasyncenumerable-1)：

```csharp
using System;
using Anthropic;
using Anthropic.Models.Messages;

AnthropicClient client = new();

MessageCreateParams parameters = new()
{
    MaxTokens = 1024,
    Messages = [new UserMessageParam { Content = "Hello, Claude" }],
    Model = Model.ClaudeOpus5_5,
};

await foreach (var message in client.Messages.CreateStreaming(parameters))
{
    Console.WriteLine(message);
}
```

## 错误处理

当 API 返回错误响应时，SDK 会抛出 `AnthropicApiException`；当 SDK 无法连接到 API 时，SDK 会抛出 `AnthropicIOException`。这些异常以及 SDK 的其他异常都继承自 `AnthropicException`。[SDK 错误类型](https://platform.claude.com/docs/zh-CN/api/errors#sdk-error-types)列出了各种情况（包括流中的错误），[处理错误](https://platform.claude.com/docs/zh-CN/api/handle-errors)介绍了如何捕获这些异常。

## 重试

默认情况下，SDK 会对某些错误最多重试两次（总共尝试三次）。

SDK 会重试以下错误类型：

* 连接错误和超时
* 408 Request Timeout
* 409 Conflict
* 429 Too Many Requests
* 5xx 服务器错误

如果响应带有 `x-should-retry` 标头（`true` 或 `false`），SDK 会遵循该标头而不是状态码。在两次尝试之间，SDK 会按照 `retry-after` 标头指定的时长等待，或者使用短暂的指数退避。

要设置自定义重试次数，请使用 `MaxRetries` 属性配置客户端：

```csharp
using Anthropic;

AnthropicClient client = new() { MaxRetries = 3 };
```

或使用 `WithOptions` 配置单个方法调用：

```csharp
using System;

var message = await client
    .WithOptions(options =>
        options with { MaxRetries = 3 }
    )
    .Messages.Create(parameters);

Console.WriteLine(message);
```

## 超时

默认情况下，非流式传输请求在 10 分钟后超时。如果 `MaxTokens` 低于 20,000，超时时间会更短，最低为 30 秒。

要设置自定义超时，请使用 `Timeout` 选项配置客户端：

```csharp
using System;
using Anthropic;

AnthropicClient client = new() { Timeout = TimeSpan.FromSeconds(42) };
```

或使用 `WithOptions` 配置单个方法调用：

```csharp
using System;

var message = await client
    .WithOptions(options =>
        options with { Timeout = TimeSpan.FromSeconds(42) }
    )
    .Messages.Create(parameters);

Console.WriteLine(message);
```

默认情况下，已开始的流如果 5 分钟内没有数据，就会失败。要更改此限制，请在客户端上或在 `WithOptions` 中设置 `StreamIdleTimeout`（设为 `Timeout.InfiniteTimeSpan` 表示无限制）。

## 分页

SDK 定义了返回分页结果列表的方法。它提供了便捷的方式，既可以一次访问一页结果，也可以跨所有页面逐项访问结果。

### 自动分页

要遍历所有页面中的所有结果，请使用 `Paginate` 方法，该方法会根据需要自动获取更多页面。该方法返回 [`IAsyncEnumerable`](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.iasyncenumerable-1)：

```csharp
using System;

var page = await client.Messages.Batches.List(parameters);
await foreach (var item in page.Paginate())
{
    Console.WriteLine(item);
}
```

### 手动分页

要访问单个页面的项目并手动请求下一页，请使用 `Items` 属性以及 `HasNext` 和 `Next` 方法：

```csharp
var page = await client.Messages.Batches.List();
while (true)
{
    foreach (var item in page.Items)
    {
        Console.WriteLine(item);
    }
    if (!page.HasNext())
    {
        break;
    }
    page = await page.Next();
}
```

## 响应验证

在极少数情况下，API 可能返回与预期类型不匹配的响应。默认情况下，SDK 在这种情况下不会抛出异常。只有当您直接访问该属性时，它才会抛出 `AnthropicInvalidDataException`。

如果您希望预先检查响应是否完全符合类型，可以调用 `Validate`：

```csharp
var message = await client.Messages.Create(parameters);
message.Validate();
```

或使用 `ResponseValidation` 选项配置客户端：

```csharp
using Anthropic;

AnthropicClient client = new() { ResponseValidation = true };
```

或使用 `WithOptions` 配置单个方法调用：

```csharp
using System;

var message = await client
    .WithOptions(options =>
        options with { ResponseValidation = true }
    )
    .Messages.Create(parameters);

Console.WriteLine(message);
```

## IChatClient 集成

SDK 提供了 `Microsoft.Extensions.AI.Abstractions` 库中 `IChatClient` 接口的实现。这使得 `AnthropicClient`（以及 `Anthropic.Services.IBetaService`）可以与集成了这些核心抽象的其他库一起使用。例如，MCP C# SDK（`ModelContextProtocol`）库中的工具可以直接与通过 `IChatClient` 公开的 `AnthropicClient` 一起使用。

```csharp
using Anthropic;
using Microsoft.Extensions.AI;
using ModelContextProtocol.Client;

// 使用 ANTHROPIC_API_KEY、ANTHROPIC_AUTH_TOKEN 和 ANTHROPIC_BASE_URL 环境变量进行配置
AnthropicClient client = new();

IChatClient chatClient = client.AsIChatClient("claude-opus-5-5")
    .AsBuilder()
    .UseFunctionInvocation()
    .Build();

// 使用 MCP C# SDK 中的 McpClient
McpClient learningServer = await McpClient.CreateAsync(
    new HttpClientTransport(new() { Endpoint = new("https://learn.microsoft.com/api/mcp") }));

ChatOptions options = new() { Tools = [.. await learningServer.ListToolsAsync()] };

Console.WriteLine(await chatClient.GetResponseAsync("Tell me about IChatClient", options));
```

## 请求和响应

要向 Claude API 发送请求，请构建一个 `Params` 类的实例，并将其传递给相应的客户端方法。收到响应后，它会被反序列化为一个 C# 类的实例。

例如，`client.Messages.Create` 接受 `MessageCreateParams` 的实例并返回 `Task<Message>` 的实例。

## 高级用法

### 二进制响应

SDK 定义了返回二进制响应的方法，这些方法用于不一定需要解析的 API 响应，例如非 JSON 数据。

这些方法返回 `HttpResponse`：

```csharp
using System;
using Anthropic.Models.Files;

FileDownloadParams parameters = new() { FileID = "file_id" };

var response = await client.Files.Download(parameters);

Console.WriteLine(response);
```

要将响应内容保存到文件或任意 [`Stream`](https://learn.microsoft.com/en-us/dotnet/api/system.io.stream)，请使用 [`CopyToAsync`](https://learn.microsoft.com/en-us/dotnet/api/system.io.stream.copytoasync) 方法：

```csharp
using System.IO;
using Anthropic;
using Anthropic.Models.Files;

AnthropicClient client = new();

FileDownloadParams parameters = new() { FileID = "file_011CNha8iCJcU1wXNR6q4V8w" };
var path = "/home/user/documents/report.pdf";

using var response = await client.Files.Download(parameters);
using var contentStream = await response.ReadAsStream();
using var fileStream = File.Open(path, FileMode.Create);
await contentStream.CopyToAsync(fileStream); // Or any other Stream
```

### 原始响应

SDK 定义了将响应反序列化为 C# 类实例的方法。要访问响应头、状态码或原始响应体，请在客户端或服务上的任意 HTTP 方法调用前加上 `WithRawResponse`：

```csharp
var response = await client.WithRawResponse.Messages.Create(parameters);
var statusCode = response.StatusCode;
var headers = response.Headers;
```

也可以通过 `RawMessage` 属性访问原始的 `HttpResponseMessage`。

对于非流式传输响应，如有需要，您可以将响应反序列化为 C# 类的实例：

```csharp
using System;
using Anthropic.Models.Messages;

var response = await client.WithRawResponse.Messages.Create(parameters);
Message deserialized = await response.Deserialize();
Console.WriteLine(deserialized);
```

对于流式传输响应，如有需要，您可以将响应反序列化为 `IAsyncEnumerable`：

```csharp
using System;

var response = await client.WithRawResponse.Messages.CreateStreaming(parameters);
await foreach (var item in response.Enumerate())
{
    Console.WriteLine(item);
}
```

### 日志记录

SDK 没有日志记录选项。要记录请求，请使用 `Handler.Create()` 编写一个中间件，并在创建客户端时将其设置到 `Handlers` 中。有关示例，请参阅 SDK 中间件页面的[注册中间件](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/middleware#registering-middleware)部分。

### OpenTelemetry 追踪

当您的应用程序使用 `AddSource("com.anthropic.sdk.csharp*")` 将 SDK 的源添加到其 OpenTelemetry tracer provider 时，SDK 会为其发送的每个请求发出一个 span。要将这些 span 发送到您的可观测性平台，请参阅[在 Anthropic SDK 中设置 OpenTelemetry](https://platform.claude.com/docs/zh-CN/manage-claude/opentelemetry/sdk)。

### 未记录的 API 功能

SDK 针对已记录的 API 进行了类型化，以便于使用。不过，它也支持使用 API 中未记录或尚未支持的部分。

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

C# SDK 通过单独的 NuGet 包支持以下平台：

* **Claude Models on Google Cloud (Google managed)：** `Anthropic.Vertex`。有关客户端设置，请参阅 [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)。

* **Bedrock：** `Anthropic.Bedrock`。使用哪个客户端取决于端点：

  * **`bedrock-mantle`：** `AnthropicBedrockMantleClient`。它接受一个可选的 `MantleAwsClientOptions` 配置对象。
  * **`bedrock-runtime`：** `AnthropicBedrockClient`，用于 `InvokeModel` API。它接受 `AnthropicBedrockCredentialsHelper.FromEnv()` 或显式凭据。

* **Claude Platform on AWS：** `Anthropic.Aws`。使用 `AnthropicAwsClient`；在客户端上设置 `WorkspaceId` 或设置 `ANTHROPIC_AWS_WORKSPACE_ID` 环境变量（请参阅[工作区](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#workspaces)）。以 beta 形式提供。

* **Foundry：** `Anthropic.Foundry`。将 `AnthropicFoundryClient` 与 `DefaultAnthropicFoundryCredentials.FromEnv()` 或显式凭据一起使用。

C# SDK 还通过 `Anthropic.GoogleCloud` 包中的 `AnthropicGoogleCloudClient` 支持 Claude Models on Google Cloud (Anthropic managed)。此客户端处于 beta 阶段。请在可选的 `GoogleCloudClientOptions` 值上设置 `WorkspaceId`，或设置 `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID` 环境变量。请参阅[项目、位置和工作区解析](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#project-location-and-workspace-resolution)。

## 语义化版本控制

此包通常遵循 [SemVer](https://semver.org/spec/v2.0.0.html) 约定，但某些向后不兼容的更改可能会作为次要版本发布：

1. 对库内部的更改，这些内部内容在技术上是公开的，但并非有意或有文档说明供外部使用。
2. 预计在实践中不会影响绝大多数用户的更改。

我们非常重视向后兼容性，以确保您可以获得顺畅的升级体验。

对 Claude API 的每个请求都使用一个 API 版本。使用此 SDK 时，您的请求会使用 SDK 主版本发布时的当前 API 版本，因此您需要通过升级到新的主版本来迁移到新的 API 版本。版本 13.0.0 是首个使用 `2026-10-21` 的版本。有关如何升级，请参阅[迁移到 API 版本 2026-10-21](https://platform.claude.com/docs/zh-CN/api/migration-2026-10-21#upgrade)。

## 其他资源

* [GitHub 仓库](https://github.com/anthropics/anthropic-sdk-csharp)
* [NuGet 包](https://www.nuget.org/packages/Anthropic)
* [C# API 参考](https://platform.claude.com/docs/zh-CN/api/csharp)
* [流式传输消息](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming)
