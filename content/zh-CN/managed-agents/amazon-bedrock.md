---
title: 适用于 Amazon Bedrock 的 Claude Managed Agents
url: https://platform.claude.com/docs/zh-CN/managed-agents/amazon-bedrock
description: 设置 SDK 以在 Amazon Bedrock 上调用 Claude Managed Agents，并了解与其他指南的不同之处。
---

[Claude Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) 以 beta 形式在 Amazon Bedrock 上提供，由 AWS 负责运营和计费。您将请求发送到 Amazon Bedrock，并使用您的 AWS 凭证对请求进行签名。

其他 Claude Managed Agents 指南介绍的是 Claude API，因此在按照这些指南操作之前，请先查看 [Amazon Bedrock 上的不同之处](https://platform.claude.com/docs/zh-CN/managed-agents/amazon-bedrock#what-differs-from-the-other-guides)。

智能体的内置工具，即其 [“agent toolset”（智能体工具集）](https://platform.claude.com/docs/zh-CN/managed-agents/tools)，在您自己的 AWS 账户中或您自己机器上的沙箱中运行。由您[为每个会话选择沙箱](https://platform.claude.com/docs/zh-CN/managed-agents/amazon-bedrock#choose-the-sessions-sandbox)。

Amazon Bedrock 上的 Claude Managed Agents 可与以下 AWS 服务配合使用：

* **Amazon Bedrock AgentCore Runtime** 在您的 AWS 账户中运行内置工具，并为每个会话提供自己的容器。
* **Amazon Bedrock AgentCore Gateway** 为智能体提供 MCP 工具。这些工具包括 AWS 的 Web Search Tool，AWS 在其 [Add tools and skills](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-tools.html) 页面中对其进行了介绍。会话的 IAM 角色和网关自身的授权共同控制对这些工具的访问。
* **Amazon EventBridge Scheduler** 可以按计划启动会话。

## 开始之前

按照 [AWS 的 Claude Managed Agents 指南](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html)（其中包含集成详细信息）设置您的 AWS 账户、IAM 角色和沙箱。

## 设置 SDK

SDK 调用 Claude Managed Agents 所使用的客户端，与 [Amazon Bedrock 中的 Claude（`bedrock-mantle`）](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock#making-your-first-request)中使用的客户端不同。

该页面中的 bearer 令牌和模型 ID 不适用于 Claude Managed Agents。

如果不使用 SDK，请使用 [AWS 的 Claude Managed Agents 指南](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html)中链接的 REST API 参考。

<Steps>
  <Step title="安装 SDK">
    使用 Amazon Bedrock 中的 Claude 页面上的命令安装[最新版本的 SDK](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock#install-an-sdk)。相同的软件包中包含此客户端。如果您已经安装了 SDK，请使用您的包管理器进行升级。
  </Step>

  <Step title="设置您的凭证和区域">
    按如下方式设置您的环境：

    * 使用 IAM 角色的凭证对请求进行签名。
    * 将 `AWS_REGION` 设置为[可使用 Claude Managed Agents 的区域](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock#claude-managed-agents-regions)。
    * 取消设置 `AWS_BEARER_TOKEN_BEDROCK`，以便客户端使用您的 AWS 凭证对请求进行签名。
  </Step>

  <Step title="创建客户端">
    此客户端将 Claude Managed Agents 请求发送到 `https://bedrock.{region}.amazonaws.com/anthropic`。它通过默认的 AWS 凭证链查找您的凭证。

    <CodeGroup exclude="shell">
      <CodeGroupItem language="cURL">
        将您的请求发送到此 URL，并使用您的 AWS 凭证对每个请求进行签名。
      </CodeGroupItem>

      <CodeGroupItem language="CLI">
        将 `ANTHROPIC_BEDROCK_REGION` 设置为您的区域，因为在 CLI 中 `AWS_REGION` 不会选择 Amazon Bedrock。然后使用[最新版本的 `ant`](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart#installation) 中的 `beta:bedrock:*` 命令。
      </CodeGroupItem>

      ```python Python
      from anthropic import AnthropicBedrock

      client = AnthropicBedrock()
      ```

      ```typescript TypeScript
      import { AnthropicBedrock } from "@anthropic-ai/bedrock-sdk";

      const client = new AnthropicBedrock();
      ```

      ```csharp C#
      using Anthropic.Bedrock;

      AnthropicBedrockClient client = new(
          await AnthropicBedrockCredentialsHelper.FromEnv()
          ?? throw new InvalidOperationException("AWS credentials not configured.")
      );
      ```

      ```go Go
      import (
      	"context"

      	"github.com/anthropics/anthropic-sdk-go/v2"
      	"github.com/anthropics/anthropic-sdk-go/v2/bedrock"
      )

      func main() {
      	client := anthropic.NewClient(
      		bedrock.WithLoadDefaultConfig(context.Background()),
      	)
      	// ...
      }
      ```

      ```java Java
      import com.anthropic.bedrock.backends.BedrockBackend;
      import com.anthropic.client.AnthropicClient;
      import com.anthropic.client.okhttp.AnthropicOkHttpClient;

      void main() {
          AnthropicClient client = AnthropicOkHttpClient.builder()
              .backend(BedrockBackend.fromEnv())
              .build();
      }
      ```

      ```php PHP
      use Anthropic\Bedrock\Client;

      $client = Client::fromEnvironment();
      ```

      <CodeGroupItem>
        此客户端还需要一个 gem。要添加它，请运行 `bundle add aws-sdk-bedrockruntime`。

        ```ruby Ruby
        require "anthropic"

        client = Anthropic::BedrockClient.new
        ```
      </CodeGroupItem>

      <CodeGroupItem language="Rust">
        Rust SDK 的 Amazon Bedrock 客户端不支持 Claude Managed Agents。
      </CodeGroupItem>
    </CodeGroup>
  </Step>
</Steps>

### 如果客户端无法获取您角色的凭证

首先，升级到最新版本的 SDK。

如果这样做没有帮助，请使用 AWS CLI 版本 2 将您 AWS 配置文件中的凭证加载到您的 shell 中。将 `my-profile` 替换为您的配置文件名称：

```bash
eval "$(aws configure export-credentials --profile my-profile --format env)"
```

在该 shell 中，这些凭证的优先级高于 `AWS_PROFILE`。当它们过期时，请再次运行该命令并重新启动您的程序。

## 查找智能体、会话和记忆存储

在 Amazon Bedrock 上，SDK 支持三种 Claude Managed Agents 资源。请使用下表中的名称，即使其他 Claude Managed Agents 指南中显示的名称不同：

| 资源 | 客户端上的名称 |
| ----- | ----- |
| 智能体 | `client.beta.agents` (csharp: `client.Beta.Agents`; go: `client.Beta.Bedrock.Agents`; java: `client.beta().bedrock().agents()`; php: `$client->beta->agents`) |
| 会话 | `client.beta.sessions` (csharp: `client.Beta.Sessions`; go: `client.Beta.Bedrock.Sessions`; java: `client.beta().bedrock().sessions()`; php: `$client->beta->sessions`) |
| 记忆存储 | `client.beta.memory_stores` (typescript: `client.beta.memoryStores`; csharp: `client.Beta.MemoryStores`; go: `client.Beta.Bedrock.MemoryStores`; java: `client.beta().bedrock().memoryStores()`; php: `$client->beta->memoryStores`) |

这些资源还有各自的参数类型，例如用于创建智能体的 `BedrockAgentCreateParams` (csharp: `Anthropic.Models.Beta.Bedrock.Agents.BedrockAgentCreateParams`; go: `anthropic.BetaBedrockAgentNewParams`; java: `com.anthropic.models.beta.bedrock.agents.BedrockAgentCreateParams`)。这些类型展示了每个请求的字段。

## 设置智能体的模型和角色

创建智能体时，将其 `model` (csharp, go: `Model`) 设置为 Claude 模型的 [“inference profile”（推理配置文件）](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html) ID，例如在美国区域中使用 `us.anthropic.claude-sonnet-5-5`。ID 的前缀（例如 `us.`、`eu.` 或 `global.`）决定模型的运行位置。有关每个区域提供的 ID，请参阅 AWS 的 [Supported Regions and models for inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html)。

还要设置 Amazon Bedrock 所要求的 `execution_identity` (java, php: `executionIdentity`; csharp, go: `ExecutionIdentity`)。它指定智能体的会话以哪个 IAM 角色运行，除非会话指定了其他角色。在协调者的会话中，子智能体以该会话的角色运行，而不是以其自身智能体的角色运行。

会话的角色所需的权限与对您的请求进行签名的角色不同。Claude Managed Agents 有自己的 `bedrock:` IAM 操作。[AWS 的 Claude Managed Agents 指南](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html)列出了这两个角色的权限。

有关 `execution_identity` (java, php: `executionIdentity`; csharp, go: `ExecutionIdentity`) 的格式和示例请求，请参阅 AWS 的 [Run your first agent on Amazon Bedrock AgentCore Runtime](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-first-agent.html)。

## 选择会话的沙箱

创建会话时，将其 `environment_id` (java: `environmentId`; php: `environmentID`; csharp, go: `EnvironmentID`) 设置为其工具运行所在沙箱的 “Amazon Resource Name”（Amazon 资源名称），即 ARN：

* **在您的 AWS 账户中：** 使用您的 AgentCore Runtime 或其某个端点的 ARN。
* **在您自己的机器上：** 使用您的 Amazon Bedrock 项目的[自托管环境 ARN](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-self-hosted.html)。

## 与其他指南的不同之处

以下是按指南列出的主要差异：

| 指南 | 在 Amazon Bedrock 上 |
| ----- | ----- |
| [定义您的智能体](https://platform.claude.com/docs/zh-CN/managed-agents/agent-setup) | 新智能体需要[推理配置文件 ID 和 IAM 角色](https://platform.claude.com/docs/zh-CN/managed-agents/amazon-bedrock#set-the-agents-model-and-role)。 |
| [启动会话](https://platform.claude.com/docs/zh-CN/managed-agents/sessions) | 没有环境 API。环境 ID 是[用于选择沙箱的 ARN](https://platform.claude.com/docs/zh-CN/managed-agents/amazon-bedrock#choose-the-sessions-sandbox)。 |
| [工具](https://platform.claude.com/docs/zh-CN/managed-agents/tools) | 网页搜索和网页抓取不可用。在智能体工具集的 `configs` (csharp, go: `Configs`) 中指定其中任何一个（即使是为了将其关闭）都会返回 400 错误。 |
| [MCP 连接器](https://platform.claude.com/docs/zh-CN/managed-agents/mcp-connector) | MCP 服务器是 AgentCore Gateway，通过 ARN 而不是 URL 来指定。网关持有其工具的凭证，并[设置工具名称](https://platform.claude.com/docs/zh-CN/managed-agents/amazon-bedrock#use-the-gateways-tool-names)。 |
| [权限策略](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies) | 工具集有不同的[权限策略默认值](https://platform.claude.com/docs/zh-CN/managed-agents/amazon-bedrock#permission-policy-defaults)。调用可能在未经批准的情况下运行，并且您的客户端必须[处理等待中的调用](https://platform.claude.com/docs/zh-CN/managed-agents/amazon-bedrock#handle-calls-that-wait)。 |
| [技能](https://platform.claude.com/docs/zh-CN/managed-agents/skills) | 没有 Skills API，也没有预构建的技能。技能是沙箱中的文件夹，在使用 AgentCore Runtime 时也可以是 Amazon S3 中的文件夹。 |
| [添加文件](https://platform.claude.com/docs/zh-CN/managed-agents/files) | 没有 Files API。新会话指定沙箱中的文件和文件夹，在使用 AgentCore Runtime 时也可以指定 [Amazon S3 存储桶](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-s3-folders-and-files.html)中的文件和文件夹。 |
| [使用智能体记忆](https://platform.claude.com/docs/zh-CN/managed-agents/memory) | 记忆存储不会作为目录挂载。请将记忆工具集 `memory_toolset_20261030` 添加到智能体的工具中。其[默认权限策略](https://platform.claude.com/docs/zh-CN/managed-agents/amazon-bedrock#permission-policy-defaults)会在未经批准的情况下运行调用，包括删除操作。 |
| [多智能体编排](https://platform.claude.com/docs/zh-CN/managed-agents/multiagent-orchestration) | 仅 `coordinator` 多智能体类型可用，`multiagent_20261001` 和顾问均不可用。 |

以下功能不可用，请改用以下方式：

| 功能 | 替代方式 |
| ----- | ----- |
| [推理地理位置设置](https://platform.claude.com/docs/zh-CN/managed-agents/agent-setup#pin-the-inference-geo) | 通过[模型 ID 的前缀](https://platform.claude.com/docs/zh-CN/managed-agents/amazon-bedrock#set-the-agents-model-and-role)选择位置。 |
| [计划部署](https://platform.claude.com/docs/zh-CN/managed-agents/scheduled-deployments) | 使用 Amazon EventBridge Scheduler 启动会话。 |
| [会话预算](https://platform.claude.com/docs/zh-CN/managed-agents/budgets) | 在您的应用程序中跟踪每个会话的 `usage` (csharp, go: `Usage`) 字段。 |

以下功能也不可用：

* [凭据保管库](https://platform.claude.com/docs/zh-CN/managed-agents/vaults)
* [梦境](https://platform.claude.com/docs/zh-CN/managed-agents/dreams)
* [动态工作流](https://platform.claude.com/docs/zh-CN/managed-agents/workflow-runs)
* [快速模式](https://platform.claude.com/docs/zh-CN/build-with-claude/fast-mode)
* [GitHub 仓库资源](https://platform.claude.com/docs/zh-CN/managed-agents/github)
* [会话结果](https://platform.claude.com/docs/zh-CN/managed-agents/define-outcomes)
* [Webhook 通知](https://platform.claude.com/docs/zh-CN/managed-agents/webhooks)

有关使用网关、技能、记忆和 `coordinator` 类型的示例请求，请参阅 AWS 的 [Add tools and skills](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-tools.html)。

有关 Amazon Bedrock 上的 API 与 Anthropic 托管服务之间的更多差异，以及应改用的替代方式，请参阅 AWS 的 [Claude Managed Agents preview availability and limitations](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html)。

## 权限策略默认值

当您未在工具集的 [`default_config` (java, php: `defaultConfig`; csharp, go: `DefaultConfig`) 字段](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#set-a-policy-for-a-toolset)中设置[权限策略](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies)时，该工具集会获得默认策略：

| 工具集 | 默认策略 | 效果 |
| ----- | ----- | ----- |
| 智能体工具集和 MCP 工具集 | [`auto`](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#let-the-server-evaluate-each-call-with-auto) | 调用可能在未经您批准的情况下运行、等待您的批准或被拒绝。 |
| 智能体工具集和 MCP 工具集（在 `auto` 不可用的情况下） | `always_ask` | 每次调用都会等待您的批准。 |
| 记忆工具集 | `always_allow` | 智能体在未经您批准的情况下写入和删除记忆。 |

在 `auto` 下，Claude Managed Agents 可能会发送额外的模型请求来评估工具调用。有关 AWS 如何对其收费，请参阅 [AWS 的 Claude Managed Agents 指南](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html)中的 Charges 部分。

MCP 工具集的策略涵盖其网关后来添加的工具，因此在 `auto` 下，这些工具可以在未经您批准的情况下运行。

要查看工具集获得了哪种策略，请在创建或更新智能体时的响应中读取其 `default_config.permission_policy` (java, php: `defaultConfig.permissionPolicy`; csharp, go: `DefaultConfig.PermissionPolicy`)。Amazon Bedrock 控制台会设置自己的值，因此对于您在控制台中创建的智能体，也请读回查看。

至少为一个自定义工具设置 `permission_policy` (java, php: `permissionPolicy`; csharp, go: `PermissionPolicy`)。否则，`agent.custom_tool_use` 事件将不包含 [`evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`) 字段](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#see-how-each-call-was-evaluated)。

### 处理等待中的调用

当调用处于等待状态时，会话会无时间限制地等待，直到您的客户端[响应确认请求](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#respond-to-confirmation-requests)或中断会话。请在单独的请求中发送每个确认。

在 AgentCore Runtime 上，长时间的等待可能会超过会话容器及其中文件的存续时间。

在 Claude API 上，智能体工具集的调用默认不会等待，因此为 Claude API 编写的客户端可能缺少这种处理。

### 要求批准

如果工具集的调用必须由人员批准，请在两个位置设置 `{"type": "always_ask"}`：工具集的 `default_config.permission_policy` (java, php: `defaultConfig.permissionPolicy`; csharp, go: `DefaultConfig.PermissionPolicy`)，以及每个指定了其他策略的 [`configs` (csharp, go: `Configs`) 条目](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#override-an-individual-tool-policy)。对于新智能体，请在创建它的请求中执行此操作。如果会话覆盖了智能体的工具，也请在该覆盖中执行此操作，因为覆盖会替换这些工具。

<Warning>
  更新会替换智能体的 `tools` (csharp, go: `Tools`)。在前两个步骤中，还要发送该字段中您想保留的所有内容。如果您遗漏了禁用某个工具的条目，该工具可能会变为启用状态。
</Warning>

要更改现有智能体，请按照以下步骤操作：

1. 读取智能体，然后在工具集以及每个显示其他策略的条目上使用 `{"type": "always_ask"}` 更新它。

2. 读回智能体。如果某个条目显示其他策略，请在该条目上使用 `{"type": "always_ask"}` 更新智能体。

3. 如果某个协调者列出了此智能体，请更新该协调者以指定此智能体的新版本。在此之前，该更改不会影响协调者的新会话。在该更新中，请执行以下操作：

   * 发送协调者完整的智能体列表，因为更新会[替换智能体列表](https://platform.claude.com/docs/zh-CN/managed-agents/agent-setup#update-semantics)。
   * 保留每个其他条目的 `version` (csharp, go: `Version`)，因为没有版本的条目会转为其所指智能体的最新版本。

4. 检查您启动新会话的方式。该更新不会影响那些指定较旧智能体版本或覆盖智能体工具的会话。

5. 对于此智能体的会话，以及任何列出此智能体的协调者的会话，请[归档每个现有会话](https://platform.claude.com/docs/zh-CN/managed-agents/session-operations#archiving-a-session)，然后启动新会话。该更新不会影响现有会话。

条目自身的策略优先于其工具集的策略。当您发送工具集时，您发送的内容决定每个条目的策略：

* **没有策略的条目**会以该请求中工具集的策略保存。
* **您读取后发送回去的条目**会保留其自身的策略，即使您更改了工具集的策略。
* **您遗漏的条目**会被删除，因此其工具遵循工具集的设置，包括是否启用。

MCP 工具的条目只有在使用[工具的确切名称](https://platform.claude.com/docs/zh-CN/managed-agents/amazon-bedrock#use-the-gateways-tool-names)时才会生效。

## 使用网关的工具名称

“Target”（目标）是您放在网关后面的内容，例如 AWS Lambda 函数或您自己的 MCP 服务器。网关将目标的工具命名为 `<target>___<tool>`，中间是三个下划线。例如，名为 `tickets` 的目标上的 `search_tickets` 工具名为 `tickets___search_tickets`。

<Warning>
  在 MCP 工具集的 `configs` (csharp, go: `Configs`) 中，与任何工具都不匹配的名称不会引发错误。您本想禁用的工具可能会保持启用状态。在 `auto` 或 `always_allow` 下，您本想留待批准的调用可能会在未经批准的情况下运行。
</Warning>

在每个条目中，请使用[网关工具列表](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-using-mcp-list.html)中工具的确切名称。否则，该工具会遵循工具集的 `default_config` (java, php: `defaultConfig`; csharp, go: `DefaultConfig`)，即使您读回智能体时该条目仍会显示。每当网关的目标或工具发生变化时，请再次检查这些名称。
