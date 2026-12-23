---
title: 思考
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking
description: 让 Claude 在回答之前对问题进行推理，并选择您能看到多少推理内容。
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

**API 支持**：用法因产品而异。

* **Messages API**：默认开启。在接受该值的模型上，`thinking: {"type": "disabled"}` 会将其关闭。在默认关闭的模型上，设置 `thinking` 即可将其开启。
* **Managed Agents**：始终开启。由 Managed Agents 设置思考配置；智能体定义中没有 `thinking` 字段。

让 Claude 帮助您使用本页

添加到我的项目:

```text
/claude-api 按照 https://platform.claude.com/docs/zh-CN/build-with-claude/thinking 的描述，在此项目中正确处理思考块
```

Explain it:

```text
阅读 https://platform.claude.com/docs/zh-CN/build-with-claude/thinking 并解释什么是思考，以及它将如何帮助我的应用
```

“Thinking”（思考）让 Claude 在回答之前先梳理问题，就像人使用草稿纸一样。Claude 会判断每个请求需要多少思考，并将这部分工作与答案分开。包含多个步骤的任务（例如调试、分析和智能体工作）从中获益最多。

## 何时调整思考

在以下情况下调整思考：

* 想了解 Claude 是如何得出答案的
* 对难题得到的回答流于表面
* 为超出常规请求所需的推理付费
* 运行较长的智能体任务，而用户无法了解正在发生什么

默认情况下，Claude 会在请求需要时进行思考，而响应中不包含该思考的文本。当您只展示答案，且答案的质量和成本满足您的需求时，请保留默认设置。如果您希望更快地写出相同的响应，请使用[快速模式](https://platform.claude.com/docs/zh-CN/build-with-claude/fast-mode)。

## 思考的作用

Claude 一次写出一个令牌来生成响应，一个令牌是一个词或词的一部分。没有思考时，最先写出的词就已经是答案。Claude 没有余地先检验想法或发现错误。

思考为 Claude 提供了这样的余地。在回答之前，Claude 会重述问题、尝试不同方法、检查结果，并放弃站不住脚的路径。然后，它根据这些工作写出答案。思考不会增加事实：Claude 仍然基于您的提示、工具结果和它的训练来工作。

![对话：Claude 在思考块中比较两种顺序，然后在单独的块中给出答案](https://platform.claude.com/docs/zh-CN/images/thinking-conversation.svg)

一段由三部分组成的对话。用户询问一件 $120 的夹克在 8% 税率下，应先使用 25% 折扣还是 $15 优惠券。在思考块中，Claude 计算两种顺序：先打折得到 $75.00，先用优惠券得到 $78.75。然后，Claude 在单独的块中回答：先打折，支付 $81.00。

思考量会根据请求进行调整。使用[自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive)时，对于单一事实的问题，Claude 思考很少或根本不思考；而对于棘手的 bug，则会深入思考。当 Claude 使用工具时，它还可以在每个结果之后进行思考，这就是[交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/interleaved)。

思考以思考块的形式返回，位于答案之前。一个块包含摘要或不包含文本，从不包含原始思考。它还包含一个签名，即完整思考的加密副本，Claude 可以在后续轮次中继续使用它。

## 获取带思考的响应

将 `thinking` 设置为 `{"type": "adaptive"}`，并按块类型读取响应，因为第一个块并不总是答案。思考计入 `max_tokens`，因此请为两者都留出空间。

<CodeGroup>
  ```bash cURL wrap
  # 令牌来自 ant auth login。工作负载或密钥持有者会发送自己的凭据。
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "thinking": {"type": "adaptive"},
      "messages": [{
        "role": "user",
        "content": "A $120 jacket is 25% off, and I have a $15 coupon. Sales tax is 8%. Which should the store apply first for the lowest total, and what do I pay?"
      }]
    }'
  ```

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 16000
  thinking:
    type: adaptive
  messages:
    - role: user
      content: >-
        A $120 jacket is 25% off, and I have a $15 coupon. Sales
        tax is 8%. Which should the store apply first for the
        lowest total, and what do I pay?
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  prompt = (
      "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      "tax is 8%. Which should the store apply first for the "
      "lowest total, and what do I pay?"
  )

  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive"},
      messages=[{"role": "user", "content": prompt}],
  )

  for block in response.content:
      if block.type == "text":
          print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const prompt =
    "A $120 jacket is 25% off, and I have a $15 coupon. Sales " +
    "tax is 8%. Which should the store apply first for the " +
    "lowest total, and what do I pay?";

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive" },
    messages: [{ role: "user", content: prompt }]
  });

  for (const block of response.content) {
    if (block.type === "text") {
      console.log(block.text);
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var prompt =
      "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      + "tax is 8%. Which should the store apply first for the "
      + "lowest total, and what do I pay?";

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive(),
      Messages = [new UserMessageParam { Content = prompt }],
  });

  foreach (var block in response.Content)
  {
      if (block.TryPickText(out var text))
      {
          Console.WriteLine(text.Text);
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  prompt := "A $120 jacket is 25% off, and I have a $15 coupon. Sales " +
  	"tax is 8%. Which should the store apply first for the " +
  	"lowest total, and what do I pay?"

  params := anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
  	},
  }
  response, err := client.Messages.New(context.Background(), params)
  if err != nil {
  	log.Fatal(err)
  }

  for _, block := range response.Content {
  	if text, ok := block.AsAny().(anthropic.TextBlock); ok {
  		fmt.Println(text.Text)
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  String prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      + "tax is 8%. Which should the store apply first for the "
      + "lowest total, and what do I pay?";

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder().build())
      .addUserMessage(prompt)
      .build();

  Message response = client.messages().create(params);

  for (var block : response.content()) {
      block.text().ifPresent(text -> IO.println(text.text()));
  }
  ```

  ```php PHP
  $client = new Client();

  $prompt = 'A $120 jacket is 25% off, and I have a $15 coupon. Sales '
      . 'tax is 8%. Which should the store apply first for the '
      . 'lowest total, and what do I pay?';

  $response = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive'],
      messages: [['role' => 'user', 'content' => $prompt]],
  );

  foreach ($response->content as $block) {
      if ($block instanceof \Anthropic\Messages\TextBlock) {
          echo $block->text, PHP_EOL;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales " \
    "tax is 8%. Which should the store apply first for the " \
    "lowest total, and what do I pay?"

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16_000,
    thinking: {type: :adaptive},
    messages: [{role: "user", content: prompt}]
  )

  response.content.each do |block|
    puts block.text if block.is_a?(Anthropic::Models::TextBlock)
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales \
      tax is 8%. Which should the store apply first for the \
      lowest total, and what do I pay?";

  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(16_000)
      .messages([MessageParam::user(prompt)])
      .thinking(ThinkingConfigAdaptive::new())
      .build();
  let response = client.messages().create(params).await?;

  // text() 会拼接文本块，并跳过其他类型的块
  println!("{}", response.text());
  ```
</CodeGroup>

```json Response wrap
{
  "content": [
    {
      "type": "thinking",
      "thinking": "",
      "signature": "EosnCkYICxIMMb3LzNrMu..."
    },
    {
      "type": "text",
      "text": "**Apply the 25% discount first, then the $15 coupon.** You'll pay **$81.00**. ..."
    }
  ]
}
```

该思考块有签名但没有文本，因为文本默认是隐藏的。

## 显示思考摘要

将 `display` 设置为 `"summarized"`，即可在每个思考块中填入可读的摘要。您可以使用摘要向用户展示 Claude 的推理，或调试提示。无论是否使用摘要，成本都相同。

<CodeGroup>
  ```bash cURL wrap
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "thinking": {"type": "adaptive", "display": "summarized"},
      "messages": [{
        "role": "user",
        "content": "A $120 jacket is 25% off, and I have a $15 coupon. Sales tax is 8%. Which should the store apply first for the lowest total, and what do I pay?"
      }]
    }'
  ```

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 16000
  thinking:
    type: adaptive
    display: summarized
  messages:
    - role: user
      content: >-
        A $120 jacket is 25% off, and I have a $15 coupon. Sales
        tax is 8%. Which should the store apply first for the
        lowest total, and what do I pay?
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  prompt = (
      "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      "tax is 8%. Which should the store apply first for the "
      "lowest total, and what do I pay?"
  )

  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive", "display": "summarized"},
      messages=[{"role": "user", "content": prompt}],
  )

  for block in response.content:
      match block.type:
          case "thinking":
              print(f"Thinking: {block.thinking}\n")
          case "text":
              print(f"Answer: {block.text}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const prompt =
    "A $120 jacket is 25% off, and I have a $15 coupon. Sales " +
    "tax is 8%. Which should the store apply first for the " +
    "lowest total, and what do I pay?";

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive", display: "summarized" },
    messages: [{ role: "user", content: prompt }]
  });

  for (const block of response.content) {
    switch (block.type) {
      case "thinking":
        console.log(`Thinking: ${block.thinking}\n`);
        break;
      case "text":
        console.log(`Answer: ${block.text}`);
        break;
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var prompt =
      "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      + "tax is 8%. Which should the store apply first for the "
      + "lowest total, and what do I pay?";

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive { Display = Display.Summarized },
      Messages = [new UserMessageParam { Content = prompt }],
  });

  foreach (var block in response.Content)
  {
      if (block.TryPickThinking(out var thinking))
      {
          Console.WriteLine($"Thinking: {thinking.Thinking}\n");
      }
      else if (block.TryPickText(out var text))
      {
          Console.WriteLine($"Answer: {text.Text}");
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  prompt := "A $120 jacket is 25% off, and I have a $15 coupon. Sales " +
  	"tax is 8%. Which should the store apply first for the " +
  	"lowest total, and what do I pay?"

  params := anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{
  			Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  		},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
  	},
  }
  response, err := client.Messages.New(context.Background(), params)
  if err != nil {
  	log.Fatal(err)
  }

  for _, block := range response.Content {
  	switch block := block.AsAny().(type) {
  	case anthropic.ThinkingBlock:
  		fmt.Printf("Thinking: %s\n\n", block.Thinking)
  	case anthropic.TextBlock:
  		fmt.Printf("Answer: %s\n", block.Text)
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  String prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
      + "tax is 8%. Which should the store apply first for the "
      + "lowest total, and what do I pay?";

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder()
          .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
          .build())
      .addUserMessage(prompt)
      .build();

  Message response = client.messages().create(params);

  for (var block : response.content()) {
      block.thinking().ifPresent(thinking ->
          IO.println("Thinking: " + thinking.thinking() + "\n"));
      block.text().ifPresent(text -> IO.println("Answer: " + text.text()));
  }
  ```

  ```php PHP
  $client = new Client();

  $prompt = 'A $120 jacket is 25% off, and I have a $15 coupon. Sales '
      . 'tax is 8%. Which should the store apply first for the '
      . 'lowest total, and what do I pay?';

  $response = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive', 'display' => 'summarized'],
      messages: [['role' => 'user', 'content' => $prompt]],
  );

  foreach ($response->content as $block) {
      switch (true) {
          case $block instanceof \Anthropic\Messages\ThinkingBlock:
              echo "Thinking: {$block->thinking}\n\n";
              break;
          case $block instanceof \Anthropic\Messages\TextBlock:
              echo "Answer: {$block->text}\n";
              break;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales " \
    "tax is 8%. Which should the store apply first for the " \
    "lowest total, and what do I pay?"

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16_000,
    thinking: {type: :adaptive, display: :summarized},
    messages: [{role: "user", content: prompt}]
  )

  response.content.each do |block|
    case block
    when Anthropic::Models::ThinkingBlock
      puts "Thinking: #{block.thinking}\n\n"
    when Anthropic::Models::TextBlock
      puts "Answer: #{block.text}"
    end
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let prompt = "A $120 jacket is 25% off, and I have a $15 coupon. Sales \
      tax is 8%. Which should the store apply first for the \
      lowest total, and what do I pay?";

  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(16_000)
      .messages([MessageParam::user(prompt)])
      .thinking(ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized))
      .build();
  let response = client.messages().create(params).await?;

  for block in &response.content {
      match block {
          ContentBlock::Thinking(block) => {
              println!("Thinking: {}\n", block.thinking)
          }
          ContentBlock::Text(block) => println!("Answer: {}", block.text),
          _ => {}
      }
  }
  ```
</CodeGroup>

要在流中显示摘要，请参阅[流式传输思考摘要](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/streaming-thinking-summaries)。在 Claude Opus 5.6 和 Claude Sonnet 5.6 上，摘要会[在推理结束后到达](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream)。要在 Claude 思考时显示简短的状态行，请使用[思考标题](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/titles)。

## 调整 Claude 的思考量

调整 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 以改变 Claude 思考的频率和深度。当答案流于表面时提高 effort，当常规请求成本过高或耗时过长时降低 effort。对于单个困难或常规的轮次，请[通过提示引导思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive#steer-thinking-from-the-prompt)。

## 继续对话

将整个响应（包括思考块）添加到 `messages` 中，以便 Claude 保留其先前的推理。原样发送这些块，即使是空块也一样。当您返回工具结果时，这些块是必需的，具体规则请参阅[思考与工具使用](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/tool-use)。

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()

  messages: list[MessageParam] = [
      {
          "role": "user",
          "content": "A $120 jacket is 25% off, and I have a $15 coupon. "
          "Sales tax is 8%. Which should the store apply first for "
          "the lowest total, and what do I pay?",
      }
  ]

  first = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive"},
      messages=messages,
  )

  messages.append({"role": "assistant", "content": first.content})
  messages.append({"role": "user", "content": "What if the coupon is $30?"})

  second = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive"},
      messages=messages,
  )

  for block in second.content:
      if block.type == "text":
          print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const messages: Anthropic.MessageParam[] = [
    {
      role: "user",
      content:
        "A $120 jacket is 25% off, and I have a $15 coupon. " +
        "Sales tax is 8%. Which should the store apply first for " +
        "the lowest total, and what do I pay?"
    }
  ];

  const first = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive" },
    messages
  });

  messages.push({ role: "assistant", content: first.content });
  messages.push({ role: "user", content: "What if the coupon is $30?" });

  const second = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive" },
    messages
  });

  for (const block of second.content) {
    if (block.type === "text") {
      console.log(block.text);
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  List<MessageParam> messages =
  [
      new UserMessageParam
      {
          Content = "A $120 jacket is 25% off, and I have a $15 coupon. "
              + "Sales tax is 8%. Which should the store apply first for "
              + "the lowest total, and what do I pay?",
      },
  ];

  Task<Message> Send() => client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive(),
      Messages = messages,
  });

  var first = await Send();

  messages.Add(new AssistantMessageParam
  {
      Content = first.Content
          .Select(block => new ContentBlockParam(block.Json))
          .ToList(),
  });
  messages.Add(new UserMessageParam { Content = "What if the coupon is $30?" });

  var second = await Send();

  foreach (var block in second.Content)
  {
      if (block.TryPickText(out var text))
      {
          Console.WriteLine(text.Text);
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  prompt := "A $120 jacket is 25% off, and I have a $15 coupon. " +
  	"Sales tax is 8%. Which should the store apply first for " +
  	"the lowest total, and what do I pay?"

  params := anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
  	},
  }

  first, err := client.Messages.New(context.Background(), params)
  if err != nil {
  	log.Fatal(err)
  }

  params.Messages = append(params.Messages,
  	first.ToParam(),
  	anthropic.NewUserMessage(
  		anthropic.NewTextBlock("What if the coupon is $30?"),
  	),
  )

  second, err := client.Messages.New(context.Background(), params)
  if err != nil {
  	log.Fatal(err)
  }

  for _, block := range second.Content {
  	if text, ok := block.AsAny().(anthropic.TextBlock); ok {
  		fmt.Println(text.Text)
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams.Builder params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder().build())
      .addUserMessage("A $120 jacket is 25% off, and I have a $15 coupon. "
          + "Sales tax is 8%. Which should the store apply first for "
          + "the lowest total, and what do I pay?");

  Message first = client.messages().create(params.build());

  params.addMessage(first);
  params.addUserMessage("What if the coupon is $30?");

  Message second = client.messages().create(params.build());

  for (var block : second.content()) {
      block.text().ifPresent(text -> IO.println(text.text()));
  }
  ```

  ```php PHP
  $client = new Client();

  $messages = [
      [
          'role' => 'user',
          'content' => 'A $120 jacket is 25% off, and I have a $15 coupon. '
              . 'Sales tax is 8%. Which should the store apply first for '
              . 'the lowest total, and what do I pay?',
      ],
  ];

  $first = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive'],
      messages: $messages,
  );

  $messages[] = AssistantMessageParam::fromArray(['content' => $first->content]);
  $messages[] = ['role' => 'user', 'content' => 'What if the coupon is $30?'];

  $second = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive'],
      messages: $messages,
  );

  foreach ($second->content as $block) {
      if ($block instanceof \Anthropic\Messages\TextBlock) {
          echo $block->text, PHP_EOL;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  messages = [
    {
      role: "user",
      content: "A $120 jacket is 25% off, and I have a $15 coupon. " \
        "Sales tax is 8%. Which should the store apply first for " \
        "the lowest total, and what do I pay?"
    }
  ]

  first = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16_000,
    thinking: {type: :adaptive},
    messages: messages
  )

  messages << {role: "assistant", content: first.content}
  messages << {role: "user", content: "What if the coupon is $30?"}

  second = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16_000,
    thinking: {type: :adaptive},
    messages: messages
  )

  second.content.each do |block|
    puts block.text if block.is_a?(Anthropic::Models::TextBlock)
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let prompt = "A $120 jacket is 25% off, and I have a $15 coupon. \
      Sales tax is 8%. Which should the store apply first for \
      the lowest total, and what do I pay?";

  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(16_000)
      .messages([MessageParam::user(prompt)])
      .thinking(ThinkingConfigAdaptive::new())
      .build();
  let first = client.messages().create(&params).await?;

  let params = params
      .add_message(first)
      .add_message(MessageParam::user("What if the coupon is $30?"));
  let second = client.messages().create(params).await?;

  println!("{}", second.text());
  ```
</CodeGroup>

## 在工具使用期间显示进度

将[进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates)显示为状态行，同时保持推理隐藏。进度更新是 Claude 在工具调用之间编写的简短说明，介绍它发现了什么以及接下来要做什么。

## Managed Agents

在 Managed Agents 中，思考始终开启，并且智能体没有 `thinking` 字段。在智能体的模型上设置 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 以进行调整。会话通过 `agent.thinking` 事件报告思考，该事件是[会话事件](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming)之一。该事件不包含文本。

## 注意事项

* **成本：** 无论您是否看到思考，所有思考都按输出令牌计费。[思考定价](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/pricing)介绍了如何衡量和限制思考成本。
* **被截断的答案：** 较长的思考可能在答案开始之前就用完全部 `max_tokens`。请提高该限制或降低 effort。[Resumable Messages](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption)让 Claude 可以在另一个请求中继续相同的推理。
* **上下文：** 之前的思考块会保留在对话中并计为输入。[思考块清除](https://platform.claude.com/docs/zh-CN/build-with-claude/context-editing#thinking-block-clearing)可以释放这部分空间。
* **缓存：** 在请求之间更改思考类型会导致缓存的消息未命中。[思考上下文与缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/context-and-caching)列出了每种更改会使哪些内容失效。
* **编辑过的历史：** 更改系统提示、工具或之前的消息可能会使后续的思考块失效。[保留思考](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking)说明了哪些编辑是安全的。
* **冲突：** 强制工具调用或预填充会跳过思考或返回错误。思考配置中的[其他请求字段](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#other-request-fields)列出了每个字段的行为。
* **特殊情况：** [扩展思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking)使用固定的令牌预算，已被弃用，适用于较早的模型。少数模型允许您[关闭思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/turn-off)，但降低 effort 是更好的第一步。

## 更多关于思考的内容

<CardGroup cols={2}>
  <Card title="定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/pricing">
    思考令牌如何计费、响应在何处报告它们，以及如何限制思考的成本。
  </Card>

  <Card title="故障排查" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting">
    修复思考块为空或缺失、答案被截断、缓存命中丢失以及与思考块相关的错误。
  </Card>

  <Card title="常见问题" icon="help" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/faq">
    关于思考显示什么、成本多少以及需要存储和传回什么的简短解答。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="思考配置" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration">
    `thinking` 字段、每个模型如何处理每个值、display 默认值，以及使用思考时适用的限制。
  </Card>

  <Card title="思考块" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks">
    响应中的思考块和已隐去的思考块、它们的摘要和签名、它们如何流式传输，以及如何传回它们。
  </Card>

  <Card title="思考与工具使用" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/tool-use">
    思考在工具循环中的工作方式，包括需要传回的块、轮次中的更改、工具选择以及思考出现的位置。
  </Card>

  <Card title="思考上下文与缓存" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/context-and-caching">
    每个模型保留哪些之前的思考块、思考如何计入上下文窗口，以及哪些操作会使提示缓存失效。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="流式传输思考摘要" icon="lightbulb" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/streaming-thinking-summaries">
    在 Claude 的思考摘要到达时即时显示，然后显示答案。
  </Card>

  <Card title="构建跨工具调用进行思考的智能体" icon="graduation-cap" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/think-with-tools-across-turns">
    构建一个小型库存智能体，它在工具调用之间进行推理，并将推理从一个轮次保留到下一个轮次。
  </Card>
</CardGroup>

## 了解更多

<CardGroup cols={2}>
  <Card title="使用思考块" icon="book" href="https://platform.claude.com/cookbook/extended-thinking-extended-thinking">
    使用自适应思考，读取和流式传输 Claude 的推理，并统计其消耗的令牌。
  </Card>

  <Card title="结合工具使用思考" icon="book" href="https://platform.claude.com/cookbook/extended-thinking-extended-thinking-with-tool-use">
    将自适应思考与一个或多个工具调用结合使用，并正确传回思考块。
  </Card>
</CardGroup>

## 相关主题

<CardGroup cols={2}>
  <Card title="Effort" icon="sliders" href="https://platform.claude.com/docs/zh-CN/build-with-claude/effort">
    控制 Claude 在响应上花费的令牌数量，并在同一模型上在深度与速度和成本之间进行权衡。
  </Card>

  <Card title="保留思考" icon="stack" href="https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking">
    决定 Claude 能否使用您从之前轮次传回的思考块的检查。
  </Card>
</CardGroup>

## 可用性

思考在所有模型上可用，并具备零数据保留和HIPAA 就绪资格。

### API 支持

* **[Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages)**：默认开启。在接受该值的模型上，`thinking: {"type": "disabled"}` 会将其关闭。在默认关闭的模型上，设置 `thinking` 即可将其开启。
* **[Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)**：始终开启。由 Managed Agents 设置思考配置；智能体定义中没有 `thinking` 字段。

#### Claude API、[Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | [所有模型](https://platform.claude.com/docs/zh-CN/models/overview) |
| [Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) | 可用 | 所有模型 |

#### [Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)、[Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)、[Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)、[Microsoft Foundry](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | 所有模型 |

### 数据处理

[数据处理概览](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#feature-eligibility)

| 项目 | 零数据保留 | HIPAA |
| ----- | ----- | ----- |
| 状态 | 具备资格（[涵盖的模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) 受限制） | 具备资格 |
| 详细信息 | — | 思考标题不具备 HIPAA 资格。来自已启用 HIPAA 的组织且发送 `thinking-display-titles-2026-12-01` beta 标头的请求会返回 400 错误。 |

适用的端点：

* `/v1/messages` 使用 `thinking`

有关每个模型的默认值和接受的值，请参阅[思考配置](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration)。
