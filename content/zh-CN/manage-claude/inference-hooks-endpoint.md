---
title: 开发推理钩子集成
url: https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint
description: 构建 AI 安全服务器，用于接收已签名的推理钩子请求、验证这些请求，并返回允许或拒绝的裁决。
---

<Note>
  推理钩子仅面向 Claude Enterprise 组织提供。
</Note>

推理钩子集成是一个 AI 安全服务器：一个由 Anthropic 调用的 HTTPS 服务。对于每个受管控的请求，您的服务器会收到一个携带对话记录的已签名 `POST`，并以允许或拒绝的 “verdict”（裁决）作为响应。开启[文件检查](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-file-checks)后，它会以相同方式接收文件帧。本页记录了构建该服务器所需的协议：请求和裁决的模式、签名验证以及运行契约。

要启用推理钩子并将其指向您的端点，请参阅[配置推理钩子](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration)。要了解推理钩子是什么以及何时使用它们，请参阅[推理钩子概述](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks)。

## 完成第一次裁决往返

最小的可用集成是一个读取每个请求并允许它的服务器。运行以下任一服务器，并通过公共 `https://` URL 将其暴露出去。例如，将其部署在您控制的主机上、置于终止 TLS 的反向代理之后，而不是使用反向隧道服务（请参阅[接收请求](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#receive-a-request)）。然后请您的管理员[将其设置为端点并测试连接](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration)。**测试连接**的结果会报告您的服务器返回的允许裁决。

<CodeGroup exclude="shell">
  ```python Python
  # 运行方式：python server.py
  from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer


  class VerdictHandler(BaseHTTPRequestHandler):
      protocol_version = "HTTP/1.1"  # keep the connection open between verdicts

      def do_POST(self):
          # 读取并丢弃请求体；转录内容可能达数兆字节。
          self.rfile.read(int(self.headers.get("Content-Length", 0)))
          verdict = b'{"action": "allow"}'
          self.send_response(200)
          self.send_header("Content-Type", "application/json")
          self.send_header("Content-Length", str(len(verdict)))
          self.end_headers()
          self.wfile.write(verdict)


  ThreadingHTTPServer(("", 8000), VerdictHandler).serve_forever()
  ```

  ```typescript TypeScript
  // 运行方式：node server.ts
  import { createServer } from "node:http";

  createServer((request, response) => {
    // 在响应之前先读取完请求体；转录内容可能有数兆字节。
    request.resume();
    request.on("end", () => {
      response.writeHead(200, { "Content-Type": "application/json" });
      response.end('{"action": "allow"}');
    });
  }).listen(8000);
  ```

  ```csharp C#
  #:sdk Microsoft.NET.Sdk.Web
  #:property PublishAot=false
  // 运行方式：dotnet run server.cs

  var app = WebApplication.Create();

  app.MapPost("/{**path}", async (HttpRequest request) =>
  {
      // 读取完整个请求体；对话记录可能有数 MB 大小。
      await request.Body.CopyToAsync(Stream.Null);
      return Results.Text("""{"action": "allow"}""", "application/json");
  });

  app.Run("http://0.0.0.0:8000");
  ```

  ```go Go
  // 运行方式：go run server.go
  package main

  import (
  	"io"
  	"log"
  	"net/http"
  )

  func main() {
  	http.HandleFunc("POST /", func(writer http.ResponseWriter, request *http.Request) {
  		// 读取并丢弃响应体以便复用连接；转录内容可能达数兆字节。
  		io.Copy(io.Discard, request.Body)
  		writer.Header().Set("Content-Type", "application/json")
  		writer.Write([]byte(`{"action": "allow"}`))
  	})
  	log.Fatal(http.ListenAndServe(":8000", nil))
  }
  ```

  ```java Java
  // 运行方式：java VerdictServer.java
  import com.sun.net.httpserver.HttpServer;

  void main() throws IOException {
      HttpServer server = HttpServer.create(new InetSocketAddress(8000), 0);
      server.createContext("/", exchange -> {
          // 直接排空请求体而不进行缓冲；转录内容可能达数兆字节。
          exchange.getRequestBody().transferTo(OutputStream.nullOutputStream());
          byte[] verdict = "{\"action\": \"allow\"}".getBytes(StandardCharsets.UTF_8);
          exchange.getResponseHeaders().set("Content-Type", "application/json");
          exchange.sendResponseHeaders(200, verdict.length);
          try (OutputStream responseBody = exchange.getResponseBody()) {
              responseBody.write(verdict);
          }
      });
      server.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
      server.start();
  }
  ```

  ```php PHP
  <?php
  // 运行方式：php -S 0.0.0.0:8000 server.php

  // 读取并丢弃请求体；转录内容可能达数兆字节。
  file_get_contents('php://input');

  http_response_code(200);
  header('Content-Type: application/json');
  echo '{"action": "allow"}';
  ```

  ```ruby Ruby
  # webrick 在 Ruby 3.4 中是普通 gem：运行 gem install webrick，或添加 gem "webrick"。
  # 运行方式：ruby server.rb
  require "webrick"

  server = WEBrick::HTTPServer.new(Port: 8000)
  server.mount_proc("/") do |request, response|
    request.body # Drain the body; transcripts can be megabytes.
    response.status = 200
    response["Content-Type"] = "application/json"
    response.body = '{"action": "allow"}'
  end
  server.start
  ```

  ```rust Rust
  // 运行方式：cargo run
  // 读取完整的请求体；转录内容可能达数 MB。
  async fn verdict(_body: Bytes) -> Json<Value> {
      Json(json!({ "action": "allow" }))
  }

  #[tokio::main]
  async fn main() -> std::io::Result<()> {
      let app = Router::new()
          .fallback(post(verdict))
          .layer(DefaultBodyLimit::max(64 * 1024 * 1024));
      let listener = TcpListener::bind("0.0.0.0:8000").await?;
      axum::serve(listener, app).await
  }
  ```
</CodeGroup>

<Note>
  这些服务器接受所有请求，包括未签名的请求。在强制执行之前，请添加[签名验证](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#verify-the-signature)。
</Note>

## 接收请求

Anthropic 会向您的管理员配置的 URL 发送一个 HTTPS `POST`。整个配置的 URL 就是端点：没有固定的路径后缀，因此可以选择任何适合您服务器的路径。

请将您的 AI 安全服务器托管在 Anthropic 能够访问的位置：一个位于公网可路由主机上、使用 443 端口的 `https://` URL。私有地址、环回地址和运营商级 NAT 地址范围会在连接时被拒绝。服务器必须拥有可通过公共 CA 信任存储验证的证书，并且必须在不重定向的情况下作出响应。主机必须具有 IPv4 地址，即使主机同时拥有 IPv6 地址，Anthropic 也会使用 IPv4 地址；主机为 `localhost` 或 IPv6 地址的 URL 会被拒绝。配置的 URL 必须是最终目标。不支持反向隧道主机（ngrok 及类似的隧道服务）：Anthropic 的网络策略会阻止它们。请将您的服务器托管在您控制的域名上。[配置推理钩子](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration)介绍了管理员如何设置和测试该 URL。

每个请求都携带以下固定标头，以及您的管理员配置的任何[自定义请求标头](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration)，并且一旦您的组织拥有签名密钥，还会携带[验证签名](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#verify-the-signature)中描述的 `webhook-*` 签名标头：

| 标头 | 值 |
| ----- | ----- |
| `Content-Type` | `application/json` |
| `User-Agent` | `anthropic-dlp/1` |
| `Accept-Encoding` | `identity` |

共有三种 hook 事件，通过顶层 `type` 字段加以区分。提示帧会在每个受管控的推理请求开始推理之前发送一次。在开启了 **Validate tool calls（验证工具调用）** 的组织中，当模型响应包含工具调用时，会在任何工具调用运行之前发送工具调用帧。在开启了 **Check files** 的组织中，对于文件检查所覆盖的文件，会在该文件被存储之前发送[文件帧](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#the-file-frame)。在每种情况下，Anthropic 都会等待，直到您的 AI 安全服务器作出响应或裁决超时。一个组织可能接收某些帧而不接收其他帧，因此不要假设您会收到每一种帧。

## 提示帧

请求正文是一个包含以下字段的 JSON 对象：

| 字段 | 类型 | 描述 |
| ----- | ----- | ----- |
| `type` | string | 钩子事件：`"prompt"`、`"tool_call"`（请参阅[工具调用帧](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#the-tool-call-frame)）或 `"file"`（请参阅[文件帧](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#the-file-frame)）。请妥善处理无法识别的值（请参阅[向前兼容性](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#forward-compatibility)）。 |
| `request_id` | string | 每个帧的不透明标识符，用于关联。等于 `webhook-id` 标头。 |
| `tenant_id` | string 或 null | 请求所属组织的不透明标识符。 |
| `actor` | object | 请求所归属的主体，按 `type` 区分（`"user"`；关于新值，请参阅[向前兼容性](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#forward-compatibility)）。它包含用户的 `id`、`email_address` 和 `groups`（请参阅[用户群组](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#user-groups)），其中每一项都可以为 null。`id` 是一个带标签的标识符，例如 `user_01AbCd...`，对于同一账户在各请求之间保持稳定。 |
| `source` | object | 请求的来源：Claude 产品（`application`）和应用程序类型（`client`）。请参阅 [Source 值](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#source-values)。 |
| `messages` | array | 截至当前模型调用的对话记录。请参阅[内容块](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#content-blocks)。 |
| `session_id` | string 或 null | 不透明的对话标识符（如存在）。不要解析它。对于 Claude Code，它是一个尽力而为的、由客户端声明的会话标识符。 |
| `model` | string 或 null | 此请求的公开模型标识符（如可用）。 |
| `metadata` | object | 保留的扩展映射，键和值均为字符串，目前发送为空。不要对其有任何要求，并容忍它的缺失、它的存在以及出现的任何键。 |

请求正文示例：

```json
{
  "type": "prompt",
  "request_id": "req_abc123",
  "tenant_id": "11111111-1111-1111-1111-111111111111",
  "actor": {
    "type": "user",
    "id": "user_01AbCdEfGhIjKlMnOpQrStUv",
    "email_address": "alice@example.com",
    "groups": [{ "name": "Finance" }]
  },
  "source": {
    "application": "claude-ai",
    "client": "web"
  },
  "session_id": "22222222-2222-2222-2222-222222222222",
  "model": "claude-sonnet-4-5",
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "Summarize the attached report."
        },
        {
          "type": "attachment",
          "file_name": "q2-report.txt",
          "media_type": "text/plain",
          "size_bytes": null,
          "text": "Q2 revenue grew 14% quarter over quarter..."
        }
      ]
    }
  ],
  "metadata": {}
}
```

### 用户群组

`actor.groups` 列出用户所属的[群组](https://platform.claude.com/docs/zh-CN/manage-claude/user-management#groups-and-roles)，无论这些群组是在 claude.ai 中创建的，还是由您的身份提供商预配的。请处理以下每种情况：

* **对象列表：** 每个对象给出一个群组的 `name`。
* **空列表：** 用户不属于任何群组。
* **Null 或缺失：** 群组未知。对于每个 `actor.id` 为 null 的请求（例如连接测试以及许多来自 Claude Tag 的请求），都应预料到这种情况。当 Anthropic 无法查找群组时也会发生这种情况。不要将其视为空列表，并为此情况给您的服务器设定默认策略。

两个群组可以具有相同的名称，并且名称可以更改。匹配某个名称的规则适用于具有该名称的每个群组，并且在群组被重命名后不再适用于该群组。

### 内容块

`messages` 中的每个条目都有一个值为 `user` 或 `assistant` 的 `role`（工具结果出现在 `user` 角色下，与公开的 Messages API 内容模型一致），以及一个按 `type` 区分的块组成的 `content` 数组：

| 块 `type` | 字段 |
| ----- | ----- |
| `text` | `text`：文本内容。 |
| `tool_use` | `id`：对应工具结果所引用的标识符。`tool_name`：工具的名称。`input`：模型传递给工具的参数。`tool_info`：仅出现在工具调用帧中（其他地方省略，绝不为 `null`），是一个说明由谁运行或提供该工具的对象；请参阅[工具调用帧](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#the-tool-call-frame)。 |
| `tool_result` | `content`：工具的文本输出，各部分以换行符连接；图像等二进制部分会被占位标记替换，且绝不会发送原始字节。`is_error`：工具调用是否失败。`tool_name`：工具的名称，以便策略可以根据工具身份进行判断，而无需交叉引用先前的块。`tool_use_id`：匹配的 `tool_use` 块的 `id`。 |
| `attachment` | `file_name`：原始文件名或路径。`media_type`：附件的媒体类型。`size_bytes`：原始文件的大小。`text`：附件的文本内容（如可用），例如提取的文档文本、音频转录或链接元数据。提示帧绝不包含原始附件字节。 |

除 `type`、`text` 块的 `text` 以及 `tool_result` 块的 `content` 和 `is_error` 之外，当值未知时，上述任何字段都可能为 `null`；例如，图像会以 `attachment` 块的形式到达，其 `file_name` 和 `text` 均为 `null`。

`type` 无法识别的块是向前兼容的新增内容。它唯一保证的字段是 `type`；您的策略可以检查存在的任何其他字段，但不得因为无法识别的类型而拒绝请求。

### 对话记录包含的内容

对话记录是截至当前模型调用的对话：消息文本、工具调用及其结果、提取的附件文本以及先前的轮次。它绝不包含系统提示、工具定义、Claude 的隐藏推理或原始文件字节。只有[文件帧](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#the-file-frame)可以包含文件的字节。如果 Claude 只获得附件的文件路径，则对话记录仅包含工具从该文件返回的文本。

文档文本可能出现在 `attachment`、`text` 或 `tool_result` 块中，因此请检查全部三种块。关于不会发送的内容，请参阅[推理钩子的当前限制](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks#current-limitations)。

如果某一轮次的每个块都被排除，则该轮次会被完全省略，因此不要假设 user 和 assistant 严格交替。

借助[异步工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools)，应用程序可以立即响应工具调用，并在对话已经越过该调用之后再发送工具的输出。这些内容都会以 `tool_result` 块的形式到达，因此多个块可能具有相同的 `tool_use_id`。API 可以向对话记录中添加供 Claude 阅读的简短文本（请参阅[API 添加的文本](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#text-that-the-api-adds)）。例如结果中的标题，以及后续输出每一行的前缀。依赖行首或跨越多行的规则可能会漏掉这些输出。请尽可能在行内进行匹配。

对话记录在发送时不会被截断，因此包含大型附件的长对话会产生很大的请求体。实际上，模型的"context window"（上下文窗口）会将请求体限制在约 10 MB 以内，但协议允许最大 64 MiB。一些常见的默认值要小得多，包括 nginx `client_max_body_size` 的 1 MB 和 Express `express.json()` 的 100 kB，而被拒绝的请求体会被计为 webhook 失败，因此在**允许请求**失败处理模式下，超大的提示会在未经检查的情况下到达模型。

### Source 值

`source.application` 指明 Claude 产品，`source.client` 指明使用该产品的应用程序类型。例如，Claude Code 可以在命令行工具或桌面应用中使用。

`source.application` 是一个开放字符串，而不是封闭枚举。常见值包括 `claude-ai`、`claude-code` 和 `cowork`；[连接测试](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration)和自动熔断器[恢复检查](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#circuit-breaker)使用 `config-test`。可能会出现新的值，您的服务器不得因为无法识别某个值而拒绝请求。

在提示帧和工具调用帧中，`source.client` 通常描述在对话中发送用户最新消息的应用程序。在文件帧中，它描述上传该文件的应用程序。它具有以下值之一：

| `source.client` | 含义 |
| ----- | ----- |
| `"mobile"` | 手机或平板电脑上的应用程序。 |
| `"desktop"` | 桌面应用程序。 |
| `"web"` | 浏览器中的页面，包括手机浏览器。 |
| `"cli"` | 命令行工具。 |
| `"ide"` | 代码编辑器扩展。 |
| `null` 或缺失 | 应用程序未知或不属于上述任何一种。 |

在针对 `source.client` 编写规则时，请考虑以下情况：

* **对于任何应用程序（包括移动应用），该值都可能为 `null` 或缺失。** 对于连接测试、脚本和定时运行，该值也可能为 `null` 或缺失。请为 `null` 或缺失的值给您的服务器设定默认策略。
* **可能会出现新的值。** 请将您无法识别的值视为 `null`。
* **用户可以通过手机控制其计算机上的会话。** 此时该值可能是计算机的值，例如 `"cli"`。

请将 `source.application` 和 `source.client` 视为建议性的路由元数据，而不是信任边界。两者都可能取决于应用程序对自身的报告，而 Anthropic 不会对此进行验证。不要仅凭它们做出安全关键的策略决定。

## 工具调用帧

当 Claude 产生工具调用时，Anthropic 会发送一个列出这些调用的工具调用帧。一个裁决覆盖整个帧：您无法允许部分工具调用而拒绝其他调用。该帧发送到与提示帧相同的端点，具有相同的标头、签名和顶层字段。Claude 在代码执行工具中运行的代码也可以发起工具调用。Anthropic 会在这些调用运行之前，以单独的工具调用帧发送它们。

某些工具调用可能会被省略，而仅包含此类调用的响应不会产生工具调用帧。请参阅[推理钩子概述中的可用性](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks#availability)。

该帧与提示帧有三点不同：

* `type` 为 `"tool_call"`。
* `messages` 仅包含最新的消息，即 Claude 刚刚生成的 `assistant` 消息：其中包含所有 `text` 块，以及帧中列出的每个工具调用对应的一个 `tool_use` 块，顺序与模型生成它们的顺序一致。之前的对话被省略，因为在该次模型调用之前发送的提示帧已携带了它们。请读取 `messages` 的最后一个条目，因为协议以后可能会在它之前添加更早的消息。
* 每个 `tool_use` 块都携带一个 `tool_info` 对象，说明由谁运行或提供该工具。

在设置了 `session_id` 的情况下，它在两种帧上是相同的。工具调用帧有自己的 `request_id`，与提示帧的一样是不透明的。

该帧包含每个调用的参数，而不是其结果。只有当结果在后续提示帧中被发回给 Claude 时，结果才会到达您的服务器，通常位于 `tool_result` 块中。在 Claude Code 和 Cowork 中，在 Claude 处理其他事情时到达的结果可能改为出现在 `user` 消息的 `text` 块中。某些结果会被占位标记替换或被省略。

### `tool_info` 告诉您什么

`tool_info` 说明的是由谁运行或提供该工具，而不是该工具能够访问什么。只有 `type` 出现在每个工具上。不适用或未知的字段会被省略，绝不为 `null`，因此 `tool_info` 可以仅为 `{"type": "client"}`。

| 字段 | 存在于 | 描述 |
| ----- | ----- | ----- |
| `type` | 每个工具 | 下表中的值之一。可能会出现新的值。对于您无法识别的值，请返回裁决而不是错误。不要期望它附带任何其他字段。 |
| `tool_type` | 每个平台工具和部分客户端工具 | 由 Anthropic 定义的工具的版本化类型，例如 `web_search_20250305`。请精确匹配；不要从中解析名称或日期。 |
| `toolset_name` | 部分工具 | 该工具所属的服务器或工具组的名称。它不是稳定的标识符。 |
| `origin` | 部分第三方工具 | 服务器 URL 的协议、主机和非默认端口。它可以是私有或本地地址，包括 `localhost`。缺少 `origin` 表示未知，而不是安全。 |
| `verified_origin` | 每个具有 `origin` 的工具 | 仅当 Anthropic 自己连接到该服务器时为 `true`。`false` 仅表示 Anthropic 尚未确认该来源。 |

`type` 为以下值之一：

| 值 | 含义 |
| ----- | ----- |
| `"platform"` | Claude API 在处理请求时运行该工具。 |
| `"application"` | Anthropic 作为发起请求的应用程序的一部分运行该工具。 |
| `"third_party"` | 该工具位于 Anthropic 已知的服务器上，例如连接器或 MCP 服务器。这并不意味着 Anthropic 已审查过该服务器。 |
| `"client"` | 任何其他工具，通常是调用 Claude 的应用程序所运行的工具。 |

MCP 服务器上某个工具的 `tool_use` 块示例：

```json
{
  "type": "tool_use",
  "id": "toolu_01GhIjKlMnOpQrStUvWxYzAb",
  "tool_name": "crm_search",
  "input": {
    "query": "accounts renewing in Q4"
  },
  "tool_info": {
    "type": "third_party",
    "toolset_name": "crm",
    "origin": "https://mcp.crm.example.com",
    "verified_origin": true
  }
}
```

### 编写持续有效的规则

协议定义了本页上的字段。它并未定义给定工具会附带哪些值。工具的 `tool_name`、`input` 字段和 `tool_info` 值可能因 Claude 产品和对话而异，并且可能随时间变化。以下做法可以让您的规则持续有效：

* **扫描整个 `input` 以查找敏感内容。** 无论工具如何标注，这都有效。
* **只要任一值匹配就拒绝。** 需要多个值同时匹配的规则，会在其中某个值不同或缺失时放行该调用。
* **不要仅凭名称或 `tool_info.type` 就允许。** 其他工具可能具有相同的值。只有 `verified_origin` 设置为 `true` 的 `origin` 才能确认服务器的地址。
* **为不匹配任何规则的调用选择裁决。** 请预料到会出现您未见过的名称。
* **根据您自己的流量检查您的规则。** 记录您收到的 `tool_name` 和 `tool_info` 值，并定期审查它们。

## 文件帧

当成员上传[文件检查](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-file-checks)所覆盖的文件时，Anthropic 会在该文件被存储或到达 Claude 之前发送一个文件帧。该帧发送到与其他帧相同的端点，具有相同的标头和签名，并由一个裁决决定该次上传。文件检查处于 beta 阶段，只有开启了**Check files**的组织才会收到文件帧。**测试连接**不会发送文件帧。

它与提示帧有以下不同：

* `type` 为 `"file"`。
* 它有一个 `file` 对象，没有 `messages` 或 `model`。
* `session_id` 是应用程序发送的对话标识符，在没有会话的情况下为 `null`。它不能证明该对话存在或属于该成员，因此不要基于它制定规则。

`file` 对象具有以下字段：

| 字段 | 类型 | 描述 |
| ----- | ----- | ----- |
| `file_name` | string | 调用方提供的名称，或上传路径代为设置的名称。较长的名称可能会被截断，通常会保留扩展名，因此不要依赖扩展名之前的最后几个字符。 |
| `media_type` | string | 尽力而为：尽可能从文件的字节中读取，否则为调用方声明的类型。当两者都无法给出类型时为 `application/octet-stream`。 |
| `size_bytes` | integer 或 null | 文件的大小。它可能是调用方报告的值；当 Anthropic 在发送该帧时不知道大小时为 `null`。 |
| `sensitivity_labels` | object | Anthropic 查找标签时发现的内容。始终存在。请参阅[敏感度标签](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#file-frame-sensitivity-labels)。 |
| `content` | object | 文件本身，或其未被发送的原因。始终存在。请参阅[文件内容](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#file-frame-content)。 |

**Send file content**关闭时的请求正文示例：

```json
{
  "type": "file",
  "request_id": "req_def456",
  "tenant_id": "11111111-1111-1111-1111-111111111111",
  "session_id": "22222222-2222-2222-2222-222222222222",
  "actor": {
    "type": "user",
    "id": "user_01AbCdEfGhIjKlMnOpQrStUv",
    "email_address": "alice@example.com",
    "groups": [{ "name": "Finance" }]
  },
  "source": {
    "application": "claude-ai",
    "client": "web"
  },
  "metadata": {},
  "file": {
    "file_name": "q2-report.docx",
    "media_type": "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
    "size_bytes": 48213,
    "sensitivity_labels": {
      "type": "found",
      "labels": [
        {
          "type": "mip",
          "label_id": "33333333-3333-3333-3333-333333333333",
          "entra_tenant_id": "44444444-4444-4444-4444-444444444444"
        }
      ]
    },
    "content": {
      "type": "not_sent",
      "reason": "not_enabled"
    }
  }
}
```

### Microsoft Purview 敏感度标签（MIP 标签）

`sensitivity_labels` 的 `type` 为 `found`、`unreadable`、`not_applicable` 或 `not_checked`。`found` 会添加 `labels`，即一个包含 0 到 16 个标签的列表。`unreadable` 和 `not_checked` 会添加 `reason`。

| `type` | 含义 | `reason` 值 |
| ----- | ----- | ----- |
| `found` | `labels` 列出最多 16 个标签，没有固定顺序。空列表表示 Anthropic 未找到任何标签。 | 无 `reason` 字段 |
| `unreadable` | 该文件可以包含标签，但由于文件本身的原因，Anthropic 无法读取标签。 | `encrypted`、`legacy_binary`、`damaged`、`too_large` 或 `null` |
| `not_applicable` | Anthropic 不会从此类文件（例如图像或文本文件）中读取标签。 | 无 `reason` 字段 |
| `not_checked` | Anthropic 没有读取标签，或读取未完成。 | `time_limit`、`failed`、`not_supported` 或 `null` |

每个 `reason` 的含义如下：

| 原因 | 含义 |
| ----- | ----- |
| `encrypted` | 文件已加密或受权限保护。并非每个此类文件都会给出此原因。 |
| `legacy_binary` | 文件采用较旧的二进制 Office 格式，且无法读取任何标签。具有可读标签的旧文件会得到 `found`。 |
| `damaged` | 文件已损坏。 |
| `too_large` | 文件的标签数据或保存它的结构超出了读取所允许的范围。这与您的文件大小限制无关。 |
| `time_limit` | 读取超时。Anthropic 会等待标签 1 秒。 |
| `failed` | 读取失败、Anthropic 跳过了读取，或 Anthropic 无法依赖其结果。 |
| `not_supported` | 上传路径不读取标签。 |
| `null` | 没有其他原因适用。 |

[在不发送文件内容的情况下检查 Microsoft Purview 敏感度标签（MIP 标签）](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#check-labels-only)说明了在规则中需要考虑的事项。

`type` 为 `mip` 的标签具有以下字段：

| 字段 | 类型 | 描述 |
| ----- | ----- | ----- |
| `type` | string | `"mip"`，即 Microsoft Purview 信息保护标签。 |
| `label_id` | string | 标签的 GUID，小写，不带花括号。 |
| `entra_tenant_id` | string 或 null | 标签所指定租户的 GUID，格式相同。当它并未以 GUID 形式恰好指定一个租户时为 `null`。 |

### 文件内容

`content` 为以下之一：

| `type` | 字段 |
| ----- | ----- |
| `base64` | `data`：上传路径所接收到的完整文件，采用 base64 编码（RFC 4648 第 4 节，带填充）。 |
| `not_sent` | `reason`：如果上传路径不发送内容则为 `not_supported`，如果您的组织未开启内容发送则为 `not_enabled`，如果两者都不适用则为 `null`。 |

`sensitivity_labels` 不取决于 `content` 是否包含文件。对于 `not_sent`，请根据帧的其余部分，按您自己的策略作出决定。要仅根据标签作出决定，请参阅[在不发送文件内容的情况下检查 Microsoft Purview 敏感度标签（MIP 标签）](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#check-labels-only)。

### 请求大小

任何类型的帧都绝不会超过 64 MiB。在所有者开启**Send file content**之前，您的服务器必须能够接受最大达到该限制的请求体。否则，所有者必须调低**Largest file size (MB)**，使文件帧保持在您的服务器可接受的范围内。带有内容的帧比文件大约大三分之一，因此在默认大小限制为 30 MiB 的情况下，它可能达到约 40 MiB。调低该限制不会使提示帧变小。请求不会被压缩。不带内容的文件帧很小。

许多服务器的默认限制要低得多，如[对话记录包含的内容](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#what-the-transcript-contains)所述。被拒绝的文件帧属于 [webhook 失败](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#webhook-failures)，因此在**允许请求**模式下，该文件会在未经检查的情况下继续进行，而您的服务器返回的 HTTP `413` 与其他任何失败一样都是失败。在影子模式之外，这些失败会计入[熔断器](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#circuit-breaker)，而一旦触发，提示检查也会停止。

### 将文件帧视为不可信

* 调用方可以选择 `file_name`，并且可以影响 `media_type` 和 `size_bytes`。它们都不一定与文件相符。Anthropic 也可能清理或缩短 `file_name`。
* `data` 中的文件是调用方发送的内容，未经检查。它可能格式错误，或被构造为危害解析器。
* `sensitivity_labels` 报告的是文件自身所声明的内容。标签只是文件中的文本，因此任何能够编辑该文件的人都可以更改或删除标签。
* `actor`、`file_name` 和 `content` 可能包含个人数据。请勿将它们写入通用日志。

### 帧与文件

不要将帧数当作文件数。同一个文件可能多次到达您的服务器，分别位于不同的帧中，每个帧都有自己的 `request_id` 和自己的裁决。例如，成员在聊天或项目中附加的一个文档可能产生两个帧，且没有任何信息将它们关联起来。同一文件的新一次上传也是一个新帧。请仅根据帧所包含的内容作出每个裁决，以便同一文件得到相同的结果。

当一次上传替换已存储的文件时，`file_name` 是已存储文件的名称，而 `file` 的其余部分描述的是新文件。帧中没有任何信息可以区分替换与新上传。

并非每个文件都会到达您的服务器。Anthropic 可能会在不发送帧的情况下拒绝文件（例如超过您大小限制的文件），也可能在没有帧的情况下让文件继续进行（例如文件检查未覆盖的文件）。如果 Anthropic 需要发送内容但无法读取该文件，它不会发送帧，而由您的**失败处理**设置决定该文件的处理方式。

## 返回裁决

对于两种结果，均以 HTTP 200 和 JSON 裁决正文响应；由 `action` 字段区分。要允许请求：

```json
{
  "action": "allow"
}
```

要拒绝请求：

```json
{
  "action": "deny",
  "deny_reason": "This prompt appears to contain customer payment card data, which your organization's policy does not allow.",
  "reference_id": "scan_01HXPT4R9V"
}
```

| 字段 | 约束 | 语义 |
| ----- | ----- | ----- |
| `action` | `"allow"` 或 `"deny"`；必填 | `allow` 让推理或文件继续进行；`deny` 拒绝推理或文件。 |
| `deny_reason` | string 或 null；最多 500 个字符，更长的值会被截断 | 当 `action` 为 `deny` 时向最终用户显示，但在文件帧上可能无法传达给他们；在 `allow` 时被忽略。 |
| `reference_id` | string 或 null；最多 50 个字符，取自 `[A-Za-z0-9._:/-]` | 您自己为此次评估设定的标识符。它会记录在该拒绝的 `inference_hooks_request_denied` [合规活动](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)中，且绝不会向最终用户显示。请保持其不透明：不包含请求内容，也不包含个人数据。 |

拒绝绝不会因格式问题而被丢弃：超长的 `deny_reason` 会被截断，格式错误的 `reference_id` 会被静默丢弃，而 `action` 仍会被执行。

反之则不成立。除带有可解析裁决的 HTTP 200 之外的任何响应都是 webhook 失败，此时将应用您组织的[失败处理](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration)设置而非裁决。特别是：

* 不要用错误状态码来表示拒绝。非 200 响应是失败，而不是拒绝。
* 除 `allow` 或 `deny` 之外的任何 `action` 值都被视为 webhook 失败。

Anthropic 最多读取响应体的 64 KiB，且响应体必须是未压缩的。不会跟随重定向，Cookie 会被忽略。裁决体中的未知字段会被忽略，因此您可以在此处记录的字段之外返回更丰富的对象。

工具调用帧使用相同的裁决体，本节中的每条规则都原样适用于它。`allow` 允许工具调用运行，响应继续；`deny` 会阻止所有工具调用，并以与被拒绝的提示相同的错误结束响应，其中包括您的 `deny_reason`。在第一个工具调用之前已经传递的文本不会被撤回。

文件帧也使用相同的裁决体。`allow` 允许文件继续进行。`deny` 拒绝该次上传：Anthropic 不会存储该文件，也不会将该副本传递给 Claude。拒绝可能无法阻止应用程序自行读取并随消息发送的文本；请参阅[文件检查不覆盖的内容](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-file-checks#what-a-file-check-doesnt-cover)。与其他帧不同，`deny_reason` 可能无法传达给成员；请参阅[文件检查的工作原理](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-file-checks#how-a-file-check-works)。

## 验证签名

请求按照 [Standard Webhooks](https://www.standardwebhooks.com/) 规范进行签名，使用三个标头。Anthropic 以小写形式发送标头名称，而代理可以自由更改其大小写，因此请以不区分大小写的方式查找它们。

| 标头 | 内容 |
| ----- | ----- |
| `webhook-id` | 此次投递的唯一标识符。等于正文的 `request_id`。将其用作幂等键，并作为签名载荷的第一个组成部分。 |
| `webhook-timestamp` | 请求签名时的 Unix 时间（以秒为单位），表示为十进制字符串。拒绝与您服务器时钟相差超过 5 分钟（无论哪个方向）的时间戳。 |
| `webhook-signature` | 一个或多个以空格分隔的 `v1,<base64>` 值，每个值都是对 `{webhook-id}.{webhook-timestamp}.{raw body bytes}` 计算的 HMAC-SHA256。如果任一值与您计算的值匹配，则接受请求，并使用常量时间比较。 |

大多数验证错误由以下两个细节引起：

* **验证原始字节。** 对收到的正文原样计算 HMAC，在任何 JSON 解析或重新编码之前进行。
* **使用标准 base64 解码器解码密钥。** 签名密钥是 `whsec_` 前缀之后的值，使用标准 base64 字母表（`+` 和 `/`）编码，标头中的签名也是如此。只要密钥包含 `+` 或 `/`（大多数情况下都是如此），URL 安全解码器就会得出错误的密钥字节。

一旦您的组织拥有签名密钥，Anthropic 发送的每个请求都会被签名，包括连接测试，因为设置流程会在第一次测试之前生成密钥。[启用推理钩子需要密钥](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration)，因此请拒绝任何未签名的请求。有一个例外：在密钥成为必需之前就已启用推理钩子的组织，会继续发送未签名的请求，直到其管理员生成密钥为止。请仅在管理员确认密钥已存在之前接受未签名的请求，之后则予以拒绝。

[轮换密钥](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#rotate-your-signing-secret)是立即切换的，但使用先前密钥签名的请求在之后大约一分钟内仍可能到达，外加任何已在传输中的请求。请让您的 AI 安全服务器在切换期间同时接受两个密钥的签名，以免这些滞后的请求被拒绝。

以下示例是服务器实现：AI 安全服务器是一个长期运行的 HTTPS 服务，而不是一次性请求。如果某种语言的标准库提供 HMAC，则示例不使用其他任何库。[Standard Webhooks](https://www.standardwebhooks.com/) 项目也为大多数语言发布了验证库。

<CodeGroup exclude="shell">
  ```python Python
  import base64
  import hashlib
  import hmac
  import time

  TOLERANCE_SECONDS = 300


  def verify(secret: str, headers: dict[str, str], body: bytes) -> bool:
      """Return True if the body was signed by Anthropic for this organization.

      Anthropic sends header names in lowercase, but proxies are free to
      re-case them, so normalize the lookup to lowercase.
      """
      lowercased = {name.lower(): value for name, value in headers.items()}
      try:
          message_id = lowercased["webhook-id"]
          timestamp = lowercased["webhook-timestamp"]
          signatures = lowercased["webhook-signature"]
      except KeyError:
          return False  # unsigned request: not from Anthropic

      try:
          signed_at = int(timestamp)
      except ValueError:
          return False
      if abs(time.time() - signed_at) > TOLERANCE_SECONDS:
          return False  # replayed, or the clocks disagree

      try:
          key = base64.b64decode(secret.removeprefix("whsec_"), validate=True)
      except ValueError:
          return False  # misconfigured secret: reject rather than crash
      if not key:
          return False  # empty key: anyone could forge a signature

      payload = f"{message_id}.{timestamp}.".encode() + body
      expected = b"v1," + base64.b64encode(
          hmac.new(key, payload, hashlib.sha256).digest()
      )

      # 比较字节：对 str 使用 compare_digest 时，非 ASCII 输入会引发异常。
      return any(
          hmac.compare_digest(expected, candidate.encode())
          for candidate in signatures.split()
      )
  ```

  ```typescript TypeScript
  import { createHmac, timingSafeEqual } from "node:crypto";
  import type { IncomingHttpHeaders } from "node:http";

  const TOLERANCE_SECONDS = 300;

  /**
   * Returns true if the body was signed by Anthropic for this organization.
   *
   * Node lowercases incoming header names, matching how Anthropic sends
   * them, so look them up in lowercase.
   */
  export function verify(secret: string, headers: IncomingHttpHeaders, body: Buffer): boolean {
    const messageId = headers["webhook-id"];
    const timestamp = headers["webhook-timestamp"];
    const signatures = headers["webhook-signature"];
    if (
      typeof messageId !== "string" ||
      typeof timestamp !== "string" ||
      typeof signatures !== "string"
    ) {
      return false; // unsigned request: not from Anthropic
    }

    const signedAt = Number(timestamp);
    if (
      !Number.isFinite(signedAt) ||
      Math.abs(Date.now() / 1000 - signedAt) > TOLERANCE_SECONDS
    ) {
      return false; // replayed, or the clocks disagree
    }

    const key = Buffer.from(secret.replace(/^whsec_/, ""), "base64");
    if (key.length === 0) {
      return false; // empty key: anyone could forge a signature
    }

    const payload = Buffer.concat([Buffer.from(`${messageId}.${timestamp}.`), body]);
    const expected = Buffer.from(
      "v1," + createHmac("sha256", key).update(payload).digest("base64")
    );

    return signatures.split(" ").some((candidate) => {
      const candidateBytes = Buffer.from(candidate);
      return (
        candidateBytes.length === expected.length && timingSafeEqual(candidateBytes, expected)
      );
    });
  }
  ```

  ```csharp C#
  using System.Security.Cryptography;
  using System.Text;

  static class InferenceHooks
  {
      private const int ToleranceSeconds = 300;

      /// <summary>
      /// 如果正文由 Anthropic 为此组织签名，则返回 true。
      /// Anthropic 以小写形式发送标头名称，但代理可以自由地
      /// 更改其大小写，因此匹配时应不区分大小写。
      /// </summary>
      public static bool Verify(string secret, IReadOnlyDictionary<string, string> headers, byte[] body)
      {
          // 如果代理传递了仅大小写不同的重复名称，TryAdd 会保留第一个值；
          // 而复制构造函数则会因此抛出异常。
          var lookup = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase);
          foreach (var (name, value) in headers)
          {
              lookup.TryAdd(name, value);
          }

          if (!lookup.TryGetValue("webhook-id", out var messageId) ||
              !lookup.TryGetValue("webhook-timestamp", out var timestamp) ||
              !lookup.TryGetValue("webhook-signature", out var signatures))
          {
              return false; // unsigned request: not from Anthropic
          }

          if (!long.TryParse(timestamp, out var signedAt) ||
              Math.Abs(DateTimeOffset.UtcNow.ToUnixTimeSeconds() - signedAt) > ToleranceSeconds)
          {
              return false; // replayed, or the clocks disagree
          }

          // 使用标准 base64 字母表：URL 安全解码器会推导出错误的密钥字节。
          var encodedKey = secret.StartsWith("whsec_") ? secret["whsec_".Length..] : secret;
          byte[] key;
          try
          {
              key = Convert.FromBase64String(encodedKey);
          }
          catch (FormatException)
          {
              return false; // misconfigured secret: reject rather than crash
          }
          if (key.Length == 0)
          {
              return false; // empty key: anyone could forge a signature
          }

          byte[] payload = [.. Encoding.UTF8.GetBytes($"{messageId}.{timestamp}."), .. body];
          var expected = Encoding.UTF8.GetBytes(
              "v1," + Convert.ToBase64String(HMACSHA256.HashData(key, payload)));

          // FixedTimeEquals 为常量时间比较，长度不匹配时返回 false。
          return signatures.Split(' ', StringSplitOptions.RemoveEmptyEntries).Any(candidate =>
              CryptographicOperations.FixedTimeEquals(Encoding.UTF8.GetBytes(candidate), expected));
      }
  }
  ```

  ```go Go
  package hooks

  import (
  	"crypto/hmac"
  	"crypto/sha256"
  	"encoding/base64"
  	"net/http"
  	"strconv"
  	"strings"
  	"time"
  )

  const toleranceSeconds = 300

  // verify 报告 body 是否由 Anthropic 为此组织签名。
  // net/http 在查找时会规范化标头名称，因此大小写不同的名称仍能匹配。
  func verify(secret string, header http.Header, body []byte) bool {
  	messageID := header.Get("webhook-id")
  	timestamp := header.Get("webhook-timestamp")
  	signatures := header.Get("webhook-signature")
  	if messageID == "" || timestamp == "" || signatures == "" {
  		return false // unsigned request: not from Anthropic
  	}

  	signedAt, err := strconv.ParseInt(timestamp, 10, 64)
  	if err != nil {
  		return false
  	}
  	age := time.Now().Unix() - signedAt
  	if age > toleranceSeconds || age < -toleranceSeconds {
  		return false // replayed, or the clocks disagree
  	}

  	// 使用标准 base64 字母表：URL 安全的解码器会推导出错误的密钥字节。
  	key, err := base64.StdEncoding.DecodeString(strings.TrimPrefix(secret, "whsec_"))
  	if err != nil {
  		return false
  	}
  	if len(key) == 0 {
  		return false // empty key: anyone could forge a signature
  	}

  	mac := hmac.New(sha256.New, key)
  	mac.Write([]byte(messageID + "." + timestamp + "."))
  	mac.Write(body)
  	expected := "v1," + base64.StdEncoding.EncodeToString(mac.Sum(nil))

  	for _, candidate := range strings.Fields(signatures) {
  		if hmac.Equal([]byte(candidate), []byte(expected)) { // constant-time
  			return true
  		}
  	}
  	return false
  }
  ```

  ```java Java
  import java.nio.charset.StandardCharsets;
  import java.security.GeneralSecurityException;
  import java.security.MessageDigest;
  import java.time.Instant;
  import java.util.Base64;
  import java.util.HashMap;
  import java.util.Locale;
  import java.util.Map;
  import javax.crypto.Mac;
  import javax.crypto.spec.SecretKeySpec;

  public final class InferenceHookVerifier {
      private static final long TOLERANCE_SECONDS = 300;

      /**
       * Returns true if the body was signed by Anthropic for this organization.
       *
       * <p>Anthropic sends header names in lowercase, but proxies are free to
       * re-case them, so normalize the lookup to lowercase.
       */
      public static boolean verify(String secret, Map<String, String> headers, byte[] body) {
          Map<String, String> lowercased = new HashMap<>();
          headers.forEach((name, value) -> lowercased.put(name.toLowerCase(Locale.ROOT), value));

          String messageId = lowercased.get("webhook-id");
          String timestamp = lowercased.get("webhook-timestamp");
          String signatures = lowercased.get("webhook-signature");
          if (messageId == null || timestamp == null || signatures == null) {
              return false; // unsigned request: not from Anthropic
          }

          long signedAt;
          try {
              signedAt = Long.parseLong(timestamp);
          } catch (NumberFormatException _) {
              return false;
          }
          if (Math.abs(Instant.now().getEpochSecond() - signedAt) > TOLERANCE_SECONDS) {
              return false; // replayed, or the clocks disagree
          }

          // 标准 base64 字母表：URL 安全的解码器会推导出错误的密钥字节。
          byte[] key;
          try {
              key = Base64.getDecoder().decode(
                  secret.startsWith("whsec_") ? secret.substring("whsec_".length()) : secret);
          } catch (IllegalArgumentException _) {
              return false; // misconfigured secret: reject rather than crash
          }

          byte[] expected;
          try {
              Mac mac = Mac.getInstance("HmacSHA256");
              mac.init(new SecretKeySpec(key, "HmacSHA256"));
              mac.update((messageId + "." + timestamp + ".").getBytes(StandardCharsets.UTF_8));
              expected = ("v1," + Base64.getEncoder().encodeToString(mac.doFinal(body)))
                  .getBytes(StandardCharsets.UTF_8);
          } catch (GeneralSecurityException impossible) {
              // 每个 JVM 都自带 HmacSHA256，因此这在运行时永远不会触发。
              throw new IllegalStateException(impossible);
          }

          for (String candidate : signatures.split(" ")) {
              if (MessageDigest.isEqual(candidate.getBytes(StandardCharsets.UTF_8), expected)) {
                  return true; // MessageDigest.isEqual is constant-time
              }
          }
          return false;
      }
  }
  ```

  ```php PHP
  const TOLERANCE_SECONDS = 300;

  /**
   * Returns true if the body was signed by Anthropic for this organization.
   *
   * Anthropic sends header names in lowercase, but proxies are free to
   * re-case them, so normalize the lookup to lowercase.
   */
  function verify(string $secret, array $headers, string $body): bool
  {
      $lowercased = array_change_key_case($headers, CASE_LOWER);
      $messageId = $lowercased['webhook-id'] ?? null;
      $timestamp = $lowercased['webhook-timestamp'] ?? null;
      $signatures = $lowercased['webhook-signature'] ?? null;
      if ($messageId === null || $timestamp === null || $signatures === null) {
          return false; // unsigned request: not from Anthropic
      }

      $signedAt = filter_var($timestamp, FILTER_VALIDATE_INT);
      if ($signedAt === false || abs(time() - $signedAt) > TOLERANCE_SECONDS) {
          return false; // replayed, or the clocks disagree
      }

      // 标准 base64 字母表：使用 URL 安全解码器会得到错误的密钥字节。
      $encodedKey = str_starts_with($secret, 'whsec_') ? substr($secret, strlen('whsec_')) : $secret;
      $key = base64_decode($encodedKey, strict: true);
      if ($key === false) {
          return false;
      }
      if ($key === '') {
          return false; // empty key: anyone could forge a signature
      }

      $payload = "{$messageId}.{$timestamp}." . $body;
      $expected = 'v1,' . base64_encode(hash_hmac('sha256', $payload, $key, binary: true));

      foreach (explode(' ', $signatures) as $candidate) {
          if (hash_equals($expected, $candidate)) { // constant-time
              return true;
          }
      }
      return false;
  }
  ```

  ```ruby Ruby
  # base64 在 Ruby 3.4 中是 bundled gem：由 Bundler 管理的应用需添加 gem "base64"。
  require "base64"
  require "openssl"

  TOLERANCE_SECONDS = 300

  # 如果请求体是 Anthropic 为此组织签名的，则返回 true。
  #
  # Anthropic 发送的标头名称为小写，但代理可以自由
  # 更改其大小写，因此查找时统一转换为小写。
  def verify(secret, headers, body)
    lowercased = headers.transform_keys(&:downcase)
    message_id = lowercased["webhook-id"]
    timestamp = lowercased["webhook-timestamp"]
    signatures = lowercased["webhook-signature"]
    if message_id.nil? || timestamp.nil? || signatures.nil?
      return false # unsigned request: not from Anthropic
    end

    signed_at = Integer(timestamp, exception: false)
    if signed_at.nil? || (Time.now.to_i - signed_at).abs > TOLERANCE_SECONDS
      return false # replayed, or the clocks disagree
    end

    # 使用标准 base64 字母表：URL 安全的解码器会得出错误的密钥字节。
    begin
      key = Base64.strict_decode64(secret.delete_prefix("whsec_"))
    rescue ArgumentError
      return false # misconfigured secret: reject rather than crash
    end
    return false if key.empty? # empty key: anyone could forge a signature

    # 单独传入请求体，使其编码无需与前缀的编码一致。
    hmac = OpenSSL::HMAC.new(key, "SHA256")
    hmac.update("#{message_id}.#{timestamp}.")
    hmac.update(body)
    expected = "v1," + Base64.strict_encode64(hmac.digest)

    signatures.split(" ").any? do |candidate|
      # fixed_length_secure_compare 在长度不匹配时会抛出异常，因此先检查长度。
      candidate.bytesize == expected.bytesize &&
        OpenSSL.fixed_length_secure_compare(candidate, expected)
    end
  end
  ```

  ```rust Rust
  use std::time::{SystemTime, UNIX_EPOCH};

  use base64::prelude::*;
  use hmac::{Hmac, KeyInit, Mac};
  use http::HeaderMap;
  use sha2::Sha256;

  const TOLERANCE_SECONDS: u64 = 300;

  /// 如果请求体是由 Anthropic 为该组织签名的，则返回 true。
  fn verify(secret: &str, headers: &HeaderMap, body: &[u8]) -> bool {
      // HeaderMap 查找名称时不区分大小写。
      let header = |name| headers.get(name)?.to_str().ok();
      let (Some(message_id), Some(timestamp), Some(signatures)) = (
          header("webhook-id"),
          header("webhook-timestamp"),
          header("webhook-signature"),
      ) else {
          return false; // unsigned request: not from Anthropic
      };

      let now = SystemTime::now().duration_since(UNIX_EPOCH);
      let (Ok(now), Ok(signed_at)) = (now, timestamp.parse()) else {
          return false;
      };
      if now.as_secs().abs_diff(signed_at) > TOLERANCE_SECONDS {
          return false; // replayed, or the clocks disagree
      }

      let key = match BASE64_STANDARD.decode(secret.trim_prefix("whsec_")) {
          Ok(key) if !key.is_empty() => key,
          _ => return false, // misconfigured secret: reject rather than crash
      };

      let mac = Hmac::<Sha256>::new_from_slice(&key)
          .expect("HMAC takes a key of any length")
          .chain_update(format!("{message_id}.{timestamp}."))
          .chain_update(body);

      // verify_slice() 以恒定时间进行比较。
      signatures
          .split_whitespace()
          .filter_map(|candidate| BASE64_STANDARD.decode(candidate.strip_prefix("v1,")?).ok())
          .any(|signature| mac.clone().verify_slice(&signature).is_ok())
  }
  ```
</CodeGroup>

## 运行语义

### 超时和重试

您的管理员可以将裁决超时设置在 1 到 10,000 毫秒之间（默认为 5,000 毫秒）。该时间预算涵盖整个交换过程：连接、TLS 握手、请求和响应。相同的超时也适用于工具调用帧。文件帧有自己的超时设置，即**File verdict timeout (ms)**：同样为 1 到 10,000 毫秒，默认为 10,000 毫秒。它也涵盖帧的发送，因此在慢速链路上，大型帧可能会超时。

Anthropic 仅在连接尝试失败时重试，且恰好重试一次，延迟 100 毫秒。重试共享相同的超时预算，并携带相同的 `webhook-id` 和相同的签名。一旦您的 AI 安全服务器已响应，该交换绝不会被重试。

### Webhook 失败

超时、非 200 状态码（包括重定向）、无法解析或过大的响应体以及无法访问的端点都属于 webhook 失败。webhook 失败绝不会变成拒绝；相反，您组织的[失败处理](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration)设置将决定受影响的请求或文件是被阻止，还是在未经检查的情况下继续进行。

### 熔断器

可归因于您的 AI 安全服务器的持续 webhook 失败会触发 “circuit breaker”（熔断器），从而停止强制执行：Anthropic 停止联系您的服务器，并对每个请求应用失败处理。

从触发后 3 分钟开始，Anthropic 会检查您的服务器是否已恢复。大约每分钟最多一次，它会向您的服务器发送与**测试连接**相同的合成测试提示（`source.application` 为 `config-test`）。该提示与其他请求一样经过签名，且不包含任何用户内容。请正常响应它。有效的裁决（允许或拒绝）会重置熔断器并恢复强制执行；webhook 失败则会使熔断器保持触发状态，检查将继续进行。即使您的服务器只处理文件，也要响应该提示。所有者可以随时重新开启**强制执行裁定**。所有者的配置更改会停止自动检查；请参阅[配置推理钩子中的熔断器](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#circuit-breaker)。

提示帧、工具调用帧和文件帧共享一个熔断器，其中任一方的失败都会计入其中。因此，失败的文件帧可能会停止所有检查，包括对提示和工具调用的检查。来自**测试连接**的测试提示不计入其中。

每次触发都会在[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)中记录为一个 `inference_hooks_circuit_breaker_tripped` 活动，每次触发对应一个活动。在熔断器处于触发状态期间，不会记录任何针对单个请求的推理钩子活动，因此触发活动是活动源中关于触发时段的唯一记录。

### 延迟

强制执行会将您的 AI 安全服务器的往返时间添加到您组织中每个受管控请求的 “latency”（延迟）中。开启 **Validate tool calls** 后，产生工具调用帧的响应也会等待其裁决，在影子模式下同样如此。开启文件检查后，每次受检查的上传也会等待其裁决，在影子模式下同样如此。请保持裁决快速，并在向大型组织推出之前对您的服务器进行负载测试。

### 源 IP 地址

发往您的 AI 安全服务器的请求源自 `160.79.104.0/21` 或 `153.61.216.0/21`，这是 Anthropic 公布的[出站 IP 范围](https://platform.claude.com/docs/zh-CN/api/ip-addresses#outbound-ip-addresses)的一部分。请将这些地址块加入允许列表，而不是同一页面上的入站范围，后者并不涵盖所有这些地址块。允许列表可以缩小您服务器的暴露面，但它不能替代签名验证：这些地址块承载的 Anthropic 出口流量不仅限于推理钩子。

## 向前兼容性

该协议在不破坏正确编写的服务器的前提下演进。您的服务器必须忽略：

* 帧中任何位置的未知字段。`input` 中的工具参数不是协议字段，因此扫描时不要跳过它们。
* `metadata` 中未知的键。
* 新的 `source.application` 值。
* 新的 `source.client` 值。请将其视为 `null`。
* 新的 `actor.type` 值。`actor` 是按 `type` 区分的联合类型，`"user"` 是目前发送的唯一种类；未来的种类仅保证 `type` 存在。
* `type` 无法识别的内容块。
* `type` 无法识别的 `sensitivity_labels` 或 `content` 对象。请将前者视为 `not_checked`，将后者视为 `not_sent`。
* `type` 无法识别的标签。只有 `type` 保证存在。
* 您无法识别的 `reason` 值。请将其视为 `null`。
* `role` 不是 `user` 或 `assistant` 的消息，后续修订可能会添加此类消息。

绝不要因为无法识别的块类型或字段而拒绝请求；读取您已知的字段并跳过其余部分。

新事件类型的帧是您的服务器无法通过跳过字段来处理的新增内容：该请求仍然需要裁决。当顶级 `type` 是您无法识别的值时，请返回允许裁决而不是错误状态码；错误响应属于 [webhook 失败](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#webhook-failures)，而持续的失败会触发[熔断器](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#circuit-breaker)。

允许未知帧的服务器在您为文件帧添加规则之前会允许所有文件，因此请在所有者开启**Check files**之前更新您的服务器。

## 设计您的集成

生产环境的 AI 安全服务器除了线路协议之外还需要做出一些设计选择。

**基于 `webhook-id` 去重。** `webhook-id` 标头对每次投递都是唯一的，等于请求体的 `request_id`，并且连接失败后的重试会复用它，因此它可以用作幂等键。如果您记录裁决，请以它作为记录的键。

**记录裁决并关联拒绝。** 存储您返回的每个裁决及其 `reference_id`。每次拒绝都会记录为一个 `inference_hooks_request_denied` 合规活动，其中携带您的服务器返回的 `reference_id`，因此您可以将[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)中的拒绝与您自己系统中的匹配记录关联起来。

**使用始终允许的服务器进行归档。** 要实时捕获对话记录而不对其进行管控，请无条件返回 `{"action": "allow"}`，并在响应后持久化该帧。这是轮询 [Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api) 的一种基于推送的替代方案，而在持久化之前先作出响应可以使您的往返时间不进入用户的关键路径。

**为最终用户编写 `deny_reason`。** 您返回的文本就是用户在其请求被阻止时看到的内容，截断为 500 个字符。请告诉他们需要更改什么，例如要删除哪类内容，而不是输出只有您的团队才能解读的扫描器代码。

## 后续步骤

<CardGroup cols={2}>
  <Card title="配置推理钩子" href="https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration">
    启用推理钩子，连接并测试您的端点，并控制强制执行、失败处理和推出。
  </Card>

  <Card title="推理钩子概述" href="https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks">
    推理钩子是什么、裁决往返如何工作以及何时使用它们。
  </Card>
</CardGroup>
