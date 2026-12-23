---
title: 开始使用 Claude 构建
url: https://platform.claude.com/docs/zh-CN/home
description: 通过 Messages API 或 Claude Managed Agents 使用 Claude 模型进行构建。
---

<HomePage>
  # 开始 使用 Claude 构建

  Claude Platform 让您能够以编程方式访问 claude.ai 和 Claude Code 中使用的同款 Claude 模型。

  <HomeQuickChip primary icon="Play" href="https://platform.claude.com/docs/zh-CN/get-started">
    快速入门
  </HomeQuickChip>

  <HomeQuickChip icon="Key" href="https://platform.claude.com/keys/api-keys">
    获取 API 密钥
  </HomeQuickChip>

  <HomePrompt icon="Agent" title="自动化工作" short="自动化" project="/claude-api 在此项目中，添加一个每晚对我们的支持队列进行分类处理的智能体。请先询问我您需要了解的信息。" fresh="/claude-api 构建一个每晚对我们的支持队列进行分类处理的智能体。为此新建一个项目。" explain="解释我将如何使用 Claude API 构建一个每晚对我们的支持队列进行分类处理的智能体" />

  <HomePrompt icon="Chat" title="构建聊天工具" short="聊天" project="/claude-api 在此项目中，添加一个基于我们帮助中心文档的支持聊天机器人。请先询问我您需要了解的信息。" fresh="/claude-api 构建一个基于我们帮助中心文档的支持聊天机器人。为此新建一个项目。" explain="解释我将如何使用 Claude API 构建一个基于我们帮助中心文档的支持聊天机器人" />

  <HomePrompt icon="CodeBrackets" title="提取数据" short="提取" project="/claude-api 在此项目中，添加一个将上传的发票转换为结构化 JSON 的服务。请先询问我您需要了解的信息。" fresh="/claude-api 构建一个将上传的发票转换为结构化 JSON 的服务。为此新建一个项目。" explain="解释我将如何使用 Claude API 构建一个将上传的发票转换为结构化 JSON 的服务" />

  <HomePrompt icon="Edit" title="生成内容" short="生成" project="/claude-api 在此项目中，添加一个根据简报生成符合品牌风格的电子邮件文案的工具。请先询问我您需要了解的信息。" fresh="/claude-api 构建一个根据简报生成符合品牌风格的电子邮件文案的工具。为此新建一个项目。" explain="解释我将如何使用 Claude API 构建一个根据简报生成符合品牌风格的电子邮件文案的工具" />

  ## 探索 Claude 模型

  如果您不确定该使用哪个模型，对于大多数工作负载，建议从 [Claude Opus 5.6](https://platform.claude.com/docs/zh-CN/models/opus-5-6/overview) 开始。对于要求较高的推理任务和长周期的 “agentic”（智能体）工作，或者当您在较高 effort 级别下对 Claude Opus 5.6 进行的 “evals”（评估）仍未达到要求时，请使用 [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview)。所有当前模型均支持文本和图像输入、文本输出、多语言能力以及 “tool use”（工具使用）。如果您的组织使用零数据保留，请在选择 Claude Opus 5.6 或 Claude Fable 5.2 之前查看[数据保留要求](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)。

  * [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview) (`claude-fable-5-2`) — Most capable — *For demanding reasoning and long-horizon agentic work* — $8 / input MTok, $40 / output MTok
  * [Claude Opus 5.6](https://platform.claude.com/docs/zh-CN/models/opus-5-6/overview) (`claude-opus-5-6`) — Complex projects — *For long-running agentic coding and knowledge work* — $4 / input MTok, $20 / output MTok
  * [Claude Sonnet 5.6](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/overview) (`claude-sonnet-5-6`) — Everyday tasks — *The best combination of speed and intelligence* — $2 / input MTok, $10 / output MTok
  * [Claude Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview) (`claude-haiku-5-5`) — Fastest — *适用于大批量、对延迟敏感的任务* — From $0.10 / input MTok, From $0.50 / output MTok

  [比较模型](https://platform.claude.com/docs/zh-CN/models/overview)

  ## 选择您的构建方式

  在 [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) 上运行您自己的智能体循环，或者让 [Claude Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) 为您运行循环、工具和沙箱。

  |  | Messages API | Claude Managed Agents |
  | ----- | ----- | ----- |
  | 它是什么 | 直接访问 Claude 模型 | 在托管基础设施上运行的预构建智能体框架 |
  | 最适合 | 单轮响应和底层控制 | 复杂、长时间运行的智能体 |
  | 智能体循环 | 您编写工具循环 | Anthropic 运行工具循环和多智能体编排 |
  | 状态 | 您管理对话历史 | 会话为您保存历史记录和文件 |
  | 沙箱 | 自带沙箱 | [由 Anthropic 托管](https://platform.claude.com/docs/zh-CN/managed-agents/environments)的 Linux 容器，或[自托管沙箱](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes) |

  [Messages API quickstart](https://platform.claude.com/docs/zh-CN/get-started), [Managed Agents quickstart](https://platform.claude.com/docs/zh-CN/managed-agents/quickstart)

  ## 安装 SDK

  Anthropic 为许多流行语言提供[客户端 SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview)，内置流式传输、重试和错误处理功能。

  ### Python

  * [Python SDK docs](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/python)
  * [PyPI](https://pypi.org/project/anthropic/)

  ```bash
  pip install anthropic
  ```

  ```python Python
  import anthropic

  client = anthropic.Anthropic()
  message = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
  )
  print(message.content)
  ```

  ### TypeScript

  * [TypeScript SDK docs](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/typescript)
  * [npm](https://www.npmjs.com/package/@anthropic-ai/sdk)

  ```bash
  npm install @anthropic-ai/sdk
  ```

  ```typescript TypeScript
  import Anthropic from "@anthropic-ai/sdk";

  const client = new Anthropic();
  const message = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }]
  });
  console.log(message.content);
  ```

  ### C\#

  * [C# SDK docs](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/csharp)
  * [NuGet](https://www.nuget.org/packages/Anthropic)

  ```bash
  dotnet add package Anthropic
  ```

  ```csharp C#
  using Anthropic;
  using Anthropic.Models.Messages;

  var client = new AnthropicClient();
  var message = await client.Messages.Create(new()
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello, Claude" }]
  });
  Console.WriteLine(message);
  ```

  ### Go

  * [Go SDK docs](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/go)
  * [pkg.go.dev](https://pkg.go.dev/github.com/anthropics/anthropic-sdk-go/v2)

  ```bash
  go get github.com/anthropics/anthropic-sdk-go/v2
  ```

  ```go Go
  package main

  import (
  	"context"
  	"fmt"
  	"log"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  )

  func main() {
  	client := anthropic.NewClient()
  	hello := anthropic.NewTextBlock("Hello, Claude")
  	params := anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 1024,
  		Messages:  []anthropic.MessageParam{anthropic.NewUserMessage(hello)},
  	}
  	message, err := client.Messages.New(context.TODO(), params)
  	if err != nil {
  		log.Fatal(err)
  	}
  	fmt.Println(message.Content)
  }
  ```

  ### Java

  * [Java SDK docs](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/java)
  * [Maven Central](https://central.sonatype.com/artifact/com.anthropic/anthropic-java)

  ```kotlin
  implementation("com.anthropic:anthropic-java:3.27.0")
  ```

  ```java Java
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.models.messages.MessageCreateParams;
  import com.anthropic.models.messages.Model;

  static void main() {
      var client = AnthropicOkHttpClient.fromEnv();
      var message = client.messages().create(MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024)
          .addUserMessage("Hello, Claude")
          .build());
      IO.println(message.content());
  }
  ```

  ### PHP

  * [PHP SDK docs](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/php)
  * [Packagist](https://packagist.org/packages/anthropic-ai/sdk)

  ```bash
  composer require "anthropic-ai/sdk" "guzzlehttp/guzzle:^7"
  ```

  ```php PHP
  <?php

  require 'vendor/autoload.php';

  use Anthropic\Client;
  use Anthropic\Messages\Model;

  $client = new Client();
  $message = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
  );
  print_r($message->content);
  ```

  ### Ruby

  * [Ruby SDK docs](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/ruby)
  * [RubyGems](https://rubygems.org/gems/anthropic)

  ```bash
  bundle add anthropic
  ```

  ```ruby Ruby
  require "anthropic"

  client = Anthropic::Client.new
  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }]
  )
  puts(message.content)
  ```

  ### Rust (beta)

  * [Rust SDK docs](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/rust)
  * [crates.io](https://crates.io/crates/anthropic)

  ```bash
  cargo add anthropic
  cargo add tokio --features macros,rt-multi-thread
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::messages::{MessageCreateParams, MessageParam, Model},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(1024)
          .messages([MessageParam::user("Hello, Claude")])
          .build();
      let message = client.messages().create(params).await?;
      println!("{}", message.text());
      Ok(())
  }
  ```

  ### CLI

  * [CLI docs](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart)
  * [Releases](https://github.com/anthropics/anthropic-cli/releases)

  ```bash
  curl -fsSL https://platform.claude.com/install/ant.sh | sh
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello, Claude"}'
  ```

  ### cURL

  * [API reference](https://platform.claude.com/docs/zh-CN/api/overview)

  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [{"role": "user", "content": "Hello, Claude"}]
    }'
  ```

  ## 探索功能

  将 Claude 连接到您的工具和数据，并控制其响应方式。完整列表请参阅[功能概览](https://platform.claude.com/docs/zh-CN/build-with-claude/overview)。

  <HomeFeatures>
    <HomeFeature title="自定义工具" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/define-tools" art="custom-tools">
      Claude 请求调用它们；您的代码运行它们并返回结果。
    </HomeFeature>

    <HomeFeature title="结构化输出" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs" art="structured-outputs">
      使 Claude 的响应遵循您提供的 JSON schema。
    </HomeFeature>

    <HomeFeature title="Effort" href="https://platform.claude.com/docs/zh-CN/build-with-claude/effort" art="effort">
      控制 Claude 在响应上花费的令牌数量，在详尽程度与令牌效率之间进行权衡。
    </HomeFeature>

    <HomeFeature title="视觉" href="https://platform.claude.com/docs/zh-CN/build-with-claude/vision" art="vision">
      Claude 可以读取和分析您发送给它的图像。
    </HomeFeature>

    <HomeFeature title="MCP 连接器" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector" art="mcp-connector">
      将 Claude 连接到远程 MCP 服务器，使其能够调用这些服务器的工具，而无需运行您自己的 MCP 客户端。
    </HomeFeature>

    <HomeFeature tile title="流式传输" href="https://platform.claude.com/docs/zh-CN/build-with-claude/streaming" art="streaming" />

    <HomeFeature tile title="计算机使用" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/computer-use-tool" art="computer-use" />

    <HomeFeature tile title="快速模式" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fast-mode" art="fast-mode" />

    <HomeFeature tile title="提示缓存" href="https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching" art="prompt-caching" />
  </HomeFeatures>

  ## 在您的云平台上使用 Claude

  保留您现有的账户和计费方式。

  * [Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock): 由 AWS 运营，位于 AWS 安全边界内。
  * [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws): 由 Anthropic 运营，通过 AWS Marketplace 计费。
  * [Claude Models on Google Cloud](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/overview): 由 Anthropic 或 Google 运营，通过 Google Cloud 计费。
  * [Microsoft Foundry](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry): Azure 原生端点，通过 Azure Marketplace 计费。

  ## 开始使用

  1. **进行您的第一次 API 调用:** 设置您的环境，安装 SDK，并向 Claude 发送您的第一条消息。 [Go to the quickstart](https://platform.claude.com/docs/zh-CN/get-started)
  2. **选择身份验证方式:** 根据代码的运行位置选择凭据。在您自己的机器上，使用 CLI 登录。在 CI 中或在配有身份提供商的服务器上，使用 Workload Identity Federation。在这两种方式都不适用的情况下（例如使用需要密钥的工具时），请使用开发者 API 密钥。 [Read the authentication guide](https://platform.claude.com/docs/zh-CN/manage-claude/authentication)
  3. **了解 Messages API:** 了解核心请求和响应结构，包括多轮对话、系统提示和停止原因。 [Read the Messages API guide](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages)
  4. **选择合适的模型:** 按能力和成本比较 Claude 模型，为您的用例选择最合适的模型。 [See the models overview](https://platform.claude.com/docs/zh-CN/models/overview)
  5. **探索功能和工具:** 了解 Claude 能做什么：思考、网页搜索、文件处理、结构化输出等。 [Browse the features overview](https://platform.claude.com/docs/zh-CN/build-with-claude/overview)

  ## 最新动态

  * December 22, 2026: [New null values in Claude Enterprise cost and usage reports](https://platform.claude.com/docs/zh-CN/release-notes/overview#analytics-api-rows-without-model-or-product) — Claude Enterprise cost and usage reports can now have null in model, product, and context\_window.
  * December 22, 2026: [Claude Tag Bundle 凭据和域名](https://platform.claude.com/docs/zh-CN/release-notes/overview#claude-tag-bundle-credentials-and-domains) — Claude Tag API 现在可以管理 Claude Tag Bundle 的服务凭据以及允许或阻止的域名。
  * December 22, 2026: [Resumable Messages](https://platform.claude.com/docs/zh-CN/release-notes/overview#resumption) — 我们已通过 resumption-2026-10-08 beta 标头推出 Resumable Messages 的 beta 版本。
  * December 21, 2026: [Claude Opus 5.6](https://platform.claude.com/docs/zh-CN/release-notes/overview#claude-opus-5-6) — 我们推出了 Claude Opus 5.6（claude-opus-5-6），专为长时间运行的智能体编码和知识工作而打造。
  * December 21, 2026: [Claude Sonnet 5.6](https://platform.claude.com/docs/zh-CN/release-notes/overview#claude-sonnet-5-6) — 我们推出了 Claude Sonnet 5.6（claude-sonnet-5-6），专为范围明确的编码、智能体和企业工作负载而打造。

  [发布说明](https://platform.claude.com/docs/zh-CN/release-notes/overview)

  ## 其他资源

  * [Claude Cookbook](https://platform.claude.com/cookbook): 代码示例与模式
  * [入门应用](https://github.com/anthropics/claude-quickstarts): 可在其基础上构建的可部署项目
  * [课程](https://academy.claude.com/courses): 掌握 Claude 的互动课程
  * [Claude Code](https://code.claude.com/docs): 智能体编码助手

  ## 后续步骤

  * [快速入门](https://platform.claude.com/docs/zh-CN/get-started): 向 Claude 进行您的第一次 API 调用。
  * [功能概览](https://platform.claude.com/docs/zh-CN/build-with-claude/overview): 探索 Claude 的高级功能和能力。
  * [API 参考](https://platform.claude.com/docs/zh-CN/api/overview): 查阅端点、请求头和速率限制。
  * [定价](https://platform.claude.com/docs/zh-CN/about-claude/pricing): 查看模型和功能的价格。
</HomePage>
