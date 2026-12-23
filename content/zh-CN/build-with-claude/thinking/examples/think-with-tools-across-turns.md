---
title: 构建跨工具调用进行思考的智能体
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/think-with-tools-across-turns
description: 构建一个小型库存智能体，它在工具调用之间进行推理，并将推理从一轮保留到下一轮。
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

让 Claude 帮助您理解本页内容

跟随本教程操作:

```text
/claude-api 按照 https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/think-with-tools-across-turns 的描述，带我逐步构建一个跨工具调用进行思考的智能体
```

Explain it:

```text
阅读 https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/think-with-tools-across-turns 并解释思考如何与工具调用配合工作
```

您将构建一个智能体，它通过一个工具查找记录来回答有关商店库存的问题。在此过程中，您会看到[思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)在工具循环中出现的位置、需要发回的内容以及它的成本。这些记录是虚构的，每个输出中的思考和回答文本仅作示例。

## 前提条件

* 适用于您所用语言的 [SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview)
* Claude API 的凭据，可从[身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/authentication)获取

## 在提供工具的情况下提问

定义一个 `get_record` 工具，并使用自适应思考发送一个问题。将 `display` 设置为 `"summarized"`，以便思考块有可打印的文本。系统提示要求 Claude 在行动前先进行反思。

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
      "system": "After each tool result, reflect on what it shows and plan your next step before you act.",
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
        {"role": "user", "content": "Will product MUG-7 sell out before a reorder lands?"}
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
  system: >-
    After each tool result, reflect on what it shows and
    plan your next step before you act.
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
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  get_record: ToolParam = {
      "name": "get_record",
      "description": "Get a product or supplier record by ID.",
      "input_schema": {
          "type": "object",
          "properties": {"id": {"type": "string"}},
          "required": ["id"],
      },
  }

  SYSTEM = (
      "After each tool result, reflect on what it shows and "
      "plan your next step before you act."
  )

  messages: list[MessageParam] = []


  def send() -> Message:
      response = client.messages.create(
          model="claude-opus-5-6",
          max_tokens=16000,
          thinking={"type": "adaptive", "display": "summarized"},
          system=SYSTEM,
          tools=[get_record],
          messages=messages,
      )
      for block in response.content:
          match block.type:
              case "thinking" if block.thinking:
                  print(f"[thinking] {block.thinking}")
              case "tool_use":
                  print(f"[tool_use] {block.input['id']}")
              case "text":
                  print(f"[text] {block.text}")
      return response


  def ask(question: str) -> None:
      print(f"> {question}")
      messages.append({"role": "user", "content": question})
      send()


  ask("Will product MUG-7 sell out before a reorder lands?")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const getRecord: Anthropic.Tool = {
    name: "get_record",
    description: "Get a product or supplier record by ID.",
    input_schema: {
      type: "object",
      properties: { id: { type: "string" } },
      required: ["id"]
    }
  };

  const system =
    "After each tool result, reflect on what it shows and " +
    "plan your next step before you act.";

  const messages: Anthropic.MessageParam[] = [];

  async function send(): Promise<Anthropic.Message> {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 16000,
      thinking: { type: "adaptive", display: "summarized" },
      system,
      tools: [getRecord],
      messages
    });
    for (const block of response.content) {
      switch (block.type) {
        case "thinking":
          if (block.thinking) {
            console.log(`[thinking] ${block.thinking}`);
          }
          break;
        case "tool_use":
          console.log(`[tool_use] ${(block.input as { id: string }).id}`);
          break;
        case "text":
          console.log(`[text] ${block.text}`);
          break;
      }
    }
    return response;
  }

  async function ask(question: string): Promise<void> {
    console.log(`> ${question}`);
    messages.push({ role: "user", content: question });
    await send();
  }

  await ask("Will product MUG-7 sell out before a reorder lands?");
  ```

  ```csharp C#
  AnthropicClient client = new();

  var getRecord = new Tool
  {
      Name = "get_record",
      Description = "Get a product or supplier record by ID.",
      InputSchema = new InputSchema
      {
          Properties = new Dictionary<string, JsonElement>
          {
              ["id"] = JsonSerializer.SerializeToElement(
                  new { type = "string" }),
          },
          Required = ["id"],
      },
  };

  const string SystemPrompt =
      "After each tool result, reflect on what it shows and "
      + "plan your next step before you act.";

  List<MessageParam> messages = [];

  async Task<Message> Send()
  {
      var response = await client.Messages.Create(new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 16000,
          Thinking = new ThinkingConfigAdaptive
          {
              Display = Display.Summarized,
          },
          System = SystemPrompt,
          Tools = [getRecord],
          Messages = messages,
      });
      foreach (var block in response.Content)
      {
          if (block.TryPickThinking(out var thinking)
              && thinking.Thinking != "")
              Console.WriteLine($"[thinking] {thinking.Thinking}");
          else if (block.TryPickToolUse(out var toolUse))
              Console.WriteLine($"[tool_use] {toolUse.Input["id"]}");
          else if (block.TryPickText(out var text))
              Console.WriteLine($"[text] {text.Text}");
      }
      return response;
  }

  async Task Ask(string question)
  {
      Console.WriteLine($"> {question}");
      messages.Add(new UserMessageParam { Content = question });
      await Send();
  }

  await Ask("Will product MUG-7 sell out before a reorder lands?");
  ```

  ```go Go
  var client = anthropic.NewClient()

  var getRecord = anthropic.ToolParam{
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
  }

  const systemPrompt = "After each tool result, reflect on what it shows " +
  	"and plan your next step before you act."

  var messages []anthropic.MessageParam

  func recordID(toolUse anthropic.ToolUseBlock) string {
  	var input struct {
  		ID string `json:"id"`
  	}
  	if err := json.Unmarshal(toolUse.Input, &input); err != nil {
  		log.Fatal(err)
  	}
  	return input.ID
  }

  func send() *anthropic.Message {
  	ctx := context.Background()
  	adaptive := &anthropic.ThinkingConfigAdaptiveParam{
  		Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  	}
  	response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 16000,
  		Thinking: anthropic.ThinkingConfigParamUnion{
  			OfAdaptive: adaptive,
  		},
  		System:   []anthropic.TextBlockParam{{Text: systemPrompt}},
  		Tools:    []anthropic.ToolUnionParam{{OfTool: &getRecord}},
  		Messages: messages,
  	})
  	if err != nil {
  		log.Fatal(err)
  	}
  	for _, block := range response.Content {
  		switch block := block.AsAny().(type) {
  		case anthropic.ThinkingBlock:
  			if block.Thinking != "" {
  				fmt.Println("[thinking]", block.Thinking)
  			}
  		case anthropic.ToolUseBlock:
  			fmt.Println("[tool_use]", recordID(block))
  		case anthropic.TextBlock:
  			fmt.Println("[text]", block.Text)
  		}
  	}
  	return response
  }

  func ask(question string) {
  	fmt.Println(">", question)
  	messages = append(
  		messages,
  		anthropic.NewUserMessage(anthropic.NewTextBlock(question)),
  	)
  	send()
  }

  func main() {
  	ask("Will product MUG-7 sell out before a reorder lands?")
  }
  ```

  ```java Java
  final AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  final Tool getRecord = Tool.builder()
      .name("get_record")
      .description("Get a product or supplier record by ID.")
      .inputSchema(Tool.InputSchema.builder()
          .properties(
              JsonValue.from(Map.of("id", Map.of("type", "string"))))
          .required(List.of("id"))
          .build())
      .build();

  // builder 保存对话中的消息
  final MessageCreateParams.Builder params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder()
          .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
          .build())
      .system("After each tool result, reflect on what it shows and "
          + "plan your next step before you act.")
      .addTool(getRecord);

  String recordId(ToolUseBlock toolUse) {
      return String.valueOf(toolUse._input().convert(Map.class).get("id"));
  }

  Message send() {
      Message response = client.messages().create(params.build());
      for (var block : response.content()) {
          block.thinking()
              .filter(thinking -> !thinking.thinking().isEmpty())
              .ifPresent(thinking ->
                  IO.println("[thinking] " + thinking.thinking()));
          block.toolUse()
              .ifPresent(call -> IO.println("[tool_use] " + recordId(call)));
          block.text()
              .ifPresent(text -> IO.println("[text] " + text.text()));
      }
      return response;
  }

  void ask(String question) {
      IO.println("> " + question);
      params.addUserMessage(question);
      send();
  }

  void main() {
      ask("Will product MUG-7 sell out before a reorder lands?");
  }
  ```

  ```php PHP
  $client = new Client();

  const GET_RECORD = [
      'name' => 'get_record',
      'description' => 'Get a product or supplier record by ID.',
      'inputSchema' => [
          'type' => 'object',
          'properties' => ['id' => ['type' => 'string']],
          'required' => ['id'],
      ],
  ];

  const SYSTEM = 'After each tool result, reflect on what it shows and '
      . 'plan your next step before you act.';

  $messages = [];

  /** @param list<UserMessageParam> $messages */
  function send(Client $client, array $messages): Message
  {
      $response = $client->messages->create(
          model: Model::CLAUDE_OPUS_5_6,
          maxTokens: 16000,
          thinking: ['type' => 'adaptive', 'display' => 'summarized'],
          system: SYSTEM,
          tools: [GET_RECORD],
          messages: $messages,
      );
      foreach ($response->content as $block) {
          switch (true) {
              case $block instanceof \Anthropic\Messages\ThinkingBlock:
                  if ($block->thinking !== '') {
                      echo "[thinking] {$block->thinking}\n";
                  }
                  break;
              case $block instanceof \Anthropic\Messages\ToolUseBlock:
                  /** @var array{id: string} $input */
                  $input = $block->input;
                  echo "[tool_use] {$input['id']}\n";
                  break;
              case $block instanceof \Anthropic\Messages\TextBlock:
                  echo "[text] {$block->text}\n";
                  break;
          }
      }

      return $response;
  }

  /** @param list<UserMessageParam> $messages */
  function ask(Client $client, array &$messages, string $question): void
  {
      echo "> {$question}\n";
      $messages[] = UserMessageParam::with(content: $question);
      send($client, $messages);
  }

  ask(
      $client,
      $messages,
      'Will product MUG-7 sell out before a reorder lands?',
  );
  ```

  ```ruby Ruby
  CLIENT = Anthropic::Client.new

  GET_RECORD = {
    name: "get_record",
    description: "Get a product or supplier record by ID.",
    input_schema: {
      type: "object",
      properties: {id: {type: "string"}},
      required: ["id"]
    }
  }

  SYSTEM = "After each tool result, reflect on what it shows and " \
    "plan your next step before you act."

  def send_request(messages)
    response = CLIENT.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 16_000,
      thinking: {type: :adaptive, display: :summarized},
      system_: SYSTEM,
      tools: [GET_RECORD],
      messages: messages
    )
    response.content.each do |block|
      case block
      when Anthropic::Models::ThinkingBlock
        puts "[thinking] #{block.thinking}" unless block.thinking.empty?
      when Anthropic::Models::ToolUseBlock
        puts "[tool_use] #{block.input[:id]}"
      when Anthropic::Models::TextBlock
        puts "[text] #{block.text}"
      end
    end
    response
  end

  def ask(messages, question)
    puts "> #{question}"
    messages << {role: "user", content: question}
    send_request(messages)
  end

  messages = []
  ask(messages, "Will product MUG-7 sell out before a reorder lands?")
  ```

  ```rust Rust
  // cargo add anthropic schemars serde \
  //   --features anthropic/schemars,serde/derive
  // ...
  #[derive(Deserialize, JsonSchema)]
  struct GetRecord {
      id: String,
  }

  const SYSTEM: &str = "After each tool result, reflect on what it shows \
      and plan your next step before you act.";

  async fn send(client: &Client, params: &MessageCreateParams) -> anthropic::Result<Message> {
      let response = client.messages().create(params).await?;
      for block in &response.content {
          match block {
              ContentBlock::Thinking(block) if !block.thinking.is_empty() => {
                  println!("[thinking] {}", block.thinking)
              }
              ContentBlock::ToolUse(block) => {
                  let GetRecord { id } = block.parse_input()?;
                  println!("[tool_use] {id}")
              }
              ContentBlock::Text(block) => {
                  println!("[text] {}", block.text)
              }
              _ => {}
          }
      }
      Ok(response)
  }

  async fn ask(
      client: &Client,
      params: &mut MessageCreateParams,
      question: &str,
  ) -> anthropic::Result<()> {
      println!("> {question}");
      params.messages.push(MessageParam::user(question));
      send(client, params).await?;
      Ok(())
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let tool = Tool::for_type::<GetRecord>("get_record")
          .description("Get a product or supplier record by ID.");
      let thinking = ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized);

      // params 中保存对话的消息
      let mut params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(16_000)
          .messages([])
          .thinking(thinking)
          .system(SYSTEM)
          .add_tool(tool)
          .build();

      ask(
          &client,
          &mut params,
          "Will product MUG-7 sell out before a reorder lands?",
      )
      .await?;
      Ok(())
  }
  ```
</CodeGroup>

```text Output wrap
> Will product MUG-7 sell out before a reorder lands?
[thinking] I need the stock and sales for MUG-7 first.
[text] I'll start with the product record.
[tool_use] MUG-7
```

响应以一个工具调用结束，没有回答。如果有思考块，它会排在最前面。当下一步很明显时，Claude 可以跳过思考。调用之前的说明会以文本形式打印，如果它是[进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates)，则以思考形式打印。

## 连同思考一起返回工具结果

程序在第一次调用时停止。添加一个循环来运行每个调用并返回结果。在添加结果之前，先将整个响应添加到 `messages` 中，使其中的思考块原样发回。

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()

  RECORDS = {
      "MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
      "MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
      "SUP-2": "lead time: 4 weeks, minimum order: 200 units",
  }

  get_record: ToolParam = {
      "name": "get_record",
      "description": "Get a product or supplier record by ID.",
      "input_schema": {
          "type": "object",
          "properties": {"id": {"type": "string"}},
          "required": ["id"],
      },
  }

  SYSTEM = (
      "After each tool result, reflect on what it shows and "
      "plan your next step before you act."
  )

  messages: list[MessageParam] = []


  def send() -> Message:
      response = client.messages.create(
          model="claude-opus-5-6",
          max_tokens=16000,
          thinking={"type": "adaptive", "display": "summarized"},
          system=SYSTEM,
          tools=[get_record],
          messages=messages,
      )
      for block in response.content:
          match block.type:
              case "thinking" if block.thinking:
                  print(f"[thinking] {block.thinking}")
              case "tool_use":
                  print(f"[tool_use] {block.input['id']}")
              case "text":
                  print(f"[text] {block.text}")
      return response


  def ask(question: str) -> None:
      print(f"> {question}")
      messages.append({"role": "user", "content": question})
      while True:
          response = send()
          # 将响应完整发回，包括 thinking 块
          messages.append({"role": "assistant", "content": response.content})
          if response.stop_reason != "tool_use":
              break
          results: list[ToolResultBlockParam] = [
              {
                  "type": "tool_result",
                  "tool_use_id": block.id,
                  "content": RECORDS.get(str(block.input["id"]), "Not found"),
              }
              for block in response.content
              if block.type == "tool_use"
          ]
          messages.append({"role": "user", "content": results})


  ask("Will product MUG-7 sell out before a reorder lands?")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const records: Record<string, string> = {
    "MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
    "MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
    "SUP-2": "lead time: 4 weeks, minimum order: 200 units"
  };

  const getRecord: Anthropic.Tool = {
    name: "get_record",
    description: "Get a product or supplier record by ID.",
    input_schema: {
      type: "object",
      properties: { id: { type: "string" } },
      required: ["id"]
    }
  };

  const system =
    "After each tool result, reflect on what it shows and " +
    "plan your next step before you act.";

  const messages: Anthropic.MessageParam[] = [];

  async function send(): Promise<Anthropic.Message> {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 16000,
      thinking: { type: "adaptive", display: "summarized" },
      system,
      tools: [getRecord],
      messages
    });
    for (const block of response.content) {
      switch (block.type) {
        case "thinking":
          if (block.thinking) {
            console.log(`[thinking] ${block.thinking}`);
          }
          break;
        case "tool_use":
          console.log(`[tool_use] ${(block.input as { id: string }).id}`);
          break;
        case "text":
          console.log(`[text] ${block.text}`);
          break;
      }
    }
    return response;
  }

  async function ask(question: string): Promise<void> {
    console.log(`> ${question}`);
    messages.push({ role: "user", content: question });
    while (true) {
      const response = await send();
      // 将响应完整发回，包括 thinking 块
      messages.push({ role: "assistant", content: response.content });
      if (response.stop_reason !== "tool_use") {
        break;
      }
      const results: Anthropic.ToolResultBlockParam[] = [];
      for (const block of response.content) {
        if (block.type !== "tool_use") {
          continue;
        }
        const { id } = block.input as { id: string };
        results.push({
          type: "tool_result",
          tool_use_id: block.id,
          content: records[id] ?? "Not found"
        });
      }
      messages.push({ role: "user", content: results });
    }
  }

  await ask("Will product MUG-7 sell out before a reorder lands?");
  ```

  ```csharp C#
  AnthropicClient client = new();

  var records = new Dictionary<string, string>
  {
      ["MUG-7"] = "stock: 140, weekly sales: 45, supplier: SUP-2",
      ["MUG-9"] = "stock: 300, weekly sales: 30, supplier: SUP-2",
      ["SUP-2"] = "lead time: 4 weeks, minimum order: 200 units",
  };

  var getRecord = new Tool
  {
      Name = "get_record",
      Description = "Get a product or supplier record by ID.",
      InputSchema = new InputSchema
      {
          Properties = new Dictionary<string, JsonElement>
          {
              ["id"] = JsonSerializer.SerializeToElement(
                  new { type = "string" }),
          },
          Required = ["id"],
      },
  };

  const string SystemPrompt =
      "After each tool result, reflect on what it shows and "
      + "plan your next step before you act.";

  List<MessageParam> messages = [];

  async Task<Message> Send()
  {
      var response = await client.Messages.Create(new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 16000,
          Thinking = new ThinkingConfigAdaptive
          {
              Display = Display.Summarized,
          },
          System = SystemPrompt,
          Tools = [getRecord],
          Messages = messages,
      });
      foreach (var block in response.Content)
      {
          if (block.TryPickThinking(out var thinking)
              && thinking.Thinking != "")
              Console.WriteLine($"[thinking] {thinking.Thinking}");
          else if (block.TryPickToolUse(out var toolUse))
              Console.WriteLine($"[tool_use] {toolUse.Input["id"]}");
          else if (block.TryPickText(out var text))
              Console.WriteLine($"[text] {text.Text}");
      }
      return response;
  }

  async Task Ask(string question)
  {
      Console.WriteLine($"> {question}");
      messages.Add(new UserMessageParam { Content = question });
      while (true)
      {
          var response = await Send();
          // 将响应完整传回，包括 thinking 块
          messages.Add(new AssistantMessageParam
          {
              Content = response.Content
                  .Select(block => new ContentBlockParam(block.Json))
                  .ToList(),
          });
          if (response.StopReason != StopReason.ToolUse) break;
          List<ContentBlockParam> results = [];
          foreach (var block in response.Content)
          {
              if (!block.TryPickToolUse(out var toolUse)) continue;
              var id = toolUse.Input["id"].ToString();
              results.Add(new ToolResultBlockParam(toolUse.ID)
              {
                  Content = records.GetValueOrDefault(id, "Not found"),
              });
          }
          messages.Add(new UserMessageParam { Content = results });
      }
  }

  await Ask("Will product MUG-7 sell out before a reorder lands?");
  ```

  ```go Go
  var client = anthropic.NewClient()

  var records = map[string]string{
  	"MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
  	"MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
  	"SUP-2": "lead time: 4 weeks, minimum order: 200 units",
  }

  var getRecord = anthropic.ToolParam{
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
  }

  const systemPrompt = "After each tool result, reflect on what it shows " +
  	"and plan your next step before you act."

  var messages []anthropic.MessageParam

  func recordID(toolUse anthropic.ToolUseBlock) string {
  	var input struct {
  		ID string `json:"id"`
  	}
  	if err := json.Unmarshal(toolUse.Input, &input); err != nil {
  		log.Fatal(err)
  	}
  	return input.ID
  }

  func send() *anthropic.Message {
  	ctx := context.Background()
  	adaptive := &anthropic.ThinkingConfigAdaptiveParam{
  		Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  	}
  	response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 16000,
  		Thinking: anthropic.ThinkingConfigParamUnion{
  			OfAdaptive: adaptive,
  		},
  		System:   []anthropic.TextBlockParam{{Text: systemPrompt}},
  		Tools:    []anthropic.ToolUnionParam{{OfTool: &getRecord}},
  		Messages: messages,
  	})
  	if err != nil {
  		log.Fatal(err)
  	}
  	for _, block := range response.Content {
  		switch block := block.AsAny().(type) {
  		case anthropic.ThinkingBlock:
  			if block.Thinking != "" {
  				fmt.Println("[thinking]", block.Thinking)
  			}
  		case anthropic.ToolUseBlock:
  			fmt.Println("[tool_use]", recordID(block))
  		case anthropic.TextBlock:
  			fmt.Println("[text]", block.Text)
  		}
  	}
  	return response
  }

  func ask(question string) {
  	fmt.Println(">", question)
  	messages = append(
  		messages,
  		anthropic.NewUserMessage(anthropic.NewTextBlock(question)),
  	)
  	for {
  		response := send()
  		// 将响应完整发回，包括 thinking 块
  		messages = append(messages, response.ToParam())
  		if response.StopReason != anthropic.StopReasonToolUse {
  			break
  		}
  		var results []anthropic.ContentBlockParamUnion
  		for _, block := range response.Content {
  			if toolUse, ok := block.AsAny().(anthropic.ToolUseBlock); ok {
  				record, found := records[recordID(toolUse)]
  				if !found {
  					record = "Not found"
  				}
  				results = append(results, anthropic.NewToolResultBlock(
  					toolUse.ID, record, false,
  				))
  			}
  		}
  		messages = append(messages, anthropic.NewUserMessage(results...))
  	}
  }

  func main() {
  	ask("Will product MUG-7 sell out before a reorder lands?")
  }
  ```

  ```java Java
  final AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  final Map<String, String> records = Map.of(
      "MUG-7", "stock: 140, weekly sales: 45, supplier: SUP-2",
      "MUG-9", "stock: 300, weekly sales: 30, supplier: SUP-2",
      "SUP-2", "lead time: 4 weeks, minimum order: 200 units");

  final Tool getRecord = Tool.builder()
      .name("get_record")
      .description("Get a product or supplier record by ID.")
      .inputSchema(Tool.InputSchema.builder()
          .properties(
              JsonValue.from(Map.of("id", Map.of("type", "string"))))
          .required(List.of("id"))
          .build())
      .build();

  // builder 保存对话中的消息
  final MessageCreateParams.Builder params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder()
          .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
          .build())
      .system("After each tool result, reflect on what it shows and "
          + "plan your next step before you act.")
      .addTool(getRecord);

  String recordId(ToolUseBlock toolUse) {
      return String.valueOf(toolUse._input().convert(Map.class).get("id"));
  }

  Message send() {
      Message response = client.messages().create(params.build());
      for (var block : response.content()) {
          block.thinking()
              .filter(thinking -> !thinking.thinking().isEmpty())
              .ifPresent(thinking ->
                  IO.println("[thinking] " + thinking.thinking()));
          block.toolUse()
              .ifPresent(call -> IO.println("[tool_use] " + recordId(call)));
          block.text()
              .ifPresent(text -> IO.println("[text] " + text.text()));
      }
      return response;
  }

  void ask(String question) {
      IO.println("> " + question);
      params.addUserMessage(question);
      while (true) {
          Message response = send();
          // 将响应完整发回，包括 thinking 块
          params.addMessage(response);
          if (!StopReason.TOOL_USE.equals(
                  response.stopReason().orElse(null))) {
              break;
          }
          List<ContentBlockParam> results = new ArrayList<>();
          for (var block : response.content()) {
              block.toolUse().ifPresent(toolUse -> results.add(
                  ContentBlockParam.ofToolResult(
                      ToolResultBlockParam.builder()
                          .toolUseId(toolUse.id())
                          .content(records.getOrDefault(
                              recordId(toolUse), "Not found"))
                          .build())));
          }
          params.addUserMessageOfContentBlockParams(results);
      }
  }

  void main() {
      ask("Will product MUG-7 sell out before a reorder lands?");
  }
  ```

  ```php PHP
  $client = new Client();

  const RECORDS = [
      'MUG-7' => 'stock: 140, weekly sales: 45, supplier: SUP-2',
      'MUG-9' => 'stock: 300, weekly sales: 30, supplier: SUP-2',
      'SUP-2' => 'lead time: 4 weeks, minimum order: 200 units',
  ];

  const GET_RECORD = [
      'name' => 'get_record',
      'description' => 'Get a product or supplier record by ID.',
      'inputSchema' => [
          'type' => 'object',
          'properties' => ['id' => ['type' => 'string']],
          'required' => ['id'],
      ],
  ];

  const SYSTEM = 'After each tool result, reflect on what it shows and '
      . 'plan your next step before you act.';

  $messages = [];

  /** @param list<UserMessageParam|AssistantMessageParam> $messages */
  function send(Client $client, array $messages): Message
  {
      $response = $client->messages->create(
          model: Model::CLAUDE_OPUS_5_6,
          maxTokens: 16000,
          thinking: ['type' => 'adaptive', 'display' => 'summarized'],
          system: SYSTEM,
          tools: [GET_RECORD],
          messages: $messages,
      );
      foreach ($response->content as $block) {
          switch (true) {
              case $block instanceof \Anthropic\Messages\ThinkingBlock:
                  if ($block->thinking !== '') {
                      echo "[thinking] {$block->thinking}\n";
                  }
                  break;
              case $block instanceof \Anthropic\Messages\ToolUseBlock:
                  /** @var array{id: string} $input */
                  $input = $block->input;
                  echo "[tool_use] {$input['id']}\n";
                  break;
              case $block instanceof \Anthropic\Messages\TextBlock:
                  echo "[text] {$block->text}\n";
                  break;
          }
      }

      return $response;
  }

  /** @param list<UserMessageParam|AssistantMessageParam> $messages */
  function ask(Client $client, array &$messages, string $question): void
  {
      echo "> {$question}\n";
      $messages[] = UserMessageParam::with(content: $question);
      while (true) {
          $response = send($client, $messages);
          // 将响应完整发回，包括 thinking 块
          $messages[] = AssistantMessageParam::fromArray([
              'content' => $response->content,
          ]);
          if ($response->stopReason !== 'tool_use') {
              break;
          }
          $results = [];
          foreach ($response->content as $block) {
              if ($block instanceof \Anthropic\Messages\ToolUseBlock) {
                  /** @var array{id: string} $input */
                  $input = $block->input;
                  $results[] = ToolResultBlockParam::with(
                      toolUseID: $block->id,
                      content: RECORDS[$input['id']] ?? 'Not found',
                  );
              }
          }
          $messages[] = UserMessageParam::with(content: $results);
      }
  }

  ask(
      $client,
      $messages,
      'Will product MUG-7 sell out before a reorder lands?',
  );
  ```

  ```ruby Ruby
  CLIENT = Anthropic::Client.new

  RECORDS = {
    "MUG-7" => "stock: 140, weekly sales: 45, supplier: SUP-2",
    "MUG-9" => "stock: 300, weekly sales: 30, supplier: SUP-2",
    "SUP-2" => "lead time: 4 weeks, minimum order: 200 units"
  }

  GET_RECORD = {
    name: "get_record",
    description: "Get a product or supplier record by ID.",
    input_schema: {
      type: "object",
      properties: {id: {type: "string"}},
      required: ["id"]
    }
  }

  SYSTEM = "After each tool result, reflect on what it shows and " \
    "plan your next step before you act."

  def send_request(messages)
    response = CLIENT.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 16_000,
      thinking: {type: :adaptive, display: :summarized},
      system_: SYSTEM,
      tools: [GET_RECORD],
      messages: messages
    )
    response.content.each do |block|
      case block
      when Anthropic::Models::ThinkingBlock
        puts "[thinking] #{block.thinking}" unless block.thinking.empty?
      when Anthropic::Models::ToolUseBlock
        puts "[tool_use] #{block.input[:id]}"
      when Anthropic::Models::TextBlock
        puts "[text] #{block.text}"
      end
    end
    response
  end

  def ask(messages, question)
    puts "> #{question}"
    messages << {role: "user", content: question}
    loop do
      response = send_request(messages)
      # 将响应完整发回，包括 thinking 块
      messages << {role: "assistant", content: response.content}
      break unless response.stop_reason == :tool_use

      calls = response.content.grep(Anthropic::Models::ToolUseBlock)
      results = calls.map do |block|
        {
          type: "tool_result",
          tool_use_id: block.id,
          content: RECORDS.fetch(block.input[:id], "Not found")
        }
      end
      messages << {role: "user", content: results}
    end
  end

  messages = []
  ask(messages, "Will product MUG-7 sell out before a reorder lands?")
  ```

  ```rust Rust
  // cargo add anthropic schemars serde \
  //   --features anthropic/schemars,serde/derive
  // ...
  #[derive(Deserialize, JsonSchema)]
  struct GetRecord {
      id: String,
  }

  const SYSTEM: &str = "After each tool result, reflect on what it shows \
      and plan your next step before you act.";

  fn get_record(id: &str) -> &'static str {
      match id {
          "MUG-7" => "stock: 140, weekly sales: 45, supplier: SUP-2",
          "MUG-9" => "stock: 300, weekly sales: 30, supplier: SUP-2",
          "SUP-2" => "lead time: 4 weeks, minimum order: 200 units",
          _ => "Not found",
      }
  }

  async fn send(client: &Client, params: &MessageCreateParams) -> anthropic::Result<Message> {
      let response = client.messages().create(params).await?;
      for block in &response.content {
          match block {
              ContentBlock::Thinking(block) if !block.thinking.is_empty() => {
                  println!("[thinking] {}", block.thinking)
              }
              ContentBlock::ToolUse(block) => {
                  let GetRecord { id } = block.parse_input()?;
                  println!("[tool_use] {id}")
              }
              ContentBlock::Text(block) => {
                  println!("[text] {}", block.text)
              }
              _ => {}
          }
      }
      Ok(response)
  }

  async fn ask(
      client: &Client,
      params: &mut MessageCreateParams,
      question: &str,
  ) -> anthropic::Result<()> {
      println!("> {question}");
      params.messages.push(MessageParam::user(question));
      loop {
          let response = send(client, params).await?;
          // 将响应完整发回，包括 thinking 块
          params.messages.push(response.clone().into());
          if response.stop_reason != Some(StopReason::ToolUse) {
              break;
          }
          let tool_results: Vec<_> = response
              .tool_uses()
              .map(|call| match call.parse_input::<GetRecord>() {
                  Ok(input) => call.result(get_record(&input.id)),
                  Err(error) => call.error_result(error.to_string()),
              })
              .collect();
          params.messages.push(MessageParam::user(tool_results));
      }
      Ok(())
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let tool = Tool::for_type::<GetRecord>("get_record")
          .description("Get a product or supplier record by ID.");
      let thinking = ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized);

      // params 中保存对话的消息
      let mut params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(16_000)
          .messages([])
          .thinking(thinking)
          .system(SYSTEM)
          .add_tool(tool)
          .build();

      ask(
          &client,
          &mut params,
          "Will product MUG-7 sell out before a reorder lands?",
      )
      .await?;
      Ok(())
  }
  ```
</CodeGroup>

```text Output wrap
> Will product MUG-7 sell out before a reorder lands?
[thinking] I need the stock and sales for MUG-7 first.
[text] I'll start with the product record.
[tool_use] MUG-7
[thinking] 140 units at 45 a week is about 3 weeks. I need the lead time for SUP-2.
[text] Stock covers about 3 weeks. Next, I'll check the supplier.
[tool_use] SUP-2
[thinking] The lead time is 4 weeks, so there's a gap of about 1 week.
[text] Yes. MUG-7 sells out in about 3 weeks, and a reorder takes 4.
```

这三个请求构成一个助手轮次。Claude 在每个结果之后都会再次思考，这就是[交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/interleaved)。如果循环编辑或重建了思考块，API 将返回 400 错误。相关规则请参阅[思考与工具使用](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/tool-use)。

## 提出后续问题

智能体回答了一个问题。使用相同的 `messages` 提出第二个问题。历史记录中已经包含之前的思考，因此无需做其他更改。

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()

  RECORDS = {
      "MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
      "MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
      "SUP-2": "lead time: 4 weeks, minimum order: 200 units",
  }

  get_record: ToolParam = {
      "name": "get_record",
      "description": "Get a product or supplier record by ID.",
      "input_schema": {
          "type": "object",
          "properties": {"id": {"type": "string"}},
          "required": ["id"],
      },
  }

  SYSTEM = (
      "After each tool result, reflect on what it shows and "
      "plan your next step before you act."
  )

  messages: list[MessageParam] = []


  def send() -> Message:
      response = client.messages.create(
          model="claude-opus-5-6",
          max_tokens=16000,
          thinking={"type": "adaptive", "display": "summarized"},
          system=SYSTEM,
          tools=[get_record],
          messages=messages,
      )
      for block in response.content:
          match block.type:
              case "thinking" if block.thinking:
                  print(f"[thinking] {block.thinking}")
              case "tool_use":
                  print(f"[tool_use] {block.input['id']}")
              case "text":
                  print(f"[text] {block.text}")
      return response


  def ask(question: str) -> None:
      print(f"> {question}")
      messages.append({"role": "user", "content": question})
      while True:
          response = send()
          # 将完整响应原样发回，包括 thinking 块
          messages.append({"role": "assistant", "content": response.content})
          if response.stop_reason != "tool_use":
              break
          results: list[ToolResultBlockParam] = [
              {
                  "type": "tool_result",
                  "tool_use_id": block.id,
                  "content": RECORDS.get(str(block.input["id"]), "Not found"),
              }
              for block in response.content
              if block.type == "tool_use"
          ]
          messages.append({"role": "user", "content": results})


  ask("Will product MUG-7 sell out before a reorder lands?")
  ask("How about MUG-9? Can both share one order?")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const records: Record<string, string> = {
    "MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
    "MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
    "SUP-2": "lead time: 4 weeks, minimum order: 200 units"
  };

  const getRecord: Anthropic.Tool = {
    name: "get_record",
    description: "Get a product or supplier record by ID.",
    input_schema: {
      type: "object",
      properties: { id: { type: "string" } },
      required: ["id"]
    }
  };

  const system =
    "After each tool result, reflect on what it shows and " +
    "plan your next step before you act.";

  const messages: Anthropic.MessageParam[] = [];

  async function send(): Promise<Anthropic.Message> {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 16000,
      thinking: { type: "adaptive", display: "summarized" },
      system,
      tools: [getRecord],
      messages
    });
    for (const block of response.content) {
      switch (block.type) {
        case "thinking":
          if (block.thinking) {
            console.log(`[thinking] ${block.thinking}`);
          }
          break;
        case "tool_use":
          console.log(`[tool_use] ${(block.input as { id: string }).id}`);
          break;
        case "text":
          console.log(`[text] ${block.text}`);
          break;
      }
    }
    return response;
  }

  async function ask(question: string): Promise<void> {
    console.log(`> ${question}`);
    messages.push({ role: "user", content: question });
    while (true) {
      const response = await send();
      // 将响应完整发回，包括 thinking 块
      messages.push({ role: "assistant", content: response.content });
      if (response.stop_reason !== "tool_use") {
        break;
      }
      const results: Anthropic.ToolResultBlockParam[] = [];
      for (const block of response.content) {
        if (block.type !== "tool_use") {
          continue;
        }
        const { id } = block.input as { id: string };
        results.push({
          type: "tool_result",
          tool_use_id: block.id,
          content: records[id] ?? "Not found"
        });
      }
      messages.push({ role: "user", content: results });
    }
  }

  await ask("Will product MUG-7 sell out before a reorder lands?");
  await ask("How about MUG-9? Can both share one order?");
  ```

  ```csharp C#
  AnthropicClient client = new();

  var records = new Dictionary<string, string>
  {
      ["MUG-7"] = "stock: 140, weekly sales: 45, supplier: SUP-2",
      ["MUG-9"] = "stock: 300, weekly sales: 30, supplier: SUP-2",
      ["SUP-2"] = "lead time: 4 weeks, minimum order: 200 units",
  };

  var getRecord = new Tool
  {
      Name = "get_record",
      Description = "Get a product or supplier record by ID.",
      InputSchema = new InputSchema
      {
          Properties = new Dictionary<string, JsonElement>
          {
              ["id"] = JsonSerializer.SerializeToElement(
                  new { type = "string" }),
          },
          Required = ["id"],
      },
  };

  const string SystemPrompt =
      "After each tool result, reflect on what it shows and "
      + "plan your next step before you act.";

  List<MessageParam> messages = [];

  async Task<Message> Send()
  {
      var response = await client.Messages.Create(new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 16000,
          Thinking = new ThinkingConfigAdaptive
          {
              Display = Display.Summarized,
          },
          System = SystemPrompt,
          Tools = [getRecord],
          Messages = messages,
      });
      foreach (var block in response.Content)
      {
          if (block.TryPickThinking(out var thinking)
              && thinking.Thinking != "")
              Console.WriteLine($"[thinking] {thinking.Thinking}");
          else if (block.TryPickToolUse(out var toolUse))
              Console.WriteLine($"[tool_use] {toolUse.Input["id"]}");
          else if (block.TryPickText(out var text))
              Console.WriteLine($"[text] {text.Text}");
      }
      return response;
  }

  async Task Ask(string question)
  {
      Console.WriteLine($"> {question}");
      messages.Add(new UserMessageParam { Content = question });
      while (true)
      {
          var response = await Send();
          // 将响应完整发回，包括 thinking 块
          messages.Add(new AssistantMessageParam
          {
              Content = response.Content
                  .Select(block => new ContentBlockParam(block.Json))
                  .ToList(),
          });
          if (response.StopReason != StopReason.ToolUse) break;
          List<ContentBlockParam> results = [];
          foreach (var block in response.Content)
          {
              if (!block.TryPickToolUse(out var toolUse)) continue;
              var id = toolUse.Input["id"].ToString();
              results.Add(new ToolResultBlockParam(toolUse.ID)
              {
                  Content = records.GetValueOrDefault(id, "Not found"),
              });
          }
          messages.Add(new UserMessageParam { Content = results });
      }
  }

  await Ask("Will product MUG-7 sell out before a reorder lands?");
  await Ask("How about MUG-9? Can both share one order?");
  ```

  ```go Go
  var client = anthropic.NewClient()

  var records = map[string]string{
  	"MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
  	"MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
  	"SUP-2": "lead time: 4 weeks, minimum order: 200 units",
  }

  var getRecord = anthropic.ToolParam{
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
  }

  const systemPrompt = "After each tool result, reflect on what it shows " +
  	"and plan your next step before you act."

  var messages []anthropic.MessageParam

  func recordID(toolUse anthropic.ToolUseBlock) string {
  	var input struct {
  		ID string `json:"id"`
  	}
  	if err := json.Unmarshal(toolUse.Input, &input); err != nil {
  		log.Fatal(err)
  	}
  	return input.ID
  }

  func send() *anthropic.Message {
  	ctx := context.Background()
  	adaptive := &anthropic.ThinkingConfigAdaptiveParam{
  		Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  	}
  	response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 16000,
  		Thinking: anthropic.ThinkingConfigParamUnion{
  			OfAdaptive: adaptive,
  		},
  		System:   []anthropic.TextBlockParam{{Text: systemPrompt}},
  		Tools:    []anthropic.ToolUnionParam{{OfTool: &getRecord}},
  		Messages: messages,
  	})
  	if err != nil {
  		log.Fatal(err)
  	}
  	for _, block := range response.Content {
  		switch block := block.AsAny().(type) {
  		case anthropic.ThinkingBlock:
  			if block.Thinking != "" {
  				fmt.Println("[thinking]", block.Thinking)
  			}
  		case anthropic.ToolUseBlock:
  			fmt.Println("[tool_use]", recordID(block))
  		case anthropic.TextBlock:
  			fmt.Println("[text]", block.Text)
  		}
  	}
  	return response
  }

  func ask(question string) {
  	fmt.Println(">", question)
  	messages = append(
  		messages,
  		anthropic.NewUserMessage(anthropic.NewTextBlock(question)),
  	)
  	for {
  		response := send()
  		// 将响应完整发回，包括 thinking 块
  		messages = append(messages, response.ToParam())
  		if response.StopReason != anthropic.StopReasonToolUse {
  			break
  		}
  		var results []anthropic.ContentBlockParamUnion
  		for _, block := range response.Content {
  			if toolUse, ok := block.AsAny().(anthropic.ToolUseBlock); ok {
  				record, found := records[recordID(toolUse)]
  				if !found {
  					record = "Not found"
  				}
  				results = append(results, anthropic.NewToolResultBlock(
  					toolUse.ID, record, false,
  				))
  			}
  		}
  		messages = append(messages, anthropic.NewUserMessage(results...))
  	}
  }

  func main() {
  	ask("Will product MUG-7 sell out before a reorder lands?")
  	ask("How about MUG-9? Can both share one order?")
  }
  ```

  ```java Java
  final AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  final Map<String, String> records = Map.of(
      "MUG-7", "stock: 140, weekly sales: 45, supplier: SUP-2",
      "MUG-9", "stock: 300, weekly sales: 30, supplier: SUP-2",
      "SUP-2", "lead time: 4 weeks, minimum order: 200 units");

  final Tool getRecord = Tool.builder()
      .name("get_record")
      .description("Get a product or supplier record by ID.")
      .inputSchema(Tool.InputSchema.builder()
          .properties(
              JsonValue.from(Map.of("id", Map.of("type", "string"))))
          .required(List.of("id"))
          .build())
      .build();

  // builder 保存对话中的消息
  final MessageCreateParams.Builder params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder()
          .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
          .build())
      .system("After each tool result, reflect on what it shows and "
          + "plan your next step before you act.")
      .addTool(getRecord);

  String recordId(ToolUseBlock toolUse) {
      return String.valueOf(toolUse._input().convert(Map.class).get("id"));
  }

  Message send() {
      Message response = client.messages().create(params.build());
      for (var block : response.content()) {
          block.thinking()
              .filter(thinking -> !thinking.thinking().isEmpty())
              .ifPresent(thinking ->
                  IO.println("[thinking] " + thinking.thinking()));
          block.toolUse()
              .ifPresent(call -> IO.println("[tool_use] " + recordId(call)));
          block.text()
              .ifPresent(text -> IO.println("[text] " + text.text()));
      }
      return response;
  }

  void ask(String question) {
      IO.println("> " + question);
      params.addUserMessage(question);
      while (true) {
          Message response = send();
          // 将响应完整发回，包括 thinking 块
          params.addMessage(response);
          if (!StopReason.TOOL_USE.equals(
                  response.stopReason().orElse(null))) {
              break;
          }
          List<ContentBlockParam> results = new ArrayList<>();
          for (var block : response.content()) {
              block.toolUse().ifPresent(toolUse -> results.add(
                  ContentBlockParam.ofToolResult(
                      ToolResultBlockParam.builder()
                          .toolUseId(toolUse.id())
                          .content(records.getOrDefault(
                              recordId(toolUse), "Not found"))
                          .build())));
          }
          params.addUserMessageOfContentBlockParams(results);
      }
  }

  void main() {
      ask("Will product MUG-7 sell out before a reorder lands?");
      ask("How about MUG-9? Can both share one order?");
  }
  ```

  ```php PHP
  $client = new Client();

  const RECORDS = [
      'MUG-7' => 'stock: 140, weekly sales: 45, supplier: SUP-2',
      'MUG-9' => 'stock: 300, weekly sales: 30, supplier: SUP-2',
      'SUP-2' => 'lead time: 4 weeks, minimum order: 200 units',
  ];

  const GET_RECORD = [
      'name' => 'get_record',
      'description' => 'Get a product or supplier record by ID.',
      'inputSchema' => [
          'type' => 'object',
          'properties' => ['id' => ['type' => 'string']],
          'required' => ['id'],
      ],
  ];

  const SYSTEM = 'After each tool result, reflect on what it shows and '
      . 'plan your next step before you act.';

  $messages = [];

  /** @param list<UserMessageParam|AssistantMessageParam> $messages */
  function send(Client $client, array $messages): Message
  {
      $response = $client->messages->create(
          model: Model::CLAUDE_OPUS_5_6,
          maxTokens: 16000,
          thinking: ['type' => 'adaptive', 'display' => 'summarized'],
          system: SYSTEM,
          tools: [GET_RECORD],
          messages: $messages,
      );
      foreach ($response->content as $block) {
          switch (true) {
              case $block instanceof \Anthropic\Messages\ThinkingBlock:
                  if ($block->thinking !== '') {
                      echo "[thinking] {$block->thinking}\n";
                  }
                  break;
              case $block instanceof \Anthropic\Messages\ToolUseBlock:
                  /** @var array{id: string} $input */
                  $input = $block->input;
                  echo "[tool_use] {$input['id']}\n";
                  break;
              case $block instanceof \Anthropic\Messages\TextBlock:
                  echo "[text] {$block->text}\n";
                  break;
          }
      }

      return $response;
  }

  /** @param list<UserMessageParam|AssistantMessageParam> $messages */
  function ask(Client $client, array &$messages, string $question): void
  {
      echo "> {$question}\n";
      $messages[] = UserMessageParam::with(content: $question);
      while (true) {
          $response = send($client, $messages);
          // 将响应完整发回，包括 thinking 块
          $messages[] = AssistantMessageParam::fromArray([
              'content' => $response->content,
          ]);
          if ($response->stopReason !== 'tool_use') {
              break;
          }
          $results = [];
          foreach ($response->content as $block) {
              if ($block instanceof \Anthropic\Messages\ToolUseBlock) {
                  /** @var array{id: string} $input */
                  $input = $block->input;
                  $results[] = ToolResultBlockParam::with(
                      toolUseID: $block->id,
                      content: RECORDS[$input['id']] ?? 'Not found',
                  );
              }
          }
          $messages[] = UserMessageParam::with(content: $results);
      }
  }

  ask(
      $client,
      $messages,
      'Will product MUG-7 sell out before a reorder lands?',
  );
  ask($client, $messages, 'How about MUG-9? Can both share one order?');
  ```

  ```ruby Ruby
  CLIENT = Anthropic::Client.new

  RECORDS = {
    "MUG-7" => "stock: 140, weekly sales: 45, supplier: SUP-2",
    "MUG-9" => "stock: 300, weekly sales: 30, supplier: SUP-2",
    "SUP-2" => "lead time: 4 weeks, minimum order: 200 units"
  }

  GET_RECORD = {
    name: "get_record",
    description: "Get a product or supplier record by ID.",
    input_schema: {
      type: "object",
      properties: {id: {type: "string"}},
      required: ["id"]
    }
  }

  SYSTEM = "After each tool result, reflect on what it shows and " \
    "plan your next step before you act."

  def send_request(messages)
    response = CLIENT.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 16_000,
      thinking: {type: :adaptive, display: :summarized},
      system_: SYSTEM,
      tools: [GET_RECORD],
      messages: messages
    )
    response.content.each do |block|
      case block
      when Anthropic::Models::ThinkingBlock
        puts "[thinking] #{block.thinking}" unless block.thinking.empty?
      when Anthropic::Models::ToolUseBlock
        puts "[tool_use] #{block.input[:id]}"
      when Anthropic::Models::TextBlock
        puts "[text] #{block.text}"
      end
    end
    response
  end

  def ask(messages, question)
    puts "> #{question}"
    messages << {role: "user", content: question}
    loop do
      response = send_request(messages)
      # 将响应完整发回，包括 thinking 块
      messages << {role: "assistant", content: response.content}
      break unless response.stop_reason == :tool_use

      calls = response.content.grep(Anthropic::Models::ToolUseBlock)
      results = calls.map do |block|
        {
          type: "tool_result",
          tool_use_id: block.id,
          content: RECORDS.fetch(block.input[:id], "Not found")
        }
      end
      messages << {role: "user", content: results}
    end
  end

  messages = []
  ask(messages, "Will product MUG-7 sell out before a reorder lands?")
  ask(messages, "How about MUG-9? Can both share one order?")
  ```

  ```rust Rust
  // cargo add anthropic schemars serde \
  //   --features anthropic/schemars,serde/derive
  // ...
  #[derive(Deserialize, JsonSchema)]
  struct GetRecord {
      id: String,
  }

  const SYSTEM: &str = "After each tool result, reflect on what it shows \
      and plan your next step before you act.";

  fn get_record(id: &str) -> &'static str {
      match id {
          "MUG-7" => "stock: 140, weekly sales: 45, supplier: SUP-2",
          "MUG-9" => "stock: 300, weekly sales: 30, supplier: SUP-2",
          "SUP-2" => "lead time: 4 weeks, minimum order: 200 units",
          _ => "Not found",
      }
  }

  async fn send(client: &Client, params: &MessageCreateParams) -> anthropic::Result<Message> {
      let response = client.messages().create(params).await?;
      for block in &response.content {
          match block {
              ContentBlock::Thinking(block) if !block.thinking.is_empty() => {
                  println!("[thinking] {}", block.thinking)
              }
              ContentBlock::ToolUse(block) => {
                  let GetRecord { id } = block.parse_input()?;
                  println!("[tool_use] {id}")
              }
              ContentBlock::Text(block) => {
                  println!("[text] {}", block.text)
              }
              _ => {}
          }
      }
      Ok(response)
  }

  async fn ask(
      client: &Client,
      params: &mut MessageCreateParams,
      question: &str,
  ) -> anthropic::Result<()> {
      println!("> {question}");
      params.messages.push(MessageParam::user(question));
      loop {
          let response = send(client, params).await?;
          // 将响应完整发回，包括 thinking 块
          params.messages.push(response.clone().into());
          if response.stop_reason != Some(StopReason::ToolUse) {
              break;
          }
          let tool_results: Vec<_> = response
              .tool_uses()
              .map(|call| match call.parse_input::<GetRecord>() {
                  Ok(input) => call.result(get_record(&input.id)),
                  Err(error) => call.error_result(error.to_string()),
              })
              .collect();
          params.messages.push(MessageParam::user(tool_results));
      }
      Ok(())
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let tool = Tool::for_type::<GetRecord>("get_record")
          .description("Get a product or supplier record by ID.");
      let thinking = ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized);

      // params 中包含对话的消息
      let mut params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(16_000)
          .messages([])
          .thinking(thinking)
          .system(SYSTEM)
          .add_tool(tool)
          .build();

      ask(
          &client,
          &mut params,
          "Will product MUG-7 sell out before a reorder lands?",
      )
      .await?;
      ask(
          &client,
          &mut params,
          "How about MUG-9? Can both share one order?",
      )
      .await?;
      Ok(())
  }
  ```
</CodeGroup>

```text Output wrap
> Will product MUG-7 sell out before a reorder lands?
...
> How about MUG-9? Can both share one order?
[tool_use] MUG-9
[thinking] 300 units at 30 a week is 10 weeks. Both come from SUP-2, with a 200-unit minimum.
[text] MUG-9 has about 10 weeks of stock. Both come from SUP-2, so they can share an order.
```

Claude 不会再次查找供应商，因为该结果已在历史记录中。本轮的第一个响应没有思考块，循环无需特殊处理即可应对这种情况。请持续向历史记录中添加内容，不要编辑它，因为[保留思考](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking)会将每个块与其之前的内容关联起来。

## 衡量每一轮中的思考

摘要并不显示思考的成本。请汇总每一轮中各个请求的输出令牌和思考令牌。

<CodeGroup exclude="shell">
  ```python Python
  client = anthropic.Anthropic()

  RECORDS = {
      "MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
      "MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
      "SUP-2": "lead time: 4 weeks, minimum order: 200 units",
  }

  get_record: ToolParam = {
      "name": "get_record",
      "description": "Get a product or supplier record by ID.",
      "input_schema": {
          "type": "object",
          "properties": {"id": {"type": "string"}},
          "required": ["id"],
      },
  }

  SYSTEM = (
      "After each tool result, reflect on what it shows and "
      "plan your next step before you act."
  )

  messages: list[MessageParam] = []


  def send() -> Message:
      response = client.messages.create(
          model="claude-opus-5-6",
          max_tokens=16000,
          thinking={"type": "adaptive", "display": "summarized"},
          system=SYSTEM,
          tools=[get_record],
          messages=messages,
      )
      for block in response.content:
          match block.type:
              case "thinking" if block.thinking:
                  print(f"[thinking] {block.thinking}")
              case "tool_use":
                  print(f"[tool_use] {block.input['id']}")
              case "text":
                  print(f"[text] {block.text}")
      return response


  def ask(question: str) -> None:
      print(f"> {question}")
      messages.append({"role": "user", "content": question})
      output = thinking = 0
      while True:
          response = send()
          output += response.usage.output_tokens
          if details := response.usage.output_tokens_details:
              thinking += details.thinking_tokens
          # 将完整响应原样发回，包括 thinking 块
          messages.append({"role": "assistant", "content": response.content})
          if response.stop_reason != "tool_use":
              break
          results: list[ToolResultBlockParam] = [
              {
                  "type": "tool_result",
                  "tool_use_id": block.id,
                  "content": RECORDS.get(str(block.input["id"]), "Not found"),
              }
              for block in response.content
              if block.type == "tool_use"
          ]
          messages.append({"role": "user", "content": results})
      print(f"Turn: {output} output tokens, {thinking} for thinking")


  ask("Will product MUG-7 sell out before a reorder lands?")
  ask("How about MUG-9? Can both share one order?")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const records: Record<string, string> = {
    "MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
    "MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
    "SUP-2": "lead time: 4 weeks, minimum order: 200 units"
  };

  const getRecord: Anthropic.Tool = {
    name: "get_record",
    description: "Get a product or supplier record by ID.",
    input_schema: {
      type: "object",
      properties: { id: { type: "string" } },
      required: ["id"]
    }
  };

  const system =
    "After each tool result, reflect on what it shows and " +
    "plan your next step before you act.";

  const messages: Anthropic.MessageParam[] = [];

  async function send(): Promise<Anthropic.Message> {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 16000,
      thinking: { type: "adaptive", display: "summarized" },
      system,
      tools: [getRecord],
      messages
    });
    for (const block of response.content) {
      switch (block.type) {
        case "thinking":
          if (block.thinking) {
            console.log(`[thinking] ${block.thinking}`);
          }
          break;
        case "tool_use":
          console.log(`[tool_use] ${(block.input as { id: string }).id}`);
          break;
        case "text":
          console.log(`[text] ${block.text}`);
          break;
      }
    }
    return response;
  }

  async function ask(question: string): Promise<void> {
    console.log(`> ${question}`);
    messages.push({ role: "user", content: question });
    let output = 0;
    let thinking = 0;
    while (true) {
      const response = await send();
      output += response.usage.output_tokens;
      thinking += response.usage.output_tokens_details?.thinking_tokens ?? 0;
      // 将完整响应原样发回，包括 thinking 块
      messages.push({ role: "assistant", content: response.content });
      if (response.stop_reason !== "tool_use") {
        break;
      }
      const results: Anthropic.ToolResultBlockParam[] = [];
      for (const block of response.content) {
        if (block.type !== "tool_use") {
          continue;
        }
        const { id } = block.input as { id: string };
        results.push({
          type: "tool_result",
          tool_use_id: block.id,
          content: records[id] ?? "Not found"
        });
      }
      messages.push({ role: "user", content: results });
    }
    console.log(`Turn: ${output} output tokens, ${thinking} for thinking`);
  }

  await ask("Will product MUG-7 sell out before a reorder lands?");
  await ask("How about MUG-9? Can both share one order?");
  ```

  ```csharp C#
  AnthropicClient client = new();

  var records = new Dictionary<string, string>
  {
      ["MUG-7"] = "stock: 140, weekly sales: 45, supplier: SUP-2",
      ["MUG-9"] = "stock: 300, weekly sales: 30, supplier: SUP-2",
      ["SUP-2"] = "lead time: 4 weeks, minimum order: 200 units",
  };

  var getRecord = new Tool
  {
      Name = "get_record",
      Description = "Get a product or supplier record by ID.",
      InputSchema = new InputSchema
      {
          Properties = new Dictionary<string, JsonElement>
          {
              ["id"] = JsonSerializer.SerializeToElement(
                  new { type = "string" }),
          },
          Required = ["id"],
      },
  };

  const string SystemPrompt =
      "After each tool result, reflect on what it shows and "
      + "plan your next step before you act.";

  List<MessageParam> messages = [];

  async Task<Message> Send()
  {
      var response = await client.Messages.Create(new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 16000,
          Thinking = new ThinkingConfigAdaptive
          {
              Display = Display.Summarized,
          },
          System = SystemPrompt,
          Tools = [getRecord],
          Messages = messages,
      });
      foreach (var block in response.Content)
      {
          if (block.TryPickThinking(out var thinking)
              && thinking.Thinking != "")
              Console.WriteLine($"[thinking] {thinking.Thinking}");
          else if (block.TryPickToolUse(out var toolUse))
              Console.WriteLine($"[tool_use] {toolUse.Input["id"]}");
          else if (block.TryPickText(out var text))
              Console.WriteLine($"[text] {text.Text}");
      }
      return response;
  }

  async Task Ask(string question)
  {
      Console.WriteLine($"> {question}");
      messages.Add(new UserMessageParam { Content = question });
      long output = 0, thinking = 0;
      while (true)
      {
          var response = await Send();
          output += response.Usage.OutputTokens;
          thinking +=
              response.Usage.OutputTokensDetails?.ThinkingTokens ?? 0;
          // 将响应完整发回，包括 thinking 块
          messages.Add(new AssistantMessageParam
          {
              Content = response.Content
                  .Select(block => new ContentBlockParam(block.Json))
                  .ToList(),
          });
          if (response.StopReason != StopReason.ToolUse) break;
          List<ContentBlockParam> results = [];
          foreach (var block in response.Content)
          {
              if (!block.TryPickToolUse(out var toolUse)) continue;
              var id = toolUse.Input["id"].ToString();
              results.Add(new ToolResultBlockParam(toolUse.ID)
              {
                  Content = records.GetValueOrDefault(id, "Not found"),
              });
          }
          messages.Add(new UserMessageParam { Content = results });
      }
      Console.WriteLine(
          $"Turn: {output} output tokens, {thinking} for thinking");
  }

  await Ask("Will product MUG-7 sell out before a reorder lands?");
  await Ask("How about MUG-9? Can both share one order?");
  ```

  ```go Go
  var client = anthropic.NewClient()

  var records = map[string]string{
  	"MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
  	"MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
  	"SUP-2": "lead time: 4 weeks, minimum order: 200 units",
  }

  var getRecord = anthropic.ToolParam{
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
  }

  const systemPrompt = "After each tool result, reflect on what it shows " +
  	"and plan your next step before you act."

  var messages []anthropic.MessageParam

  func recordID(toolUse anthropic.ToolUseBlock) string {
  	var input struct {
  		ID string `json:"id"`
  	}
  	if err := json.Unmarshal(toolUse.Input, &input); err != nil {
  		log.Fatal(err)
  	}
  	return input.ID
  }

  func send() *anthropic.Message {
  	ctx := context.Background()
  	adaptive := &anthropic.ThinkingConfigAdaptiveParam{
  		Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  	}
  	response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 16000,
  		Thinking: anthropic.ThinkingConfigParamUnion{
  			OfAdaptive: adaptive,
  		},
  		System:   []anthropic.TextBlockParam{{Text: systemPrompt}},
  		Tools:    []anthropic.ToolUnionParam{{OfTool: &getRecord}},
  		Messages: messages,
  	})
  	if err != nil {
  		log.Fatal(err)
  	}
  	for _, block := range response.Content {
  		switch block := block.AsAny().(type) {
  		case anthropic.ThinkingBlock:
  			if block.Thinking != "" {
  				fmt.Println("[thinking]", block.Thinking)
  			}
  		case anthropic.ToolUseBlock:
  			fmt.Println("[tool_use]", recordID(block))
  		case anthropic.TextBlock:
  			fmt.Println("[text]", block.Text)
  		}
  	}
  	return response
  }

  func ask(question string) {
  	fmt.Println(">", question)
  	messages = append(
  		messages,
  		anthropic.NewUserMessage(anthropic.NewTextBlock(question)),
  	)
  	var output, thinking int64
  	for {
  		response := send()
  		output += response.Usage.OutputTokens
  		thinking += response.Usage.OutputTokensDetails.ThinkingTokens
  		// 将响应完整发回，包括 thinking 块
  		messages = append(messages, response.ToParam())
  		if response.StopReason != anthropic.StopReasonToolUse {
  			break
  		}
  		var results []anthropic.ContentBlockParamUnion
  		for _, block := range response.Content {
  			if toolUse, ok := block.AsAny().(anthropic.ToolUseBlock); ok {
  				record, found := records[recordID(toolUse)]
  				if !found {
  					record = "Not found"
  				}
  				results = append(results, anthropic.NewToolResultBlock(
  					toolUse.ID, record, false,
  				))
  			}
  		}
  		messages = append(messages, anthropic.NewUserMessage(results...))
  	}
  	fmt.Printf(
  		"Turn: %d output tokens, %d for thinking\n", output, thinking,
  	)
  }

  func main() {
  	ask("Will product MUG-7 sell out before a reorder lands?")
  	ask("How about MUG-9? Can both share one order?")
  }
  ```

  ```java Java
  final AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  final Map<String, String> records = Map.of(
      "MUG-7", "stock: 140, weekly sales: 45, supplier: SUP-2",
      "MUG-9", "stock: 300, weekly sales: 30, supplier: SUP-2",
      "SUP-2", "lead time: 4 weeks, minimum order: 200 units");

  final Tool getRecord = Tool.builder()
      .name("get_record")
      .description("Get a product or supplier record by ID.")
      .inputSchema(Tool.InputSchema.builder()
          .properties(
              JsonValue.from(Map.of("id", Map.of("type", "string"))))
          .required(List.of("id"))
          .build())
      .build();

  // 构建器保存对话中的消息
  final MessageCreateParams.Builder params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder()
          .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
          .build())
      .system("After each tool result, reflect on what it shows and "
          + "plan your next step before you act.")
      .addTool(getRecord);

  String recordId(ToolUseBlock toolUse) {
      return String.valueOf(toolUse._input().convert(Map.class).get("id"));
  }

  Message send() {
      Message response = client.messages().create(params.build());
      for (var block : response.content()) {
          block.thinking()
              .filter(thinking -> !thinking.thinking().isEmpty())
              .ifPresent(thinking ->
                  IO.println("[thinking] " + thinking.thinking()));
          block.toolUse()
              .ifPresent(call -> IO.println("[tool_use] " + recordId(call)));
          block.text()
              .ifPresent(text -> IO.println("[text] " + text.text()));
      }
      return response;
  }

  void ask(String question) {
      IO.println("> " + question);
      params.addUserMessage(question);
      long output = 0, thinking = 0;
      while (true) {
          Message response = send();
          output += response.usage().outputTokens();
          thinking += response.usage().outputTokensDetails()
              .map(details -> details.thinkingTokens())
              .orElse(0L);
          // 将响应完整发回，包括思考块
          params.addMessage(response);
          if (!StopReason.TOOL_USE.equals(
                  response.stopReason().orElse(null))) {
              break;
          }
          List<ContentBlockParam> results = new ArrayList<>();
          for (var block : response.content()) {
              block.toolUse().ifPresent(toolUse -> results.add(
                  ContentBlockParam.ofToolResult(
                      ToolResultBlockParam.builder()
                          .toolUseId(toolUse.id())
                          .content(records.getOrDefault(
                              recordId(toolUse), "Not found"))
                          .build())));
          }
          params.addUserMessageOfContentBlockParams(results);
      }
      IO.println("Turn: " + output + " output tokens, "
          + thinking + " for thinking");
  }

  void main() {
      ask("Will product MUG-7 sell out before a reorder lands?");
      ask("How about MUG-9? Can both share one order?");
  }
  ```

  ```php PHP
  $client = new Client();

  const RECORDS = [
      'MUG-7' => 'stock: 140, weekly sales: 45, supplier: SUP-2',
      'MUG-9' => 'stock: 300, weekly sales: 30, supplier: SUP-2',
      'SUP-2' => 'lead time: 4 weeks, minimum order: 200 units',
  ];

  const GET_RECORD = [
      'name' => 'get_record',
      'description' => 'Get a product or supplier record by ID.',
      'inputSchema' => [
          'type' => 'object',
          'properties' => ['id' => ['type' => 'string']],
          'required' => ['id'],
      ],
  ];

  const SYSTEM = 'After each tool result, reflect on what it shows and '
      . 'plan your next step before you act.';

  $messages = [];

  /** @param list<UserMessageParam|AssistantMessageParam> $messages */
  function send(Client $client, array $messages): Message
  {
      $response = $client->messages->create(
          model: Model::CLAUDE_OPUS_5_6,
          maxTokens: 16000,
          thinking: ['type' => 'adaptive', 'display' => 'summarized'],
          system: SYSTEM,
          tools: [GET_RECORD],
          messages: $messages,
      );
      foreach ($response->content as $block) {
          switch (true) {
              case $block instanceof \Anthropic\Messages\ThinkingBlock:
                  if ($block->thinking !== '') {
                      echo "[thinking] {$block->thinking}\n";
                  }
                  break;
              case $block instanceof \Anthropic\Messages\ToolUseBlock:
                  /** @var array{id: string} $input */
                  $input = $block->input;
                  echo "[tool_use] {$input['id']}\n";
                  break;
              case $block instanceof \Anthropic\Messages\TextBlock:
                  echo "[text] {$block->text}\n";
                  break;
          }
      }

      return $response;
  }

  /** @param list<UserMessageParam|AssistantMessageParam> $messages */
  function ask(Client $client, array &$messages, string $question): void
  {
      echo "> {$question}\n";
      $messages[] = UserMessageParam::with(content: $question);
      $output = $thinking = 0;
      while (true) {
          $response = send($client, $messages);
          $output += $response->usage->outputTokens;
          $details = $response->usage->outputTokensDetails;
          $thinking += $details === null ? 0 : $details->thinkingTokens;
          // 将完整响应原样发回，包括 thinking 块
          $messages[] = AssistantMessageParam::fromArray([
              'content' => $response->content,
          ]);
          if ($response->stopReason !== 'tool_use') {
              break;
          }
          $results = [];
          foreach ($response->content as $block) {
              if ($block instanceof \Anthropic\Messages\ToolUseBlock) {
                  /** @var array{id: string} $input */
                  $input = $block->input;
                  $results[] = ToolResultBlockParam::with(
                      toolUseID: $block->id,
                      content: RECORDS[$input['id']] ?? 'Not found',
                  );
              }
          }
          $messages[] = UserMessageParam::with(content: $results);
      }
      echo "Turn: {$output} output tokens, {$thinking} for thinking\n";
  }

  ask(
      $client,
      $messages,
      'Will product MUG-7 sell out before a reorder lands?',
  );
  ask($client, $messages, 'How about MUG-9? Can both share one order?');
  ```

  ```ruby Ruby
  CLIENT = Anthropic::Client.new

  RECORDS = {
    "MUG-7" => "stock: 140, weekly sales: 45, supplier: SUP-2",
    "MUG-9" => "stock: 300, weekly sales: 30, supplier: SUP-2",
    "SUP-2" => "lead time: 4 weeks, minimum order: 200 units"
  }

  GET_RECORD = {
    name: "get_record",
    description: "Get a product or supplier record by ID.",
    input_schema: {
      type: "object",
      properties: {id: {type: "string"}},
      required: ["id"]
    }
  }

  SYSTEM = "After each tool result, reflect on what it shows and " \
    "plan your next step before you act."

  def send_request(messages)
    response = CLIENT.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 16_000,
      thinking: {type: :adaptive, display: :summarized},
      system_: SYSTEM,
      tools: [GET_RECORD],
      messages: messages
    )
    response.content.each do |block|
      case block
      when Anthropic::Models::ThinkingBlock
        puts "[thinking] #{block.thinking}" unless block.thinking.empty?
      when Anthropic::Models::ToolUseBlock
        puts "[tool_use] #{block.input[:id]}"
      when Anthropic::Models::TextBlock
        puts "[text] #{block.text}"
      end
    end
    response
  end

  def ask(messages, question)
    puts "> #{question}"
    messages << {role: "user", content: question}
    output = thinking = 0
    loop do
      response = send_request(messages)
      output += response.usage.output_tokens
      thinking += response.usage.output_tokens_details&.thinking_tokens || 0
      # 将完整响应原样发回，包括 thinking 块
      messages << {role: "assistant", content: response.content}
      break unless response.stop_reason == :tool_use

      calls = response.content.grep(Anthropic::Models::ToolUseBlock)
      results = calls.map do |block|
        {
          type: "tool_result",
          tool_use_id: block.id,
          content: RECORDS.fetch(block.input[:id], "Not found")
        }
      end
      messages << {role: "user", content: results}
    end
    puts "Turn: #{output} output tokens, #{thinking} for thinking"
  end

  messages = []
  ask(messages, "Will product MUG-7 sell out before a reorder lands?")
  ask(messages, "How about MUG-9? Can both share one order?")
  ```

  ```rust Rust
  // cargo add anthropic schemars serde \
  //   --features anthropic/schemars,serde/derive
  // ...
  #[derive(Deserialize, JsonSchema)]
  struct GetRecord {
      id: String,
  }

  const SYSTEM: &str = "After each tool result, reflect on what it shows \
      and plan your next step before you act.";

  fn get_record(id: &str) -> &'static str {
      match id {
          "MUG-7" => "stock: 140, weekly sales: 45, supplier: SUP-2",
          "MUG-9" => "stock: 300, weekly sales: 30, supplier: SUP-2",
          "SUP-2" => "lead time: 4 weeks, minimum order: 200 units",
          _ => "Not found",
      }
  }

  async fn send(client: &Client, params: &MessageCreateParams) -> anthropic::Result<Message> {
      let response = client.messages().create(params).await?;
      for block in &response.content {
          match block {
              ContentBlock::Thinking(block) if !block.thinking.is_empty() => {
                  println!("[thinking] {}", block.thinking)
              }
              ContentBlock::ToolUse(block) => {
                  let GetRecord { id } = block.parse_input()?;
                  println!("[tool_use] {id}")
              }
              ContentBlock::Text(block) => {
                  println!("[text] {}", block.text)
              }
              _ => {}
          }
      }
      Ok(response)
  }

  async fn ask(
      client: &Client,
      params: &mut MessageCreateParams,
      question: &str,
  ) -> anthropic::Result<()> {
      println!("> {question}");
      params.messages.push(MessageParam::user(question));
      let (mut output, mut thinking) = (0, 0);
      loop {
          let response = send(client, params).await?;
          output += response.usage.output_tokens;
          if let Some(details) = &response.usage.output_tokens_details {
              thinking += details.thinking_tokens;
          }
          // 将响应完整发回，包括 thinking 块
          params.messages.push(response.clone().into());
          if response.stop_reason != Some(StopReason::ToolUse) {
              break;
          }
          let tool_results: Vec<_> = response
              .tool_uses()
              .map(|call| match call.parse_input::<GetRecord>() {
                  Ok(input) => call.result(get_record(&input.id)),
                  Err(error) => call.error_result(error.to_string()),
              })
              .collect();
          params.messages.push(MessageParam::user(tool_results));
      }
      println!("Turn: {output} output tokens, {thinking} for thinking");
      Ok(())
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let tool = Tool::for_type::<GetRecord>("get_record")
          .description("Get a product or supplier record by ID.");
      let thinking = ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized);

      // params 保存对话中的消息
      let mut params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(16_000)
          .messages([])
          .thinking(thinking)
          .system(SYSTEM)
          .add_tool(tool)
          .build();

      ask(
          &client,
          &mut params,
          "Will product MUG-7 sell out before a reorder lands?",
      )
      .await?;
      ask(
          &client,
          &mut params,
          "How about MUG-9? Can both share one order?",
      )
      .await?;
      Ok(())
  }
  ```
</CodeGroup>

```text Output wrap
> Will product MUG-7 sell out before a reorder lands?
...
Turn: 595 output tokens, 99 for thinking
> How about MUG-9? Can both share one order?
...
Turn: 733 output tokens, 148 for thinking
```

这些计数来自在 Claude Opus 5.5 上的一次运行。思考是输出总量的一部分，并且在后续请求中会作为输入返回。要改变 Claude 的思考量，请调整 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)（努力程度）并比较计数。

## 您构建了什么

该循环具备每个带思考功能的智能体都需要的三个习惯：按类型读取块、将每个响应完整发回，以及只向历史记录中添加内容。在投入生产之前，请处理其他[停止原因](https://platform.claude.com/docs/zh-CN/build-with-claude/handling-stop-reasons)（例如 `max_tokens`），并限制一个轮次中的请求数量。[工具运行器](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/tool-runner)可以为您运行同样的循环。
