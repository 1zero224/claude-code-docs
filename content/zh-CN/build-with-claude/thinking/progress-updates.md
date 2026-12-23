---
title: 进度更新
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates
description: 显示 Claude 在工具调用之间编写的简短说明，同时隐藏其推理过程。
featureMetadata:
  status: beta
  betaHeader: thinking-display-updates-2026-08-18
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock: beta
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: 在请求正文的 `anthropic_beta` 数组中发送该 beta。
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

> **进度更新的显示设置目前处于 beta 阶段:** 在每个请求中发送 `thinking-display-updates-2026-08-18` beta。

**API 支持**：用法因产品而异。

* **Messages API**：将 `thinking.display` 设置为 `"updates"`。
* **Managed Agents**：不可用。智能体没有 `thinking` 字段，因此没有显示设置。

让 Claude 帮助您使用此页面

添加到我的项目:

```text
/claude-api 按照 https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates 中的描述，在此项目的智能体中显示进度更新
```

Explain it:

```text
阅读 https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates 并解释进度更新将如何帮助我的应用
```

“Progress updates”（进度更新）是 Claude 在 “tool call”（工具调用）之间编写的简短说明，内容是它发现了什么以及接下来要做什么。这些说明是写给正在观察智能体的人看的，而不是推理过程。将它们显示为状态行，这样长时间运行的任务就不会看起来像是卡住了。

## 何时使用进度更新

在以下情况下使用进度更新：

* 您的智能体界面在长时间连续进行工具调用期间没有任何输出
* 您希望每个步骤都有一个状态行，而屏幕上不显示推理过程
* 您切换了模型，而工具调用之间的说明不再以文本形式显示

当您还想显示推理过程时，请[显示思考摘要](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#show-a-summary-of-the-thinking)。当您希望在 Claude 思考时显示状态行时，请使用[思考标题](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/titles)。当用户在过程中需要确切的文本（例如代码）时，为 Claude 提供一个发送消息的[自定义工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/define-tools)。

进度更新的显示设置仅在 Messages API 上可用。使用 Managed Agents 时，请通过[会话事件](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming)跟踪智能体的进度。

## 进度更新的作用

进度更新作为独立的 “thinking block”（思考块）返回，紧接在它所引出的工具调用之前。默认情况下，该块为空，因此只显示文本块的应用看起来没有任何输出。`thinking.display` 的一个取值会填充这些更新，并让推理块保持为空。

![对话：在两次工具调用之间，Claude 编写了一条进度更新，应用将其显示为状态行](https://platform.claude.com/docs/zh-CN/images/progress-updates-conversation.svg)

包含两次工具调用的对话。用户询问为什么登录在一小时后失败。Claude 对 auth.py 调用 read\_file，您的应用运行它，结果显示令牌有效期为 3,600 秒。随后 Claude 编写一条进度更新，应用将其显示为状态行：auth.py 中的令牌有效期为一小时，Claude 正在检查 session.py 是否会刷新它们。Claude 对 session.py 调用 read\_file，结果显示没有刷新调用。Claude 回答说，重试路径从不刷新过期的令牌。

适用于包括 Claude Fable 5.2 和 Claude Opus 5.6 在内的模型。有关所有支持的模型，请参阅[可用性](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates#feature-availability)。

## 显示进度更新

将 `display` 设置为 `"updates"`，发送 beta，并显示每个包含文本的思考块。此请求会返回一个工具结果，其系统提示要求在每次调用之前编写一条说明。

<CodeGroup>
  ```bash cURL wrap
  # 令牌来自 ant auth login。工作负载或密钥持有者会发送其自身的凭据。
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: thinking-display-updates-2026-08-18" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-5",
      "max_tokens": 16000,
      "thinking": {"type": "adaptive", "display": "updates"},
      "system": "Before each tool call, say what you found and what comes next.",
      "tools": [{
        "name": "read_file",
        "description": "Read a file in the repository.",
        "input_schema": {
          "type": "object",
          "properties": {"path": {"type": "string"}},
          "required": ["path"]
        }
      }],
      "messages": [
        {"role": "user", "content": "Logins fail after an hour. Find out why."},
        {"role": "assistant", "content": [{
          "type": "tool_use",
          "id": "toolu_01D7FLrfh4GYq7yT1ULFeyMV",
          "name": "read_file",
          "input": {"path": "auth.py"}
        }]},
        {"role": "user", "content": [{
          "type": "tool_result",
          "tool_use_id": "toolu_01D7FLrfh4GYq7yT1ULFeyMV",
          "content": "from session import retry  # tokens last 3600s"
        }]}
      ]
    }'
  ```

  ```bash CLI
  ant beta:messages create \
    --beta thinking-display-updates-2026-08-18 <<'YAML'
  model: claude-opus-5-5
  max_tokens: 16000
  thinking:
    type: adaptive
    display: updates
  system: Before each tool call, say what you found and what comes next.
  tools:
    - name: read_file
      description: Read a file in the repository.
      input_schema:
        type: object
        properties:
          path: {type: string}
        required: [path]
  messages:
    - role: user
      content: Logins fail after an hour. Find out why.
    - role: assistant
      content:
        - type: tool_use
          id: toolu_01D7FLrfh4GYq7yT1ULFeyMV
          name: read_file
          input: {path: auth.py}
    - role: user
      content:
        - type: tool_result
          tool_use_id: toolu_01D7FLrfh4GYq7yT1ULFeyMV
          content: "from session import retry  # tokens last 3600s"
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  tool_use_id = "toolu_01D7FLrfh4GYq7yT1ULFeyMV"

  response = client.beta.messages.create(
      model="claude-opus-5-5",
      max_tokens=16000,
      thinking={"type": "adaptive", "display": "updates"},
      betas=["thinking-display-updates-2026-08-18"],
      system="Before each tool call, say what you found and what comes next.",
      tools=[
          {
              "name": "read_file",
              "description": "Read a file in the repository.",
              "input_schema": {
                  "type": "object",
                  "properties": {"path": {"type": "string"}},
                  "required": ["path"],
              },
          }
      ],
      messages=[
          {
              "role": "user",
              "content": "Logins fail after an hour. Find out why.",
          },
          # Claude 的首次响应。请将其完整回传，包括
          # 所有 thinking 块。
          {
              "role": "assistant",
              "content": [
                  {
                      "type": "tool_use",
                      "id": tool_use_id,
                      "name": "read_file",
                      "input": {"path": "auth.py"},
                  }
              ],
          },
          {
              "role": "user",
              "content": [
                  {
                      "type": "tool_result",
                      "tool_use_id": tool_use_id,
                      "content": ("from session import retry  # tokens last 3600s"),
                  }
              ],
          },
      ],
  )

  for block in response.content:
      match block.type:
          case "thinking" if block.thinking:
              print(f"Update: {block.thinking}")
          case "tool_use":
              print(f"Tool call: {block.name}")
          case "text":
              print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const toolUseId = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

  const response = await client.beta.messages.create({
    model: "claude-opus-5-5",
    max_tokens: 16000,
    thinking: { type: "adaptive", display: "updates" },
    betas: ["thinking-display-updates-2026-08-18"],
    system: "Before each tool call, say what you found and what comes next.",
    tools: [
      {
        name: "read_file",
        description: "Read a file in the repository.",
        input_schema: {
          type: "object",
          properties: { path: { type: "string" } },
          required: ["path"]
        }
      }
    ],
    messages: [
      { role: "user", content: "Logins fail after an hour. Find out why." },
      // Claude 的第一条响应。请完整地将其发回，包括所有 thinking 块。
      {
        role: "assistant",
        content: [
          {
            type: "tool_use",
            id: toolUseId,
            name: "read_file",
            input: { path: "auth.py" }
          }
        ]
      },
      {
        role: "user",
        content: [
          {
            type: "tool_result",
            tool_use_id: toolUseId,
            content: "from session import retry  # tokens last 3600s"
          }
        ]
      }
    ]
  });

  for (const block of response.content) {
    switch (block.type) {
      case "thinking":
        if (block.thinking) {
          console.log(`Update: ${block.thinking}`);
        }
        break;
      case "tool_use":
        console.log(`Tool call: ${block.name}`);
        break;
      case "text":
        console.log(block.text);
        break;
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var toolUseId = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

  var response = await client.Beta.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 16000,
      Thinking = new BetaThinkingConfigAdaptive { Display = Display.Updates },
      Betas = [AnthropicBeta.ThinkingDisplayUpdates2026_08_18],
      System = "Before each tool call, say what you found and what comes next.",
      Tools =
      [
          new BetaTool
          {
              Name = "read_file",
              Description = "Read a file in the repository.",
              InputSchema = new InputSchema
              {
                  Properties = new Dictionary<string, JsonElement>
                  {
                      ["path"] = JsonSerializer.SerializeToElement(
                          new { type = "string" }),
                  },
                  Required = ["path"],
              },
          },
      ],
      Messages =
      [
          new BetaUserMessageParam
          {
              Content = "Logins fail after an hour. Find out why.",
          },
          // Claude 的首次响应。请将其完整发回，包括
          // 所有 thinking 块。
          new BetaAssistantMessageParam
          {
              Content = new List<BetaContentBlockParam>
              {
                  new BetaToolUseBlockParam
                  {
                      ID = toolUseId,
                      Name = "read_file",
                      Input = new Dictionary<string, JsonElement>
                      {
                          ["path"] =
                              JsonSerializer.SerializeToElement("auth.py"),
                      },
                  },
              },
          },
          new BetaUserMessageParam
          {
              Content = new List<BetaContentBlockParam>
              {
                  new BetaToolResultBlockParam(toolUseId)
                  {
                      Content = "from session import retry  # tokens last 3600s",
                  },
              },
          },
      ],
  });

  foreach (var block in response.Content)
  {
      if (block.TryPickThinking(out var thinking) && thinking.Thinking != "")
      {
          Console.WriteLine($"Update: {thinking.Thinking}");
      }
      else if (block.TryPickToolUse(out var toolUse))
      {
          Console.WriteLine($"Tool call: {toolUse.Name}");
      }
      else if (block.TryPickText(out var text))
      {
          Console.WriteLine(text.Text);
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  question := "Logins fail after an hour. Find out why."
  toolUseID := "toolu_01D7FLrfh4GYq7yT1ULFeyMV"
  toolInput := map[string]any{"path": "auth.py"}
  toolResult := "from session import retry  # tokens last 3600s"

  params := anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_5,
  	MaxTokens: 16000,
  	Thinking: anthropic.BetaThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.BetaThinkingConfigAdaptiveParam{
  			Display: anthropic.BetaThinkingConfigAdaptiveDisplayUpdates,
  		},
  	},
  	Betas: []anthropic.AnthropicBeta{
  		anthropic.AnthropicBetaThinkingDisplayUpdates2026_08_18,
  	},
  	System: []anthropic.BetaTextBlockParam{{
  		Text: "Before each tool call, say what you found " +
  			"and what comes next.",
  	}},
  	Tools: []anthropic.BetaToolUnionParam{{
  		OfTool: &anthropic.BetaToolParam{
  			Name: "read_file",
  			Description: anthropic.String(
  				"Read a file in the repository.",
  			),
  			InputSchema: anthropic.BetaToolInputSchemaParam{
  				Properties: map[string]any{
  					"path": map[string]any{"type": "string"},
  				},
  				Required: []string{"path"},
  			},
  		},
  	}},
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(question)),
  		// Claude 的第一条响应。请完整地回传它，包括
  		// 其中的所有 thinking 块。
  		{OfAssistant: &anthropic.BetaAssistantMessageParam{
  			Content: []anthropic.BetaContentBlockParamUnion{
  				anthropic.NewBetaToolUseBlock(
  					toolUseID, toolInput, "read_file",
  				),
  			},
  		}},
  		anthropic.NewBetaUserMessage(
  			anthropic.NewBetaToolResultBlock(toolUseID, toolResult, false),
  		),
  	},
  }
  response, err := client.Beta.Messages.New(context.Background(), params)
  if err != nil {
  	log.Fatal(err)
  }

  for _, block := range response.Content {
  	switch block := block.AsAny().(type) {
  	case anthropic.BetaThinkingBlock:
  		if block.Thinking != "" {
  			fmt.Println("Update:", block.Thinking)
  		}
  	case anthropic.BetaToolUseBlock:
  		fmt.Println("Tool call:", block.Name)
  	case anthropic.BetaTextBlock:
  		fmt.Println(block.Text)
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  String toolUseId = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_5)
      .maxTokens(16000L)
      .thinking(BetaThinkingConfigAdaptive.builder()
          .display(BetaThinkingConfigAdaptive.Display.UPDATES)
          .build())
      .addBeta(AnthropicBeta.THINKING_DISPLAY_UPDATES_2026_08_18)
      .system(
          "Before each tool call, say what you found and what comes next.")
      .addTool(BetaTool.builder()
          .name("read_file")
          .description("Read a file in the repository.")
          .inputSchema(BetaTool.InputSchema.builder()
              .properties(
                  JsonValue.from(Map.of("path", Map.of("type", "string"))))
              .required(List.of("path"))
              .build())
          .build())
      .addUserMessage("Logins fail after an hour. Find out why.")
      // Claude 的首次响应。请将其完整发回，包括
      // 其中的所有 thinking 块。
      .addAssistantMessageOfContentBlockParams(List.of(
          BetaContentBlockParam.ofToolUse(BetaToolUseBlockParam.builder()
              .id(toolUseId)
              .name("read_file")
              .input(BetaToolUseBlockParam.Input.builder()
                  .putAdditionalProperty("path", JsonValue.from("auth.py"))
                  .build())
              .build())))
      .addUserMessageOfContentBlockParams(List.of(
          BetaContentBlockParam.ofToolResult(
              BetaToolResultBlockParam.builder()
                  .toolUseId(toolUseId)
                  .content("from session import retry  # tokens last 3600s")
                  .build())))
      .build();

  BetaMessage response = client.beta().messages().create(params);

  for (var block : response.content()) {
      block.thinking()
          .filter(thinking -> !thinking.thinking().isEmpty())
          .ifPresent(
              thinking -> IO.println("Update: " + thinking.thinking()));
      block.toolUse().ifPresent(
          toolUse -> IO.println("Tool call: " + toolUse.name()));
      block.text().ifPresent(text -> IO.println(text.text()));
  }
  ```

  ```php PHP
  $client = new Client();

  $toolUseId = 'toolu_01D7FLrfh4GYq7yT1ULFeyMV';

  $response = $client->beta->messages->create(
      model: Model::CLAUDE_OPUS_5_5,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive', 'display' => 'updates'],
      betas: [AnthropicBeta::THINKING_DISPLAY_UPDATES_2026_08_18],
      system: 'Before each tool call, say what you found and what comes next.',
      tools: [[
          'name' => 'read_file',
          'description' => 'Read a file in the repository.',
          'inputSchema' => [
              'type' => 'object',
              'properties' => ['path' => ['type' => 'string']],
              'required' => ['path'],
          ],
      ]],
      messages: [
          [
              'role' => 'user',
              'content' => 'Logins fail after an hour. Find out why.',
          ],
          // Claude 的首次响应。请将其完整发回，包括
          // 所有 thinking 块。
          ['role' => 'assistant', 'content' => [[
              'type' => 'tool_use',
              'id' => $toolUseId,
              'name' => 'read_file',
              'input' => ['path' => 'auth.py'],
          ]]],
          ['role' => 'user', 'content' => [[
              'type' => 'tool_result',
              'toolUseID' => $toolUseId,
              'content' => 'from session import retry  # tokens last 3600s',
          ]]],
      ],
  );

  foreach ($response->content as $block) {
      switch (true) {
          case $block instanceof \Anthropic\Beta\Messages\BetaThinkingBlock:
              if ($block->thinking !== '') {
                  echo "Update: {$block->thinking}\n";
              }
              break;
          case $block instanceof \Anthropic\Beta\Messages\BetaToolUseBlock:
              echo "Tool call: {$block->name}\n";
              break;
          case $block instanceof \Anthropic\Beta\Messages\BetaTextBlock:
              echo $block->text, PHP_EOL;
              break;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  tool_use_id = "toolu_01D7FLrfh4GYq7yT1ULFeyMV"

  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 16_000,
    thinking: {type: :adaptive, display: :updates},
    betas: [Anthropic::AnthropicBeta::THINKING_DISPLAY_UPDATES_2026_08_18],
    system_: "Before each tool call, say what you found and what comes next.",
    tools: [
      {
        name: "read_file",
        description: "Read a file in the repository.",
        input_schema: {
          type: "object",
          properties: {path: {type: "string"}},
          required: ["path"]
        }
      }
    ],
    messages: [
      {role: "user", content: "Logins fail after an hour. Find out why."},
      # Claude 的第一个响应。请将其完整发回，包括所有 thinking 块。
      {
        role: "assistant",
        content: [
          {
            type: "tool_use",
            id: tool_use_id,
            name: "read_file",
            input: {path: "auth.py"}
          }
        ]
      },
      {
        role: "user",
        content: [
          {
            type: "tool_result",
            tool_use_id: tool_use_id,
            content: "from session import retry  # tokens last 3600s"
          }
        ]
      }
    ]
  )

  response.content.each do |block|
    case block
    when Anthropic::Models::Beta::BetaThinkingBlock
      puts "Update: #{block.thinking}" unless block.thinking.empty?
    when Anthropic::Models::Beta::BetaToolUseBlock
      puts "Tool call: #{block.name}"
    when Anthropic::Models::Beta::BetaTextBlock
      puts block.text
    end
  end
  ```

  ```rust Rust
  // cargo add anthropic schemars serde_json --features anthropic/schemars
  // ...
  #[derive(JsonSchema)]
  struct ReadFile {
      path: String,
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let tool_use_id = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

      let tool =
          BetaTool::for_type::<ReadFile>("read_file").description("Read a file in the repository.");

      let tool_use = BetaToolUseBlockParam::builder()
          .id(tool_use_id)
          .name("read_file")
          .input(json!({"path": "auth.py"}))
          .build();
      let tool_result = BetaToolResultBlockParam::new(tool_use_id)
          .content("from session import retry  # tokens last 3600s");

      let thinking = BetaThinkingConfigAdaptive::new().display(BetaThinkingDisplayMode::Updates);
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_5)
          .max_tokens(16_000)
          .thinking(thinking)
          .add_beta(AnthropicBeta::ThinkingDisplayUpdates2026_08_18)
          .system("Before each tool call, say what you found and what comes next.")
          .add_tool(tool)
          .messages([
              BetaMessageParam::user("Logins fail after an hour. Find out why."),
              // Claude 的首个响应。请将其完整发回，
              // 包括所有 thinking 块。
              BetaMessageParam::assistant(vec![tool_use]),
              BetaMessageParam::user(vec![tool_result]),
          ])
          .build();
      let response = client.beta().messages().create(params).await?;

      for block in &response.content {
          match block {
              BetaContentBlock::Thinking(block) if !block.thinking.is_empty() => {
                  println!("Update: {}", block.thinking)
              }
              BetaContentBlock::ToolUse(block) => {
                  println!("Tool call: {}", block.name)
              }
              BetaContentBlock::Text(block) => println!("{}", block.text),
              _ => {}
          }
      }
      Ok(())
  }
  ```
</CodeGroup>

Claude 可能会跳过某条进度更新，或者以文本块的形式写一条简短的评论，因此请同时处理这两种情况。

## 将更新发送回去

与处理任何思考块一样，将整个响应添加到 `messages` 中。进度更新的文本是一份摘要，而该块会在下一个请求中向 Claude 提供其完整说明。

## 请求更多更新

在系统提示中说明您希望何时获得进度更新，例如在第一次工具调用之前和结束时。在较高的[Effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)下以及在较长的调用链中，Claude 编写的更新会更少。如果某个轮次仍然没有任何输出，请参阅[提醒沉默的智能体发送进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/reminding-a-quiet-agent-to-send-progress-updates)。

## 注意事项

* **成本：** 无论您是否显示，进度更新都会按其完整长度计为输出令牌计费。[思考定价](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/pricing)中列出了用量字段。
* **时间：** 在流式传输中，进度更新之前出现几秒钟的停顿是正常的。
* **中断的响应：** 被截断的响应可能会以一条说明此情况的进度更新结尾。[进度更新参考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates/reference)介绍了如何继续。
* **相关功能：** [交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/interleaved)是工具调用之间的推理。一个响应可以包含交错思考、进度更新，或两者兼有。

## 参考

<CardGroup cols={2}>
  <Card title="进度更新参考" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates/reference">
    哪些模型会编写进度更新、这些块位于何处、它们如何流式传输，以及如何处理提前停止的响应。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="提醒沉默的智能体发送进度更新" icon="message" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/reminding-a-quiet-agent-to-send-progress-updates">
    统计没有输出的工具调用步骤，并发送一条仅限当前轮次的系统消息，请求 Claude 提供更新。
  </Card>
</CardGroup>

## 可用性

进度更新在部分模型上处于 beta 阶段，并具备零数据保留资格。

### API 支持

* **[Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages)**：将 `thinking.display` 设置为 `"updates"`。
* **[Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)**：不可用。智能体没有 `thinking` 字段，因此没有显示设置。

#### Claude API、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)、[Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)、[Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview)、[Claude Mythos 5.2](https://platform.claude.com/docs/zh-CN/models/mythos-5-2/overview)、[Claude Fable 5.1](https://platform.claude.com/docs/zh-CN/models/fable-5-1/overview)、[Claude Mythos 5.1](https://platform.claude.com/docs/zh-CN/models/mythos-5-1/overview)、[Claude Fable 5](https://platform.claude.com/docs/zh-CN/models/fable-5/overview)、[Claude Opus 5.6](https://platform.claude.com/docs/zh-CN/models/opus-5-6/overview)、[Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview)、[Claude Sonnet 5.6](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/overview)、[Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview) |

#### [Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Opus 5.5、Claude Sonnet 5.5 |

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Fable 5.2、Claude Mythos 5.2、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Opus 5.6、Claude Opus 5.5、Claude Sonnet 5.6、Claude Sonnet 5.5 |

1. 在请求正文的 `anthropic_beta` 数组中发送该 beta。

#### [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.6、Claude Opus 5.5、Claude Sonnet 5.6、Claude Sonnet 5.5 |

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | Claude Opus 5.5、Claude Sonnet 5.6、Claude Sonnet 5.5 |

### 所需的 beta 请求头

[Beta 请求头概览](https://platform.claude.com/docs/zh-CN/api/beta-headers)

Beta 请求头让您可以在实验性功能和新模型能力成为标准 API 的一部分之前访问它们。

* `thinking-display-updates-2026-08-18`

### 数据处理

[数据处理概览](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#feature-eligibility)

| 项目 | 零数据保留 |
| ----- | ----- |
| 状态 | 具备资格（[涵盖的模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) 受限制） |

适用的端点：

* `/v1/messages` 使用 `thinking`
