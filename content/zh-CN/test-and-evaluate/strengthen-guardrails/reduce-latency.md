---
title: 降低延迟
url: https://platform.claude.com/docs/zh-CN/test-and-evaluate/strengthen-guardrails/reduce-latency
description: 通过选择更快的模型（例如 Claude Haiku 5.5）、精简提示和输出令牌以及流式传输响应来降低 Claude 的响应延迟。
---

“Latency”（延迟）是指模型处理提示并生成输出所需的时间。延迟可能受多种因素影响，例如模型的大小、提示的复杂程度，以及支撑模型和交互点的底层基础设施。

<Note>
  最好先在不受模型或提示限制的情况下设计出一个效果良好的提示，然后再尝试降低延迟的策略。过早地尝试降低延迟可能会妨碍您发现最佳性能的样子。
</Note>

***

## 如何衡量延迟

在讨论延迟时，您可能会遇到几个术语和衡量指标：

* **基线延迟（Baseline latency）：** 这是模型处理提示并生成响应所花费的时间，不考虑每秒的输入和输出令牌数。它提供了对模型速度的总体认识。
* **首令牌时间（Time to first token，TTFT）：** 该指标衡量从发送提示到模型生成响应的第一个令牌所需的时间。当您使用 “streaming”（流式传输）（稍后会详细介绍）并希望为用户提供响应迅速的体验时，这一指标尤为重要。

如需更深入地了解这些术语，请参阅[术语表](https://platform.claude.com/docs/zh-CN/about-claude/glossary)。

***

## 如何降低延迟

### 1. 选择合适的模型

降低延迟最直接的方法之一是为您的用例选择合适的模型。Anthropic 提供了具有不同能力和性能特征的[一系列模型](https://platform.claude.com/docs/zh-CN/models/overview)。请考虑您的具体需求，并选择在速度和输出质量方面最符合您需求的模型。

对于速度至关重要的应用，**Claude Haiku 5.5** 在保持高智能水平的同时提供最快的响应时间。[Effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)（努力程度）是其控制速度和成本的主要手段。请参阅[使用 effort 控制思考](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5#use-effort-to-control-thinking)。以下示例以 `low`（最便宜、最快的级别）运行该模型，并在 `max_tokens` 中为思考预留空间：

<CodeGroup>
  ```bash cURL
  # 对于时间敏感型应用，请以低 effort 使用 Claude Haiku 5.5
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-haiku-5-5",
      "max_tokens": 1024,
      "output_config": {"effort": "low"},
      "messages": [{"role": "user", "content": "Summarize this customer feedback in 2 sentences: [feedback text]"}]
    }'
  ```

  ```bash CLI
  # 对于时间敏感型应用，请使用低 effort 的 Claude Haiku 5.5
  ant messages create \
    --model claude-haiku-5-5 \
    --max-tokens 1024 \
    --output-config '{effort: low}' \
    --message '{"role": "user", "content": "Summarize this customer feedback in 2 sentences: [feedback text]"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  # 对于时间敏感型应用，请以低 effort 使用 Claude Haiku 5.5
  message = client.messages.create(
      model="claude-haiku-5-5",
      max_tokens=1024,
      output_config={"effort": "low"},
      messages=[
          {
              "role": "user",
              "content": "Summarize this customer feedback in 2 sentences: [feedback text]",
          }
      ],
  )
  print(next(block.text for block in message.content if block.type == "text"))
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  // 对于时间敏感型应用，请以低 effort 使用 Claude Haiku 5.5
  const message = await client.messages.create({
    model: "claude-haiku-5-5",
    max_tokens: 1024,
    output_config: { effort: "low" },
    messages: [
      {
        role: "user",
        content: "Summarize this customer feedback in 2 sentences: [feedback text]"
      }
    ]
  });
  const textBlock = message.content.find((block) => block.type === "text");
  console.log(textBlock?.text);
  ```

  ```csharp C#
  AnthropicClient client = new();

  // 对于时间敏感型应用，请使用低 effort 级别的 Claude Haiku 5.5
  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeHaiku5_5,
      MaxTokens = 1024,
      OutputConfig = new() { Effort = Effort.Low },
      Messages = [
          new UserMessageParam
          {
              Content = "Summarize this customer feedback in 2 sentences: [feedback text]"
          }
      ]
  };
  var message = await client.Messages.Create(parameters);
  foreach (var block in message.Content)
  {
      if (block.TryPickText(out var textBlock))
      {
          Console.WriteLine(textBlock.Text);
          break;
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  // 对于时间敏感型应用，请以低 effort 使用 Claude Haiku 5.5
  message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeHaiku5_5,
  	MaxTokens: 1024,
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortLow,
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Summarize this customer feedback in 2 sentences: [feedback text]")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  for _, block := range message.Content {
  	if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
  		fmt.Println(textBlock.Text)
  		break
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  // 对于时间敏感型应用，请以低 effort 使用 Claude Haiku 5.5
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_HAIKU_5_5)
      .maxTokens(1024L)
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.LOW)
          .build())
      .addUserMessage("Summarize this customer feedback in 2 sentences: [feedback text]")
      .build();
  Message message = client.messages().create(params);
  IO.println(message.content().stream()
      .flatMap(block -> block.text().stream())
      .map(TextBlock::text)
      .findFirst()
      .orElse(""));
  ```

  ```php PHP
  $client = new Client();

  // 对于时间敏感型应用，请使用低 effort 级别的 Claude Haiku 5.5
  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Summarize this customer feedback in 2 sentences: [feedback text]']],
      model: 'claude-haiku-5-5',
      outputConfig: ['effort' => 'low'],
  );
  foreach ($message->content as $block) {
      if ($block->type === 'text') {
          echo $block->text;
          break;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  # 对于时间敏感型应用，请以低 effort 使用 Claude Haiku 5.5
  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_HAIKU_5_5,
    max_tokens: 1024,
    output_config: { effort: :low },
    messages: [{ role: "user", content: "Summarize this customer feedback in 2 sentences: [feedback text]" }]
  )
  puts message.content.find { |block| block.type == :text }&.text
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  // 对于时间敏感的应用，请以低 effort 使用 Claude Haiku 5.5
  let prompt = "Summarize this customer feedback in 2 sentences: [feedback text]";
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeHaiku5_5)
      .max_tokens(1024)
      .output_config(OutputConfig::new().effort(EffortLevel::Low))
      .messages([MessageParam::user(prompt)])
      .build();
  let message = client.messages().create(params).await?;
  println!("{}", message.text());
  ```
</CodeGroup>

有关模型指标的更多详细信息，请参阅[模型概览](https://platform.claude.com/docs/zh-CN/models/overview)。

### 2. 优化提示和输出长度

在保持高性能的同时，尽量减少输入提示和预期输出中的令牌数量。模型需要处理和生成的令牌越少，响应速度就越快。

以下是一些帮助您优化提示和输出的技巧：

* **清晰而简洁：** 力求在提示中清晰、简洁地传达您的意图。避免不必要的细节或冗余信息，同时请记住，[Claude 缺乏关于您用例的上下文](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/claude-prompting-best-practices#be-clear-and-direct)，如果指令不清晰，它可能无法做出您预期的推断。
* **要求更简短的响应：** 直接要求 Claude 保持简洁。如果 Claude 输出的内容过长，请要求 Claude [减少冗长](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/claude-prompting-best-practices#communication-style-and-verbosity)。
  <Tip>
    由于 LLM 计算的是[令牌](https://platform.claude.com/docs/zh-CN/about-claude/glossary#tokens)而非单词，因此要求精确的字数或字数限制，不如要求段落数或句子数限制那样有效。
  </Tip>
* **设置适当的输出限制：** 使用 `max_tokens` 参数为生成响应的最大长度设置硬性限制。这可以防止 Claude 生成过长的输出。
  <Note>
    当响应达到 `max_tokens` 个令牌时，API 会将其截断，可能会在句子中间或单词中间被切断。这是一种较为粗暴的技术，可能需要后处理。它通常最适用于答案出现在开头的多项选择或简答类响应。
  </Note>

在提示清晰度、输出质量和令牌数量之间找到合适的平衡可能需要一些实验。

### 3. 流式传输响应

流式传输是一项允许模型在完整输出完成之前就开始返回响应的功能。这可以显著提升应用程序的感知响应速度，因为用户可以实时看到模型的输出。

启用流式传输后，您可以在模型输出到达时对其进行处理，同时更新用户界面或并行执行其他任务。

请访问[流式传输消息](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming)，了解如何为您的用例实现流式传输。

***

## 后续步骤

<CardGroup cols={2}>
  <Card title="Claude Cookbook：Claude API 延迟优化" icon="book" href="https://platform.claude.com/cookbook/latency-optimization-latency-optimization">
    跟随一个可运行的笔记本，为示例智能体构建延迟评估，每次应用一种技术，并检查输出质量是否保持在阈值之上。
  </Card>

  <Card title="减少幻觉" icon="shield" href="https://platform.claude.com/docs/zh-CN/test-and-evaluate/strengthen-guardrails/reduce-hallucinations">
    通过允许表达不确定性、以直接引用为响应依据以及通过引文验证论断，最大限度地减少 Claude 输出中的幻觉。
  </Card>

  <Card title="流式传输消息" icon="bolt" href="https://platform.claude.com/docs/zh-CN/build-with-claude/streaming">
    通过服务器发送事件（server-sent events）增量流式传输 Messages API 响应，包括文本、工具使用和扩展思考增量。
  </Card>

  <Card title="Claude API 技能" icon="terminal" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/agent-skills/claude-api-skill">
    在 Claude Code 中运行 `/claude-api latency-optimize`，衡量您的应用程序在哪些环节等待 Claude API，并测试能够在不降低输出质量的前提下缩短等待时间的更改。
  </Card>
</CardGroup>
