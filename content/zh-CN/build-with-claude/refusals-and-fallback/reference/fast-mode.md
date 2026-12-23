---
title: 快速模式下的回退
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fast-mode
description: 回退尝试以何种速度运行，以及每种回退方式应如何设置。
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

## 服务器端回退

如果请求设置了 `speed: "fast"`，并且您在该模型上拥有[快速模式](https://platform.claude.com/docs/zh-CN/build-with-claude/fast-mode#feature-availability)，则该尝试以快速速度运行并计费。否则，或者当其快速模式"rate limit"（速率限制）已达到时，它将以标准速度运行。条目上的 `speed` 会覆盖此行为。

| 条目上的 `speed` | 尝试的运行速度 |
| ----- | ----- |
| 未设置 | 在可用且有余量时使用快速速度。否则，使用标准速度 |
| `null` | 使用 `server-side-fallback-2026-07-01` beta 时为标准速度。使用 `server-side-fallback-2026-06-01` 时，视为未设置 |
| `"standard"` | 标准速度 |
| `"fast"` | 仅快速速度。在没有快速模式的模型上，整个请求返回 400 错误。如果您在该模型上的快速模式限制为 0 或已达到，您将收到先前的拒绝 |

* 使用 `fallbacks: "default"` 时，任何条目都不能设置 `speed`。请指定您的模型来控制它。
* 在快速速度下被拒绝、随后以标准速度运行的尝试，会在该模型的每分钟请求数限制中计为两个请求。

要发送 `null`，请使用 SDK 的写法：

| SDK | `speed` 为 `null` 的条目 |
| ----- | ----- |
| Python | `{"model": model, "speed": None}` |
| TypeScript | `{ model, speed: null }` |
| C# | `new BetaFallbackParam(model) { Speed = null }` |
| Go | `ExtraFields: map[string]any{"speed": nil}` |
| Java | `.speed(Optional.empty())` |
| PHP | `BetaFallbackParam::with(model: $model)->withSpeed(null)` |
| Ruby | `{model: model, speed: nil}` |
| Rust | `Nullable::Null` |

## 客户端回退

在每个条目上将 `speed` 设置为 `null`，而不是 `"standard"`。省略该字段的条目会以 `"fast"` 重试，这在没有快速模式的模型上会返回 400 错误。如果该重试收到的是 429 或 529 错误，中间件会在不带 `speed` 的情况下再发送一次。设置为 `"fast"` 的条目保持仅快速速度。

使用此客户端时，在 Claude Opus 5.5 上被拒绝的快速模式请求会以标准速度转到 Claude Opus 4.8。

<CodeGroup exclude="shell">
  ```python Python
  from anthropic import Anthropic, BetaRefusalFallbackMiddleware

  client = Anthropic(
      middleware=[
          # None 会从重试中移除 speed
          BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8", "speed": None}]),
      ],
  )

  response = client.beta.messages.create(
      model="claude-opus-5-5",
      max_tokens=1024,
      speed="fast",
      messages=[{"role": "user", "content": "How do I prevent buffer overflows in C?"}],
  )
  print("Served by", response.model)
  ```

  ```typescript TypeScript
  import { betaRefusalFallbackMiddleware } from "@anthropic-ai/sdk";

  const client = new Anthropic({
    // null 会从重试请求中移除 speed
    middleware: [betaRefusalFallbackMiddleware([{ model: "claude-opus-4-8", speed: null }])]
  });

  const response = await client.beta.messages.create({
    model: "claude-opus-5-5",
    max_tokens: 1024,
    speed: "fast",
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
              // 值为 null 的 Speed 会从重试中移除 speed
              Fallbacks = [new(Model.ClaudeOpus4_8) { Speed = null }],
          },
      ],
  };

  MessageCreateParams parameters = new()
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 1024,
      Speed = Speed.Fast,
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
  			[]anthropic.BetaFallbackParam{{
  				Model: anthropic.ModelClaudeOpus4_8,
  				// Speed 字段不能为 nil，因此在此处设置，以便从重试中
  				// 移除 speed
  				ExtraFields: map[string]any{"speed": nil},
  			}},
  		)),
  	)

  	params := anthropic.BetaMessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_5,
  		MaxTokens: 1024,
  		Speed:     anthropic.BetaMessageNewParamsSpeedFast,
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(
  				anthropic.NewBetaTextBlock(
  					"How do I prevent buffer overflows in C?",
  				),
  			),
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
  import com.anthropic.models.beta.messages.BetaFallbackParam;
  // ...

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .fromEnv()
          .addInterceptor(BetaRefusalFallbackInterceptor.builder()
              .addFallback(BetaFallbackParam.builder()
                  .model(Model.CLAUDE_OPUS_4_8)
                  // speed 为空时会将其从重试中移除
                  .speed(Optional.empty())
                  .build())
              .build())
          .build();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(1024)
          .speed(MessageCreateParams.Speed.FAST)
          .addUserMessage("How do I prevent buffer overflows in C?")
          .build();

      BetaMessage response = client.beta().messages().create(params);
      IO.println("Served by " + response.model().asString());
  }
  ```

  ```php PHP
  use Anthropic\Lib\Middleware\RefusalFallbackMiddleware;
  // ...

  // 使用数组：BetaFallbackParam::with(speed: null) 会丢弃 null 值
  $fallback = ['model' => Model::CLAUDE_OPUS_4_8, 'speed' => null];
  $client = new Client(
      requestOptions: [
          'middleware' => [new RefusalFallbackMiddleware([$fallback])],
      ],
  );

  $response = $client->beta->messages->create(
      model: Model::CLAUDE_OPUS_5_5,
      maxTokens: 1024,
      speed: 'fast',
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
  # nil 会从重试中移除 speed
  fallback = {model: Anthropic::Model::CLAUDE_OPUS_4_8, speed: nil}
  client = Anthropic::Client.new(
    middleware: [Anthropic::BetaRefusalFallbackMiddleware.new([fallback])]
  )

  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 1024,
    speed: :fast,
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ]
  )
  puts "Served by #{response.model}"
  ```
</CodeGroup>

## 您自己的重试

删除 `speed` 即可以标准速度重试。仅在您于回退模型上拥有快速模式（以及其所需的任何 beta）时才保留它。删除 `speed` 会使抵扣令牌保持有效，而添加它则不会，如[必须匹配的字段](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption#fields-that-must-match)中所述。

## 云平台

以下内容适用于客户端回退以及您自己的重试。

| 平台 | 操作 |
| ----- | ----- |
| Claude Models on Google Cloud (Google managed) | 不要发送 `fast-mode-2026-02-01` beta。带有它的标准速度请求会返回 400 错误，而中间件的重试会再次发送它。在该平台上，快速模式不需要它 |
| Microsoft Foundry | 快速模式有[其自己的模型 ID](https://platform.claude.com/docs/zh-CN/build-with-claude/fast-mode#fast-mode-on-microsoft-foundry)。对于每个回退，请指定另一个模型的部署，且不带 `-fast` |

## 实际运行的速度

读取 `usage.speed`。在流中，该字段保留第一个事件中的值，并且没有字段显示之后接管的回退模型的速度。

## 有关拒绝与回退的更多信息

<CardGroup cols={2}>
  <Card title="拒绝与回退" icon="shield" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback">
    被拒绝的请求是什么样子，以及如何从另一个模型获得回答。
  </Card>

  <Card title="拒绝与回退定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/pricing">
    哪些拒绝会计费，以及在另一个模型上重试会增加什么费用。
  </Card>

  <Card title="拒绝与回退故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/troubleshooting">
    针对空响应、重复拒绝以及没有回退重试的拒绝的修复方法。
  </Card>
</CardGroup>

## 更多参考

<CardGroup cols={2}>
  <Card title="拒绝响应" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/responses">
    拒绝的字段、其到达时机，以及它在批处理、线程、压缩和 Managed Agents 中的呈现方式。
  </Card>

  <Card title="拒绝类别" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories">
    拒绝类别的每个值涵盖什么、哪些模型会返回它，以及如何处理它。
  </Card>

  <Card title="回退模型" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models">
    哪些模型可以接管被拒绝的请求，以及在接管时需要在请求中更改什么。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="在另一个模型上重试被拒绝的请求" icon="arrows-clockwise" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model">
    在您自己的代码中检测拒绝，将请求发送到第二个模型，并在那里继续对话。
  </Card>
</CardGroup>
