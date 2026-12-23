---
title: 使用 Messages API
url: https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages
description: Messages API 的请求模式：基本请求、多轮对话、对话中途的系统消息、预填充及其替代方案，以及图像。
featureMetadata:
  status: stable
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). 用于生成 Claude 响应的标准 API 调用。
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

本页介绍[基本请求](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages#basic-request-and-response)、[多轮对话](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages#multiple-conversational-turns)、[对话中途的系统消息](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages#system-role-in-messages)、[预填充响应](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages#putting-words-in-claudes-mouth)、[预填充的替代方案](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages#alternatives-to-a-prefill)以及[请求中的图像](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages#vision)。

Anthropic 提供两种使用 Claude 进行构建的方式，每种方式适用于不同的使用场景：

|  | Messages API | Claude Managed Agents |
| ----- | ----- | ----- |
| **它是什么** | 直接的模型提示访问 | 预构建、可配置的智能体框架，运行在托管基础设施中 |
| **最适合** | 自定义智能体循环和细粒度控制 | 长时间运行的任务和异步工作 |

有关完整的 API 规范，请参阅 [Messages API 参考](https://platform.claude.com/docs/zh-CN/api/messages/create)。如需了解托管的智能体框架，请参阅 [Claude Managed Agents 概述](https://platform.claude.com/docs/zh-CN/managed-agents/overview)。

## 基本请求和响应

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [
        {"role": "user", "content": "Hello, Claude"}
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello, Claude"}'
  ```

  ```python Python
  message = anthropic.Anthropic().messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
  )
  print(message)
  ```

  ```typescript TypeScript
  const anthropic = new Anthropic();

  const message = await anthropic.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }]
  });
  console.log(message);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello, Claude" }]
  };
  var message = await client.Messages.Create(parameters);
  Console.WriteLine(message);
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, Claude")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response.RawJSON())
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024L)
      .addUserMessage("Hello, Claude")
      .build();

  Message response = client.messages().create(params);
  System.out.println(response);
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
      model: Model::CLAUDE_OPUS_5_6,
  );
  echo json_encode($message, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [
      { role: "user", content: "Hello, Claude" }
    ]
  )
  puts message
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let params = MessageCreateParams::new(
      Model::ClaudeOpus5_6,
      [MessageParam::user("Hello, Claude")],
      1024, // max_tokens
  );
  let message = client.messages().create(params).await?;
  println!("{message:#?}");
  ```
</CodeGroup>

```json Output
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "Hello!"
    }
  ],
  "model": "claude-opus-5-6",
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 12,
    "output_tokens": 6
  }
}
```

在所有模型上，拒绝响应（`stop_reason: "refusal"`）还包含一个 `stop_details` 对象，用于标识触发拒绝的策略类别。有关字段参考，请参阅[拒绝响应](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/responses)；有关示例处理代码，请参阅[拒绝与回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback#what-to-do)。

请省略 `temperature`、`top_p` 和 `top_k`，改为通过提示来引导 Claude。从 [API 版本 `2026-10-21`](https://platform.claude.com/docs/zh-CN/api/migration-2026-10-21#sampling-parameters) 开始，发送其中任何一个参数都会在所有模型上返回 400 错误。在更早的版本中，Claude 4.7 及更高版本的模型以及 Claude Mythos Preview [可能会返回 400 错误](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#sampling-parameters)。

## 多轮对话

默认情况下，Messages API 是无状态的，因此您需要在每个请求中发送完整的对话历史。要继续对话，请将响应的 `content` 作为 `assistant` 消息添加到 `messages` 中。请保持其不变：它可能包含 `thinking` 和 `tool_use` 块，而在工具使用期间，这些块必须按原样传回。然后，添加下一条 `user` 消息。

较早的 `assistant` 消息不一定来自 Claude。您可以自己编写它们，如以下示例所示。在请求中，`content` 可以是字符串或块数组。响应中包含一个块数组。最后一条消息是一种特殊情况：请参阅[预填充 Claude 的响应](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages#putting-words-in-claudes-mouth)。

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [
        {"role": "user", "content": "Hello, Claude"},
        {"role": "assistant", "content": "Hello!"},
        {"role": "user", "content": "Can you describe LLMs to me?"}
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello, Claude"}' \
    --message '{role: assistant, content: "Hello!"}' \
    --message '{role: user, content: "Can you describe LLMs to me?"}'
  ```

  ```python Python
  message = anthropic.Anthropic().messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[
          {"role": "user", "content": "Hello, Claude"},
          {"role": "assistant", "content": "Hello!"},
          {"role": "user", "content": "Can you describe LLMs to me?"},
      ],
  )
  print(message)
  ```

  ```typescript TypeScript
  const anthropic = new Anthropic();

  const message = await anthropic.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [
      { role: "user", content: "Hello, Claude" },
      { role: "assistant", content: "Hello!" },
      { role: "user", content: "Can you describe LLMs to me?" }
    ]
  });
  console.log(message);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages =
      [
          new UserMessageParam { Content = "Hello, Claude" },
          new AssistantMessageParam { Content = "Hello!" },
          new UserMessageParam { Content = "Can you describe LLMs to me?" }
      ]
  };

  var message = await client.Messages.Create(parameters);
  Console.WriteLine(message);
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, Claude")),
  		anthropic.NewAssistantMessage(anthropic.NewTextBlock("Hello!")),
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Can you describe LLMs to me?")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response.RawJSON())
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024L)
      .addUserMessage("Hello, Claude")
      .addAssistantMessage("Hello!")
      .addUserMessage("Can you describe LLMs to me?")
      .build();

  Message response = client.messages().create(params);
  System.out.println(response);
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [
          ['role' => 'user', 'content' => 'Hello, Claude'],
          ['role' => 'assistant', 'content' => 'Hello!'],
          ['role' => 'user', 'content' => 'Can you describe LLMs to me?'],
      ],
      model: Model::CLAUDE_OPUS_5_6,
  );

  echo json_encode($message, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [
      { role: "user", content: "Hello, Claude" },
      { role: "assistant", content: "Hello!" },
      { role: "user", content: "Can you describe LLMs to me?" }
    ]
  )
  puts message
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let messages = [
      MessageParam::user("Hello, Claude"),
      MessageParam::assistant("Hello!"),
      MessageParam::user("Can you describe LLMs to me?"),
  ];
  let params = MessageCreateParams::new(Model::ClaudeOpus5_6, messages, 1024);
  let message = client.messages().create(params).await?;
  println!("{message:#?}");
  ```
</CodeGroup>

```json Output
{
  "id": "msg_018gCsTGsXkYJVqYPxTgDHBU",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "Sure, I'd be happy to provide..."
    }
  ],
  "model": "claude-opus-5-6",
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 30,
    "output_tokens": 309
  }
}
```

借助目前处于 beta 阶段的[消息线程](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads)，API 可以将对话保留下来，这样之后的每个请求只需发送新消息。线程是尽力而为且短暂存在的，因此您的应用程序仍需保留完整的对话。请按照线程会在 API 存储的最后一个响应之后 5 分钟过期来进行规划。API 会在每个线程最后一次使用后不超过 1 小时内将其删除（请参阅[线程的持续时间](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#lifetime)）。

### 消息中的 system 角色

系统指令的放置位置取决于它应从何时开始生效：

* **从第一轮开始：** 使用顶层 `system` (ruby: `system_`; csharp, go: `System`) 字段。
* **在对话中途：** 在[支持的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages#feature-availability)上，在用户轮次之后紧接着添加一条 `"role": "system"` 的消息（请参阅[放置规则](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages#limitations)）。在之后的请求中保留该消息。

[对话中途的系统消息](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages)与顶层字段具有相同的权威性。添加此类消息不会使其之前内容的[提示缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching)失效。

## 预填充 Claude 的响应

“Prefill”（预填充）是您在 `assistant` 消息中编写并放在 `messages` 最后位置的文本。位于 `messages` 中其他任何位置的 `assistant` 消息都不是预填充。Claude 会接续预填充的文本，响应中只包含接续的内容。

使用预填充来设定响应的开头方式，例如让响应以固定格式开始，或跳过开场白。

API 是否接受预填充取决于模型，而不取决于 API 版本：

* **Claude 4.5 及更早版本的模型：** 除非该模型在您使用的平台上已退役，否则 API 接受预填充。对已退役模型的所有请求都会失败。要查看模型的状态，请参阅[模型弃用](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations)。
* **所有其他模型：** API 会返回 400 错误（请参阅 Claude API 错误页面的[不支持预填充](https://platform.claude.com/docs/zh-CN/api/errors#prefill-not-supported)部分）。请改用[预填充的替代方案](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages#alternatives-to-a-prefill)之一。

Claude Opus 4.5 已在 [Anthropic 运营的平台](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations#overview)上弃用。Claude Sonnet 4.5 已在相同平台上退役。有关退役日期和推荐的替代模型，请参阅模型弃用页面上的[弃用历史](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations#deprecation-history)。[合作伙伴运营的平台](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations#overview)会自行制定退役时间表。

Claude Opus 4.5 和 Claude Sonnet 4.5 的推荐替代模型不接受预填充。

以下示例在 Claude Opus 4.5 上运行，并设置多项选择答案的格式。预填充 `The answer is (` 恰好在答案字母之前结束，这样 Claude 会首先写出该字母。由于该答案只有一个字母，此示例还将 `max_tokens` 设置为 `1`。对于较长的答案，请设置更高的 `max_tokens`。

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-4-5-20251101",
      "max_tokens": 1,
      "messages": [
        {"role": "user", "content": "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"},
        {"role": "assistant", "content": "The answer is ("}
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-4-5-20251101 \
    --max-tokens 1 \
    --message '{role: user, content: "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"}' \
    --message '{role: assistant, content: "The answer is ("}'
  ```

  ```python Python
  message = anthropic.Anthropic().messages.create(
      model="claude-opus-4-5-20251101",
      max_tokens=1,
      messages=[
          {
              "role": "user",
              "content": "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae",
          },
          {"role": "assistant", "content": "The answer is ("},
      ],
  )
  print(message)
  ```

  ```typescript TypeScript
  const anthropic = new Anthropic();

  const message = await anthropic.messages.create({
    model: "claude-opus-4-5-20251101",
    max_tokens: 1,
    messages: [
      {
        role: "user",
        content: "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"
      },
      { role: "assistant", content: "The answer is (" }
    ]
  });
  console.log(message);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus4_5_20251101,
      MaxTokens = 1,
      Messages = [
          new UserMessageParam { Content = "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae" },
          new AssistantMessageParam { Content = "The answer is (" }
      ]
  };

  var message = await client.Messages.Create(parameters);
  Console.WriteLine(message);
  ```

  ```go Go
  client := anthropic.NewClient()

  message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus4_5_20251101,
  	MaxTokens: 1,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae")),
  		anthropic.NewAssistantMessage(anthropic.NewTextBlock("The answer is (")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(message.RawJSON())
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_4_5_20251101)
      .maxTokens(1L)
      .addUserMessage("What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae")
      .addAssistantMessage("The answer is (")
      .build();

  Message message = client.messages().create(params);
  IO.println(message);
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 1,
      messages: [
          ['role' => 'user', 'content' => 'What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae'],
          ['role' => 'assistant', 'content' => 'The answer is ('],
      ],
      model: Model::CLAUDE_OPUS_4_5_20251101,
  );
  echo json_encode($message, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_4_5_20251101,
    max_tokens: 1,
    messages: [
      {
        role: "user",
        content: "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"
      },
      { role: "assistant", content: "The answer is (" }
    ]
  )
  puts message
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let messages = [
      MessageParam::user("What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"),
      MessageParam::assistant("The answer is ("),
  ];
  let params = MessageCreateParams::new(Model::ClaudeOpus4_5_20251101, messages, 1);
  let message = client.messages().create(params).await?;
  println!("{message:#?}");
  ```
</CodeGroup>

```json Output
{
  "id": "msg_01Q8Faay6S7QPTvEUUQARt7h",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "C"
    }
  ],
  "model": "claude-opus-4-5-20251101",
  "stop_reason": "max_tokens",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 42,
    "output_tokens": 1
  }
}
```

请注意此响应中的两个字段：

* **`text`：** 值为 `C`。它只包含接续的内容，不包含预填充。
* **`stop_reason`：** 值为 `max_tokens`，因为此示例使响应在一个令牌后结束。

要获取完整文本 `The answer is (C`，请在您的代码中将预填充与 `text` 值拼接起来。

在 Claude 4.5 及更早版本的模型上，预填充受以下限制：

* **空白字符：** 如果预填充以空白字符结尾，API 会返回 400 错误。
* **结构化输出：** 如果请求同时设置了 `output_config.format`，API 会返回 400 错误（请参阅"结构化输出"页面的[功能兼容性](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs#feature-compatibility)部分）。
* **[扩展思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking)：** 如果请求同时将 `thinking.type` 设置为 `enabled`，预填充不会导致错误。API 会将思考视为关闭，因此响应中没有 `thinking` 块。

每个 400 错误中的 `message` 都会说明其原因。

### 预填充的替代方案

请以一条 `user` 消息结束 `messages`，以代替预填充。然后，根据您希望从响应中获得的内容选择一种方法：

* **遵循 schema 的 JSON：** 使用[结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs)，它会使响应遵循该 schema。如果 schema 中包含 `enum`，它还会将某个值限制为固定选项，但[在 Claude 5.5 及更早版本模型上的大小写](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/earlier-models#enum-value-casing)情况除外。
* **其他输出格式：** 在系统提示（即请求的 [`system` 字段](https://platform.claude.com/docs/zh-CN/api/messages/create#create.system)）中描述该格式。
* **无开场白：** 在系统提示中要求直接回答。
* **接续内容、减少拒绝或保持一致的角色：** 请参阅"提示最佳实践"页面中的[从预填充响应迁移](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/claude-prompting-best-practices#migrating-away-from-prefilled-responses)部分。

与预填充不同，系统提示指令并不能保证响应的开头方式，因此请在您的代码中检查响应的文本。

以下示例在没有 `assistant` 消息的情况下提出预填充示例中的多项选择题。为了让回复中不包含任何解释，系统提示要求 Claude 在其[思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)中得出答案，并只给出字母。思考令牌计入 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`)，因此此示例将该限制设置为 `1024`，而不是 `1`。

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "system": "Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer.",
      "messages": [
        {"role": "user", "content": "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"}
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --system "Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer." \
    --message '{role: user, content: "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"}'
  ```

  ```python Python
  message = anthropic.Anthropic().messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      system="Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer.",
      messages=[
          {
              "role": "user",
              "content": "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae",
          }
      ],
  )
  answer = next(
      (block.text.strip() for block in message.content if block.type == "text"), None
  )
  if answer not in ("A", "B", "C"):
      raise ValueError(f"Unexpected answer: {answer}")
  print(answer)
  ```

  ```typescript TypeScript
  const anthropic = new Anthropic();

  const message = await anthropic.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    system:
      "Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer.",
    messages: [
      {
        role: "user",
        content: "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"
      }
    ]
  });
  const answer = message.content.find((block) => block.type === "text")?.text.trim();
  if (answer === undefined || !["A", "B", "C"].includes(answer)) {
    throw new Error(`Unexpected answer: ${answer}`);
  }
  console.log(answer);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      System = "Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer.",
      Messages = [
          new UserMessageParam { Content = "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae" }
      ]
  };

  var message = await client.Messages.Create(parameters);
  string? answer = null;
  foreach (var block in message.Content)
  {
      if (block.TryPickText(out var textBlock))
      {
          answer = textBlock.Text.Trim();
          break;
      }
  }
  if (answer is not ("A" or "B" or "C"))
  {
      throw new InvalidOperationException($"Unexpected answer: {answer}");
  }
  Console.WriteLine(answer);
  ```

  ```go Go
  client := anthropic.NewClient()

  message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	System: []anthropic.TextBlockParam{
  		{Text: "Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer."},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  var answer string
  for _, block := range message.Content {
  	if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
  		answer = strings.TrimSpace(textBlock.Text)
  		break
  	}
  }
  if !slices.Contains([]string{"A", "B", "C"}, answer) {
  	log.Fatalf("unexpected answer: %q", answer)
  }
  fmt.Println(answer)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024L)
      .system("Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer.")
      .addUserMessage("What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae")
      .build();

  Message message = client.messages().create(params);
  String answer = message.content().stream()
      .flatMap(block -> block.text().stream())
      .map(textBlock -> textBlock.text().strip())
      .findFirst()
      .orElse("");
  if (!List.of("A", "B", "C").contains(answer)) {
      throw new IllegalStateException("Unexpected answer: " + answer);
  }
  IO.println(answer);
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [
          ['role' => 'user', 'content' => 'What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae'],
      ],
      model: Model::CLAUDE_OPUS_5_6,
      system: 'Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer.',
  );
  $answer = null;
  foreach ($message->content as $block) {
      if ($block instanceof \Anthropic\Messages\TextBlock) {
          $answer = trim($block->text);
          break;
      }
  }
  if (!in_array($answer, ['A', 'B', 'C'], true)) {
      throw new \UnexpectedValueException("Unexpected answer: {$answer}");
  }
  echo $answer, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    system_: "Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer.",
    messages: [
      {
        role: "user",
        content: "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae"
      }
    ]
  )
  text_block = message.content.find { |block| block.is_a?(Anthropic::Models::TextBlock) }
  answer = text_block&.text&.strip
  raise "Unexpected answer: #{answer.inspect}" unless %w[A B C].include?(answer)
  puts answer
  ```

  ```rust Rust
  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      let client = anthropic::Client::from_env()?;

      let question =
          MessageParam::user("What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae");
      let system = "Answer with only the letter of the correct option. Work it out in your thinking \
          first. The reply is plain text with no Markdown and holds nothing but the answer.";
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(1024)
          .messages([question])
          .system(system)
          .build();
      let message = client.messages().create(params).await?;

      match message.text().trim() {
          answer @ ("A" | "B" | "C") => println!("{answer}"),
          answer => anyhow::bail!("Unexpected answer: {answer}"),
      }
      Ok(())
  }
  ```
</CodeGroup>

API 返回类似以下的响应。使用 SDK 时，该示例只打印答案 `C`。

```json Output
{
  "id": "msg_01HCDu5LRGeP2o7s2xGmxyx8",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "thinking",
      "thinking": "",
      "signature": "EosnCkYICxIMMb3LzNrMu..."
    },
    {
      "type": "text",
      "text": "C"
    }
  ],
  "model": "claude-opus-5-6",
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 95,
    "output_tokens": 31
  }
}
```

`thinking` 字段为空，因为请求没有[要求提供思考摘要](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#display-values)。思考仍按输出计费，因此对于单个字母的答案，此响应计为 31 个输出令牌。要使用更少的令牌，请设置较低的 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 级别。

对于如此简单的问题，Claude 可能会跳过思考，只返回 `text` 块。请按 `type` 而不是按位置查找该块。然后，去除文本首尾的空白字符，并检查它是否为 `A`、`B` 或 `C`。

检查失败时的处理方式取决于响应的 `stop_reason`：

* **`max_tokens`：** 响应中可能没有 `text` 块。请提高 `max_tokens` 并重新发送请求。
* **`refusal`：** Claude 拒绝作出响应。要在其他模型上重试，请参阅[拒绝与回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback)。
* **任何其他值：** 请重新发送请求或报告失败。

此示例所用的模型默认开启思考。要在[默认关闭思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#thinking-types-by-model)的 Claude 4.6 或更高版本模型上使用思考，请发送 `thinking: {"type": "adaptive"}`。

## 视觉

Claude 可以读取请求中的文本和图像。您可以使用 `base64`、`url` 或 `file` 源类型提供图像。`file` 源类型引用通过 [Files API](https://platform.claude.com/docs/zh-CN/build-with-claude/files) 上传的图像。支持的媒体类型为 `image/jpeg`、`image/png`、`image/gif` 和 `image/webp`。有关更多详细信息，请参阅[视觉](https://platform.claude.com/docs/zh-CN/build-with-claude/vision)指南。

以下示例使用同一张图像发出两个独立的请求，第一个使用 `base64`，第二个使用 `url`。在您自己的代码中，只需发送其中一个。

<CodeGroup>
  ```bash cURL
  # 选项 1：base64 编码的图像
  IMAGE_BASE64=$(curl "https://platform.claude.com/docs/images/vision-example.jpg" | base64 | tr -d '\n')

  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d @- <<EOF
  {
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "messages": [
      {"role": "user", "content": [
        {"type": "image", "source": {
          "type": "base64",
          "media_type": "image/jpeg",
          "data": "$IMAGE_BASE64"
        }},
        {"type": "text", "text": "What is in the above image?"}
      ]}
    ]
  }
  EOF

  # 选项 2：通过 URL 引用的图像
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [
        {"role": "user", "content": [
          {"type": "image", "source": {
            "type": "url",
            "url": "https://platform.claude.com/docs/images/vision-example.jpg"
          }},
          {"type": "text", "text": "What is in the above image?"}
        ]}
      ]
    }'
  ```

  ```bash CLI
  # 选项 1：base64 编码的图像（CLI 会自动编码二进制 @file 引用）
  curl -s "https://platform.claude.com/docs/images/vision-example.jpg" \
    -o ./vision-example.jpg

  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 1024
  messages:
    - role: user
      content:
        - type: image
          source:
            type: base64
            media_type: image/jpeg
            data: "@./vision-example.jpg"
        - type: text
          text: What is in the above image?
  YAML

  # 选项 2：通过 URL 引用的图像
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 1024
  messages:
    - role: user
      content:
        - type: image
          source:
            type: url
            url: https://platform.claude.com/docs/images/vision-example.jpg
        - type: text
          text: What is in the above image?
  YAML
  ```

  ```python Python
  import base64
  import httpx2

  # 选项 1：base64 编码的图像
  image_url = "https://platform.claude.com/docs/images/vision-example.jpg"
  image_media_type = "image/jpeg"
  image_data = base64.standard_b64encode(httpx2.get(image_url).content).decode("utf-8")

  message = anthropic.Anthropic().messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[
          {
              "role": "user",
              "content": [
                  {
                      "type": "image",
                      "source": {
                          "type": "base64",
                          "media_type": image_media_type,
                          "data": image_data,
                      },
                  },
                  {"type": "text", "text": "What is in the above image?"},
              ],
          }
      ],
  )
  print(message)

  # 选项 2：通过 URL 引用的图像
  message_from_url = anthropic.Anthropic().messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[
          {
              "role": "user",
              "content": [
                  {
                      "type": "image",
                      "source": {
                          "type": "url",
                          "url": "https://platform.claude.com/docs/images/vision-example.jpg",
                      },
                  },
                  {"type": "text", "text": "What is in the above image?"},
              ],
          }
      ],
  )
  print(message_from_url)
  ```

  ```typescript TypeScript
  const anthropic = new Anthropic();

  // 选项 1：base64 编码的图像
  const imageUrl = "https://platform.claude.com/docs/images/vision-example.jpg";
  const imageMediaType = "image/jpeg";
  const imageArrayBuffer = await (await fetch(imageUrl)).arrayBuffer();
  const imageData = Buffer.from(imageArrayBuffer).toString("base64");

  const message = await anthropic.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [
      {
        role: "user",
        content: [
          {
            type: "image",
            source: {
              type: "base64",
              media_type: imageMediaType,
              data: imageData
            }
          },
          {
            type: "text",
            text: "What is in the above image?"
          }
        ]
      }
    ]
  });
  console.log(message);

  // 选项 2：通过 URL 引用的图像
  const messageFromUrl = await anthropic.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [
      {
        role: "user",
        content: [
          {
            type: "image",
            source: {
              type: "url",
              url: "https://platform.claude.com/docs/images/vision-example.jpg"
            }
          },
          {
            type: "text",
            text: "What is in the above image?"
          }
        ]
      }
    ]
  });
  console.log(messageFromUrl);
  ```

  ```csharp C#
  using System.Collections.Generic;
  using System.Net.Http;
  using Anthropic;
  using Anthropic.Models.Messages;

  AnthropicClient client = new();

  // 选项 1：base64 编码的图像
  string imageUrl = "https://platform.claude.com/docs/images/vision-example.jpg";

  using HttpClient httpClient = new();
  byte[] imageBytes = await httpClient.GetByteArrayAsync(imageUrl);
  string imageData = Convert.ToBase64String(imageBytes);

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages =
      [
          new UserMessageParam
          {
              Content = new List<ContentBlockParam>
              {
                  new ContentBlockParam(new ImageBlockParam(
                      new ImageBlockParamSource(new Base64ImageSource()
                      {
                          Data = imageData,
                          MediaType = MediaType.ImageJpeg,
                      })
                  )),
                  new ContentBlockParam(new TextBlockParam("What is in the above image?")),
              },
          }
      ]
  };

  var message = await client.Messages.Create(parameters);
  Console.WriteLine(message);

  // 选项 2：通过 URL 引用的图像
  var parametersFromUrl = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages =
      [
          new UserMessageParam
          {
              Content = new List<ContentBlockParam>
              {
                  new ContentBlockParam(new ImageBlockParam(
                      new ImageBlockParamSource(new UrlImageSource()
                      {
                          Url = "https://platform.claude.com/docs/images/vision-example.jpg",
                      })
                  )),
                  new ContentBlockParam(new TextBlockParam("What is in the above image?")),
              },
          }
      ]
  };

  var messageFromUrl = await client.Messages.Create(parametersFromUrl);
  Console.WriteLine(messageFromUrl);
  ```

  ```go Go
  client := anthropic.NewClient()

  // 选项 1：base64 编码的图像
  imageURL := "https://platform.claude.com/docs/images/vision-example.jpg"

  req, err := http.NewRequest("GET", imageURL, nil)
  if err != nil {
  	log.Fatal(err)
  }
  req.Header.Set("User-Agent", "AnthropicDocsBot/1.0")

  resp, err := http.DefaultClient.Do(req)
  if err != nil {
  	log.Fatal(err)
  }
  defer resp.Body.Close()

  imageBytes, err := io.ReadAll(resp.Body)
  if err != nil {
  	log.Fatal(err)
  }
  imageData := base64.StdEncoding.EncodeToString(imageBytes)

  message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(
  			anthropic.NewImageBlockBase64("image/jpeg", imageData),
  			anthropic.NewTextBlock("What is in the above image?"),
  		),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(message.RawJSON())

  // 选项 2：通过 URL 引用的图像
  messageFromURL, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(
  			anthropic.NewImageBlock(anthropic.URLImageSourceParam{
  				URL: "https://platform.claude.com/docs/images/vision-example.jpg",
  			}),
  			anthropic.NewTextBlock("What is in the above image?"),
  		),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(messageFromURL.RawJSON())
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  // 选项 1：base64 编码的图像
  String imageUrl = "https://platform.claude.com/docs/images/vision-example.jpg";

  HttpClient httpClient = HttpClient.newHttpClient();
  HttpRequest request = HttpRequest.newBuilder()
      .uri(URI.create(imageUrl))
      .build();
  HttpResponse<byte[]> response = httpClient.send(request, HttpResponse.BodyHandlers.ofByteArray());
  String imageData = Base64.getEncoder().encodeToString(response.body());

  List<ContentBlockParam> base64Content = List.of(
      ContentBlockParam.ofImage(
          ImageBlockParam.builder()
              .source(Base64ImageSource.builder()
                  .data(imageData)
                  .mediaType(Base64ImageSource.MediaType.IMAGE_JPEG)
                  .build())
              .build()),
      ContentBlockParam.ofText(
          TextBlockParam.builder()
              .text("What is in the above image?")
              .build())
  );

  Message message = client.messages().create(
      MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024L)
          .addUserMessageOfContentBlockParams(base64Content)
          .build());
  System.out.println(message);

  // 选项 2：通过 URL 引用的图像
  List<ContentBlockParam> urlContent = List.of(
      ContentBlockParam.ofImage(
          ImageBlockParam.builder()
              .source(UrlImageSource.builder()
                  .url("https://platform.claude.com/docs/images/vision-example.jpg")
                  .build())
              .build()),
      ContentBlockParam.ofText(
          TextBlockParam.builder()
              .text("What is in the above image?")
              .build())
  );

  Message messageFromUrl = client.messages().create(
      MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024L)
          .addUserMessageOfContentBlockParams(urlContent)
          .build());
  System.out.println(messageFromUrl);
  ```

  ```php PHP
  $client = new Client();

  // 选项 1：base64 编码的图像
  $image_url = 'https://platform.claude.com/docs/images/vision-example.jpg';
  $image_media_type = 'image/jpeg';
  $image_data = base64_encode(file_get_contents($image_url));

  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [
          [
              'role' => 'user',
              'content' => [
                  [
                      'type' => 'image',
                      'source' => [
                          'type' => 'base64',
                          'media_type' => $image_media_type,
                          'data' => $image_data,
                      ],
                  ],
                  [
                      'type' => 'text',
                      'text' => 'What is in the above image?',
                  ],
              ],
          ],
      ],
      model: 'claude-opus-5-6',
  );
  echo $message;

  // 选项 2：通过 URL 引用的图像
  $message_from_url = $client->messages->create(
      maxTokens: 1024,
      messages: [
          [
              'role' => 'user',
              'content' => [
                  [
                      'type' => 'image',
                      'source' => [
                          'type' => 'url',
                          'url' => 'https://platform.claude.com/docs/images/vision-example.jpg',
                      ],
                  ],
                  [
                      'type' => 'text',
                      'text' => 'What is in the above image?',
                  ],
              ],
          ],
      ],
      model: 'claude-opus-5-6',
  );
  echo $message_from_url;
  ```

  ```ruby Ruby
  require "base64"
  require "net/http"

  client = Anthropic::Client.new

  # 选项 1：base64 编码的图像
  image_url = "https://platform.claude.com/docs/images/vision-example.jpg"
  image_media_type = "image/jpeg"
  image_data = Base64.strict_encode64(Net::HTTP.get(URI(image_url)))

  message = client.messages.create(
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [
      {
        role: "user",
        content: [
          {
            type: "image",
            source: {
              type: "base64",
              media_type: image_media_type,
              data: image_data
            }
          },
          {
            type: "text",
            text: "What is in the above image?"
          }
        ]
      }
    ]
  )
  puts message

  # 选项 2：通过 URL 引用的图像
  message_from_url = client.messages.create(
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [
      {
        role: "user",
        content: [
          {
            type: "image",
            source: {
              type: "url",
              url: "https://platform.claude.com/docs/images/vision-example.jpg"
            }
          },
          {
            type: "text",
            text: "What is in the above image?"
          }
        ]
      }
    ]
  )
  puts message_from_url
  ```

  ```rust Rust
  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      use anthropic::types::messages::{
          Base64ImageSourceMediaType, ContentBlockParam, ImageBlockParam, MessageCreateParams,
          MessageParam, Model,
      };

      let client = anthropic::Client::from_env()?;
      let image_url = "https://platform.claude.com/docs/images/vision-example.jpg";

      // 选项 1：base64 编码的图像
      let image_data = reqwest::get(image_url).await?.bytes().await?;
      let question = MessageParam::user([
          ImageBlockParam::from_bytes(image_data, Base64ImageSourceMediaType::Jpeg).into(),
          ContentBlockParam::text("What is in the above image?"),
      ]);
      let params = MessageCreateParams::new(Model::ClaudeOpus5_6, [question], 1024);
      let message = client.messages().create(params).await?;
      println!("{message:#?}");

      // 选项 2：通过 URL 引用的图像
      let question = MessageParam::user([
          ImageBlockParam::from_url(image_url).into(),
          ContentBlockParam::text("What is in the above image?"),
      ]);
      let params = MessageCreateParams::new(Model::ClaudeOpus5_6, [question], 1024);
      let message_from_url = client.messages().create(params).await?;
      println!("{message_from_url:#?}");
      Ok(())
  }
  ```
</CodeGroup>

```json Output
{
  "id": "msg_011CdKmWtV3oFx1C5yUbf5CY",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "This image is a beautiful minimalist/flat-design illustration of a sunset landscape. Here's what it contains:\n\n**Sky & Sun:**\n- A warm gradient sky transitioning from golden-yellow at the top to deep orange toward the horizon\n- A large pale yellow sun positioned in the upper-right area\n\n**Birds:**\n- Three small silhouetted birds flying in the upper-left portion of the sky, depicted as simple \"M\" or \"v\" shapes\n\n**Mountains:**\n- Multiple layered mountain peaks in purple and maroon tones\n- The mountains overlap to create depth, with varying shades of dusty purple and deep burgundy\n\n**Water:**\n- A dark purple body of water at the bottom of the image\n- A reflection of the sun shown as horizontal cream/peach colored lines in the center-bottom area\n\nThe overall style is clean, geometric, and uses a warm sunset color palette (oranges, yellows, purples, and maroons), giving it a peaceful, serene aesthetic typical of modern vector/flat design artwork."
    }
  ],
  "model": "claude-opus-5-6",
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 1030,
    "output_tokens": 350
  }
}
```

## 后续步骤

<CardGroup cols={2}>
  <Card title="停止原因与回退" icon="list" href="https://platform.claude.com/docs/zh-CN/build-with-claude/handling-stop-reasons">
    处理每个 `stop_reason` 值，并决定响应结束时该如何处理。
  </Card>

  <Card title="使用 Claude 进行工具使用" icon="wrench" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/overview">
    为 Claude 提供工具，以便在 Messages API 中调用外部服务和 API。
  </Card>

  <Card title="计算机使用工具" icon="computer" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/computer-use-tool">
    使用 Messages API 控制桌面计算机环境。
  </Card>

  <Card title="浏览器使用工具" icon="browser" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/browser-use-tool">
    让 Claude 在您运行的浏览器中导航、阅读网页并与之交互。
  </Card>

  <Card title="结构化输出" icon="code-brackets" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs">
    从 Claude 获取有保证的、经过 schema 验证的 JSON 输出。
  </Card>

  <Card title="任务预算" icon="gauge" href="https://platform.claude.com/docs/zh-CN/build-with-claude/task-budgets">
    使用 `output_config.task_budget` 为完整的智能体循环设置建议性的令牌预算。
  </Card>
</CardGroup>

## 可用性

Messages API在所有模型上可用，并具备零数据保留和HIPAA 就绪资格。

### API 支持

#### Claude API、[Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)、[Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)、[Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)、[Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)、[Microsoft Foundry](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| 状态 | 模型 |
| ----- | ----- |
| 可用 | [所有模型](https://platform.claude.com/docs/zh-CN/models/overview) |

### 数据处理

[数据处理概览](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#feature-eligibility)

| 项目 | 零数据保留 | HIPAA |
| ----- | ----- | ----- |
| 状态 | 具备资格（[涵盖的模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) 受限制） | 具备资格 |
| 详细信息 | 用于生成 Claude 响应的标准 API 调用。 | — |

适用的端点：

* `/v1/messages`
