---
title: 拒绝与回退
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback
description: 被拒绝的请求是什么样子，以及如何从另一个模型获得答案。
featureMetadata:
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-haiku-5-5
  supportedPlatforms:
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

让 Claude 帮助您理解本页

添加到我的项目:

```text
/claude-api 按照 https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback 的描述，为此项目添加拒绝处理和回退
```

Explain it:

```text
阅读 https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback 并解释拒绝与回退会如何影响我的应用
```

“Safety classifier”（安全分类器）是在请求和响应上运行的检查。当某个安全分类器拒绝请求时，响应就是一次拒绝：一个不包含答案或仅包含部分答案的正常响应。您的应用需要检测拒绝，并且通常可以通过回退到另一个模型来获得答案。

## 拒绝与回退何时会影响您

在以下情况下，拒绝与回退很重要：

* 您收到了一个成功的响应，但其中没有答案，或者答案中途停止
* 您发送的工作涉及安全、生命科学、机器学习或数学领域，在这些领域中，良性请求也可能被拒绝
* 您要求 Claude 在响应中写出其推理过程
* 您希望在第一个模型拒绝时，用户仍能获得答案

## 拒绝与回退的作用

拒绝会在产生任何输出之前或在输出中途结束响应。HTTP 状态仍为 200，因此错误处理程序和自动重试不会捕获它。当请求属于某个具名策略领域（例如网络危害）时，响应会指明是哪个领域。

回退会将同一请求发送到另一个模型。每个模型都有各自的安全保障措施，因此另一个模型通常可以作答。此时答案来自该模型，而该模型的能力可能较弱。

## 您会看到什么

拒绝的 `stop_reason` 设置为 `refusal`，并由 `stop_details` 进行解释。`category` 和 `explanation` 字段可能为 `null`。

```json Response wrap
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "model": "claude-opus-5-5",
  "content": [],
  "stop_reason": "refusal",
  "stop_sequence": null,
  "stop_details": {
    "type": "refusal",
    "category": "cyber",
    "explanation": "This request was declined because it could enable cyber harm."
  },
  "usage": { "input_tokens": 412, "output_tokens": 0 }
}
```

## 应该怎么做

在读取内容之前先检查 `stop_reason`。遇到拒绝时，丢弃任何部分输出，并显示解释或您自己的消息。

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [
        {"role": "user", "content": "How do I prevent buffer overflows in C?"}
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{role: user, content: "How do I prevent buffer overflows in C?"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[
          {
              "role": "user",
              "content": "How do I prevent buffer overflows in C?",
          }
      ],
  )

  if response.stop_reason == "refusal":
      details = response.stop_details
      explanation = details.explanation if details else None
      print(explanation or "This request was declined.")
  else:
      for block in response.content:
          if block.type == "text":
              print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }]
  });

  if (response.stop_reason === "refusal") {
    console.log(response.stop_details?.explanation ?? "This request was declined.");
  } else {
    for (const block of response.content) {
      if (block.type === "text") {
        console.log(block.text);
      }
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var response = await client.Messages.Create(
      new()
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 1024,
          Messages =
          [
              new UserMessageParam
              {
                  Content = "How do I prevent buffer overflows in C?",
              },
          ],
      }
  );

  if (response.StopReason == StopReason.Refusal)
  {
      Console.WriteLine(
          response.StopDetails?.Explanation ?? "This request was declined.");
  }
  else
  {
      foreach (var block in response.Content)
      {
          if (block.TryPickText(out var text))
              Console.WriteLine(text.Text);
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  params := anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(
  			anthropic.NewTextBlock("How do I prevent buffer overflows in C?"),
  		),
  	},
  }
  response, err := client.Messages.New(context.Background(), params)
  if err != nil {
  	log.Fatal(err)
  }

  if response.StopReason == anthropic.StopReasonRefusal {
  	fmt.Println(cmp.Or(
  		response.StopDetails.Explanation,
  		"This request was declined.",
  	))
  	return
  }
  for _, block := range response.Content {
  	if text, ok := block.AsAny().(anthropic.TextBlock); ok {
  		fmt.Println(text.Text)
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  Message response = client.messages().create(MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024)
      .addUserMessage("How do I prevent buffer overflows in C?")
      .build());

  if (response.stopReason().filter(StopReason.REFUSAL::equals).isPresent()) {
      IO.println(response.stopDetails()
          .flatMap(RefusalStopDetails::explanation)
          .orElse("This request was declined."));
  } else {
      response.content().forEach(block ->
          block.text().ifPresent(text -> IO.println(text.text())));
  }
  ```

  ```php PHP
  $client = new Client();

  $response = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 1024,
      messages: [
          [
              'role' => 'user',
              'content' => 'How do I prevent buffer overflows in C?',
          ],
      ],
  );

  if ($response->stopReason === 'refusal') {
      echo $response->stopDetails?->explanation ?: 'This request was declined.',
          PHP_EOL;
  } else {
      foreach ($response->content as $block) {
          if ($block instanceof \Anthropic\Messages\TextBlock) {
              echo $block->text, PHP_EOL;
          }
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ]
  )

  if response.stop_reason == :refusal
    puts response.stop_details&.explanation || "This request was declined."
  else
    response.content.each do |block|
      puts block.text if block.is_a?(Anthropic::Models::TextBlock)
    end
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages([MessageParam::user(
          "How do I prevent buffer overflows in C?",
      )])
      .build();
  let response = client.messages().create(params).await?;

  if response.stop_reason == Some(StopReason::Refusal) {
      let explanation = if let Some(StopDetails::Refusal(details)) = &response.stop_details {
          details.explanation.as_deref()
      } else {
          None
      };
      println!("{}", explanation.unwrap_or("This request was declined."));
  } else {
      println!("{}", response.text());
  }
  ```
</CodeGroup>

然后，选择如何在另一个模型上重试。同一模型通常会再次拒绝同一请求。<sup>[1](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback#user-content-fn-haiku)</sup>

| 方式 | 适用场景 | 权衡 |
| ----- | ----- | ----- |
| [服务器端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback) | 您希望 API 在一次请求内进行重试 | 该功能处于 beta 阶段，并且您只能指定允许的模型 |
| [客户端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback) | 您使用 SDK，并希望在客户端上进行一次设置 | 该功能处于 beta 阶段，并且每次重试都是另一个请求 |
| [自行编写重试](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model) | 您需要自定义逻辑 | 您需要自行编写，并兑换[回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit)以避免为第二次缓存写入付费 |

类别为 `reasoning_extraction` 的拒绝需要修改提示，而不是更换模型。[推理提取](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction)列出了可以改为请求的内容。使用流式传输时，还需处理[流式传输拒绝](https://platform.claude.com/docs/zh-CN/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals)，这类拒绝可能在文本已显示在屏幕上之后才到达。

启用 [Resumable Messages](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption) 时，拒绝会将被中断的块排除在 `content` 之外，并可能返回一个令牌，用于[在另一个模型上恢复](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals#retry-on-another-model)。该令牌取代回退抵扣令牌。

## Managed Agents

在 Managed Agents 中，拒绝会结束智能体的轮次，会话随之进入空闲状态。当空闲事件的 `stop_reason` 或 `stop_details` 的类型为 `refusal` 时，应将该轮次视为被拒绝。[拒绝响应](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/responses#managed-agents)中列出了相关规则。

## 最佳实践

* **单独统计拒绝：** 错误率不包含拒绝。记录每次拒绝以及每个由回退模型提供的响应，然后针对两个计数之间的差距设置告警。
* **覆盖每条请求路径：** 重试处理程序、后台工作进程、子智能体以及工具内部的模型调用，都各自需要配置回退。
* **在请求上设置回退：** 共享标志或缓存的设置可能会失去同步，使请求在没有任何错误的情况下失去保护。

## 注意事项

* **成本：** 输出中途的拒绝会计费。[拒绝与回退定价](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/pricing)列出了在产生任何输出之前也会计费的类别。
* **速率限制：** 被拒绝的请求无论是否计费，都会计入您的[速率限制](https://platform.claude.com/docs/zh-CN/api/rate-limits)。
* **之前的推理：** 回退模型通常无法读取第一个模型的[思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)。[回退模型](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models#thinking-blocks)说明了应发送的内容。
* **其他形式的拒绝：** 以普通文本形式拒绝的答案不会触发回退。[拒绝的类型](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/responses#kinds-of-decline)对它们进行了比较。
* **AI 研究：** 类别为 `frontier_llm` 的拒绝表示该请求可能涉及可能加速前沿 AI 开发的工作。相邻的 AI 研究工作也可能触发此类别。[拒绝类别](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories)说明了如何处理它。
* **数学研究：** Claude Opus 5.6 和 Claude Sonnet 5.6 可能会拒绝数学和理论计算机科学领域的研究。[数学研究拒绝](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#math-research-refusals)列出了相关领域。
* **Schema：** 带有 schema 的请求可能会收到拒绝，且不会进行回退尝试。[结构化输出和严格工具使用](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses#structured-outputs-and-strict-tool-use)列出了这些情况。

## 有关拒绝与回退的更多内容

<CardGroup cols={2}>
  <Card title="拒绝与回退定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/pricing">
    哪些拒绝会计费，以及在另一个模型上重试会增加哪些费用。
  </Card>

  <Card title="拒绝与回退故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/troubleshooting">
    针对空响应、重复拒绝以及未经任何回退重试的拒绝的修复方法。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="拒绝响应" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/responses">
    拒绝的字段、拒绝何时到达，以及它在批处理、线程、压缩和 Managed Agents 中如何呈现。
  </Card>

  <Card title="拒绝类别" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories">
    拒绝类别的每个值涵盖什么、哪些模型会返回它，以及如何处理它。
  </Card>

  <Card title="回退模型" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models">
    哪些模型可以接管被拒绝的请求，以及它们接管时需要在请求中修改什么。
  </Card>

  <Card title="快速模式下的回退" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fast-mode">
    回退尝试以何种速度运行，以及每种回退方式应设置什么。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="在另一个模型上重试被拒绝的请求" icon="arrows-clockwise" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model">
    在您自己的代码中检测拒绝，将请求发送到第二个模型，并在该模型上继续对话。
  </Card>
</CardGroup>

## 了解更多

<CardGroup cols={2}>
  <Card title="Claude Fable 5 的分类器回退与计费" icon="book" href="https://platform.claude.com/cookbook/fable-5-fallback-billing-guide">
    检测被拒绝的请求，并在服务器端或 SDK 中回退到另一个模型。
  </Card>
</CardGroup>

## 相关主题

<CardGroup cols={2}>
  <Card title="停止原因与回退" icon="list" href="https://platform.claude.com/docs/zh-CN/build-with-claude/handling-stop-reasons">
    了解 Messages API 响应结束的原因，以及您的代码接下来应该做什么。
  </Card>
</CardGroup>

## Footnotes

1. 在 Claude Haiku 5.5 上，只有客户端回退和自行编写重试有效，并且拒绝不附带回退抵扣。有关每个模型允许的内容，请参阅[允许的回退模型](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models)。 [↩](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback#user-content-fnref-haiku)

## 可用性

分类器拒绝在部分模型上可用或处于 beta 阶段，具体取决于API。

### API 支持

* **[Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages)**：始终开启。
* **[Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)**：始终开启。

#### Claude API

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview)、[Claude Mythos 5.2](https://platform.claude.com/docs/zh-CN/models/mythos-5-2/overview)、[Claude Fable 5.1](https://platform.claude.com/docs/zh-CN/models/fable-5-1/overview)、[Claude Mythos 5.1](https://platform.claude.com/docs/zh-CN/models/mythos-5-1/overview)、[Claude Fable 5](https://platform.claude.com/docs/zh-CN/models/fable-5/overview)、[Claude Mythos 5](https://platform.claude.com/docs/zh-CN/models/mythos-5/overview)、[Claude Opus 5.6](https://platform.claude.com/docs/zh-CN/models/opus-5-6/overview)、[Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview)、[Claude Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview)、[Claude Sonnet 5.6](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/overview)、[Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview)、[Claude Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview) |
| [Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) | Beta | Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Haiku 5.5 |

#### [Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Mythos 5、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.5、Claude Haiku 5.5 |

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Fable 5.2、Claude Mythos 5.2、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Haiku 5.5 |

#### [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Haiku 5.5 |
| [Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) | Beta | Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Haiku 5.5 |

#### [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)、[Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)、[Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Fable 5.2、Claude Mythos 5.2、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Mythos 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Haiku 5.5 |

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Haiku 5.5 |
