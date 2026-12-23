---
title: 流式传输思考摘要
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/streaming-thinking-summaries
description: 在 Claude 的思考摘要到达时即时显示，然后显示答案。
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

流式传输 Claude 的[思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)摘要，向用户展示它是如何得出答案的。

## 在思考和文本到达时即时打印

请求将 `display` 设置为 `"summarized"`，循环会将 `thinking_delta` 事件与 `text_delta` 事件分开打印。

<CodeGroup>
  ```bash cURL wrap
  # 令牌来自 ant auth login。工作负载或密钥持有者会发送其自身的凭据。
  curl -N https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "stream": true,
      "thinking": {"type": "adaptive", "display": "summarized"},
      "messages": [{
        "role": "user",
        "content": "A $120 jacket is 25% off, and I have a $15 coupon. Sales tax is 8%. Which should the store apply first for the lowest total, and what do I pay?"
      }]
    }'
  ```

  ```bash CLI
  ant messages create --stream <<'YAML'
  model: claude-opus-5-6
  max_tokens: 16000
  thinking:
    type: adaptive
    display: summarized
  messages:
    - role: user
      content: >-
        A $120 jacket is 25% off, and I have a $15 coupon.
        Sales tax is 8%. Which should the store apply first for
        the lowest total, and what do I pay?
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  prompt = (
      "A $120 jacket is 25% off, and I have a $15 coupon. "
      "Sales tax is 8%. Which should the store apply first for "
      "the lowest total, and what do I pay?"
  )

  with client.messages.stream(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive", "display": "summarized"},
      messages=[{"role": "user", "content": prompt}],
  ) as stream:
      for event in stream:
          match event.type:
              case "content_block_start":
                  print(f"\n[{event.content_block.type}]")
              case "content_block_delta":
                  delta = event.delta
                  match delta.type:
                      case "thinking_delta":
                          print(delta.thinking, end="", flush=True)
                      case "text_delta":
                          print(delta.text, end="", flush=True)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const prompt =
    "A $120 jacket is 25% off, and I have a $15 coupon. " +
    "Sales tax is 8%. Which should the store apply first for " +
    "the lowest total, and what do I pay?";

  const stream = client.messages.stream({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive", display: "summarized" },
    messages: [{ role: "user", content: prompt }]
  });

  for await (const event of stream) {
    switch (event.type) {
      case "content_block_start":
        console.log(`\n[${event.content_block.type}]`);
        break;
      case "content_block_delta":
        switch (event.delta.type) {
          case "thinking_delta":
            process.stdout.write(event.delta.thinking);
            break;
          case "text_delta":
            process.stdout.write(event.delta.text);
            break;
        }
        break;
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var prompt =
      "A $120 jacket is 25% off, and I have a $15 coupon. "
      + "Sales tax is 8%. Which should the store apply first for "
      + "the lowest total, and what do I pay?";

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive
      {
          Display = Display.Summarized,
      },
      Messages = [new UserMessageParam { Content = prompt }],
  };

  var stream = client.Messages.CreateStreaming(parameters);
  await foreach (var streamEvent in stream)
  {
      if (streamEvent.TryPickContentBlockStart(out var start))
      {
          Console.WriteLine($"\n[{start.ContentBlock.Type.Raw()}]");
      }
      else if (streamEvent.TryPickContentBlockDelta(out var delta))
      {
          if (delta.Delta.TryPickThinking(out var thinking))
          {
              Console.Write(thinking.Thinking);
          }
          else if (delta.Delta.TryPickText(out var text))
          {
              Console.Write(text.Text);
          }
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  prompt := "A $120 jacket is 25% off, and I have a $15 coupon. " +
  	"Sales tax is 8%. Which should the store apply first for " +
  	"the lowest total, and what do I pay?"

  thinking := anthropic.ThinkingConfigAdaptiveParam{
  	Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  }
  params := anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &thinking,
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
  	},
  }
  stream := client.Messages.NewStreaming(context.Background(), params)

  for stream.Next() {
  	switch event := stream.Current().AsAny().(type) {
  	case anthropic.ContentBlockStartEvent:
  		fmt.Printf("\n[%s]\n", event.ContentBlock.Type)
  	case anthropic.ContentBlockDeltaEvent:
  		switch delta := event.Delta.AsAny().(type) {
  		case anthropic.ThinkingDelta:
  			fmt.Print(delta.Thinking)
  		case anthropic.TextDelta:
  			fmt.Print(delta.Text)
  		}
  	}
  }
  if err := stream.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  String prompt = "A $120 jacket is 25% off, and I have a $15 coupon. "
      + "Sales tax is 8%. Which should the store apply first for "
      + "the lowest total, and what do I pay?";

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder()
          .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
          .build())
      .addUserMessage(prompt)
      .build();

  try (var stream = client.messages().createStreaming(params)) {
      stream.stream().forEach(event -> {
          event.contentBlockStart().ifPresent(start ->
              IO.println("\n[" + start.contentBlock().type() + "]"));
          event.contentBlockDelta().ifPresent(delta -> {
              delta.delta().thinking().ifPresent(
                  thinking -> IO.print(thinking.thinking()));
              delta.delta().text().ifPresent(text -> IO.print(text.text()));
          });
      });
  }
  ```

  ```php PHP
  $client = new Client();

  $prompt = 'A $120 jacket is 25% off, and I have a $15 coupon. '
      . 'Sales tax is 8%. Which should the store apply first for '
      . 'the lowest total, and what do I pay?';

  $stream = $client->messages->createStream(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive', 'display' => 'summarized'],
      messages: [['role' => 'user', 'content' => $prompt]],
  );

  foreach ($stream as $event) {
      switch (true) {
          case $event instanceof \Anthropic\Messages\RawContentBlockStartEvent:
              echo "\n[{$event->contentBlock->type}]\n";
              break;
          case $event instanceof \Anthropic\Messages\RawContentBlockDeltaEvent:
              switch (true) {
                  case $event->delta instanceof \Anthropic\Messages\ThinkingDelta:
                      echo $event->delta->thinking;
                      break;
                  case $event->delta instanceof \Anthropic\Messages\TextDelta:
                      echo $event->delta->text;
                      break;
              }
              break;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  prompt = "A $120 jacket is 25% off, and I have a $15 coupon. " \
    "Sales tax is 8%. Which should the store apply first for " \
    "the lowest total, and what do I pay?"

  stream = client.messages.stream(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16_000,
    thinking: {type: :adaptive, display: :summarized},
    messages: [{role: "user", content: prompt}]
  )

  stream.each do |event|
    case event
    when Anthropic::Models::RawContentBlockStartEvent
      puts "\n[#{event.content_block.type}]"
    when Anthropic::Streaming::ThinkingEvent
      print event.thinking
    when Anthropic::Streaming::TextEvent
      print event.text
    end
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let prompt = "A $120 jacket is 25% off, and I have a $15 coupon. \
      Sales tax is 8%. Which should the store apply first for \
      the lowest total, and what do I pay?";

  let thinking = ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized);
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(16_000)
      .thinking(thinking)
      .messages([MessageParam::user(prompt)])
      .build();

  let mut stream = client.messages().create_stream(params).await?;
  while let Some(event) = stream.try_next().await? {
      match event {
          MessageStreamEvent::ContentBlockStart(event) => {
              println!("\n[{}]", event.content_block.kind());
          }
          MessageStreamEvent::ContentBlockDelta(event) => match event.delta {
              ContentBlockDelta::Thinking(delta) => {
                  print!("{}", delta.thinking)
              }
              ContentBlockDelta::Text(delta) => {
                  print!("{}", delta.text)
              }
              _ => {}
          },
          _ => {}
      }
      stdout().flush()?;
  }
  ```
</CodeGroup>

## 结果

SDK 程序会在每个块开始时打印一个标签。此处的摘要仅作示例。

```text Output wrap
[thinking]
Compare both orders. Discount first gives $75.00, and coupon first gives $78.75. Add 8% tax to the lower one.
[text]
**Apply the 25% discount first, then the $15 coupon.** You'll pay **$81.00**. ...
```

## 您会注意到的情况

* **该块是可选的：** Claude 可以跳过思考，此时流会直接以文本开始。
* **文本分批到达：** 思考内容可能以大块形式到达，块与块之间会有停顿。
* **部分摘要到达较晚：** 在 Claude Opus 5.6 和 Claude Sonnet 5.6 上，[摘要会在推理结束后到达](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream)，因此代码会在停顿之后打印它。要在停顿期间显示状态，请使用[思考标题](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/titles)。
* **签名最后到达：** 要继续对话，请使用 SDK 的辅助方法构建最终消息，以保留签名。事件顺序请参阅"思考块"中的[思考块流式传输](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#streaming)。

## 更多关于思考的内容

<CardGroup cols={2}>
  <Card title="思考" icon="brain" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking">
    让 Claude 在回答之前推理问题，并选择您能看到多少推理内容。
  </Card>

  <Card title="定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/pricing">
    思考令牌如何计费、响应在何处报告它们，以及如何限制思考的成本。
  </Card>

  <Card title="故障排查" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting">
    修复空的或缺失的思考块、被截断的答案、丢失的缓存命中，以及与思考块相关的错误。
  </Card>

  <Card title="常见问题" icon="help" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/faq">
    关于思考显示什么、花费多少以及需要存储和回传什么的简短解答。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="思考配置" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration">
    `thinking` 字段、每个模型对每个值的处理方式、显示默认值，以及使用思考时适用的限制。
  </Card>

  <Card title="思考块" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks">
    响应中的思考块和已隐去的思考块、它们的摘要和签名、它们如何流式传输，以及如何将它们回传。
  </Card>

  <Card title="思考与工具使用" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/tool-use">
    思考在工具循环中如何工作，包括需要回传的块、轮次中的变化、工具选择，以及思考出现的位置。
  </Card>

  <Card title="思考上下文与缓存" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/context-and-caching">
    每个模型保留哪些先前的思考块、思考如何计入上下文窗口，以及哪些情况会使提示缓存失效。
  </Card>
</CardGroup>

## 更多示例

<CardGroup cols={2}>
  <Card title="构建跨工具调用进行思考的智能体" icon="graduation-cap" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/think-with-tools-across-turns">
    构建一个小型库存智能体，它在工具调用之间进行推理，并将推理从一个轮次保留到下一个轮次。
  </Card>
</CardGroup>
