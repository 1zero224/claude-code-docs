---
title: 客户端回退
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback
description: 让 SDK 在您列出的模型上重试被拒绝的请求。
featureMetadata:
  status: beta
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
    Claude API: beta
    Amazon Bedrock: beta
    Amazon Bedrock (bedrock-runtime): beta
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

> **客户端回退目前处于 beta 阶段:** 该中间件处理对 SDK beta Messages 方法的调用。

让 Claude Code 将此功能添加到您的项目中

```text
/claude-api 按照 https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback 的描述，为此项目添加客户端回退
```

“Client-side fallback”（客户端回退）会在 SDK 内部，将被拒绝的请求在您列表中的下一个模型上重试。它是一种 [SDK 中间件](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/middleware)，即围绕每个请求运行的代码。您只需在客户端上设置一次，您的用户就能获得回答，而您的应用中无需任何重试代码。

## 何时使用客户端回退

在以下情况下使用客户端回退：

* 您通过 SDK 调用 Claude，而 API 无法为您的模型或平台执行重试
* 您希望用一个设置覆盖客户端发送的每个请求
* 您希望自行选择回退模型，并让每个对话保持在给出回答的模型上

如果您可以使用[服务器端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback)，请优先使用它，因为它只需要一个请求而不是两个。当您通过 HTTP 调用 API 或需要自定义逻辑时，请借助[回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit)自行编写重试逻辑。

客户端回退仅在 Messages API 上可用。使用 Managed Agents 时，请按照[拒绝与回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback#managed-agents)中的描述处理被拒绝的轮次。

## 客户端回退的作用

发生拒绝后，中间件会将您的原始请求发送到下一个模型，直到某个模型给出回答或列表结束。它会为您兑换回退抵扣，因此已缓存的对话不会被作为第二次缓存写入计费。当所有模型都拒绝时，您会收到最后一次拒绝，而不是错误。

与服务器端回退一样，响应会注明给出回答的模型，并由 `fallback` 块标记交接位置。客户端回退参考中的[非流式传输](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback/reference#non-streaming)列出了其中的差异。

## 基本用法

将中间件连同您的回退模型添加到客户端，然后调用 beta Messages 方法。Python、TypeScript、C#、Go、Java、PHP 和 Ruby SDK 均提供此功能。

<CodeGroup exclude="shell">
  ```python Python
  from anthropic import Anthropic, BetaRefusalFallbackMiddleware

  client = Anthropic(
      middleware=[
          BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8"}]),
      ],
  )

  response = client.beta.messages.create(
      model="claude-opus-5-5",
      max_tokens=1024,
      messages=[{"role": "user", "content": "How do I prevent buffer overflows in C?"}],
  )
  print("Served by", response.model)
  ```

  ```typescript TypeScript
  import { betaRefusalFallbackMiddleware } from "@anthropic-ai/sdk";

  const client = new Anthropic({
    middleware: [betaRefusalFallbackMiddleware([{ model: "claude-opus-4-8" }])]
  });

  const response = await client.beta.messages.create({
    model: "claude-opus-5-5",
    max_tokens: 1024,
    messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }]
  });
  console.log("Served by", response.model);
  ```

  ```csharp C#
  using Anthropic.Helpers;
  // ...

  AnthropicClient client = new()
  {
      Handlers =
      [
          new BetaRefusalFallbackHandler
          {
              Fallbacks = [new(Model.ClaudeOpus4_8)],
          },
      ],
  };

  MessageCreateParams parameters = new()
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 1024,
      Messages =
      [
          new BetaUserMessageParam
          {
              Content = "How do I prevent buffer overflows in C?",
          },
      ],
  };

  var response = await client.Beta.Messages.Create(parameters);
  Console.WriteLine($"Served by {response.Model.Raw()}");
  ```

  ```go Go
  import (
  	// ...
  	"github.com/anthropics/anthropic-sdk-go/v2/lib/betafallback"
  	// ...
  )
  // ...
  	client := anthropic.NewClient(
  		option.WithMiddleware(betafallback.BetaRefusalFallbackMiddleware(
  			[]anthropic.BetaFallbackParam{{Model: anthropic.ModelClaudeOpus4_8}},
  		)),
  	)

  	params := anthropic.BetaMessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_5,
  		MaxTokens: 1024,
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(
  				"How do I prevent buffer overflows in C?",
  			)),
  		},
  	}

  	response, err := client.Beta.Messages.New(context.Background(), params)
  	if err != nil {
  		log.Fatal(err)
  	}
  	fmt.Println("Served by", response.Model)
  ```

  ```java Java
  import com.anthropic.helpers.BetaRefusalFallbackInterceptor;
  // ...
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .fromEnv()
          .addInterceptor(BetaRefusalFallbackInterceptor.builder()
              .addFallback(Model.CLAUDE_OPUS_4_8)
              .build())
          .build();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(1024)
          .addUserMessage("How do I prevent buffer overflows in C?")
          .build();

      BetaMessage response = client.beta().messages().create(params);
      IO.println("Served by " + response.model().asString());
  ```

  ```php PHP
  use Anthropic\Lib\Middleware\RefusalFallbackMiddleware;
  // ...

  $fallback = ['model' => Model::CLAUDE_OPUS_4_8];
  $client = new Client(
      requestOptions: [
          'middleware' => [new RefusalFallbackMiddleware([$fallback])],
      ],
  );

  $response = $client->beta->messages->create(
      model: Model::CLAUDE_OPUS_5_5,
      maxTokens: 1024,
      messages: [
          [
              'role' => 'user',
              'content' => 'How do I prevent buffer overflows in C?',
          ],
      ],
  );
  echo "Served by {$response->model}\n";
  ```

  ```ruby Ruby
  fallback = {model: Anthropic::Model::CLAUDE_OPUS_4_8}
  client = Anthropic::Client.new(
    middleware: [Anthropic::BetaRefusalFallbackMiddleware.new([fallback])]
  )

  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 1024,
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ]
  )
  puts "Served by #{response.model}"
  ```
</CodeGroup>

## 让对话保持在回退模型上

为每个对话创建一个状态对象，并在每个请求中传入它。它会记录接管的模型，以便后续轮次跳过曾拒绝的模型。

<CodeGroup exclude="shell">
  ```python Python
  from anthropic import Anthropic, BetaFallbackState, BetaRefusalFallbackMiddleware

  client = Anthropic(
      middleware=[BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8"}])],
  )
  state = BetaFallbackState()

  with state:
      response = client.beta.messages.create(
          model="claude-opus-5-5",
          max_tokens=1024,
          messages=[
              {
                  "role": "user",
                  "content": "How do I prevent buffer overflows in C?",
              }
          ],
      )
  print("Served by", response.model)
  ```

  ```typescript TypeScript
  import { BetaFallbackState, betaRefusalFallbackMiddleware } from "@anthropic-ai/sdk";

  const client = new Anthropic({
    middleware: [betaRefusalFallbackMiddleware([{ model: "claude-opus-4-8" }])]
  });
  const fallbackState = new BetaFallbackState();

  const response = await client.beta.messages.create(
    {
      model: "claude-opus-5-5",
      max_tokens: 1024,
      messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }]
    },
    { fallbackState }
  );
  console.log("Served by", response.model);
  ```

  ```csharp C#
  using Anthropic.Helpers;
  // ...

  AnthropicClient client = new()
  {
      Handlers =
      [
          new BetaRefusalFallbackHandler
          {
              Fallbacks = [new(Model.ClaudeOpus4_8)],
          },
      ],
  };
  var fallbackState = BetaFallbackState.Create();

  MessageCreateParams parameters = new()
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 1024,
      Messages =
      [
          new BetaUserMessageParam
          {
              Content = "How do I prevent buffer overflows in C?",
          },
      ],
  };

  using (fallbackState.Use())
  {
      var response = await client.Beta.Messages.Create(parameters);
      Console.WriteLine($"Served by {response.Model.Raw()}");
  }
  ```

  ```go Go
  import (
  	// ...
  	"github.com/anthropics/anthropic-sdk-go/v2/lib/betafallback"
  	// ...
  )
  // ...
  	client := anthropic.NewClient(
  		option.WithMiddleware(betafallback.BetaRefusalFallbackMiddleware(
  			[]anthropic.BetaFallbackParam{{Model: anthropic.ModelClaudeOpus4_8}},
  		)),
  	)
  	conversation := betafallback.WithBetaFallbackState(
  		&betafallback.BetaFallbackState{},
  	)

  	params := anthropic.BetaMessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_5,
  		MaxTokens: 1024,
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(
  				"How do I prevent buffer overflows in C?",
  			)),
  		},
  	}

  	response, err := client.Beta.Messages.New(
  		context.Background(), params, conversation)
  	if err != nil {
  		log.Fatal(err)
  	}
  	fmt.Println("Served by", response.Model)
  ```

  ```java Java
  import com.anthropic.helpers.BetaFallbackState;
  import com.anthropic.helpers.BetaRefusalFallbackInterceptor;
  // ...
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .fromEnv()
          .addInterceptor(BetaRefusalFallbackInterceptor.builder()
              .addFallback(Model.CLAUDE_OPUS_4_8)
              .build())
          .build();
      RequestOptions conversation = RequestOptions.builder()
          .fallbackState(BetaFallbackState.create())
          .build();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(1024)
          .addUserMessage("How do I prevent buffer overflows in C?")
          .build();

      BetaMessage response = client.beta().messages().create(params, conversation);
      IO.println("Served by " + response.model().asString());
  ```

  ```php PHP
  use Anthropic\Lib\Middleware\BetaFallbackState;
  use Anthropic\Lib\Middleware\RefusalFallbackMiddleware;
  // ...

  $fallback = ['model' => Model::CLAUDE_OPUS_4_8];
  $client = new Client(
      requestOptions: [
          'middleware' => [new RefusalFallbackMiddleware([$fallback])],
      ],
  );
  $state = new BetaFallbackState();

  $response = $client->beta->messages->create(
      model: Model::CLAUDE_OPUS_5_5,
      maxTokens: 1024,
      messages: [
          [
              'role' => 'user',
              'content' => 'How do I prevent buffer overflows in C?',
          ],
      ],
      requestOptions: ['fallbackState' => $state],
  );
  echo "Served by {$response->model}\n";
  ```

  ```ruby Ruby
  fallback = {model: Anthropic::Model::CLAUDE_OPUS_4_8}
  client = Anthropic::Client.new(
    middleware: [Anthropic::BetaRefusalFallbackMiddleware.new([fallback])]
  )
  state = Anthropic::BetaFallbackState.new

  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 1024,
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ],
    request_options: {fallback_state: state}
  )
  puts "Served by #{response.model}"
  ```
</CodeGroup>

## 通过回退进行流式传输

照常进行 “streaming”（流式传输），并从最终消息中读取模型。中间件会将回退模型的事件添加到已打开的流中。某些拒绝在流中不会被重试，因此仍需检查停止原因。<sup>[1](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback#user-content-fn-haiku)</sup> [客户端回退参考](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback/reference#streaming)列出了这些情况。

<CodeGroup exclude="shell">
  ```python Python
  from anthropic import Anthropic, BetaFallbackState, BetaRefusalFallbackMiddleware

  client = Anthropic(
      middleware=[BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8"}])],
  )
  state = BetaFallbackState()

  with (
      state,
      client.beta.messages.stream(
          model="claude-opus-5-5",
          max_tokens=1024,
          messages=[
              {
                  "role": "user",
                  "content": "How do I prevent buffer overflows in C?",
              }
          ],
      ) as stream,
  ):
      for text in stream.text_stream:
          print(text, end="", flush=True)
      response = stream.get_final_message()
  print("\nServed by", response.model)
  ```

  ```typescript TypeScript
  import { BetaFallbackState, betaRefusalFallbackMiddleware } from "@anthropic-ai/sdk";

  const client = new Anthropic({
    middleware: [betaRefusalFallbackMiddleware([{ model: "claude-opus-4-8" }])]
  });
  const fallbackState = new BetaFallbackState();

  const stream = client.beta.messages
    .stream(
      {
        model: "claude-opus-5-5",
        max_tokens: 1024,
        messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }]
      },
      { fallbackState }
    )
    .on("text", (text) => process.stdout.write(text));
  const response = await stream.finalMessage();
  console.log("\nServed by", response.model);
  ```

  ```csharp C#
  using Anthropic.Helpers;
  // ...

  AnthropicClient client = new()
  {
      Handlers =
      [
          new BetaRefusalFallbackHandler
          {
              Fallbacks = [new(Model.ClaudeOpus4_8)],
          },
      ],
  };
  var fallbackState = BetaFallbackState.Create();

  MessageCreateParams parameters = new()
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 1024,
      Messages =
      [
          new BetaUserMessageParam
          {
              Content = "How do I prevent buffer overflows in C?",
          },
      ],
  };

  BetaMessageContentAggregator aggregator = new();
  using (fallbackState.Use())
  {
      var events = client.Beta.Messages.CreateStreaming(parameters);
      await foreach (var streamEvent in events.CollectAsync(aggregator))
      {
          if (
              streamEvent.TryPickContentBlockDelta(out var delta)
              && delta.Delta.TryPickText(out var text)
          )
              Console.Write(text.Text);
      }
  }
  var response = aggregator.Message();
  Console.WriteLine($"\nServed by {response.Model.Raw()}");
  ```

  ```go Go
  import (
  	// ...
  	"github.com/anthropics/anthropic-sdk-go/v2/lib/betafallback"
  	// ...
  )
  // ...
  	client := anthropic.NewClient(
  		option.WithMiddleware(betafallback.BetaRefusalFallbackMiddleware(
  			[]anthropic.BetaFallbackParam{{Model: anthropic.ModelClaudeOpus4_8}},
  		)),
  	)
  	conversation := betafallback.WithBetaFallbackState(
  		&betafallback.BetaFallbackState{},
  	)

  	params := anthropic.BetaMessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_5,
  		MaxTokens: 1024,
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(
  				"How do I prevent buffer overflows in C?",
  			)),
  		},
  	}

  	stream := client.Beta.Messages.NewStreaming(
  		context.Background(), params, conversation)
  	defer stream.Close()
  	var response anthropic.BetaMessage
  	for stream.Next() {
  		event := stream.Current()
  		if err := response.Accumulate(event); err != nil {
  			log.Fatal(err)
  		}
  		delta, ok := event.AsAny().(anthropic.BetaRawContentBlockDeltaEvent)
  		if ok {
  			fmt.Print(delta.Delta.Text)
  		}
  	}
  	if err := stream.Err(); err != nil {
  		log.Fatal(err)
  	}
  	fmt.Println("\nServed by", response.Model)
  ```

  ```java Java
  import com.anthropic.helpers.BetaFallbackState;
  // ...
  import com.anthropic.helpers.BetaRefusalFallbackInterceptor;
  // ...
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .fromEnv()
          .addInterceptor(BetaRefusalFallbackInterceptor.builder()
              .addFallback(Model.CLAUDE_OPUS_4_8)
              .build())
          .build();
      RequestOptions conversation = RequestOptions.builder()
          .fallbackState(BetaFallbackState.create())
          .build();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(1024)
          .addUserMessage("How do I prevent buffer overflows in C?")
          .build();

      BetaMessageAccumulator accumulator = BetaMessageAccumulator.create();
      try (StreamResponse<BetaRawMessageStreamEvent> stream =
              client.beta().messages().createStreaming(params, conversation)) {
          stream.stream()
              .peek(accumulator::accumulate)
              .forEach(event -> event.contentBlockDelta()
                  .flatMap(delta -> delta.delta().text())
                  .ifPresent(text -> IO.print(text.text())));
      }
      BetaMessage response = accumulator.message();
      IO.println("\nServed by " + response.model().asString());
  ```

  ```php PHP
  use Anthropic\Lib\Middleware\BetaFallbackState;
  use Anthropic\Lib\Middleware\RefusalFallbackMiddleware;
  // ...

  $fallback = ['model' => Model::CLAUDE_OPUS_4_8];
  $client = new Client(
      requestOptions: [
          'middleware' => [new RefusalFallbackMiddleware([$fallback])],
      ],
  );
  $state = new BetaFallbackState();

  $stream = $client->beta->messages->createStream(
      model: Model::CLAUDE_OPUS_5_5,
      maxTokens: 1024,
      messages: [
          [
              'role' => 'user',
              'content' => 'How do I prevent buffer overflows in C?',
          ],
      ],
      requestOptions: ['fallbackState' => $state],
  );
  $accumulator = MessageAccumulator::forBetaMessages();
  foreach ($stream as $event) {
      $accumulator->accumulate($event);
      if ($event instanceof \Anthropic\Beta\Messages\BetaRawContentBlockDeltaEvent
          && $event->delta instanceof \Anthropic\Beta\Messages\BetaTextDelta) {
          echo $event->delta->text;
      }
  }
  $response = $accumulator->message();
  echo "\nServed by {$response->model}\n";
  ```

  ```ruby Ruby
  fallback = {model: Anthropic::Model::CLAUDE_OPUS_4_8}
  client = Anthropic::Client.new(
    middleware: [Anthropic::BetaRefusalFallbackMiddleware.new([fallback])]
  )
  state = Anthropic::BetaFallbackState.new

  stream = client.beta.messages.stream(
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 1024,
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ],
    request_options: {fallback_state: state}
  )
  stream.text.each { |text| print text }
  response = stream.accumulated_message
  puts "\nServed by #{response.model}"
  ```
</CodeGroup>

## 注意事项

* **成本：** 每次重试都是一个单独的请求，按回退模型的价格计费。[拒绝与回退定价](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/pricing)说明了拒绝本身何时也会被计费。
* **所有类别都会被重试：** 中间件不会检查类别，因此它也会重试 `reasoning_extraction` 拒绝。请按照[推理提取](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction)中的描述修改这些提示。
* **快速模式：** 重试会保留 `speed: "fast"`，在不支持该模式的模型上可能会失败。[快速模式下的回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fast-mode#client-side-fallback)展示了如何移除它。
* **冲突：** 设置了 `fallbacks` 的请求会引发错误，因此请从不带中间件的客户端发送此类请求。
* **消息线程：** 对于延续某个线程的请求，重试会失败，而[工具运行器](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/tool-runner)默认就会这样做。客户端回退参考中的[消息线程](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback/reference#message-threads)提供了解决方法。
* **Resumable Messages：** 中间件不能与已开启的 `resumption` 结合使用，也不能与 [SDK 辅助工具](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases#sdk-helpers)中描述的自动恢复结合使用。

## 关于客户端回退的更多内容

<CardGroup cols={2}>
  <Card title="客户端回退故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback/troubleshooting">
    针对中间件未重试的拒绝以及重试时出现的错误的修复方法。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="客户端回退参考" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback/reference">
    中间件在各个 SDK 中的名称和选项、其重试规则，以及它在不同语言间的差异。
  </Card>
</CardGroup>

## 了解更多

<CardGroup cols={2}>
  <Card title="Claude Fable 5 的分类器回退与计费" icon="book" href="https://platform.claude.com/cookbook/fable-5-fallback-billing-guide">
    检测被拒绝的请求并回退到另一个模型，可在服务器端或 SDK 中实现。
  </Card>
</CardGroup>

## 相关主题

<CardGroup cols={2}>
  <Card title="SDK 中间件" icon="settings" href="https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/middleware">
    在 SDK 发送每个请求之前以及响应到达之后运行您自己的代码。
  </Card>
</CardGroup>

## Footnotes

1. 在 Claude Haiku 5.5 上，拒绝不带有抵扣令牌，因此 TypeScript、C#、Java 和 Ruby SDK 永远不会在流中重试它们。其他 SDK 仅在产生任何输出之前重试，如[客户端回退参考](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback/reference#streaming)所示。 [↩](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback#user-content-fnref-haiku)

## 可用性

客户端回退在部分模型上处于 beta 阶段。

### API 支持

* **[Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)**：不可用。

#### Claude API、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)、[Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)、[Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview)、[Claude Mythos 5.2](https://platform.claude.com/docs/zh-CN/models/mythos-5-2/overview)、[Claude Fable 5.1](https://platform.claude.com/docs/zh-CN/models/fable-5-1/overview)、[Claude Mythos 5.1](https://platform.claude.com/docs/zh-CN/models/mythos-5-1/overview)、[Claude Fable 5](https://platform.claude.com/docs/zh-CN/models/fable-5/overview)、[Claude Mythos 5](https://platform.claude.com/docs/zh-CN/models/mythos-5/overview)、[Claude Opus 5.6](https://platform.claude.com/docs/zh-CN/models/opus-5-6/overview)、[Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview)、[Claude Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview)、[Claude Sonnet 5.6](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/overview)、[Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview)、[Claude Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview) |

#### [Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Mythos 5、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.5、Claude Haiku 5.5 |

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | Claude Fable 5.2、Claude Mythos 5.2、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Haiku 5.5 |

#### [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Haiku 5.5 |

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Haiku 5.5 |
