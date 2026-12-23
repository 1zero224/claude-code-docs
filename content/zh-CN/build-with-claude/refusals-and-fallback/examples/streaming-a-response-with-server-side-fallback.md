---
title: 使用服务器端回退进行流式响应
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback
description: 在文本流式传输时显示文本，标记另一个模型接管的位置，并找出作答的模型。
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

[服务器端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback)会在同一个 API 调用中，将被拒绝的请求在另一个模型上重试。在流中，第二个模型可能会在文本已经到达之后接管。当您的应用需要标注或记录是哪个模型编写了响应时，请留意这一交接。

## 在流中跟踪模型

从 `message_start` 中的模型开始，并在每个 `fallback` 块处更新它。

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()

  stream = client.beta.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      fallbacks="default",
      messages=[
          {
              "role": "user",
              "content": "How do I prevent buffer overflows in C?",
          },
      ],
      betas=["server-side-fallback-2026-07-01"],
      stream=True,
  )

  model = None
  for event in stream:
      match event.type:
          case "message_start":
              model = event.message.model
          case "content_block_start":
              block = event.content_block
              if block.type == "fallback":
                  model = block.to.model
          case "content_block_delta":
              delta = event.delta
              if delta.type == "text_delta":
                  print(delta.text, end="", flush=True)
          case "message_delta":
              print(f"\n{model} {event.delta.stop_reason}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const stream = await client.beta.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    fallbacks: "default",
    messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }],
    betas: ["server-side-fallback-2026-07-01"],
    stream: true
  });

  let model: string | undefined;
  for await (const event of stream) {
    switch (event.type) {
      case "message_start":
        model = event.message.model;
        break;
      case "content_block_start":
        if (event.content_block.type === "fallback") {
          model = event.content_block.to.model;
        }
        break;
      case "content_block_delta":
        if (event.delta.type === "text_delta") {
          process.stdout.write(event.delta.text);
        }
        break;
      case "message_delta":
        console.log("\n" + model, event.delta.stop_reason);
        break;
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var stream = client.Beta.Messages.CreateStreaming(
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

  string? model = null;
  await foreach (var streamEvent in stream)
  {
      if (streamEvent.TryPickStart(out var start))
          model = start.Message.Model.Raw();
      else if (
          streamEvent.TryPickContentBlockStart(out var blockStart)
          && blockStart.ContentBlock.TryPickBetaFallback(out var fallback)
      )
          model = fallback.To.Model.Raw();
      else if (
          streamEvent.TryPickContentBlockDelta(out var blockDelta)
          && blockDelta.Delta.TryPickText(out var text)
      )
          Console.Write(text.Text);
      else if (streamEvent.TryPickDelta(out var delta))
          Console.WriteLine($"\n{model} {delta.Delta.StopReason?.Raw()}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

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
  stream := client.Beta.Messages.NewStreaming(context.Background(), params)

  var model anthropic.Model
  for stream.Next() {
  	switch event := stream.Current().AsAny().(type) {
  	case anthropic.BetaRawMessageStartEvent:
  		model = event.Message.Model
  	case anthropic.BetaRawContentBlockStartEvent:
  		if block, ok := event.ContentBlock.AsAny().(anthropic.BetaFallbackBlock); ok {
  			model = block.To.Model
  		}
  	case anthropic.BetaRawContentBlockDeltaEvent:
  		if delta, ok := event.Delta.AsAny().(anthropic.BetaTextDelta); ok {
  			fmt.Print(delta.Text)
  		}
  	case anthropic.BetaRawMessageDeltaEvent:
  		fmt.Printf("\n%s %s\n", model, event.Delta.StopReason)
  	}
  }
  if err := stream.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024)
      .fallbacksDefault()
      .addUserMessage("How do I prevent buffer overflows in C?")
      .addBeta(AnthropicBeta.SERVER_SIDE_FALLBACK_2026_07_01)
      .build();

  AtomicReference<Model> model = new AtomicReference<>();
  try (StreamResponse<BetaRawMessageStreamEvent> stream =
          client.beta().messages().createStreaming(params)) {
      stream.stream().forEach(event -> {
          event.messageStart().ifPresent(
              start -> model.set(start.message().model()));
          event.contentBlockStart()
              .flatMap(start -> start.contentBlock().fallback())
              .ifPresent(fallback -> model.set(fallback.to().model()));
          event.contentBlockDelta()
              .flatMap(delta -> delta.delta().text())
              .ifPresent(text -> IO.print(text.text()));
          event.messageDelta()
              .flatMap(delta -> delta.delta().stopReason())
              .ifPresent(
                  reason -> IO.println("\n" + model.get() + " " + reason));
      });
  }
  ```

  ```php PHP
  $client = new Client();

  $stream = $client->beta->messages->createStream(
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

  $model = null;
  foreach ($stream as $event) {
      switch (true) {
          case $event instanceof \Anthropic\Beta\Messages\BetaRawMessageStartEvent:
              $model = $event->message->model;
              break;
          case $event instanceof \Anthropic\Beta\Messages\BetaRawContentBlockStartEvent:
              if ($event->contentBlock instanceof \Anthropic\Beta\Messages\BetaFallbackBlock) {
                  $model = $event->contentBlock->to->model;
              }
              break;
          case $event instanceof \Anthropic\Beta\Messages\BetaRawContentBlockDeltaEvent:
              if ($event->delta instanceof \Anthropic\Beta\Messages\BetaTextDelta) {
                  echo $event->delta->text;
              }
              break;
          case $event instanceof \Anthropic\Beta\Messages\BetaRawMessageDeltaEvent:
              echo "\n{$model} {$event->delta->stopReason}\n";
              break;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  stream = client.beta.messages.stream_raw(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    fallbacks: :default,
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ],
    betas: [Anthropic::AnthropicBeta::SERVER_SIDE_FALLBACK_2026_07_01]
  )

  model = nil
  stream.each do |event|
    case event
    when Anthropic::Beta::BetaRawMessageStartEvent
      model = event.message.model
    when Anthropic::Beta::BetaRawContentBlockStartEvent
      block = event.content_block
      if block.is_a?(Anthropic::Beta::BetaFallbackBlock)
        model = block.to.model
      end
    when Anthropic::Beta::BetaRawContentBlockDeltaEvent
      delta = event.delta
      print delta.text if delta.is_a?(Anthropic::Beta::BetaTextDelta)
    when Anthropic::Beta::BetaRawMessageDeltaEvent
      puts "\n#{model} #{event.delta.stop_reason}"
    end
  end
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
  let mut stream = client.beta().messages().create_stream(params).await?;

  let mut model = String::new();
  while let Some(event) = stream.try_next().await? {
      if let Some(text) = event.text_delta() {
          print!("{text}");
      }
      match &event {
          BetaMessageStreamEvent::MessageStart(start) => {
              model = start.message.model.to_string();
          }
          BetaMessageStreamEvent::ContentBlockStart(start)
              if let Block::Fallback(fallback) = &start.content_block =>
          {
              model = fallback.to.model.to_string();
          }
          BetaMessageStreamEvent::MessageDelta(delta)
              if let Some(stop_reason) = &delta.delta.stop_reason =>
          {
              println!("\n{model} {stop_reason}");
          }
          _ => {}
      }
  }
  ```
</CodeGroup>

## 结果

在中途发生交接时，当前打开的块会关闭，随后到达的 `fallback` 块不带任何增量（delta）。`FALLBACK_MODEL_ID` 代表接管的模型。

```text Stream wrap
event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: content_block_start
data: {"type":"content_block_start","index":1,"content_block":{"type":"fallback","from":{"model":"claude-opus-5-5"},"to":{"model":"FALLBACK_MODEL_ID"},"trigger":{"type":"refusal","category":"cyber"}}}

event: content_block_stop
data: {"type":"content_block_stop","index":1}

event: content_block_start
data: {"type":"content_block_start","index":2,"content_block":{"type":"text","text":""}}
```

## 您会注意到的情况

* **文本保留在屏幕上：** 回退模型会从已经流式传输的文本处继续，因此无需删除任何内容。
* **第一个事件可能指明任一模型：** 如果拒绝发生在任何输出之前，或使用了[粘性路由](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses#sticky-routing)，`message_start` 会直接指明回退模型。
* **仍可能出现拒绝：** 当停止原因为 `refusal` 时，表示没有模型作答，因此请丢弃该文本。

## 关于服务器端回退的更多内容

<CardGroup cols={2}>
  <Card title="服务器端回退" icon="arrows-clockwise" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback">
    让 API 在另一个模型上重试被拒绝的请求，并返回一个响应。
  </Card>

  <Card title="服务器端回退定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/pricing">
    请求的每次尝试如何计费，以及响应在何处报告这些信息。
  </Card>

  <Card title="服务器端回退故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/troubleshooting">
    针对未发生回退的请求、来自意外模型的响应以及 fallbacks 字段错误的修复方法。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="服务器端回退请求" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/requests">
    fallbacks 字段的规则、每次尝试的设置如何解析，以及它如何与其他功能配合使用。
  </Card>

  <Card title="服务器端回退响应" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses">
    回退后响应包含的内容（无论是否使用流式传输），以及在下一轮中应回传的内容。
  </Card>
</CardGroup>
