---
title: 服务器端回退
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback
description: 让 API 在另一个模型上重试被拒绝的请求，并返回一个响应。
featureMetadata:
  status: beta
  betaHeader: server-side-fallback-2026-07-01
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
  supportedPlatforms:
    Claude API: beta
    Claude Models on Google Cloud (Anthropic managed): beta
---

> **服务器端回退目前处于 beta 阶段:** 在每个请求中发送 `server-side-fallback-2026-07-01` beta。

让 Claude Code 将此功能添加到您的项目中

```text
/claude-api 按照 https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback 的描述，为此项目添加服务器端回退
```

“Server-side fallback”（服务器端回退）会在同一个 API 调用内，在另一个模型上重试被拒绝的请求。您的用户只需一次往返即可获得答案，您的代码也无需编写任何重试逻辑。响应中会注明给出回答的模型。

## 何时使用服务器端回退

在以下情况下使用服务器端回退：

* 希望通过一个请求获得答案，即使第一个模型拒绝了请求
* 不想维护一份需要持续更新的回退模型列表
* 已经测试过某个特定模型，并希望由它接管
* 通过 HTTP 调用 API，或使用没有 SDK 的语言调用 API

当您希望由 SDK 进行重试，或者[可用性](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback#feature-availability)中未列出您的模型或平台时，请使用[客户端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback)。当模型的选择取决于您应用的逻辑时，请参阅[在另一个模型上重试被拒绝的请求](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model)。

服务器端回退仅在 Messages API 上可用。使用 Managed Agents 时，请按照[拒绝与回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback#managed-agents)中的描述处理被拒绝的轮次。

## 服务器端回退的作用

当安全分类器拒绝请求时，API 会在回退模型上再次运行该请求。第一个模型上的速率限制、过载或服务器错误会照常返回，不会触发回退。

![序列图：请求的模型拒绝了请求，API 将同一请求发送到回退模型](https://platform.claude.com/docs/zh-CN/images/server-side-fallback-sequence.svg)

三个参与方并排排列：您的应用、请求的模型和回退模型，时间自上而下推进。您的应用向请求的模型发送带有 fallbacks 字段的请求。请求的模型拒绝了请求。API 将同一请求发送到回退模型。回退模型将答案连同 fallback\_message 条目返回给您的应用。或者，如果回退模型也拒绝了请求，您的应用将收到最后一次拒绝。

在大约 1 小时内，该对话中的后续请求可以直接发送到回退模型。这种[粘性路由](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses#sticky-routing)会跳过很可能被拒绝的尝试。

有关受支持的模型，请参阅[可用性](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback#feature-availability)。

## 基本用法

将 `fallbacks` 设置为 `"default"`，即可在 Anthropic 针对该拒绝类别推荐的模型上重试。没有推荐模型的类别将保持被拒绝状态。

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: server-side-fallback-2026-07-01" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "fallbacks": "default",
      "messages": [
        {"role": "user", "content": "How do I prevent buffer overflows in C?"}
      ]
    }'
  ```

  ```bash CLI
  ant beta:messages create \
    --beta server-side-fallback-2026-07-01 \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --fallbacks default \
    --message '{role: user, content: "How do I prevent buffer overflows in C?"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.beta.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      fallbacks="default",
      messages=[
          {
              "role": "user",
              "content": "How do I prevent buffer overflows in C?",
          }
      ],
      betas=["server-side-fallback-2026-07-01"],
  )
  print(response.model)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.beta.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    fallbacks: "default",
    messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }],
    betas: ["server-side-fallback-2026-07-01"]
  });
  console.log(response.model);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var response = await client.Beta.Messages.Create(
      new()
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 1024,
          Fallbacks = new Default(),
          Messages =
          [
              new BetaUserMessageParam
              {
                  Content = "How do I prevent buffer overflows in C?",
              },
          ],
          Betas = [AnthropicBeta.ServerSideFallback2026_07_01],
      }
  );
  Console.WriteLine(response.Model.Raw());
  ```

  ```go Go
  client := anthropic.NewClient()
  ctx := context.Background()

  params := anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Fallbacks: anthropic.BetaFallbacksParamOfDefault(),
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(
  			anthropic.NewBetaTextBlock(
  				"How do I prevent buffer overflows in C?",
  			),
  		),
  	},
  	Betas: []anthropic.AnthropicBeta{
  		anthropic.AnthropicBetaServerSideFallback2026_07_01,
  	},
  }
  response, err := client.Beta.Messages.New(ctx, params)
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response.Model)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  BetaMessage response = client.beta().messages().create(
      MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024)
          .fallbacksDefault()
          .addUserMessage("How do I prevent buffer overflows in C?")
          .addBeta(AnthropicBeta.SERVER_SIDE_FALLBACK_2026_07_01)
          .build());
  IO.println(response.model().asString());
  ```

  ```php PHP
  $client = new Client();

  $response = $client->beta->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 1024,
      fallbacks: 'default',
      messages: [
          [
              'role' => 'user',
              'content' => 'How do I prevent buffer overflows in C?',
          ],
      ],
      betas: [AnthropicBeta::SERVER_SIDE_FALLBACK_2026_07_01],
  );
  echo $response->model, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    fallbacks: :default,
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ],
    betas: [Anthropic::AnthropicBeta::SERVER_SIDE_FALLBACK_2026_07_01]
  )
  puts response.model
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = BetaMessageParam::user("How do I prevent buffer overflows in C?");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages([question])
      .fallbacks(BetaFallbacksParam::Default)
      .add_beta(AnthropicBeta::ServerSideFallback2026_07_01)
      .build();
  let response = client.beta().messages().create(params).await?;
  println!("{}", response.model);
  ```
</CodeGroup>

## 指定您自己的回退模型

最多列出三个模型，API 会按顺序运行它们，直到有一个模型给出回答。每个模型都必须是所请求模型的[允许的回退模型](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models)之一。每个条目还可以更改[每次尝试的设置](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/requests#settings-for-each-attempt)，例如 `max_tokens`。

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: server-side-fallback-2026-07-01" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-5",
      "max_tokens": 1024,
      "fallbacks": [
        {"model": "claude-opus-5"},
        {"model": "claude-opus-4-8"}
      ],
      "messages": [
        {"role": "user", "content": "How do I prevent buffer overflows in C?"}
      ]
    }'
  ```

  ```bash CLI
  ant beta:messages create \
    --beta server-side-fallback-2026-07-01 \
    --model claude-opus-5-5 \
    --max-tokens 1024 \
    --fallbacks '[{"model": "claude-opus-5"}, {"model": "claude-opus-4-8"}]' \
    --message '{role: user, content: "How do I prevent buffer overflows in C?"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.beta.messages.create(
      model="claude-opus-5-5",
      max_tokens=1024,
      fallbacks=[
          {"model": "claude-opus-5"},
          {"model": "claude-opus-4-8"},
      ],
      messages=[
          {
              "role": "user",
              "content": "How do I prevent buffer overflows in C?",
          }
      ],
      betas=["server-side-fallback-2026-07-01"],
  )
  print(response.model)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.beta.messages.create({
    model: "claude-opus-5-5",
    max_tokens: 1024,
    fallbacks: [{ model: "claude-opus-5" }, { model: "claude-opus-4-8" }],
    messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }],
    betas: ["server-side-fallback-2026-07-01"]
  });
  console.log(response.model);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var response = await client.Beta.Messages.Create(
      new()
      {
          Model = Model.ClaudeOpus5_5,
          MaxTokens = 1024,
          Fallbacks = new([new(Model.ClaudeOpus5), new(Model.ClaudeOpus4_8)]),
          Messages =
          [
              new BetaUserMessageParam
              {
                  Content = "How do I prevent buffer overflows in C?",
              },
          ],
          Betas = [AnthropicBeta.ServerSideFallback2026_07_01],
      }
  );
  Console.WriteLine(response.Model.Raw());
  ```

  ```go Go
  client := anthropic.NewClient()
  ctx := context.Background()

  params := anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_5,
  	MaxTokens: 1024,
  	Fallbacks: anthropic.BetaFallbacksParamUnion{
  		OfBetaFallbackArray: []anthropic.BetaFallbackParam{
  			{Model: anthropic.ModelClaudeOpus5},
  			{Model: anthropic.ModelClaudeOpus4_8},
  		},
  	},
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(
  			anthropic.NewBetaTextBlock(
  				"How do I prevent buffer overflows in C?",
  			),
  		),
  	},
  	Betas: []anthropic.AnthropicBeta{
  		anthropic.AnthropicBetaServerSideFallback2026_07_01,
  	},
  }
  response, err := client.Beta.Messages.New(ctx, params)
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response.Model)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  BetaMessage response = client.beta().messages().create(
      MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(1024)
          .fallbacksOfFallbackParams(List.of(
              BetaFallbackParam.builder().model(Model.CLAUDE_OPUS_5).build(),
              BetaFallbackParam.builder()
                  .model(Model.CLAUDE_OPUS_4_8)
                  .build()))
          .addUserMessage("How do I prevent buffer overflows in C?")
          .addBeta(AnthropicBeta.SERVER_SIDE_FALLBACK_2026_07_01)
          .build());
  IO.println(response.model().asString());
  ```

  ```php PHP
  $client = new Client();

  $response = $client->beta->messages->create(
      model: Model::CLAUDE_OPUS_5_5,
      maxTokens: 1024,
      fallbacks: [
          ['model' => Model::CLAUDE_OPUS_5],
          ['model' => Model::CLAUDE_OPUS_4_8],
      ],
      messages: [
          [
              'role' => 'user',
              'content' => 'How do I prevent buffer overflows in C?',
          ],
      ],
      betas: [AnthropicBeta::SERVER_SIDE_FALLBACK_2026_07_01],
  );
  echo $response->model, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 1024,
    fallbacks: [
      {model: Anthropic::Model::CLAUDE_OPUS_5},
      {model: Anthropic::Model::CLAUDE_OPUS_4_8}
    ],
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ],
    betas: [Anthropic::AnthropicBeta::SERVER_SIDE_FALLBACK_2026_07_01]
  )
  puts response.model
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = BetaMessageParam::user("How do I prevent buffer overflows in C?");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_5)
      .max_tokens(1024)
      .messages([question])
      .fallbacks([
          BetaFallbackParam::new(Model::ClaudeOpus5),
          BetaFallbackParam::new(Model::ClaudeOpus4_8),
      ])
      .add_beta(AnthropicBeta::ServerSideFallback2026_07_01)
      .build();
  let response = client.beta().messages().create(params).await?;
  println!("{}", response.model);
  ```
</CodeGroup>

在 Claude Opus 5.6 和 Claude Sonnet 5.6 上，即使您指定了回退模型，服务器端回退也绝不会重试 `general_harms` 或 `reasoning_extraction` 拒绝。对于 `reasoning_extraction`，请改为[修改提示](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction)。

## 检查是哪个模型给出了回答

在 `usage.iterations` 中查找 `fallback_message` 条目，它表示回退模型已运行。当 `stop_reason` 不是 `refusal` 时，即由该模型给出了回答。`fallback` 块标记了一个模型移交给下一个模型的位置。在此响应中，`FALLBACK_MODEL_ID` 代表该模型的 ID。

```json Response wrap
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "model": "FALLBACK_MODEL_ID",
  "content": [
    {
      "type": "fallback",
      "from": { "model": "claude-opus-5-5" },
      "to": { "model": "FALLBACK_MODEL_ID" },
      "trigger": { "type": "refusal", "category": "cyber" }
    },
    {
      "type": "text",
      "text": "Start with bounds checks on every copy into a buffer."
    }
  ],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "stop_details": null,
  "usage": {
    "input_tokens": 412,
    "output_tokens": 264,
    "iterations": [
      {
        "type": "message",
        "model": "claude-opus-5-5",
        "input_tokens": 535,
        "output_tokens": 0,
        "cache_read_input_tokens": 0,
        "cache_creation_input_tokens": 0
      },
      {
        "type": "fallback_message",
        "model": "FALLBACK_MODEL_ID",
        "input_tokens": 412,
        "output_tokens": 264,
        "cache_read_input_tokens": 0,
        "cache_creation_input_tokens": 0
      }
    ]
  }
}
```

对于流，请参阅[使用服务器端回退进行流式响应](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback)。

## 继续对话

将助手轮次连同其 `fallback` 块原样发回。在后续请求中保留 beta 和 `fallbacks`。当第一个模型已写出流式响应的一部分时，请省略[发回该轮次](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses#send-the-turn-back)中列出的块。

## 注意事项

* **成本：** 每次尝试均按其各自模型的价格计费。[服务器端回退定价](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/pricing)介绍了如何解读这些费用。
* **速率限制：** 每次尝试都计入其各自模型的限制。如果回退模型没有余量，您将收到拒绝，因此请根据您预期的拒绝量来设定其限制。
* **Schema：** 使用结构化输出或严格工具使用时，您可能会收到拒绝且不会进行进一步的回退尝试。服务器端回退响应中的[结构化输出和严格工具使用](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses#structured-outputs-and-strict-tool-use)列出了相关情况。
* **消息线程：** 在线程上，API [可能会跳过回退模型](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#fallbacks)。SDK 的 beta 工具运行器[默认使用线程](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#sdk-helper-handles)。
* **延迟：** 如果在产生任何输出之前发生拒绝，首字节时间会包含被拒绝的那次尝试。
* **设置变更：** 如果回退模型不支持您的 effort 级别、思考类型或快速模式，它会使用自己的默认值，且不会报错。
* **冲突：** 请求不能将 `fallbacks` 与[批处理](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing)、[回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit)令牌或客户端回退中间件结合使用。
* **Resumable Messages：** 启用[Resumable Messages](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption)后，回退模型会重新开始生成被中断的文本。对于在 `max_tokens` 或服务器超时后恢复的请求，不会运行回退。

## 有关服务器端回退的更多内容

<CardGroup cols={2}>
  <Card title="服务器端回退定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/pricing">
    请求的每次尝试如何计费，以及响应在何处报告这些信息。
  </Card>

  <Card title="服务器端回退故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/troubleshooting">
    针对未发生回退的请求、来自意外模型的响应以及 fallbacks 字段错误的解决方法。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="服务器端回退请求" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/requests">
    fallbacks 字段的规则、每次尝试的设置如何解析，以及它如何与其他功能配合使用。
  </Card>

  <Card title="服务器端回退响应" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses">
    发生回退后响应包含哪些内容（包括使用和不使用流式传输的情况），以及在下一轮中应发回什么。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="使用服务器端回退进行流式响应" icon="lightning" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback">
    在文本流式传输时显示文本，标记另一个模型接管的位置，并找出给出回答的模型。
  </Card>
</CardGroup>

## 了解更多

<CardGroup cols={2}>
  <Card title="Claude Fable 5 的分类器回退与计费" icon="book" href="https://platform.claude.com/cookbook/fable-5-fallback-billing-guide">
    检测被拒绝的请求，并在服务器端或 SDK 中回退到另一个模型。
  </Card>
</CardGroup>

## 可用性

服务器端回退在部分模型上处于 beta 阶段。

### API 支持

* **[Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)**：不可用。

#### Claude API、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview)、[Claude Mythos 5.2](https://platform.claude.com/docs/zh-CN/models/mythos-5-2/overview)、[Claude Fable 5.1](https://platform.claude.com/docs/zh-CN/models/fable-5-1/overview)、[Claude Mythos 5.1](https://platform.claude.com/docs/zh-CN/models/mythos-5-1/overview)、[Claude Fable 5](https://platform.claude.com/docs/zh-CN/models/fable-5/overview)、[Claude Opus 5.6](https://platform.claude.com/docs/zh-CN/models/opus-5-6/overview)、[Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview)、[Claude Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview)、[Claude Sonnet 5.6](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/overview)、[Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview) |

### 所需的 beta 请求头

[Beta 请求头概览](https://platform.claude.com/docs/zh-CN/api/beta-headers)

Beta 请求头让您可以在实验性功能和新模型能力成为标准 API 的一部分之前访问它们。

* `server-side-fallback-2026-07-01`或`server-side-fallback-2026-06-01`
