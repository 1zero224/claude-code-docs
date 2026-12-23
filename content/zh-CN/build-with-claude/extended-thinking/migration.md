---
title: 扩展思考迁移
url: https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/migration
description: 将设置了 budget_tokens 的请求迁移到自适应思考和 effort。
featureMetadata:
  supportedModels:
    - claude-mythos-preview
    - claude-haiku-4-5-20251001
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

让 Claude 帮助您完成本页内容

迁移现有项目:

```text
/claude-api migrate 按照 https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/migration 中的说明，将此项目从扩展思考迁移到自适应思考
```

检查哪些内容会出问题:

```text
/claude-api 按照 https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/migration 中的说明，检查停用扩展思考会对此项目造成哪些变化。不要编辑代码。
```

## 谁需要迁移

如果您的请求将 `thinking.type` 设置为 `"enabled"`，并且满足以下任一条件，请进行迁移：

* 您调用的是 Claude Opus 4.6 或 Claude Sonnet 4.6。请求可以正常工作，但 “extended thinking”（扩展思考）在这些模型上已被弃用。
* 您正在迁移到 Claude 4.7 或更高版本的模型，例如 Claude Opus 5.6。这些模型对 `"enabled"` 会返回 400 错误。

Claude Opus 4.5 和 Claude Haiku 4.5 仅支持扩展思考。在迁移到支持[自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive)的模型之前，请在这些模型上保留 `budget_tokens`。Claude Opus 4.5 已被弃用，[模型弃用](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations)中列出了其退役日期和替代模型。

## 用自适应思考替换预算

移除 `budget_tokens`，将类型设置为 `"adaptive"`，并通过 `output_config.effort` 设置思考深度。更改之前，请求包含预算：

<CodeGroup>
  ```bash cURL wrap
  # 令牌来自 ant auth login。工作负载或密钥持有者会发送其自身的凭据。
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-4-6",
      "max_tokens": 16000,
      "thinking": {"type": "enabled", "budget_tokens": 10000},
      "messages": [{
        "role": "user",
        "content": "A $120 jacket is 25% off, and I have a $15 coupon. Sales tax is 8%. Which should the store apply first for the lowest total, and what do I pay?"
      }]
    }'
  ```

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-sonnet-4-6
  max_tokens: 16000
  thinking:
    type: enabled
    budget_tokens: 10000
  messages:
    - role: user
      content: >-
        A $120 jacket is 25% off, and I have a $15 coupon. Sales
        tax is 8%. Which should the store apply first for the
        lowest total, and what do I pay?
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  prompt = (
      "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      "tax is 8%. Which should the store apply first for the "
      "lowest total, and what do I pay?"
  )

  response = client.messages.create(
      model="claude-sonnet-4-6",
      max_tokens=16000,
      thinking={"type": "enabled", "budget_tokens": 10000},
      messages=[{"role": "user", "content": prompt}],
  )

  for block in response.content:
      if block.type == "text":
          print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const prompt =
    "A $120 jacket is 25% off, and I have a $15 coupon. Sales " +
    "tax is 8%. Which should the store apply first for the " +
    "lowest total, and what do I pay?";

  const response = await client.messages.create({
    model: "claude-sonnet-4-6",
    max_tokens: 16000,
    thinking: { type: "enabled", budget_tokens: 10000 },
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
      "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      + "tax is 8%. Which should the store apply first for the "
      + "lowest total, and what do I pay?";

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeSonnet4_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigEnabled { BudgetTokens = 10000 },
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
  ctx := context.Background()

  prompt := "A $120 jacket is 25% off, and I have a $15 coupon. Sales " +
  	"tax is 8%. Which should the store apply first for the " +
  	"lowest total, and what do I pay?"

  response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet4_6,
  	MaxTokens: 16000,
  	Thinking:  anthropic.ThinkingConfigParamOfEnabled(10000),
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
  	},
  })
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

  String prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      + "tax is 8%. Which should the store apply first for the "
      + "lowest total, and what do I pay?";

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_4_6)
      .maxTokens(16000L)
      .enabledThinking(10000L)
      .addUserMessage(prompt)
      .build();

  Message response = client.messages().create(params);

  for (var block : response.content()) {
      block.text().ifPresent(text -> IO.println(text.text()));
  }
  ```

  ```php PHP
  $client = new Client();

  $prompt = 'A $120 jacket is 25% off, and I have a $15 coupon. Sales '
      . 'tax is 8%. Which should the store apply first for the '
      . 'lowest total, and what do I pay?';

  $response = $client->messages->create(
      model: Model::CLAUDE_SONNET_4_6,
      maxTokens: 16000,
      thinking: ['type' => 'enabled', 'budgetTokens' => 10000],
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

  prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales " \
    "tax is 8%. Which should the store apply first for the " \
    "lowest total, and what do I pay?"

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_4_6,
    max_tokens: 16_000,
    thinking: {type: :enabled, budget_tokens: 10_000},
    messages: [{role: "user", content: prompt}]
  )

  response.content.each do |block|
    puts block.text if block.is_a?(Anthropic::Models::TextBlock)
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales \
      tax is 8%. Which should the store apply first for the \
      lowest total, and what do I pay?";

  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet4_6)
      .max_tokens(16_000)
      .messages([MessageParam::user(prompt)])
      .thinking(ThinkingConfigEnabled::new(10_000))
      .build();
  let response = client.messages().create(params).await?;

  // text() 会拼接各个文本块，并跳过其他类型的块
  println!("{}", response.text());
  ```
</CodeGroup>

更改之后，由 effort 控制深度：

<CodeGroup>
  ```bash cURL wrap
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-4-6",
      "max_tokens": 16000,
      "thinking": {"type": "adaptive"},
      "output_config": {"effort": "high"},
      "messages": [{
        "role": "user",
        "content": "A $120 jacket is 25% off, and I have a $15 coupon. Sales tax is 8%. Which should the store apply first for the lowest total, and what do I pay?"
      }]
    }'
  ```

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-sonnet-4-6
  max_tokens: 16000
  thinking:
    type: adaptive
  output_config:
    effort: high
  messages:
    - role: user
      content: >-
        A $120 jacket is 25% off, and I have a $15 coupon. Sales
        tax is 8%. Which should the store apply first for the
        lowest total, and what do I pay?
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  prompt = (
      "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      "tax is 8%. Which should the store apply first for the "
      "lowest total, and what do I pay?"
  )

  response = client.messages.create(
      model="claude-sonnet-4-6",
      max_tokens=16000,
      thinking={"type": "adaptive"},
      output_config={"effort": "high"},
      messages=[{"role": "user", "content": prompt}],
  )

  for block in response.content:
      if block.type == "text":
          print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const prompt =
    "A $120 jacket is 25% off, and I have a $15 coupon. Sales " +
    "tax is 8%. Which should the store apply first for the " +
    "lowest total, and what do I pay?";

  const response = await client.messages.create({
    model: "claude-sonnet-4-6",
    max_tokens: 16000,
    thinking: { type: "adaptive" },
    output_config: { effort: "high" },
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
      "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      + "tax is 8%. Which should the store apply first for the "
      + "lowest total, and what do I pay?";

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeSonnet4_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive(),
      OutputConfig = new OutputConfig { Effort = Effort.High },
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
  ctx := context.Background()

  prompt := "A $120 jacket is 25% off, and I have a $15 coupon. Sales " +
  	"tax is 8%. Which should the store apply first for the " +
  	"lowest total, and what do I pay?"

  response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet4_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
  	},
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortHigh,
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
  	},
  })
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

  String prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      + "tax is 8%. Which should the store apply first for the "
      + "lowest total, and what do I pay?";

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_SONNET_4_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder().build())
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.HIGH)
          .build())
      .addUserMessage(prompt)
      .build();

  Message response = client.messages().create(params);

  for (var block : response.content()) {
      block.text().ifPresent(text -> IO.println(text.text()));
  }
  ```

  ```php PHP
  $client = new Client();

  $prompt = 'A $120 jacket is 25% off, and I have a $15 coupon. Sales '
      . 'tax is 8%. Which should the store apply first for the '
      . 'lowest total, and what do I pay?';

  $response = $client->messages->create(
      model: Model::CLAUDE_SONNET_4_6,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive'],
      outputConfig: ['effort' => 'high'],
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

  prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales " \
    "tax is 8%. Which should the store apply first for the " \
    "lowest total, and what do I pay?"

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_4_6,
    max_tokens: 16_000,
    thinking: {type: :adaptive},
    output_config: {effort: :high},
    messages: [{role: "user", content: prompt}]
  )

  response.content.each do |block|
    puts block.text if block.is_a?(Anthropic::Models::TextBlock)
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales \
      tax is 8%. Which should the store apply first for the \
      lowest total, and what do I pay?";

  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet4_6)
      .max_tokens(16_000)
      .messages([MessageParam::user(prompt)])
      .thinking(ThinkingConfigAdaptive::new())
      .output_config(OutputConfig::new().effort(EffortLevel::High))
      .build();
  let response = client.messages().create(params).await?;

  // text() 会拼接各文本块，并跳过其他类型的块
  println!("{}", response.text());
  ```
</CodeGroup>

更改后的第一个请求不会命中 “prompt cache”（提示缓存），因为思考设置是缓存提示的一部分。

## 选择 effort 级别

从 Effort 页面中[推荐的 effort 级别](https://platform.claude.com/docs/zh-CN/build-with-claude/effort#recommended-effort-levels)里您所用模型对应的级别开始。不要将预算换算成级别。请在您自己的评估中比较各个级别，参见[比较 effort 级别](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/comparing-effort-levels)。

## 移除交错思考 beta

从您的 beta 中删除 `interleaved-thinking-2025-05-14`。自适应思考无需 beta 即包含[交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/interleaved)。

## 处理不含思考的响应

更新那些预期每个响应中都包含思考块的代码。

| 行为 | 扩展思考 | 自适应思考 |
| ----- | ----- | ----- |
| Claude 何时思考 | 在每个助手轮次开始时 | 在请求需要时 |
| 深度 | `budget_tokens` | `output_config.effort` |
| 工具调用之间的思考 | 需要 beta，适用于[按模型划分的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)中列出的模型 | 始终可能 |
| 最后的助手轮次 | 必须以思考块开头 | 可以以任意块开头 |
| 强制工具使用 | 返回错误 | 取决于模型 |

如果您同时更换模型，请检查两个默认行为。Claude 4.7 及更高版本的模型会返回空的思考文本，除非您将 `display` 设置为 `"summarized"`。Claude 4.6 及更高版本的模型会在上下文中保留之前的思考块并将其作为输入计费，而 Claude Haiku 4.5 会将其剥离。

## 在迁移流量之前进行测试

运行一部分真实请求的样本。将回答质量、延迟和 `usage.output_tokens_details.thinking_tokens` 与您之前的结果进行比较。如果响应以 `max_tokens` 的 `stop_reason` 结束，请提高 `max_tokens` 或降低 effort 级别。

## 检查清单

* [ ] 移除 `budget_tokens` 并将 `thinking.type` 设置为 `"adaptive"`。
* [ ] 根据您自己的评估设置 `output_config.effort`。
* [ ] 移除 `interleaved-thinking-2025-05-14` beta。
* [ ] 按块类型读取响应，无论是否包含思考。
* [ ] 如果您展示思考文本，请设置 `display`。
* [ ] 检查 `max_tokens` 是否为思考和回答都留出了空间。

## 早期版本

要在 Claude Opus 4.6 或 Claude Sonnet 4.6 上回滚，请在轮次之间恢复预算。下一个请求将不会命中缓存。Claude 4.7 及更高版本的模型无法回滚，因为它们会拒绝 `"enabled"`。有关退役日期，请参阅[模型弃用](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations)。

## 关于扩展思考的更多内容

<CardGroup cols={2}>
  <Card title="扩展思考" icon="clock" href="https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking">
    适用于早期模型的已弃用设置。在无法使用自适应思考的情况下，使用 `budget_tokens` 设置固定的思考预算。
  </Card>

  <Card title="故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/troubleshooting">
    修复与 `budget_tokens` 和 `"enabled"` 相关的错误，以及工具调用之间缺少思考的问题。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="扩展思考参考" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference">
    扩展思考的预算规则、模型支持、交错、轮次结构和缓存。
  </Card>
</CardGroup>
