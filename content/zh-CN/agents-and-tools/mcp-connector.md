---
title: MCP 连接器
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector
description: 无需 MCP 客户端，直接从 Messages API 连接到远程 MCP 服务器，并对单个工具进行允许列表、拒绝列表或配置。
featureMetadata:
  status: beta
  betaHeader: mcp-client-2026-11-21
  zdr:
    eligibility: not-eligible
    note: 数据按标准政策保留。
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-mythos-preview
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-haiku-4-5-20251001
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API: beta
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Microsoft Foundry: beta
---

**API 支持**：用法因产品而异。

* **Messages API**：在每个请求中传入 `mcp_servers` 以及 `tools` 中对应的 `mcp_toolset`。
* **Managed Agents**：在智能体上声明 MCP 服务器。每个会话通过引用保管库提供凭据，使密钥不出现在智能体定义中。

Claude 的 “Model Context Protocol”，即 MCP 连接器功能使您无需单独的 MCP 客户端，即可直接从 Messages API 连接到远程 MCP 服务器。

<Note>
  此功能的先前版本（`mcp-client-2025-04-04`）已弃用。请参阅[已弃用版本：mcp-client-2025-04-04](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#deprecated-version-mcp-client-2025-04-04)。
</Note>

## 主要功能

* **直接 API 集成：** 无需实现 MCP 客户端即可连接到 MCP 服务器
* **工具调用支持：** 通过 Messages API 访问 MCP 工具
* **灵活的工具配置：** 启用所有工具、将特定工具加入允许列表，或将不需要的工具加入拒绝列表
* **按工具配置：** 使用自定义设置配置单个工具
* **OAuth 身份验证：** 支持用于已认证服务器的 OAuth Bearer 令牌
* **多服务器：** 在单个请求中连接到多个 MCP 服务器
* **图像：** [从 MCP 工具获取图像](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#mcp-tool-images)，例如图表和屏幕截图

## Claude 何时使用 MCP 工具

一旦连接了 MCP 服务器，当用户的请求与某个工具所描述的能力相对应时，Claude 就会调用该工具——无论是显式的（"在 Jira 中搜索未解决的 bug"）还是隐式的（在附加了 Jira 服务器的情况下询问"是什么阻碍了发布？"）。

对于有关已连接服务的一般知识性问题，Claude **不会**调用 MCP 工具。在附加了 Notion 服务器的情况下询问"Notion 数据库是如何工作的？"会直接得到回答；而询问"我的 Projects 数据库里有什么？"则会触发该工具。

您可以通过 system prompt（系统提示）来引导 Claude 调用 MCP 工具的积极程度。有关一般指导和示例措辞，请参阅 [Claude 何时使用工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/overview#when-claude-uses-tools)。

## 限制

* 在 [MCP 规范](https://modelcontextprotocol.io/introduction#explore-mcp)的功能集中，目前仅支持[工具调用](https://modelcontextprotocol.io/docs/concepts/tools)。
* 服务器必须通过 HTTP 公开暴露（支持 Streamable HTTP 和 SSE 两种传输方式）。本地 STDIO 服务器无法直接连接。

## 在 Messages API 中使用 MCP 连接器

MCP 连接器使用两个组件：

1. **MCP 服务器定义**（`mcp_servers` 数组）：定义服务器连接详细信息（URL、身份验证）
2. **MCP 工具集**（`tools` 数组）：配置要启用哪些工具以及如何配置它们

### 基本示例

此示例以默认配置启用 MCP 服务器中的所有工具：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Content-Type: application/json" \
    -H "X-API-Key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: mcp-client-2025-11-20" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1000,
      "messages": [{"role": "user", "content": "What tools do you have available?"}],
      "mcp_servers": [
        {
          "type": "url",
          "url": "https://example-server.modelcontextprotocol.io/sse",
          "name": "example-mcp",
          "authorization_token": "YOUR_TOKEN"
        }
      ],
      "tools": [
        {
          "type": "mcp_toolset",
          "mcp_server_name": "example-mcp"
        }
      ]
    }'
  ```

  ```bash CLI
  ant beta:messages create --beta mcp-client-2025-11-20 <<'YAML'
  model: claude-opus-5-6
  max_tokens: 1000
  messages:
    - role: user
      content: What tools do you have available?
  mcp_servers:
    - type: url
      url: https://example-server.modelcontextprotocol.io/sse
      name: example-mcp
      authorization_token: YOUR_TOKEN
  tools:
    - type: mcp_toolset
      mcp_server_name: example-mcp
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.beta.messages.create(
      model="claude-opus-5-6",
      max_tokens=1000,
      messages=[{"role": "user", "content": "What tools do you have available?"}],
      mcp_servers=[
          {
              "type": "url",
              "url": "https://example-server.modelcontextprotocol.io/sse",
              "name": "example-mcp",
              "authorization_token": "YOUR_TOKEN",
          }
      ],
      tools=[{"type": "mcp_toolset", "mcp_server_name": "example-mcp"}],
      betas=["mcp-client-2025-11-20"],
  )

  print(response)
  ```

  ```typescript TypeScript
  const anthropic = new Anthropic();

  const response = await anthropic.beta.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1000,
    messages: [
      {
        role: "user",
        content: "What tools do you have available?"
      }
    ],
    mcp_servers: [
      {
        type: "url",
        url: "https://example-server.modelcontextprotocol.io/sse",
        name: "example-mcp",
        authorization_token: "YOUR_TOKEN"
      }
    ],
    tools: [
      {
        type: "mcp_toolset",
        mcp_server_name: "example-mcp"
      }
    ],
    betas: ["mcp-client-2025-11-20"]
  });

  console.log(response);
  ```

  ```csharp C#
  using Messages = Anthropic.Models.Messages;

  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Messages::Model.ClaudeOpus5_6,
      MaxTokens = 1000,
      Messages = new List<BetaMessageParam>
      {
          new BetaUserMessageParam { Content = "What tools do you have available?" }
      },
      McpServers = new List<BetaRequestMcpServerUrlDefinition>
      {
          new()
          {
              Url = "https://example-server.modelcontextprotocol.io/sse",
              Name = "example-mcp",
              AuthorizationToken = "YOUR_TOKEN"
          }
      },
      Tools = new List<BetaToolUnion>
      {
          new BetaMcpToolset("example-mcp")
      },
      Betas = [AnthropicBeta.McpClient2025_11_20]
  };

  var message = await client.Beta.Messages.Create(parameters);
  Console.WriteLine(message);
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1000,
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("What tools do you have available?")),
  	},
  	MCPServers: []anthropic.BetaRequestMCPServerURLDefinitionParam{
  		{
  			URL:                "https://example-server.modelcontextprotocol.io/sse",
  			Name:               "example-mcp",
  			AuthorizationToken: anthropic.String("YOUR_TOKEN"),
  		},
  	},
  	Tools: []anthropic.BetaToolUnionParam{
  		{OfMCPToolset: &anthropic.BetaMCPToolsetParam{
  			MCPServerName: "example-mcp",
  		}},
  	},
  	Betas: []anthropic.AnthropicBeta{
  		anthropic.AnthropicBetaMCPClient2025_11_20,
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response)
  ```

  ```java Java
  import com.anthropic.models.beta.messages.BetaMcpToolset;
  // ...
  import com.anthropic.models.beta.messages.BetaRequestMcpServerUrlDefinition;
  // ...

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1000L)
          .addUserMessage("What tools do you have available?")
          .addMcpServer(BetaRequestMcpServerUrlDefinition.builder()
              .url("https://example-server.modelcontextprotocol.io/sse")
              .name("example-mcp")
              .authorizationToken("YOUR_TOKEN")
              .build())
          .addTool(BetaMcpToolset.builder()
              .mcpServerName("example-mcp")
              .build())
          .addBeta(AnthropicBeta.MCP_CLIENT_2025_11_20)
          .build();

      BetaMessage response = client.beta().messages().create(params);
      IO.println(response);
  }
  ```

  ```php PHP
  $client = new Client();

  $message = $client->beta->messages->create(
      maxTokens: 1000,
      messages: [
          ['role' => 'user', 'content' => 'What tools do you have available?']
      ],
      model: 'claude-opus-5-6',
      mcpServers: [
          [
              'type' => 'url',
              'url' => 'https://example-server.modelcontextprotocol.io/sse',
              'name' => 'example-mcp',
              'authorization_token' => 'YOUR_TOKEN',
          ],
      ],
      tools: [
          [
              'type' => 'mcp_toolset',
              'mcp_server_name' => 'example-mcp',
          ],
      ],
      betas: ['mcp-client-2025-11-20'],
  );

  echo $message;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.beta.messages.create(
    model: "claude-opus-5-6",
    max_tokens: 1000,
    messages: [
      { role: "user", content: "What tools do you have available?" }
    ],
    mcp_servers: [
      {
        type: "url",
        url: "https://example-server.modelcontextprotocol.io/sse",
        name: "example-mcp",
        authorization_token: "YOUR_TOKEN"
      }
    ],
    tools: [
      {
        type: "mcp_toolset",
        mcp_server_name: "example-mcp"
      }
    ],
    betas: ["mcp-client-2025-11-20"]
  )

  puts response
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::{
          beta::{
              AnthropicBeta,
              messages::{
                  BetaMcpToolset, BetaMessageParam, BetaRequestMcpServerUrlDefinition,
                  MessageCreateParams,
              },
          },
          messages::Model,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let server = BetaRequestMcpServerUrlDefinition::builder()
          .name("example-mcp")
          .url("https://example-server.modelcontextprotocol.io/sse")
          .authorization_token("YOUR_TOKEN")
          .build();
      let question = BetaMessageParam::user("What tools do you have available?");
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(1000)
          .messages([question])
          .add_mcp_server(server)
          .add_tool(BetaMcpToolset::new("example-mcp"))
          .add_beta(AnthropicBeta::McpClient2025_11_20)
          .build();
      let response = client.beta().messages().create(params).await?;
      println!("{response:#?}");
      Ok(())
  }
  ```
</CodeGroup>

## MCP 服务器配置

`mcp_servers` 数组中的每个 MCP 服务器定义连接详细信息：

```json
{
  "type": "url",
  "url": "https://example-server.modelcontextprotocol.io/sse",
  "name": "example-mcp",
  "authorization_token": "YOUR_TOKEN"
}
```

### 字段说明

| 属性 | 类型 | 必填 | 说明 |
| ----- | ----- | ----- | ----- |
| `type` | string | 是 | 目前仅支持 `url`。 |
| `url` | string | 是 | MCP 服务器的 URL。必须以 `https://` 开头。 |
| `name` | string | 是 | 此 MCP 服务器的唯一标识符。必须被 `tools` 数组中恰好一个 [MCP 工具集](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#mcp-toolset-configuration)引用。请参阅[验证规则](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#validation-rules)。 |
| `authorization_token` | string | 否 | MCP 服务器要求时使用的 OAuth 授权令牌。有关如何获取令牌，请参阅[身份验证](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#authentication)。 |

## MCP 工具集配置

MCPToolset 位于 `tools` 数组中，用于配置启用 MCP 服务器中的哪些工具以及应如何配置它们。

### 基本结构

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "example-mcp",
  "default_config": {
    "enabled": true,
    "defer_loading": false
  },
  "configs": {
    "specific_tool_name": {
      "enabled": true,
      "defer_loading": true
    }
  }
}
```

### 字段说明

| 属性 | 类型 | 必填 | 说明 |
| ----- | ----- | ----- | ----- |
| `type` | string | 是 | 必须为 `mcp_toolset`。 |
| `mcp_server_name` | string | 是 | 必须与 `mcp_servers` 数组中定义的服务器名称匹配。 |
| `default_config` | object | 否 | 应用于此工具集中所有工具的默认配置。`configs` 中的单个工具配置会覆盖这些默认值。 |
| `configs` | object | 否 | 按工具的配置覆盖。键为工具名称；值为配置对象。 |
| `cache_control` | object | 否 | 此工具集的[提示缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching)缓存断点配置。 |
| `tools` | array | 否 | 服务器工具列表的固定副本。有关其格式及所需的 beta 标头，请参阅[固定 MCP 服务器的工具列表](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#pin-mcp-tool-list)。 |

### 工具配置选项

每个工具（无论是在 `default_config` 中还是在 `configs` 中配置）都支持以下字段：

| 属性 | 类型 | 默认值 | 说明 |
| ----- | ----- | ----- | ----- |
| `enabled` | boolean | `true` | 此工具是否启用。 |
| `defer_loading` | boolean | `false` | 如果为 true，则工具描述最初不会发送给模型。与[工具搜索工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/tool-search-tool)配合使用。 |

有关 Anthropic 提供的工具的完整目录以及 `defer_loading` 等可选属性，请参阅[工具参考](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/tool-reference)。要在大型工具集中进行搜索，请参阅[工具搜索工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/tool-search-tool)。

### 配置合并

配置值按以下优先级合并（从高到低）：

1. `configs` 中的工具特定设置
2. 工具集级别的 `default_config`
3. 系统默认值

示例：

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "google-calendar-mcp",
  "default_config": {
    "defer_loading": true
  },
  "configs": {
    "search_events": {
      "enabled": false
    }
  }
}
```

结果为：

* `search_events`：`enabled: false`（来自 `configs`），`defer_loading: true`（来自 `default_config`）
* 所有其他工具：`enabled: true`（系统默认值），`defer_loading: true`（来自 `default_config`）

## 常见配置模式

### 以默认配置启用所有工具

此工具集启用服务器中的所有工具：

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "google-calendar-mcp"
}
```

### 允许列表：仅启用特定工具

将 `enabled: false` 设为默认值，然后显式启用特定工具：

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "google-calendar-mcp",
  "default_config": {
    "enabled": false
  },
  "configs": {
    "search_events": {
      "enabled": true
    },
    "create_event": {
      "enabled": true
    }
  }
}
```

### 拒绝列表：禁用特定工具

默认启用所有工具，然后显式禁用不需要的工具。在构建只读助手时，或者当您希望在状态更改之前有人工确认步骤时，建议将写入类或破坏性工具加入拒绝列表：

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "google-calendar-mcp",
  "configs": {
    "delete_all_events": {
      "enabled": false
    },
    "share_calendar_publicly": {
      "enabled": false
    }
  }
}
```

### 混合：带有按工具配置的允许列表

将允许列表与每个工具的自定义配置相结合：

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "google-calendar-mcp",
  "default_config": {
    "enabled": false,
    "defer_loading": true
  },
  "configs": {
    "search_events": {
      "enabled": true,
      "defer_loading": false
    },
    "list_events": {
      "enabled": true
    }
  }
}
```

在此示例中：

* `search_events` 已启用，且 `defer_loading: false`。
* `list_events` 已启用，且 `defer_loading: true`（继承自 `default_config`）。
* 所有其他工具均被禁用。

## 验证规则

API 强制执行以下验证规则：

* **服务器必须存在：** MCPToolset 中的 `mcp_server_name` 必须与 `mcp_servers` 数组中定义的服务器匹配。
* **服务器必须有一个工具集：** `mcp_servers` 中定义的每个 MCP 服务器都必须被恰好一个 MCPToolset 引用。
* **允许未知的工具名称：** 如果 `configs` 中的工具名称在 MCP 服务器上不存在，API 仍会接受，因为服务器的工具可能会发生变化。

在 Claude Opus 5.6 和 Claude Sonnet 5.6 上，API 还会检查服务器名称，包括您发回的 `mcp_tool_use` 块中的名称。它会拒绝为空、过长或包含不受支持字符（例如 `localhost:8080` 中的冒号）的名称。400 响应的[错误代码](https://platform.claude.com/docs/zh-CN/api/errors#error-codes)为 `mcp_server_name_invalid`，其消息会说明相关限制。

为避免此错误，请使用由 ASCII 字母、数字、连字符和下划线组成的简短名称，例如 `example-mcp`。要在进行中的对话里重命名服务器，请按照 [Claude Opus 5.6 迁移指南](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#mcp-server-names)或 [Claude Sonnet 5.6 迁移指南](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#mcp-server-names)操作。

## 响应内容类型

当 Claude 使用 MCP 工具时，响应中会包含以下内容块类型：

### MCP 工具使用块

```json
{
  "type": "mcp_tool_use",
  "id": "mcptoolu_014Q35RayjACSWkSj4X2yov1",
  "name": "echo",
  "server_name": "example-mcp",
  "input": { "param1": "value1", "param2": "value2" }
}
```

### MCP 工具结果块

```json
{
  "type": "mcp_tool_result",
  "tool_use_id": "mcptoolu_014Q35RayjACSWkSj4X2yov1",
  "is_error": false,
  "content": [
    {
      "type": "text",
      "text": "Hello"
    }
  ]
}
```

该块的 `content` 包含 `text` 块，以及在您[从 MCP 工具获取图像](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#mcp-tool-images)时的 `image` 块。

## 选择 MCP beta 标头

您可以通过 [beta 标头](https://platform.claude.com/docs/zh-CN/api/beta-headers)启用 beta 功能：在请求的 `anthropic-beta` HTTP 标头中发送该 beta 的名称。要在一个请求中使用多个 beta 功能，请用逗号分隔它们的名称。

MCP 连接器的 beta 标头以 `mcp-client` 开头，每个标头启用连接器的不同版本。请选择一个[您的平台接受](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#feature-availability)的 MCP beta 标头，并将其与其他功能所需的任何 beta 标头一起发送：

| Beta 标头 | [固定的工具列表](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#pin-mcp-tool-list) | [来自工具的图像](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#mcp-tool-images) |
| ----- | ----- | ----- |
| `mcp-client-2026-11-21` | 是 | 是，但 [API 省略的图像](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#handle-images-that-the-api-leaves-out)除外 |
| `mcp-client-2026-09-15` | 是 | 否 |
| `mcp-client-2025-11-20` | 否 | 否 |

将 `mcp-client-2026-11-21` 与其他 `mcp-client` 标头组合使用的请求会返回 400 错误。

## 固定 MCP 服务器的工具列表（beta）

MCP 服务器可以随时更改其工具。使用 `mcp-client-2026-09-15` 或 `mcp-client-2026-11-21` beta 标头时，API 会记录每个服务器返回的工具列表，您可以将该列表固定。这样，即使服务器的工具发生更改，也不会在对话进行到一半时改变 Claude 接收到的内容。如果未固定的列表发生更改，下一个请求可能无法通过[思考块的前缀检查](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks)，并返回 400 错误。

请只发送一个您的平台接受的 [MCP beta 标头](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#mcp-beta-headers)。

当 API 在生成响应的过程中向 MCP 服务器请求其工具时，响应会以该服务器的 `mcp_tool_listing` 块开头，API 请求过的每个服务器各对应一个块：

```json
{
  "type": "mcp_tool_listing",
  "mcp_server_name": "example-mcp",
  "tools": [
    {
      "name": "echo",
      "description": "Returns the text it receives.",
      "input_schema": {
        "type": "object",
        "properties": { "text": { "type": "string" } },
        "required": ["text"]
      }
    }
  ]
}
```

读取响应时，请检查每个块的 `type`，而不是读取 `content[0]`。

要继续对话，请将助手消息原样发回，并持续发送相同的 beta 标头。之后 API 将使用记录的列表，而不会再次向服务器请求。

要自行固定列表，请将某个块的 `tools` 复制到该服务器 MCPToolset 的 `tools` 字段中。这样 API 就不会向服务器请求其工具，工具集的工具将恰好是这些条目，并应用 `default_config` 和 `configs`：

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "example-mcp",
  "tools": [
    {
      "name": "echo",
      "description": "Returns the text it receives.",
      "input_schema": {
        "type": "object",
        "properties": { "text": { "type": "string" } },
        "required": ["text"]
      }
    }
  ]
}
```

`tools` 中的每个条目包含服务器所列出的工具 `name`（不含服务器名称）、其 `description` 以及其 `input_schema`。

以下示例使用未固定的工具集发送一个请求，将返回的列表复制到工具集的 `tools` 字段中，然后再次发送该请求。第二个响应中没有 `mcp_tool_listing` 块，因为 API 不会向服务器请求：

<CodeGroup>
  ```bash cURL
  # 第一次请求：工具集未固定，因此 API 会向服务器请求
  # 其工具列表，响应以 mcp_tool_listing 块开头。
  curl https://api.anthropic.com/v1/messages \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: mcp-client-2026-09-15" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "mcp_servers": [
        {
          "type": "url",
          "url": "https://example-server.modelcontextprotocol.io/sse",
          "name": "example-mcp",
          "authorization_token": "YOUR_TOKEN"
        }
      ],
      "tools": [
        {
          "type": "mcp_toolset",
          "mcp_server_name": "example-mcp"
        }
      ],
      "messages": [
        {
          "role": "user",
          "content": "What tools do you have available?"
        }
      ]
    }'

  # 固定列表：用该块中的工具替换此工具集中的工具。
  # API 将仅使用这些条目，不会再次向服务器请求其工具，
  # 因此响应中不包含 mcp_tool_listing 块。
  curl https://api.anthropic.com/v1/messages \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: mcp-client-2026-09-15" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "mcp_servers": [
        {
          "type": "url",
          "url": "https://example-server.modelcontextprotocol.io/sse",
          "name": "example-mcp",
          "authorization_token": "YOUR_TOKEN"
        }
      ],
      "tools": [
        {
          "type": "mcp_toolset",
          "mcp_server_name": "example-mcp",
          "tools": [
            {
              "name": "echo",
              "description": "Returns the text it receives.",
              "input_schema": {
                "type": "object",
                "properties": { "text": { "type": "string" } },
                "required": ["text"]
              }
            }
          ]
        }
      ],
      "messages": [
        {
          "role": "user",
          "content": "What tools do you have available?"
        }
      ]
    }'
  ```

  ```bash CLI
  # 第一次请求：工具集未固定，因此 API 会向服务器请求
  # 其工具列表，响应以 mcp_tool_listing 块开头。
  ant beta:messages create --beta mcp-client-2026-09-15 <<'YAML'
  model: claude-opus-5-6
  max_tokens: 1024
  mcp_servers:
    - type: url
      url: https://example-server.modelcontextprotocol.io/sse
      name: example-mcp
      authorization_token: YOUR_TOKEN
  tools:
    - type: mcp_toolset
      mcp_server_name: example-mcp
  messages:
    - role: user
      content: What tools do you have available?
  YAML

  # 固定列表：用该块中的工具替换此工具集中的工具。
  # API 将仅使用这些条目，不会再次向服务器请求其工具，
  # 因此响应中不包含 mcp_tool_listing 块。
  ant beta:messages create --beta mcp-client-2026-09-15 <<'YAML'
  model: claude-opus-5-6
  max_tokens: 1024
  mcp_servers:
    - type: url
      url: https://example-server.modelcontextprotocol.io/sse
      name: example-mcp
      authorization_token: YOUR_TOKEN
  tools:
    - type: mcp_toolset
      mcp_server_name: example-mcp
      tools:
        - name: echo
          description: Returns the text it receives.
          input_schema:
            type: object
            properties:
              text:
                type: string
            required:
              - text
  messages:
    - role: user
      content: What tools do you have available?
  YAML
  ```

  ```python Python
  from anthropic.types.beta import (
      BetaMessageParam,
      BetaRequestMCPServerURLDefinitionParam,
  )

  client = anthropic.Anthropic()

  mcp_servers: list[BetaRequestMCPServerURLDefinitionParam] = [
      {
          "type": "url",
          "url": "https://example-server.modelcontextprotocol.io/sse",
          "name": "example-mcp",
          "authorization_token": "YOUR_TOKEN",
      },
  ]
  messages: list[BetaMessageParam] = [
      {"role": "user", "content": "What tools do you have available?"},
  ]

  # 第一个请求：工具集未固定，因此 API 会向服务器请求
  # 其工具列表，响应以 mcp_tool_listing 块开头。
  first = client.beta.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      betas=["mcp-client-2026-09-15"],
      mcp_servers=mcp_servers,
      tools=[{"type": "mcp_toolset", "mcp_server_name": "example-mcp"}],
      messages=messages,
  )

  listing = next(block for block in first.content if block.type == "mcp_tool_listing")
  print([tool.name for tool in listing.tools])

  # 固定列表：将该块中的工具复制到工具集中。API 会严格使用
  # 这些条目，不会再次询问服务器。
  second = client.beta.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      betas=["mcp-client-2026-09-15"],
      mcp_servers=mcp_servers,
      tools=[
          {
              "type": "mcp_toolset",
              "mcp_server_name": "example-mcp",
              "tools": [
                  {
                      "name": tool.name,
                      "description": tool.description,
                      "input_schema": tool.input_schema,
                  }
                  for tool in listing.tools
              ],
          },
      ],
      messages=messages,
  )

  # 使用已固定的工具集时，响应中不含 mcp_tool_listing 块。
  print([block.type for block in second.content])
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const mcpServers: Anthropic.Beta.BetaRequestMCPServerURLDefinition[] = [
    {
      type: "url",
      url: "https://example-server.modelcontextprotocol.io/sse",
      name: "example-mcp",
      authorization_token: "YOUR_TOKEN"
    }
  ];
  const messages: Anthropic.Beta.BetaMessageParam[] = [
    { role: "user", content: "What tools do you have available?" }
  ];

  // 第一个请求：工具集未固定，因此 API 会向服务器请求
  // 其工具列表，响应以 mcp_tool_listing 块开头。
  const first = await client.beta.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    betas: ["mcp-client-2026-09-15"],
    mcp_servers: mcpServers,
    tools: [{ type: "mcp_toolset", mcp_server_name: "example-mcp" }],
    messages
  });

  const listing = first.content.find((block) => block.type === "mcp_tool_listing");
  if (!listing) {
    throw new Error("The response has no mcp_tool_listing block.");
  }
  console.log(listing.tools.map((tool) => tool.name));

  // 固定列表：将该块中的工具复制到工具集中。API 将完全使用
  // 这些条目，不会再次向服务器请求。
  const second = await client.beta.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    betas: ["mcp-client-2026-09-15"],
    mcp_servers: mcpServers,
    tools: [
      {
        type: "mcp_toolset",
        mcp_server_name: "example-mcp",
        tools: listing.tools
      }
    ],
    messages
  });

  // 使用固定的工具集时，响应中不包含 mcp_tool_listing 块。
  console.log(second.content.map((block) => block.type));
  ```

  ```csharp C#
  using Anthropic.Models.Beta;
  using Anthropic.Models.Beta.Messages;
  using Messages = Anthropic.Models.Messages;

  AnthropicClient client = new();

  List<BetaRequestMcpServerUrlDefinition> mcpServers =
  [
      new()
      {
          Url = "https://example-server.modelcontextprotocol.io/sse",
          Name = "example-mcp",
          AuthorizationToken = "YOUR_TOKEN",
      },
  ];
  List<BetaMessageParam> messages =
  [
      new BetaUserMessageParam { Content = "What tools do you have available?" },
  ];

  // 第一个请求：工具集未固定，因此 API 会向服务器请求
  // 其工具，响应以 mcp_tool_listing 块开头。
  var first = await client.Beta.Messages.Create(new MessageCreateParams
  {
      Model = Messages::Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Betas = [AnthropicBeta.McpClient2026_09_15],
      McpServers = mcpServers,
      Tools = [new BetaMcpToolset("example-mcp")],
      Messages = messages,
  });

  var listing = first.Content
      .Select(block => block.Value)
      .OfType<BetaMcpToolListingBlock>()
      .First();
  Console.WriteLine(string.Join(", ", listing.Tools.Select(tool => tool.Name)));

  // 固定列表：将该块中的工具复制到工具集中。API 将严格使用
  // 这些条目，不会再次向服务器请求。
  var second = await client.Beta.Messages.Create(new MessageCreateParams
  {
      Model = Messages::Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Betas = [AnthropicBeta.McpClient2026_09_15],
      McpServers = mcpServers,
      Tools =
      [
          new BetaMcpToolset("example-mcp")
          {
              Tools =
              [
                  .. listing.Tools.Select(tool => new BetaMcpToolParam
                  {
                      Name = tool.Name,
                      Description = tool.Description,
                      InputSchema = tool.InputSchema,
                  }),
              ],
          },
      ],
      Messages = messages,
  });

  // 使用固定的工具集时，响应中不包含 mcp_tool_listing 块。
  Console.WriteLine(string.Join(", ", second.Content.Select(block => block.Type.Raw())));
  ```

  ```go Go
  client := anthropic.NewClient()

  mcpServers := []anthropic.BetaRequestMCPServerURLDefinitionParam{
  	{
  		URL:                "https://example-server.modelcontextprotocol.io/sse",
  		Name:               "example-mcp",
  		AuthorizationToken: anthropic.String("YOUR_TOKEN"),
  	},
  }
  messages := []anthropic.BetaMessageParam{
  	anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("What tools do you have available?")),
  }

  // 第一个请求：工具集未固定，因此 API 会向服务器请求
  // 其工具列表，响应以 mcp_tool_listing 块开头。
  first, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:      anthropic.ModelClaudeOpus5_6,
  	MaxTokens:  1024,
  	Betas:      []anthropic.AnthropicBeta{anthropic.AnthropicBetaMCPClient2026_09_15},
  	MCPServers: mcpServers,
  	Tools: []anthropic.BetaToolUnionParam{
  		{OfMCPToolset: &anthropic.BetaMCPToolsetParam{MCPServerName: "example-mcp"}},
  	},
  	Messages: messages,
  })
  if err != nil {
  	log.Fatal(err)
  }

  var listing anthropic.BetaMCPToolListingBlock
  for _, block := range first.Content {
  	if listingBlock, ok := block.AsAny().(anthropic.BetaMCPToolListingBlock); ok {
  		listing = listingBlock
  		break
  	}
  }

  // 固定列表：将该块中的工具复制到工具集中。API 会完全使用
  // 这些条目，不会再次向服务器请求。
  var toolNames []string
  var pinnedTools []anthropic.BetaMCPToolParam
  for _, tool := range listing.Tools {
  	toolNames = append(toolNames, tool.Name)
  	pinnedTools = append(pinnedTools, anthropic.BetaMCPToolParam{
  		Name:        tool.Name,
  		Description: anthropic.String(tool.Description),
  		InputSchema: tool.InputSchema,
  	})
  }
  fmt.Println(toolNames)

  second, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:      anthropic.ModelClaudeOpus5_6,
  	MaxTokens:  1024,
  	Betas:      []anthropic.AnthropicBeta{anthropic.AnthropicBetaMCPClient2026_09_15},
  	MCPServers: mcpServers,
  	Tools: []anthropic.BetaToolUnionParam{
  		{OfMCPToolset: &anthropic.BetaMCPToolsetParam{
  			MCPServerName: "example-mcp",
  			Tools:         pinnedTools,
  		}},
  	},
  	Messages: messages,
  })
  if err != nil {
  	log.Fatal(err)
  }

  // 使用已固定的工具集时，响应中不包含 mcp_tool_listing 块。
  var blockTypes []string
  for _, block := range second.Content {
  	blockTypes = append(blockTypes, block.Type)
  }
  fmt.Println(blockTypes)
  ```

  ```java Java
  import com.anthropic.models.beta.AnthropicBeta;
  import com.anthropic.models.beta.messages.BetaMcpTool;
  import com.anthropic.models.beta.messages.BetaMcpToolListingBlock;
  import com.anthropic.models.beta.messages.BetaMcpToolset;
  import com.anthropic.models.beta.messages.BetaMessage;
  import com.anthropic.models.beta.messages.BetaRequestMcpServerUrlDefinition;
  import com.anthropic.models.beta.messages.MessageCreateParams;
  // ...

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      BetaRequestMcpServerUrlDefinition mcpServer = BetaRequestMcpServerUrlDefinition.builder()
          .url("https://example-server.modelcontextprotocol.io/sse")
          .name("example-mcp")
          .authorizationToken("YOUR_TOKEN")
          .build();

      // 第一次请求：工具集未固定，因此 API 会向服务器请求
      // 其工具，响应以 mcp_tool_listing 块开头。
      BetaMessage first = client.beta().messages().create(MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024)
          .addBeta(AnthropicBeta.MCP_CLIENT_2026_09_15)
          .addMcpServer(mcpServer)
          .addTool(BetaMcpToolset.builder()
              .mcpServerName("example-mcp")
              .build())
          .addUserMessage("What tools do you have available?")
          .build());

      BetaMcpToolListingBlock listing = first.content().stream()
          .flatMap(block -> block.mcpToolListing().stream())
          .findFirst()
          .orElseThrow();
      IO.println(listing.tools().stream().map(BetaMcpTool::name).toList());

      // 固定列表：将该块中的工具复制到工具集中。API 将严格使用
      // 这些条目，不会再次向服务器请求。
      BetaMessage second = client.beta().messages().create(MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024)
          .addBeta(AnthropicBeta.MCP_CLIENT_2026_09_15)
          .addMcpServer(mcpServer)
          .addTool(BetaMcpToolset.builder()
              .mcpServerName("example-mcp")
              .tools(listing.tools().stream().map(BetaMcpTool::toParam).toList())
              .build())
          .addUserMessage("What tools do you have available?")
          .build());

      // 使用固定的工具集时，响应中不包含 mcp_tool_listing 块。
      IO.println(second.content().stream()
          .map(block -> block.type().asString())
          .toList());
  }
  ```

  ```php PHP
  use Anthropic\Beta\AnthropicBeta;
  use Anthropic\Beta\Messages\BetaMCPTool;
  use Anthropic\Beta\Messages\BetaMCPToolListingBlock;
  // ...

  $client = new Client();

  $mcpServers = [
      [
          'type' => 'url',
          'url' => 'https://example-server.modelcontextprotocol.io/sse',
          'name' => 'example-mcp',
          'authorization_token' => 'YOUR_TOKEN',
      ],
  ];
  $messages = [['role' => 'user', 'content' => 'What tools do you have available?']];

  // 第一个请求：工具集未固定，因此 API 会向服务器请求
  // 其工具，响应以 mcp_tool_listing 块开头。
  $first = $client->beta->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 1024,
      betas: [AnthropicBeta::MCP_CLIENT_2026_09_15],
      mcpServers: $mcpServers,
      tools: [['type' => 'mcp_toolset', 'mcp_server_name' => 'example-mcp']],
      messages: $messages,
  );

  $listing = array_find($first->content, fn ($block) => $block instanceof BetaMCPToolListingBlock);
  echo json_encode(array_map(fn (BetaMCPTool $tool) => $tool->name, $listing->tools)), PHP_EOL;

  // 固定列表：将该块中的工具复制到工具集中。API 将完全使用
  // 这些条目，不会再次向服务器请求。
  $second = $client->beta->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 1024,
      betas: [AnthropicBeta::MCP_CLIENT_2026_09_15],
      mcpServers: $mcpServers,
      tools: [
          [
              'type' => 'mcp_toolset',
              'mcp_server_name' => 'example-mcp',
              'tools' => array_map(
                  fn (BetaMCPTool $tool) => [
                      'name' => $tool->name,
                      'description' => $tool->description,
                      'input_schema' => $tool->inputSchema,
                  ],
                  $listing->tools,
              ),
          ],
      ],
      messages: $messages,
  );

  // 使用固定的工具集时，响应中不包含 mcp_tool_listing 块。
  echo json_encode(array_map(fn ($block) => $block->type, $second->content)), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  mcp_servers = [
    {
      type: "url",
      url: "https://example-server.modelcontextprotocol.io/sse",
      name: "example-mcp",
      authorization_token: "YOUR_TOKEN"
    }
  ]
  messages = [{ role: "user", content: "What tools do you have available?" }]

  # 第一次请求：工具集未固定，因此 API 会向服务器请求
  # 其工具，响应以 mcp_tool_listing 块开头。
  first = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    betas: [Anthropic::AnthropicBeta::MCP_CLIENT_2026_09_15],
    mcp_servers:,
    tools: [{ type: "mcp_toolset", mcp_server_name: "example-mcp" }],
    messages:
  )

  listing = first.content.find { it.is_a?(Anthropic::Beta::BetaMCPToolListingBlock) }
  puts listing.tools.map(&:name).inspect

  # 固定列表：将该块中的工具复制到工具集中。API 将只使用
  # 这些条目，不会再次向服务器请求。
  second = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    betas: [Anthropic::AnthropicBeta::MCP_CLIENT_2026_09_15],
    mcp_servers:,
    tools: [
      {
        type: "mcp_toolset",
        mcp_server_name: "example-mcp",
        tools: listing.tools.map(&:to_h)
      }
    ],
    messages:
  )

  # 使用固定的工具集时，响应中不含 mcp_tool_listing 块。
  puts second.content.map(&:type).inspect
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::{
          beta::{
              AnthropicBeta,
              messages::{
                  BetaContentBlock, BetaMcpToolParam, BetaMcpToolset, BetaMessageParam,
                  BetaRequestMcpServerUrlDefinition, MessageCreateParams,
              },
          },
          messages::Model,
      },
  };

  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      let client = Client::from_env()?;

      let server = BetaRequestMcpServerUrlDefinition::builder()
          .name("example-mcp")
          .url("https://example-server.modelcontextprotocol.io/sse")
          .authorization_token("YOUR_TOKEN")
          .build();
      let question = BetaMessageParam::user("What tools do you have available?");
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(1024)
          .messages([question])
          .add_beta(AnthropicBeta::McpClient2026_09_15)
          .add_mcp_server(server)
          .add_tool(BetaMcpToolset::new("example-mcp"))
          .build();

      // 第一次请求：工具集未固定，因此 API 会向服务器请求
      // 其工具列表，响应以 mcp_tool_listing 块开头。
      let first = client.beta().messages().create(&params).await?;

      let Some(BetaContentBlock::McpToolListing(listing)) = first.content.into_iter().next() else {
          anyhow::bail!("The response has no mcp_tool_listing block");
      };
      let names: Vec<_> = listing.tools.iter().map(|tool| &tool.name).collect();
      println!("{names:?}");

      // 固定列表：将该块中的工具复制到工具集中。API 将使用
      // 这些条目，不会再次向服务器请求。
      let tools: Vec<_> = listing
          .tools
          .into_iter()
          .map(BetaMcpToolParam::from)
          .collect();
      let params = params.tools([BetaMcpToolset::new("example-mcp").tools(tools)]);
      let second = client.beta().messages().create(params).await?;

      // 工具集固定后，响应中不再包含 mcp_tool_listing 块。
      let kinds: Vec<_> = second.content.iter().map(|block| block.kind()).collect();
      println!("{kinds:?}");
      Ok(())
  }
  ```
</CodeGroup>

如果同时使用 `inline-tools-2026-09-15` beta 标头，您还可以在对话进行中添加 MCP 服务器。请参阅[在对话中途添加 MCP 服务器](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages#add-an-mcp-server-mid-conversation-beta)。

## 从 MCP 工具获取图像（beta）

某些 MCP 工具会返回图像，例如图表或屏幕截图。要获取这些图像，请将 `mcp-client-2026-11-21` 作为您唯一的 [MCP beta 标头](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#mcp-beta-headers)发送。Claude 会接收每张图像，响应中也会包含它，除非 [API 将其省略](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#handle-images-that-the-api-leaves-out)。

<Warning>
  来自 MCP 服务器的图像会在您的代码能够检查之前到达 Claude，并且其中可能包含意在操纵 Claude 的文本。请仅连接您信任的服务器，并参阅[间接提示注入](https://platform.claude.com/docs/zh-CN/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks#indirect-prompt-injection)。
</Warning>

此请求要求生成一张图表。请将 URL 和令牌替换为能够绘制图表的 MCP 服务器的 URL 和令牌：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Content-Type: application/json" \
    -H "X-API-Key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: mcp-client-2026-11-21" \
    -d @- <<'JSON'
  {
    "model": "claude-opus-5-6",
    "max_tokens": 4096,
    "messages": [{"role": "user", "content": "Chart our revenue by quarter."}],
    "mcp_servers": [
      {
        "type": "url",
        "url": "https://example-server.modelcontextprotocol.io/sse",
        "name": "example-mcp",
        "authorization_token": "YOUR_TOKEN"
      }
    ],
    "tools": [
      {
        "type": "mcp_toolset",
        "mcp_server_name": "example-mcp"
      }
    ]
  }
  JSON
  ```

  ```bash CLI
  ant beta:messages create --beta mcp-client-2026-11-21 <<'YAML'
  model: claude-opus-5-6
  max_tokens: 4096
  messages:
    - role: user
      content: Chart our revenue by quarter.
  mcp_servers:
    - type: url
      url: https://example-server.modelcontextprotocol.io/sse
      name: example-mcp
      authorization_token: YOUR_TOKEN
  tools:
    - type: mcp_toolset
      mcp_server_name: example-mcp
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.beta.messages.create(
      model="claude-opus-5-6",
      max_tokens=4096,
      messages=[{"role": "user", "content": "Chart our revenue by quarter."}],
      mcp_servers=[
          {
              "type": "url",
              "url": "https://example-server.modelcontextprotocol.io/sse",
              "name": "example-mcp",
              "authorization_token": "YOUR_TOKEN",
          }
      ],
      tools=[{"type": "mcp_toolset", "mcp_server_name": "example-mcp"}],
      betas=["mcp-client-2026-11-21"],
  )

  print(response)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.beta.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 4096,
    messages: [
      {
        role: "user",
        content: "Chart our revenue by quarter."
      }
    ],
    mcp_servers: [
      {
        type: "url",
        url: "https://example-server.modelcontextprotocol.io/sse",
        name: "example-mcp",
        authorization_token: "YOUR_TOKEN"
      }
    ],
    tools: [
      {
        type: "mcp_toolset",
        mcp_server_name: "example-mcp"
      }
    ],
    betas: ["mcp-client-2026-11-21"]
  });

  console.log(JSON.stringify(response, null, 2));
  ```

  ```csharp C#
  using Anthropic.Models.Beta;
  using Anthropic.Models.Beta.Messages;
  using Messages = Anthropic.Models.Messages;

  AnthropicClient client = new();

  var response = await client.Beta.Messages.Create(new MessageCreateParams
  {
      Model = Messages::Model.ClaudeOpus5_6,
      MaxTokens = 4096,
      Messages = [new BetaUserMessageParam { Content = "Chart our revenue by quarter." }],
      McpServers =
      [
          new()
          {
              Url = "https://example-server.modelcontextprotocol.io/sse",
              Name = "example-mcp",
              AuthorizationToken = "YOUR_TOKEN",
          },
      ],
      Tools = [new BetaMcpToolset("example-mcp")],
      Betas = [AnthropicBeta.McpClient2026_11_21],
  });

  Console.WriteLine(response);
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 4096,
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Chart our revenue by quarter.")),
  	},
  	MCPServers: []anthropic.BetaRequestMCPServerURLDefinitionParam{
  		{
  			URL:                "https://example-server.modelcontextprotocol.io/sse",
  			Name:               "example-mcp",
  			AuthorizationToken: anthropic.String("YOUR_TOKEN"),
  		},
  	},
  	Tools: []anthropic.BetaToolUnionParam{
  		{OfMCPToolset: &anthropic.BetaMCPToolsetParam{
  			MCPServerName: "example-mcp",
  		}},
  	},
  	Betas: []anthropic.AnthropicBeta{anthropic.AnthropicBetaMCPClient2026_11_21},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response.RawJSON())
  ```

  ```java Java
  import com.anthropic.models.beta.AnthropicBeta;
  import com.anthropic.models.beta.messages.BetaMcpToolset;
  // ...
  import com.anthropic.models.beta.messages.BetaRequestMcpServerUrlDefinition;
  // ...

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(4096)
          .addUserMessage("Chart our revenue by quarter.")
          .addMcpServer(BetaRequestMcpServerUrlDefinition.builder()
              .url("https://example-server.modelcontextprotocol.io/sse")
              .name("example-mcp")
              .authorizationToken("YOUR_TOKEN")
              .build())
          .addTool(BetaMcpToolset.builder()
              .mcpServerName("example-mcp")
              .build())
          .addBeta(AnthropicBeta.MCP_CLIENT_2026_11_21)
          .build();

      BetaMessage response = client.beta().messages().create(params);
      IO.println(response);
  }
  ```

  ```php PHP
  use Anthropic\Beta\AnthropicBeta;
  // ...

  $client = new Client();

  $response = $client->beta->messages->create(
      maxTokens: 4096,
      messages: [
          ['role' => 'user', 'content' => 'Chart our revenue by quarter.']
      ],
      model: Model::CLAUDE_OPUS_5_6,
      mcpServers: [
          [
              'type' => 'url',
              'url' => 'https://example-server.modelcontextprotocol.io/sse',
              'name' => 'example-mcp',
              'authorization_token' => 'YOUR_TOKEN',
          ],
      ],
      tools: [
          [
              'type' => 'mcp_toolset',
              'mcp_server_name' => 'example-mcp',
          ],
      ],
      betas: [AnthropicBeta::MCP_CLIENT_2026_11_21],
  );

  echo $response;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 4096,
    messages: [
      { role: "user", content: "Chart our revenue by quarter." }
    ],
    mcp_servers: [
      {
        type: "url",
        url: "https://example-server.modelcontextprotocol.io/sse",
        name: "example-mcp",
        authorization_token: "YOUR_TOKEN"
      }
    ],
    tools: [
      {
        type: "mcp_toolset",
        mcp_server_name: "example-mcp"
      }
    ],
    betas: [Anthropic::AnthropicBeta::MCP_CLIENT_2026_11_21]
  )

  puts response
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::{
          beta::{
              AnthropicBeta,
              messages::{
                  BetaMcpToolset, BetaMessageParam, BetaRequestMcpServerUrlDefinition,
                  MessageCreateParams,
              },
          },
          messages::Model,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let server = BetaRequestMcpServerUrlDefinition::builder()
          .name("example-mcp")
          .url("https://example-server.modelcontextprotocol.io/sse")
          .authorization_token("YOUR_TOKEN")
          .build();
      let question = BetaMessageParam::user("Chart our revenue by quarter.");
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(4096)
          .messages([question])
          .add_mcp_server(server)
          .add_tool(BetaMcpToolset::new("example-mcp"))
          .add_beta(AnthropicBeta::McpClient2026_11_21)
          .build();
      let response = client.beta().messages().create(params).await?;
      println!("{response:#?}");
      Ok(())
  }
  ```
</CodeGroup>

响应可能以 [`mcp_tool_listing` 块](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#pin-mcp-tool-list)开头，因此请按 `type` 查找 `mcp_tool_result` 块。其 `content` 中的每张图像都是一个 base64 `image` 块：

```json
{
  "type": "mcp_tool_result",
  "tool_use_id": "mcptoolu_014Q35RayjACSWkSj4X2yov1",
  "is_error": false,
  "content": [
    {
      "type": "text",
      "text": "Revenue by quarter"
    },
    {
      "type": "image",
      "source": {
        "type": "base64",
        "media_type": "image/png",
        "data": "iVBORw0KGgoAAAANSUhEUgAA..."
      }
    }
  ]
}
```

### 继续包含图像的对话

将助手消息原样发回，并持续发送 `mcp-client-2026-11-21`。如果使用任何其他 `mcp-client` 标头，在 `mcp_tool_result` 块中包含图像的请求会返回 400 错误。

您发回的图像会计入请求的[图像限制](https://platform.claude.com/docs/zh-CN/build-with-claude/vision#image-limits-and-costs)。

### 处理 API 省略的图像

当 API 省略某张图像时，您和 Claude 会在其位置收到一个 `text` 块，并且响应会继续。该块会说明有一张图像被省略，但其措辞可能会变化。在将每个块作为图像读取之前，请先检查其 `type`。

在以下情况下，API 始终会省略图像：

* 请求未发送 `mcp-client-2026-11-21`。
* 工具报告了错误。
* 您使用的是 Claude Mythos Preview 或 Claude 4.7 及更早的模型。
* 您使用的是[托管在 Azure 上](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#hosting-options)的 Microsoft Foundry 部署。

在以下等情况下，API 也可能省略图像：

* 图像是动画、非常小，或采用 JPEG、PNG、GIF 或 WebP 以外的格式。
* 图像过大或数量过多。
* 工具在[回退模型](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback)接管之后返回图像。
* 请求启用了[工具结果清除](https://platform.claude.com/docs/zh-CN/build-with-claude/context-editing#tool-result-clearing)。
* 请求包含 API 识别为健康或金融服务的工具或 MCP 服务器。
* 您的组织或工作区使用了[客户管理的加密密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek)、[访问透明度](https://platform.claude.com/docs/zh-CN/manage-claude/access-transparency) 或[零数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention)。

## 多个 MCP 服务器

您可以通过在 `mcp_servers` 中包含多个服务器定义，并在 `tools` 数组中为每个服务器包含对应的 MCPToolset，来连接到多个 MCP 服务器：

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 1000,
  "messages": [
    {
      "role": "user",
      "content": "Use tools from both mcp-server-1 and mcp-server-2 to complete this task"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://mcp.example1.com/sse",
      "name": "mcp-server-1",
      "authorization_token": "TOKEN1"
    },
    {
      "type": "url",
      "url": "https://mcp.example2.com/sse",
      "name": "mcp-server-2",
      "authorization_token": "TOKEN2"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "mcp-server-1"
    },
    {
      "type": "mcp_toolset",
      "mcp_server_name": "mcp-server-2",
      "default_config": {
        "defer_loading": true
      }
    }
  ]
}
```

当有许多工具可用时，Claude 会根据工具名称和描述进行选择。清晰、具体的工具描述可以提高选择的准确性。对于大型工具集（分布在多个服务器上的数十个工具），请考虑结合[工具搜索工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/tool-search-tool)启用 [`defer_loading`](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#tool-configuration-options)，以便针对每个查询只呈现相关的工具。

## 身份验证

对于需要 OAuth 身份验证的 MCP 服务器，您需要一个访问令牌。MCP 连接器测试版支持在 MCP 服务器定义中传递 `authorization_token` 参数。 请在调用 API 之前完成 OAuth 流程以获取令牌，并根据需要刷新令牌。

### 获取用于测试的访问令牌

MCP inspector 可以引导您完成获取测试用访问令牌的过程。

1. 使用以下命令运行 inspector。您的机器上需要安装 Node.js。

   ```bash
   npx @modelcontextprotocol/inspector
   ```

2. 在左侧边栏中，对于 **Transport type**，选择 **SSE** 或 **Streamable HTTP**。

3. 输入 MCP 服务器的 URL。

4. 在右侧区域，点击 **Need to configure authentication?** 后面的 **Open Auth Settings**。

5. 点击 **Quick OAuth Flow** 并在 OAuth 界面上进行授权。

6. 按照 inspector 中 **OAuth Flow Progress** 部分的步骤操作，并点击 **Continue**，直到到达 **Authentication complete**。

7. 复制 `access_token` 的值。

8. 将其粘贴到 MCP 服务器配置中的 `authorization_token` 字段。

### 使用访问令牌

获取访问令牌后，您可以在 MCP 服务器配置中使用它：

```json
{
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://example-server.modelcontextprotocol.io/sse",
      "name": "authenticated-server",
      "authorization_token": "YOUR_ACCESS_TOKEN_HERE"
    }
  ]
}
```

有关 OAuth 流程的详细说明，请参阅 MCP 规范中的[授权部分](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)。

## 客户端 MCP 辅助函数

如果您自行管理 MCP 客户端连接（例如，使用本地 stdio 服务器、MCP 提示或 MCP 资源），SDK 提供了在 MCP 类型与 Claude API 类型之间进行转换的辅助函数。当您将所用语言的 MCP SDK（例如 [TypeScript MCP SDK](https://github.com/modelcontextprotocol/typescript-sdk)）与 Anthropic SDK 一起使用时，这可以省去手动编写转换代码。

<Note>
  当您拥有可通过 URL 访问的远程服务器且只需要工具支持时，请使用 [`mcp_servers` API 参数](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#using-the-mcp-connector-in-the-messages-api)。当您需要本地服务器、提示、资源，或需要通过基础 SDK 对连接进行更多控制时，请使用客户端辅助函数。
</Note>

### 安装

同时安装 Anthropic SDK 和 MCP SDK：

<Tabs>
  <Tab title="Python">
    MCP 辅助函数包含在 `mcp` extra 中，需要 Python 3.10 或更高版本：

    ```bash
    pip install "anthropic[mcp]"
    ```
  </Tab>

  <Tab title="TypeScript">
    ```bash
    npm install @anthropic-ai/sdk @modelcontextprotocol/sdk
    ```
  </Tab>

  <Tab title="C#">
    辅助函数位于单独的 `Anthropic.Mcp` 包中；MCP 客户端本身来自官方的 [ModelContextProtocol 包](https://www.nuget.org/packages/ModelContextProtocol)：

    ```bash
    dotnet add package Anthropic.Mcp
    dotnet add package ModelContextProtocol
    ```
  </Tab>

  <Tab title="Go">
    辅助函数位于 Go SDK 的 `mcp` 子包中，该子包基于 [MCP Go SDK](https://github.com/modelcontextprotocol/go-sdk) 构建：

    ```bash
    go get github.com/anthropics/anthropic-sdk-go/v2/mcp
    ```
  </Tab>

  <Tab title="Java">
    辅助函数位于单独的 `anthropic-java-mcp` 构件中，需要 Java 17 或更高版本（基础 SDK 支持 Java 8）。请将其与基础 `anthropic-java` 依赖一起添加：

    <Tabs>
      <Tab title="Gradle">
        ```kotlin
        implementation("com.anthropic:anthropic-java:3.27.0")
        implementation("com.anthropic:anthropic-java-mcp:3.27.0")
        ```
      </Tab>

      <Tab title="Maven">
        ```xml
        <dependency>
            <groupId>com.anthropic</groupId>
            <artifactId>anthropic-java</artifactId>
            <version>3.27.0</version>
        </dependency>
        <dependency>
            <groupId>com.anthropic</groupId>
            <artifactId>anthropic-java-mcp</artifactId>
            <version>3.27.0</version>
        </dependency>
        ```
      </Tab>
    </Tabs>
  </Tab>

  <Tab title="PHP">
    辅助函数使用官方的 [MCP PHP SDK](https://packagist.org/packages/mcp/sdk)：

    ```bash
    composer require "anthropic-ai/sdk" "guzzlehttp/guzzle:^7" "mcp/sdk"
    ```
  </Tab>

  <Tab title="Ruby">
    辅助函数使用官方的 [`mcp` gem](https://rubygems.org/gems/mcp)：

    ```bash
    bundle add anthropic mcp
    ```
  </Tab>

  <Tab title="Rust">
    Rust SDK 没有客户端 MCP 辅助函数。要使用远程服务器的工具，请设置 [`mcp_servers` API 参数](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#using-the-mcp-connector-in-the-messages-api)。
  </Tab>
</Tabs>

### 可用的辅助函数

导入适用于您所用语言的辅助函数：

<CodeGroup exclude="shell">
  ```python Python
  from anthropic.lib.tools.mcp import (
      async_mcp_tool,
      mcp_message,
      mcp_resource_to_content,
      mcp_resource_to_file,
  )
  ```

  ```typescript TypeScript
  import {
    mcpTools,
    mcpMessages,
    mcpResourceToContent,
    mcpResourceToFile
  } from "@anthropic-ai/sdk/helpers/beta/mcp";
  ```

  ```csharp C#
  using Anthropic.Helpers.Beta;
  using Anthropic.Helpers.Beta.Mcp;
  ```

  ```go Go
  import (
  	"github.com/anthropics/anthropic-sdk-go/v2/mcp"
  )
  ```

  ```java Java
  import com.anthropic.helpers.McpBetaTool;
  import com.anthropic.mcp.BetaMcp;
  ```

  ```php PHP
  use Anthropic\Lib\Tools\BetaMcp;
  ```

  ```ruby Ruby
  require "anthropic"

  # 这些辅助函数通过 Anthropic::Mcp 模块公开
  ```

  <CodeGroupItem language="Rust">
    Rust SDK 没有客户端 MCP 辅助函数。
  </CodeGroupItem>
</CodeGroup>

| 辅助函数 | 说明 |
| ----- | ----- |
| `async_mcp_tool(tool, mcp_client)` (typescript: `mcpTools(tools, mcpClient)`; csharp: `BetaMcp.ListToolsAsync(mcpClient)`; go: `mcp.NewBetaTools(tools, session)`; java: `BetaMcp.mcpTools(tools, mcpClient)`; php: `BetaMcp::tools($tools, $mcp)`; ruby: `Anthropic::Mcp.tools(tools, mcp_client)`) | 将 MCP 工具转换为 Claude API 工具，以便与 `client.beta.messages.tool_runner()` (typescript: `client.beta.messages.toolRunner()`; java: `client.beta().messages().toolRunner()`; php: `$client->beta->messages->toolRunner()`; csharp: `client.Beta.Messages.ToolRunner()`; go: `client.Beta.Messages.NewToolRunner()`) 一起使用 |
| `mcp_message(message)` (typescript: `mcpMessages(messages)`; csharp: `BetaMcp.Messages(messages)`; go: `mcp.ToMessage(message)`; java: `BetaMcp.mcpMessages(messages)`; php: `BetaMcp::message($message)`; ruby: `Anthropic::Mcp.message(message)`) | 将 MCP 提示消息转换为 Claude API 消息格式 |
| `mcp_resource_to_content(resource)` (typescript: `mcpResourceToContent(resource)`; csharp: `BetaMcp.ResourceToContent(resource)`; go: `mcp.ResourceToBlock(resource)`; java: `BetaMcp.mcpResourceContents(resource)`; php: `BetaMcp::resourceToContent($resource)`; ruby: `Anthropic::Mcp.resource_to_contents(resource)`) | 将 MCP 资源转换为 Claude API 内容块 |
| `mcp_resource_to_file(resource)` (typescript: `mcpResourceToFile(resource)`; csharp: `BetaMcp.ResourceToFile(resource)`; go: `mcp.ResourceToFile(resource)`; java: `BetaMcp.mcpResourceFiles(resource)`; php: `BetaMcp::resourceToFile($resource)`; ruby: `Anthropic::Mcp.resource_to_files(resource)`) | 将 MCP 资源转换为用于上传的文件对象 |

### 使用 MCP 工具

转换 MCP 工具以便与 SDK 的[工具运行器](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/tool-runner)一起使用，该运行器会自动处理工具执行：

<CodeGroup exclude="shell">
  ```python Python
  from anthropic.lib.tools.mcp import async_mcp_tool
  from mcp import ClientSession
  from mcp.client.stdio import StdioServerParameters, stdio_client

  client = AsyncAnthropic()


  async def main() -> None:
      # 连接到 MCP 服务器
      server_params = StdioServerParameters(command="mcp-server")
      async with stdio_client(server_params) as (read, write):
          async with ClientSession(read, write) as mcp_client:
              await mcp_client.initialize()

              # 列出工具并将其转换为 Claude API 格式
              tools_result = await mcp_client.list_tools()
              runner = client.beta.messages.tool_runner(
                  model="claude-opus-5-6",
                  max_tokens=1024,
                  messages=[
                      {"role": "user", "content": "What tools do you have available?"},
                  ],
                  tools=[async_mcp_tool(tool, mcp_client) for tool in tools_result.tools],
              )

              final_message = await runner.until_done()
              print(final_message)


  asyncio.run(main())
  ```

  ```typescript TypeScript
  import {
    mcpTools,
    type MCPCallToolResultLike,
    type MCPClientLike
  } from "@anthropic-ai/sdk/helpers/beta/mcp";
  import { Client } from "@modelcontextprotocol/sdk/client/index.js";
  import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";

  const anthropic = new Anthropic();

  // 连接到 MCP 服务器
  const transport = new StdioClientTransport({ command: "mcp-server", args: [] });
  const mcpClient = new Client({ name: "my-client", version: "1.0.0" });
  await mcpClient.connect(transport);

  // 列出工具并将其转换为 Claude API 格式
  const { tools } = await mcpClient.listTools();

  // MCP SDK 的 callTool 返回类型仍包含一种旧版结果形态，
  // 而 mcpTools 不接受该形态；需收窄类型。待 MCPClientLike 放宽后移除此处理。
  const mcpClientForTools: MCPClientLike = {
    callTool: (params) => mcpClient.callTool(params) as Promise<MCPCallToolResultLike>
  };

  const finalMessage = await anthropic.beta.messages.toolRunner({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "What tools do you have available?" }],
    tools: mcpTools(tools, mcpClientForTools)
  });

  console.log(finalMessage);
  ```

  ```csharp C#
  using Anthropic.Helpers.Beta;
  using Anthropic.Helpers.Beta.Mcp;
  using Anthropic.Models.Beta.Messages;
  using ModelContextProtocol.Client;
  using Messages = Anthropic.Models.Messages;

  var anthropic = new AnthropicClient();

  // 连接到 MCP 服务器
  await using var mcpClient = await McpClient.CreateAsync(
      new StdioClientTransport(new StdioClientTransportOptions { Command = "mcp-server" })
  );

  // 列出工具并将其转换为 Claude API 格式
  var tools = await BetaMcp.ListToolsAsync(mcpClient);
  var runner = anthropic.Beta.Messages.ToolRunner(
      new MessageCreateParams
      {
          Model = Messages::Model.ClaudeOpus5_6,
          MaxTokens = 1024,
          Messages = [new BetaUserMessageParam { Content = "What tools do you have available?" }],
      },
      tools
  );

  var finalMessage = await runner.RunUntilDoneAsync();
  Console.WriteLine(finalMessage);
  ```

  ```go Go
  import (
  	// ...

  	// ...
  	"github.com/anthropics/anthropic-sdk-go/v2/mcp"
  	mcpsdk "github.com/modelcontextprotocol/go-sdk/mcp"
  )

  func main() {
  	client := anthropic.NewClient()
  	ctx := context.Background()

  	// 连接到 MCP 服务器
  	mcpClient := mcpsdk.NewClient(&mcpsdk.Implementation{Name: "my-client", Version: "1.0.0"}, nil)
  	session, err := mcpClient.Connect(ctx, &mcpsdk.CommandTransport{Command: exec.Command("mcp-server")}, nil)
  	if err != nil {
  		log.Fatal(err)
  	}
  	defer session.Close()

  	// 列出工具并将其转换为 Claude API 格式
  	toolsResult, err := session.ListTools(ctx, nil)
  	if err != nil {
  		log.Fatal(err)
  	}
  	betaTools, err := mcp.NewBetaTools(toolsResult.Tools, session)
  	if err != nil {
  		log.Fatal(err)
  	}

  	runner := client.Beta.Messages.NewToolRunner(betaTools, anthropic.BetaToolRunnerParams{
  		BetaMessageNewParams: anthropic.BetaMessageNewParams{
  			Model:     anthropic.ModelClaudeOpus5_6,
  			MaxTokens: 1024,
  			Messages: []anthropic.BetaMessageParam{
  				anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("What tools do you have available?")),
  			},
  		},
  	})

  	finalMessage, err := runner.RunToCompletion(ctx)
  	if err != nil {
  		log.Fatal(err)
  	}
  	fmt.Println(finalMessage.RawJSON())
  }
  ```

  ```java Java
  import com.anthropic.helpers.BetaToolRunner;
  import com.anthropic.helpers.McpBetaTool;
  import com.anthropic.mcp.BetaMcp;
  import com.anthropic.models.beta.messages.BetaMessage;
  import com.anthropic.models.beta.messages.MessageCreateParams;
  import com.anthropic.models.messages.Model;
  import io.modelcontextprotocol.client.McpClient;
  import io.modelcontextprotocol.client.McpSyncClient;
  import io.modelcontextprotocol.client.transport.ServerParameters;
  import io.modelcontextprotocol.client.transport.StdioClientTransport;
  import io.modelcontextprotocol.json.McpJsonDefaults;
  import io.modelcontextprotocol.spec.McpSchema;
  // ...

  void main() throws Exception {
      AnthropicClient anthropic = AnthropicOkHttpClient.fromEnv();

      // 连接到 MCP 服务器
      StdioClientTransport transport = new StdioClientTransport(
          ServerParameters.builder("mcp-server").build(), McpJsonDefaults.getMapper());

      try (McpSyncClient mcpClient = McpClient.sync(transport)
              .clientInfo(new McpSchema.Implementation("my-client", "1.0.0"))
              .build()) {

          mcpClient.initialize();

          // 列出工具并将其转换为 Claude API 格式
          List<McpBetaTool> betaTools = BetaMcp.mcpTools(mcpClient.listTools().tools(), mcpClient);

          MessageCreateParams params = MessageCreateParams.builder()
              .model(Model.CLAUDE_OPUS_5_6)
              .maxTokens(1024L)
              .addUserMessage("What tools do you have available?")
              .addTools(betaTools)
              .build();

          // 运行器为每个助手轮次产出一条消息；最后一条即为最终响应
          BetaToolRunner runner = anthropic.beta().messages().toolRunner(params);
          BetaMessage finalMessage = null;
          for (BetaMessage message : runner) {
              finalMessage = message;
          }
          IO.println(finalMessage);
      }
  }
  ```

  ```php PHP
  use Anthropic\Lib\Tools\BetaMcp;
  use Mcp\Client;
  use Mcp\Client\Transport\HttpTransport;

  $anthropic = new Anthropic();

  // 连接到 MCP 服务器。PHP MCP 客户端通过 HTTP 连接；请将其
  // 指向您服务器的端点。
  $mcp = Client::builder()->build();
  $mcp->connect(new HttpTransport('http://localhost:8000/mcp'));

  // 列出工具并将其转换为 Claude API 所需的格式
  $runner = $anthropic->beta->messages->toolRunner(
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'What tools do you have available?']],
      model: 'claude-opus-5-6',
      tools: BetaMcp::tools($mcp->listTools()->tools, $mcp),
  );

  echo $runner->runUntilDone(), "\n";
  ```

  ```ruby Ruby
  require "mcp"

  anthropic = Anthropic::Client.new

  # 连接到 MCP 服务器
  transport = MCP::Client::Stdio.new(command: "mcp-server")
  mcp_client = MCP::Client.new(transport: transport)
  mcp_client.connect

  # 列出工具并将其转换为 Claude API 格式
  runner = anthropic.beta.messages.tool_runner(
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "What tools do you have available?" }],
    tools: Anthropic::Mcp.tools(mcp_client.tools, mcp_client)
  )

  final_message = runner.run_until_finished.last
  puts final_message
  ```

  <CodeGroupItem language="Rust">
    Rust SDK 没有客户端 MCP 辅助函数。要使用远程服务器的工具，请设置 [`mcp_servers` API 参数](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#using-the-mcp-connector-in-the-messages-api)。
  </CodeGroupItem>
</CodeGroup>

### 使用 MCP 提示

将 MCP 提示消息转换为 Claude API 消息格式：

<CodeGroup exclude="shell">
  ```python Python
  from anthropic.lib.tools.mcp import mcp_message

  prompt = await mcp_client.get_prompt(name="my-prompt")
  response = await client.beta.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[mcp_message(message) for message in prompt.messages],
  )

  print(response)
  ```

  ```typescript TypeScript
  import { mcpMessages } from "@anthropic-ai/sdk/helpers/beta/mcp";

  const { messages } = await mcpClient.getPrompt({ name: "my-prompt" });
  const response = await anthropic.beta.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: mcpMessages(messages)
  });

  console.log(response);
  ```

  ```csharp C#
  var prompt = await mcpClient.GetPromptAsync("my-prompt");
  var response = await anthropic.Beta.Messages.Create(
      new MessageCreateParams
      {
          Model = Messages::Model.ClaudeOpus5_6,
          MaxTokens = 1024,
          Messages = BetaMcp.Messages(prompt.Messages),
      }
  );

  Console.WriteLine(response);
  ```

  ```go Go
  prompt, err := session.GetPrompt(ctx, &mcpsdk.GetPromptParams{Name: "my-prompt"})
  if err != nil {
  	log.Fatal(err)
  }

  messages := make([]anthropic.BetaMessageParam, 0, len(prompt.Messages))
  for _, promptMessage := range prompt.Messages {
  	message, err := mcp.ToMessage(promptMessage)
  	if err != nil {
  		log.Fatal(err)
  	}
  	messages = append(messages, message)
  }

  response, err := client.Beta.Messages.New(ctx, anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages:  messages,
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response.RawJSON())
  ```

  ```java Java
  McpSchema.GetPromptResult prompt = mcpClient.getPrompt(
      new McpSchema.GetPromptRequest("my-prompt", Map.of()));

  BetaMessage response = anthropic.beta().messages().create(MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024L)
      .messages(BetaMcp.mcpMessages(prompt.messages()))
      .build());

  IO.println(response);
  ```

  ```php PHP
  $prompt = $mcp->getPrompt('my-prompt');

  $response = $anthropic->beta->messages->create(
      maxTokens: 1024,
      messages: array_map(BetaMcp::message(...), $prompt->messages),
      model: 'claude-opus-5-6',
  );

  echo $response, "\n";
  ```

  ```ruby Ruby
  prompt = mcp_client.get_prompt(name: "my-prompt")

  response = anthropic.beta.messages.create(
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: prompt["messages"].map { |message| Anthropic::Mcp.message(message) }
  )

  puts response
  ```

  <CodeGroupItem language="Rust">
    Rust SDK 没有客户端 MCP 辅助函数。
  </CodeGroupItem>
</CodeGroup>

### 使用 MCP 资源

将 MCP 资源转换为可包含在消息中的内容块，或转换为用于上传的文件对象：

<CodeGroup exclude="shell">
  ```python Python
  from anthropic.lib.tools.mcp import (
      mcp_resource_to_content,
      mcp_resource_to_file,
  )

  # 作为消息中的内容块
  resource = await mcp_client.read_resource(uri="file:///path/to/doc.txt")
  response = await client.beta.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[
          {
              "role": "user",
              "content": [
                  mcp_resource_to_content(resource),
                  {"type": "text", "text": "Summarize this document"},
              ],
          }
      ],
  )
  print(response)

  # 作为文件上传
  file_resource = await mcp_client.read_resource(
      uri="file:///path/to/data.json",
  )
  uploaded = await client.files.upload(
      file=mcp_resource_to_file(file_resource),
  )
  print(uploaded.id)
  ```

  ```typescript TypeScript
  import { mcpResourceToContent, mcpResourceToFile } from "@anthropic-ai/sdk/helpers/beta/mcp";

  // 作为消息中的内容块
  const resource = await mcpClient.readResource({ uri: "file:///path/to/doc.txt" });
  const response = await anthropic.beta.messages.create({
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
  console.log(response);

  // 作为文件上传
  const fileResource = await mcpClient.readResource({ uri: "file:///path/to/data.json" });
  const uploaded = await anthropic.files.upload({ file: mcpResourceToFile(fileResource) });
  console.log(uploaded.id);
  ```

  ```csharp C#
  // 作为消息中的内容块
  var resource = await mcpClient.ReadResourceAsync("file:///path/to/doc.txt");
  var response = await anthropic.Beta.Messages.Create(
      new MessageCreateParams
      {
          Model = Messages::Model.ClaudeOpus5_6,
          MaxTokens = 1024,
          Messages =
          [
              new BetaUserMessageParam
              {
                  Content = new BetaMessageContentParam(
                      [
                          BetaMcp.ResourceToContent(resource),
                          new BetaTextBlockParam { Text = "Summarize this document" },
                      ]
                  ),
              },
          ],
      }
  );

  Console.WriteLine(response);

  // 作为文件上传
  var fileResource = await mcpClient.ReadResourceAsync("file:///path/to/data.json");
  var (filename, data, mediaType) = BetaMcp.ResourceToFile(fileResource);

  // 显式构建文件部分，以便资源的文件名和 MIME 类型
  // 传递到上传中。
  var file = new BinaryContent { Stream = new MemoryStream(data), FileName = filename };
  if (mediaType is not null)
  {
      file.ContentType = new(mediaType);
  }

  var uploaded = await anthropic.Files.Upload(new FileUploadParams { File = file });
  Console.WriteLine(uploaded.ID);
  ```

  ```go Go
  // 作为消息中的内容块
  resource, err := session.ReadResource(ctx, &mcpsdk.ReadResourceParams{URI: "file:///path/to/doc.txt"})
  if err != nil {
  	log.Fatal(err)
  }
  block, err := mcp.ResourceToBlock(resource)
  if err != nil {
  	log.Fatal(err)
  }

  response, err := client.Beta.Messages.New(ctx, anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(
  			// ResourceToBlock 返回 tool-result 内容联合类型；消息
  			// 内容是单独的联合类型，因此需重新包装共享的变体
  			// （mcp.ToMessage 在内部执行相同操作）。
  			anthropic.BetaContentBlockParamUnion{
  				OfText:     block.OfText,
  				OfImage:    block.OfImage,
  				OfDocument: block.OfDocument,
  			},
  			anthropic.NewBetaTextBlock("Summarize this document"),
  		),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response.RawJSON())

  // 作为文件上传
  fileResult, err := session.ReadResource(ctx, &mcpsdk.ReadResourceParams{URI: "file:///path/to/data.json"})
  if err != nil {
  	log.Fatal(err)
  }
  fileReader, err := mcp.ResourceToFile(fileResult)
  if err != nil {
  	log.Fatal(err)
  }
  uploaded, err := client.Files.Upload(ctx, anthropic.FileUploadParams{File: fileReader})
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(uploaded.ID)
  ```

  ```java Java
  // 作为消息中的内容块
  McpSchema.ReadResourceResult resource = mcpClient.readResource(
      new McpSchema.ReadResourceRequest("file:///path/to/doc.txt"));

  List<BetaContentBlockParam> content =
      new ArrayList<>(BetaMcp.mcpResourceContents(resource));
  content.add(BetaContentBlockParam.ofText(
      BetaTextBlockParam.builder()
          .text("Summarize this document")
          .build()));

  BetaMessage response = anthropic.beta().messages().create(MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024L)
      .addUserMessageOfContentBlockParams(content)
      .build());

  IO.println(response);

  // 作为文件上传
  McpSchema.ReadResourceResult fileResource = mcpClient.readResource(
      new McpSchema.ReadResourceRequest("file:///path/to/data.json"));

  McpResourceFile resourceFile = BetaMcp.mcpResourceFiles(fileResource).getFirst();

  // 显式构建文件部分，以便资源的文件名和 MIME 类型
  // 传递到上传中。
  MultipartField.Builder<InputStream> fileField = MultipartField.<InputStream>builder()
      .value(new ByteArrayInputStream(resourceFile.content()))
      .filename(resourceFile.filename());
  resourceFile.mimeType().ifPresent(fileField::contentType);

  var uploaded = anthropic.files().upload(FileUploadParams.builder()
      .file(fileField.build())
      .build());

  IO.println(uploaded.id());
  ```

  ```php PHP
  // 作为消息中的内容块
  $resource = $mcp->readResource('file:///path/to/doc.txt');

  $response = $anthropic->beta->messages->create(
      maxTokens: 1024,
      messages: [
          [
              'role' => 'user',
              'content' => [
                  BetaMcp::resourceToContent($resource),
                  ['type' => 'text', 'text' => 'Summarize this document'],
              ],
          ],
      ],
      model: 'claude-opus-5-6',
  );

  echo $response, "\n";

  // 作为文件上传
  $fileResource = $mcp->readResource('file:///path/to/data.json');
  $file = $anthropic->files->upload(file: BetaMcp::resourceToFile($fileResource));
  echo $file->id, "\n";
  ```

  ```ruby Ruby
  # 作为消息中的内容块
  resource = mcp_client.read_resource(uri: "file:///path/to/doc.txt")

  response = anthropic.beta.messages.create(
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [
      {
        role: "user",
        content: [
          *Anthropic::Mcp.resource_to_contents(resource),
          { type: "text", text: "Summarize this document" }
        ]
      }
    ]
  )

  puts response

  # 作为文件上传
  file_resource = mcp_client.read_resource(uri: "file:///path/to/data.json")
  file = Anthropic::Mcp.resource_to_files(file_resource).first
  uploaded_file = anthropic.files.upload(file: file)
  puts uploaded_file.id
  ```

  <CodeGroupItem language="Rust">
    Rust SDK 没有客户端 MCP 辅助函数。
  </CodeGroupItem>
</CodeGroup>

### 错误处理

如果某个 MCP 值不受 Claude API 支持，转换函数会以 `UnsupportedMCPValueError` (go: `UnsupportedValueError`; java, csharp: `AnthropicInvalidDataException`) 失败（抛出异常，或在 Go 中作为错误返回）。这可能发生在不受支持的内容类型、MIME 类型或资源链接上（请在转换之前使用您的 MCP 客户端解析资源链接）。

## 批量请求

您可以在 [Message Batches API](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing) 请求中包含 `mcp_servers`。通过 Batches API 进行的 MCP 工具调用与常规 Messages API 请求中的调用定价相同。

## 为您的组织关闭 MCP 连接器

组织管理员可以在 Claude Console 的[**功能**](https://platform.claude.com/settings/capabilities)页面上关闭 **Allow access to the MCP connector**。此设置默认开启，更改最多可能需要一小时才能生效。关闭此设置后：

* 包含 `mcp_servers` 的 Messages API 请求会失败，并返回错误代码 `organization_mcp_servers_disabled`。
* 在消息批处理中，每个包含 `mcp_servers` 的请求都会得到 `errored` 结果。
* 在 Claude Managed Agents 中，[会话无法使用 MCP 服务器](https://platform.claude.com/docs/zh-CN/managed-agents/mcp-connector#when-your-organization-turns-off-the-mcp-connector)。

此设置仅在 Claude API、Claude Platform on AWS 和 Claude Models on Google Cloud (Anthropic managed) 上可用。

此设置不会影响您自行运行的 MCP 客户端。要继续使用 MCP 工具，您可以借助[客户端 MCP 辅助函数](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#client-side-mcp-helpers)运行您自己的客户端。

## 数据保留

MCP 连接器不在 ZDR 安排的覆盖范围内。与 MCP 服务器交换的数据（包括工具定义和执行结果）将根据 Anthropic 的标准数据保留政策进行保留。

## 迁移指南

如果您正在使用已弃用的 `mcp-client-2025-04-04` 测试版标头，请按照本指南迁移到 `mcp-client-2025-11-20`。

### 主要变更

1. **新的 beta 标头：** 从 `mcp-client-2025-04-04` 更改为 `mcp-client-2025-11-20`。
2. **工具配置位置变更：** 工具配置现在以 MCPToolset 对象的形式位于 `tools` 数组中，而不是在 MCP 服务器定义中。
3. **更灵活的配置：** 新模式支持允许列表、拒绝列表和按工具配置。

### 迁移步骤

**之前（已弃用）：**

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 1000,
  "messages": [
    // ...
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://mcp.example.com/sse",
      "name": "example-mcp",
      "authorization_token": "YOUR_TOKEN",
      "tool_configuration": {
        "enabled": true,
        "allowed_tools": ["tool1", "tool2"]
      }
    }
  ]
}
```

**之后（当前）：**

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 1000,
  "messages": [
    // ...
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://mcp.example.com/sse",
      "name": "example-mcp",
      "authorization_token": "YOUR_TOKEN"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "example-mcp",
      "default_config": {
        "enabled": false
      },
      "configs": {
        "tool1": {
          "enabled": true
        },
        "tool2": {
          "enabled": true
        }
      }
    }
  ]
}
```

### 常见迁移模式

| 旧模式 | 新模式 |
| ----- | ----- |
| 无 `tool_configuration`（所有工具均启用） | 不带 `default_config` 或 `configs` 的 MCPToolset |
| `tool_configuration.enabled: false` | 带有 `default_config.enabled: false` 的 MCPToolset |
| `tool_configuration.allowed_tools: [...]` | 带有 `default_config.enabled: false` 并在 `configs` 中启用特定工具的 MCPToolset |

## 已弃用版本：mcp-client-2025-04-04

<Warning>
  此版本已弃用。请使用上文的[迁移指南](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#migration-guide)迁移到 `mcp-client-2025-11-20`。
</Warning>

MCP 连接器的先前版本将工具配置直接包含在 MCP 服务器定义中：

```json
{
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://example-server.modelcontextprotocol.io/sse",
      "name": "example-mcp",
      "authorization_token": "YOUR_TOKEN",
      "tool_configuration": {
        "enabled": true,
        "allowed_tools": ["example_tool_1", "example_tool_2"]
      }
    }
  ]
}
```

### 已弃用字段说明

| 属性 | 类型 | 说明 |
| ----- | ----- | ----- |
| `tool_configuration` | object | **已弃用：** 请改用 `tools` 数组中的 MCPToolset |
| `tool_configuration.enabled` | boolean | **已弃用：** 请使用 MCPToolset 中的 `default_config.enabled` |
| `tool_configuration.allowed_tools` | array | **已弃用：** 请使用 MCPToolset 中带有 `configs` 的允许列表模式 |

## 可用性

MCP 连接器在所有模型上处于 beta 阶段。

### API 支持

* **[Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages)**：在每个请求中传入 `mcp_servers` 以及 `tools` 中对应的 `mcp_toolset`。对于 OAuth 服务器，您需要自行获取和刷新访问令牌，并将其作为 `authorization_token` 传入。
* **[Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)**：在智能体上声明 MCP 服务器。每个会话通过引用保管库提供凭据，使密钥不出现在智能体定义中。

#### Claude API、[Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | [所有模型](https://platform.claude.com/docs/zh-CN/models/overview) |
| [Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) | Beta | 所有模型 |

#### [Microsoft Foundry](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | 所有模型 |

### 所需的 beta 请求头

[Beta 请求头概览](https://platform.claude.com/docs/zh-CN/api/beta-headers)

Beta 请求头让您可以在实验性功能和新模型能力成为标准 API 的一部分之前访问它们。

| 请求头 | API | 云平台 |
| ----- | ----- | ----- |
| `mcp-client-2026-11-21`或`mcp-client-2026-09-15`或`mcp-client-2025-11-20` | [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Claude API、Claude Models on Google Cloud (Anthropic managed) |
| `mcp-client-2026-11-21`或`mcp-client-2025-11-20` | [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Claude Platform on AWS、Microsoft Foundry |

### 数据处理

[数据处理概览](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#feature-eligibility)

| 项目 | 零数据保留 | HIPAA |
| ----- | ----- | ----- |
| 状态 | 不具备资格 | 不具备资格 |
| 详细信息 | 数据按标准政策保留。 [了解更多](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#data-retention) | — |

适用的端点：

* `/v1/messages` 使用 `mcp_servers`
