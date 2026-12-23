---
title: 关闭思考
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/turn-off
description: 在允许关闭思考的模型上，获取一个无需预先思考的回答。
featureMetadata:
  status: stable
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
  supportedModels:
    - claude-opus-5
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
    Claude API:
      availability: stable
      note: Claude Sonnet 5.5 接受 `between_tools`，需在 `high` 或更低的 effort 级别下使用。Claude Haiku 5.5 和 Claude Opus 5 接受 `disabled`，需在 `high` 或更低的 effort 级别下使用。
    Amazon Bedrock:
      availability: stable
      note: Claude Sonnet 5.5 接受 `between_tools`，需在 `high` 或更低的 effort 级别下使用。Claude Haiku 5.5 和 Claude Opus 5 接受 `disabled`，需在 `high` 或更低的 effort 级别下使用。
    Amazon Bedrock (bedrock-runtime):
      availability: stable
      note: Claude Sonnet 5.5 接受 `between_tools`，需在 `high` 或更低的 effort 级别下使用。Claude Haiku 5.5 和 Claude Opus 5 接受 `disabled`，需在 `high` 或更低的 effort 级别下使用。
    Claude Platform on AWS:
      availability: stable
      note: Claude Sonnet 5.5 接受 `between_tools`，需在 `high` 或更低的 effort 级别下使用。Claude Haiku 5.5 和 Claude Opus 5 接受 `disabled`，需在 `high` 或更低的 effort 级别下使用。
    Claude Models on Google Cloud (Anthropic managed):
      availability: stable
      note: Claude Sonnet 5.5 接受 `between_tools`，需在 `high` 或更低的 effort 级别下使用。Claude Haiku 5.5 和 Claude Opus 5 接受 `disabled`，需在 `high` 或更低的 effort 级别下使用。
    Claude Models on Google Cloud (Google managed):
      availability: stable
      note: Claude Sonnet 5.5 接受 `between_tools`，需在 `high` 或更低的 effort 级别下使用。Claude Haiku 5.5 和 Claude Opus 5 接受 `disabled`，需在 `high` 或更低的 effort 级别下使用。
    Microsoft Foundry:
      availability: stable
      note: Claude Sonnet 5.5 接受 `between_tools`，需在 `high` 或更低的 effort 级别下使用。Claude Haiku 5.5 和 Claude Opus 5 接受 `disabled`，需在 `high` 或更低的 effort 级别下使用。
---

**API 支持**：用法因产品而异。

* **Messages API**：将 `thinking.type` 设置为模型接受的值。
* **Managed Agents**：不可用。思考始终开启。 请改用[Effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)。

关闭思考会让 Claude 在回答请求前不先进行推理。这可以在简短的常规任务上节省时间和令牌（token），但会降低多步骤任务的质量。许多模型不允许关闭思考，而降低 effort（努力程度）是更好的第一步。

## 何时关闭思考

在以下情况下关闭思考：

* 您已测量发现某个简短任务在 `low` effort 下仍然太慢
* 您运行的代码是在无思考状态下构建和测试的，直到您能够重新测试它为止

当您希望获得更快或更便宜的响应时，请降低 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)，因为 Claude 仍然可以针对少见的困难请求进行思考。如果您只是想向用户隐藏思考文本，请将 `display` 设置为 `"omitted"`，这是思考配置中的[Display 取值](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#display-values)之一。Claude Sonnet 5.6 始终会进行思考。要从关闭思考的状态迁移到该模型，请[从 `low` effort 开始](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking)。

关闭思考仅在 Messages API 上可用。使用 Managed Agents 时，请降低代理模型的 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)。

## 关闭思考的作用

关闭思考后，Claude 会立即开始给出回答或进行第一次工具调用，并且响应中不包含推理块。effort 仍然作用于文本和工具调用。

适用于包括 Claude Sonnet 5.5 和 Claude Haiku 5.5 在内的模型。有关所有受支持的模型，请参阅[可用性](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/turn-off#feature-availability)。

## 为请求关闭思考

将 `thinking.type` 设置为您的模型所接受的值。一个模型接受这些值中的一个或都不接受，此时 `thinking` 不再接受其他字段。

| 值 | 适用情况 | 权衡 |
| ----- | ----- | ----- |
| `"disabled"` | 模型接受该值，如 Claude Haiku 5.5 | Claude 在该轮次中的任何时刻都不会思考。 |
| `"between_tools"` | 模型为 Claude Sonnet 5.5 | Claude 不会预先思考。[进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates)仍会以思考块的形式返回。 |

<Tabs>
  <Tab title="disabled">
    使用 `"disabled"` 时，响应只包含文本和工具调用。

    <CodeGroup>
      ```bash cURL wrap
      # 令牌来自 ant auth login。工作负载或密钥持有者会发送其自身的凭据。
      curl https://api.anthropic.com/v1/messages \
        -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
        -H "anthropic-version: 2026-10-21" \
        -H "content-type: application/json" \
        -d '{
          "model": "claude-haiku-5-5",
          "max_tokens": 1024,
          "thinking": {"type": "disabled"},
          "messages": [{
            "role": "user",
            "content": "Classify this support ticket as billing, bug, or feature request. Reply with the label only: I was charged twice for my March invoice."
          }]
        }'
      ```

      ```bash CLI
      ant messages create <<'YAML'
      model: claude-haiku-5-5
      max_tokens: 1024
      thinking:
        type: disabled
      messages:
        - role: user
          content: >-
            Classify this support ticket as billing, bug, or feature
            request. Reply with the label only: I was charged twice
            for my March invoice.
      YAML
      ```

      ```python Python
      client = anthropic.Anthropic()

      prompt = (
          "Classify this support ticket as billing, bug, or feature "
          "request. Reply with the label only: I was charged twice "
          "for my March invoice."
      )

      response = client.messages.create(
          model="claude-haiku-5-5",
          max_tokens=1024,
          thinking={"type": "disabled"},
          messages=[{"role": "user", "content": prompt}],
      )

      for block in response.content:
          if block.type == "text":
              print(block.text)
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const prompt =
        "Classify this support ticket as billing, bug, or feature " +
        "request. Reply with the label only: I was charged twice " +
        "for my March invoice.";

      const response = await client.messages.create({
        model: "claude-haiku-5-5",
        max_tokens: 1024,
        thinking: { type: "disabled" },
        messages: [{ role: "user", content: prompt }]
      });

      for (const block of response.content) {
        if (block.type === "text") {
          console.log(block.text);
        }
      }
      ```

      ```csharp C#
      AnthropicClient client = new();

      var prompt =
          "Classify this support ticket as billing, bug, or feature "
          + "request. Reply with the label only: I was charged twice "
          + "for my March invoice.";

      var response = await client.Messages.Create(new MessageCreateParams
      {
          Model = Model.ClaudeHaiku5_5,
          MaxTokens = 1024,
          Thinking = new ThinkingConfigDisabled(),
          Messages = [new UserMessageParam { Content = prompt }],
      });

      foreach (var block in response.Content)
      {
          if (block.TryPickText(out var text))
          {
              Console.WriteLine(text.Text);
          }
      }
      ```

      ```go Go
      client := anthropic.NewClient()

      prompt := "Classify this support ticket as billing, bug, or feature " +
      	"request. Reply with the label only: I was charged twice " +
      	"for my March invoice."

      thinkingOff := anthropic.NewThinkingConfigDisabledParam()
      params := anthropic.MessageNewParams{
      	Model:     anthropic.ModelClaudeHaiku5_5,
      	MaxTokens: 1024,
      	Thinking: anthropic.ThinkingConfigParamUnion{
      		OfDisabled: &thinkingOff,
      	},
      	Messages: []anthropic.MessageParam{
      		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
      	},
      }
      response, err := client.Messages.New(context.Background(), params)
      if err != nil {
      	log.Fatal(err)
      }

      for _, block := range response.Content {
      	if text, ok := block.AsAny().(anthropic.TextBlock); ok {
      		fmt.Println(text.Text)
      	}
      }
      ```

      ```java Java
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      String prompt = "Classify this support ticket as billing, bug, or feature "
          + "request. Reply with the label only: I was charged twice "
          + "for my March invoice.";

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_HAIKU_5_5)
          .maxTokens(1024L)
          .thinking(ThinkingConfigDisabled.builder().build())
          .addUserMessage(prompt)
          .build();

      Message response = client.messages().create(params);

      for (var block : response.content()) {
          block.text().ifPresent(text -> IO.println(text.text()));
      }
      ```

      ```php PHP
      $client = new Client();

      $prompt = 'Classify this support ticket as billing, bug, or feature '
          . 'request. Reply with the label only: I was charged twice '
          . 'for my March invoice.';

      $response = $client->messages->create(
          model: Model::CLAUDE_HAIKU_5_5,
          maxTokens: 1024,
          thinking: ['type' => 'disabled'],
          messages: [['role' => 'user', 'content' => $prompt]],
      );

      foreach ($response->content as $block) {
          if ($block instanceof \Anthropic\Messages\TextBlock) {
              echo $block->text, PHP_EOL;
          }
      }
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      prompt = "Classify this support ticket as billing, bug, or feature " \
        "request. Reply with the label only: I was charged twice " \
        "for my March invoice."

      response = client.messages.create(
        model: Anthropic::Model::CLAUDE_HAIKU_5_5,
        max_tokens: 1024,
        thinking: {type: :disabled},
        messages: [{role: "user", content: prompt}]
      )

      response.content.each do |block|
        puts block.text if block.is_a?(Anthropic::Models::TextBlock)
      end
      ```

      ```rust Rust
      let client = Client::from_env()?;

      let prompt = "Classify this support ticket as billing, bug, or feature \
          request. Reply with the label only: I was charged twice \
          for my March invoice.";

      let params = MessageCreateParams::builder()
          .model(Model::ClaudeHaiku5_5)
          .max_tokens(1024)
          .messages([MessageParam::user(prompt)])
          .thinking(ThinkingConfigDisabled::new())
          .build();
      let response = client.messages().create(params).await?;

      // text() 会拼接文本块，并跳过其他类型的块
      println!("{}", response.text());
      ```
    </CodeGroup>

    ```text Output wrap
    Billing
    ```
  </Tab>

  <Tab title="between_tools">
    使用 `"between_tools"` 时，不带工具的请求只返回文本。

    <CodeGroup>
      ```bash cURL wrap
      curl https://api.anthropic.com/v1/messages \
        -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
        -H "anthropic-version: 2026-10-21" \
        -H "content-type: application/json" \
        -d '{
          "model": "claude-sonnet-5-5",
          "max_tokens": 1024,
          "thinking": {"type": "between_tools"},
          "messages": [{
            "role": "user",
            "content": "Classify this support ticket as billing, bug, or feature request. Reply with the label only: I was charged twice for my March invoice."
          }]
        }'
      ```

      ```bash CLI
      ant messages create <<'YAML'
      model: claude-sonnet-5-5
      max_tokens: 1024
      thinking:
        type: between_tools
      messages:
        - role: user
          content: >-
            Classify this support ticket as billing, bug, or feature
            request. Reply with the label only: I was charged twice
            for my March invoice.
      YAML
      ```

      ```python Python
      client = anthropic.Anthropic()

      prompt = (
          "Classify this support ticket as billing, bug, or feature "
          "request. Reply with the label only: I was charged twice "
          "for my March invoice."
      )

      response = client.messages.create(
          model="claude-sonnet-5-5",
          max_tokens=1024,
          thinking={"type": "between_tools"},
          messages=[{"role": "user", "content": prompt}],
      )

      for block in response.content:
          if block.type == "text":
              print(block.text)
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const prompt =
        "Classify this support ticket as billing, bug, or feature " +
        "request. Reply with the label only: I was charged twice " +
        "for my March invoice.";

      const response = await client.messages.create({
        model: "claude-sonnet-5-5",
        max_tokens: 1024,
        thinking: { type: "between_tools" },
        messages: [{ role: "user", content: prompt }]
      });

      for (const block of response.content) {
        if (block.type === "text") {
          console.log(block.text);
        }
      }
      ```

      ```csharp C#
      AnthropicClient client = new();

      var prompt =
          "Classify this support ticket as billing, bug, or feature "
          + "request. Reply with the label only: I was charged twice "
          + "for my March invoice.";

      var response = await client.Messages.Create(new MessageCreateParams
      {
          Model = Model.ClaudeSonnet5_5,
          MaxTokens = 1024,
          Thinking = new ThinkingConfigBetweenTools(),
          Messages = [new UserMessageParam { Content = prompt }],
      });

      foreach (var block in response.Content)
      {
          if (block.TryPickText(out var text))
          {
              Console.WriteLine(text.Text);
          }
      }
      ```

      ```go Go
      client := anthropic.NewClient()

      prompt := "Classify this support ticket as billing, bug, or feature " +
      	"request. Reply with the label only: I was charged twice " +
      	"for my March invoice."

      thinkingOff := anthropic.NewThinkingConfigBetweenToolsParam()
      params := anthropic.MessageNewParams{
      	Model:     anthropic.ModelClaudeSonnet5_5,
      	MaxTokens: 1024,
      	Thinking: anthropic.ThinkingConfigParamUnion{
      		OfBetweenTools: &thinkingOff,
      	},
      	Messages: []anthropic.MessageParam{
      		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
      	},
      }
      response, err := client.Messages.New(context.Background(), params)
      if err != nil {
      	log.Fatal(err)
      }

      for _, block := range response.Content {
      	if text, ok := block.AsAny().(anthropic.TextBlock); ok {
      		fmt.Println(text.Text)
      	}
      }
      ```

      ```java Java
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      String prompt = "Classify this support ticket as billing, bug, or feature "
          + "request. Reply with the label only: I was charged twice "
          + "for my March invoice.";

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_SONNET_5_5)
          .maxTokens(1024L)
          .thinking(ThinkingConfigBetweenTools.builder().build())
          .addUserMessage(prompt)
          .build();

      Message response = client.messages().create(params);

      for (var block : response.content()) {
          block.text().ifPresent(text -> IO.println(text.text()));
      }
      ```

      ```php PHP
      $client = new Client();

      $prompt = 'Classify this support ticket as billing, bug, or feature '
          . 'request. Reply with the label only: I was charged twice '
          . 'for my March invoice.';

      $response = $client->messages->create(
          model: Model::CLAUDE_SONNET_5_5,
          maxTokens: 1024,
          thinking: ['type' => 'between_tools'],
          messages: [['role' => 'user', 'content' => $prompt]],
      );

      foreach ($response->content as $block) {
          if ($block instanceof \Anthropic\Messages\TextBlock) {
              echo $block->text, PHP_EOL;
          }
      }
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      prompt = "Classify this support ticket as billing, bug, or feature " \
        "request. Reply with the label only: I was charged twice " \
        "for my March invoice."

      response = client.messages.create(
        model: Anthropic::Model::CLAUDE_SONNET_5_5,
        max_tokens: 1024,
        thinking: {type: :between_tools},
        messages: [{role: "user", content: prompt}]
      )

      response.content.each do |block|
        puts block.text if block.is_a?(Anthropic::Models::TextBlock)
      end
      ```

      ```rust Rust
      let client = Client::from_env()?;

      let prompt = "Classify this support ticket as billing, bug, or feature \
          request. Reply with the label only: I was charged twice \
          for my March invoice.";

      let params = MessageCreateParams::builder()
          .model(Model::ClaudeSonnet5_5)
          .max_tokens(1024)
          .messages([MessageParam::user(prompt)])
          .thinking(ThinkingConfigBetweenTools::new())
          .build();
      let response = client.messages().create(params).await?;

      // text() 会拼接各文本块，并跳过其他类型的块
      println!("{}", response.text());
      ```
    </CodeGroup>

    ```text Output wrap
    billing
    ```
  </Tab>
</Tabs>

## 检查模型接受哪个值

在发送请求之前，从 [Models API](https://platform.claude.com/docs/zh-CN/models/overview#using-the-models-api) 读取 `capabilities.thinking.types`。`supported` 为 `false` 的值会返回 400 错误。

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/models/claude-haiku-5-5 \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant models retrieve --model-id claude-haiku-5-5
  ```

  ```python Python
  client = anthropic.Anthropic()

  model = client.models.retrieve("claude-haiku-5-5")

  if model.capabilities:
      types = model.capabilities.thinking.types
      print("disabled:", types.disabled.supported)
      print("between_tools:", types.between_tools.supported)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const model = await client.models.retrieve("claude-haiku-5-5");

  if (model.capabilities) {
    const types = model.capabilities.thinking.types;
    console.log("disabled:", types.disabled.supported);
    console.log("between_tools:", types.between_tools.supported);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var model = await client.Models.Retrieve("claude-haiku-5-5");

  if (model.Capabilities is { } capabilities)
  {
      var types = capabilities.Thinking.Types;
      Console.WriteLine($"disabled: {types.Disabled.Supported}");
      Console.WriteLine($"between_tools: {types.BetweenTools.Supported}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  ctx := context.Background()
  model, err := client.Models.Get(
  	ctx, string(anthropic.ModelClaudeHaiku5_5), anthropic.ModelGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  types := model.Capabilities.Thinking.Types
  fmt.Println("disabled:", types.Disabled.Supported)
  fmt.Println("between_tools:", types.BetweenTools.Supported)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  ModelInfo model = client.models().retrieve("claude-haiku-5-5");

  model.capabilities().ifPresent(capabilities -> {
      var types = capabilities.thinking().types();
      IO.println("disabled: " + types.disabled().supported());
      IO.println("between_tools: " + types.betweenTools().supported());
  });
  ```

  ```php PHP
  $client = new Client();

  $model = $client->models->retrieve('claude-haiku-5-5');

  if ($model->capabilities !== null) {
      $types = $model->capabilities->thinking->types;
      echo 'disabled: ', json_encode($types->disabled->supported), PHP_EOL;
      echo 'between_tools: ',
          json_encode($types->betweenTools->supported), PHP_EOL;
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  model = client.models.retrieve("claude-haiku-5-5")

  if (capabilities = model.capabilities)
    types = capabilities.thinking.types
    puts "disabled: #{types.disabled.supported}"
    puts "between_tools: #{types.between_tools.supported}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let model = client.models().retrieve("claude-haiku-5-5").await?;

  if let Some(capabilities) = model.capabilities {
      let types = capabilities.thinking.types;
      let disabled = types.disabled.is_some_and(|support| support.supported);
      let between_tools = types.between_tools.is_some_and(|support| support.supported);
      println!("disabled: {disabled}");
      println!("between_tools: {between_tools}");
  }
  ```
</CodeGroup>

## 注意事项

* **质量：** 在没有思考的情况下，Claude 可能会跳过所需的工具调用，或将工具调用写成纯文本。[关闭思考的故障排除](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/turn-off/troubleshooting)中提供了修复方法。
* **Effort 限制：** 有几个模型只能在 `high` 或更低的 effort 下关闭思考，并且在这些模型上，effort 无法在对话中途更改。思考配置中的[各模型支持的思考类型](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#thinking-types-by-model)列出了这些模型。
* **时机：** 请在轮次之间更改 `thinking.type`，而不要在工具循环期间更改。更改还会导致缓存的消息未命中，并且[从先前轮次保留的块](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/context-and-caching#blocks-kept-by-model)仍会作为输入计费。
* **冲突：** 在关闭思考时，[思考块清除](https://platform.claude.com/docs/zh-CN/build-with-claude/context-editing#thinking-block-clearing)以及[保留思考](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#preserved-thinking-controls)的 `block_binding` 字段会返回 400 错误。
* **可移植性：** 关闭思考的代码在始终思考的模型上会失败。低 effort 在两者上都有效。

## 关于关闭思考的更多内容

<CardGroup cols={2}>
  <Card title="故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/turn-off/troubleshooting">
    修复与 `"disabled"` 和 `"between_tools"` 相关的错误，以及关闭思考时的输出问题。
  </Card>
</CardGroup>

## 可用性

关闭思考在部分模型上可用，并具备零数据保留和HIPAA 就绪资格。

### API 支持

* **[Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages)**：将 `thinking.type` 设置为模型接受的值。
* **[Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)**：不可用。思考始终开启。 请改用[Effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)。

#### Claude API、[Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)、[Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)、[Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)、[Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用<sup>1</sup> | [Claude Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview)、[Claude Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview) |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | [Claude Opus 4.8](https://platform.claude.com/docs/zh-CN/models/opus-4-8/overview)、[Claude Opus 4.7](https://platform.claude.com/docs/zh-CN/models/opus-4-7/overview)、[Claude Opus 4.6](https://platform.claude.com/docs/zh-CN/models/opus-4-6/overview)、[Claude Opus 4.5](https://platform.claude.com/docs/zh-CN/models/opus-4-5/overview)、[Claude Sonnet 5](https://platform.claude.com/docs/zh-CN/models/sonnet-5/overview)、[Claude Sonnet 4.6](https://platform.claude.com/docs/zh-CN/models/sonnet-4-6/overview)、[Claude Haiku 4.5](https://platform.claude.com/docs/zh-CN/models/haiku-4-5/overview) |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用<sup>2</sup> | [Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview) |

1. Claude Haiku 5.5 和 Claude Opus 5 接受 `disabled`，需在 `high` 或更低的 effort 级别下使用。
2. Claude Sonnet 5.5 接受 `between_tools`，需在 `high` 或更低的 effort 级别下使用。

#### [Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用<sup>1</sup> | Claude Opus 5、Claude Haiku 5.5 |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Opus 4.8、Claude Opus 4.7、Claude Sonnet 5、Claude Haiku 4.5 |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用<sup>2</sup> | Claude Sonnet 5.5 |

1. Claude Haiku 5.5 和 Claude Opus 5 接受 `disabled`，需在 `high` 或更低的 effort 级别下使用。
2. Claude Sonnet 5.5 接受 `between_tools`，需在 `high` 或更低的 effort 级别下使用。

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用<sup>1</sup> | Claude Opus 5、Claude Haiku 5.5 |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Opus 4.8、Claude Sonnet 5、Claude Haiku 4.5 |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用<sup>2</sup> | Claude Sonnet 5.5 |

1. Claude Haiku 5.5 和 Claude Opus 5 接受 `disabled`，需在 `high` 或更低的 effort 级别下使用。
2. Claude Sonnet 5.5 接受 `between_tools`，需在 `high` 或更低的 effort 级别下使用。

### 数据处理

[数据处理概览](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#feature-eligibility)

| 项目 | 零数据保留 | HIPAA |
| ----- | ----- | ----- |
| 状态 | 具备资格（[涵盖的模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) 受限制） | 具备资格 |
| 详细信息 | — | 思考标题不具备 HIPAA 资格。来自已启用 HIPAA 的组织且发送 `thinking-display-titles-2026-12-01` beta 标头的请求会返回 400 错误。 |

适用的端点：

* `/v1/messages` 使用 `thinking`
