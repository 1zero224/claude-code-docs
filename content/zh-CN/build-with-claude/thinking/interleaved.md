---
title: 交错思考
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/interleaved
description: Claude 在工具调用之间进行思考，使每一步都建立在上一个结果所揭示的内容之上。
featureMetadata:
  betaHeader: interleaved-thinking-2025-05-14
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
    Claude API:
      availability: stable
      note: Claude Opus 4.5 和 Claude Haiku 4.5 仅在使用已弃用的扩展思考和该 beta 时进行交错思考。请参阅[各模型的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)。
    Amazon Bedrock:
      availability: stable
      note: Claude Opus 4.5 和 Claude Haiku 4.5 仅在使用已弃用的扩展思考和该 beta 时进行交错思考。请参阅[各模型的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)。
    Amazon Bedrock (bedrock-runtime):
      availability: stable
      note: Claude Opus 4.5 和 Claude Haiku 4.5 仅在使用已弃用的扩展思考和该 beta 时进行交错思考。请参阅[各模型的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)。
    Claude Platform on AWS:
      availability: stable
      note: Claude Opus 4.5 和 Claude Haiku 4.5 仅在使用已弃用的扩展思考和该 beta 时进行交错思考。请参阅[各模型的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)。
    Claude Models on Google Cloud (Anthropic managed):
      availability: stable
      note: Claude Opus 4.5 和 Claude Haiku 4.5 仅在使用已弃用的扩展思考和该 beta 时进行交错思考。请参阅[各模型的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)。
    Claude Models on Google Cloud (Google managed):
      availability: stable
      note: Claude Opus 4.5 和 Claude Haiku 4.5 仅在使用已弃用的扩展思考和该 beta 时进行交错思考。请参阅[各模型的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)。
    Microsoft Foundry:
      availability: stable
      note: Claude Opus 4.5 和 Claude Haiku 4.5 仅在使用已弃用的扩展思考和该 beta 时进行交错思考。请参阅[各模型的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)。
---

**API 支持**：用法因产品而异。

* **Messages API**：默认开启。属于自适应思考的一部分。
* **Managed Agents**：始终开启。属于自适应思考的一部分，由 Managed Agents 设置。

“Interleaved thinking”（交错思考）是指在工具调用之间发生的思考。工具返回结果后，Claude 可以在进行下一次调用或作答之前对结果进行推理。这样，智能体会根据发现的内容调整计划，而不是沿用最初制定的计划。

## 交错思考何时对您产生影响

在以下情况下，交错思考很重要：

* 构建一个下一步取决于工具返回内容的智能体
* 看到推理出现在工具调用循环的中途
* 为包含大量工具调用的任务设置输出限制或估算成本

如果您希望在调用之间为用户显示状态行，而不在屏幕上显示推理，请使用[进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates)。

## 交错思考的作用

没有交错思考时，Claude 只在其轮次开始时思考一次。有了交错思考，Claude 可以在每个结果之后再次思考。交错思考是[自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive)的一部分，因此由 Claude 判断何时某个结果需要更多思考。它改变的是思考出现的位置，无论是否启用它，Claude 都可以链式进行工具调用。

![两条通道：一条仅在第一次工具调用之前思考，另一条还会在每个结果之后思考](https://platform.claude.com/docs/zh-CN/images/interleaved-thinking-lanes.svg)

两条通道并排展示，分别为仅思考一次和交错思考，共四个步骤。步骤 1：用户询问产品 MUG-7 是否会在补货到达之前售罄。步骤 2：在两条通道中，Claude 都先思考，然后为 MUG-7 调用 get\_record，结果显示库存为 140，每周销量为 20、35 和 61。步骤 3：第一条通道立即为供应商 SUP-2 调用 get\_record。第二条通道先思考到销量在攀升，因此平均值会偏低，然后再进行同样的调用。交货周期为 2 周。步骤 4：第一条通道回答库存应能维持 2 周。第二条通道思考到按这种增长，2 周需要超过 140 件，并回答该产品很可能在第二周售罄。此案例为虚构。

## 读取工具调用之间的思考

将 `display` 设置为 `"summarized"`，并读取循环中每个响应里的思考块。此请求返回一个工具结果，响应可以从对该结果的思考开始。

<CodeGroup>
  ```bash cURL wrap
  # 令牌来自 ant auth login。工作负载或密钥持有者会发送其自身的凭据。
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "thinking": {"type": "adaptive", "display": "summarized"},
      "tools": [{
        "name": "get_record",
        "description": "Get a product or supplier record by ID.",
        "input_schema": {
          "type": "object",
          "properties": {"id": {"type": "string"}},
          "required": ["id"]
        }
      }],
      "messages": [
        {"role": "user", "content": "Will product MUG-7 sell out before a reorder lands?"},
        {"role": "assistant", "content": [{
          "type": "tool_use",
          "id": "toolu_01D7FLrfh4GYq7yT1ULFeyMV",
          "name": "get_record",
          "input": {"id": "MUG-7"}
        }]},
        {"role": "user", "content": [{
          "type": "tool_result",
          "tool_use_id": "toolu_01D7FLrfh4GYq7yT1ULFeyMV",
          "content": "stock: 140, sales by week: 20, 35, 61, suppliers: SUP-2, SUP-5"
        }]}
      ]
    }'
  ```

  ```bash CLI wrap
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 16000
  thinking:
    type: adaptive
    display: summarized
  tools:
    - name: get_record
      description: Get a product or supplier record by ID.
      input_schema:
        type: object
        properties:
          id: {type: string}
        required: [id]
  messages:
    - role: user
      content: Will product MUG-7 sell out before a reorder lands?
    - role: assistant
      content:
        - type: tool_use
          id: toolu_01D7FLrfh4GYq7yT1ULFeyMV
          name: get_record
          input: {id: MUG-7}
    - role: user
      content:
        - type: tool_result
          tool_use_id: toolu_01D7FLrfh4GYq7yT1ULFeyMV
          content: "stock: 140, sales by week: 20, 35, 61, suppliers: SUP-2, SUP-5"
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  tool_use_id = "toolu_01D7FLrfh4GYq7yT1ULFeyMV"

  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive", "display": "summarized"},
      tools=[
          {
              "name": "get_record",
              "description": "Get a product or supplier record by ID.",
              "input_schema": {
                  "type": "object",
                  "properties": {"id": {"type": "string"}},
                  "required": ["id"],
              },
          }
      ],
      messages=[
          {
              "role": "user",
              "content": "Will product MUG-7 sell out before a reorder lands?",
          },
          # Claude 的首次响应。请原样完整回传，包括所有 thinking
          # 块。
          {
              "role": "assistant",
              "content": [
                  {
                      "type": "tool_use",
                      "id": tool_use_id,
                      "name": "get_record",
                      "input": {"id": "MUG-7"},
                  }
              ],
          },
          {
              "role": "user",
              "content": [
                  {
                      "type": "tool_result",
                      "tool_use_id": tool_use_id,
                      "content": "stock: 140, sales by week: 20, 35, 61, "
                      "suppliers: SUP-2, SUP-5",
                  }
              ],
          },
      ],
  )

  for block in response.content:
      match block.type:
          case "thinking" if block.thinking:
              print(f"Thinking: {block.thinking}")
          case "tool_use":
              print(f"Tool call: {block.name}")
          case "text":
              print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const toolUseId = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive", display: "summarized" },
    tools: [
      {
        name: "get_record",
        description: "Get a product or supplier record by ID.",
        input_schema: {
          type: "object",
          properties: { id: { type: "string" } },
          required: ["id"]
        }
      }
    ],
    messages: [
      {
        role: "user",
        content: "Will product MUG-7 sell out before a reorder lands?"
      },
      // Claude 的首次响应。请完整回传，包括其中的所有 thinking 块。
      {
        role: "assistant",
        content: [
          {
            type: "tool_use",
            id: toolUseId,
            name: "get_record",
            input: { id: "MUG-7" }
          }
        ]
      },
      {
        role: "user",
        content: [
          {
            type: "tool_result",
            tool_use_id: toolUseId,
            content: "stock: 140, sales by week: 20, 35, 61, suppliers: SUP-2, SUP-5"
          }
        ]
      }
    ]
  });

  for (const block of response.content) {
    switch (block.type) {
      case "thinking":
        if (block.thinking) {
          console.log(`Thinking: ${block.thinking}`);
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

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive { Display = Display.Summarized },
      Tools =
      [
          new Tool
          {
              Name = "get_record",
              Description = "Get a product or supplier record by ID.",
              InputSchema = new InputSchema
              {
                  Properties = new Dictionary<string, JsonElement>
                  {
                      ["id"] = JsonSerializer.SerializeToElement(
                          new { type = "string" }
                      ),
                  },
                  Required = ["id"],
              },
          },
      ],
      Messages =
      [
          new UserMessageParam
          {
              Content = "Will product MUG-7 sell out before a reorder lands?",
          },
          // Claude 的首个响应。请原样完整回传，包括所有 thinking
          // 块。
          new AssistantMessageParam
          {
              Content = new List<ContentBlockParam>
              {
                  new ToolUseBlockParam
                  {
                      ID = toolUseId,
                      Name = "get_record",
                      Input = new Dictionary<string, JsonElement>
                      {
                          ["id"] = JsonSerializer.SerializeToElement("MUG-7"),
                      },
                  },
              },
          },
          new UserMessageParam
          {
              Content = new List<ContentBlockParam>
              {
                  new ToolResultBlockParam(toolUseId)
                  {
                      Content = "stock: 140, sales by week: 20, 35, 61, "
                          + "suppliers: SUP-2, SUP-5",
                  },
              },
          },
      ],
  });

  foreach (var block in response.Content)
  {
      if (block.TryPickThinking(out var thinking) && thinking.Thinking != "")
      {
          Console.WriteLine($"Thinking: {thinking.Thinking}");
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

  question := "Will product MUG-7 sell out before a reorder lands?"
  toolUseID := "toolu_01D7FLrfh4GYq7yT1ULFeyMV"
  toolInput := map[string]any{"id": "MUG-7"}
  toolResult := "stock: 140, sales by week: 20, 35, 61, " +
  	"suppliers: SUP-2, SUP-5"

  ctx := context.Background()
  response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{
  			Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  		},
  	},
  	Tools: []anthropic.ToolUnionParam{{
  		OfTool: &anthropic.ToolParam{
  			Name: "get_record",
  			Description: anthropic.String(
  				"Get a product or supplier record by ID.",
  			),
  			InputSchema: anthropic.ToolInputSchemaParam{
  				Properties: map[string]any{
  					"id": map[string]any{"type": "string"},
  				},
  				Required: []string{"id"},
  			},
  		},
  	}},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(question)),
  		// Claude 的首次响应。请完整回传，包括所有 thinking
  		// 块。
  		anthropic.NewAssistantMessage(
  			anthropic.NewToolUseBlock(toolUseID, toolInput, "get_record"),
  		),
  		anthropic.NewUserMessage(
  			anthropic.NewToolResultBlock(toolUseID, toolResult, false),
  		),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  for _, block := range response.Content {
  	switch block := block.AsAny().(type) {
  	case anthropic.ThinkingBlock:
  		if block.Thinking != "" {
  			fmt.Println("Thinking:", block.Thinking)
  		}
  	case anthropic.ToolUseBlock:
  		fmt.Println("Tool call:", block.Name)
  	case anthropic.TextBlock:
  		fmt.Println(block.Text)
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  String toolUseId = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder()
          .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
          .build())
      .addTool(Tool.builder()
          .name("get_record")
          .description("Get a product or supplier record by ID.")
          .inputSchema(Tool.InputSchema.builder()
              .properties(
                  JsonValue.from(Map.of("id", Map.of("type", "string"))))
              .required(List.of("id"))
              .build())
          .build())
      .addUserMessage("Will product MUG-7 sell out before a reorder lands?")
      // Claude 的首次响应。请将其完整发回，包括所有 thinking
      // 块。
      .addAssistantMessageOfContentBlockParams(List.of(
          ContentBlockParam.ofToolUse(ToolUseBlockParam.builder()
              .id(toolUseId)
              .name("get_record")
              .input(ToolUseBlockParam.Input.builder()
                  .putAdditionalProperty("id", JsonValue.from("MUG-7"))
                  .build())
              .build())))
      .addUserMessageOfContentBlockParams(List.of(
          ContentBlockParam.ofToolResult(ToolResultBlockParam.builder()
              .toolUseId(toolUseId)
              .content("stock: 140, sales by week: 20, 35, 61, "
                  + "suppliers: SUP-2, SUP-5")
              .build())))
      .build();

  Message response = client.messages().create(params);

  for (var block : response.content()) {
      block.thinking()
          .filter(thinking -> !thinking.thinking().isEmpty())
          .ifPresent(thinking ->
              IO.println("Thinking: " + thinking.thinking()));
      block.toolUse().ifPresent(toolUse ->
          IO.println("Tool call: " + toolUse.name()));
      block.text().ifPresent(text -> IO.println(text.text()));
  }
  ```

  ```php PHP
  $client = new Client();

  $toolUseId = 'toolu_01D7FLrfh4GYq7yT1ULFeyMV';

  $response = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      thinking: ['type' => 'adaptive', 'display' => 'summarized'],
      tools: [[
          'name' => 'get_record',
          'description' => 'Get a product or supplier record by ID.',
          'inputSchema' => [
              'type' => 'object',
              'properties' => ['id' => ['type' => 'string']],
              'required' => ['id'],
          ],
      ]],
      messages: [
          [
              'role' => 'user',
              'content' => 'Will product MUG-7 sell out before a reorder lands?',
          ],
          // Claude 的首次响应。请将其完整发回，包括所有 thinking
          // 块。
          ['role' => 'assistant', 'content' => [[
              'type' => 'tool_use',
              'id' => $toolUseId,
              'name' => 'get_record',
              'input' => ['id' => 'MUG-7'],
          ]]],
          ['role' => 'user', 'content' => [[
              'type' => 'tool_result',
              'toolUseID' => $toolUseId,
              'content' => 'stock: 140, sales by week: 20, 35, 61, '
                  . 'suppliers: SUP-2, SUP-5',
          ]]],
      ],
  );

  foreach ($response->content as $block) {
      switch (true) {
          case $block instanceof \Anthropic\Messages\ThinkingBlock:
              if ($block->thinking !== '') {
                  echo "Thinking: {$block->thinking}\n";
              }
              break;
          case $block instanceof \Anthropic\Messages\ToolUseBlock:
              echo "Tool call: {$block->name}\n";
              break;
          case $block instanceof \Anthropic\Messages\TextBlock:
              echo $block->text, PHP_EOL;
              break;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  tool_use_id = "toolu_01D7FLrfh4GYq7yT1ULFeyMV"

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16_000,
    thinking: {type: :adaptive, display: :summarized},
    tools: [
      {
        name: "get_record",
        description: "Get a product or supplier record by ID.",
        input_schema: {
          type: "object",
          properties: {id: {type: "string"}},
          required: ["id"]
        }
      }
    ],
    messages: [
      {
        role: "user",
        content: "Will product MUG-7 sell out before a reorder lands?"
      },
      # Claude 的第一个响应。请将其完整发回，包括所有 thinking 块。
      {
        role: "assistant",
        content: [
          {
            type: "tool_use",
            id: tool_use_id,
            name: "get_record",
            input: {id: "MUG-7"}
          }
        ]
      },
      {
        role: "user",
        content: [
          {
            type: "tool_result",
            tool_use_id: tool_use_id,
            content: "stock: 140, sales by week: 20, 35, 61, " \
                     "suppliers: SUP-2, SUP-5"
          }
        ]
      }
    ]
  )

  response.content.each do |block|
    case block
    when Anthropic::Models::ThinkingBlock
      puts "Thinking: #{block.thinking}" unless block.thinking.empty?
    when Anthropic::Models::ToolUseBlock
      puts "Tool call: #{block.name}"
    when Anthropic::Models::TextBlock
      puts block.text
    end
  end
  ```

  ```rust Rust
  // cargo add anthropic schemars serde_json --features anthropic/schemars
  // ...
  #[derive(JsonSchema)]
  struct GetRecord {
      id: String,
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let tool_use_id = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

      let tool = Tool::for_type::<GetRecord>("get_record")
          .description("Get a product or supplier record by ID.");

      let tool_use = ToolUseBlockParam::builder()
          .id(tool_use_id)
          .name("get_record")
          .input(json!({"id": "MUG-7"}))
          .build();
      let tool_result = ToolResultBlockParam::new(tool_use_id)
          .content("stock: 140, sales by week: 20, 35, 61, suppliers: SUP-2, SUP-5");

      let thinking = ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized);
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(16_000)
          .thinking(thinking)
          .add_tool(tool)
          .messages([
              MessageParam::user("Will product MUG-7 sell out before a reorder lands?"),
              // Claude 的第一个响应。请将其完整发回，包括所有 thinking
              // 块。
              MessageParam::assistant(vec![tool_use]),
              MessageParam::user(vec![tool_result]),
          ])
          .build();
      let response = client.messages().create(params).await?;

      for block in &response.content {
          match block {
              ContentBlock::Thinking(block) if !block.thinking.is_empty() => {
                  println!("Thinking: {}", block.thinking)
              }
              ContentBlock::ToolUse(block) => {
                  println!("Tool call: {}", block.name)
              }
              ContentBlock::Text(block) => println!("{}", block.text),
              _ => {}
          }
      }
      Ok(())
  }
  ```
</CodeGroup>

在返回下一个结果时，请将每个响应连同其思考块完整地发送回去。相关规则请参阅[思考与工具使用](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/tool-use)。

## 要求对结果进行更多反思

当 Claude 推进得过快时，请提高 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)（努力程度）或在系统提示中添加一行说明。当下一次调用显而易见时，Claude 通常会跳过思考。

```text System wrap
After each tool result, reflect on what it shows and plan your next step before you act.
```

## 注意事项

* **成本：**&#x6BCF;一轮思考都先按输出计费，然后在该轮次的剩余部分中按输入计费。[思考定价](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/pricing)介绍了如何衡量这部分成本。
* **输出限制：**`max_tokens` 适用于每个请求，因此它不会限制整个循环。[任务预算](https://platform.claude.com/docs/zh-CN/build-with-claude/task-budgets)可为 Claude 提供该轮次的目标。
* **缓存：**&#x5DE5;具结果之间会有更多思考块，因此丢弃或清除其中一个会使更多缓存失效。[思考上下文与缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/context-and-caching)列出了每种更改会使哪些内容失效。
* **扩展思考：**&#x4F7F;用已弃用的[扩展思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking)时，交错思考需要启用 beta。扩展思考参考中的[按模型划分的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)列出了其适用范围。

## 示例

<CardGroup cols={2}>
  <Card title="构建跨工具调用进行思考的智能体" icon="graduation-cap" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/think-with-tools-across-turns">
    构建一个小型库存智能体，它在工具调用之间进行推理，并将推理从一个轮次保留到下一个轮次。
  </Card>
</CardGroup>

## 可用性

交错思考在部分模型上可用或处于 beta 阶段，并具备零数据保留和HIPAA 就绪资格。

### API 支持

* **[Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages)**：默认开启。属于自适应思考的一部分。
* **[Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)**：始终开启。属于自适应思考的一部分，由 Managed Agents 设置。

#### Claude API

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview)、[Claude Mythos 5.2](https://platform.claude.com/docs/zh-CN/models/mythos-5-2/overview)、[Claude Fable 5.1](https://platform.claude.com/docs/zh-CN/models/fable-5-1/overview)、[Claude Mythos 5.1](https://platform.claude.com/docs/zh-CN/models/mythos-5-1/overview)、[Claude Fable 5](https://platform.claude.com/docs/zh-CN/models/fable-5/overview)、[Claude Mythos 5](https://platform.claude.com/docs/zh-CN/models/mythos-5/overview)、Claude Mythos Preview、[Claude Opus 5.6](https://platform.claude.com/docs/zh-CN/models/opus-5-6/overview)、[Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview)、[Claude Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview)、[Claude Opus 4.8](https://platform.claude.com/docs/zh-CN/models/opus-4-8/overview)、[Claude Opus 4.7](https://platform.claude.com/docs/zh-CN/models/opus-4-7/overview)、[Claude Opus 4.6](https://platform.claude.com/docs/zh-CN/models/opus-4-6/overview)、[Claude Sonnet 5.6](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/overview)、[Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview)、[Claude Sonnet 5](https://platform.claude.com/docs/zh-CN/models/sonnet-5/overview)、[Claude Sonnet 4.6](https://platform.claude.com/docs/zh-CN/models/sonnet-4-6/overview)、[Claude Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview) |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta<sup>1</sup> | [Claude Opus 4.5](https://platform.claude.com/docs/zh-CN/models/opus-4-5/overview)、[Claude Haiku 4.5](https://platform.claude.com/docs/zh-CN/models/haiku-4-5/overview) |
| [Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) | 可用 | Claude Fable 5.2、Claude Mythos 5.2、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Mythos 5、Claude Mythos Preview、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Opus 4.7、Claude Opus 4.6、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Haiku 5.5 |

1. Claude Opus 4.5 和 Claude Haiku 4.5 仅在使用已弃用的扩展思考和该 beta 时进行交错思考。请参阅[各模型的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)。

#### [Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Mythos 5、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Opus 4.7、Claude Sonnet 5.5、Claude Sonnet 5、Claude Haiku 5.5 |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Haiku 4.5 |

1. Claude Opus 4.5 和 Claude Haiku 4.5 仅在使用已弃用的扩展思考和该 beta 时进行交错思考。请参阅[各模型的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)。

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Fable 5.2、Claude Mythos 5.2、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Opus 4.7、Claude Opus 4.6、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Haiku 5.5 |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Opus 4.5、Claude Haiku 4.5 |

1. Claude Opus 4.5 和 Claude Haiku 4.5 仅在使用已弃用的扩展思考和该 beta 时进行交错思考。请参阅[各模型的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)。

#### [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Opus 4.7、Claude Opus 4.6、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Haiku 5.5 |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Opus 4.5、Claude Haiku 4.5 |
| [Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) | 可用 | Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Opus 4.7、Claude Opus 4.6、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Haiku 5.5 |

1. Claude Opus 4.5 和 Claude Haiku 4.5 仅在使用已弃用的扩展思考和该 beta 时进行交错思考。请参阅[各模型的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)。

#### [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Fable 5.2、Claude Mythos 5.2、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Mythos 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Opus 4.7、Claude Opus 4.6、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Haiku 5.5 |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Opus 4.5、Claude Haiku 4.5 |
| [Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) | 可用 | Claude Fable 5.2、Claude Mythos 5.2、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Mythos 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Opus 4.7、Claude Opus 4.6、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Haiku 5.5 |

1. Claude Opus 4.5 和 Claude Haiku 4.5 仅在使用已弃用的扩展思考和该 beta 时进行交错思考。请参阅[各模型的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)。

#### [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)、[Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Fable 5.2、Claude Mythos 5.2、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Mythos 5、Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Opus 4.7、Claude Opus 4.6、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Haiku 5.5 |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Opus 4.5、Claude Haiku 4.5 |

1. Claude Opus 4.5 和 Claude Haiku 4.5 仅在使用已弃用的扩展思考和该 beta 时进行交错思考。请参阅[各模型的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)。

#### [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8、Claude Sonnet 5.6、Claude Sonnet 5.5、Claude Sonnet 5、Claude Haiku 5.5 |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Haiku 4.5 |

1. Claude Opus 4.5 和 Claude Haiku 4.5 仅在使用已弃用的扩展思考和该 beta 时进行交错思考。请参阅[各模型的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)。

### 所需的 beta 请求头

[Beta 请求头概览](https://platform.claude.com/docs/zh-CN/api/beta-headers)

Beta 请求头让您可以在实验性功能和新模型能力成为标准 API 的一部分之前访问它们。

| 请求头 | API | 模型 |
| ----- | ----- | ----- |
| `interleaved-thinking-2025-05-14` | [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Claude Haiku 4.5、Claude Opus 4.5 |

### 数据处理

[数据处理概览](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#feature-eligibility)

| 项目 | 零数据保留 | HIPAA |
| ----- | ----- | ----- |
| 状态 | 具备资格（[涵盖的模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) 受限制） | 具备资格 |

适用的端点：

* `/v1/messages`
