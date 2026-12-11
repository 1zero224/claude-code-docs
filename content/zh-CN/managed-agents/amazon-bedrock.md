---
title: 适用于 Amazon Bedrock 的 Claude Managed Agents
url: https://platform.claude.com/docs/zh-CN/managed-agents/amazon-bedrock
description: 设置 SDK 以在 Amazon Bedrock 上调用 Claude Managed Agents，并了解其中的默认权限策略。
---

[Claude Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) 以 beta 形式在 Amazon Bedrock 上提供，由 AWS 负责运营和计费。您将请求发送到 Amazon Bedrock，并使用您的 AWS 凭证对请求进行签名。智能体的内置工具在您自己的 AWS 账户中或您自己的机器上运行。

Amazon Bedrock 上的 Claude Managed Agents 可与其他 AWS 服务配合使用。当智能体的内置工具在您 AWS 账户中的 Amazon Bedrock AgentCore Runtime 上运行时，每个会话都会获得自己的容器。智能体通过 Amazon Bedrock AgentCore Gateway 访问 MCP 工具，该网关使用您定义的 IAM 角色来控制访问。您可以使用 Amazon EventBridge 按计划运行智能体。有关集成详情，请参阅 AWS 的文档。

## 设置您的 AWS 账户

要设置您的 AWS 账户、创建智能体并运行会话，请参阅 [AWS 的 Amazon Bedrock 文档](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html)。AWS 的文档还列出了 Amazon Bedrock 上的 API 与 Anthropic 托管服务之间的差异。

## 设置 SDK

SDK 调用 Claude Managed Agents 所使用的客户端，与 [Amazon Bedrock 中的 Claude（`bedrock-mantle`）](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock#making-your-first-request)中使用的客户端不同。

<Steps>
  <Step title="安装 SDK">
    使用 Claude in Amazon Bedrock 页面上的命令安装[最新版本的 SDK](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock#install-an-sdk)。相同的软件包中包含此客户端。如果您已经安装了 SDK，请使用您的包管理器进行升级。
  </Step>

  <Step title="设置环境变量">
    将 `AWS_REGION` 设置为[可使用 Claude Managed Agents 的区域](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock#claude-managed-agents-regions)。取消设置 `AWS_BEARER_TOKEN_BEDROCK`，以便客户端使用您的 AWS 凭证对请求进行签名。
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
    </CodeGroup>
  </Step>
</Steps>

## 查找智能体、会话和记忆存储

在 Amazon Bedrock 上，SDK 支持三种 Claude Managed Agents 资源。请使用下表中的名称，即使其他 Claude Managed Agents 指南中显示的名称不同：

| 资源 | 客户端上的名称 |
| ----- | ----- |
| 智能体 | `client.beta.agents` (csharp: `client.Beta.Agents`; go: `client.Beta.Bedrock.Agents`; java: `client.beta().bedrock().agents()`; php: `$client->beta->agents`) |
| 会话 | `client.beta.sessions` (csharp: `client.Beta.Sessions`; go: `client.Beta.Bedrock.Sessions`; java: `client.beta().bedrock().sessions()`; php: `$client->beta->sessions`) |
| 记忆存储 | `client.beta.memory_stores` (typescript: `client.beta.memoryStores`; csharp: `client.Beta.MemoryStores`; go: `client.Beta.Bedrock.MemoryStores`; java: `client.beta().bedrock().memoryStores()`; php: `$client->beta->memoryStores`) |

这些资源还有各自的参数类型，例如用于创建智能体的 `BedrockAgentCreateParams` (csharp: `Anthropic.Models.Beta.Bedrock.Agents.BedrockAgentCreateParams`; go: `anthropic.BetaBedrockAgentNewParams`; java: `com.anthropic.models.beta.bedrock.agents.BedrockAgentCreateParams`)。该类型需要 `execution_identity` (java, php: `executionIdentity`; csharp, go: `ExecutionIdentity`)。有关 `execution_identity` (java, php: `executionIdentity`; csharp, go: `ExecutionIdentity`) 和 `model` (csharp, go: `Model`) 可取的值，请参阅 [AWS 的文档](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html)。

## 权限策略默认值

在 Amazon Bedrock 上，智能体工具集和 MCP 工具集有各自的默认[权限策略](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies)，两者相同。当工具集的 [`default_config` (java, php: `defaultConfig`; csharp, go: `DefaultConfig`) 字段](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#set-a-policy-for-a-toolset)未指定任何策略或被省略时，该工具集没有权限策略。

* 请求中发送的未指定权限策略的智能体工具集或 MCP 工具集会获得 [`auto` 策略](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#let-the-server-evaluate-each-call-with-auto)，在 `auto` 不可用的情况下则获得 `always_ask`。
* 在对发送该工具集的请求的响应中，其 `default_config.permission_policy` (java, php: `defaultConfig.permissionPolicy`; csharp, go: `DefaultConfig.PermissionPolicy`) 会显示它获得了这两种策略中的哪一种。
* 未指定策略的 [`configs` (csharp, go: `Configs`) 条目](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#override-an-individual-tool-policy)会获得保存工具集时其工具集的 `default_config` (java, php: `defaultConfig`; csharp, go: `DefaultConfig`) 所持有的策略。
* 当您读回智能体时，该条目会显示该策略。如果您将这些工具发送回去并且只更改 `default_config` (java, php: `defaultConfig`; csharp, go: `DefaultConfig`)，该条目会保留该策略。再次发送且未指定策略的条目会采用 `default_config` (java, php: `defaultConfig`; csharp, go: `DefaultConfig`) 当时持有的策略。
* 在 `always_ask` 下，未经您批准任何调用都不会运行；在 `auto` 下，调用可能会等待您的批准或被拒绝。为 Claude API 编写的客户端（在 Claude API 中，智能体工具集的调用默认不会暂停）在此处应处理确认请求：请参阅[响应确认请求](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#respond-to-confirmation-requests)。
* 在 `auto` 下，MCP 服务器后来添加的工具的调用会像其他调用一样被评估，并且可以在未经您批准的情况下运行。如果工具集的调用必须由人员批准，请将其 `default_config.permission_policy` (java, php: `defaultConfig.permissionPolicy`; csharp, go: `DefaultConfig.PermissionPolicy`) 设置为 `always_ask`。对于读回智能体时显示其他策略的每个 `configs` (csharp, go: `Configs`) 条目，也请设置 `always_ask`，因为条目自身的策略会覆盖其工具集的策略。
* 至少为一个自定义工具设置 `permission_policy` (java, php: `permissionPolicy`; csharp, go: `PermissionPolicy`)。否则，`agent.custom_tool_use` 事件将不包含 [`evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`) 字段](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#see-how-each-call-was-evaluated)。
* 对于您在 Amazon Bedrock 控制台中创建的智能体，请参阅 [AWS 的文档](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html)了解控制台设置的值。
