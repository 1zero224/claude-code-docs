---
title: 扩展思考
url: https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking
description: 适用于早期模型的已弃用设置。在无法使用自适应思考的情况下，使用 budget_tokens 设置固定的思考预算。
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

<Warning>
  扩展思考是一项旧版功能。

  扩展思考（`thinking.type: "enabled"` 搭配 `budget_tokens`）已弃用。Claude 4.7 及更高版本的模型不支持该功能，并会拒绝使用它的请求，返回 400 错误。

  * 推荐替代方案：[自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive)
  * 迁移指南：[迁移指南](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/migration)
</Warning>

“Extended thinking”（扩展思考）是面向早期模型的一种特殊思考方式，您需要在每个请求上设置令牌预算。Claude 会在开始给出答案之前依据该预算进行思考。只有当您需要从不支持自适应思考的模型获得思考时，才需要使用它。

## 何时使用扩展思考

在以下情况下使用扩展思考：

* 需要从拒绝自适应思考的模型获得思考
* 维护设置了思考预算的代码，直到您能够完成迁移

对于其他所有情况，包括同时支持两者的任何模型，请使用[自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive)。当您希望在这些模型上控制思考深度和成本时，请调整 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)。

设置思考预算仅在 Messages API 中可用。使用 Managed Agents 时，请在智能体的模型上设置 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)。

## 扩展思考的作用

使用扩展思考时，无论请求是否困难，Claude 都会在每个助手轮次开始时进行思考。预算是一个目标，而不是上限：Claude 可能在远未达到预算时就停止，只有 `max_tokens` 是硬性限制。思考块、摘要、签名和计费的工作方式与所有[思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)相同。

## 设置思考预算

将 `thinking` 设置为 `{"type": "enabled"}` 并提供 `budget_tokens`。预算必须至少为 1,024 个令牌，且小于 `max_tokens`，以便为答案留出空间。

<CodeGroup>
  ```bash cURL wrap
  # 令牌来自 ant auth login。工作负载或密钥持有者会发送其自身的凭据。
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-haiku-4-5",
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
  model: claude-haiku-4-5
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
      model="claude-haiku-4-5",
      max_tokens=16000,
      thinking={"type": "enabled", "budget_tokens": 10000},
      messages=[{"role": "user", "content": prompt}],
  )

  for block in response.content:
      match block.type:
          case "thinking":
              print(f"Thinking: {block.thinking}\n")
          case "text":
              print(f"Answer: {block.text}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const prompt =
    "A $120 jacket is 25% off, and I have a $15 coupon. Sales " +
    "tax is 8%. Which should the store apply first for the " +
    "lowest total, and what do I pay?";

  const response = await client.messages.create({
    model: "claude-haiku-4-5",
    max_tokens: 16000,
    thinking: { type: "enabled", budget_tokens: 10000 },
    messages: [{ role: "user", content: prompt }]
  });

  for (const block of response.content) {
    switch (block.type) {
      case "thinking":
        console.log(`Thinking: ${block.thinking}\n`);
        break;
      case "text":
        console.log(`Answer: ${block.text}`);
        break;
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
      Model = Model.ClaudeHaiku4_5,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigEnabled { BudgetTokens = 10000 },
      Messages = [new UserMessageParam { Content = prompt }],
  });

  foreach (var block in response.Content)
  {
      if (block.TryPickThinking(out var thinking))
      {
          Console.WriteLine($"Thinking: {thinking.Thinking}\n");
      }
      else if (block.TryPickText(out var text))
      {
          Console.WriteLine($"Answer: {text.Text}");
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  prompt := "A $120 jacket is 25% off, and I have a $15 coupon. Sales " +
  	"tax is 8%. Which should the store apply first for the " +
  	"lowest total, and what do I pay?"

  params := anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeHaiku4_5,
  	MaxTokens: 16000,
  	Thinking:  anthropic.ThinkingConfigParamOfEnabled(10000),
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
  	},
  }
  response, err := client.Messages.New(context.Background(), params)
  if err != nil {
  	log.Fatal(err)
  }

  for _, block := range response.Content {
  	switch block := block.AsAny().(type) {
  	case anthropic.ThinkingBlock:
  		fmt.Printf("Thinking: %s\n\n", block.Thinking)
  	case anthropic.TextBlock:
  		fmt.Printf("Answer: %s\n", block.Text)
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  String prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      + "tax is 8%. Which should the store apply first for the "
      + "lowest total, and what do I pay?";

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_HAIKU_4_5)
      .maxTokens(16000L)
      .enabledThinking(10000L)
      .addUserMessage(prompt)
      .build();

  Message response = client.messages().create(params);

  for (var block : response.content()) {
      block.thinking().ifPresent(thinking ->
          IO.println("Thinking: " + thinking.thinking() + "\n"));
      block.text().ifPresent(text -> IO.println("Answer: " + text.text()));
  }
  ```

  ```php PHP
  $client = new Client();

  $prompt = 'A $120 jacket is 25% off, and I have a $15 coupon. Sales '
      . 'tax is 8%. Which should the store apply first for the '
      . 'lowest total, and what do I pay?';

  $response = $client->messages->create(
      model: Model::CLAUDE_HAIKU_4_5,
      maxTokens: 16000,
      thinking: ['type' => 'enabled', 'budgetTokens' => 10000],
      messages: [['role' => 'user', 'content' => $prompt]],
  );

  foreach ($response->content as $block) {
      switch (true) {
          case $block instanceof \Anthropic\Messages\ThinkingBlock:
              echo "Thinking: {$block->thinking}\n\n";
              break;
          case $block instanceof \Anthropic\Messages\TextBlock:
              echo "Answer: {$block->text}\n";
              break;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales " \
    "tax is 8%. Which should the store apply first for the " \
    "lowest total, and what do I pay?"

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_HAIKU_4_5,
    max_tokens: 16_000,
    thinking: {type: :enabled, budget_tokens: 10_000},
    messages: [{role: "user", content: prompt}]
  )

  response.content.each do |block|
    case block
    when Anthropic::Models::ThinkingBlock
      puts "Thinking: #{block.thinking}\n\n"
    when Anthropic::Models::TextBlock
      puts "Answer: #{block.text}"
    end
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales \
      tax is 8%. Which should the store apply first for the \
      lowest total, and what do I pay?";

  let params = MessageCreateParams::builder()
      .model(Model::ClaudeHaiku4_5)
      .max_tokens(16_000)
      .messages([MessageParam::user(prompt)])
      .thinking(ThinkingConfigEnabled::new(10_000))
      .build();
  let response = client.messages().create(params).await?;

  for block in &response.content {
      match block {
          ContentBlock::Thinking(block) => {
              println!("Thinking: {}\n", block.thinking)
          }
          ContentBlock::Text(block) => println!("Answer: {}", block.text),
          _ => {}
      }
  }
  ```
</CodeGroup>

## 调整预算

对于简短任务，从接近 1,024 个令牌开始；对于复杂任务，从 16,000 个或更多令牌开始，然后根据结果进行调整。更大的预算允许更多推理，但收益递减且延迟增加。读取 `usage.output_tokens_details.thinking_tokens` 以查看 Claude 使用了多少令牌。

## 迁移到自适应思考

移除预算，将类型设置为 `"adaptive"`，并选择一个 effort 级别。[扩展思考迁移](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/migration)介绍了具体步骤以及会发生变化的行为。

## 注意事项

* **缓存：** 在请求之间更改预算会导致缓存的消息未命中。请在一个对话中保持同一预算。
* **“Tool use”（工具使用）：** 使用扩展思考时，强制工具调用会返回错误，而在工具调用之间进行思考需要 beta。[扩展思考参考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference)介绍了这两条规则。
* **长请求：** 对于超过 32,000 个令牌的预算，请使用[批处理](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing)以避免超时。
* **缓存预热：** 将 `max_tokens` 设置为 0 的请求不能设置预算，因此[缓存预热](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching#pre-warming-the-cache)不适用于扩展思考。

## 更多关于扩展思考的内容

<CardGroup cols={2}>
  <Card title="迁移" icon="arrow-right" href="https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/migration">
    将设置了 `budget_tokens` 的请求迁移到自适应思考和 effort。
  </Card>

  <Card title="故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/troubleshooting">
    修复与 `budget_tokens` 和 `"enabled"` 相关的错误，以及工具调用之间缺少思考的问题。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="扩展思考参考" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference">
    扩展思考的预算规则、模型支持、交错思考、轮次结构和缓存。
  </Card>
</CardGroup>

## 可用性

扩展思考在部分模型上可用或已弃用。

### API 支持

* **[Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)**：不可用。在 Claude 4.5 模型上，Managed Agents 会自行以您无法更改的固定预算开启手动思考。在更新的模型上，它使用自适应思考。 请改用[Effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)。

#### Claude API

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Mythos Preview、[Claude Opus 4.5](https://platform.claude.com/docs/zh-CN/models/opus-4-5/overview)、[Claude Haiku 4.5](https://platform.claude.com/docs/zh-CN/models/haiku-4-5/overview) |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 已弃用 | [Claude Opus 4.6](https://platform.claude.com/docs/zh-CN/models/opus-4-6/overview)、[Claude Sonnet 4.6](https://platform.claude.com/docs/zh-CN/models/sonnet-4-6/overview) |

#### [Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)、[Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Haiku 4.5 |

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)、[Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)、[Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)、[Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 已弃用 | Claude Opus 4.6、Claude Sonnet 4.6 |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Opus 4.5、Claude Haiku 4.5 |
