---
title: 从被拒绝的回退抵扣重试中恢复
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry
description: 当 API 拒绝抵扣令牌时，逐步降级为更简单的重试，同时避免服务器工具运行两次。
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

当重试发送拒绝响应中的令牌时，[回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit)会以缓存读取价格对在另一个模型上的重试计费。大多数重试在第一次就能兑换该令牌。当 API 以 400 错误拒绝某次重试时，请发送一个更简单的重试，以便用户仍能获得回答。

## 按顺序尝试三种重试

先继续部分响应，然后携带令牌重新发送原始请求，最后不携带令牌重新发送。如果服务器工具已经运行过，请跳过最后一种。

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
      attempts: list[tuple[list[BetaMessageParam], str | None]] = []
      if token:
          if details.fallback_has_prefill_claim is not False:
              attempts.append(([*messages, continuation(response.content)], token))
          attempts.append((messages, token))
      # 不带令牌重试会再次运行服务器工具
      types = {block.type for block in response.content}
      if types.isdisjoint({"server_tool_use", "mcp_tool_use"}):
          attempts.append((messages, None))

      numbered = enumerate(attempts, start=1)
      for index, (retry_messages, retry_token) in numbered:
          try:
              response = send("claude-opus-4-8", retry_messages, retry_token)
              break
          except anthropic.BadRequestError:
              if index == len(attempts):
                  raise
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
    const plain = { ...request, model: "claude-opus-4-8" };
    const attempts: (typeof request)[] = [];
    if (details.fallback_credit_token) {
      const withToken = {
        ...plain,
        fallback_credit_token: details.fallback_credit_token
      };
      if (details.fallback_has_prefill_claim !== false) {
        const messages = [...request.messages, continuation(response.content)];
        attempts.push({ ...withToken, messages });
      }
      attempts.push(withToken);
    }
    // 不带令牌的重试会再次运行服务器工具
    const ranTools = response.content.some(
      (block) => block.type === "server_tool_use" || block.type === "mcp_tool_use"
    );
    if (!ranTools) {
      attempts.push(plain);
    }

    for (const [index, attempt] of attempts.entries()) {
      try {
        response = await client.beta.messages.create(attempt);
        break;
      } catch (error) {
        if (!(error instanceof Anthropic.BadRequestError)) {
          throw error;
        }
        if (index === attempts.length - 1) {
          throw error;
        }
      }
    }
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
      if (blocks is [.., JsonObject last]
          && (string?)last["type"] == "text")
          last["text"] = ((string)last["text"]!).TrimEnd();
      return new BetaAssistantMessageParam
      {
          Content = new BetaMessageContentParam(
              JsonSerializer.SerializeToElement(blocks)),
      };
  }

  var response = await client.Beta.Messages.Create(request);
  if (response.StopDetails is { } stop
      && stop.TryPickRefusal(out var details))
  {
      var plain = request with { Model = Model.ClaudeOpus4_8 };
      List<MessageCreateParams> attempts = [];
      if (details.FallbackCreditToken is string token)
      {
          var withToken = plain with { FallbackCreditToken = token };
          if (details.FallbackHasPrefillClaim is not false)
              attempts.Add(
                  withToken with
                  {
                      Messages =
                      [
                          .. request.Messages,
                          Continuation(response),
                      ],
                  }
              );
          attempts.Add(withToken);
      }
      // 不带令牌的重试会再次运行服务器工具
      var ranTools = response.Content.Any(block =>
          block.TryPickServerToolUse(out _)
          || block.TryPickMcpToolUse(out _)
      );
      if (!ranTools)
          attempts.Add(plain);

      foreach (var (index, attempt) in attempts.Index())
      {
          try
          {
              response = await client.Beta.Messages.Create(attempt);
              break;
          }
          catch (AnthropicBadRequestException)
              when (index < attempts.Count - 1) { }
      }
  }
  Console.WriteLine(response.Model.Raw());
  ```

  ```go Go
  func continuation(
  	refused *anthropic.BetaMessage,
  ) anthropic.BetaMessageParam {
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
  		plain := request
  		plain.Model = anthropic.ModelClaudeOpus4_8
  		var attempts []anthropic.BetaMessageNewParams
  		if token := details.FallbackCreditToken; token != "" {
  			withToken := plain
  			credit := anthropic.String(token)
  			withToken.FallbackCreditToken.OfString = credit
  			if details.FallbackHasPrefillClaim ||
  				!details.JSON.FallbackHasPrefillClaim.Valid() {
  				continued := withToken
  				continued.Messages = append(
  					slices.Clone(request.Messages),
  					continuation(response),
  				)
  				attempts = append(attempts, continued)
  			}
  			attempts = append(attempts, withToken)
  		}
  		// 不带令牌重试会再次运行服务器工具
  		ranTools := slices.ContainsFunc(response.Content,
  			func(block anthropic.BetaContentBlockUnion) bool {
  				return block.Type == "server_tool_use" ||
  					block.Type == "mcp_tool_use"
  			})
  		if !ranTools {
  			attempts = append(attempts, plain)
  		}

  		for index, attempt := range attempts {
  			retried, err := client.Beta.Messages.New(ctx, attempt)
  			if err == nil {
  				response = retried
  				break
  			}
  			apiErr, ok := errors.AsType[*anthropic.Error](err)
  			if !ok || apiErr.StatusCode != 400 ||
  				index == len(attempts)-1 {
  				log.Fatal(err)
  			}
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
      var refusal =
          response.stopDetails().flatMap(BetaStopDetails::refusal);
      if (refusal.orElse(null) instanceof BetaRefusalStopDetails details) {
          MessageCreateParams plain = request.toBuilder()
              .model(Model.CLAUDE_OPUS_4_8)
              .build();
          List<MessageCreateParams> attempts = new ArrayList<>();
          if (details.fallbackCreditToken().orElse(null)
                  instanceof String token) {
              MessageCreateParams withToken = plain.toBuilder()
                  .fallbackCreditToken(token)
                  .build();
              if (details.fallbackHasPrefillClaim().orElse(true)) {
                  attempts.add(withToken.toBuilder()
                      .addAssistantMessageOfContentBlockParams(
                          continuation(response))
                      .build());
              }
              attempts.add(withToken);
          }
          // 不带令牌的重试会再次运行服务器工具
          boolean ranTools = response.content().stream()
              .anyMatch(block ->
                  block.isServerToolUse() || block.isMcpToolUse());
          if (!ranTools) {
              attempts.add(plain);
          }

          for (MessageCreateParams attempt : attempts) {
              try {
                  response = client.beta().messages().create(attempt);
                  break;
              } catch (BadRequestException error) {
                  if (attempt == attempts.getLast()) {
                      throw error;
                  }
              }
          }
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
          fn ($block) => $block->type !== 'tool_use',
      ));
      $last = end($blocks);
      if ($last instanceof \Anthropic\Beta\Messages\BetaTextBlock) {
          $trimmed = $last->withText(rtrim($last->text));
          $blocks[count($blocks) - 1] = $trimmed;
      }

      return BetaAssistantMessageParam::fromArray(['content' => $blocks]);
  };

  $response = $client->beta->messages->create(...$request);
  $details = $response->stopDetails;
  if ($details instanceof \Anthropic\Beta\Messages\BetaRefusalStopDetails) {
      $plain = [...$request, 'model' => Model::CLAUDE_OPUS_4_8];
      $attempts = [];
      if ($details->fallbackCreditToken !== null) {
          $withToken = [
              ...$plain,
              'fallbackCreditToken' => $details->fallbackCreditToken,
          ];
          if ($details->fallbackHasPrefillClaim !== false) {
              $messages = [
                  ...$request['messages'],
                  $continuation($response),
              ];
              $attempts[] = [...$withToken, 'messages' => $messages];
          }
          $attempts[] = $withToken;
      }
      // 不带令牌重试会再次运行服务器工具
      $types = array_map(fn ($block) => $block->type, $response->content);
      $serverTypes = ['server_tool_use', 'mcp_tool_use'];
      if (array_intersect($types, $serverTypes) === []) {
          $attempts[] = $plain;
      }

      foreach ($attempts as $index => $attempt) {
          try {
              $response = $client->beta->messages->create(...$attempt);
              break;
          } catch (\Anthropic\Core\Exceptions\BadRequestException $error) {
              if ($index === array_key_last($attempts)) {
                  throw $error;
              }
          }
      }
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
    blocks = content.map(&:to_h).reject do |block|
      block[:type] == :tool_use
    end
    last = blocks.last
    if last && last[:type] == :text
      blocks[-1] = last.merge(text: last[:text].rstrip)
    end
    {role: "assistant", content: blocks}
  end

  response = client.beta.messages.create(**request)
  details = response.stop_details
  if details.is_a?(Anthropic::Beta::BetaRefusalStopDetails)
    plain = request.merge(model: Anthropic::Model::CLAUDE_OPUS_4_8)
    attempts = []
    if (token = details.fallback_credit_token)
      with_token = plain.merge(fallback_credit_token: token)
      if details.fallback_has_prefill_claim != false
        messages = [*request[:messages], continuation(response.content)]
        attempts << with_token.merge(messages: messages)
      end
      attempts << with_token
    end
    # 不带令牌重试会再次运行服务器工具
    types = response.content.map(&:type)
    unless types.intersect?([:server_tool_use, :mcp_tool_use])
      attempts << plain
    end

    attempts.each_with_index do |attempt, index|
      response = client.beta.messages.create(**attempt)
      break
    rescue Anthropic::Errors::BadRequestError
      raise if index == attempts.length - 1
    end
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
          let plain = request.model(Model::ClaudeOpus4_8);
          let mut attempts = Vec::new();
          if let Some(token) = &details.fallback_credit_token {
              let with_token = plain.clone().fallback_credit_token(token);
              if details.fallback_has_prefill_claim != Some(false) {
                  attempts.push(with_token.clone().add_message(continuation(&response)));
              }
              attempts.push(with_token);
          }
          // 不带令牌重试将再次运行服务器工具
          let ran_tools = response.content.iter().any(|block| {
              matches!(
                  block,
                  BetaContentBlock::ServerToolUse(_) | BetaContentBlock::McpToolUse(_)
              )
          });
          if !ran_tools {
              attempts.push(plain);
          }

          let count = attempts.len();
          for (index, attempt) in attempts.into_iter().enumerate() {
              match messages.create(attempt).await {
                  Err(CallError::Api(error)) if error.status() == 400 && index + 1 < count => {}
                  result => {
                      response = result?;
                      break;
                  }
              }
          }
      }
      println!("{}", response.model);
      Ok(())
  }
  ```
</CodeGroup>

## 您会注意到的情况

* **缺少标志时仍会继续：** 除非 `fallback_has_prefill_claim` 为 `false`，否则代码会继续该响应，因为某些[云平台](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption#cloud-platforms)可能会省略该字段。
* **只有 400 错误才会降级：** 表示兑换暂时不可用的 529 错误会保留令牌。SDK 会对其进行重试。
* **最后一种重试会放弃抵扣：** 它以正常价格完成。
* **服务器工具会终止降级步骤：** 错误会传递到您的代码，您的代码可以显示成本，或在再次运行这些工具之前征求确认。

## 关于回退抵扣的更多内容

<CardGroup cols={2}>
  <Card title="回退抵扣" icon="scales" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit">
    在另一个模型上重试被拒绝的请求，而无需为缓存对话支付两次费用。
  </Card>

  <Card title="回退抵扣定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/pricing">
    抵扣会从重试账单中扣除多少，以及响应中在何处显示这一点。
  </Card>

  <Card title="回退抵扣故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/troubleshooting">
    针对缺少令牌、抵扣未生效以及重试可能返回的各种错误的修复方法。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="回退抵扣兑换" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption">
    拒绝响应何时带有抵扣令牌、重试必须匹配哪些内容，以及各模式和平台如何处理它。
  </Card>
</CardGroup>
