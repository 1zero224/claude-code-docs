---
title: 思考标题
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/titles
description: 在 Claude 思考时，流式传输简短的状态行，说明它正在处理的内容。
featureMetadata:
  status: beta
  betaHeader: thinking-display-titles-2026-12-01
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
    - claude-haiku-4-5-20251001
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock: beta
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: Claude 4.6 及更早版本的模型可能会以 400 错误拒绝该 beta 标头。
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

> **思考标题目前处于 beta 阶段:** 请在每个请求中发送 `thinking-display-titles-2026-12-01` beta。

**API 支持**：用法因产品而异。

* **Messages API**：以流式传输方式发送请求，并将 `thinking.display` 设置为 `"titles"`。
* **Managed Agents**：不可用。智能体没有 `thinking` 字段，因此没有显示设置。

“Thinking title”（思考标题）是一条简短的状态行，说明 Claude 正在处理的内容。标题会在 Claude 思考时进行 “streaming”（流式传输），因此您的界面可以在长时间推理期间显示进度。

## 何时使用思考标题

在以下情况下使用思考标题：

* 您流式传输响应，而用户在 Claude 思考时需要在没有任何文本的情况下等待
* 您希望在推理过程中显示状态行，而不是推理本身

当您想要显示推理内容时，请[显示思考摘要](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#show-a-summary-of-the-thinking)。当您只想显示工具调用之间的说明时，请使用[进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates)。

思考标题仅在 Messages API 上可用。使用 Managed Agents 时，请通过[会话事件](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming)跟踪智能体的进度。

## 思考标题的作用

标题会取代每个思考块中的摘要，因此一个请求只能获得标题或摘要，不能同时获得两者。它们适用于 Claude 4 及更高版本的模型，可配合[自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive)或[扩展思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking)使用。如果请求无法获得标题，例如请求未使用流式传输时，API 会将 `"titles"` 视为 `"omitted"`。

## 显示思考标题

流式传输请求，将 `display` 设置为 `"titles"`，并发送该 beta。

<CodeGroup>
  ```bash cURL
  # 令牌来自 ant auth login。工作负载或密钥持有者会发送其自己的凭据。
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: thinking-display-titles-2026-12-01" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "stream": true,
      "thinking": {
        "type": "adaptive",
        "display": "titles"
      },
      "messages": [
        {
          "role": "user",
          "content": "In five steps, plan a no-downtime move of a 2 TB orders table."
        }
      ]
    }'
  ```

  ```bash CLI
  ant beta:messages create \
    --beta thinking-display-titles-2026-12-01 \
    --model claude-opus-5-6 \
    --max-tokens 16000 \
    --thinking '{type: adaptive, display: titles}' \
    --message '{role: user, content: "In five steps, plan a no-downtime move of a 2 TB orders table."}' \
    --stream
  ```

  ```python Python
  client = anthropic.Anthropic()

  with client.beta.messages.stream(
      model="claude-opus-5-6",
      max_tokens=16000,
      betas=["thinking-display-titles-2026-12-01"],
      thinking={"type": "adaptive", "display": "titles"},
      messages=[
          {
              "role": "user",
              "content": "In five steps, plan a no-downtime move of a 2 TB orders table.",
          }
      ],
  ) as stream:
      for event in stream:
          match event.type:
              case "thinking":
                  print(event.thinking, end="", flush=True)
              case "text":
                  print(event.text, end="", flush=True)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const stream = client.beta.messages.stream({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    betas: ["thinking-display-titles-2026-12-01"],
    thinking: { type: "adaptive", display: "titles" },
    messages: [
      { role: "user", content: "In five steps, plan a no-downtime move of a 2 TB orders table." }
    ]
  });

  stream.on("thinking", (title) => process.stdout.write(title));
  stream.on("text", (text) => process.stdout.write(text));
  await stream.done();
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Messages;
  using Model = Anthropic.Models.Messages.Model;

  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Betas = ["thinking-display-titles-2026-12-01"],
      Thinking = new BetaThinkingConfigAdaptive { Display = Display.Titles },
      Messages = [new BetaUserMessageParam { Content = "In five steps, plan a no-downtime move of a 2 TB orders table." }]
  };

  await foreach (var rawEvent in client.Beta.Messages.CreateStreaming(parameters))
  {
      if (rawEvent.TryPickContentBlockDelta(out var delta))
      {
          if (delta.Delta.TryPickThinking(out var thinkingDelta))
          {
              Console.Write(thinkingDelta.Thinking);
          }
          else if (delta.Delta.TryPickText(out var textDelta))
          {
              Console.Write(textDelta.Text);
          }
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  stream := client.Beta.Messages.NewStreaming(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Betas:     []anthropic.AnthropicBeta{"thinking-display-titles-2026-12-01"},
  	Thinking: anthropic.BetaThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.BetaThinkingConfigAdaptiveParam{
  			Display: anthropic.BetaThinkingConfigAdaptiveDisplayTitles,
  		},
  	},
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("In five steps, plan a no-downtime move of a 2 TB orders table.")),
  	},
  })

  for stream.Next() {
  	if event, ok := stream.Current().AsAny().(anthropic.BetaRawContentBlockDeltaEvent); ok {
  		switch delta := event.Delta.AsAny().(type) {
  		case anthropic.BetaThinkingDelta:
  			fmt.Print(delta.Thinking)
  		case anthropic.BetaTextDelta:
  			fmt.Print(delta.Text)
  		}
  	}
  }
  if err := stream.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.messages.BetaThinkingConfigAdaptive;
  import com.anthropic.models.beta.messages.MessageCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(16000L)
          .addBeta("thinking-display-titles-2026-12-01")
          .thinking(BetaThinkingConfigAdaptive.builder()
              .display(BetaThinkingConfigAdaptive.Display.TITLES)
              .build())
          .addUserMessage("In five steps, plan a no-downtime move of a 2 TB orders table.")
          .build();

      try (var streamResponse = client.beta().messages().createStreaming(params)) {
          streamResponse.stream()
              .flatMap(event -> event.contentBlockDelta().stream())
              .forEach(event -> {
                  event.delta().thinking().ifPresent(delta -> IO.print(delta.thinking()));
                  event.delta().text().ifPresent(delta -> IO.print(delta.text()));
              });
      }
  }
  ```

  ```php PHP
  use Anthropic\Beta\Messages\BetaRawContentBlockDeltaEvent;
  use Anthropic\Beta\Messages\BetaTextDelta;
  use Anthropic\Beta\Messages\BetaThinkingDelta;
  use Anthropic\Messages\Model;

  $client = new Client();

  $stream = $client->beta->messages->createStream(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      betas: ['thinking-display-titles-2026-12-01'],
      thinking: ['type' => 'adaptive', 'display' => 'titles'],
      messages: [
          ['role' => 'user', 'content' => 'In five steps, plan a no-downtime move of a 2 TB orders table.']
      ],
  );

  foreach ($stream as $event) {
      if ($event instanceof BetaRawContentBlockDeltaEvent) {
          echo match (true) {
              $event->delta instanceof BetaThinkingDelta => $event->delta->thinking,
              $event->delta instanceof BetaTextDelta => $event->delta->text,
              default => '',
          };
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  stream = client.beta.messages.stream(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16000,
    betas: ["thinking-display-titles-2026-12-01"],
    thinking: { type: "adaptive", display: "titles" },
    messages: [
      { role: "user", content: "In five steps, plan a no-downtime move of a 2 TB orders table." }
    ]
  )

  stream.each do |event|
    case event
    when Anthropic::Streaming::ThinkingEvent
      print event.thinking
    when Anthropic::Streaming::TextEvent
      print event.text
    end
  end
  ```

  ```rust Rust
  use std::io::{Write, stdout};

  use anthropic::{
      Client,
      types::{
          beta::{
              AnthropicBeta,
              messages::{
                  BetaContentBlockDelta, BetaMessageParam, BetaMessageStreamEvent,
                  BetaThinkingConfigAdaptive, BetaThinkingDisplayMode, MessageCreateParams,
              },
          },
          messages::Model,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let question =
          BetaMessageParam::user("In five steps, plan a no-downtime move of a 2 TB orders table.");
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(16_000)
          .messages([question])
          .add_beta(AnthropicBeta::ThinkingDisplayTitles2026_12_01)
          .thinking(BetaThinkingConfigAdaptive::new().display(BetaThinkingDisplayMode::Titles))
          .build();

      let mut stream = client.beta().messages().create_stream(params).await?;
      while let Some(event) = stream.try_next().await? {
          if let BetaMessageStreamEvent::ContentBlockDelta(event) = event {
              match event.delta {
                  BetaContentBlockDelta::Thinking(delta) => print!("{}", delta.thinking),
                  BetaContentBlockDelta::Text(delta) => print!("{}", delta.text),
                  _ => {}
              }
              stdout().flush()?;
          }
      }
      Ok(())
  }
  ```
</CodeGroup>

每个标题都作为单独的 `thinking_delta` 事件到达，并以换行符结尾。显示最新的标题，并跳过 `thinking` 字符串为空的事件。

```sse Output wrap
event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"Outlining the provisioning and replication setup step.\n"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"Outlining the bulk copy and change capture step.\n"}}
```

## 最佳实践

* **在标题到达之前显示您自己的指示器：** 一个块可能包含多个标题，也可能没有标题。
* **不要将暂停视为停滞：** 标题可能在推理结束之前就停止。要持续显示进度，请在同一流中添加[估计令牌数](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#showing-progress)。
* **不要解析标题：** 标题的措辞、数量和语言都可能发生变化。
* **原样发回这些块：** 它们与任何其他 `thinking` 块的工作方式相同，遵循[发送回思考块](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#send-thinking-blocks-back)中的规则。

## 注意事项

* **成本：** 您需要为完整的思考令牌付费。[思考定价](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/pricing)介绍了如何计量这些令牌。
* **缺少 beta：** 如果没有 beta 标头，`"titles"` 会返回 400 错误。要在云平台上发送该标头，请参阅[其他平台上的 beta 功能](https://platform.claude.com/docs/zh-CN/api/beta-headers#beta-features-on-other-platforms)。
* **Amazon Bedrock：** 在 `bedrock-runtime` 端点上，Claude 4.6 及更早版本的模型可能会以 400 错误拒绝该标头。如果出现这种情况，请省略该标头并使用其他 display 值。
* **HIPAA：** 标题不符合 [HIPAA 就绪](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#hipaa-readiness)条件。如果您的组织已启用 HIPAA，任何发送 titles beta 标头的请求都会返回 400 错误。请省略该标头，并使用 `"titles"` 以外的 display 值。

## 参考

<CardGroup cols={2}>
  <Card title="思考配置" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration">
    `thinking` 字段、每个模型对每个值的处理方式、display 默认值，以及使用思考时适用的限制。
  </Card>

  <Card title="思考块" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks">
    响应中的思考块和已隐去的思考块、它们的摘要和签名、它们的流式传输方式，以及如何将它们发回。
  </Card>
</CardGroup>

## 可用性

思考标题在部分模型上处于 beta 阶段，并具备零数据保留资格。

### API 支持

* **[Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages)**：以流式传输方式发送请求，并将 `thinking.display` 设置为 `"titles"`。
* **[Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)**：不可用。智能体没有 `thinking` 字段，因此没有显示设置。

#### Claude API、[Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)、[Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)、[Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)、[Microsoft Foundry](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | [所有模型](https://platform.claude.com/docs/zh-CN/models/overview) |

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview)、[Claude Mythos 5.2](https://platform.claude.com/docs/zh-CN/models/mythos-5-2/overview)、[Claude Fable 5.1](https://platform.claude.com/docs/zh-CN/models/fable-5-1/overview)、[Claude Mythos 5.1](https://platform.claude.com/docs/zh-CN/models/mythos-5-1/overview)、[Claude Fable 5](https://platform.claude.com/docs/zh-CN/models/fable-5/overview)、[Claude Opus 5.6](https://platform.claude.com/docs/zh-CN/models/opus-5-6/overview)、[Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview)、[Claude Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview)、[Claude Opus 4.8](https://platform.claude.com/docs/zh-CN/models/opus-4-8/overview)、[Claude Opus 4.7](https://platform.claude.com/docs/zh-CN/models/opus-4-7/overview)、[Claude Sonnet 5.6](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/overview)、[Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview)、[Claude Sonnet 5](https://platform.claude.com/docs/zh-CN/models/sonnet-5/overview)、[Claude Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview) |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta<sup>1</sup> | [Claude Opus 4.6](https://platform.claude.com/docs/zh-CN/models/opus-4-6/overview)、[Claude Opus 4.5](https://platform.claude.com/docs/zh-CN/models/opus-4-5/overview)、[Claude Sonnet 4.6](https://platform.claude.com/docs/zh-CN/models/sonnet-4-6/overview)、[Claude Haiku 4.5](https://platform.claude.com/docs/zh-CN/models/haiku-4-5/overview) |

1. Claude 4.6 及更早版本的模型可能会以 400 错误拒绝该 beta 标头。

### 所需的 beta 请求头

[Beta 请求头概览](https://platform.claude.com/docs/zh-CN/api/beta-headers)

Beta 请求头让您可以在实验性功能和新模型能力成为标准 API 的一部分之前访问它们。

* `thinking-display-titles-2026-12-01`

### 数据处理

[数据处理概览](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#feature-eligibility)

| 项目 | 零数据保留 | HIPAA |
| ----- | ----- | ----- |
| 状态 | 具备资格（[涵盖的模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) 受限制） | 不具备资格 |
| 详细信息 | — | 来自已启用 HIPAA 的组织且发送该 beta 标头的请求会返回 400 错误。 |

适用的端点：

* `/v1/messages` 使用 `display: "titles"`
