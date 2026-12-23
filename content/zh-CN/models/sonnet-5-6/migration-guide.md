---
title: Claude Sonnet 5.6 迁移指南
url: https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide
description: 通过本迁移指南，从较早的 Sonnet 模型或 Haiku 模型切换到 Claude Sonnet 5.6。启用 Claude Sonnet 5.6 的指导内容包括新的模型 ID、会返回错误的设置、思考方面的变化，以及针对每个起始模型的检查清单。
---

让 Claude 帮助您迁移代码

迁移现有项目:

```text
/claude-api migrate 将此项目迁移到 claude-sonnet-5-6
```

检查哪些内容会出问题:

```text
/claude-api 列出迁移到 claude-sonnet-5-6 时会出问题的内容。不要编辑代码。
```

Explain it:

```text
阅读 https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide 并解释迁移到 Claude Sonnet 5.6 会带来哪些变化
```

<Note>
  本指南涵盖 [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) 代码的迁移。如果您使用 [Claude Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)，请按照[将智能体迁移到新模型的步骤](https://platform.claude.com/docs/zh-CN/managed-agents/migration#prepare-for-the-new-model)进行操作。
</Note>

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

与 Claude Sonnet 5.5 相比，最大的变化是[思考无法禁用](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking)，以及[编辑较早的轮次](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged)默认会返回错误。默认 effort 也从 `high` 降为 `medium`。[每个令牌的价格](https://platform.claude.com/docs/zh-CN/about-claude/pricing)保持不变。

其他起始模型需要更多步骤，因此请在 **迁移来源** 下选择您的模型。对于 Claude Sonnet 4 之前的 Sonnet 模型，请选择 Claude Sonnet 4。

</Where>

<Where from-model="sonnet-5" label="Claude Sonnet 5">

与 Claude Sonnet 5 相比，最大的变化是[思考无法禁用](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking)，以及[强制工具使用](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#forced-tool-use)和[编辑较早的轮次](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged)会返回错误。默认 effort 也从 `high` 降为 `medium`。[输入和输出价格](https://platform.claude.com/docs/zh-CN/about-claude/pricing)保持不变。

</Where>

<Where from-model="sonnet-4-6" label="Claude Sonnet 4.6">

与 Claude Sonnet 4.6 相比，最大的变化是[思考始终开启](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking)，即使请求没有要求思考也是如此。思考预算、采样参数和强制工具使用会返回错误。[每个令牌的价格](https://platform.claude.com/docs/zh-CN/about-claude/pricing)更低，但相同的文本会产生大约多 30% 的令牌。

</Where>

<Where from-model="sonnet-4-5" label="Claude Sonnet 4.5">

与 Claude Sonnet 4.5 相比，最大的变化是[思考始终开启](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking)，即使请求没有要求思考也是如此。思考预算、采样参数、预填充和强制工具使用会返回错误。[每个令牌的价格](https://platform.claude.com/docs/zh-CN/about-claude/pricing)更低，但相同的文本会产生大约多 30% 的令牌。

</Where>

<Where from-model="sonnet-4" label="Claude Sonnet 4">

与 Claude Sonnet 4 相比，最大的变化是[思考始终开启](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking)，即使请求没有要求思考也是如此。思考预算、采样参数、预填充和强制工具使用会返回错误。[每个令牌的价格](https://platform.claude.com/docs/zh-CN/about-claude/pricing)更低，但相同的文本会产生大约多 30% 的令牌。这些步骤也适用于更早的 Sonnet 模型，例如 Claude Sonnet 3.7。

</Where>

<Where from-model="haiku-5-5" label="Claude Haiku 5.5">

与 Claude Haiku 5.5 相比，最大的变化是[思考无法禁用](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking)，以及[强制工具使用](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#forced-tool-use)和[编辑较早的轮次](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged)会返回错误。[每个令牌的价格](https://platform.claude.com/docs/zh-CN/about-claude/pricing)更高。

</Where>

<Where from-model="haiku-4-5" label="Claude Haiku 4.5">

与 Claude Haiku 4.5 相比，最大的变化是[思考始终开启](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking)，即使请求没有要求思考也是如此。思考预算、采样参数、预填充和强制工具使用会返回错误。[每个令牌的价格](https://platform.claude.com/docs/zh-CN/about-claude/pricing)更高，而且相同的文本会产生大约多 30% 的令牌。

</Where>

使用[迁移检查清单](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#migration-checklist)跟踪您的更改。要规划迁移，请阅读 [Claude Sonnet 5.6 的新功能](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6)，并查看[您的模型还能使用多长时间](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations)。

## 更新模型 ID

将您当前的模型 ID（例如 <Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">`claude-sonnet-5-5`</Where> <Where from-model="sonnet-5" label="Claude Sonnet 5">`claude-sonnet-5`</Where> <Where from-model="sonnet-4-6" label="Claude Sonnet 4.6">`claude-sonnet-4-6`</Where> <Where from-model="sonnet-4-5" label="Claude Sonnet 4.5">`claude-sonnet-4-5`</Where> <Where from-model="sonnet-4" label="Claude Sonnet 4">`claude-sonnet-4-20250514`</Where> <Where from-model="haiku-5-5" label="Claude Haiku 5.5">`claude-haiku-5-5`</Where> <Where from-model="haiku-4-5" label="Claude Haiku 4.5">`claude-haiku-4-5`</Where>）替换为您所用平台的 ID：

| 平台 | Claude Sonnet 5.6 |
| ----- | ----- |
| Claude API | `claude-sonnet-5-6` |
| Amazon Bedrock（`bedrock-runtime`） | `global.anthropic.claude-sonnet-5-6` |
| Claude Platform on AWS | `claude-sonnet-5-6` |
| Claude Models on Google Cloud (Anthropic managed) | `claude-sonnet-5-6` |
| Claude Models on Google Cloud (Google managed) | `claude-sonnet-5-6` |
| Microsoft Foundry | `claude-sonnet-5-6` |

新 ID 是固定的，没有日期后缀或单独的别名。请检查您的其余配置是否支持它：

* **SDK 常量：**&#x8981;获取该模型的常量，请更新到[您的 SDK 的最新版本](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview#latest-versions)。
* **框架和网关：**&#x5982;果您使用的框架或网关会根据模型 ID 调整请求，请使用能够识别新 ID 的版本。否则，它可能会发送模型拒绝的设置。
* **Amazon Bedrock 端点：**&#x8BE5; ID 适用于 `bedrock-runtime`（`InvokeModel` 和 `Converse` API）。如果您调用 `bedrock-mantle`，而其[支持的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock#supported-models)不包括 Claude Sonnet 5.6，请改为调用 `bedrock-runtime`。在更改端点之前，请检查[您所用功能的支持情况](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#feature-support)，例如令牌计数。
* **Amazon Bedrock 区域：**`global` 前缀允许 AWS 在全球范围内路由您的请求。要将请求保留在一个地理区域内，您需要使用该地理区域的前缀。在切换之前，请[检查 Claude Sonnet 5.6 接受哪些前缀](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#api-model-ids)，因为它可能不接受您的前缀。
* **Microsoft Foundry：**&#x4F7F;用 **Custom settings** 部署该模型，并选择其[托管选项](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#hosting-options)，该选项决定您的提示的处理位置。默认选项 **Hosted on Azure** [不支持某些功能](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#additional-features-not-supported-when-hosted-on-azure)，并且并非对每个 Azure 订阅都可用。

## 请求要求

违反以下任一规则的请求可能会返回 400 错误：

* **思考：**&#x7701;略 `thinking` (csharp, go: `Thinking`)，或将其类型设置为 [`"adaptive"`](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)。您不能[关闭思考](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking)或设置思考预算。
* **较早的轮次：**&#x5F53;您回传思考块时，[保持其之前的所有内容不变](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged)。
* **工具选择：**&#x4F7F;用 `auto` 或 `none`。不要使用 `any` 或 `tool`，而应使用[强制工具使用的替代方案](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/define-tools#alternatives-to-forced-tool-use)。
* **采样参数：**&#x7701;略 [`temperature`、`top_p` 和 `top_k`](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#sampling-parameters)。
* **预填充：**&#x4E0D;要以预填充的助手轮次结束 `messages` (csharp, go: `Messages`)。

以下请求遵循这些规则，并设置了 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)，这是唯一控制模型思考量的请求参数：

<CodeGroup>
  <CodeGroupItem>
    此请求发送来自您的 [CLI 登录](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#sign-in-with-the-cli)的访问令牌。工作负载（例如 CI 作业）则使用来自 [Workload Identity Federation](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#authenticate-from-your-workload) 的令牌。如果您有开发者 API 密钥，请[发送密钥来代替令牌](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#run-the-docs-samples-with-a-key)。

    ```bash cURL
    curl https://api.anthropic.com/v1/messages \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -H "content-type: application/json" \
      -d '{
        "model": "claude-sonnet-5-6",
        "max_tokens": 4096,
        "messages": [{
          "role": "user",
          "content": "Analyze the trade-offs between microservices and monolithic architectures"
        }],
        "output_config": {
          "effort": "medium"
        }
      }'
    ```
  </CodeGroupItem>

  ```bash CLI
  ant messages create \
    --model claude-sonnet-5-6 \
    --max-tokens 4096 \
    --output-config '{effort: medium}' \
    --message '{role: user, content: "Analyze the trade-offs between microservices and monolithic architectures"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.messages.create(
      model="claude-sonnet-5-6",
      max_tokens=4096,
      messages=[
          {
              "role": "user",
              "content": "Analyze the trade-offs between microservices and monolithic architectures",
          }
      ],
      output_config={"effort": "medium"},
  )

  print(f"Stop reason: {response.stop_reason}")
  for block in response.content:
      if block.type == "text":
          print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.messages.create({
    model: "claude-sonnet-5-6",
    max_tokens: 4096,
    messages: [
      {
        role: "user",
        content: "Analyze the trade-offs between microservices and monolithic architectures"
      }
    ],
    output_config: {
      effort: "medium"
    }
  });

  console.log(`Stop reason: ${response.stop_reason}`);
  const textBlock = response.content.find((block) => block.type === "text");
  console.log(textBlock?.text);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5_6,
      MaxTokens = 4096,
      Messages = [
          new UserMessageParam
          {
              Content = "Analyze the trade-offs between microservices and monolithic architectures"
          }
      ],
      OutputConfig = new OutputConfig
      {
          Effort = Effort.Medium
      }
  };

  var message = await client.Messages.Create(parameters);
  Console.WriteLine($"Stop reason: {message.StopReason?.Raw()}");
  foreach (var block in message.Content)
  {
      if (block.TryPickText(out var textBlock))
      {
          Console.WriteLine(textBlock.Text);
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet5_6,
  	MaxTokens: 4096,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Analyze the trade-offs between microservices and monolithic architectures")),
  	},
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortMedium,
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println("Stop reason:", response.StopReason)
  for _, block := range response.Content {
  	if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
  		fmt.Println(textBlock.Text)
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_5_6)
      .maxTokens(4096L)
      .addUserMessage("Analyze the trade-offs between microservices and monolithic architectures")
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.MEDIUM)
          .build())
      .build();

  Message response = client.messages().create(params);
  response.stopReason().ifPresent(reason -> IO.println("Stop reason: " + reason));
  response.content().stream()
      .flatMap(block -> block.text().stream())
      .forEach(textBlock -> IO.println(textBlock.text()));
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 4096,
      messages: [
          ['role' => 'user', 'content' => 'Analyze the trade-offs between microservices and monolithic architectures']
      ],
      model: Model::CLAUDE_SONNET_5_6,
      outputConfig: ['effort' => 'medium'],
  );

  echo "Stop reason: {$message->stopReason}", PHP_EOL;
  foreach ($message->content as $block) {
      if ($block instanceof \Anthropic\Messages\TextBlock) {
          echo $block->text, PHP_EOL;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_5_6,
    max_tokens: 4096,
    messages: [
      { role: "user", content: "Analyze the trade-offs between microservices and monolithic architectures" }
    ],
    output_config: {
      effort: "medium"
    }
  )

  puts "Stop reason: #{message.stop_reason}"
  message.content.each do |block|
    puts block.text if block.is_a?(Anthropic::Models::TextBlock)
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = MessageParam::user(
      "Analyze the trade-offs between microservices and monolithic architectures",
  );
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5_6)
      .max_tokens(4096)
      .messages([question])
      .output_config(OutputConfig::new().effort(EffortLevel::Medium))
      .build();
  let response = client.messages().create(params).await?;

  if let Some(stop_reason) = &response.stop_reason {
      println!("Stop reason: {stop_reason}");
  }
  println!("{}", response.text());
  ```
</CodeGroup>

## 破坏性变更

这些变更可能导致请求失败，或破坏处理其响应的代码。

### 思考无法禁用

Claude Sonnet 5.6 [仅接受自适应思考](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#thinking-cant-be-disabled)，即由模型决定何时思考以及思考多少。关闭思考的请求会返回 400 `invalid_request_error`：

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

```text wrap
"thinking.type.between_tools" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
```

</Where>

<Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-5-5 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 5.5 or Claude Haiku 4.5">

```text wrap
"thinking.type.disabled" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
```

</Where>

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

在您当前的模型上，省略 `thinking` (csharp, go: `Thinking`) 的请求会在不思考的情况下运行。在 Claude Sonnet 5.6 上，它会在思考的情况下运行，且不返回错误。

</Where>

如果您的代码在不思考的情况下运行，请按以下步骤操作：

1. 发送 `thinking: {"type": "adaptive"}`，或省略该字段。
2. 从 `low` effort 开始。在该级别下，模型思考得更少，对较简单的请求可以跳过思考，并且较少检查自己的工作。
3. 按[适合您用例的量](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#thinking-off-use-cases)提高 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`)。
4. 在响应中[处理思考块](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#thinking-in-responses)。

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

之前，在 Claude Sonnet 5.5 上：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-5-5",
      "max_tokens": 4096,
      "thinking": {"type": "between_tools"},
      "output_config": {"effort": "high"},
      "messages": [{"role": "user", "content": "..."}]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-sonnet-5-5 \
    --max-tokens 4096 \
    --thinking '{type: between_tools}' \
    --output-config '{effort: high}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-sonnet-5-5",
      max_tokens=4096,
      thinking={"type": "between_tools"},
      output_config={"effort": "high"},
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-sonnet-5-5",
    max_tokens: 4096,
    thinking: { type: "between_tools" },
    output_config: { effort: "high" },
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5_5,
      MaxTokens = 4096,
      Thinking = new ThinkingConfigBetweenTools(),
      OutputConfig = new() { Effort = Effort.High },
      Messages = [new UserMessageParam { Content = "..." }],
  });
  ```

  ```go Go
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet5_5,
  	MaxTokens: 4096,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfBetweenTools: &anthropic.ThinkingConfigBetweenToolsParam{},
  	},
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortHigh,
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_5_5)
      .maxTokens(4096L)
      .thinking(ThinkingConfigBetweenTools.builder().build())
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.HIGH)
          .build())
      .addUserMessage("...")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_SONNET_5_5,
      maxTokens: 4096,
      thinking: ThinkingConfigBetweenTools::with(),
      outputConfig: OutputConfig::with(effort: Effort::HIGH),
      messages: [['role' => 'user', 'content' => '...']],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_5_5,
    max_tokens: 4096,
    thinking: Anthropic::ThinkingConfigBetweenTools.new,
    output_config: { effort: Anthropic::OutputConfig::Effort::HIGH },
    messages: [{ role: "user", content: "..." }]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5_5)
      .max_tokens(4096)
      .thinking(ThinkingConfigParam::between_tools())
      .output_config(OutputConfig::new().effort(EffortLevel::High))
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

</Where>

<Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-5-5 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 5.5 or Claude Haiku 4.5">

之前，在 Claude Sonnet 5 等模型上：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-5",
      "max_tokens": 4096,
      "thinking": {"type": "disabled"},
      "output_config": {"effort": "high"},
      "messages": [{"role": "user", "content": "..."}]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-sonnet-5 \
    --max-tokens 4096 \
    --thinking '{type: disabled}' \
    --output-config '{effort: high}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-sonnet-5",
      max_tokens=4096,
      thinking={"type": "disabled"},
      output_config={"effort": "high"},
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-sonnet-5",
    max_tokens: 4096,
    thinking: { type: "disabled" },
    output_config: { effort: "high" },
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5,
      MaxTokens = 4096,
      Thinking = new ThinkingConfigDisabled(),
      OutputConfig = new() { Effort = Effort.High },
      Messages = [new UserMessageParam { Content = "..." }],
  });
  ```

  ```go Go
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet5,
  	MaxTokens: 4096,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfDisabled: &anthropic.ThinkingConfigDisabledParam{},
  	},
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortHigh,
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_5)
      .maxTokens(4096L)
      .thinking(ThinkingConfigDisabled.builder().build())
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.HIGH)
          .build())
      .addUserMessage("...")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_SONNET_5,
      maxTokens: 4096,
      thinking: ThinkingConfigDisabled::with(),
      outputConfig: OutputConfig::with(effort: Effort::HIGH),
      messages: [['role' => 'user', 'content' => '...']],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_5,
    max_tokens: 4096,
    thinking: Anthropic::ThinkingConfigDisabled.new,
    output_config: { effort: Anthropic::OutputConfig::Effort::HIGH },
    messages: [{ role: "user", content: "..." }]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5)
      .max_tokens(4096)
      .thinking(ThinkingConfigParam::disabled())
      .output_config(OutputConfig::new().effort(EffortLevel::High))
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

</Where>

之后，在 Claude Sonnet 5.6 上：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-5-6",
      "max_tokens": 20000,
      "thinking": {"type": "adaptive"},
      "output_config": {"effort": "low"},
      "messages": [{"role": "user", "content": "..."}]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-sonnet-5-6 \
    --max-tokens 20000 \
    --thinking '{type: adaptive}' \
    --output-config '{effort: low}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-sonnet-5-6",
      max_tokens=20000,
      thinking={"type": "adaptive"},
      output_config={"effort": "low"},
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-sonnet-5-6",
    max_tokens: 20000,
    thinking: { type: "adaptive" },
    output_config: { effort: "low" },
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5_6,
      MaxTokens = 20000,
      Thinking = new ThinkingConfigAdaptive(),
      OutputConfig = new() { Effort = Effort.Low },
      Messages = [new UserMessageParam { Content = "..." }],
  });
  ```

  ```go Go
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet5_6,
  	MaxTokens: 20000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
  	},
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortLow,
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_5_6)
      .maxTokens(20000L)
      .thinking(ThinkingConfigAdaptive.builder().build())
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.LOW)
          .build())
      .addUserMessage("...")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_SONNET_5_6,
      maxTokens: 20000,
      thinking: ThinkingConfigAdaptive::with(),
      outputConfig: OutputConfig::with(effort: Effort::LOW),
      messages: [['role' => 'user', 'content' => '...']],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_5_6,
    max_tokens: 20000,
    thinking: Anthropic::ThinkingConfigAdaptive.new,
    output_config: { effort: Anthropic::OutputConfig::Effort::LOW },
    messages: [{ role: "user", content: "..." }]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5_6)
      .max_tokens(20_000)
      .thinking(ThinkingConfigParam::adaptive())
      .output_config(OutputConfig::new().effort(EffortLevel::Low))
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

思考需要时间并消耗输出令牌。下表显示了对于原本在不思考情况下运行的代码，在 `low` effort 下应增加多少空间：

| 用例 | 建议 | `max_tokens` 增加量 |
| ----- | ----- | ----- |
| 编码、智能体和文档 | 迁移到 Claude Sonnet 5.6。 | 约 16,000 |
| 分类器 | 迁移到 Claude Sonnet 5.6。 | 约 1,024 |
| 聊天和支持 | 先进行测试，因为回复可能会更晚开始。 | 约 1,024 |

如果新的限制大于 21,333，SDK 要求您[以流式传输方式接收响应](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#long-requests)。

如果您需要快速响应，请按顺序尝试以下选项：

1. 使用 `low` effort。
2. 如果响应仍然太慢，[提示模型减少思考](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6#migrate-from-thinking-off)。这可能会降低质量，尤其是在需要推理的任务上。
3. 只有在上述两种方法都不够快时，<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">才继续在关闭思考的情况下使用 Claude Sonnet 5.5。</Where> <Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-5-5 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 5.5 or Claude Haiku 4.5">才使用 Claude Sonnet 5.5，它使用 `"between_tools"` 而不是 `"disabled"` 来[关闭思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/turn-off)。</Where>

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

### 思考预算会返回错误

Claude Sonnet 5.6 会以 400 错误拒绝 `thinking: {"type": "enabled", "budget_tokens": N}`：

```text wrap
"thinking.type.enabled" is not supported for this model. Use "thinking.type.adaptive" and "output_config.effort" to control thinking behavior.
```

请用自适应思考和 effort 级别替换预算。预算与级别之间没有固定的对应关系，因此请从 `medium` 开始测试两到三个级别。要继续获取思考文本，还需[请求摘要](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#show-thinking-text)。

之前，在 Claude Sonnet 4.6 等模型上：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-4-6",
      "max_tokens": 16000,
      "thinking": {
        "type": "enabled",
        "budget_tokens": 10000
      },
      "messages": [
        {
          "role": "user",
          "content": "..."
        }
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-sonnet-4-6 \
    --max-tokens 16000 \
    --thinking '{type: enabled, budget_tokens: 10000}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-sonnet-4-6",
      max_tokens=16000,
      thinking={"type": "enabled", "budget_tokens": 10000},
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-sonnet-4-6",
    max_tokens: 16000,
    thinking: { type: "enabled", budget_tokens: 10000 },
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeSonnet4_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigEnabled(budgetTokens: 10000),
      Messages = [new UserMessageParam { Content = "..." }]
  };

  var response = await client.Messages.Create(parameters);
  Console.WriteLine(response);
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet4_6,
  	MaxTokens: 16000,
  	Thinking:  anthropic.ThinkingConfigParamOfEnabled(10000),
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_4_6)
      .maxTokens(16000L)
      .enabledThinking(10000L)
      .addUserMessage("...")
      .build();

  Message response = client.messages().create(params);
  IO.println(response);
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 16000,
      messages: [['role' => 'user', 'content' => '...']],
      model: Model::CLAUDE_SONNET_4_6,
      thinking: ['type' => 'enabled', 'budgetTokens' => 10000],
  );
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_4_6,
    max_tokens: 16000,
    thinking: {
      type: "enabled",
      budget_tokens: 10000
    },
    messages: [
      { role: "user", content: "..." }
    ]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet4_6)
      .max_tokens(16_000)
      .thinking(ThinkingConfigParam::enabled(10_000))
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

之后，在 Claude Sonnet 5.6 上：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-5-6",
      "max_tokens": 16000,
      "thinking": {
        "type": "adaptive"
      },
      "output_config": {
        "effort": "medium"
      },
      "messages": [
        {
          "role": "user",
          "content": "..."
        }
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-sonnet-5-6 \
    --max-tokens 16000 \
    --thinking '{type: adaptive}' \
    --output-config '{effort: medium}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-sonnet-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive"},
      output_config={"effort": "medium"},  # or "max", "xhigh", "high", "low"
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-sonnet-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive" },
    output_config: { effort: "medium" }, // or "max", "xhigh", "high", "low"
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive(),
      OutputConfig = new OutputConfig { Effort = Effort.Medium }, // or Max, Xhigh, High, Low
      Messages = [new UserMessageParam { Content = "..." }]
  };

  var response = await client.Messages.Create(parameters);
  Console.WriteLine(response);
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
  	},
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortMedium, // or Max, Xhigh, High, Low
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder().build())
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.MEDIUM) // or MAX, XHIGH, HIGH, LOW
          .build())
      .addUserMessage("...")
      .build();

  Message response = client.messages().create(params);
  IO.println(response);
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 16000,
      messages: [['role' => 'user', 'content' => '...']],
      model: Model::CLAUDE_SONNET_5_6,
      thinking: ['type' => 'adaptive'],
      outputConfig: ['effort' => 'medium'], // or 'max', 'xhigh', 'high', 'low'
  );
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_5_6,
    max_tokens: 16000,
    thinking: {
      type: "adaptive"
    },
    output_config: {
      effort: "medium" # or "max", "xhigh", "high", "low"
    },
    messages: [
      { role: "user", content: "..." }
    ]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5_6)
      .max_tokens(16_000)
      .thinking(ThinkingConfigParam::adaptive())
      .output_config(OutputConfig::new().effort(EffortLevel::Medium)) // or Max, XHigh, High, Low
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

</Where>

### 响应可能以思考块开头

Claude Sonnet 5.6 的任何响应都[可能以 `thinking` 块开头](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#responses-can-start-with-thinking-blocks)。请检查您的代码是否能处理它们：

* **按 `type` 读取内容块：**&#x5F53; `thinking` 块排在最前面时，读取 `content[0].text` 的代码会出错。
* **回传这些块：**&#x5728;工具使用循环中，[原样回传每个 `thinking` 块](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#send-thinking-blocks-back)，包括空块。
* **检查停止原因：**&#x601D;考[按输出计费](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/pricing)，并计入 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`)。响应可能在产生任何文本之前就以 [`stop_reason: "max_tokens"`](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting#stopped-at-max-tokens) 停止。

#### 显示思考文本或进度更新

默认情况下，`thinking` 块只有签名而没有文本。这会隐藏模型的推理以及它在工具调用之间编写的[进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates)。<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">通过 `between_tools` 显示这些更新的界面将不再显示它们。</Where> <Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-5-5 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 5.5 or Claude Haiku 4.5">您当前的模型在 `text` 块中返回这些更新。在 Claude Sonnet 5.6 上，超过一两句话的更新会出现在 `thinking` 块中，因此您的界面将不再显示它。</Where>

要获取文本，请在您的[思考配置](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#display-values)中将 `display` (ruby: `display_`; csharp, go: `Display`) 设置为以下值之一：

* **`"updates"`：**&#x4EC5;返回每条进度更新的摘要。它需要 `thinking-display-updates-2026-08-18` beta 标头。
* **`"summarized"`：**&#x8FD4;回推理摘要以及进度更新。<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">这是您当前模型的默认值。</Where>

然后，按到达顺序渲染 `text` 块和非空的 `thinking` 块。您也可以在提示中[要求提供进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6#user-facing-progress-updates)。

### 编辑较早的轮次默认会返回错误

当您回传思考块时，API 会[检查其之前的内容是否有任何更改](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#editing-earlier-turns)：系统提示、工具以及每条较早的消息。默认情况下，未通过此[前缀检查](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#prefix-check)的请求会返回["bound to a different conversation" 400 错误](https://platform.claude.com/docs/zh-CN/api/errors#thinking-block-conversation-mismatch)。

您当前的模型<Where from-model="sonnet-5-5 haiku-5-5" label="Claude Sonnet 5.5 or Claude Haiku 5.5">[可能会接受同样的请求](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#possible-400-error)</Where> <Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">不会运行此检查</Where>，因此在那里正常工作的代码仍可能失败。在切换之前，请将您的对话改为仅追加：

1. [检查您的代码中是否有编辑](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#what-to-check)。如果由 Claude Agent SDK 等产品管理您的历史记录，您[可能无需做任何更改](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#who-is-affected)。
2. 替换每处编辑。例如，您可以[在不编辑的情况下更改指令或工具](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/change-tools-or-instructions)。
3. 如果某个 MCP 服务器的工具列表可能变化，请[固定该列表](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#pin-mcp-tool-list)。
4. 在批处理之外，在 Claude Sonnet 5.6 上进行测试。[未通过检查的批处理项](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation#batches)默认不返回错误，并且 API 可能会丢弃其中未通过检查的块。

本指南中的某些步骤会更改您的系统提示或工具。<Where from-model="sonnet-5-5 haiku-5-5" label="Claude Sonnet 5.5 or Claude Haiku 5.5">请在新对话中进行这些更改，因为该检查也涵盖您当前模型的思考块。如果正在进行的对话需要编辑或已经包含编辑，请在当前模型上完成该对话，或[丢弃未通过检查的块](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#drop-failing-blocks)。</Where> <Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">您可以在切换时进行这些更改。如果对话中已经包含来自[具有保留思考功能的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#outcomes)的块，还需[丢弃未通过检查的块](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#drop-failing-blocks)。</Where>

#### 如果无法避免编辑

发送 `thinking-binding-controls-2026-08-01` beta 标头，并在该对话余下的请求中始终将 `prefix_mismatch_behavior` (java, php: `prefixMismatchBehavior`; csharp, go: `PrefixMismatchBehavior`) 设置为 `"drop_block"`：

```json
{
  "model": "claude-sonnet-5-6",
  "max_tokens": 16000,
  "thinking": {
    "type": "adaptive",
    "block_binding": { "prefix_mismatch_behavior": "drop_block" }
  },
  "messages": [{ "role": "user", "content": "..." }]
}
```

API 会丢弃未通过检查的思考块，并将它们列在响应顶层的 `input_transformations` (java, php: `inputTransformations`; csharp, go: `InputTransformations`) 数组中。请将 `"drop_block"` 视为权宜之计，因为[丢弃块可能会增加输出令牌](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation#drop-block-cost)。

<Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-5-5 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 5.5 or Claude Haiku 4.5">

### 不支持强制工具使用

Claude Sonnet 5.6 会以 400 错误拒绝类型为 `any` 或 `tool` 的 `tool_choice` (java, php: `toolChoice`; csharp, go: `ToolChoice`)，包括在[令牌计数](https://platform.claude.com/docs/zh-CN/build-with-claude/token-counting)端点上：

```text wrap
tool_choice: type "tool" and "any" are not supported for this model.
```

要替换强制工具使用，请按以下步骤操作：

1. 发送 `tool_choice: {"type": "auto"}`。这样模型可以在不调用工具的情况下作答，因此请在代码中处理这种情况。
2. 在提示中说明何时使用该工具。
3. 将工具标记为 `strict: true`，并在其 schema 中的每个对象上设置 `additionalProperties: false`。[严格工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/strict-tool-use)支持 [JSON Schema 的一个子集](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#json-schema-limitations)。
4. 对于严格工具，更新您的 [schema 关键字](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#schema-keywords)和[响应处理](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#schema-checks)。

之前，在 Claude Sonnet 5 等模型上：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-5",
      "max_tokens": 1024,
      "tools": [{
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "input_schema": {
          "type": "object",
          "properties": {
            "location": {
              "type": "string",
              "description": "The city and state, e.g. San Francisco, CA"
            }
          },
          "required": ["location"],
          "additionalProperties": false
        }
      }],
      "tool_choice": {"type": "tool", "name": "get_weather"},
      "messages": [{"role": "user", "content": "What is the weather in Paris?"}]
    }'
  ```

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-sonnet-5
  max_tokens: 1024
  tools:
    - name: get_weather
      description: Get the current weather in a given location
      input_schema:
        type: object
        properties:
          location:
            type: string
            description: The city and state, e.g. San Francisco, CA
        required: [location]
        additionalProperties: false
  tool_choice:
    type: tool
    name: get_weather
  messages:
    - role: user
      content: What's the weather in Paris?
  YAML
  ```

  ```python Python
  client.messages.create(
      model="claude-sonnet-5",
      max_tokens=1024,
      tools=tools,
      tool_choice={"type": "tool", "name": "get_weather"},
      messages=[{"role": "user", "content": "What's the weather in Paris?"}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-sonnet-5",
    max_tokens: 1024,
    tools,
    tool_choice: { type: "tool", name: "get_weather" },
    messages: [{ role: "user", content: "What's the weather in Paris?" }]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5,
      MaxTokens = 1024,
      Tools = [.. tools],
      ToolChoice = new ToolChoiceTool { Name = "get_weather" },
      Messages = [new UserMessageParam { Content = "What's the weather in Paris?" }],
  });
  ```

  ```go Go
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:      anthropic.ModelClaudeSonnet5,
  	MaxTokens:  1024,
  	Tools:      tools,
  	ToolChoice: anthropic.ToolChoiceParamOfTool("get_weather"),
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("What's the weather in Paris?")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_5)
      .maxTokens(1024L)
      .tools(tools)
      .toolChoice(ToolChoiceTool.of("get_weather"))
      .addUserMessage("What's the weather in Paris?")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_SONNET_5,
      maxTokens: 1024,
      tools: $tools,
      toolChoice: ToolChoiceTool::with(name: 'get_weather'),
      messages: [['role' => 'user', 'content' => "What's the weather in Paris?"]],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_5,
    max_tokens: 1024,
    tools: tools,
    tool_choice: Anthropic::ToolChoiceTool.new(name: "get_weather"),
    messages: [{ role: "user", content: "What's the weather in Paris?" }]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5)
      .max_tokens(1024)
      .tools(tools)
      .tool_choice(ToolChoice::tool("get_weather"))
      .messages([MessageParam::user("What's the weather in Paris?")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

之后，在 Claude Sonnet 5.6 上：

<CodeGroup>
  ```bash cURL
  # 启用严格工具使用
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-5-6",
      "max_tokens": 1024,
      "tools": [{
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "input_schema": {
          "type": "object",
          "properties": {
            "location": {
              "type": "string",
              "description": "The city and state, e.g. San Francisco, CA"
            }
          },
          "required": ["location"],
          "additionalProperties": false
        },
        "strict": true
      }],
      "tool_choice": {"type": "auto"},
      "messages": [{
        "role": "user",
        "content": "What is the weather in Paris? Use the get_weather tool."
      }]
    }'
  ```

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-sonnet-5-6
  max_tokens: 1024
  tools:
    - name: get_weather
      description: Get the current weather in a given location
      input_schema:
        type: object
        properties:
          location:
            type: string
            description: The city and state, e.g. San Francisco, CA
        required: [location]
        additionalProperties: false
      # 启用严格工具使用
      strict: true
  tool_choice:
    type: auto
  messages:
    - role: user
      content: What's the weather in Paris? Use the get_weather tool.
  YAML
  ```

  ```python Python
  client.messages.create(
      model="claude-sonnet-5-6",
      max_tokens=1024,
      # 启用严格工具使用
      tools=[{**tool, "strict": True} for tool in tools],
      tool_choice={"type": "auto"},
      messages=[
          {
              "role": "user",
              "content": "What's the weather in Paris? Use the get_weather tool.",
          }
      ],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-sonnet-5-6",
    max_tokens: 1024,
    // 启用严格工具使用
    tools: tools.map((tool) => ({ ...tool, strict: true })),
    tool_choice: { type: "auto" },
    messages: [
      {
        role: "user",
        content: "What's the weather in Paris? Use the get_weather tool."
      }
    ]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5_6,
      MaxTokens = 1024,
      // 启用严格工具使用
      Tools = [.. tools.Select(tool => tool with { Strict = true })],
      ToolChoice = new ToolChoiceAuto(),
      Messages =
      [
          new UserMessageParam
          {
              Content = "What's the weather in Paris? Use the get_weather tool.",
          },
      ],
  });
  ```

  ```go Go
  // 启用严格工具使用
  var strictTools []anthropic.ToolUnionParam
  for _, tool := range tools {
  	strictTool := *tool.OfTool
  	strictTool.Strict = anthropic.Bool(true)
  	strictTools = append(strictTools, anthropic.ToolUnionParam{OfTool: &strictTool})
  }
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:      anthropic.ModelClaudeSonnet5_6,
  	MaxTokens:  1024,
  	Tools:      strictTools,
  	ToolChoice: anthropic.ToolChoiceUnionParam{OfAuto: &anthropic.ToolChoiceAutoParam{}},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(
  			anthropic.NewTextBlock("What's the weather in Paris? Use the get_weather tool."),
  		),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_5_6)
      .maxTokens(1024L)
      // 启用严格工具使用
      .tools(tools.stream()
          .map(tool -> tool.tool()
              .map(customTool -> customTool.toBuilder()
                  .strict(true)
                  .build())
              .map(ToolUnion::ofTool)
              .orElse(tool))
          .toList())
      .toolChoice(ToolChoiceAuto.builder().build())
      .addUserMessage("What's the weather in Paris? Use the get_weather tool.")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_SONNET_5_6,
      maxTokens: 1024,
      // 启用严格工具使用
      tools: array_map(fn (Tool $tool) => $tool->withStrict(true), $tools),
      toolChoice: ToolChoiceAuto::with(),
      messages: [
          [
              'role' => 'user',
              'content' => "What's the weather in Paris? Use the get_weather tool.",
          ],
      ],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_5_6,
    max_tokens: 1024,
    # 启用严格工具使用
    tools: tools.map { |tool| tool.merge(strict: true) },
    tool_choice: Anthropic::ToolChoiceAuto.new,
    messages: [
      { role: "user", content: "What's the weather in Paris? Use the get_weather tool." }
    ]
  )
  ```

  ```rust Rust
  let question = MessageParam::user("What's the weather in Paris? Use the get_weather tool.");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5_6)
      .max_tokens(1024)
      // 启用严格工具使用
      .tools(tools.map(|tool| tool.strict(true)))
      .tool_choice(ToolChoice::auto())
      .messages([question])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

在您自己的请求中，请设置 effort 级别并[为思考预留空间](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#thinking-off-use-cases)，否则响应可能会在工具调用之前停止。仅在需要的工具上设置 `strict: true`。MCP、计算机使用和浏览器使用工具集不接受它。

</Where>

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

### 采样参数会返回错误

如果请求体中包含 `temperature`、`top_p` 或 `top_k`，即使它们是默认值，Claude Sonnet 5.6 也会返回 400 错误。请删除它们，改为通过提示引导模型。`2026-10-21` 之前的 API 版本仅在值为非默认值，或同时使用 `temperature` 和 `top_p` 时才返回该错误。

</Where>

<Where from-model="sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

### 预填充会返回错误

Claude Sonnet 5.6 会以 400 错误拒绝预填充的最后一个助手轮次：

```text wrap
This model does not support assistant message prefill. The conversation must end with a user message.
```

根据每个预填充的用途进行替换：

* **输出格式：**&#x4F7F;用[结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs)，并更新您的 [schema 关键字](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#schema-keywords)和[响应处理](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#schema-checks)。对于分类，您也可以改用带有枚举字段的工具。
* **开场白：**&#x5728;系统提示中要求直接作答。
* **不必要的拒绝：**&#x5728;用户消息中给出清晰的指令通常就足够了。
* **续写：**&#x5C06;其移到用户消息中，例如"Your previous response was interrupted and ended with `[previous_response]`. Continue from where you left off."
* **上下文提醒：**&#x5C06;其放在用户轮次中。

</Where>

### 结构化输出针对罕见的 schema 不匹配情况新增了停止原因

不匹配您 schema 的响应可能带有 `schema_enforcement_failed` 停止原因，而您当前的模型不会返回该停止原因。Amazon Bedrock 则会返回错误。这适用于[结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs)和[严格工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/strict-tool-use)。要了解更多信息，请参阅[结构化输出故障排除](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed)。

请更新您的请求：

* **允许值缺失：**&#x5982;果 schema 要求的值在您的源文本中不存在，模型可能会编造一个值或无法匹配 schema。请为该值允许 `null`，例如在 `anyOf` 中添加 `{"type": "null"}` 分支。仅在提示中要求返回 `null` 是不够的。
* **在 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) 中预留空间：**&#x54CD;应使用的输出令牌可能比其返回的更多。请预留约为预期输出（包括思考）两倍的空间。

然后，迁移到[您的 SDK 的最新版本](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview#latest-versions)，并更新读取响应的代码：

* **先检查停止原因：**&#x4EC5;在 `end_turn` 时使用 JSON 输出，仅在 `tool_use` 时运行工具调用。
* **处理 `schema_enforcement_failed`：**&#x4E22;弃该响应，并进行有限次数的重试。
* **从最后一个 `text` 块读取 JSON：**&#x8F83;早的块可能包含不完整的 JSON。
* **按键名读取值：**&#x5B57;段可能不遵循您 schema 中的顺序。
* **捕获解析错误：**&#x5728; Python 和 TypeScript 中，`client.messages.parse()` 可能会引发 JSON 错误。
* **重试 429 和 529 错误：**&#x41;PI 在[编译 JSON 输出 schema](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#schema-compilation) 时可能会返回这些错误。

如果您使用流式传输，还需进行两项更改：

* **提高较短的空闲超时：**&#x8F93;出以更大的片段到达，事件之间最长可间隔 30 秒。
* **丢弃不完整的工具调用：**&#x5982;果某个调用没有 `content_block_stop` 事件，请不要运行或回传它。该流可能以 `error` 事件结束。

### 大多数非标准 schema 关键字会返回错误

使用结构化输出或严格工具时，大多数[不属于 JSON Schema 的关键字](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#schema-keywords)会返回 400 错误。请删除它们，并将 `nullable` 替换为列出原始 schema 和 `{"type": "null"}` 的 `anyOf`。在进行中的对话里更改工具的 schema [算作一次编辑](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged)。

其他 [JSON Schema 限制](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#json-schema-limitations)仍然适用，但[复杂度限制](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#explicit-limits)比 Claude 5.5 及更早模型更高。一个请求可以包含 256 个严格工具，而不是 20 个，并且对可选参数和联合类型参数的限制不再适用。

<Where from-model="sonnet-4-5 haiku-4-5" label="Claude Sonnet 4.5 or Claude Haiku 4.5">

### `output_format` 参数可能返回错误

在没有 `structured-outputs-2025-11-13` beta 标头的情况下，已弃用的 `output_format` 参数会返回 400 错误。请将其值[移到](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs#migrating-from-the-beta) `output_config.format` (ruby: `output_config.format_`; java, php: `outputConfig.format`; csharp, go: `OutputConfig.Format`)。

</Where>

### 计算机使用需要工具集

Claude Sonnet 5.6 通过 `computer_toolset_20260801` 工具集支持[计算机使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/computer-use-tool)，对所有较早的工具版本均返回 400 错误。<Where from-model="sonnet-5-5 haiku-5-5" label="Claude Sonnet 5.5 or Claude Haiku 5.5">这[会影响 Amazon Bedrock 上的代码](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#computer-use-toolset)，因为您当前的模型在那里接受 `computer_20251124`。</Where>

要从较早的版本迁移，请按以下步骤操作：

1. 用工具集替换该工具，并删除该工具的 beta 标头。
2. [更新您的请求和智能体循环](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/computer-use-tool#migrate-from-computer-20251124)。使用工具集时，Claude 可以在一个轮次中发送多个操作。
3. 删除所有 `fine-grained-tool-streaming-2025-05-14` beta 标头，该标头与工具集一起使用时会返回 400 错误。请改为在每个需要的用户定义工具上设置 `eager_input_streaming: true`。

<Where from-model="sonnet-4" label="Claude Sonnet 4">

### 较早的工具版本需要更新

Claude Sonnet 5.6 仅接受 `text_editor_20250728` 版本的[文本编辑器工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/text-editor-tool)。将该工具命名为 `str_replace_based_edit_tool`，并删除所有处理 `undo_edit` 命令的代码。如果您使用代码执行，还需[升级到 `code_execution_20260521`](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/code-execution-tool#upgrade-to-latest-tool-version)。

</Where>

<Where from-model="sonnet-5-5 sonnet-5 sonnet-4-6 haiku-5-5 haiku-4-5" label="Claude Sonnet 5.5 or Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Haiku 5.5 or Claude Haiku 4.5">

### Advisor 工具接受的顾问更少

使用处于 beta 阶段的 [Advisor 工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/advisor-tool)时，Claude Sonnet 5.6 [仅接受以下顾问](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#advisor-tool)：

* Claude Mythos 5.2、Claude Mythos 5.1、Claude Mythos 5
* Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5
* Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5
* Claude Sonnet 5.6 本身

请替换任何其他顾问（例如 Claude Sonnet 5.5 或 Claude Opus 4.8），否则请求会返回 400 错误。顾问的建议会以加密形式在 `advisor_redacted_result` 块中返回，因此您的代码无法读取它。

</Where>

### 某些 MCP 服务器名称会返回错误

使用 [MCP 连接器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector)时，Claude Sonnet 5.6 会[拒绝](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#mcp-server-names)为空、过长或包含不受支持字符（例如 `localhost:8080` 中的冒号）的服务器名称。400 错误会给出相关限制。由 ASCII 字母、数字、连字符和下划线组成的短名称（例如 `example-mcp`）无需更改。要测试其他名称，请向 Claude Sonnet 5.6 发送一个列出这些服务器的请求。

要修复被拒绝的名称，请在 `mcp_servers` (java, php: `mcpServers`; csharp: `McpServers`; go: `MCPServers`) 和 `tools` (csharp, go: `Tools`) 中重命名该服务器。在进行中的对话里，还需更新您回传的每个 `mcp_tool_use` 块的 `server_name` (java, php: `serverName`; csharp, go: `ServerName`)。由于这会编辑较早的轮次，请在该对话余下的请求中始终[使用 `"drop_block"`](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#drop-failing-blocks)。

<Where from-model="sonnet-5-5 sonnet-5 sonnet-4-6 haiku-5-5" label="Claude Sonnet 5.5 or Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Haiku 5.5">

### 扩展批处理输出不可用

`output-300k-2026-03-24` beta 标头[不会提高 Claude Sonnet 5.6 的输出限制](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#extended-batch-output)。在[批处理请求](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing#extended-output-beta)中，请将 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) 保持在 128,000 或以下，并将更长的输出拆分到多个请求中。否则，API 会创建批处理，但每个超出限制的请求都会得到 `errored` 结果。

</Where>

<Where from-model="sonnet-4" label="Claude Sonnet 4">

### 响应可能在达到上下文窗口限制时停止

当响应填满上下文窗口时，Claude Sonnet 5.6 会以 `model_context_window_exceeded` 停止。请将该值添加到[处理停止原因](https://platform.claude.com/docs/zh-CN/build-with-claude/handling-stop-reasons)的代码中。

</Where>

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

### Google Cloud 区域端点不提供该模型

在 Claude Models on Google Cloud (Google managed) 上，区域端点不提供 Claude Sonnet 5.6。请使用[全局或多区域端点](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed#global-multi-region-and-regional-endpoints)。

</Where>

## 其他变更

即使每个请求都成功，这些变更也可能影响您的应用程序：

<Where from-model="sonnet-5-5 sonnet-5 sonnet-4-6" label="Claude Sonnet 5.5 or Claude Sonnet 5 or Claude Sonnet 4.6">

* **默认 effort：**&#x672A;设置 effort 级别的请求以 `medium` 运行，而不是 `high`。设置 `high` 以保持该级别，或[测试多个级别](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#recommended-changes)。

</Where>

* **思考摘要：**&#x6BCF;个摘要[仅在推理结束后才到达](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream)。如果您以流式传输方式接收摘要，请[以其他方式显示进度](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#showing-progress)，或将其替换为处于 beta 阶段的[思考标题](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/titles)。如果您使用 LiteLLM 或等待文本的客户端，请[避免在 Claude 思考时超时](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#avoiding-timeouts)。

* **模型切换：**&#x5F53;路由器、回滚或回退[将对话转移到另一个模型](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking#switching-models)时，请继续发送完整的历史记录。API 会丢弃目标模型无法读取的思考块，并且不对其计费。

  * **切换到 Claude Sonnet 5.6：**&#x63A8;理仅从 Claude Sonnet 5.5 或更早版本、Claude Opus 5.5 或更早版本以及 Claude Haiku 5.5 或更早版本延续过来。
  * **从 Claude Sonnet 5.6 切换：**&#x63A8;理仅延续到 Claude Opus 5.6。如果对话切换回来，Claude Sonnet 5.6 会再次读取它自己的块。

<Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* **账户：**&#x43;laude Sonnet 5.6 的思考块[仅在生成它们的账户](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking#account-bound-thinking)或关联账户中有效。在任何其他账户中，API 会丢弃它们，因此请通过原始账户重放每个存储的对话。

</Where>

* **上下文编辑：**&#x4E0E; Claude 5.5 及更早模型不同，Claude Sonnet 5.6 在 [`clear_tool_uses_20250919`](https://platform.claude.com/docs/zh-CN/build-with-claude/context-editing) 清除旧工具结果之前不会收到警告。模型随后可能会再次获取这些结果。Claude Sonnet 5.5 和 Claude Sonnet 5.6 都可能编造已清除的值。[请检查您的智能体是否保留了它所需的结果](https://platform.claude.com/docs/zh-CN/build-with-claude/context-editing#using-with-the-memory-tool)。
* **已移除的工具：**&#x5728;对话中途从请求中删除工具[算作一次编辑](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged)。即使这不返回错误，Claude Sonnet 5.6 也可能继续调用该工具。请改为[使用 `tool_removal` 块移除工具](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/change-tools-or-instructions#tool-changes)，该功能处于 beta 阶段。
* **令牌计数：**&#x41;PI 为您的系统提示和工具添加的令牌数量可能不同，因此请在几个完整请求上比较令牌用量。<Where from-model="sonnet-5-5 sonnet-5 haiku-5-5" label="Claude Sonnet 5.5 or Claude Sonnet 5 or Claude Haiku 5.5">分词器与您当前模型的相同。</Where>

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

* **速率限制：**&#x5728; Claude API 上，Claude Sonnet 5.6 与 Claude Sonnet 5.5 共享[速率限制](https://platform.claude.com/docs/zh-CN/api/rate-limits)，包括任何自定义限制。它有自己的[爬坡限制](https://platform.claude.com/docs/zh-CN/api/rate-limits#ramp-limits)，因此请逐步迁移大流量。

</Where>

<Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

### 来自较早版本的变更

Claude Sonnet 5.6 还包括在您的模型之后发布的模型所带来的以下变更：

</Where>

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* **分词器：**&#x6839;据内容不同，相同的文本会产生大约多 30% 的令牌。请重新评估 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) 和您的成本估算。

* **图像：**[每张图像的限制](https://platform.claude.com/docs/zh-CN/build-with-claude/vision#evaluate-image-size)提高了：长边从 1,568 像素提高到 2,576 像素，视觉令牌从 1,568 个提高到 4,784 个。

  * **成本：**&#x4E00;张 2,000×1,500 的图像使用的令牌约为原来的 2.5 倍。
  * **坐标：**&#x5982;果您[重新缩放点或边界框坐标](https://platform.claude.com/docs/zh-CN/build-with-claude/vision-coordinates#rescale-coordinates-when-you-cannot-pre-resize)，请使用更高的限制。较低的限制可能会给出错误的坐标且不报错。

* **Priority Tier：**&#x43;laude Sonnet 5.6 不支持 [Priority Tier](https://platform.claude.com/docs/zh-CN/api/service-tiers#supported-models)。如果您有承诺用量，请在没有 Priority Tier 的情况下规划容量。

</Where>

<Where from-model="sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* **工具输入：**&#x5DE5;具调用参数的转义方式可能不同，因此请使用标准 JSON 解析器读取它们。<Where from-model="sonnet-4" label="Claude Sonnet 4">字符串值也会保留末尾的换行符，因此请检查需要精确匹配的代码。</Where>
* **上下文和输出：**[上下文窗口和输出限制](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/overview)更大。较早轮次的思考[保留在上下文中](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/context-and-caching#blocks-kept-by-model)并按输入计费，因此长对话的成本可能更高。

</Where>

<Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* **提示缓存：**[最小可缓存提示](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching#cache-limitations)从 <Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4">1,024</Where> <Where from-model="haiku-4-5" label="Claude Haiku 4.5">4,096</Where> 个令牌降至 512 个令牌，因此您可以缓存更短的提示。
* **对话中途的更改：**&#x5728;对话进行过程中，您可以[添加系统消息](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages)，还可以通过 beta 功能[更改工具](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages#mid-conversation-tool-changes)。

</Where>

### 拒绝和回退

Claude Sonnet 5.6 的安全分类器可能会拒绝您当前模型能够回答的请求。在读取内容之前，请检查 `stop_reason: "refusal"`。响应的 `stop_details` (java, php: `stopDetails`; csharp, go: `StopDetails`) 可以指明以下[拒绝类别](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories)之一。如果您选择启用默认回退，类别将决定由哪个模型重试该请求：

| 类别 | 含义 | 默认回退 |
| ----- | ----- | ----- |
| `"cyber"` | 该请求可能助长网络危害，例如恶意软件或漏洞利用开发。 | Claude Sonnet 5 |
| `"cryptanalysis"` | 该请求可能有助于旨在破解广泛使用的密码技术的研究。[数学及相关领域的良性研究](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#math-research-refusals)也可能触发此类别。 | Claude Sonnet 5.5 |
| `"bio"` | 该请求可能助长生物危害，例如危险的实验室方法。 | Claude Sonnet 5.5 |
| `"frontier_llm"` | 该请求可能涉及可能加速前沿 AI 开发的工作。 | Claude Sonnet 5 |
| `"reasoning_extraction"` | 该请求要求模型在响应文本中重现其内部推理。 | 无 |
| `"general_harms"` | 该请求属于其他使用政策领域。良性工作也可能触发此类别。 | 无 |

有关 `"frontier_llm"` 拒绝的背景信息，请参阅 Anthropic [关于 AI 研究安全防护的文章](https://www.anthropic.com/news/expanding-safeguards-ai-research)。

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

您当前的模型没有 `"cryptanalysis"` 类别，也没有针对 `"bio"` 的默认回退。如果您的代码根据类别进行分支处理，请添加 `"cryptanalysis"`。

</Where>

您可以通过两种方式在另一个模型上重试被拒绝的请求：

* **在服务器端：**&#x8981;使用默认回退，请发送 `fallbacks: "default"` 和 `server-side-fallback-2026-07-01` beta 标头。[服务端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback)在[支持它的平台](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback#feature-availability)上处于 beta 阶段。回退模型也必须接受该请求。例如，Claude Sonnet 5 不接受对话中途的工具更改。
* **在您的客户端：**&#x4F7F;用 [SDK 中间件](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback)或[您自己的重试](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model)。

如果您指定自己的回退模型，或在自己的重试中兑换[回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit)，允许的模型为 `claude-sonnet-5-5` 和 `claude-sonnet-5`。即使您指定了回退模型，`general_harms` 或 `reasoning_extraction` 拒绝仍然有效。对于 `reasoning_extraction`，请改为[修改提示](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction)。有关费用，请参阅[拒绝和回退的定价](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/pricing)。

某些类型的工作需要格外注意：

* **生命科学：**&#x8BE5;模型具有比 Claude Sonnet 5.5 [更广泛的生物学安全防护](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#biology-safeguards)。如果您组织的工作在 Claude API 上收到 `"bio"` 拒绝，请申请 [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program)。
* **安全：**&#x5982;果合法的安全工作收到 `"cyber"` 拒绝，请申请 [Cyber Verification Program](https://support.claude.com/en/articles/14604842-real-time-cyber-safeguards-on-claude-opus-and-sonnet)。该计划不会解除密码学方面的拒绝。
* **密码学和数学研究：**&#x43;laude Sonnet 5.6 可能会拒绝某些可能间接有助于破解已部署密码系统的[密码学、数学和理论计算机科学研究](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#math-research-refusals)。这包括一些看似与密码学无关的良性研究。这些拒绝属于 `"cryptanalysis"` 类别，因此默认回退会在 Claude Sonnet 5.5 上重试它们。

## 建议的更改

这些更改可帮助您以合理的成本获得最佳结果：

* **测试多个 effort 级别：**&#x5728;您自己的任务上比较质量和成本，因为同一级别产生的思考量可能与在其他模型上不同。

  * 从 `output_config.effort` (java, php: `outputConfig.effort`; csharp, go: `OutputConfig.Effort`) 设为 `medium`（默认值）开始；如果您的代码原本在不思考的情况下运行，则从 `low` 开始。
  * 在[五个 effort 级别](https://platform.claude.com/docs/zh-CN/build-with-claude/effort#recommended-effort-levels)中，最后再尝试 `max`。它可能会使用多得多的令牌却没有更好的结果，或达到 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) 而不返回任何文本。
  * 要在对话中途更改级别，请使用按消息设置的 effort，该功能在[支持的平台](https://platform.claude.com/docs/zh-CN/build-with-claude/effort-per-message#feature-availability)上处于 beta 阶段。

* **审查您的提示：**&#x60A8;为其他模型编写的指令在此模型上的效果可能不同。

  * 对照[为 Claude Sonnet 5.6 编写提示](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6)检查它们。<Where from-model="sonnet-4" label="Claude Sonnet 4">同时应用[提示最佳实践](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/claude-prompting-best-practices)。</Where>
  * 删除[要求写出推理的指令](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction)，例如在 `<thinking>` 标签中写出推理。它们可能导致 `"reasoning_extraction"` 拒绝。
  * 如果您需要时间表，请明确要求，并说明由谁来完成工作。当您给模型分配任务时，它的[时间估算](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#time-estimates)通常假设由它自己完成工作。

<Where from-model="sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* **删除 beta 标头：**&#x43;laude Sonnet 5.6 不需要您的代码可能发送的某些标头。

  * 删除 `context-1m-2025-08-07`。<Where from-model="sonnet-4" label="Claude Sonnet 4">同时删除 `output-128k-2025-02-19` 和 `token-efficient-tools-2025-02-19`。</Where>
  * 删除 `interleaved-thinking-2025-05-14`。自适应思考会自动在工具调用之间运行。
  * 在每个需要的用户定义工具上，将 `fine-grained-tool-streaming-2025-05-14` 替换为 [`eager_input_streaming: true`](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/fine-grained-tool-streaming)。与计算机使用或浏览器使用工具集一起使用时，该标头会返回 400 错误。

</Where>

## 迁移检查清单

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

其他起始模型需要比 Claude Sonnet 5.5 更多的步骤，因此请在 **迁移来源** 下选择您的模型。

</Where>

<Where from-model="sonnet-5-5 haiku-5-5" label="Claude Sonnet 5.5 or Claude Haiku 5.5">

如果某个步骤会更改您的系统提示或工具，请[在新对话中](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged)应用它。

</Where>

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

要迁移到 Claude Sonnet 5.6，请进行以下更改：

</Where>

<Where from-model="sonnet-5" label="Claude Sonnet 5">

要迁移到 Claude Sonnet 5.6，请进行以下更改：

</Where>

<Where from-model="sonnet-4-6" label="Claude Sonnet 4.6">

要迁移到 Claude Sonnet 5.6，请进行以下更改：

</Where>

<Where from-model="sonnet-4-5" label="Claude Sonnet 4.5">

要迁移到 Claude Sonnet 5.6，请进行以下更改：

</Where>

<Where from-model="sonnet-4" label="Claude Sonnet 4">

要迁移到 Claude Sonnet 5.6，请进行以下更改：

</Where>

<Where from-model="haiku-5-5" label="Claude Haiku 5.5">

要迁移到 Claude Sonnet 5.6，请进行以下更改：

</Where>

<Where from-model="haiku-4-5" label="Claude Haiku 4.5">

要迁移到 Claude Sonnet 5.6，请进行以下更改：

</Where>

* [更新模型 ID](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#use-the-claude-sonnet-5-6-model-id)，并检查您的平台、部署、区域、SDK 和任何网关是否支持它。
* [将在不思考情况下运行的代码](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking)迁移到 `low` effort 的自适应思考，并[提高其输出限制](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#thinking-off-use-cases)。

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* 用 effort 级别[替换思考预算](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#sonnet-46-breaking-changes)。

</Where>

* 在响应中[处理思考块](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#thinking-in-responses)。
* 如果您显示思考文本或工具调用之间的文本，请[设置思考显示方式](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#show-thinking-text)。
* 如果您回传思考块，请[保持较早的轮次、系统提示和工具不变](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged)。

<Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-5-5 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 5.5 or Claude Haiku 4.5">

* 用 `auto` 和严格工具[替换强制工具使用](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#forced-tool-use)。

</Where>

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* [删除采样参数](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#sampling-parameters)，例如 `temperature`。

</Where>

<Where from-model="sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* [替换助手预填充](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#assistant-prefill)。

</Where>

* 如果您使用结构化输出或严格工具，请[处理不符合您 schema 的输出](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#schema-checks)。
* 从这些 schema 中[删除非标准关键字](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#schema-keywords)。

<Where from-model="sonnet-4-5 haiku-4-5" label="Claude Sonnet 4.5 or Claude Haiku 4.5">

* [替换 `output_format` 参数](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#output-format)。

</Where>

* 如果您使用较早版本的工具，请[迁移到计算机使用工具集](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#computer-use-toolset)。

<Where from-model="sonnet-4" label="Claude Sonnet 4">

* [更新文本编辑器和代码执行工具](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#tool-versions)。

</Where>

<Where from-model="sonnet-5-5 sonnet-5 sonnet-4-6 haiku-5-5 haiku-4-5" label="Claude Sonnet 5.5 or Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Haiku 5.5 or Claude Haiku 4.5">

* [替换模型拒绝的任何顾问](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#advisor-tool)，并预期建议将被加密。

</Where>

* [重命名 API 拒绝的任何 MCP 服务器](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#mcp-server-names)。

<Where from-model="sonnet-5-5 sonnet-5 sonnet-4-6 haiku-5-5" label="Claude Sonnet 5.5 or Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Haiku 5.5">

* 将[批处理请求限制](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#extended-batch-output)在 128,000 个输出令牌以内。

</Where>

<Where from-model="sonnet-4" label="Claude Sonnet 4">

* [处理上下文窗口停止原因](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#stop-reasons)。

</Where>

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* 如果您通过 Claude Models on Google Cloud (Google managed) 调用该模型，请[替换区域端点](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#regional-endpoints)。

</Where>

* 如果您以流式传输方式接收思考摘要、使用 LiteLLM 或使用等待文本的客户端，请[显示进度并避免超时](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#thinking-summaries)。
* 当对话切换模型时，[发送完整的历史记录](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#switching-models)。

<Where from-model="sonnet-5 sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 5 or Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* 通过生成存储对话的账户[重放这些对话](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#replay-thinking-blocks-through-the-producing-account)。

</Where>

* [测试会清除工具结果的智能体](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#context-editing-warning)。
* 如果您在对话中途移除工具，请[使用 `tool_removal` 块](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#other-changes)。
* 在几个完整请求上[比较令牌用量](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#other-changes)。

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

* 在 Claude API 上[逐步迁移大流量](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#other-changes)。

</Where>

<Where from-model="sonnet-4-6 sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.6 or Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* [为更多的文本和图像令牌做好预算](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#other-differences)，并更新任何重新缩放图像坐标的代码。
* 如果您有承诺用量，请[在没有 Priority Tier 的情况下规划容量](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#other-differences)。

</Where>

<Where from-model="sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* [检查您解析工具输入的方式](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#tool-input-escaping)。

</Where>

* [处理所有类别的拒绝](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#safety-classifiers-and-fallback)，并配置回退。
* [测试多个 effort 级别](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#recommended-changes)，设置其中一个，并衡量您的成本。
* [审查您的提示](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#recommended-changes)。

<Where from-model="sonnet-4-5 sonnet-4 haiku-4-5" label="Claude Sonnet 4.5 or Claude Sonnet 4 or Claude Haiku 4.5">

* [删除模型不需要的 beta 标头](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#remove-beta-headers)。

</Where>

* 在切换生产流量之前，先在开发环境中进行测试。

## 关于 Claude Sonnet 5.6 的更多信息

<CardGroup cols={3}>
  <Card title="Claude Sonnet 5.6" icon="book" href="https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/overview">
    模型 ID、限制和价格。
  </Card>

  <Card title="Claude Sonnet 5.6 的新功能" icon="sparkle" href="https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6">
    相对于 Claude Sonnet 5.5 的变更。
  </Card>

  <Card title="为 Claude Sonnet 5.6 编写提示" icon="lightbulb" href="https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6">
    您的提示中需要更改的内容。
  </Card>
</CardGroup>
