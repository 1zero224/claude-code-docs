---
title: 权限策略
url: https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies
description: 控制哪些智能体工具调用、MCP 工具调用和自定义工具调用可以运行。
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
  zdr:
    eligibility: not-eligible
    note: 不具备 ZDR 资格，但 Legacy ZDR 下的自托管 Managed Agents 除外。会话是有状态的资源；对话记录会一直保留，直到您将其删除。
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
    Amazon Bedrock:
      availability: beta
      note: 在 Amazon Bedrock 上，如果请求发送的智能体工具集或 MCP 工具集未附带权限策略，则会获得 `auto`，在 `auto` 不可用时获得 `always_ask`。请参阅[权限策略默认值](https://platform.claude.com/docs/zh-CN/managed-agents/amazon-bedrock#permission-policy-defaults)。
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
---

“Permission policy”（权限策略）控制智能体工具集、MCP 工具集和自定义工具中哪些工具调用可以运行。您的应用程序自行运行自定义工具，因此请在运行每次调用之前检查其结果。

在 Amazon Bedrock 上，本页描述的部分内容的工作方式有所不同：请参阅 [Amazon Bedrock 上的 Claude Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/amazon-bedrock)。

## 权限策略类型

大多数工具请使用 `auto`。在 Anthropic 托管的 Claude Managed Agents 上，其检查不收费。

| 策略 | 行为 |
| ----- | ----- |
| `auto` | 服务器决定是允许该调用、拒绝该调用还是询问您。 |
| `always_ask` | 每次调用都会等待您的批准。 |
| `always_allow` | 调用无需检查即可运行。 |

在 API 中，智能体工具集和自定义工具默认为 `always_allow`，MCP 工具集默认为 `always_ask`。

权限策略控制已启用的工具何时运行。若要将某个工具从智能体中完全移除，请改为禁用它。请参阅[禁用特定工具](https://platform.claude.com/docs/zh-CN/managed-agents/tools#disabling-specific-tools)。

## 为工具集设置策略

您在创建智能体时，在智能体的 `tools` (csharp, go: `Tools`) 配置中设置权限策略，之后可以通过[更新智能体](https://platform.claude.com/docs/zh-CN/managed-agents/agent-setup#update-an-agent)来更改它们。正在运行的会话会保留其创建时的工具集配置。更新将应用于之后创建的会话。要更改现有会话的策略，请[更新该会话的工具](https://platform.claude.com/docs/zh-CN/managed-agents/session-operations#updating-the-agent-configuration)。

### 智能体工具集权限

创建智能体时，您可以使用 `default_config.permission_policy` (java, php: `defaultConfig.permissionPolicy`; csharp, go: `DefaultConfig.PermissionPolicy`) 为 `agent_toolset_20260401` 中的每个工具应用策略：

<CodeGroup defaultLanguage="CLI">
  ```bash cURL
  curl -fsSL https://api.anthropic.com/v1/agents \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01" \
    -H "content-type: application/json" \
    -d '{
      "name": "Coding Assistant",
      "model": "claude-opus-5-6",
      "tools": [
        {
          "type": "agent_toolset_20260401",
          "default_config": {
            "permission_policy": {"type": "always_ask"}
          }
        }
      ]
    }'
  ```

  <CodeGroupItem>
    ```bash CLI
    ant apply agent.md
    ```

    <File filename="agent.md">
      ```markdown
      ---
      name: Coding Assistant
      model: claude-opus-5-6
      tools:
        - type: agent_toolset_20260401
          default_config:
            permission_policy:
              type: always_ask
      ---
      ```
    </File>
  </CodeGroupItem>

  ```python Python
  agent = client.beta.agents.create(
      name="Coding Assistant",
      model="claude-opus-5-6",
      tools=[
          {
              "type": "agent_toolset_20260401",
              "default_config": {
                  "permission_policy": {"type": "always_ask"},
              },
          },
      ],
  )
  ```

  ```typescript TypeScript
  const agent = await client.beta.agents.create({
    name: "Coding Assistant",
    model: "claude-opus-5-6",
    tools: [
      {
        type: "agent_toolset_20260401",
        default_config: {
          permission_policy: { type: "always_ask" }
        }
      }
    ]
  });
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Agents;

  var agent = await client.Beta.Agents.Create(new()
  {
      Name = "Coding Assistant",
      Model = BetaManagedAgentsModel.ClaudeOpus5_6,
      Tools =
      [
          new BetaManagedAgentsAgentToolset20260401Params
          {
              DefaultConfig = new()
              {
                  PermissionPolicy = new BetaManagedAgentsAlwaysAskPolicy(),
              },
          },
      ],
  });
  ```

  ```go Go
  agent, err := client.Beta.Agents.New(ctx, anthropic.BetaAgentNewParams{
  	Name: "Coding Assistant",
  	Model: anthropic.BetaManagedAgentsModelConfigParams{
  		ID: anthropic.BetaManagedAgentsModelClaudeOpus5_6,
  	},
  	Tools: []anthropic.BetaAgentNewParamsToolUnion{{
  		OfAgentToolset20260401: &anthropic.BetaManagedAgentsAgentToolset20260401Params{
  			DefaultConfig: anthropic.BetaManagedAgentsAgentToolsetDefaultConfigParams{
  				PermissionPolicy: anthropic.BetaManagedAgentsAgentToolsetDefaultConfigParamsPermissionPolicyUnion{
  					OfAlwaysAsk: &anthropic.BetaManagedAgentsAlwaysAskPolicyParam{},
  				},
  			},
  		},
  	}},
  })
  if err != nil {
  	panic(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.agents.*;

  var agent = client.beta().agents().create(
      AgentCreateParams.builder()
          .name("Coding Assistant")
          .model(BetaManagedAgentsModel.CLAUDE_OPUS_5_6)
          .addTool(
              BetaManagedAgentsAgentToolset20260401Params.builder()
                  .defaultConfig(
                      BetaManagedAgentsAgentToolsetDefaultConfigParams.builder()
                          .permissionPolicy(BetaManagedAgentsAlwaysAskPolicy.builder().build())
                          .build()
                  )
                  .build()
          )
          .build()
  );
  ```

  ```php PHP
  use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolset20260401Params;
  use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolsetDefaultConfigParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsAlwaysAskPolicy;

  $agent = $client->beta->agents->create(
      name: 'Coding Assistant',
      model: 'claude-opus-5-6',
      tools: [
          BetaManagedAgentsAgentToolset20260401Params::with(
              defaultConfig: BetaManagedAgentsAgentToolsetDefaultConfigParams::with(
                  permissionPolicy: BetaManagedAgentsAlwaysAskPolicy::with(),
              ),
          ),
      ],
  );
  ```

  ```ruby Ruby
  agent = client.beta.agents.create(
    name: "Coding Assistant",
    model: "claude-opus-5-6",
    tools: [
      {
        type: "agent_toolset_20260401",
        default_config: {
          permission_policy: {type: "always_ask"}
        }
      }
    ]
  )
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::agents::{
          AgentCreateParams, BetaManagedAgentsAgentToolset20260401Params,
          BetaManagedAgentsAgentToolsetDefaultConfigParams, BetaManagedAgentsModel,
          BetaManagedAgentsPermissionPolicy,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let defaults = BetaManagedAgentsAgentToolsetDefaultConfigParams::new()
          .permission_policy(BetaManagedAgentsPermissionPolicy::always_ask());
      let params = AgentCreateParams::builder()
          .name("Coding Assistant")
          .model(BetaManagedAgentsModel::ClaudeOpus5_6)
          .add_tool(BetaManagedAgentsAgentToolset20260401Params::new().default_config(defaults))
          .build();
      let agent = client.beta().agents().create(params).await?;
      Ok(())
  }
  ```

  ```hcl Terraform
  resource "anthropic_beta_agent" "coding_assistant" {
    name  = "Coding Assistant"
    model = { id = "claude-opus-5-6" }
    tools = [
      {
        agent_toolset_20260401 = {
          default_config = {
            permission_policy = { always_ask = {} }
          }
        }
      },
    ]
  }
  ```
</CodeGroup>

`default_config` (java, php: `defaultConfig`; csharp, go: `DefaultConfig`) 是可选的。如果省略它，智能体工具集将以默认权限策略 `always_allow` 启用。

### MCP 工具集权限

您在 `mcp_toolset` 条目上的 `default_config.permission_policy` (java, php: `defaultConfig.permissionPolicy`; csharp, go: `DefaultConfig.PermissionPolicy`) 中设置的策略涵盖该 MCP 服务器的工具，包括它之后添加的工具。

`mcp_server_name` (java, php: `mcpServerName`; csharp: `McpServerName`; go: `MCPServerName`) 必须与 `mcp_servers` (java, php: `mcpServers`; csharp: `McpServers`; go: `MCPServers`) 数组中某个服务器的 `name` (csharp, go: `Name`) 相匹配。

如果每次调用都必须由人员批准，请使用 `always_ask`，而不是 [`auto` 策略](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#let-the-server-evaluate-each-call-with-auto)，后者可能会在未经批准的情况下运行调用。仅对您信任的 MCP 服务器使用 `always_allow`。

此示例连接一个 GitHub MCP 服务器，并允许其工具无需确认即可运行：

<CodeGroup defaultLanguage="CLI">
  ```bash cURL
  curl -fsSL https://api.anthropic.com/v1/agents \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01" \
    -H "content-type: application/json" \
    -d '{
      "name": "Dev Assistant",
      "model": "claude-opus-5-6",
      "mcp_servers": [
        {"type": "url", "name": "github", "url": "https://mcp.example.com/github"}
      ],
      "tools": [
        {"type": "agent_toolset_20260401"},
        {
          "type": "mcp_toolset",
          "mcp_server_name": "github",
          "default_config": {
            "permission_policy": {"type": "always_allow"}
          }
        }
      ]
    }'
  ```

  <CodeGroupItem>
    ```bash CLI
    ant apply agent.md
    ```

    <File filename="agent.md">
      ```markdown
      ---
      name: Dev Assistant
      model: claude-opus-5-6
      mcp_servers:
        - type: url
          name: github
          url: https://mcp.example.com/github
      tools:
        - type: agent_toolset_20260401
        - type: mcp_toolset
          mcp_server_name: github
          default_config:
            permission_policy:
              type: always_allow
      ---
      ```
    </File>
  </CodeGroupItem>

  ```python Python
  agent = client.beta.agents.create(
      name="Dev Assistant",
      model="claude-opus-5-6",
      mcp_servers=[
          {"type": "url", "name": "github", "url": "https://mcp.example.com/github"},
      ],
      tools=[
          {"type": "agent_toolset_20260401"},
          {
              "type": "mcp_toolset",
              "mcp_server_name": "github",
              "default_config": {
                  "permission_policy": {"type": "always_allow"},
              },
          },
      ],
  )
  ```

  ```typescript TypeScript
  const agent = await client.beta.agents.create({
    name: "Dev Assistant",
    model: "claude-opus-5-6",
    mcp_servers: [{ type: "url", name: "github", url: "https://mcp.example.com/github" }],
    tools: [
      { type: "agent_toolset_20260401" },
      {
        type: "mcp_toolset",
        mcp_server_name: "github",
        default_config: {
          permission_policy: { type: "always_allow" }
        }
      }
    ]
  });
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Agents;

  var agent = await client.Beta.Agents.Create(new()
  {
      Name = "Dev Assistant",
      Model = BetaManagedAgentsModel.ClaudeOpus5_6,
      McpServers =
      [
          new()
          {
              Name = "github",
              Url = "https://mcp.example.com/github",
          },
      ],
      Tools =
      [
          new BetaManagedAgentsAgentToolset20260401Params(),
          new BetaManagedAgentsMcpToolsetParams
          {
              McpServerName = "github",
              DefaultConfig = new()
              {
                  PermissionPolicy = new BetaManagedAgentsAlwaysAllowPolicy(),
              },
          },
      ],
  });
  ```

  ```go Go
  agent, err := client.Beta.Agents.New(ctx, anthropic.BetaAgentNewParams{
  	Name: "Dev Assistant",
  	Model: anthropic.BetaManagedAgentsModelConfigParams{
  		ID: anthropic.BetaManagedAgentsModelClaudeOpus5_6,
  	},
  	MCPServers: []anthropic.BetaManagedAgentsURLMCPServerParams{{
  		Name: "github",
  		URL:  "https://mcp.example.com/github",
  	}},
  	Tools: []anthropic.BetaAgentNewParamsToolUnion{
  		{
  			OfAgentToolset20260401: &anthropic.BetaManagedAgentsAgentToolset20260401Params{},
  		},
  		{
  			OfMCPToolset: &anthropic.BetaManagedAgentsMCPToolsetParams{
  				MCPServerName: "github",
  				DefaultConfig: anthropic.BetaManagedAgentsMCPToolsetDefaultConfigParams{
  					PermissionPolicy: anthropic.BetaManagedAgentsMCPToolsetDefaultConfigParamsPermissionPolicyUnion{
  						OfAlwaysAllow: &anthropic.BetaManagedAgentsAlwaysAllowPolicyParam{},
  					},
  				},
  			},
  		},
  	},
  })
  if err != nil {
  	panic(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.agents.*;

  var agent = client.beta().agents().create(
      AgentCreateParams.builder()
          .name("Dev Assistant")
          .model(BetaManagedAgentsModel.CLAUDE_OPUS_5_6)
          .addMcpServer(
              BetaManagedAgentsUrlMcpServerParams.builder()
                  .name("github")
                  .url("https://mcp.example.com/github")
                  .build()
          )
          .addTool(BetaManagedAgentsAgentToolset20260401Params.builder().build())
          .addTool(
              BetaManagedAgentsMcpToolsetParams.builder()
                  .mcpServerName("github")
                  .defaultConfig(
                      BetaManagedAgentsMcpToolsetDefaultConfigParams.builder()
                          .permissionPolicy(BetaManagedAgentsAlwaysAllowPolicy.builder().build())
                          .build()
                  )
                  .build()
          )
          .build()
  );
  ```

  ```php PHP
  use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolset20260401Params;
  use Anthropic\Beta\Agents\BetaManagedAgentsAlwaysAllowPolicy;
  use Anthropic\Beta\Agents\BetaManagedAgentsMCPToolsetDefaultConfigParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsMCPToolsetParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsURLMCPServerParams;

  $agent = $client->beta->agents->create(
      name: 'Dev Assistant',
      model: 'claude-opus-5-6',
      mcpServers: [
          BetaManagedAgentsURLMCPServerParams::with(
              name: 'github',
              url: 'https://mcp.example.com/github',
          ),
      ],
      tools: [
          BetaManagedAgentsAgentToolset20260401Params::with(),
          BetaManagedAgentsMCPToolsetParams::with(
              mcpServerName: 'github',
              defaultConfig: BetaManagedAgentsMCPToolsetDefaultConfigParams::with(
                  permissionPolicy: BetaManagedAgentsAlwaysAllowPolicy::with(),
              ),
          ),
      ],
  );
  ```

  ```ruby Ruby
  agent = client.beta.agents.create(
    name: "Dev Assistant",
    model: "claude-opus-5-6",
    mcp_servers: [
      {type: "url", name: "github", url: "https://mcp.example.com/github"}
    ],
    tools: [
      {type: "agent_toolset_20260401"},
      {
        type: "mcp_toolset",
        mcp_server_name: "github",
        default_config: {
          permission_policy: {type: "always_allow"}
        }
      }
    ]
  )
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::agents::{
          AgentCreateParams, BetaManagedAgentsAgentToolset20260401Params,
          BetaManagedAgentsMcpToolsetDefaultConfigParams, BetaManagedAgentsMcpToolsetParams,
          BetaManagedAgentsModel, BetaManagedAgentsPermissionPolicy,
          BetaManagedAgentsUrlMcpServerParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let server = BetaManagedAgentsUrlMcpServerParams::builder()
          .name("github")
          .url("https://mcp.example.com/github")
          .build();
      let defaults = BetaManagedAgentsMcpToolsetDefaultConfigParams::new()
          .permission_policy(BetaManagedAgentsPermissionPolicy::always_allow());

      let params = AgentCreateParams::builder()
          .name("Dev Assistant")
          .model(BetaManagedAgentsModel::ClaudeOpus5_6)
          .add_mcp_server(server)
          .add_tool(BetaManagedAgentsAgentToolset20260401Params::new())
          .add_tool(BetaManagedAgentsMcpToolsetParams::new("github").default_config(defaults))
          .build();
      let agent = client.beta().agents().create(params).await?;
      Ok(())
  }
  ```

  ```hcl Terraform
  resource "anthropic_beta_agent" "dev_assistant" {
    name  = "Dev Assistant"
    model = { id = "claude-opus-5-6" }
    mcp_servers = [
      { url = { name = "github", url = "https://mcp.example.com/github" } },
    ]
    tools = [
      { agent_toolset_20260401 = {} },
      {
        mcp_toolset = {
          mcp_server_name = "github"
          default_config = {
            permission_policy = { always_allow = {} }
          }
        }
      },
    ]
  }
  ```
</CodeGroup>

## 覆盖单个工具的策略

使用 `configs` (csharp, go: `Configs`) 数组覆盖单个工具的默认值。智能体工具集的 `name` (csharp, go: `Name`) 值列在[可用工具](https://platform.claude.com/docs/zh-CN/managed-agents/tools#available-tools)中。此示例默认允许整个智能体工具集，但要求在运行任何 bash 命令之前进行确认：

<CodeGroup defaultLanguage="CLI">
  ```bash cURL
  curl -fsSL https://api.anthropic.com/v1/agents \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01" \
    -H "content-type: application/json" \
    -d '{
      "name": "Coding Assistant",
      "model": "claude-opus-5-6",
      "tools": [
        {
          "type": "agent_toolset_20260401",
          "default_config": {
            "permission_policy": {"type": "always_allow"}
          },
          "configs": [
            {
              "name": "bash",
              "permission_policy": {"type": "always_ask"}
            }
          ]
        }
      ]
    }'
  ```

  <CodeGroupItem>
    ```bash CLI
    ant apply agent.md
    ```

    <File filename="agent.md">
      ```markdown
      ---
      name: Coding Assistant
      model: claude-opus-5-6
      tools:
        - type: agent_toolset_20260401
          default_config:
            permission_policy:
              type: always_allow
          configs:
            - name: bash
              permission_policy:
                type: always_ask
      ---
      ```
    </File>
  </CodeGroupItem>

  ```python Python
  tools = [
      {
          "type": "agent_toolset_20260401",
          "default_config": {
              "permission_policy": {"type": "always_allow"},
          },
          "configs": [
              {
                  "name": "bash",
                  "permission_policy": {"type": "always_ask"},
              },
          ],
      },
  ]
  ```

  ```typescript TypeScript
  const tools = [
    {
      type: "agent_toolset_20260401",
      default_config: {
        permission_policy: { type: "always_allow" }
      },
      configs: [
        {
          name: "bash",
          permission_policy: { type: "always_ask" }
        }
      ]
    }
  ] satisfies Anthropic.Beta.AgentCreateParams["tools"];
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Agents;
  using Tool = Anthropic.Models.Beta.Agents.Tool;

  Tool[] tools =
  [
      new BetaManagedAgentsAgentToolset20260401Params
      {
          DefaultConfig = new()
          {
              PermissionPolicy = new BetaManagedAgentsAlwaysAllowPolicy(),
          },
          Configs =
          [
              new BetaManagedAgentsBashToolConfigParams
              {
                  PermissionPolicy = new BetaManagedAgentsAlwaysAskPolicy(),
              },
          ],
      },
  ];
  ```

  ```go Go
  tools := []anthropic.BetaAgentNewParamsToolUnion{{
  	OfAgentToolset20260401: &anthropic.BetaManagedAgentsAgentToolset20260401Params{
  		DefaultConfig: anthropic.BetaManagedAgentsAgentToolsetDefaultConfigParams{
  			PermissionPolicy: anthropic.BetaManagedAgentsAgentToolsetDefaultConfigParamsPermissionPolicyUnion{
  				OfAlwaysAllow: &anthropic.BetaManagedAgentsAlwaysAllowPolicyParam{},
  			},
  		},
  		Configs: []anthropic.BetaManagedAgentsAgentToolConfigParamsUnion{{
  			OfBash: &anthropic.BetaManagedAgentsBashToolConfigParams{
  				PermissionPolicy: anthropic.BetaManagedAgentsBashToolConfigParamsPermissionPolicyUnion{
  					OfAlwaysAsk: &anthropic.BetaManagedAgentsAlwaysAskPolicyParam{},
  				},
  			},
  		}},
  	},
  }}
  ```

  ```java Java
  import com.anthropic.models.beta.agents.*;
  import java.util.List;

  var tools = List.of(
      AgentCreateParams.Tool.ofAgentToolset20260401(
          BetaManagedAgentsAgentToolset20260401Params.builder()
              .defaultConfig(
                  BetaManagedAgentsAgentToolsetDefaultConfigParams.builder()
                      .permissionPolicy(BetaManagedAgentsAlwaysAllowPolicy.builder().build())
                      .build()
              )
              .addConfig(
                  BetaManagedAgentsBashToolConfigParams.builder()
                      .permissionPolicy(BetaManagedAgentsAlwaysAskPolicy.builder().build())
                      .build()
              )
              .build()
      )
  );
  ```

  ```php PHP
  use Anthropic\Beta\Agents\BetaManagedAgentsBashToolConfigParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolset20260401Params;
  use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolsetDefaultConfigParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsAlwaysAllowPolicy;
  use Anthropic\Beta\Agents\BetaManagedAgentsAlwaysAskPolicy;

  $tools = [
      BetaManagedAgentsAgentToolset20260401Params::with(
          defaultConfig: BetaManagedAgentsAgentToolsetDefaultConfigParams::with(
              permissionPolicy: BetaManagedAgentsAlwaysAllowPolicy::with(),
          ),
          configs: [
              BetaManagedAgentsBashToolConfigParams::with(
                  permissionPolicy: BetaManagedAgentsAlwaysAskPolicy::with(),
              ),
          ],
      ),
  ];
  ```

  ```ruby Ruby
  tools = [
    {
      type: "agent_toolset_20260401",
      default_config: {
        permission_policy: {type: "always_allow"}
      },
      configs: [
        {
          name: "bash",
          permission_policy: {type: "always_ask"}
        }
      ]
    }
  ]
  ```

  ```rust Rust
  use anthropic::types::beta::agents::{
      BetaManagedAgentsAgentToolset20260401Params, BetaManagedAgentsAgentToolsetDefaultConfigParams,
      BetaManagedAgentsBashToolConfigParams, BetaManagedAgentsPermissionPolicy,
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let defaults = BetaManagedAgentsAgentToolsetDefaultConfigParams::new()
          .permission_policy(BetaManagedAgentsPermissionPolicy::always_allow());
      let bash = BetaManagedAgentsBashToolConfigParams::new()
          .permission_policy(BetaManagedAgentsPermissionPolicy::always_ask());
      let toolset = BetaManagedAgentsAgentToolset20260401Params::new()
          .default_config(defaults)
          .add_config(bash);
      Ok(())
  }
  ```

  ```hcl Terraform
  resource "anthropic_beta_agent" "bash_review_assistant" {
    name  = "Coding Assistant"
    model = { id = "claude-opus-5-6" }
    tools = [
      {
        agent_toolset_20260401 = {
          default_config = {
            permission_policy = { always_allow = {} }
          }
          configs = [
            { bash = { permission_policy = { always_ask = {} } } },
          ]
        }
      },
    ]
  }
  ```
</CodeGroup>

在创建智能体时传入此 `tools` (csharp, go: `Tools`) 配置。MCP 工具集支持相同的按工具覆盖，其中 `name` (csharp, go: `Name`) 设置为 MCP 服务器报告的工具名称。请参阅[配置可用的 MCP 工具](https://platform.claude.com/docs/zh-CN/managed-agents/mcp-connector#configure-which-mcp-tools-are-available)。

## 使用 `auto` 让服务器评估每次调用

使用 `auto` 权限策略时，服务器会在每次调用运行之前对其进行评估。评估会考虑各种上下文，例如工具、调用的输入、智能体之前的调用以及您的意图（即您所请求的内容）。因此，服务器可能会以不同方式处理对同一工具的两次调用。每次调用有以下三种结果之一：

* **调用被允许。** 当服务器确定调用是安全的时，它会像在 `always_allow` 下一样允许该调用。
* **调用被拒绝。** 当服务器将调用评估为高风险时，它会拒绝该调用。智能体会收到一个错误工具结果，其内容为 `Permission to use {tool_name} has been denied.`，且 `is_error` (java, php: `isError`; csharp, go: `IsError`) 设置为 `true`。会话继续运行，您的客户端无法覆盖该拒绝。
* **调用暂停以等待您的批准。** 当服务器无法做出判定时，调用会等待，就像在 `always_ask` 下一样。请参阅[响应确认请求](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#respond-to-confirmation-requests)。

要启用 `auto`，请将 `permission_policy` (java, php: `permissionPolicy`; csharp, go: `PermissionPolicy`) 设置为 `{"type": "auto"}`。它与其他策略放在相同的位置：[工具集的 `default_config` (java, php: `defaultConfig`; csharp, go: `DefaultConfig`)](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#set-a-policy-for-a-toolset)（适用于整个工具集），或 [`configs` (csharp, go: `Configs`) 条目](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#override-an-individual-tool-policy)（适用于单个工具）。智能体工具集和 MCP 工具集都接受它。自定义工具在其定义中接受它：请参阅[自定义工具](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#custom-tools)。没有任何工具集在 API 中默认使用 `auto`。

以下示例将 `auto` 设置为智能体工具集和 `github` MCP 工具集的默认值，并将 `bash` 覆盖为 `always_ask`：

<CodeGroup defaultLanguage="CLI">
  ```bash cURL
  curl -fsSL https://api.anthropic.com/v1/agents \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01" \
    -H "content-type: application/json" \
    -d '{
      "name": "Ops Agent",
      "model": "claude-opus-5-6",
      "mcp_servers": [
        {"type": "url", "name": "github", "url": "https://mcp.example.com/github"}
      ],
      "tools": [
        {
          "type": "agent_toolset_20260401",
          "default_config": {
            "permission_policy": {"type": "auto"}
          },
          "configs": [
            {"name": "bash", "permission_policy": {"type": "always_ask"}}
          ]
        },
        {
          "type": "mcp_toolset",
          "mcp_server_name": "github",
          "default_config": {
            "permission_policy": {"type": "auto"}
          }
        }
      ]
    }'
  ```

  <CodeGroupItem>
    ```bash CLI
    ant apply agent.md
    ```

    <File filename="agent.md">
      ```markdown
      ---
      name: Ops Agent
      model: claude-opus-5-6
      mcp_servers:
        - type: url
          name: github
          url: https://mcp.example.com/github
      tools:
        - type: agent_toolset_20260401
          default_config:
            permission_policy:
              type: auto
          configs:
            - name: bash
              permission_policy:
                type: always_ask
        - type: mcp_toolset
          mcp_server_name: github
          default_config:
            permission_policy:
              type: auto
      ---
      ```
    </File>
  </CodeGroupItem>

  ```python Python
  agent = client.beta.agents.create(
      name="Ops Agent",
      model="claude-opus-5-6",
      mcp_servers=[
          {"type": "url", "name": "github", "url": "https://mcp.example.com/github"},
      ],
      tools=[
          {
              "type": "agent_toolset_20260401",
              "default_config": {
                  "permission_policy": {"type": "auto"},
              },
              "configs": [
                  {"name": "bash", "permission_policy": {"type": "always_ask"}},
              ],
          },
          {
              "type": "mcp_toolset",
              "mcp_server_name": "github",
              "default_config": {
                  "permission_policy": {"type": "auto"},
              },
          },
      ],
  )
  ```

  ```typescript TypeScript
  const agent = await client.beta.agents.create({
    name: "Ops Agent",
    model: "claude-opus-5-6",
    mcp_servers: [{ type: "url", name: "github", url: "https://mcp.example.com/github" }],
    tools: [
      {
        type: "agent_toolset_20260401",
        default_config: {
          permission_policy: { type: "auto" }
        },
        configs: [{ name: "bash", permission_policy: { type: "always_ask" } }]
      },
      {
        type: "mcp_toolset",
        mcp_server_name: "github",
        default_config: {
          permission_policy: { type: "auto" }
        }
      }
    ]
  });
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Agents;

  var agent = await client.Beta.Agents.Create(new()
  {
      Name = "Ops Agent",
      Model = BetaManagedAgentsModel.ClaudeOpus5_6,
      McpServers =
      [
          new()
          {
              Name = "github",
              Url = "https://mcp.example.com/github",
          },
      ],
      Tools =
      [
          new BetaManagedAgentsAgentToolset20260401Params
          {
              DefaultConfig = new()
              {
                  PermissionPolicy = new BetaManagedAgentsAutoPolicy(),
              },
              Configs =
              [
                  new BetaManagedAgentsBashToolConfigParams
                  {
                      PermissionPolicy = new BetaManagedAgentsAlwaysAskPolicy(),
                  },
              ],
          },
          new BetaManagedAgentsMcpToolsetParams
          {
              McpServerName = "github",
              DefaultConfig = new()
              {
                  PermissionPolicy = new BetaManagedAgentsAutoPolicy(),
              },
          },
      ],
  });
  ```

  ```go Go
  agent, err := client.Beta.Agents.New(ctx, anthropic.BetaAgentNewParams{
  	Name: "Ops Agent",
  	Model: anthropic.BetaManagedAgentsModelConfigParams{
  		ID: anthropic.BetaManagedAgentsModelClaudeOpus5_6,
  	},
  	MCPServers: []anthropic.BetaManagedAgentsURLMCPServerParams{{
  		Name: "github",
  		URL:  "https://mcp.example.com/github",
  	}},
  	Tools: []anthropic.BetaAgentNewParamsToolUnion{
  		{
  			OfAgentToolset20260401: &anthropic.BetaManagedAgentsAgentToolset20260401Params{
  				DefaultConfig: anthropic.BetaManagedAgentsAgentToolsetDefaultConfigParams{
  					PermissionPolicy: anthropic.BetaManagedAgentsAgentToolsetDefaultConfigParamsPermissionPolicyUnion{
  						OfAuto: &anthropic.BetaManagedAgentsAutoPolicyParam{},
  					},
  				},
  				Configs: []anthropic.BetaManagedAgentsAgentToolConfigParamsUnion{{
  					OfBash: &anthropic.BetaManagedAgentsBashToolConfigParams{
  						PermissionPolicy: anthropic.BetaManagedAgentsBashToolConfigParamsPermissionPolicyUnion{
  							OfAlwaysAsk: &anthropic.BetaManagedAgentsAlwaysAskPolicyParam{},
  						},
  					},
  				}},
  			},
  		},
  		{
  			OfMCPToolset: &anthropic.BetaManagedAgentsMCPToolsetParams{
  				MCPServerName: "github",
  				DefaultConfig: anthropic.BetaManagedAgentsMCPToolsetDefaultConfigParams{
  					PermissionPolicy: anthropic.BetaManagedAgentsMCPToolsetDefaultConfigParamsPermissionPolicyUnion{
  						OfAuto: &anthropic.BetaManagedAgentsAutoPolicyParam{},
  					},
  				},
  			},
  		},
  	},
  })
  if err != nil {
  	panic(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.agents.*;

  var agent = client.beta().agents().create(
      AgentCreateParams.builder()
          .name("Ops Agent")
          .model(BetaManagedAgentsModel.CLAUDE_OPUS_5_6)
          .addMcpServer(
              BetaManagedAgentsUrlMcpServerParams.builder()
                  .name("github")
                  .url("https://mcp.example.com/github")
                  .build()
          )
          .addTool(
              BetaManagedAgentsAgentToolset20260401Params.builder()
                  .defaultConfig(
                      BetaManagedAgentsAgentToolsetDefaultConfigParams.builder()
                          .permissionPolicy(BetaManagedAgentsAutoPolicy.builder().build())
                          .build()
                  )
                  .addConfig(
                      BetaManagedAgentsBashToolConfigParams.builder()
                          .permissionPolicy(BetaManagedAgentsAlwaysAskPolicy.builder().build())
                          .build()
                  )
                  .build()
          )
          .addTool(
              BetaManagedAgentsMcpToolsetParams.builder()
                  .mcpServerName("github")
                  .defaultConfig(
                      BetaManagedAgentsMcpToolsetDefaultConfigParams.builder()
                          .permissionPolicy(BetaManagedAgentsAutoPolicy.builder().build())
                          .build()
                  )
                  .build()
          )
          .build()
  );
  ```

  ```php PHP
  use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolset20260401Params;
  use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolsetDefaultConfigParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsAlwaysAskPolicy;
  use Anthropic\Beta\Agents\BetaManagedAgentsAutoPolicy;
  use Anthropic\Beta\Agents\BetaManagedAgentsBashToolConfigParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsMCPToolsetDefaultConfigParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsMCPToolsetParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsURLMCPServerParams;

  $agent = $client->beta->agents->create(
      name: 'Ops Agent',
      model: 'claude-opus-5-6',
      mcpServers: [
          BetaManagedAgentsURLMCPServerParams::with(
              name: 'github',
              url: 'https://mcp.example.com/github',
          ),
      ],
      tools: [
          BetaManagedAgentsAgentToolset20260401Params::with(
              defaultConfig: BetaManagedAgentsAgentToolsetDefaultConfigParams::with(
                  permissionPolicy: BetaManagedAgentsAutoPolicy::with(),
              ),
              configs: [
                  BetaManagedAgentsBashToolConfigParams::with(
                      permissionPolicy: BetaManagedAgentsAlwaysAskPolicy::with(),
                  ),
              ],
          ),
          BetaManagedAgentsMCPToolsetParams::with(
              mcpServerName: 'github',
              defaultConfig: BetaManagedAgentsMCPToolsetDefaultConfigParams::with(
                  permissionPolicy: BetaManagedAgentsAutoPolicy::with(),
              ),
          ),
      ],
  );
  ```

  ```ruby Ruby
  agent = client.beta.agents.create(
    name: "Ops Agent",
    model: "claude-opus-5-6",
    mcp_servers: [
      {type: "url", name: "github", url: "https://mcp.example.com/github"}
    ],
    tools: [
      {
        type: "agent_toolset_20260401",
        default_config: {
          permission_policy: {type: "auto"}
        },
        configs: [
          {name: "bash", permission_policy: {type: "always_ask"}}
        ]
      },
      {
        type: "mcp_toolset",
        mcp_server_name: "github",
        default_config: {
          permission_policy: {type: "auto"}
        }
      }
    ]
  )
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::agents::{
          AgentCreateParams, BetaManagedAgentsAgentToolset20260401Params,
          BetaManagedAgentsAgentToolsetDefaultConfigParams, BetaManagedAgentsBashToolConfigParams,
          BetaManagedAgentsMcpToolsetDefaultConfigParams, BetaManagedAgentsMcpToolsetParams,
          BetaManagedAgentsModel, BetaManagedAgentsPermissionPolicy,
          BetaManagedAgentsUrlMcpServerParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let server = BetaManagedAgentsUrlMcpServerParams::builder()
          .name("github")
          .url("https://mcp.example.com/github")
          .build();

      let defaults = BetaManagedAgentsAgentToolsetDefaultConfigParams::new()
          .permission_policy(BetaManagedAgentsPermissionPolicy::auto());
      let bash = BetaManagedAgentsBashToolConfigParams::new()
          .permission_policy(BetaManagedAgentsPermissionPolicy::always_ask());
      let toolset = BetaManagedAgentsAgentToolset20260401Params::new()
          .default_config(defaults)
          .add_config(bash);

      let mcp_defaults = BetaManagedAgentsMcpToolsetDefaultConfigParams::new()
          .permission_policy(BetaManagedAgentsPermissionPolicy::auto());
      let mcp_toolset = BetaManagedAgentsMcpToolsetParams::new("github").default_config(mcp_defaults);

      let params = AgentCreateParams::builder()
          .name("Ops Agent")
          .model(BetaManagedAgentsModel::ClaudeOpus5_6)
          .add_mcp_server(server)
          .add_tool(toolset)
          .add_tool(mcp_toolset)
          .build();
      let agent = client.beta().agents().create(params).await?;
      Ok(())
  }
  ```

  ```hcl Terraform
  resource "anthropic_beta_agent" "ops_agent" {
    name  = "Ops Agent"
    model = { id = "claude-opus-5-6" }
    mcp_servers = [
      { url = { name = "github", url = "https://mcp.example.com/github" } },
    ]
    tools = [
      {
        agent_toolset_20260401 = {
          default_config = {
            permission_policy = { auto = {} }
          }
          configs = [
            { bash = { permission_policy = { always_ask = {} } } },
          ]
        }
      },
      {
        mcp_toolset = {
          mcp_server_name = "github"
          default_config = {
            permission_policy = { auto = {} }
          }
        }
      },
    ]
  }
  ```
</CodeGroup>

您在 `user.message` 事件中发布的内容被视为您的意图，它可能会使服务器允许原本会拒绝的调用。服务器不会将工具结果、获取的网页、MCP 服务器的响应或[会话线程](https://platform.claude.com/docs/zh-CN/managed-agents/session-threads#tool-permissions-and-custom-tools)之间的消息视为您的意图。但服务器仍可以将这些内容作为会话的一部分读取，而这些内容所述的信息可能会影响之后的判定。无论由谁发起请求，服务器都会将某些调用评估为高风险。

您在 `user.message` 事件中转发的不受信任的最终用户输入也会被视为您的意图，因此它可能会使服务器允许某个调用。对于您不希望该最终用户在未经审查的情况下运行的工具，请配置 `always_ask`。

如果 `user.message` 事件为某个调用设置了条件，工具结果仍可能被视为该条件已满足的证据。虚假的结果可能导致服务器允许该调用。

<Warning>
  `auto` 不是人工检查点。服务器允许的调用不会经过任何人审查，并且其影响可能无法撤销。如果某个工具的调用必须在运行前由人员审查，请在该工具上配置 `always_ask`。请参阅[审批有风险的操作](https://platform.claude.com/docs/zh-CN/managed-agents/secure-deployment#approve-risky-actions)。
</Warning>

## 查看每次调用的评估方式

在任何权限策略下，每个 `agent.tool_use`、`agent.mcp_tool_use` 和 `agent.custom_tool_use` 事件都会在两个字段中记录该调用的权限检查：

* **`evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`)：** 结果，即 `"allow"`、`"ask"` 或 `"deny"`。
* **`evaluation` (csharp, go: `Evaluation`)：** 一个对象，其 `type` (csharp, go: `Type`) 指明产生该结果的策略。在 `auto` 下，它还会记录服务器的判定，并在结果为 `ask` 或 `deny` 时附带 `reason_code` (java, php: `reasonCode`; csharp, go: `ReasonCode`)。

例如，当 `bash` 处于 `auto` 下且服务器将某个调用评估为高风险时，被拒绝的调用在事件流中显示如下：

```json
{
  "type": "agent.tool_use",
  "id": "sevt_01pqr...",
  "name": "bash",
  "input": {
    "command": "rm -rf /workspace/reports"
  },
  "evaluated_permission": "deny",
  "evaluation": {
    "type": "auto",
    "evaluated_permission": {
      "type": "deny",
      "reason_code": "high_risk"
    }
  },
  "processed_at": "2026-03-25T14:05:12Z"
}
```

`evaluation` 对象采用下表中的某种形式。

| `evaluation` | 顶层 `evaluated_permission` | 含义 |
| ----- | ----- | ----- |
| `{"type": "always_allow"}` | `"allow"` | 解析后的策略为 `always_allow`，因此它允许了该调用。 |
| `{"type": "always_ask"}` | `"ask"` | 解析后的策略为 `always_ask`，因此调用已暂停以等待您的批准。 |
| `{"type": "auto", "evaluated_permission": {"type": "allow"}}` | `"allow"` | 在 `auto` 下，服务器允许了该调用。 |
| `{"type": "auto", "evaluated_permission": {"type": "ask", "reason_code": "indeterminate"}}` | `"ask"` | 在 `auto` 下，服务器未能做出判定，因此调用已暂停以等待您的批准。 |
| `{"type": "auto", "evaluated_permission": {"type": "deny", "reason_code": "high_risk"}}` | `"deny"` | 在 `auto` 下，服务器将该调用评估为高风险并拒绝了它。 |
| `{"type": "auto", "evaluated_permission": {"type": "deny", "reason_code": "indeterminate"}}` | `"deny"` | 在 `auto` 下，服务器在未做出判定的情况下拒绝了该调用，例如当组织的额度已用尽或已达到支出限制时。 |

当 `evaluation.type` 为 `"auto"` 时，其嵌套的 `evaluated_permission.type` 与事件的顶层 `evaluated_permission` 相同，因此您可以从任一字段读取结果。`reason_code` 是供您的客户端进行分支判断并保存在审计记录中的值，而不是用于向最终用户显示的文本。

在两种情况下不存在 `evaluation`。当智能体指定了一个在会话中未启用的工具时，服务器会在不评估策略的情况下拒绝该调用：该事件带有 `evaluated_permission: "deny"`，但没有 `evaluation`。在引入 `evaluation` 之前记录的事件也不包含该字段：当 `evaluated_permission` 为 `"allow"` 时，请将其视为 `always_allow`；当其为 `"ask"` 时，请将其视为 `always_ask`。在使用异步工具的会话中，请参阅[脚本如何运行](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#how-scripts-run)，了解对未启用工具的哪些调用会产生事件。

在 [Amazon Bedrock](https://platform.claude.com/docs/zh-CN/managed-agents/amazon-bedrock#permission-policy-defaults) 上，仅当智能体的某个自定义工具设置了 `permission_policy` (java, php: `permissionPolicy`; csharp, go: `PermissionPolicy`) 时，`agent.custom_tool_use` 事件才会带有 `evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`)。

请确保您的客户端能够容忍其无法识别的 `type` (csharp, go: `Type`)（位于 `evaluation` (csharp, go: `Evaluation`) 中）或 `reason_code` (java, php: `reasonCode`; csharp, go: `ReasonCode`)。

## 响应确认请求

在 `always_ask` 策略下，或在 `auto` 下服务器未得出判定时，工具调用的评估结果为 `ask`。发生这种情况时：

1. 会话发出 `agent.tool_use`、`agent.mcp_tool_use` 或 `agent.custom_tool_use` 事件。
2. 为每个 `evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`) 为 `"ask"` 的调用发送一个 `user.tool_confirmation`，并在 `tool_use_id` (java: `toolUseId`; php: `toolUseID`; csharp, go: `ToolUseID`) 参数中传入事件 ID。将 `result` (csharp, go: `Result`) 设置为 `"allow"` 或 `"deny"`。使用 `deny_message` (java, php: `denyMessage`; csharp, go: `DenyMessage`) 说明拒绝原因。您可以在单个 `events` 请求中发送多个确认。
3. 被允许的工具会运行，您的应用程序会运行被允许的自定义工具并发送其结果。被拒绝的工具不会运行，智能体会收到一个说明调用已被拒绝的工具结果，其中包括您的 `deny_message` (java, php: `denyMessage`; csharp, go: `DenyMessage`)。在您处理完所有阻塞调用后，会话将继续。

如果在会话没有其他事情可做时仍有调用在等待，会话会发出一个 `session.status_idle` 事件，其 `stop_reason.type` 为 `requires_action`。其 `stop_reason.event_ids` 列出仍在等待您处理的调用，包括需要[自定义工具结果](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#return-a-custom-tool-result)的自定义工具调用。

例如，在 `always_ask` 策略下暂停的 `bash` 调用在流中显示如下：

```json
{
  "type": "agent.tool_use",
  "id": "sevt_01def...",
  "name": "bash",
  "input": {
    "command": "pip install -r requirements.txt"
  },
  "evaluated_permission": "ask",
  "evaluation": {
    "type": "always_ask"
  },
  "processed_at": "2026-03-25T14:01:45Z"
}
```

如果您为 `evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`) 不是 `ask` 的事件发送 `user.tool_confirmation`，API 会以 400 错误拒绝它。这包括服务器在 `auto` 下拒绝的调用：您的客户端无法推翻这些拒绝。

如需以交互方式进行响应，请使用 `ant beta:sessions connect`，它会显示正在等待的调用，并在您允许或拒绝时发送此事件。请参阅[从终端连接到 Managed Agents 会话](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/sessions-connect#follow-and-steer-the-session)。

在使用异步工具的会话中，当某个调用等待确认时，智能体的其他工作可以继续进行。您允许的调用可能会在较早的调用仍在等待时开始运行。`session.status_idle` 事件可能永远不会到来。当该调用的工具使用事件到达时，请使用该事件的 ID 响应该调用。请参阅[异步工具的审批方式](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-safety#approvals-hold-one-call)。

在以下示例中，工具使用事件 ID 来自 `session.status_idle` 事件的 `stop_reason.event_ids` 数组，对应 `evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`) 为 `ask` 的调用。在会话事件流指南中了解有关[接收事件](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#stream-events)的更多信息，或[订阅 webhook](https://platform.claude.com/docs/zh-CN/managed-agents/webhooks)，以便在会话暂停等待输入时收到通知。

<CodeGroup>
  ```bash cURL
  # 允许该工具运行
  curl -fsSL https://api.anthropic.com/v1/sessions/sesn_011CZkZAtmR3yMPDzynEDxu7/events \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01" \
    -H "content-type: application/json" \
    -d '{
      "events": [
        {
          "type": "user.tool_confirmation",
          "tool_use_id": "sevt_011CZkZbMpR8aS3Wtv5Yq2Ln",
          "result": "allow"
        }
      ]
    }'

  # 拒绝另一次调用并附上说明
  curl -fsSL https://api.anthropic.com/v1/sessions/sesn_011CZkZAtmR3yMPDzynEDxu7/events \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01" \
    -H "content-type: application/json" \
    -d '{
      "events": [
        {
          "type": "user.tool_confirmation",
          "tool_use_id": "sevt_011CZkZcNqT9bT4Xuw6Zr3Mo",
          "result": "deny",
          "deny_message": "Do not create issues in the production project. Use the staging project."
        }
      ]
    }'
  ```

  ```bash CLI
  # 允许该工具运行
  ant beta:sessions:events send \
    --session-id sesn_011CZkZAtmR3yMPDzynEDxu7 \
    --event '{type: user.tool_confirmation, tool_use_id: sevt_011CZkZbMpR8aS3Wtv5Yq2Ln, result: allow}'

  # 拒绝另一次调用并附上说明
  ant beta:sessions:events send \
    --session-id sesn_011CZkZAtmR3yMPDzynEDxu7 \
    --event '{type: user.tool_confirmation, tool_use_id: sevt_011CZkZcNqT9bT4Xuw6Zr3Mo, result: deny, deny_message: "Do not create issues in the production project. Use the staging project."}'
  ```

  ```python Python
  # 允许该工具运行
  client.beta.sessions.events.send(
      "sesn_011CZkZAtmR3yMPDzynEDxu7",
      events=[
          {
              "type": "user.tool_confirmation",
              "tool_use_id": "sevt_011CZkZbMpR8aS3Wtv5Yq2Ln",
              "result": "allow",
          },
      ],
  )

  # 拒绝另一次调用并附上说明
  client.beta.sessions.events.send(
      "sesn_011CZkZAtmR3yMPDzynEDxu7",
      events=[
          {
              "type": "user.tool_confirmation",
              "tool_use_id": "sevt_011CZkZcNqT9bT4Xuw6Zr3Mo",
              "result": "deny",
              "deny_message": "Do not create issues in the production project. Use the staging project.",
          },
      ],
  )
  ```

  ```typescript TypeScript
  // 允许该工具运行
  await client.beta.sessions.events.send("sesn_011CZkZAtmR3yMPDzynEDxu7", {
    events: [
      {
        type: "user.tool_confirmation",
        tool_use_id: "sevt_011CZkZbMpR8aS3Wtv5Yq2Ln",
        result: "allow"
      }
    ]
  });

  // 拒绝另一个调用并附上说明
  await client.beta.sessions.events.send("sesn_011CZkZAtmR3yMPDzynEDxu7", {
    events: [
      {
        type: "user.tool_confirmation",
        tool_use_id: "sevt_011CZkZcNqT9bT4Xuw6Zr3Mo",
        result: "deny",
        deny_message: "Do not create issues in the production project. Use the staging project."
      }
    ]
  });
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Sessions.Events;

  // 允许该工具运行
  await client.Beta.Sessions.Events.Send("sesn_011CZkZAtmR3yMPDzynEDxu7", new()
  {
      Events =
      [
          new BetaManagedAgentsUserToolConfirmationEventParams
          {
              ToolUseID = "sevt_011CZkZbMpR8aS3Wtv5Yq2Ln",
              Result = "allow",
          },
      ],
  });

  // 拒绝另一次调用并附上说明
  await client.Beta.Sessions.Events.Send("sesn_011CZkZAtmR3yMPDzynEDxu7", new()
  {
      Events =
      [
          new BetaManagedAgentsUserToolConfirmationEventParams
          {
              ToolUseID = "sevt_011CZkZcNqT9bT4Xuw6Zr3Mo",
              Result = "deny",
              DenyMessage = "Do not create issues in the production project. Use the staging project.",
          },
      ],
  });
  ```

  ```go Go
  // 允许该工具运行
  _, err := client.Beta.Sessions.Events.Send(ctx, "sesn_011CZkZAtmR3yMPDzynEDxu7", anthropic.BetaSessionEventSendParams{
  	Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
  		OfUserToolConfirmation: &anthropic.BetaManagedAgentsUserToolConfirmationEventParams{
  			ToolUseID: "sevt_011CZkZbMpR8aS3Wtv5Yq2Ln",
  			Result:    anthropic.BetaManagedAgentsUserToolConfirmationEventParamsResultAllow,
  		},
  	}},
  })
  if err != nil {
  	panic(err)
  }

  // 拒绝另一个调用并附上说明
  _, err = client.Beta.Sessions.Events.Send(ctx, "sesn_011CZkZAtmR3yMPDzynEDxu7", anthropic.BetaSessionEventSendParams{
  	Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
  		OfUserToolConfirmation: &anthropic.BetaManagedAgentsUserToolConfirmationEventParams{
  			ToolUseID:   "sevt_011CZkZcNqT9bT4Xuw6Zr3Mo",
  			Result:      anthropic.BetaManagedAgentsUserToolConfirmationEventParamsResultDeny,
  			DenyMessage: anthropic.String("Do not create issues in the production project. Use the staging project."),
  		},
  	}},
  })
  if err != nil {
  	panic(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.sessions.events.BetaManagedAgentsUserToolConfirmationEventParams;
  import com.anthropic.models.beta.sessions.events.EventSendParams;

  // 允许该工具运行
  client.beta().sessions().events().send(
      "sesn_011CZkZAtmR3yMPDzynEDxu7",
      EventSendParams.builder()
          .addEvent(
              BetaManagedAgentsUserToolConfirmationEventParams.builder()
                  .toolUseId("sevt_011CZkZbMpR8aS3Wtv5Yq2Ln")
                  .result(BetaManagedAgentsUserToolConfirmationEventParams.Result.ALLOW)
                  .build()
          )
          .build()
  );

  // 拒绝另一次调用并附上说明
  client.beta().sessions().events().send(
      "sesn_011CZkZAtmR3yMPDzynEDxu7",
      EventSendParams.builder()
          .addEvent(
              BetaManagedAgentsUserToolConfirmationEventParams.builder()
                  .toolUseId("sevt_011CZkZcNqT9bT4Xuw6Zr3Mo")
                  .result(BetaManagedAgentsUserToolConfirmationEventParams.Result.DENY)
                  .denyMessage("Do not create issues in the production project. Use the staging project.")
                  .build()
          )
          .build()
  );
  ```

  ```php PHP
  use Anthropic\Beta\Sessions\Events\ManagedAgentsUserToolConfirmationEventParams;

  // 允许该工具运行
  $client->beta->sessions->events->send(
      'sesn_011CZkZAtmR3yMPDzynEDxu7',
      events: [
          ManagedAgentsUserToolConfirmationEventParams::with(
              toolUseID: 'sevt_011CZkZbMpR8aS3Wtv5Yq2Ln',
              result: 'allow',
          ),
      ],
  );

  // 拒绝另一次调用并附上说明
  $client->beta->sessions->events->send(
      'sesn_011CZkZAtmR3yMPDzynEDxu7',
      events: [
          ManagedAgentsUserToolConfirmationEventParams::with(
              toolUseID: 'sevt_011CZkZcNqT9bT4Xuw6Zr3Mo',
              result: 'deny',
              denyMessage: 'Do not create issues in the production project. Use the staging project.',
          ),
      ],
  );
  ```

  ```ruby Ruby
  # 允许该工具运行
  client.beta.sessions.events.send_(
    "sesn_011CZkZAtmR3yMPDzynEDxu7",
    events: [
      {
        type: "user.tool_confirmation",
        tool_use_id: "sevt_011CZkZbMpR8aS3Wtv5Yq2Ln",
        result: "allow"
      }
    ]
  )

  # 拒绝另一个调用并附上说明
  client.beta.sessions.events.send_(
    "sesn_011CZkZAtmR3yMPDzynEDxu7",
    events: [
      {
        type: "user.tool_confirmation",
        tool_use_id: "sevt_011CZkZcNqT9bT4Xuw6Zr3Mo",
        result: "deny",
        deny_message: "Do not create issues in the production project. Use the staging project."
      }
    ]
  )
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::sessions::events::{
          BetaManagedAgentsUserToolConfirmationEventParams,
          BetaManagedAgentsUserToolConfirmationResult, EventSendParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      // 允许该工具运行
      let allow = BetaManagedAgentsUserToolConfirmationEventParams::builder()
          .tool_use_id("sevt_011CZkZbMpR8aS3Wtv5Yq2Ln")
          .result(BetaManagedAgentsUserToolConfirmationResult::Allow)
          .build();
      let params = EventSendParams::builder()
          .session_id("sesn_011CZkZAtmR3yMPDzynEDxu7")
          .add_event(allow)
          .build();
      client.beta().sessions().events().send(params).await?;

      // 拒绝另一个调用并附上说明
      let deny = BetaManagedAgentsUserToolConfirmationEventParams::builder()
          .tool_use_id("sevt_011CZkZcNqT9bT4Xuw6Zr3Mo")
          .result(BetaManagedAgentsUserToolConfirmationResult::Deny)
          .deny_message("Do not create issues in the production project. Use the staging project.")
          .build();
      let params = EventSendParams::builder()
          .session_id("sesn_011CZkZAtmR3yMPDzynEDxu7")
          .add_event(deny)
          .build();
      client.beta().sessions().events().send(params).await?;
      Ok(())
  }
  ```
</CodeGroup>

## 自定义工具

在为自定义工具设置策略之前，请确保您的应用程序会根据每次调用的结果采取行动。否则，它可能会运行被拒绝的调用或正在等待批准的调用。较旧的工具运行器和环境工作进程也可能运行被拒绝的调用，因此请先更新到最新的 SDK 版本。

要设置策略，请将 `permission_policy` (java, php: `permissionPolicy`; csharp, go: `PermissionPolicy`) 添加到[自定义工具定义](https://platform.claude.com/docs/zh-CN/managed-agents/tools#custom-tools)中。使用 `auto` 时，服务器依赖工具的名称和描述，因此请描述该工具会更改什么。

以下示例在一个向支持工单添加备注的工具上设置 `auto`：

<CodeGroup defaultLanguage="CLI">
  ```bash cURL
  curl -fsSL https://api.anthropic.com/v1/agents \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01" \
    -H "content-type: application/json" \
    -d '{
      "name": "Support Agent",
      "model": "claude-opus-5-6",
      "tools": [
        {
          "type": "custom",
          "name": "add_ticket_note",
          "description": "Add an internal note to one support ticket and return the note ID.",
          "input_schema": {
            "type": "object",
            "properties": {
              "ticket_id": {"type": "string", "description": "The ticket ID"},
              "note": {"type": "string", "description": "The text of the note"}
            },
            "required": ["ticket_id", "note"]
          },
          "permission_policy": {"type": "auto"}
        }
      ]
    }'
  ```

  <CodeGroupItem>
    ```bash CLI
    ant apply agent.md
    ```

    <File filename="agent.md">
      ```markdown
      ---
      name: Support Agent
      model: claude-opus-5-6
      tools:
        - type: custom
          name: add_ticket_note
          description: Add an internal note to one support ticket and return the note ID.
          input_schema:
            type: object
            properties:
              ticket_id:
                type: string
                description: The ticket ID
              note:
                type: string
                description: The text of the note
            required:
              - ticket_id
              - note
          permission_policy:
            type: auto
      ---
      ```
    </File>
  </CodeGroupItem>

  ```python Python
  agent = client.beta.agents.create(
      name="Support Agent",
      model="claude-opus-5-6",
      tools=[
          {
              "type": "custom",
              "name": "add_ticket_note",
              "description": "Add an internal note to one support ticket and return the note ID.",
              "input_schema": {
                  "type": "object",
                  "properties": {
                      "ticket_id": {"type": "string", "description": "The ticket ID"},
                      "note": {"type": "string", "description": "The text of the note"},
                  },
                  "required": ["ticket_id", "note"],
              },
              "permission_policy": {"type": "auto"},
          },
      ],
  )
  ```

  ```typescript TypeScript
  const agent = await client.beta.agents.create({
    name: "Support Agent",
    model: "claude-opus-5-6",
    tools: [
      {
        type: "custom",
        name: "add_ticket_note",
        description: "Add an internal note to one support ticket and return the note ID.",
        input_schema: {
          type: "object",
          properties: {
            ticket_id: { type: "string", description: "The ticket ID" },
            note: { type: "string", description: "The text of the note" }
          },
          required: ["ticket_id", "note"]
        },
        permission_policy: { type: "auto" }
      }
    ]
  });
  ```

  ```csharp C#
  using System.Collections.Generic;
  using System.Text.Json;
  using Anthropic.Models.Beta.Agents;

  var agent = await client.Beta.Agents.Create(new()
  {
      Name = "Support Agent",
      Model = BetaManagedAgentsModel.ClaudeOpus5_6,
      Tools =
      [
          new BetaManagedAgentsCustomToolParams
          {
              Name = "add_ticket_note",
              Description = "Add an internal note to one support ticket and return the note ID.",
              InputSchema = new()
              {
                  Properties = new Dictionary<string, JsonElement>
                  {
                      ["ticket_id"] = JsonSerializer.SerializeToElement(
                          new { type = "string", description = "The ticket ID" }
                      ),
                      ["note"] = JsonSerializer.SerializeToElement(
                          new { type = "string", description = "The text of the note" }
                      ),
                  },
                  Required = ["ticket_id", "note"],
              },
              PermissionPolicy = new BetaManagedAgentsAutoPolicy(),
          },
      ],
  });
  ```

  ```go Go
  agent, err := client.Beta.Agents.New(ctx, anthropic.BetaAgentNewParams{
  	Name: "Support Agent",
  	Model: anthropic.BetaManagedAgentsModelConfigParams{
  		ID: anthropic.BetaManagedAgentsModelClaudeOpus5_6,
  	},
  	Tools: []anthropic.BetaAgentNewParamsToolUnion{{
  		OfCustom: &anthropic.BetaManagedAgentsCustomToolParams{
  			Name:        "add_ticket_note",
  			Description: "Add an internal note to one support ticket and return the note ID.",
  			InputSchema: anthropic.BetaManagedAgentsCustomToolInputSchemaParam{
  				Properties: map[string]any{
  					"ticket_id": map[string]any{
  						"type":        "string",
  						"description": "The ticket ID",
  					},
  					"note": map[string]any{
  						"type":        "string",
  						"description": "The text of the note",
  					},
  				},
  				Required: []string{"ticket_id", "note"},
  			},
  			PermissionPolicy: anthropic.BetaManagedAgentsCustomToolParamsPermissionPolicyUnion{
  				OfAuto: &anthropic.BetaManagedAgentsAutoPolicyParam{},
  			},
  		},
  	}},
  })
  if err != nil {
  	panic(err)
  }
  ```

  ```java Java
  import com.anthropic.core.JsonValue;
  import com.anthropic.models.beta.agents.*;
  import java.util.Map;

  void main() {
      // ...
      var agent = client.beta().agents().create(
          AgentCreateParams.builder()
              .name("Support Agent")
              .model(BetaManagedAgentsModel.CLAUDE_OPUS_5_6)
              .addTool(
                  BetaManagedAgentsCustomToolParams.builder()
                      .name("add_ticket_note")
                      .description("Add an internal note to one support ticket and return the note ID.")
                      .inputSchema(
                          BetaManagedAgentsCustomToolInputSchema.builder()
                              .properties(
                                  BetaManagedAgentsCustomToolInputSchema.Properties.builder()
                                      .putAdditionalProperty(
                                          "ticket_id",
                                          JsonValue.from(Map.of("type", "string", "description", "The ticket ID"))
                                      )
                                      .putAdditionalProperty(
                                          "note",
                                          JsonValue.from(Map.of("type", "string", "description", "The text of the note"))
                                      )
                                      .build()
                              )
                              .addRequired("ticket_id")
                              .addRequired("note")
                              .build()
                      )
                      .permissionPolicy(BetaManagedAgentsAutoPolicy.builder().build())
                      .build()
              )
              .build()
      );
  }
  ```

  ```php PHP
  use Anthropic\Beta\Agents\BetaManagedAgentsAutoPolicy;
  use Anthropic\Beta\Agents\BetaManagedAgentsCustomToolInputSchema;
  use Anthropic\Beta\Agents\BetaManagedAgentsCustomToolParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsModel;

  $agent = $client->beta->agents->create(
      name: 'Support Agent',
      model: BetaManagedAgentsModel::CLAUDE_OPUS_5_6,
      tools: [
          BetaManagedAgentsCustomToolParams::with(
              name: 'add_ticket_note',
              description: 'Add an internal note to one support ticket and return the note ID.',
              inputSchema: BetaManagedAgentsCustomToolInputSchema::with(
                  properties: [
                      'ticket_id' => ['type' => 'string', 'description' => 'The ticket ID'],
                      'note' => ['type' => 'string', 'description' => 'The text of the note'],
                  ],
                  required: ['ticket_id', 'note'],
              ),
              permissionPolicy: BetaManagedAgentsAutoPolicy::with(),
          ),
      ],
  );
  ```

  ```ruby Ruby
  agent = client.beta.agents.create(
    name: "Support Agent",
    model: Anthropic::Beta::BetaManagedAgentsModel::CLAUDE_OPUS_5_6,
    tools: [
      {
        type: "custom",
        name: "add_ticket_note",
        description: "Add an internal note to one support ticket and return the note ID.",
        input_schema: {
          type: "object",
          properties: {
            ticket_id: { type: "string", description: "The ticket ID" },
            note: { type: "string", description: "The text of the note" }
          },
          required: ["ticket_id", "note"]
        },
        permission_policy: { type: "auto" }
      }
    ]
  )
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::agents::{
          AgentCreateParams, BetaManagedAgentsCustomToolInputSchema,
          BetaManagedAgentsCustomToolParams, BetaManagedAgentsModel,
          BetaManagedAgentsPermissionPolicy,
      },
  };
  use serde_json::json;

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let schema = BetaManagedAgentsCustomToolInputSchema::try_from(json!({
          "type": "object",
          "properties": {
              "ticket_id": { "type": "string", "description": "The ticket ID" },
              "note": { "type": "string", "description": "The text of the note" },
          },
          "required": ["ticket_id", "note"],
      }))?;
      let tool = BetaManagedAgentsCustomToolParams::builder()
          .name("add_ticket_note")
          .description("Add an internal note to one support ticket and return the note ID.")
          .input_schema(schema)
          .permission_policy(BetaManagedAgentsPermissionPolicy::auto())
          .build();

      let params = AgentCreateParams::builder()
          .name("Support Agent")
          .model(BetaManagedAgentsModel::ClaudeOpus5_6)
          .add_tool(tool)
          .build();
      let agent = client.beta().agents().create(params).await?;
      Ok(())
  }
  ```
</CodeGroup>

### 根据每次调用的结果采取行动

在您的应用程序中，请在运行每次调用之前检查其 [`evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`) 值](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#see-how-each-call-was-evaluated)：

* **`allow`：** 运行该工具并[发送结果](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#return-a-custom-tool-result)。
* **`ask`：** 先[批准或拒绝该调用](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#respond-to-confirmation-requests)，仅在您批准后才运行它。
* **`deny`：** 跳过该调用。智能体会收到一个说明调用已被拒绝的工具结果。

跳过在您运行之前就已关闭的任何调用，例如在中断之后。请参阅[返回自定义工具结果](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#return-a-custom-tool-result)。

您可以使用 Python SDK 2.16.0、TypeScript SDK 1.16.0、Go SDK 2.17.0 及更高版本中的[工具运行器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-reference#session-tool-runner)来为您处理此逻辑。这些版本中的[环境工作进程](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-reference#sdk-helpers)也会处理此逻辑。对于 `ask` 调用，您的应用程序仍需发送确认。

## 后续步骤

<CardGroup cols={2}>
  <Card title="技能" icon="books" href="https://platform.claude.com/docs/zh-CN/managed-agents/skills">
    为您的智能体附加可复用的、基于文件系统的专业知识，以支持特定领域的工作流程。
  </Card>

  <Card title="会话事件流" icon="lightning" href="https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming">
    发送事件、流式传输响应，并在会话运行时中断或重定向会话。
  </Card>
</CardGroup>

## 可用性

权限策略在所有模型上处于 beta 阶段。

### API 支持

* **[Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)**：始终开启。

#### Claude API、[Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) | Beta | [所有模型](https://platform.claude.com/docs/zh-CN/models/overview) |

#### [Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) | Beta<sup>1</sup> | 所有模型 |

1. 在 Amazon Bedrock 上，如果请求发送的智能体工具集或 MCP 工具集未附带权限策略，则会获得 `auto`，在 `auto` 不可用时获得 `always_ask`。请参阅[权限策略默认值](https://platform.claude.com/docs/zh-CN/managed-agents/amazon-bedrock#permission-policy-defaults)。

### 所需的 beta 请求头

[Beta 请求头概览](https://platform.claude.com/docs/zh-CN/api/beta-headers)

Beta 请求头让您可以在实验性功能和新模型能力成为标准 API 的一部分之前访问它们。

* `managed-agents-2026-04-01`

### 数据处理

[数据处理概览](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#feature-eligibility)

| 项目 | 零数据保留 | HIPAA |
| ----- | ----- | ----- |
| 状态 | 不具备资格 | 不具备资格 |
| 详细信息 | 不具备 ZDR 资格，但 Legacy ZDR 下的自托管 Managed Agents 除外。会话是有状态的资源；对话记录会一直保留，直到您将其删除。 [了解更多](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-data-and-access#how-long-data-is-kept) | 不具备 HIPAA 资格。适用于所有 Managed Agents 子功能。 |

适用的端点：

* `/v1/agents`
* `/v1/sessions`
* `/v1/environments`
