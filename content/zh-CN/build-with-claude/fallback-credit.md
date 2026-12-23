---
title: 回退抵扣
url: https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit
description: 在另一个模型上重试被拒绝的请求，而无需为缓存对话支付两次费用。
featureMetadata:
  status: beta
  betaHeader: fallback-credit-2026-07-01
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
    Amazon Bedrock:
      availability: beta
      note: 在 Claude Models on Google Cloud (Google managed) 和 Amazon Bedrock 上，该令牌绑定到您的调用方身份（没有工作区）。
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: 在 Claude Models on Google Cloud (Google managed) 和 Amazon Bedrock 上，该令牌绑定到您的调用方身份（没有工作区）。
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed):
      availability: beta
      note: 在 Claude Models on Google Cloud (Google managed) 和 Amazon Bedrock 上，该令牌绑定到您的调用方身份（没有工作区）。
    Microsoft Foundry: beta
---

> **回退抵扣目前处于 beta 阶段:** 在首次请求和重试时都发送 `fallback-credit-2026-07-01` beta 标头。

让 Claude Code 将此功能添加到您的项目中

```text
/claude-api 按照 https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit 的说明，在本项目的拒绝重试中兑换回退抵扣
```

“Fallback credit”（回退抵扣）可以降低在另一个模型上重试被拒绝请求的成本。拒绝响应会返回一个令牌，发送该令牌的重试会按照对话从一开始就在该模型上进行的方式计费。该令牌还可以让第二个模型完成部分回答。

## 何时使用回退抵扣

在以下情况下使用回退抵扣：

* 在拒绝后自行编写重试
* 缓存较长的对话或系统提示
* 希望第二个模型接续回答，而不是从头开始

当您不需要自定义逻辑时，请使用[服务器端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback)或[客户端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback)。两者都会自动为您应用抵扣。当您的请求使用 Resumable Messages 时，请[在另一个模型上恢复](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals#retry-on-another-model)。其令牌提供相同的抵扣。

回退抵扣仅在 Messages API 上可用。使用 Managed Agents 时，请按照[拒绝与回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback#managed-agents)中的说明处理被拒绝的轮次。

## 回退抵扣的作用

每个模型都有自己的提示缓存。在另一个模型上重试时，会将对话写入该模型的缓存，而缓存写入的费用高于缓存读取。使用令牌后，第一个模型从其缓存中读取的部分将按读取价格计费。

假设缓存了 100,000 个令牌，且回退模型的输入价格为每百万令牌 5 美元。不使用令牌时，再次缓存这些令牌需要 0.625 美元，使用令牌时则需要 0.05 美元。拒绝响应和重试中的其他令牌照常计费。

有关受支持的模型，请参阅[可用性](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit#feature-availability)。

## 基本用法

在两个请求上都发送该 beta 标头。发生拒绝时，请在 5 分钟内将相同的请求发送到[允许的回退模型](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models)，并附带来自 `stop_details` 的令牌。当没有可抵扣的内容时，令牌为 `null`，此时重试不附带令牌。

<CodeGroup exclude="shell">
  <CodeGroupItem language="cURL">
    此示例需要的逻辑超出了单个 shell 命令所能实现的范围。请使用 [Anthropic SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 运行它。
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    此示例需要的逻辑超出了单个 shell 命令所能实现的范围。请使用 [Anthropic SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 运行它。
  </CodeGroupItem>

  ```python Python
  client = anthropic.Anthropic()
  messages: list[BetaMessageParam] = [
      {"role": "user", "content": "How do I prevent buffer overflows in C?"}
  ]


  def send(
      model: str, messages: list[BetaMessageParam], token: str | None = None
  ) -> BetaMessage:
      return client.beta.messages.create(
          model=model,
          max_tokens=1024,
          cache_control={"type": "ephemeral"},
          messages=messages,
          fallback_credit_token=token or anthropic.omit,
          betas=["fallback-credit-2026-07-01"],
      )


  response = send("claude-opus-5-5", messages)
  details = response.stop_details
  if details and details.type == "refusal":
      token = details.fallback_credit_token
      response = send("claude-opus-4-8", messages, token)
  print(response.model)
  ```

  ```typescript TypeScript
  const client = new Anthropic();
  const request: Anthropic.Beta.MessageCreateParamsNonStreaming = {
    model: "claude-opus-5-5",
    max_tokens: 1024,
    cache_control: { type: "ephemeral" },
    messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }],
    betas: ["fallback-credit-2026-07-01"]
  };

  let response = await client.beta.messages.create(request);
  const details = response.stop_details;
  if (details?.type === "refusal") {
    response = await client.beta.messages.create({
      ...request,
      model: "claude-opus-4-8",
      fallback_credit_token: details.fallback_credit_token ?? undefined
    });
  }
  console.log(response.model);
  ```

  ```csharp C#
  AnthropicClient client = new();
  MessageCreateParams request = new()
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 1024,
      CacheControl = new BetaCacheControlEphemeral(),
      Messages =
      [
          new BetaUserMessageParam
          {
              Content = "How do I prevent buffer overflows in C?",
          },
      ],
      Betas = [AnthropicBeta.FallbackCredit2026_07_01],
  };

  var response = await client.Beta.Messages.Create(request);
  if (response.StopDetails is { } stop && stop.TryPickRefusal(out var details))
  {
      var retry = request with { Model = Model.ClaudeOpus4_8 };
      if (details.FallbackCreditToken is string token)
          retry = retry with { FallbackCreditToken = token };
      response = await client.Beta.Messages.Create(retry);
  }
  Console.WriteLine(response.Model.Raw());
  ```

  ```go Go
  ctx := context.Background()
  client := anthropic.NewClient()
  request := anthropic.BetaMessageNewParams{
  	Model:        anthropic.ModelClaudeOpus5_5,
  	MaxTokens:    1024,
  	CacheControl: anthropic.NewBetaCacheControlEphemeralParam(),
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(
  			anthropic.NewBetaTextBlock(
  				"How do I prevent buffer overflows in C?",
  			),
  		),
  	},
  	Betas: []anthropic.AnthropicBeta{
  		anthropic.AnthropicBetaFallbackCredit2026_07_01,
  	},
  }

  response, err := client.Beta.Messages.New(ctx, request)
  if err != nil {
  	log.Fatal(err)
  }
  if response.StopReason == anthropic.BetaStopReasonRefusal {
  	details := response.StopDetails
  	retry := request
  	retry.Model = anthropic.ModelClaudeOpus4_8
  	if token := details.FallbackCreditToken; token != "" {
  		retry.FallbackCreditToken.OfString = anthropic.String(token)
  	}
  	if response, err = client.Beta.Messages.New(ctx, retry); err != nil {
  		log.Fatal(err)
  	}
  }
  fmt.Println(response.Model)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();
  MessageCreateParams request = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_5)
      .maxTokens(1024)
      .cacheControl(BetaCacheControlEphemeral.builder().build())
      .addUserMessage("How do I prevent buffer overflows in C?")
      .addBeta(AnthropicBeta.FALLBACK_CREDIT_2026_07_01)
      .build();

  BetaMessage response = client.beta().messages().create(request);
  if (response.stopDetails().flatMap(BetaStopDetails::refusal).orElse(null)
          instanceof BetaRefusalStopDetails details) {
      MessageCreateParams.Builder retry = request.toBuilder()
          .model(Model.CLAUDE_OPUS_4_8);
      details.fallbackCreditToken().ifPresent(retry::fallbackCreditToken);
      response = client.beta().messages().create(retry.build());
  }
  IO.println(response.model().asString());
  ```

  ```php PHP
  $client = new Client();
  $request = [
      'model' => Model::CLAUDE_OPUS_5_5,
      'maxTokens' => 1024,
      'cacheControl' => ['type' => 'ephemeral'],
      'messages' => [
          [
              'role' => 'user',
              'content' => 'How do I prevent buffer overflows in C?',
          ],
      ],
      'betas' => [AnthropicBeta::FALLBACK_CREDIT_2026_07_01],
  ];

  $response = $client->beta->messages->create(...$request);
  $details = $response->stopDetails;
  if ($details instanceof \Anthropic\Beta\Messages\BetaRefusalStopDetails) {
      $retry = [
          ...$request,
          'model' => Model::CLAUDE_OPUS_4_8,
          'fallbackCreditToken' => $details->fallbackCreditToken,
      ];
      $response = $client->beta->messages->create(...$retry);
  }
  echo $response->model, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new
  request = {
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 1024,
    cache_control: {type: :ephemeral},
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ],
    betas: [Anthropic::AnthropicBeta::FALLBACK_CREDIT_2026_07_01]
  }

  response = client.beta.messages.create(**request)
  details = response.stop_details
  if details.is_a?(Anthropic::Beta::BetaRefusalStopDetails)
    retry_request = request.merge(
      model: Anthropic::Model::CLAUDE_OPUS_4_8,
      fallback_credit_token: details.fallback_credit_token
    ).compact
    response = client.beta.messages.create(**retry_request)
  end
  puts response.model
  ```

  ```rust Rust
  let client = Client::from_env()?;
  let messages = client.beta().messages();
  let question = BetaMessageParam::user("How do I prevent buffer overflows in C?");
  let request = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_5)
      .max_tokens(1024)
      .messages([question])
      .cache_control(BetaCacheControlEphemeral::new())
      .add_beta(AnthropicBeta::FallbackCredit2026_07_01)
      .build();

  let mut response = messages.create(&request).await?;
  if let Some(BetaStopDetails::Refusal(details)) = &response.stop_details {
      let mut retry = request.model(Model::ClaudeOpus4_8);
      if let Some(token) = &details.fallback_credit_token {
          retry = retry.fallback_credit_token(token);
      }
      response = messages.create(retry).await?;
  }
  println!("{}", response.model);
  ```
</CodeGroup>

## 接续部分响应

当 `fallback_has_prefill_claim` 为 `true` 时，请将被拒绝的 `content` 作为一条 assistant 消息添加到末尾。回退模型会从该处继续，已经运行过的服务器工具不会再次运行。省略没有结果的工具调用，然后去除尾部空白。

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()
  messages: list[BetaMessageParam] = [
      {"role": "user", "content": "How do I prevent buffer overflows in C?"}
  ]


  def send(
      model: str, messages: list[BetaMessageParam], token: str | None = None
  ) -> BetaMessage:
      return client.beta.messages.create(
          model=model,
          max_tokens=1024,
          cache_control={"type": "ephemeral"},
          messages=messages,
          fallback_credit_token=token or anthropic.omit,
          betas=["fallback-credit-2026-07-01"],
      )


  def continuation(content: list[BetaContentBlock]) -> BetaMessageParam:
      blocks = [block for block in content if block.type != "tool_use"]
      if blocks and blocks[-1].type == "text":
          blocks[-1] = blocks[-1].model_copy(update={"text": blocks[-1].text.rstrip()})
      return {"role": "assistant", "content": blocks}


  response = send("claude-opus-5-5", messages)
  details = response.stop_details
  if details and details.type == "refusal":
      token = details.fallback_credit_token
      if details.fallback_has_prefill_claim:
          messages = [*messages, continuation(response.content)]
      response = send("claude-opus-4-8", messages, token)
  print(response.model)
  ```

  ```typescript TypeScript
  const client = new Anthropic();
  const request: Anthropic.Beta.MessageCreateParamsNonStreaming = {
    model: "claude-opus-5-5",
    max_tokens: 1024,
    cache_control: { type: "ephemeral" },
    messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }],
    betas: ["fallback-credit-2026-07-01"]
  };

  function continuation(
    content: Anthropic.Beta.BetaContentBlock[]
  ): Anthropic.Beta.BetaMessageParam {
    const blocks = content.filter((block) => block.type !== "tool_use");
    const last = blocks.at(-1);
    if (last?.type === "text") {
      blocks[blocks.length - 1] = { ...last, text: last.text.trimEnd() };
    }
    return { role: "assistant", content: blocks };
  }

  let response = await client.beta.messages.create(request);
  const details = response.stop_details;
  if (details?.type === "refusal") {
    response = await client.beta.messages.create({
      ...request,
      model: "claude-opus-4-8",
      fallback_credit_token: details.fallback_credit_token ?? undefined,
      messages: details.fallback_has_prefill_claim
        ? [...request.messages, continuation(response.content)]
        : request.messages
    });
  }
  console.log(response.model);
  ```

  ```csharp C#
  AnthropicClient client = new();
  MessageCreateParams request = new()
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 1024,
      CacheControl = new BetaCacheControlEphemeral(),
      Messages =
      [
          new BetaUserMessageParam
          {
              Content = "How do I prevent buffer overflows in C?",
          },
      ],
      Betas = [AnthropicBeta.FallbackCredit2026_07_01],
  };

  static BetaMessageParam Continuation(BetaMessage refused)
  {
      var blocks = JsonArray.Create(refused.RawData["content"])!;
      blocks.RemoveAll(block => (string?)block?["type"] == "tool_use");
      if (blocks is [.., JsonObject last] && (string?)last["type"] == "text")
          last["text"] = ((string)last["text"]!).TrimEnd();
      return new BetaAssistantMessageParam
      {
          Content = new BetaMessageContentParam(
              JsonSerializer.SerializeToElement(blocks)),
      };
  }

  var response = await client.Beta.Messages.Create(request);
  if (response.StopDetails is { } stop && stop.TryPickRefusal(out var details))
  {
      var retry = request with { Model = Model.ClaudeOpus4_8 };
      if (details.FallbackCreditToken is string token)
          retry = retry with { FallbackCreditToken = token };
      if (details.FallbackHasPrefillClaim is true)
          retry = retry with
          {
              Messages = [.. request.Messages, Continuation(response)],
          };
      response = await client.Beta.Messages.Create(retry);
  }
  Console.WriteLine(response.Model.Raw());
  ```

  ```go Go
  func continuation(refused *anthropic.BetaMessage) anthropic.BetaMessageParam {
  	turn := refused.ToParam()
  	blocks := slices.DeleteFunc(turn.OfAssistant.Content,
  		func(block anthropic.BetaContentBlockParamUnion) bool {
  			return block.OfToolUse != nil
  		})
  	if len(blocks) > 0 {
  		if text := blocks[len(blocks)-1].OfText; text != nil {
  			text.Text = strings.TrimRightFunc(text.Text, unicode.IsSpace)
  		}
  	}
  	turn.OfAssistant.Content = blocks
  	return turn
  }

  func main() {
  	ctx := context.Background()
  	client := anthropic.NewClient()
  	request := anthropic.BetaMessageNewParams{
  		Model:        anthropic.ModelClaudeOpus5_5,
  		MaxTokens:    1024,
  		CacheControl: anthropic.NewBetaCacheControlEphemeralParam(),
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(
  				anthropic.NewBetaTextBlock(
  					"How do I prevent buffer overflows in C?",
  				),
  			),
  		},
  		Betas: []anthropic.AnthropicBeta{
  			anthropic.AnthropicBetaFallbackCredit2026_07_01,
  		},
  	}

  	response, err := client.Beta.Messages.New(ctx, request)
  	if err != nil {
  		log.Fatal(err)
  	}
  	if response.StopReason == anthropic.BetaStopReasonRefusal {
  		details := response.StopDetails
  		retry := request
  		retry.Model = anthropic.ModelClaudeOpus4_8
  		if token := details.FallbackCreditToken; token != "" {
  			retry.FallbackCreditToken.OfString = anthropic.String(token)
  		}
  		if details.FallbackHasPrefillClaim {
  			retry.Messages = append(
  				slices.Clone(request.Messages),
  				continuation(response),
  			)
  		}
  		if response, err = client.Beta.Messages.New(ctx, retry); err != nil {
  			log.Fatal(err)
  		}
  	}
  	fmt.Println(response.Model)
  }
  ```

  ```java Java
  List<BetaContentBlockParam> continuation(BetaMessage refused) {
      List<BetaContentBlockParam> blocks = new ArrayList<>(
          refused.content().stream()
              .filter(block -> !block.isToolUse())
              .map(BetaContentBlock::toParam)
              .toList());
      if (!blocks.isEmpty() && blocks.getLast().isText()) {
          var last = blocks.removeLast().asText();
          blocks.add(BetaContentBlockParam.ofText(
              last.toBuilder().text(last.text().stripTrailing()).build()));
      }
      return blocks;
  }

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();
      MessageCreateParams request = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_5)
          .maxTokens(1024)
          .cacheControl(BetaCacheControlEphemeral.builder().build())
          .addUserMessage("How do I prevent buffer overflows in C?")
          .addBeta(AnthropicBeta.FALLBACK_CREDIT_2026_07_01)
          .build();

      BetaMessage response = client.beta().messages().create(request);
      if (response.stopDetails().flatMap(BetaStopDetails::refusal).orElse(null)
              instanceof BetaRefusalStopDetails details) {
          MessageCreateParams.Builder retry = request.toBuilder()
              .model(Model.CLAUDE_OPUS_4_8);
          details.fallbackCreditToken().ifPresent(retry::fallbackCreditToken);
          if (details.fallbackHasPrefillClaim().orElse(false)) {
              retry.addAssistantMessageOfContentBlockParams(
                  continuation(response));
          }
          response = client.beta().messages().create(retry.build());
      }
      IO.println(response.model().asString());
  }
  ```

  ```php PHP
  $client = new Client();
  $request = [
      'model' => Model::CLAUDE_OPUS_5_5,
      'maxTokens' => 1024,
      'cacheControl' => ['type' => 'ephemeral'],
      'messages' => [
          [
              'role' => 'user',
              'content' => 'How do I prevent buffer overflows in C?',
          ],
      ],
      'betas' => [AnthropicBeta::FALLBACK_CREDIT_2026_07_01],
  ];
  $continuation = function (BetaMessage $refused): BetaAssistantMessageParam {
      $blocks = array_values(array_filter(
          $refused->content,
          fn ($block) => !$block instanceof \Anthropic\Beta\Messages\BetaToolUseBlock,
      ));
      $last = end($blocks);
      if ($last instanceof \Anthropic\Beta\Messages\BetaTextBlock) {
          $blocks[count($blocks) - 1] = $last->withText(rtrim($last->text));
      }

      return BetaAssistantMessageParam::fromArray(['content' => $blocks]);
  };

  $response = $client->beta->messages->create(...$request);
  $details = $response->stopDetails;
  if ($details instanceof \Anthropic\Beta\Messages\BetaRefusalStopDetails) {
      $retry = [
          ...$request,
          'model' => Model::CLAUDE_OPUS_4_8,
          'fallbackCreditToken' => $details->fallbackCreditToken,
      ];
      if ($details->fallbackHasPrefillClaim) {
          $retry['messages'][] = $continuation($response);
      }
      $response = $client->beta->messages->create(...$retry);
  }
  echo $response->model, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new
  request = {
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 1024,
    cache_control: {type: :ephemeral},
    messages: [
      {role: "user", content: "How do I prevent buffer overflows in C?"}
    ],
    betas: [Anthropic::AnthropicBeta::FALLBACK_CREDIT_2026_07_01]
  }

  def continuation(content)
    blocks = content.map(&:to_h).reject { |block| block[:type] == :tool_use }
    last = blocks.last
    if last && last[:type] == :text
      blocks[-1] = last.merge(text: last[:text].rstrip)
    end
    {role: "assistant", content: blocks}
  end

  response = client.beta.messages.create(**request)
  details = response.stop_details
  if details.is_a?(Anthropic::Beta::BetaRefusalStopDetails)
    retry_request = request.merge(
      model: Anthropic::Model::CLAUDE_OPUS_4_8,
      fallback_credit_token: details.fallback_credit_token
    ).compact
    if details.fallback_has_prefill_claim
      retry_request[:messages] += [continuation(response.content)]
    end
    response = client.beta.messages.create(**retry_request)
  end
  puts response.model
  ```

  ```rust Rust
  fn continuation(refused: &BetaMessage) -> BetaMessage {
      let mut turn = refused.clone();
      turn.content
          .retain(|block| !matches!(block, BetaContentBlock::ToolUse(_)));
      if let Some(BetaContentBlock::Text(block)) = turn.content.last_mut() {
          block.text.truncate(block.text.trim_end().len());
      }
      turn
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;
      let messages = client.beta().messages();
      let question = BetaMessageParam::user("How do I prevent buffer overflows in C?");
      let request = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_5)
          .max_tokens(1024)
          .messages([question])
          .cache_control(BetaCacheControlEphemeral::new())
          .add_beta(AnthropicBeta::FallbackCredit2026_07_01)
          .build();

      let mut response = messages.create(&request).await?;
      if let Some(BetaStopDetails::Refusal(details)) = &response.stop_details {
          let mut retry = request.model(Model::ClaudeOpus4_8);
          if let Some(token) = &details.fallback_credit_token {
              retry = retry.fallback_credit_token(token);
          }
          if details.fallback_has_prefill_claim == Some(true) {
              retry = retry.add_message(continuation(&response));
          }
          response = messages.create(retry).await?;
      }
      println!("{}", response.model);
      Ok(())
  }
  ```
</CodeGroup>

## 检查抵扣是否已生效

读取重试中的 `usage.fallback_credit`。当其为 `redeemed` 时，被抵扣的令牌已从 `cache_creation_input_tokens` 转移到 `cache_read_input_tokens`。

```json Response
{
  "usage": {
    "input_tokens": 32,
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 100000,
    "output_tokens": 264,
    "fallback_credit": { "status": { "type": "redeemed" } }
  }
}
```

## 令牌失效时仍完成重试

默认情况下，失效的令牌会返回 400 错误。若想改为按正常价格获取回答，请发送 `{"token": token, "mode": "best_effort"}` 来代替字符串。[兑换模式](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption#redemption-modes)对这两种方式进行了比较。若要在您自己的代码中处理该错误，请参阅[从被拒绝的回退抵扣重试中恢复](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry)。

## 注意事项

* **请求匹配：** 重试必须完全重复提示、工具和思考块。[必须匹配的字段](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption#fields-that-must-match)列出了可以更改的内容。
* **服务器工具：** 服务器工具运行之后，只有在接续响应时令牌才有效。不带令牌的重试会再次运行这些工具并再次计费。
* **费用：** 抵扣仅涵盖从缓存中读取的部分。详情请参阅[回退抵扣定价](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/pricing)。
* **冲突：** 重试不能设置 `fallbacks`，且[批处理](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing)既不返回令牌也不兑换令牌。
* **Resumable Messages：** 启用 `resumption` 的请求不能发送 `fallback_credit_token`，其拒绝响应中的 `fallback_credit_token` 和 `fallback_has_prefill_claim` 均返回 `null`。

## 关于回退抵扣的更多内容

<CardGroup cols={2}>
  <Card title="回退抵扣定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/pricing">
    抵扣会从重试的账单中减去多少，以及响应中在何处显示。
  </Card>

  <Card title="回退抵扣故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/troubleshooting">
    针对令牌缺失、抵扣未生效以及重试可能返回的每种错误的修复方法。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="回退抵扣兑换" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption">
    拒绝何时携带抵扣令牌、重试必须匹配哪些内容，以及每种模式和平台如何处理。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="从被拒绝的回退抵扣重试中恢复" icon="scales" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry">
    当 API 拒绝抵扣令牌时，逐步降级为更简单的重试，且不会让服务器工具运行两次。
  </Card>
</CardGroup>

## 相关主题

<CardGroup cols={2}>
  <Card title="提示缓存" icon="bolt" href="https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching">
    在多个请求之间复用提示的开头部分，使重复内容的费用更低，响应开始得更快。
  </Card>
</CardGroup>

## 可用性

回退抵扣在部分模型上处于 beta 阶段。

### API 支持

* **[Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages)**：仅在您自行编写重试时需要：发送 `fallback-credit-2026-07-01` beta 标头，并在重试中附上拒绝响应的 `fallback_credit_token`。
* **[Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)**：不可用。

#### Claude API、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)、[Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview)、[Claude Mythos 5.2](https://platform.claude.com/docs/zh-CN/models/mythos-5-2/overview)、[Claude Fable 5.1](https://platform.claude.com/docs/zh-CN/models/fable-5-1/overview)、[Claude Mythos 5.1](https://platform.claude.com/docs/zh-CN/models/mythos-5-1/overview)、[Claude Fable 5](https://platform.claude.com/docs/zh-CN/models/fable-5/overview)、[Claude Opus 5.6](https://platform.claude.com/docs/zh-CN/models/opus-5-6/overview)、[Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview)、[Claude Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview)、[Claude Sonnet 5.6](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/overview)、[Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview) |

#### [Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.5 |

1. 在 Claude Models on Google Cloud (Google managed) 和 Amazon Bedrock 上，该令牌绑定到您的调用方身份（没有工作区）。

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Fable 5.2、Claude Opus 5.6、Claude Sonnet 5.6 |

1. 在 Claude Models on Google Cloud (Google managed) 和 Amazon Bedrock 上，该令牌绑定到您的调用方身份（没有工作区）。

#### [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.6、Claude Sonnet 5.5 |

#### [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Fable 5.2、Claude Mythos 5.2、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.6、Claude Sonnet 5.5 |

1. 在 Claude Models on Google Cloud (Google managed) 和 Amazon Bedrock 上，该令牌绑定到您的调用方身份（没有工作区）。

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.6、Claude Sonnet 5.5 |

### 所需的 beta 请求头

[Beta 请求头概览](https://platform.claude.com/docs/zh-CN/api/beta-headers)

Beta 请求头让您可以在实验性功能和新模型能力成为标准 API 的一部分之前访问它们。

| 请求头 | 云平台 |
| ----- | ----- |
| `fallback-credit-2026-07-01`或`server-side-fallback-2026-07-01`或`fallback-credit-2026-06-01`或`server-side-fallback-2026-06-01` | Claude API、Claude Platform on AWS、Claude Models on Google Cloud (Anthropic managed)、[Microsoft Foundry](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry) |
| `fallback-credit-2026-07-01`或`fallback-credit-2026-06-01` | Amazon Bedrock、Amazon Bedrock (bedrock-runtime)、Claude Models on Google Cloud (Google managed) |
