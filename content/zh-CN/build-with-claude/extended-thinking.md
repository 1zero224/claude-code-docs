---
title: 扩展思考
url: https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking
description: 在支持该功能的 Claude 模型上配置具有固定 budget_tokens 预算的手动扩展思考，并迁移到自适应思考。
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

  * 推荐替代方案：[自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-steering-and-cost)
  * 迁移指南：[迁移到自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking#migrating-to-adaptive-thinking)
</Warning>

手动模式下的 “extended thinking”（扩展思考）让您可以直接控制 Claude 的思考量。您在每个请求上通过 `thinking: {type: "enabled", budget_tokens: N}` 设置思考令牌预算，Claude 会在开始给出最终答案之前依据该预算进行思考。当您的工作负载需要可预测的延迟或对思考成本的精确控制时，手动模式仍然很有用。本页介绍如何设置和调整预算、手动模式如何与交错思考和 “prompt caching”（提示缓存）交互，以及如何迁移到自适应思考。

要了解思考本身的工作原理，包括思考块和响应结构、`display` 参数、“streaming”（流式传输）、结合 “tool use”（工具使用）的思考以及加密，请参阅[思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)。

## 支持的模型

每个模型的扩展思考可用性（包括扩展思考是唯一模式的模型）列在[按模型配置表](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting#supported-models)中。

## 如何使用扩展思考

以下是在 Messages API 中使用扩展思考的示例：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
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
          "content": "Are there an infinite number of prime numbers such that n mod 4 == 3?"
        }
      ]
    }'
  ```

  ```bash CLI
  ant messages create --format yaml <<'YAML'
  model: claude-sonnet-4-6
  max_tokens: 16000
  thinking:
    type: enabled
    budget_tokens: 10000
  messages:
    - role: user
      content: Are there an infinite number of prime numbers such that n mod 4 == 3?
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.messages.create(
      model="claude-sonnet-4-6",
      max_tokens=16000,
      thinking={"type": "enabled", "budget_tokens": 10000},
      messages=[
          {
              "role": "user",
              "content": "Are there an infinite number of prime numbers such that n mod 4 == 3?",
          }
      ],
  )

  # 响应包含摘要化的思考块和文本块
  for block in response.content:
      match block.type:
          case "thinking":
              print(f"\nThinking summary: {block.thinking}")
          case "text":
              print(f"\nResponse: {block.text}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.messages.create({
    model: "claude-sonnet-4-6",
    max_tokens: 16000,
    thinking: {
      type: "enabled",
      budget_tokens: 10000
    },
    messages: [
      {
        role: "user",
        content: "Are there an infinite number of prime numbers such that n mod 4 == 3?"
      }
    ]
  });

  // 响应包含摘要化的思考块和文本块
  for (const block of response.content) {
    switch (block.type) {
      case "thinking":
        console.log(`\nThinking summary: ${block.thinking}`);
        break;
      case "text":
        console.log(`\nResponse: ${block.text}`);
        break;
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var response = await client.Messages.Create(new()
  {
      Model = Model.ClaudeSonnet4_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigEnabled(budgetTokens: 10000),
      Messages =
      [
          new UserMessageParam
          {
              Content = "Are there an infinite number of prime numbers such that n mod 4 == 3?",
          },
      ],
  });

  // 响应包含摘要化的思考块和文本块
  foreach (var block in response.Content)
  {
      if (block.TryPickThinking(out var thinking))
      {
          Console.WriteLine($"\nThinking summary: {thinking.Thinking}");
      }
      else if (block.TryPickText(out var text))
      {
          Console.WriteLine($"\nResponse: {text.Text}");
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet4_6,
  	MaxTokens: 16000,
  	Thinking:  anthropic.ThinkingConfigParamOfEnabled(10000),
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Are there an infinite number of prime numbers such that n mod 4 == 3?")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  // 响应包含摘要化的思考块和文本块
  for _, block := range response.Content {
  	switch block := block.AsAny().(type) {
  	case anthropic.ThinkingBlock:
  		fmt.Printf("\nThinking summary: %s", block.Thinking)
  	case anthropic.TextBlock:
  		fmt.Printf("\nResponse: %s", block.Text)
  	}
  }
  ```

  ```java Java
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.models.messages.MessageCreateParams;
  import com.anthropic.models.messages.Model;

  void main() {
      var client = AnthropicOkHttpClient.fromEnv();

      var params = MessageCreateParams.builder()
          .model(Model.CLAUDE_SONNET_4_6)
          .maxTokens(16_000)
          .enabledThinking(10_000)
          .addUserMessage("Are there an infinite number of prime numbers such that n mod 4 == 3?")
          .build();

      var response = client.messages().create(params);

      // 响应包含摘要化的思考块和文本块
      for (var block : response.content()) {
          block.thinking().ifPresent(thinkingBlock ->
              IO.println("\nThinking summary: " + thinkingBlock.thinking())
          );
          block.text().ifPresent(textBlock ->
              IO.println("\nResponse: " + textBlock.text())
          );
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $response = $client->messages->create(
      model: 'claude-sonnet-4-6',
      maxTokens: 16000,
      thinking: ['type' => 'enabled', 'budget_tokens' => 10000],
      messages: [
          [
              'role' => 'user',
              'content' => 'Are there an infinite number of prime numbers such that n mod 4 == 3?',
          ],
      ],
  );

  // 响应包含摘要化的思考块和文本块
  foreach ($response->content as $block) {
      echo match (true) {
          $block instanceof \Anthropic\Messages\ThinkingBlock => "\nThinking summary: {$block->thinking}",
          $block instanceof \Anthropic\Messages\TextBlock => "\nResponse: {$block->text}",
          default => '',
      };
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_4_6,
    max_tokens: 16_000,
    thinking: {
      type: :enabled,
      budget_tokens: 10_000
    },
    messages: [
      {
        role: :user,
        content: "Are there an infinite number of prime numbers such that n mod 4 == 3?"
      }
    ]
  )

  # 响应包含摘要化的思考块和文本块
  response.content.each do |block|
    case block
    when Anthropic::Models::ThinkingBlock
      puts "\nThinking summary: #{block.thinking}"
    when Anthropic::Models::TextBlock
      puts "\nResponse: #{block.text}"
    end
  end
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let question =
      MessageParam::user("Are there an infinite number of prime numbers such that n mod 4 == 3?");
  let params = MessageCreateParams::new(Model::ClaudeSonnet4_6, [question], 16_000)
      .thinking(ThinkingConfigParam::enabled(10_000)); // budget_tokens
  let response = client.messages().create(params).await?;

  // 响应包含摘要形式的 thinking 块和 text 块
  for block in &response.content {
      match block {
          ContentBlock::Thinking(block) => println!("\nThinking summary: {}", block.thinking),
          ContentBlock::Text(block) => println!("\nResponse: {}", block.text),
          _ => {}
      }
  }
  ```
</CodeGroup>

要开启手动扩展思考，请添加一个 `thinking` 对象，将 `type` 设置为 `enabled` 并提供 `budget_tokens` 值。

`budget_tokens` 参数设定了 Claude 可用于其内部推理过程的令牌数量目标。更大的预算可以让 Claude 对复杂问题进行更透彻的分析，从而提高响应质量。

## 预算规则与调优

`budget_tokens` 必须满足以下约束：

* **最小值为 1,024 个令牌。** API 会拒绝更小的值。
* **小于 `max_tokens`。** 思考令牌计入该轮次的 `max_tokens` 限制，因此预算必须为最终响应留出空间。唯一的例外是[手动模式下的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking#interleaved-thinking)，此时 `budget_tokens` 可以超过 `max_tokens`，因为预算涵盖一个助手轮次内的所有思考块。
* **不支持缓存预热。** 由于 `budget_tokens` 必须小于 `max_tokens`，扩展思考不能与 `max_tokens: 0`（[缓存预热](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching#pre-warming-the-cache)）结合使用。

预算是一个目标，而不是严格的上限。实际令牌用量因任务而异，Claude 可能在预算耗尽之前很早就停止推理；`max_tokens` 仍然是总输出的硬性上限。

在 Claude Opus 4.5（唯一支持 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 的仅扩展思考模型）上，effort 决定整体响应，而 `budget_tokens` 设定思考深度；请同时设置两者。

要调整预算：

* 根据任务选择起点。对于简单任务，从接近 1,024 令牌的最小值开始，逐步增加，以找到适合您用例的最佳范围。对于复杂任务，从 16,000 令牌或更大的预算开始，并根据您对延迟和质量的需求进行调整。更高的预算可以实现更全面的推理，但收益递减的程度取决于任务，且会增加延迟。对于关键任务，请测试不同的设置以找到合适的平衡。
* 对于超过 32k 的思考预算，请使用[批处理](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing)以避免网络问题。推动模型思考超过 32k 个令牌会产生长时间运行的请求，可能触及系统超时和开放连接限制。

要跟踪预算的实际成本，请监控响应中的 `usage.output_tokens_details.thinking_tokens` 字段，该字段报告计费输出令牌中有多少属于内部推理。在流式传输时，此明细仅出现在最终的 `message_delta` 事件中。

当您准备好不再使用手动预算时，请参阅[迁移到自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking#migrating-to-adaptive-thinking)。

## 手动模式下的交错思考

交错思考让 Claude 能够在单个助手轮次内的工具调用之间进行思考，在决定下一步操作之前对每个工具结果进行推理。有关其概念、轮次结构以及在自适应思考模型上的行为，请参阅思考概述中的[交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#interleaved-thinking)。本节介绍在使用手动 `type: "enabled"` 思考时如何启用它。

在 Claude Opus 4.5、Claude Sonnet 4.5、Claude Haiku 4.5、Claude Opus 4.1、Claude Sonnet 4 和 Claude Opus 4 上，请在请求中添加 `interleaved-thinking-2025-05-14` [beta 标头](https://platform.claude.com/docs/zh-CN/api/beta-headers)。使用 Amazon Bedrock 的 InvokeModel API 时，请将该 beta 的名称放在请求体的 `anthropic_beta` 数组中，而不是放在标头中。

4.6 代模型在手动模式下有所分化：

* **Claude Sonnet 4.6**：beta 头与手动 `type: "enabled"` 配合使用仍然有效，但已弃用。建议使用[自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)，它无需头即可自动交错。
* **Claude Opus 4.6**：手动模式完全没有交错思考。只有其自适应模式会交错，因此如果您需要在此模型上于工具调用之间进行推理，请切换到 `thinking: {type: "adaptive"}`。

手动模式下交错思考的另外两个注意事项：

* 此处 `budget_tokens` 可以超过 `max_tokens`；[预算规则](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking#budget-rules-and-tuning)解释了这一例外。
* 交错思考仅支持[通过 Messages API 使用的工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/overview)。

不同平台对 beta 标头的处理方式有所不同。Claude API、[Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws) 和 [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed) 在任何模型上都接受 `interleaved-thinking-2025-05-14`，并在不支持的情况下忽略它。接受并不等同于生效：在拒绝 `type: "enabled"` 的模型（4.7 及更高版本）或不支持手动模式交错的模型（Claude Opus 4.6）上，该标头不会产生手动模式效果；在这些模型上，adaptive thinking（自适应思考）会自动进行交错。

由合作伙伴运营的平台，即 [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed) 和 [Amazon Bedrock (`bedrock-mantle`)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)，会在任何模型上接受该标头而不返回错误，并在不支持交错思考的模型上忽略该标头。

## 手动模式下的轮次结构

通用的轮次结构规则，包括单轮次工具使用循环、轮次中途冲突处理以及在轮次之间切换思考，请参阅[结合工具使用的思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#thinking-with-tool-use)。

手动模式增加了一项要求：启用思考的请求中，最后一个助手轮次必须以思考块开头（[自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)取消了这一要求）。在轮次之间更改思考配置也会使提示缓存失效；请参阅下一节。

## 手动模式下的提示缓存

在[思考与提示缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#thinking-and-prompt-caching)中描述的与模式无关的缓存行为之上，手动模式增加了一条规则：在请求之间更改 `budget_tokens` 会使缓存断点失效，就像切换思考模式一样，因为预算值会被渲染到提示中。预算更改后，消息级断点总是会未命中；工具和系统提示断点是否也会未命中取决于模型在何处渲染该配置。

在实践中，请选择一个预算并在缓存对话的整个生命周期内保持稳定。在 Claude Sonnet 4.6 上运行带有消息级缓存的多轮对话，并在第三个请求中将预算从 4,000 更改为 8,000 个令牌，可以直接展示失效情况：

```text Output wrap
First request - establishing cache
First response usage: { cache_creation_input_tokens: 1370, cache_read_input_tokens: 0, input_tokens: 17, output_tokens: 700 }

Second request - same thinking parameters (cache hit expected)
Second response usage: { cache_creation_input_tokens: 0, cache_read_input_tokens: 1370, input_tokens: 303, output_tokens: 874 }

Third request - different thinking budget (cache miss expected)
Third response usage: { cache_creation_input_tokens: 1370, cache_read_input_tokens: 0, input_tokens: 747, output_tokens: 619 }
```

第三个请求重新创建了缓存（`cache_creation_input_tokens=1370`，`cache_read_input_tokens=0`），因为预算在请求之间发生了变化。有关自适应模式下同一实验的可运行版本（其中 effort 级别扮演此处 `budget_tokens` 所扮演的缓存角色），请参阅引导页面上的[提示缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-steering-and-cost#prompt-caching)。

## 共享机制

大多数思考行为与模式无关，并在[思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)页面上统一记录。以下各节同样适用于手动模式：

* [控制思考显示](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#controlling-thinking-display)
* [流式传输思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#streaming-thinking)
* [结合工具使用的思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#thinking-with-tool-use)，包括[保留思考块](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#preserving-thinking-blocks)
* [思考与提示缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#thinking-and-prompt-caching)
* [思考与上下文窗口](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#thinking-and-the-context-window)
* [思考加密](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#thinking-encryption)
* [定价](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-steering-and-cost#pricing)（位于[引导思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-steering-and-cost)页面）

## 迁移到自适应思考

在以下情况下，您需要从 `type: "enabled"` 迁移：

* 您使用的是 Claude Opus 4.6 或 Claude Sonnet 4.6，这些模型上的 `budget_tokens` 已弃用。
* 您使用的是 Claude 4.7 或更高版本的模型，在这些模型上 `type: "enabled"` 会返回 400 错误。

要迁移请求：

1. 设置 `thinking: {type: "adaptive"}` 并移除 `budget_tokens`。
2. 设置 `output_config.effort` 以控制推理深度。[默认值因模型而异](https://platform.claude.com/docs/zh-CN/build-with-claude/effort#models-that-default-to-medium)，因此请显式[选择一个级别](https://platform.claude.com/docs/zh-CN/build-with-claude/effort#effort-levels)。
3. 可选：移除 `interleaved-thinking-2025-05-14` beta 标头。自适应思考会自动交错。

例如，以下请求使用令牌预算：

```json
{
  "model": "claude-sonnet-4-6",
  "max_tokens": 16000,
  "thinking": {
    "type": "enabled",
    "budget_tokens": 10000
  }
}
```

迁移后的请求使用 `high` effort，这是 Claude Sonnet 4.6 上的默认值：

```json
{
  "model": "claude-sonnet-4-6",
  "max_tokens": 16000,
  "thinking": {
    "type": "adaptive"
  },
  "output_config": {
    "effort": "high"
  }
}
```

迁移后，请预期以下变化：

* **Claude 可能会跳过思考。** 使用固定预算时，Claude 会在每个您未预填充的助手轮次开始时进行思考。使用自适应思考时，Claude 会决定每个请求是否思考以及思考多少。在较低的 effort 级别下，对于简单输入可能会跳过思考。
* **第一个请求可能无法命中提示缓存。** 切换思考模式会[使缓存断点失效](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking#extended-thinking-with-prompt-caching)。
* **较新的模型可能会在上下文中保留更多思考内容。** Claude Opus 4.5 以及 Claude 4.6 及更高版本的模型会[保留先前轮次的思考块](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#thinking-block-preservation-by-model)并将其作为输入计费。Claude Sonnet 4.5、Claude Haiku 4.5 以及更早的模型会将其剥离。

如果您的模型仅支持扩展思考，`type: "adaptive"` [会返回 400 错误](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting#error-thinking-type-adaptive)。这适用于 Claude Opus 4.5、Claude Sonnet 4.5、Claude Haiku 4.5 以及 Claude Opus 4.1。要使用自适应思考，请[迁移到更新的模型](https://platform.claude.com/docs/zh-CN/about-claude/models/migration-guide)。在此之前，请保留 `budget_tokens`。

Claude Opus 4.5 已在 [Anthropic 运营的平台](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations#overview)上弃用。Claude Sonnet 4.5 已在相同平台上退役。有关退役日期和推荐的替代模型，请参阅模型弃用页面上的[弃用历史](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations#deprecation-history)。[合作伙伴运营的平台](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations#overview)会自行制定退役时间表。

有关完整指南，请参阅[思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)、[Effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 以及[迁移指南](https://platform.claude.com/docs/zh-CN/about-claude/models/migration-guide)。

## 后续步骤

<CardGroup cols={3}>
  <Card title="思考" icon="brain" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking">
    了解思考的工作原理：思考块、显示、流式传输和工具使用。
  </Card>

  <Card title="引导思考" icon="compass" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-steering-and-cost">
    让 Claude 在每个请求上决定何时思考以及思考多少。
  </Card>

  <Card title="工具和多轮工作流中的思考" icon="wrench" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-tool-workflows">
    保留思考块，并在工具调用和轮次之间管理思考。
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
