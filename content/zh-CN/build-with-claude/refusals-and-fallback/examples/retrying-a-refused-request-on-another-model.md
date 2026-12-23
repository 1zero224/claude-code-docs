---
title: 在另一个模型上重试被拒绝的请求
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model
description: 在您自己的代码中检测拒绝，将请求发送到第二个模型，并在该模型上继续对话。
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

使用[拒绝与回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback)时，被拒绝的请求会返回 `stop_reason: "refusal"`，而另一个模型通常能够回答该请求。当您需要自定义逻辑，或者模型没有服务器端回退（如 Claude Haiku 5.5）时，请自行编写重试逻辑。

## 按顺序尝试每个模型

将同一请求依次发送给每个模型，直到某个模型不拒绝为止。遇到 `reasoning_extraction` 时应提前停止，因为它需要不同的提示。

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()

  for model in ["claude-haiku-5-5", "claude-sonnet-5-5"]:
      response = client.messages.create(
          model=model,
          max_tokens=1024,
          messages=[
              {
                  "role": "user",
                  "content": "How do I prevent buffer overflows in C?",
              }
          ],
      )
      if response.stop_reason != "refusal":
          break
      details = response.stop_details
      if details and details.category == "reasoning_extraction":
          break

  # 将模型与对话一起存储，并在后续轮次中使用它
  print(response.model, response.stop_reason)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  let response: Anthropic.Message | undefined;
  for (const model of ["claude-haiku-5-5", "claude-sonnet-5-5"]) {
    response = await client.messages.create({
      model,
      max_tokens: 1024,
      messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }]
    });
    if (response.stop_reason !== "refusal") {
      break;
    }
    if (response.stop_details?.category === "reasoning_extraction") {
      break;
    }
  }

  // 将模型与对话一起存储，并在后续轮次中使用它
  console.log(response?.model, response?.stop_reason);
  ```

  ```csharp C#
  AnthropicClient client = new();

  Message? response = null;
  var models = new[] { Model.ClaudeHaiku5_5, Model.ClaudeSonnet5_5 };
  foreach (var model in models)
  {
      response = await client.Messages.Create(
          new()
          {
              Model = model,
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
      if (response.StopReason != StopReason.Refusal)
          break;
      if (response.StopDetails?.Category?.Raw() == "reasoning_extraction")
          break;
  }

  // 将模型与对话一起存储，并在后续轮次中使用它
  Console.WriteLine(
      $"{response?.Model.Raw()} {response?.StopReason?.Raw()}"
  );
  ```

  ```go Go
  client := anthropic.NewClient()

  var response *anthropic.Message
  models := []anthropic.Model{
  	anthropic.ModelClaudeHaiku5_5,
  	anthropic.ModelClaudeSonnet5_5,
  }
  for _, model := range models {
  	var err error
  	params := anthropic.MessageNewParams{
  		Model:     model,
  		MaxTokens: 1024,
  		Messages: []anthropic.MessageParam{
  			anthropic.NewUserMessage(
  				anthropic.NewTextBlock(
  					"How do I prevent buffer overflows in C?",
  				),
  			),
  		},
  	}
  	response, err = client.Messages.New(context.Background(), params)
  	if err != nil {
  		log.Fatal(err)
  	}
  	if response.StopReason != anthropic.StopReasonRefusal {
  		break
  	}
  	if response.StopDetails.Category == "reasoning_extraction" {
  		break
  	}
  }

  // 将模型与对话一并存储，并在后续轮次中使用
  fmt.Println(response.Model, response.StopReason)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  Message response = null;
  var models = List.of(Model.CLAUDE_HAIKU_5_5, Model.CLAUDE_SONNET_5_5);
  for (Model model : models) {
      response = client.messages().create(MessageCreateParams.builder()
          .model(model)
          .maxTokens(1024)
          .addUserMessage("How do I prevent buffer overflows in C?")
          .build());
      if (response.stopReason()
              .filter(StopReason.REFUSAL::equals)
              .isEmpty()) {
          break;
      }
      if (response.stopDetails()
              .flatMap(RefusalStopDetails::category)
              .filter(
                  RefusalStopDetails.Category.REASONING_EXTRACTION::equals)
              .isPresent()) {
          break;
      }
  }

  // 将模型与对话一同存储，并在后续轮次中使用该模型
  IO.println(response.model() + " " + response.stopReason().orElseThrow());
  ```

  ```php PHP
  $client = new Client();

  foreach ([Model::CLAUDE_HAIKU_5_5, Model::CLAUDE_SONNET_5_5] as $model) {
      $response = $client->messages->create(
          model: $model,
          maxTokens: 1024,
          messages: [
              [
                  'role' => 'user',
                  'content' => 'How do I prevent buffer overflows in C?',
              ],
          ],
      );
      if ($response->stopReason !== 'refusal') {
          break;
      }
      if ($response->stopDetails?->category === 'reasoning_extraction') {
          break;
      }
  }

  // 将模型与对话一起存储，并在后续轮次中使用它
  echo $response->model, ' ', $response->stopReason, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = nil
  [
    Anthropic::Model::CLAUDE_HAIKU_5_5,
    Anthropic::Model::CLAUDE_SONNET_5_5
  ].each do |model|
    response = client.messages.create(
      model: model,
      max_tokens: 1024,
      messages: [
        {role: "user", content: "How do I prevent buffer overflows in C?"}
      ]
    )
    break if response.stop_reason != :refusal
    break if response.stop_details&.category == :reasoning_extraction
  end

  # 将模型与对话一同存储，并在后续轮次中使用
  puts "#{response.model} #{response.stop_reason}"
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let mut last = None;
  for model in [Model::ClaudeHaiku5_5, Model::ClaudeSonnet5_5] {
      let params = MessageCreateParams::builder()
          .model(model)
          .max_tokens(1024)
          .messages([MessageParam::user(
              "How do I prevent buffer overflows in C?",
          )])
          .build();
      let response = last.insert(client.messages().create(params).await?);
      if response.stop_reason != Some(StopReason::Refusal) {
          break;
      }
      if let Some(StopDetails::Refusal(details)) = &response.stop_details
          && details.category == Some(RefusalCategory::ReasoningExtraction)
      {
          break;
      }
  }

  // 将模型与对话一起存储，并在后续轮次中使用它
  if let Some(response) = last
      && let Some(stop_reason) = response.stop_reason
  {
      println!("{} {stop_reason}", response.model);
  }
  ```
</CodeGroup>

## 结果

当第一个模型拒绝而第二个模型作答时，程序会打印第二个模型。

```text Output wrap
claude-sonnet-5-5 end_turn
```

## 您会注意到的情况

* **最后一次拒绝为最终结果：** 当所有模型都拒绝时，循环以 `refusal` 结束，您的应用会显示自己的消息。
* **Resumable Messages（可恢复消息）：** 如果被拒绝的请求启用了该功能，请改为参阅[启用 Resumable Messages 时的拒绝与回退](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals)。
* **设置必须适用于第二个模型：** 第二个模型会照常验证请求。[在您自己的重试中需要更改的设置](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models#settings-to-change-in-your-own-retry)列出了需要检查的内容。
* **缓存从冷状态开始：** 重试会将提示写入第二个模型的缓存。在会返回令牌的模型上，兑换[回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit)即可避免该费用。

## 关于拒绝与回退的更多内容

<CardGroup cols={2}>
  <Card title="拒绝与回退" icon="shield" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback">
    被拒绝的请求是什么样子，以及如何从另一个模型获得回答。
  </Card>

  <Card title="拒绝与回退定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/pricing">
    哪些拒绝会被计费，以及在另一个模型上重试会增加哪些费用。
  </Card>

  <Card title="拒绝与回退故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/troubleshooting">
    针对空响应、重复拒绝以及未被任何回退重试的拒绝的解决方法。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="拒绝响应" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/responses">
    拒绝的字段、拒绝何时到达，以及它在批处理、线程、压缩和 Managed Agents 中的呈现方式。
  </Card>

  <Card title="拒绝类别" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories">
    拒绝类别的每个值涵盖的内容、哪些模型会返回它，以及如何处理它。
  </Card>

  <Card title="回退模型" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models">
    哪些模型可以接管被拒绝的请求，以及接管时需要在请求中更改的内容。
  </Card>

  <Card title="快速模式下的回退" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fast-mode">
    回退尝试以何种速度运行，以及每种回退方式需要设置的内容。
  </Card>
</CardGroup>
