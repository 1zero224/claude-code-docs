---
title: 流式传输拒绝
url: https://platform.claude.com/docs/zh-CN/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals
description: 当安全分类器停止流时，流如何结束，以及如何处理您已经展示的文本。
featureMetadata:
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
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

**API 支持**：用法因产品而异。

* **Messages API**：流以 `stop_reason` `"refusal"` 结束，`stop_details`（`category` 和 `explanation`）随 `message_delta` 事件送达。
* **Managed Agents**：被拒绝的轮次会结束，会话进入空闲状态。如果 `stop_details.type` 或 `stop_reason.type` 为 `"refusal"`，则应将该轮次视为被拒绝。

安全分类器会在响应流式传输期间对其进行检查，并可能因潜在的策略违规而停止响应。随后流会以拒绝结束，有时是在您的应用已经展示了部分文本之后。您的流处理程序需要检测到拒绝并丢弃这些文本。

## 流式传输拒绝何时会影响您

在以下情况下，流式传输拒绝会对您产生影响：

* 在文本到达时即向用户展示
* 在响应结束之前就对部分输出（例如工具调用）采取行动
* 在流提前停止后继续对话
* 跟踪 Managed Agents 会话的事件

## 流式传输拒绝会做什么

流式传输拒绝会以正常方式关闭流，不会产生错误事件。您已经收到的事件保持不变，因此 API 无法撤回已显示在屏幕上的文本。停止原因只在最后才出现。

被拒绝的轮次会影响对话的其余部分。只要它仍保留在历史记录中，之后发往同一模型的请求就会继续被拒绝。

## 您将看到的内容

`message_delta` 事件包含停止原因及其详细信息。然后，`message_stop` 结束流。

```text Stream wrap
event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"refusal","stop_sequence":null,"stop_details":{"type":"refusal","category":"cyber","explanation":"This request was declined because it could enable cyber harm."}},"usage":{"output_tokens":18}}

event: message_stop
data: {"type":"message_stop"}
```

## 应该怎么做

在流结束时检查停止原因。发生拒绝时，用一条消息替换部分文本，并从历史记录中删除被拒绝的轮次。

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()
  messages: list[anthropic.types.MessageParam] = [
      {"role": "user", "content": "How do I prevent buffer overflows in C?"}
  ]

  with client.messages.stream(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=messages,
  ) as stream:
      for text in stream.text_stream:
          print(text, end="", flush=True)
      response = stream.get_final_message()

  if response.stop_reason == "refusal":
      messages.pop()
      print("\n[This response was stopped. Try rephrasing your message.]")
  else:
      messages.append({"role": "assistant", "content": response.content})
  ```

  ```typescript TypeScript
  const client = new Anthropic();
  const messages: Anthropic.MessageParam[] = [
    { role: "user", content: "How do I prevent buffer overflows in C?" }
  ];

  const stream = client.messages
    .stream({ model: "claude-opus-5-6", max_tokens: 1024, messages })
    .on("text", (text) => process.stdout.write(text));
  const response = await stream.finalMessage();

  if (response.stop_reason === "refusal") {
    messages.pop();
    console.log("\n[This response was stopped. Try rephrasing your message.]");
  } else {
    messages.push({ role: "assistant", content: response.content });
  }
  ```

  ```csharp C#
  AnthropicClient client = new();
  List<MessageParam> messages =
  [
      new UserMessageParam
      {
          Content = "How do I prevent buffer overflows in C?",
      },
  ];

  MessageContentAggregator aggregator = new();
  var events = client.Messages.CreateStreaming(
      new()
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 1024,
          Messages = messages,
      }
  );
  await foreach (var streamEvent in events.CollectAsync(aggregator))
  {
      if (
          streamEvent.TryPickContentBlockDelta(out var delta)
          && delta.Delta.TryPickText(out var text)
      )
          Console.Write(text.Text);
  }
  var response = aggregator.Message();

  if (response.StopReason == StopReason.Refusal)
  {
      messages.RemoveAt(messages.Count - 1);
      Console.WriteLine(
          "\n[This response was stopped. Try rephrasing your message.]");
  }
  else
  {
      messages.Add(
          new AssistantMessageParam
          {
              Content = response.Content
                  .Select(block => new ContentBlockParam(block.Json))
                  .ToList(),
          }
      );
  }
  ```

  ```go Go
  client := anthropic.NewClient()
  messages := []anthropic.MessageParam{
  	anthropic.NewUserMessage(
  		anthropic.NewTextBlock("How do I prevent buffer overflows in C?"),
  	),
  }

  params := anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages:  messages,
  }
  stream := client.Messages.NewStreaming(context.Background(), params)
  var response anthropic.Message
  for stream.Next() {
  	event := stream.Current()
  	if err := response.Accumulate(event); err != nil {
  		log.Fatal(err)
  	}
  	if delta, ok := event.AsAny().(anthropic.ContentBlockDeltaEvent); ok {
  		fmt.Print(delta.Delta.Text)
  	}
  }
  if err := stream.Err(); err != nil {
  	log.Fatal(err)
  }

  if response.StopReason == anthropic.StopReasonRefusal {
  	messages = messages[:len(messages)-1]
  	fmt.Println("\n[This response was stopped. Try rephrasing your message.]")
  } else {
  	messages = append(messages, response.ToParam())
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();
  List<MessageParam> messages = new ArrayList<>();
  messages.add(MessageParam.ofUser(UserMessageParam.builder()
      .content("How do I prevent buffer overflows in C?")
      .build()));

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024)
      .messages(messages)
      .build();

  MessageAccumulator accumulator = MessageAccumulator.create();
  try (StreamResponse<RawMessageStreamEvent> stream =
          client.messages().createStreaming(params)) {
      stream.stream()
          .peek(accumulator::accumulate)
          .forEach(event -> event.contentBlockDelta()
              .flatMap(delta -> delta.delta().text())
              .ifPresent(text -> IO.print(text.text())));
  }
  Message response = accumulator.message();

  if (response.stopReason().filter(StopReason.REFUSAL::equals).isPresent()) {
      messages.removeLast();
      IO.println("\n[This response was stopped. Try rephrasing your message.]");
  } else {
      messages.add(response.toParam());
  }
  ```

  ```php PHP
  $client = new Client();
  $messages = [
      ['role' => 'user', 'content' => 'How do I prevent buffer overflows in C?'],
  ];

  $stream = $client->messages->createStream(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 1024,
      messages: $messages,
  );
  $accumulator = MessageAccumulator::forMessages();
  foreach ($stream as $event) {
      $accumulator->accumulate($event);
      if (
          $event instanceof \Anthropic\Messages\RawContentBlockDeltaEvent
          && $event->delta instanceof \Anthropic\Messages\TextDelta
      ) {
          echo $event->delta->text;
      }
  }
  $response = $accumulator->message();

  if ($response->stopReason === 'refusal') {
      array_pop($messages);
      echo "\n[This response was stopped. Try rephrasing your message.]\n";
  } else {
      $messages[] = ['role' => 'assistant', 'content' => $response->content];
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new
  messages = [{role: "user", content: "How do I prevent buffer overflows in C?"}]

  stream = client.messages.stream(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: messages
  )
  stream.text.each { |text| print text }
  response = stream.accumulated_message

  if response.stop_reason == :refusal
    messages.pop
    puts "\n[This response was stopped. Try rephrasing your message.]"
  else
    messages << {role: "assistant", content: response.content}
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;
  let mut messages = vec![MessageParam::user(
      "How do I prevent buffer overflows in C?",
  )];

  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages(messages.clone())
      .build();
  let mut stream = client.messages().create_stream(params).accumulate().await?;
  while let Some(event) = stream.try_next().await? {
      if let Some(text) = event.text_delta() {
          print!("{text}");
      }
  }
  let response = stream.final_message().await?;

  if response.stop_reason == Some(StopReason::Refusal) {
      messages.pop();
      println!("\n[This response was stopped. Try rephrasing your message.]");
  } else {
      messages.push(response.into());
  }
  ```
</CodeGroup>

若要获得答案，请改为在另一个模型上继续。[服务器端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback)在 API 内部重试，[客户端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback)在 SDK 中重试。两者都会将第二个模型的事件添加到已经打开的流中。<sup>[1](https://platform.claude.com/docs/zh-CN/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals#user-content-fn-haiku)</sup> 针对[推理提取](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction)的拒绝需要换一个提示，而不是换一个模型。

## Managed Agents

在 Managed Agents 中，被拒绝的轮次会在会话的流中以 `session.status_idle` 事件结束。请按照[拒绝响应](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/responses#managed-agents)中的说明，检查 `stop_reason.type` 和 `stop_details.type` 这两个字段中是否出现 `refusal`。

## 注意事项

* **工具调用：** 拒绝可能在工具调用已经流式传输之后才出现。在运行任何会产生更改的工具之前，请等待停止原因。
* **成本：** 在流进行到一半时发生的拒绝会对输入和截至当时的输出计费。[拒绝与回退定价](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/pricing)介绍了在产生任何输出之前发生的拒绝。
* **缺失的详细信息：** `category` 和 `explanation` 可能为 `null`，因此请准备好您自己的消息。

## 了解更多

<CardGroup cols={2}>
  <Card title="Claude Fable 5 的分类器回退与计费" icon="book" href="https://platform.claude.com/cookbook/fable-5-fallback-billing-guide">
    检测被拒绝的请求，并在服务器端或 SDK 中回退到另一个模型。
  </Card>
</CardGroup>

## 相关主题

<CardGroup cols={2}>
  <Card title="流式传输消息" icon="lightning" href="https://platform.claude.com/docs/zh-CN/build-with-claude/streaming">
    在 Claude 编写响应的同时，逐段接收 Messages API 响应。
  </Card>
</CardGroup>

## Footnotes

1. 在 Claude Haiku 5.5 上，服务器端回退不可用，并且客户端回退仅会重试流中的部分拒绝。[客户端回退参考](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback/reference#streaming)按 SDK 列出了这些拒绝。 [↩](https://platform.claude.com/docs/zh-CN/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals#user-content-fnref-haiku)

## 可用性

流式传输拒绝可用或处于 beta 阶段，具体取决于API。

### API 支持

* **[Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages)**：始终开启。流以 `stop_reason` `"refusal"` 结束，`stop_details`（`category` 和 `explanation`）随 `message_delta` 事件送达。
* **[Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)**：始终开启。被拒绝的轮次会结束，会话进入空闲状态。如果 `session.status_idle` 事件上的 `stop_details.type` 或 `stop_reason.type` 为 `"refusal"`，则应将该轮次视为被拒绝。在被拒绝的轮次中，`stop_reason.type` 可能为 `"end_turn"`。在其他任何轮次中，`stop_details` 均为 `null`，在被拒绝的轮次中也可能为 `null`。

#### Claude API、[Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | [所有模型](https://platform.claude.com/docs/zh-CN/models/overview) |
| [Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) | Beta | 所有模型 |

#### [Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)、[Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)、[Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)、[Microsoft Foundry](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | 所有模型 |
