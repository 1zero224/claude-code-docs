---
title: 自适应思考
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive
description: Claude 会针对每个请求决定是否思考以及思考多少。您可以通过 effort 和提示来引导它。
featureMetadata:
  status: stable
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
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
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
  supportedPlatforms:
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

让 Claude 帮助您了解本页内容

添加到我的项目:

```text
/claude-api 按照 https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive 的描述，在此项目中使用自适应思考
```

Explain it:

```text
阅读 https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive 并解释如何为我的应用引导自适应思考
```

“Adaptive thinking”（自适应思考）是 Claude 的思考方式：对于每个请求，它会决定是否思考以及思考多长时间。您无需设置令牌预算，因此困难的请求能获得所需的推理，而常规请求则保持快速。它适用于两类请求混合的流量，以及需求随步骤变化的智能体工作。

## 何时调整自适应思考

在以下情况下调整自适应思考：

* 在不需要的请求上看到冗长的推理
* 对需要仔细处理的请求得到快速但肤浅的回答
* 对话中只有部分轮次是困难的
* 调用的模型除非您要求，否则不思考就直接回答

默认情况下，Claude 会根据请求和模型的默认 effort 所需的程度进行思考。请保持此默认设置，直到您自己的测试表明思考过多或过少。当合适的深度在已缓存对话的中途发生变化时，请使用[按消息设置 effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort-per-message)。

## 自适应思考的作用

使用自适应思考时，Claude 会权衡输入的复杂程度以及推理是否能改善回答。一个事实性问题可能完全没有思考块，而一个多步骤问题则会得到很长的思考块。在一项使用默认 effort 的测试中，关于首都城市的问题使用了 0–6 个思考令牌。一个包含两个选项的定价问题使用了 90–163 个。

自适应思考对每个请求都会重新开始。在工具循环中，Claude 可以在第一次调用之前、在任何结果之后思考，或者完全不思考。您的代码必须能够处理包含和不包含思考块的响应。

## 使用自适应思考

将 `thinking` 设置为 `{"type": "adaptive"}`。这样，同一个请求既适用于默认思考的模型，也适用于仅在被要求时才思考的模型。

<CodeGroup>
  ```bash cURL wrap
  # 令牌来自 ant auth login。工作负载或密钥持有者会发送其自身的凭据。
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "thinking": {"type": "adaptive"},
      "messages": [{
        "role": "user",
        "content": "Our nightly job fails on the last day of some months, but not all. It adds one month to the current date. What is the likely bug?"
      }]
    }'
  ```

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 16000
  thinking:
    type: adaptive
  messages:
    - role: user
      content: >-
        Our nightly job fails on the last day of some months, but
        not all. It adds one month to the current date. What is the
        likely bug?
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  prompt = (
      "Our nightly job fails on the last day of some months, but "
      "not all. It adds one month to the current date. What is the "
      "likely bug?"
  )

  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive"},
      messages=[{"role": "user", "content": prompt}],
  )

  for block in response.content:
      if block.type == "text":
          print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const prompt =
    "Our nightly job fails on the last day of some months, but " +
    "not all. It adds one month to the current date. What is the " +
    "likely bug?";

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive" },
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
      "Our nightly job fails on the last day of some months, but "
      + "not all. It adds one month to the current date. What is the "
      + "likely bug?";

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive(),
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

  prompt := "Our nightly job fails on the last day of some months, but " +
  	"not all. It adds one month to the current date. What is the " +
  	"likely bug?"

  ctx := context.Background()
  response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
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

  String prompt = "Our nightly job fails on the last day of some months, "
      + "but not all. It adds one month to the current date. What is the "
      + "likely bug?";

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder().build())
      .addUserMessage(prompt)
      .build();

  Message response = client.messages().create(params);

  for (var block : response.content()) {
      block.text().ifPresent(text -> IO.println(text.text()));
  }
  ```

  ```php PHP
  $client = new Client();

  $prompt = 'Our nightly job fails on the last day of some months, but '
      . 'not all. It adds one month to the current date. What is the '
      . 'likely bug?';

  $response = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive'],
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

  prompt = "Our nightly job fails on the last day of some months, but " \
    "not all. It adds one month to the current date. What is the " \
    "likely bug?"

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16_000,
    thinking: {type: :adaptive},
    messages: [{role: "user", content: prompt}]
  )

  response.content.each do |block|
    puts block.text if block.is_a?(Anthropic::Models::TextBlock)
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let prompt = "Our nightly job fails on the last day of some months, but \
      not all. It adds one month to the current date. What is the \
      likely bug?";

  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(16_000)
      .messages([MessageParam::user(prompt)])
      .thinking(ThinkingConfigAdaptive::new())
      .build();
  let response = client.messages().create(params).await?;

  // text() 会拼接各文本块，并跳过其他类型的块
  println!("{}", response.text());
  ```
</CodeGroup>

## 设置 Claude 思考的积极程度

首先设置 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)，因为它是主要的控制手段。每个级别都会改变 Claude 思考的频率和深度。没有任何级别能保证一定出现思考块。

| Effort | Claude 的思考方式 |
| ----- | ----- |
| `low` | 尽可能少。在速度最重要的地方跳过思考。 |
| `medium` | 适度思考。对于常规问题可以跳过思考。 |
| `high` | 在大多数能从中受益的请求上思考，并对复杂请求进行深入思考。 |
| `xhigh` | 比 `high` 更积极、更深入地思考，适用于长时间的探索。 |
| `max` | 最积极、最深入地思考，除 `max_tokens` 外对长度没有限制。 |

## 通过提示引导思考

当 Claude 在您选择的级别下仍然思考过少或过多时，请添加指导。系统提示中的一行内容会应用于每一轮。下面这行要求更多思考。

```text System wrap
This task involves multistep reasoning. Think carefully before responding.
```

下面这行要求更少思考。<sup>[1](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive#user-content-fn-less)</sup>

```text System wrap
Thinking adds latency and should only be used when it will meaningfully improve answer quality, typically for problems that require multistep reasoning. When in doubt, respond directly.
```

要引导某一轮，请在用户消息末尾加上 `Please think hard before responding.` 或 `Answer directly without deliberating.`。已缓存的提示保持不变。

当您在 `low` 或 `medium` effort 下只要求一个数字时，Claude Opus 5.6 偶尔会跳过步骤并算错。为防止这种情况，请[让模型推算计算过程](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#quick-calculations)。

在 Claude Sonnet 5.6 上，要求直接回答可能会导致多步骤计算出错。要减少该模型的思考，请以[其提示指南中的系统提示文本](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6#migrate-from-thinking-off)开始对话。

## 查看 Claude 思考了多少

读取响应 usage 中的 `thinking_tokens`。在真实流量样本中跟踪该值，以了解某项更改产生了什么效果。

```json Response
{
  "usage": {
    "output_tokens": 505,
    "output_tokens_details": {
      "thinking_tokens": 163
    }
  }
}
```

## 最佳实践

* **发布前进行测量：** 在有和没有某项更改的情况下运行相同的请求。比较 Claude 思考的频率、输出令牌、“latency”（延迟）和回答质量。
* **优先使用 effort 而非措辞：** Effort 级别经过校准，而提示对确切用词很敏感。如果某种措辞没有效果，请使用更直接的措辞。要求减少思考可能会降低需要思考的任务的质量。
* **在输出限制中留出余量：** 在 `high` 及更高的 effort 下，Claude 更有可能用完全部 `max_tokens`。
* **预期长对话中思考会减少：** 随着对话增长，每个请求的思考往往会减少，因此请通过提示来引导后期的困难轮次。

## 注意事项

* **固定预算：** 自适应思考不接受 `budget_tokens`。要迁移设置了该参数的代码，请参阅[扩展思考迁移](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/migration)。
* **强制工具调用：** 当 `tool_choice` 强制调用时，响应以该调用开始且没有思考。某些模型会拒绝[强制工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/define-tools#forcing-tool-use)。

## 了解更多

<CardGroup cols={2}>
  <Card title="使用思考块" icon="book" href="https://platform.claude.com/cookbook/extended-thinking-extended-thinking">
    使用自适应思考，读取并流式传输 Claude 的推理，并统计其消耗的令牌。
  </Card>

  <Card title="将思考与工具结合使用" icon="book" href="https://platform.claude.com/cookbook/extended-thinking-extended-thinking-with-tool-use">
    将自适应思考与一个或多个工具调用结合使用，并正确地回传思考块。
  </Card>
</CardGroup>

## 可用性

自适应思考在部分模型上可用，并具备零数据保留和HIPAA 就绪资格。

### API 支持

* **[Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages)**：默认开启。在接受该值的模型上，`thinking: {"type": "disabled"}` 会将其关闭。在默认关闭的模型上，将 `thinking` 设置为 `adaptive`。
* **[Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)**：始终开启。

#### Claude API

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview)、[Claude Mythos 5.2](https://platform.claude.com/docs/zh-CN/models/mythos-5-2/overview)、[Claude Fable 5.1](https://platform.claude.com/docs/zh-CN/models/fable-5-1/overview)、[Claude Mythos 5.1](https://platform.claude.com/docs/zh-CN/models/mythos-5-1/overview)、[Claude Fable 5](https://platform.claude.com/docs/zh-CN/models/fable-5/overview)、[Claude Mythos 5](https://platform.claude.com/docs/zh-CN/models/mythos-5/overview)、Claude Mythos Preview、[Claude Opus 5.6](https://platform.claude.com/docs/zh-CN/models/opus-5-6/overview)、[Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview)、[Claude Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview)、[Claude Opus 4.8](https://platform.claude.com/docs/zh-CN/models/opus-4-8/overview)、[Claude Opus 4.7](https://platform.claude.com/docs/zh-CN/models/opus-4-7/overview)、[Claude Opus 4.6](https://platform.claude.com/docs/zh-CN/models/opus-4-6/overview)、[Claude Sonnet 5.6](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/overview)、[Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview)、[Claude Sonnet 5](https://platform.claude.com/docs/zh-CN/models/sonnet-5/overview)、[Claude Sonnet 4.6](https://platform.claude.com/docs/zh-CN/models/sonnet-4-6/overview)、[Claude Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview) |
| [Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) | 可用 | Claude Fable 5.2、Claude Mythos 5.2、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Mythos 5、Claude Mythos Preview、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Opus 4.7、Claude Opus 4.6、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Haiku 5.5 |

#### [Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Mythos 5、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Opus 4.7、Claude Sonnet 5.5、Claude Sonnet 5、Claude Haiku 5.5 |

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Fable 5.2、Claude Mythos 5.2、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Opus 4.7、Claude Opus 4.6、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Haiku 5.5 |

#### [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Opus 4.7、Claude Opus 4.6、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Haiku 5.5 |
| [Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) | 可用 | Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Opus 4.7、Claude Opus 4.6、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Haiku 5.5 |

#### [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Fable 5.2、Claude Mythos 5.2、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Mythos 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Opus 4.7、Claude Opus 4.6、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Haiku 5.5 |
| [Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) | 可用 | Claude Fable 5.2、Claude Mythos 5.2、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Mythos 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Opus 4.7、Claude Opus 4.6、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Haiku 5.5 |

#### [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)、[Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Fable 5.2、Claude Mythos 5.2、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Mythos 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Opus 4.7、Claude Opus 4.6、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Haiku 5.5 |

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Haiku 5.5 |

### 数据处理

[数据处理概览](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#feature-eligibility)

| 项目 | 零数据保留 | HIPAA |
| ----- | ----- | ----- |
| 状态 | 具备资格（[涵盖的模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) 受限制） | 具备资格 |

适用的端点：

* `/v1/messages`

有关每个模型的默认设置，请参阅[思考配置](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration)。

## Footnotes

1. 在 Claude Fable 5.2、Claude Sonnet 5.5 和 Claude Haiku 5.5 上，提示无法可靠地减少思考。请改为降低 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)。 [↩](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive#user-content-fnref-less)
