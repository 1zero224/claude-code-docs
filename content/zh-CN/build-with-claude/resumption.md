---
title: Resumable Messages
url: https://platform.claude.com/docs/zh-CN/build-with-claude/resumption
description: 使用恢复令牌，从停止的位置继续较长的响应。
featureMetadata:
  status: beta
  betaHeader: resumption-2026-10-08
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
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-opus-4-8
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock:
      availability: beta
      note: 在 AWS GovCloud 中不可用。
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: 仅可通过 InvokeModel 使用（不支持 Converse）。在 AWS GovCloud 中不可用。
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

假设您让 Claude 撰写一份 30,000 字的指南，而响应在句子中间达到了长度限制。您需要的是这份指南的其余部分，而不是一份新指南。

Resumable Messages 让一个助手轮次可以跨越多个请求。较长的响应可以暂停，并在之后的请求中完成，因此 Claude 会继续其工作，而不是重新开始。

Resumable Messages 目前处于 beta 阶段。这是一项 beta 功能，根据您与 Anthropic 之间的协议（例如[商业服务条款](https://www.anthropic.com/legal/commercial-terms)）以及[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)中的 Beta Services 部分提供。

## 何时使用 Resumable Messages

在以下情况下使用 Resumable Messages：

* 一个轮次需要的输出超过单个请求所允许的上限
* 一个轮次需要的时间超过单个请求所允许的上限
* 较长的响应在句子中间或工具调用中间停止

Resumable Messages 面向较长的响应，较短的响应可能不会获得"resumption token"（恢复令牌）。在这种情况下，请按照 Resumable Messages 故障排除中的[响应没有令牌](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting#the-response-has-no-token)操作。

## Resumable Messages 的工作原理

当响应在 `max_tokens` 处停止、在[服务器超时](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#server-timeout)时停止，或以 `pause_turn` 停止时，API 可以暂停该轮次并返回恢复令牌。客户端可以将完整的块连同令牌一起发回，Claude 会从停止的位置继续。

![一个轮次暂停并返回恢复令牌，第二个请求从停止的位置继续该轮次。](https://platform.claude.com/docs/zh-CN/images/resumable-messages-flow.svg)

您的应用程序与 Claude API 之间的交互顺序如下。1. 您的应用程序发送启用 Resumable Messages 的请求：包含 anthropic-beta 标头 resumption-2026-10-08、一条 user 消息，以及类型为 enabled 的 resumption。2. API 暂停该轮次并返回恢复令牌。在此示例中，content 包含一个完整的 thinking 块，incomplete\_content 包含一个您无需发回的 incomplete\_text 项。stop\_reason 为 max\_tokens。字段 stop\_details.resumption 的类型为 available，并包含代表不完整的块的令牌。3. 您的应用程序发送相同的请求，将完整的块放入一条 assistant 消息中，并将令牌放入 resumption 中。4. Claude 从停止的位置继续，text 块完整到达，包含暂停前的输出和新输出。stop\_reason 为 end\_turn 表示轮次已结束。如果轮次再次暂停，您的应用程序会添加新块并发送新令牌，重复步骤 3 和 4。结果是来自两个请求的一个 assistant 轮次：来自响应 1 的 thinking 块和来自响应 2 的 text 块。

恢复时，API 会重放不完整的块，因此您无需将它们发回。“resuming request”（恢复请求）也可能暂停：当输出相对于 `max_tokens` 或服务器超时较大时，一个轮次可能需要多个恢复请求。

## 自动恢复

SDK 可以为您执行恢复。创建客户端时传入 `BetaAutoResumeMiddleware` (typescript: `betaAutoResumeMiddleware()`; csharp: `BetaAutoResumeHandler`; go: `betaresumption.WithResumes()`; java: `BetaAutoResumeInterceptor`; rust: `beta_max_resumes()`)，并限制每个轮次的恢复请求数量。对于通过 `client.beta.messages` (csharp, go: `client.Beta.Messages`; java, rust: `client.beta().messages()`; php: `$client->beta->messages`) 发出的请求，SDK 会启用 Resumable Messages、发送 beta 标头，并将所有请求的输出作为一个响应返回。其流不会重复暂停之前的输出。API 会对其中每个请求计费。[恢复轮次](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption#resume-a-turn)中需要检查的要点同样适用，[SDK 辅助工具](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases#sdk-helpers)列出了相关规则。

<CodeGroup exclude="shell:cURL, shell:CLI">
  ```python Python
  from anthropic import Anthropic, BetaAutoResumeMiddleware

  client = Anthropic(middleware=[BetaAutoResumeMiddleware(max_resumes=3)])

  with client.beta.messages.stream(
      model="claude-opus-5-6",
      max_tokens=32768,
      messages=[{"role": "user", "content": "Write a 30,000-word guide to SQL indexes."}],
  ) as stream:
      response = stream.get_final_message()

  print(response.stop_details)
  ```

  ```typescript TypeScript
  import { betaAutoResumeMiddleware } from "@anthropic-ai/sdk";

  const client = new Anthropic({
    middleware: [betaAutoResumeMiddleware({ maxResumes: 3 })]
  });

  const stream = client.beta.messages.stream({
    model: "claude-opus-5-6",
    max_tokens: 32768,
    messages: [{ role: "user", content: "Write a 30,000-word guide to SQL indexes." }]
  });

  const response = await stream.finalMessage();
  console.log(response.stop_details);
  ```

  ```csharp C#
  using Anthropic.Helpers;
  using Anthropic.Models.Beta.Messages;
  using Model = Anthropic.Models.Messages.Model;

  AnthropicClient client = new() { Handlers = [new BetaAutoResumeHandler(maxResumes: 3)] };

  var stream = client.Beta.Messages.CreateStreaming(
      new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 32768,
          Messages =
          [
              new BetaUserMessageParam { Content = "Write a 30,000-word guide to SQL indexes." },
          ],
      }
  );

  var response = await stream.Aggregate();
  Console.WriteLine(response.StopDetails);
  ```

  ```go Go
  import (
  	// ...
  	"github.com/anthropics/anthropic-sdk-go/v2/lib/betaresumption"
  )

  func main() {
  	client := anthropic.NewClient(betaresumption.WithResumes(3))
  	ctx := context.Background()

  	stream := client.Beta.Messages.NewStreaming(ctx, anthropic.BetaMessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 32768,
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Write a 30,000-word guide to SQL indexes.")),
  		},
  	})

  	response := anthropic.BetaMessage{}
  	for stream.Next() {
  		if err := response.Accumulate(stream.Current()); err != nil {
  			log.Fatal(err)
  		}
  	}
  	if err := stream.Err(); err != nil {
  		log.Fatal(err)
  	}

  	fmt.Println(response.StopDetails.RawJSON())
  }
  ```

  ```java Java
  import com.anthropic.helpers.BetaAutoResumeInterceptor;
  import com.anthropic.helpers.BetaMessageAccumulator;
  import com.anthropic.models.beta.messages.MessageCreateParams;

  void main() {
      var client = AnthropicOkHttpClient.builder()
          .fromEnv()
          .addInterceptor(BetaAutoResumeInterceptor.builder().maxResumes(3).build())
          .build();

      var request = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(32768)
          .addUserMessage("Write a 30,000-word guide to SQL indexes.")
          .build();

      var accumulator = BetaMessageAccumulator.create();
      try (var stream = client.beta().messages().createStreaming(request)) {
          stream.stream().forEach(accumulator::accumulate);
      }

      accumulator.message().stopDetails().ifPresent(IO::println);
  }
  ```

  ```php PHP
  use Anthropic\Lib\Middleware\BetaAutoResumeMiddleware;
  use Anthropic\Lib\Streaming\MessageAccumulator;

  $client = new Client(
      requestOptions: ['middleware' => [new BetaAutoResumeMiddleware(maxResumes: 3)]],
  );

  $stream = $client->beta->messages->createStream(
      maxTokens: 32768,
      messages: [['role' => 'user', 'content' => 'Write a 30,000-word guide to SQL indexes.']],
      model: Model::CLAUDE_OPUS_5_6,
  );

  $accumulator = MessageAccumulator::forBetaMessages();
  foreach ($stream as $event) {
      $accumulator->accumulate($event);
  }

  echo json_encode($accumulator->message()->stopDetails), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new(
    middleware: [Anthropic::BetaAutoResumeMiddleware.new(max_resumes: 3)]
  )

  response = client.beta.messages.stream(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 32768,
    messages: [{ role: "user", content: "Write a 30,000-word guide to SQL indexes." }]
  ).accumulated_message

  puts response.stop_details
  ```

  ```rust Rust
  use anthropic::types::beta::messages::{BetaMessageParam, MessageCreateParams};
  use anthropic::types::messages::Model;

  let client = anthropic::ClientBuilder::from_env()
      .beta_max_resumes(3)
      .build()?;

  let question = BetaMessageParam::user("Write a 30,000-word guide to SQL indexes.");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(32_768)
      .add_message(question)
      .build();

  let call = client.beta().messages().create_stream(params);
  let response = call.accumulate().await?.final_message().await?;
  println!("{:?}", response.stop_details);
  ```
</CodeGroup>

如果轮次达到您的限制或没有获得令牌，响应可能未完成。请按照[处理最后一个响应](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption#handle-the-last-response)中的说明检查它。

## 恢复轮次

在不使用自动恢复的情况下，请发送启用 Resumable Messages 的请求，然后发回每个暂停的响应的令牌，直到轮次结束。请先检查以下几点，即使 SDK 会为您恢复：

* **凭据：** 在 Claude API 上，请按照[交互式登录](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#interactive-login)中的说明使用 CLI 登录。本页中的请求[从该登录获取其访问令牌](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/scripting#authenticate-curl-requests-with-cli-credentials)。[身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/authentication)列出了其他凭据。
* **云平台：** 在云平台上，请使用该平台的凭据，并先阅读[云平台](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#cloud-platforms)。其中的一些规则可以防止令牌丢失或成本增加。
* **SDK：** SDK 可以[自动恢复](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption#resume-automatically)。如果您使用 SDK，请先阅读[SDK 辅助工具](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases#sdk-helpers)。某些辅助工具不适用于 Resumable Messages。
* **客户端超时：** 如果您的客户端限制整个请求的时间，请将该超时设置为[服务器超时](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#server-timeout)或更高，以便它等待响应。

### 发送第一个请求

发送 `resumption-2026-10-08` [beta 标头](https://platform.claude.com/docs/zh-CN/api/beta-headers)和 `"resumption": {"type": "enabled"}`，不带令牌。像处理其他[长请求](https://platform.claude.com/docs/zh-CN/api/errors#long-requests)一样，对每个请求使用"streaming"（流式传输）。根据每个响应的[流事件](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-responses#stream-events)构建该响应；如果某个块以 `incomplete: true` 结束，则不要将其放入 `content`。使用 SDK 时，请改为读取[最终消息](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming#get-the-final-message-without-handling-events)。它与非流式传输的响应具有相同的字段。

<CodeGroup>
  ```bash cURL
  # API 返回流事件。令牌位于 message_delta 事件中。
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: resumption-2026-10-08" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 32768,
      "stream": true,
      "messages": [
        {"role": "user", "content": "Write a 30,000-word guide to SQL indexes."}
      ],
      "resumption": {"type": "enabled"}
    }'
  ```

  ```bash CLI
  # CLI 会打印流事件。令牌位于 message_delta 事件中。
  ant beta:messages create \
    --beta resumption-2026-10-08 \
    --stream \
    --model claude-opus-5-6 \
    --max-tokens 32768 \
    --message '{role: user, content: "Write a 30,000-word guide to SQL indexes."}' \
    --resumption '{type: enabled}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  with client.beta.messages.stream(
      model="claude-opus-5-6",
      max_tokens=32768,
      messages=[{"role": "user", "content": "Write a 30,000-word guide to SQL indexes."}],
      resumption={"type": "enabled"},
      betas=["resumption-2026-10-08"],
  ) as stream:
      response = stream.get_final_message()

  print(response.stop_details)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const stream = client.beta.messages.stream({
    model: "claude-opus-5-6",
    max_tokens: 32768,
    messages: [{ role: "user", content: "Write a 30,000-word guide to SQL indexes." }],
    resumption: { type: "enabled" },
    betas: ["resumption-2026-10-08"]
  });

  const response = await stream.finalMessage();
  console.log(response.stop_details);
  ```

  ```csharp C#
  using Anthropic.Models.Beta;
  using Anthropic.Models.Beta.Messages;
  using Model = Anthropic.Models.Messages.Model;

  AnthropicClient client = new();

  var stream = client.Beta.Messages.CreateStreaming(
      new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 32768,
          Messages =
          [
              new BetaUserMessageParam { Content = "Write a 30,000-word guide to SQL indexes." },
          ],
          Resumption = new BetaResumptionEnabled(),
          Betas = [AnthropicBeta.Resumption2026_10_08],
      }
  );

  var response = await stream.Aggregate();
  Console.WriteLine(response.StopDetails);
  ```

  ```go Go
  client := anthropic.NewClient()
  ctx := context.Background()

  stream := client.Beta.Messages.NewStreaming(ctx, anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 32768,
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Write a 30,000-word guide to SQL indexes.")),
  	},
  	Resumption: anthropic.BetaResumptionParamUnion{
  		OfEnabled: &anthropic.BetaResumptionEnabledParam{},
  	},
  	Betas: []anthropic.AnthropicBeta{anthropic.AnthropicBetaResumption2026_10_08},
  })

  response := anthropic.BetaMessage{}
  for stream.Next() {
  	if err := response.Accumulate(stream.Current()); err != nil {
  		log.Fatal(err)
  	}
  }
  if err := stream.Err(); err != nil {
  	log.Fatal(err)
  }

  fmt.Println(response.StopDetails.RawJSON())
  ```

  ```java Java
  import com.anthropic.helpers.BetaMessageAccumulator;
  import com.anthropic.models.beta.AnthropicBeta;
  import com.anthropic.models.beta.messages.BetaResumptionEnabled;
  import com.anthropic.models.beta.messages.MessageCreateParams;

  void main() {
      var client = AnthropicOkHttpClient.fromEnv();

      var request = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(32768)
          .addUserMessage("Write a 30,000-word guide to SQL indexes.")
          .resumption(BetaResumptionEnabled.builder().build())
          .addBeta(AnthropicBeta.RESUMPTION_2026_10_08)
          .build();

      var accumulator = BetaMessageAccumulator.create();
      try (var stream = client.beta().messages().createStreaming(request)) {
          stream.stream().forEach(accumulator::accumulate);
      }

      accumulator.message().stopDetails().ifPresent(IO::println);
  }
  ```

  ```php PHP
  use Anthropic\Beta\AnthropicBeta;
  use Anthropic\Beta\Messages\BetaResumptionEnabled;
  use Anthropic\Lib\Streaming\MessageAccumulator;

  $client = new Client();

  $stream = $client->beta->messages->createStream(
      maxTokens: 32768,
      messages: [['role' => 'user', 'content' => 'Write a 30,000-word guide to SQL indexes.']],
      model: Model::CLAUDE_OPUS_5_6,
      resumption: BetaResumptionEnabled::with(),
      betas: [AnthropicBeta::RESUMPTION_2026_10_08],
  );

  $accumulator = MessageAccumulator::forBetaMessages();
  foreach ($stream as $event) {
      $accumulator->accumulate($event);
  }

  echo json_encode($accumulator->message()->stopDetails), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.beta.messages.stream(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 32768,
    messages: [{ role: "user", content: "Write a 30,000-word guide to SQL indexes." }],
    resumption: { type: :enabled },
    betas: [Anthropic::AnthropicBeta::RESUMPTION_2026_10_08]
  ).accumulated_message

  puts response.stop_details
  ```

  ```rust Rust
  use anthropic::types::beta::AnthropicBeta;
  use anthropic::types::beta::messages::{
      BetaMessageParam, BetaResumptionParam, MessageCreateParams,
  };
  use anthropic::types::messages::Model;

  let client = anthropic::Client::from_env()?;

  let question = BetaMessageParam::user("Write a 30,000-word guide to SQL indexes.");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(32_768)
      .add_message(question)
      .resumption(BetaResumptionParam::enabled())
      .add_beta(AnthropicBeta::Resumption2026_10_08)
      .build();

  let call = client.beta().messages().create_stream(params);
  let response = call.accumulate().await?.final_message().await?;
  println!("{:?}", response.stop_details);
  ```
</CodeGroup>

在此示例中，响应完成了一个 [`thinking` 块](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)，然后在一个 `text` 块内达到 `max_tokens`。在不使用流式传输时，该响应如下所示：

```json Paused response
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "content": [{ "type": "thinking", "thinking": "", "signature": "EqQBCgIYAhIM..." }],
  "incomplete_content": [{ "type": "incomplete_text", "text": "An ind", "citations": null }],
  "stop_reason": "max_tokens",
  "stop_details": {
    "type": "max_tokens",
    "resumption": { "type": "available", "token": "Er0BCkYIBxgC..." }
  }
}
```

`content` 包含完整的块，`stop_details.resumption` 包含令牌。`incomplete_content` 仅供参考，因此不要在 `messages` 中发回其中的项。[响应字段](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-responses#response-fields)描述了每个字段。

### 发回令牌

API 会对其处理的每个请求计费（包括重试），因此请[为轮次设置预算](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-pricing#controlling-spend)。当 `stop_details.resumption` 的类型为 `available` 时，重复以下步骤：

1. 将响应的 `content` 添加到 `messages` 末尾的一条 `assistant` 消息中。对该轮次的每个响应使用同一条消息。如果暂停的轮次中没有任何块是完整的，请保持 `messages` 不变。发回完整的 `tool_use` 块时不要附带 `tool_result`，如[客户端工具](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases#client-tools)所述。
2. 将 `resumption.token` 设置为该响应的令牌。如果某个响应返回了 `container`，也要[发送容器 ID](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases#server-tools)。
3. 再次发送请求。仅更改[可以更改的字段](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#fields-that-can-change)。

如果请求失败，请参阅 [Resumable Messages 故障排除](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting)。重试可能会再次运行服务器工具。

此示例将轮次恢复一次。要再次恢复，请将新块添加到同一条 `assistant` 消息中，并使用新令牌。在示例中显示块和令牌的位置，请使用您暂停的响应中的块和令牌：

<CodeGroup>
  ```bash cURL
  # API 返回流事件。令牌位于 message_delta 事件中。
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: resumption-2026-10-08" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 32768,
      "stream": true,
      "messages": [
        {"role": "user", "content": "Write a 30,000-word guide to SQL indexes."},
        {
          "role": "assistant",
          "content": [
            {"type": "thinking", "thinking": "", "signature": "EqQBCgIYAhIM..."}
          ]
        }
      ],
      "resumption": {"type": "enabled", "token": "Er0BCkYIBxgC..."}
    }'
  ```

  ```bash CLI
  # CLI 会打印流事件。令牌位于 message_delta 事件中。
  ant beta:messages create --beta resumption-2026-10-08 --stream <<'YAML'
  model: claude-opus-5-6
  max_tokens: 32768
  messages:
    - role: user
      content: Write a 30,000-word guide to SQL indexes.
    - role: assistant
      content:
        - type: thinking
          thinking: ""
          signature: EqQBCgIYAhIM...
  resumption:
    type: enabled
    token: Er0BCkYIBxgC...
  YAML
  ```

  ```python Python
  from anthropic.types.beta import BetaMessageParam

  client = anthropic.Anthropic()

  messages: list[BetaMessageParam] = [
      {"role": "user", "content": "Write a 30,000-word guide to SQL indexes."}
  ]

  with client.beta.messages.stream(
      model="claude-opus-5-6",
      max_tokens=32768,
      messages=messages,
      resumption={"type": "enabled"},
      betas=["resumption-2026-10-08"],
  ) as stream:
      paused = stream.get_final_message()

  resumption = None
  if details := paused.stop_details:
      match details.type:
          case "max_tokens" | "server_timeout" | "pause_turn":
              resumption = details.resumption

  if resumption and resumption.type == "available":
      # 添加完整的块（如有）
      if paused.content:
          messages.append({"role": "assistant", "content": paused.content})

      # 使用令牌发送相同的请求
      with client.beta.messages.stream(
          model="claude-opus-5-6",
          max_tokens=32768,
          messages=messages,
          resumption={"type": "enabled", "token": resumption.token},
          betas=["resumption-2026-10-08"],
      ) as stream:
          resumed = stream.get_final_message()
      print(resumed.stop_details)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const request: Anthropic.Beta.MessageCreateParams = {
    model: "claude-opus-5-6",
    max_tokens: 32768,
    messages: [{ role: "user", content: "Write a 30,000-word guide to SQL indexes." }],
    resumption: { type: "enabled" },
    betas: ["resumption-2026-10-08"]
  };

  const paused = await client.beta.messages.stream(request).finalMessage();

  let token: string | undefined;
  switch (paused.stop_details?.type) {
    case "max_tokens":
    case "server_timeout":
    case "pause_turn":
      if (paused.stop_details.resumption?.type === "available") {
        token = paused.stop_details.resumption.token;
      }
  }

  if (token) {
    // 添加完整的块（如有）
    if (paused.content.length > 0) {
      request.messages.push({ role: "assistant", content: paused.content });
    }

    // 使用该令牌发送相同的请求
    const resumed = await client.beta.messages
      .stream({ ...request, resumption: { type: "enabled", token } })
      .finalMessage();
    console.log(resumed.stop_details);
  }
  ```

  ```csharp C#
  using Anthropic.Models.Beta;
  using Anthropic.Models.Beta.Messages;
  using Model = Anthropic.Models.Messages.Model;

  AnthropicClient client = new();

  var request = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 32768,
      Messages =
      [
          new BetaUserMessageParam { Content = "Write a 30,000-word guide to SQL indexes." },
      ],
      Resumption = new BetaResumptionEnabled(),
      Betas = [AnthropicBeta.Resumption2026_10_08],
  };

  var paused = await client.Beta.Messages.CreateStreaming(request).Aggregate();

  var resumption = paused.StopDetails?.Value switch
  {
      BetaMaxTokensStopDetails details => details.Resumption,
      BetaServerTimeoutStopDetails details => details.Resumption,
      BetaPauseStopDetails details => details.Resumption,
      _ => null,
  };

  if (resumption?.Value is BetaResumptionAvailable available)
  {
      // 添加完整的块（如果有）
      List<BetaMessageParam> messages = [.. request.Messages];
      if (paused.Content.Count > 0)
      {
          messages.Add(
              new BetaAssistantMessageParam
              {
                  Content = paused.Content
                      .Select(block => new BetaContentBlockParam(block.Json))
                      .ToList(),
              }
          );
      }

      // 使用该令牌发送相同的请求
      var stream = client.Beta.Messages.CreateStreaming(
          request with
          {
              Messages = messages,
              Resumption = new BetaResumptionEnabled { Token = available.Token },
          }
      );
      var resumed = await stream.Aggregate();
      Console.WriteLine(resumed.StopDetails);
  }
  ```

  ```go Go
  func streamMessage(ctx context.Context, client anthropic.Client, request anthropic.BetaMessageNewParams) anthropic.BetaMessage {
  	stream := client.Beta.Messages.NewStreaming(ctx, request)
  	message := anthropic.BetaMessage{}
  	for stream.Next() {
  		if err := message.Accumulate(stream.Current()); err != nil {
  			log.Fatal(err)
  		}
  	}
  	if err := stream.Err(); err != nil {
  		log.Fatal(err)
  	}
  	return message
  }

  func main() {
  	client := anthropic.NewClient()
  	ctx := context.Background()

  	request := anthropic.BetaMessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 32768,
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Write a 30,000-word guide to SQL indexes.")),
  		},
  		Resumption: anthropic.BetaResumptionParamUnion{
  			OfEnabled: &anthropic.BetaResumptionEnabledParam{},
  		},
  		Betas: []anthropic.AnthropicBeta{anthropic.AnthropicBetaResumption2026_10_08},
  	}

  	paused := streamMessage(ctx, client, request)

  	var resumption anthropic.BetaStopDetailsResumptionUnion
  	switch details := paused.StopDetails.AsAny().(type) {
  	case anthropic.BetaMaxTokensStopDetails:
  		resumption = details.Resumption
  	case anthropic.BetaServerTimeoutStopDetails:
  		resumption = details.Resumption
  	case anthropic.BetaPauseStopDetails:
  		resumption = details.Resumption
  	}

  	if available, ok := resumption.AsAny().(anthropic.BetaResumptionAvailable); ok {
  		// 添加完整的块（如有）
  		if len(paused.Content) > 0 {
  			request.Messages = append(request.Messages, paused.ToParam())
  		}

  		// 使用令牌发送相同的请求
  		request.Resumption.OfEnabled.Token = anthropic.String(available.Token)
  		resumed := streamMessage(ctx, client, request)
  		fmt.Println(resumed.StopDetails.RawJSON())
  	}
  }
  ```

  ```java Java
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.helpers.BetaMessageAccumulator;
  import com.anthropic.models.beta.AnthropicBeta;
  import com.anthropic.models.beta.messages.BetaMessage;
  import com.anthropic.models.beta.messages.BetaResumptionEnabled;
  import com.anthropic.models.beta.messages.BetaStopDetailsResumption;
  import com.anthropic.models.beta.messages.MessageCreateParams;

  BetaMessage streamMessage(AnthropicClient client, MessageCreateParams request) {
      var accumulator = BetaMessageAccumulator.create();
      try (var stream = client.beta().messages().createStreaming(request)) {
          stream.stream().forEach(accumulator::accumulate);
      }
      return accumulator.message();
  }

  void main() {
      var client = AnthropicOkHttpClient.fromEnv();

      var request = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(32768)
          .addUserMessage("Write a 30,000-word guide to SQL indexes.")
          .resumption(BetaResumptionEnabled.builder().build())
          .addBeta(AnthropicBeta.RESUMPTION_2026_10_08)
          .build();

      var paused = streamMessage(client, request);

      paused.stopDetails()
          .map(details -> switch (details.type().value()) {
              case MAX_TOKENS -> details.asMaxTokens().resumption();
              case SERVER_TIMEOUT -> details.asServerTimeout().resumption();
              case PAUSE_TURN -> details.asPauseTurn().resumption();
              default -> null;
          })
          .flatMap(BetaStopDetailsResumption::available)
          .ifPresent(available -> {
              // 添加完整的块（如果有）
              var resumingRequest = request.toBuilder();
              if (!paused.content().isEmpty()) {
                  resumingRequest.addMessage(paused);
              }

              // 使用该令牌发送相同的请求
              resumingRequest.resumption(BetaResumptionEnabled.builder()
                  .token(available.token())
                  .build());
              var resumed = streamMessage(client, resumingRequest.build());
              resumed.stopDetails().ifPresent(IO::println);
          });
  }
  ```

  ```php PHP
  use Anthropic\Beta\AnthropicBeta;
  use Anthropic\Beta\Messages\BetaMaxTokensStopDetails;
  use Anthropic\Beta\Messages\BetaMessage;
  use Anthropic\Beta\Messages\BetaPauseStopDetails;
  use Anthropic\Beta\Messages\BetaResumptionAvailable;
  use Anthropic\Beta\Messages\BetaResumptionEnabled;
  use Anthropic\Beta\Messages\BetaServerTimeoutStopDetails;
  use Anthropic\Lib\Streaming\MessageAccumulator;

  function finalMessage(iterable $stream): BetaMessage
  {
      $accumulator = MessageAccumulator::forBetaMessages();
      foreach ($stream as $event) {
          $accumulator->accumulate($event);
      }

      return $accumulator->message();
  }

  $client = new Client();

  $messages = [['role' => 'user', 'content' => 'Write a 30,000-word guide to SQL indexes.']];

  $paused = finalMessage($client->beta->messages->createStream(
      maxTokens: 32768,
      messages: $messages,
      model: Model::CLAUDE_OPUS_5_6,
      resumption: BetaResumptionEnabled::with(),
      betas: [AnthropicBeta::RESUMPTION_2026_10_08],
  ));

  $details = $paused->stopDetails;
  $resumption = match (true) {
      $details instanceof BetaMaxTokensStopDetails,
      $details instanceof BetaServerTimeoutStopDetails,
      $details instanceof BetaPauseStopDetails => $details->resumption ?? null,
      default => null,
  };

  if ($resumption instanceof BetaResumptionAvailable) {
      // 添加完整的块（如有）
      if ($paused->content !== []) {
          $messages[] = ['role' => 'assistant', 'content' => $paused->content];
      }

      // 使用该令牌发送相同的请求
      $resumed = finalMessage($client->beta->messages->createStream(
          maxTokens: 32768,
          messages: $messages,
          model: Model::CLAUDE_OPUS_5_6,
          resumption: BetaResumptionEnabled::with(token: $resumption->token),
          betas: [AnthropicBeta::RESUMPTION_2026_10_08],
      ));
      echo json_encode($resumed->stopDetails), PHP_EOL;
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  request = {
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 32768,
    messages: [{ role: "user", content: "Write a 30,000-word guide to SQL indexes." }],
    resumption: { type: :enabled },
    betas: [Anthropic::AnthropicBeta::RESUMPTION_2026_10_08]
  }

  paused = client.beta.messages.stream(**request).accumulated_message

  resumption =
    case (details = paused.stop_details)
    when Anthropic::Beta::BetaMaxTokensStopDetails,
         Anthropic::Beta::BetaServerTimeoutStopDetails,
         Anthropic::Beta::BetaPauseStopDetails
      details.resumption
    end

  if resumption.is_a?(Anthropic::Beta::BetaResumptionAvailable)
    # 添加完整的块（如有）
    unless paused.content.empty?
      request[:messages] << { role: "assistant", content: paused.content }
    end

    # 使用该令牌发送相同的请求
    resumed = client.beta.messages.stream(
      **request,
      resumption: { type: :enabled, token: resumption.token }
    ).accumulated_message
    puts resumed.stop_details
  end
  ```

  ```rust Rust
  use anthropic::types::beta::AnthropicBeta;
  use anthropic::types::beta::messages::{
      BetaMessageParam, BetaResumptionEnabled, BetaResumptionParam, BetaStopDetails,
      BetaStopDetailsResumption, MessageCreateParams,
  };
  use anthropic::types::messages::Model;

  let client = anthropic::Client::from_env()?;

  let question = BetaMessageParam::user("Write a 30,000-word guide to SQL indexes.");
  let mut params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(32_768)
      .add_message(question)
      .resumption(BetaResumptionParam::enabled())
      .add_beta(AnthropicBeta::Resumption2026_10_08)
      .build();

  let call = client.beta().messages().create_stream(&params);
  let paused = call.accumulate().await?.final_message().await?;

  let resumption = match &paused.stop_details {
      Some(BetaStopDetails::MaxTokens(details)) => Some(&details.resumption),
      Some(BetaStopDetails::ServerTimeout(details)) => Some(&details.resumption),
      Some(BetaStopDetails::PauseTurn(details)) => Some(&details.resumption),
      _ => None,
  };

  if let Some(BetaStopDetailsResumption::Available(available)) = resumption {
      // 添加完整的块（如有）
      if !paused.content.is_empty() {
          params = params.add_message(paused.clone());
      }

      // 使用令牌发送相同的请求
      let params = params.resumption(BetaResumptionEnabled::new().token(&available.token));
      let call = client.beta().messages().create_stream(params);
      let resumed = call.accumulate().await?.final_message().await?;
      println!("{:?}", resumed.stop_details);
  }
  ```
</CodeGroup>

块完成时，它会连同来自每个请求的全部输出一起出现在 `content` 中。您永远不需要拼接一个块的两个部分。

## 处理最后一个响应

当 `stop_details` 没有 `available` 令牌时停止。在 `end_turn` 或 `tool_use` 等停止情况下，它完全没有 `resumption` 字段。

然后，检查 `stop_reason`。如果停止原因为 `tool_use`、`refusal`、`model_context_window_exceeded`、`max_tokens`、`server_timeout` 或 `pause_turn`，请按照[停止原因](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-responses#stop-reasons)操作。不要运行被拒绝响应中的工具调用。

对于 `end_turn` 之类的值，轮次结束。将此响应的 `content` 添加到同一条 `assistant` 消息中，然后发送下一条不带令牌的 `user` 消息。在极少数出现 [`schema_enforcement_failed`](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed) 的情况下，请改为丢弃该响应，并且不要运行其中的工具调用。

如果响应在某个块内停止，`content` 会省略该块，并且可能为空。除非停止原因是 `refusal`，否则您可以显示该输出。请从 [`incomplete_content`](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-responses#response-fields) 或该块的[流事件](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-responses#stream-events)中读取它。

## 显示恢复的流

仅在您的显示中，跳过已经显示过的输出。恢复请求的流会从头再次发送不完整的块，并用 `replayed: true` 标记该输出。块本身需根据每个 delta 构建，如[流事件](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-responses#stream-events)所示。

## 最佳实践

* **为轮次设置限制：** 一个轮次可能会暂停多次，因此请在达到[您自己的限制](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-pricing#controlling-spend)时停止。
* **保留后续请求所需的内容：** 要在以后恢复，请保留请求、完整的块、最新的 `container` ID（如有），以及最后一个令牌，该令牌[在 24 小时后过期](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#token-lifetime-scope-and-size)。同时也要保留所有不完整的文本，以防您需要[在没有令牌的情况下继续](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting#the-response-has-no-token)。
* **在需要时更早暂停：** 如果请求无法运行 60 分钟，请缩短[服务器超时](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#server-timeout)。

## 注意事项

* **成本：** 每个恢复请求都会将之前的输出计为输入，如 [Resumable Messages 定价](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-pricing)所述。
* **没有令牌的停止：** 某些请求（例如带有严格工具或输出格式的请求）[可暂停的位置更少](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#stops-with-no-token)。
* **其他功能：** [Resumable Messages 与其他功能](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases)包含适用于工具、消息线程和 Message Batches API 的规则。[启用 Resumable Messages 时的拒绝与回退](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals)包含适用于拒绝和服务端回退的规则。

## 有关 Resumable Messages 的更多信息

<CardGroup cols={2}>
  <Card title="Resumable Messages 定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-pricing">
    了解轮次中的请求如何计费。
  </Card>

  <Card title="Resumable Messages 故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting">
    在没有令牌的情况下继续轮次，或修复失败的请求。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="Resumable Messages 请求和限制" icon="settings" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests">
    可以更改的字段、令牌有效期和大小，以及没有令牌的停止。
  </Card>

  <Card title="Resumable Messages 响应和流" icon="code" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-responses">
    响应字段、停止原因和流事件。
  </Card>

  <Card title="Resumable Messages 与其他功能" icon="link" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases">
    适用于 SDK、工具、消息线程和 Message Batches API 的规则。
  </Card>

  <Card title="启用 Resumable Messages 时的拒绝与回退" icon="shield" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals">
    另一个模型如何接管被拒绝的轮次。
  </Card>
</CardGroup>

## 相关主题

<CardGroup cols={2}>
  <Card title="流式传输消息" icon="lightning" href="https://platform.claude.com/docs/zh-CN/build-with-claude/streaming">
    阅读流的每种事件类型。
  </Card>

  <Card title="处理停止原因" icon="list" href="https://platform.claude.com/docs/zh-CN/build-with-claude/handling-stop-reasons">
    处理响应停止的每种原因。
  </Card>
</CardGroup>

## 可用性

Resumable Messages在部分模型上处于 beta 阶段。

### API 支持

在 Claude API 上，Claude Opus 4.8 以及 Claude 5 及更高版本的模型支持 Resumable Messages。较早的模型会接受该请求，但它们[只能紧接在服务器工具调用或结果之后暂停](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#stops-with-no-token)。云平台支持的模型可能更少。

#### Claude API、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)、[Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)、[Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview)、[Claude Mythos 5.2](https://platform.claude.com/docs/zh-CN/models/mythos-5-2/overview)、[Claude Fable 5.1](https://platform.claude.com/docs/zh-CN/models/fable-5-1/overview)、[Claude Mythos 5.1](https://platform.claude.com/docs/zh-CN/models/mythos-5-1/overview)、[Claude Fable 5](https://platform.claude.com/docs/zh-CN/models/fable-5/overview)、[Claude Mythos 5](https://platform.claude.com/docs/zh-CN/models/mythos-5/overview)、[Claude Opus 5.6](https://platform.claude.com/docs/zh-CN/models/opus-5-6/overview)、[Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview)、[Claude Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview)、[Claude Opus 4.8](https://platform.claude.com/docs/zh-CN/models/opus-4-8/overview)、[Claude Sonnet 5.6](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/overview)、[Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview)、[Claude Sonnet 5](https://platform.claude.com/docs/zh-CN/models/sonnet-5/overview)、[Claude Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview) |

#### [Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Mythos 5、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Sonnet 5.5、Claude Sonnet 5、Claude Haiku 5.5 |

1. 在 AWS GovCloud 中不可用。

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Fable 5.2、Claude Mythos 5.2、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Sonnet 5.5、Claude Sonnet 5、Claude Haiku 5.5 |

1. 仅可通过 InvokeModel 使用（不支持 Converse）。在 AWS GovCloud 中不可用。

#### [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Haiku 5.5 |

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Haiku 5.5 |

### 所需的 beta 请求头

[Beta 请求头概览](https://platform.claude.com/docs/zh-CN/api/beta-headers)

Beta 请求头让您可以在实验性功能和新模型能力成为标准 API 的一部分之前访问它们。

* `resumption-2026-10-08`

### 数据处理

Resumable Messages 符合[零数据保留（ZDR）](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention)的条件。模型自身的[数据保留要求](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)仍然适用。在 ZDR 下，暂停不会增加数据保留，因为令牌由您持有。令牌是不透明的，其持有者无法读取其中的输出。无论是否使用 Resumable Messages，消息线程和 Message Batches 都不符合 ZDR 条件。
