---
title: 结构化输出故障排除
url: https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting
description: 修复与您的 schema 不匹配的响应、意外值以及 schema 错误。
featureMetadata:
  status: stable
  zdr:
    eligibility: qualified
    note: "Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). 您的提示和 Claude 的输出不会被存储。仅缓存 JSON schema，自上次使用起最长保留 24 小时。这也涵盖严格工具使用（工具上的 `strict: true`），它使用相同的语法管道。"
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

仅当 `stop_reason` 为 `end_turn` 时才解析 JSON 输出，仅当其为 `tool_use` 时才解析严格工具的输入。如果是其他停止原因，输出可能与您的 schema 不匹配。

某些原因在 Claude 5.5 及更早的模型上有所不同，例如枚举值的大小写不同。请参阅 [Claude 5.5 及更早模型上的结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/earlier-models)。

## JSON 被截断

使用更高的 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) 值重试，以获取完整的结构化输出。请预留大约为预期输出两倍的空间（包括思考）。思考令牌会计入该限制，并且[许多模型默认开启思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#thinking-types-by-model)。响应中未返回的输出也可能计入该限制。

以这种方式被截断的响应具有 `stop_reason: "max_tokens"`，并且可能在达到限制之前停止。其输出可能较短、为空或不完整，且与您的 schema 不匹配。

[停止序列](https://platform.claude.com/docs/zh-CN/build-with-claude/handling-stop-reasons#stop-sequence)仅在您的 schema 允许该文本出现的位置（例如字符串内部）才会提前结束 JSON。在其他位置，它会被视为不匹配的输出。

## 请求在 Claude 运行之前返回 429 或 529 错误

请稍后重试。API 在编译 JSON 输出 schema 时可能会返回这些错误。有关原因，请参阅"结构化输出 schema 规则"中的 [Schema 编译](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#schema-compilation)。

## Claude 拒绝请求

如果某个属性要求提供模型的思考过程或逐步推理，请改为要求提供简短说明。此类属性可能会导致 `reasoning_extraction` 拒绝。有关详细信息，请参阅"拒绝类别"中的[推理提取](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction)。

使用结构化输出时，Claude 仍保持其安全性和有用性特性。如果 Claude 出于安全原因拒绝请求：

* 响应的状态码为 200，且 `stop_reason: "refusal"`。
* 您需要为已生成的令牌付费。
* 输出可能与您的 schema 不匹配，因为拒绝消息优先于 schema 约束。

## 严格工具调用缺失或被截断

仅当停止原因为 `tool_use` 时才运行工具。在提前停止时，与其 schema 不匹配的严格工具调用会被省略，其后的调用也会被省略。在流中，其块可能保持打开状态。在遇到停止序列、拒绝或达到上下文窗口限制时，如果被截断的调用是匹配的，响应可能会保留它。其中的某个值可能不完整。

## 某个值是编造的或缺失

保持该属性为必需，如果您的输入可能缺少该值，请允许 `null`。否则，Claude 可能会编造一个值。即使您的输入中有该值，Claude 也可能跳过可选属性。

## 数组在第一个项目后停止

在 JSON 输出中，当每个项目的最后一个属性是较长的自由文本（例如备注）时，可能会发生这种情况。请将该属性设为必需（如果您的输入可能缺少它，则允许 `null`），并在其后列出一个简短的必需属性。

## 某个字段返回为空对象

列出该对象的键；如果您不知道这些键，请使用数组。请参阅"结构化输出 schema 规则"中的[具有任意键的对象](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#objects-with-arbitrary-keys)。

## API 以 400 错误拒绝 schema

从您的 schema 中移除[不支持的功能](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#unsupported-features)，以及错误中指出的任何[非标准关键字](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#schema-keywords)。大多数 SDK 辅助工具可以[转换使用了不受支持约束的 schema](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/sdk-helpers#how-sdk-transformation-works)。

## Schema 过于复杂

如果请求达到[复杂度限制](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#schema-complexity-limits)或返回 `Schema is too complex for compilation.`，请按顺序尝试以下策略：

1. **仅将关键工具标记为严格。** 如果您有许多工具，请将严格工具使用保留给那些违反 schema 会造成实际问题的工具，对于较简单的工具则依赖 Claude 的自然遵循能力。
2. **简化嵌套结构。** 带有可选字段的深层嵌套对象会加剧复杂度。请尽可能扁平化结构。
3. **拆分为多个请求。** 如果您有许多严格工具，请考虑将它们拆分到不同的请求或子代理中。

在 Claude 5.5 及更早的模型上，还需[减少可选参数](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/earlier-models#complexity-limits)。

对于有效 schema 的持续性问题，请附上您的 schema 定义[联系支持团队](https://support.claude.com/en/articles/9015913-how-to-get-support)。

## 停止原因为 `schema_enforcement_failed`

在极少数情况下，响应可能与您的 schema 不匹配。在晚于 Claude 5.5 的模型上，此停止原因可以告诉您何时发生了这种情况。要进行恢复，请按以下步骤操作：

1. 丢弃该响应。不要运行其中的工具调用，也不要将其放入对话历史中。
2. 服务器工具可能已经运行过，并且可能会再次运行。请从您自己的代码中重新发送请求。您的请求是有效的，因此可能会成功。在消息线程上，请通过新的创建请求发送。
3. 如果再次失败，请检查您的提示和 schema 是否要求相同的键和值。
4. 如果一致，请记录该请求或将其转交给人工处理，而不是直接丢弃。如果输入缺少 schema 所要求的值，或者属于 schema 无法表达的情况，重新发送可能无济于事。

以下示例展示了步骤 1 的检查。它仅在停止原因为 `end_turn` 时才解析 JSON：

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    此工作流需要的逻辑超出了单个 shell 命令的范围。请使用 [Anthropic SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 来运行它。
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    此工作流需要的逻辑超出了单个 shell 命令的范围。请使用 [Anthropic SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 来运行它。
  </CodeGroupItem>

  ```python Python
  client = anthropic.Anthropic()

  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[
          {
              "role": "user",
              "content": "Extract the name: John Smith wants a demo.",
          }
      ],
      output_config={
          "format": {
              "type": "json_schema",
              "schema": {
                  "type": "object",
                  "properties": {"name": {"type": "string"}},
                  "required": ["name"],
                  "additionalProperties": False,
              },
          }
      },
  )

  if response.stop_reason == "end_turn":
      texts = [block.text for block in response.content if block.type == "text"]
      print(json.loads(texts[-1])["name"])
  else:
      print(f"No usable output: {response.stop_reason}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Extract the name: John Smith wants a demo." }],
    output_config: {
      format: {
        type: "json_schema",
        schema: {
          type: "object",
          properties: { name: { type: "string" } },
          required: ["name"],
          additionalProperties: false
        }
      }
    }
  });

  const textBlock = response.content.filter((block) => block.type === "text").at(-1);
  if (response.stop_reason === "end_turn" && textBlock) {
    console.log(JSON.parse(textBlock.text).name);
  } else {
    console.log(`No usable output: ${response.stop_reason}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Extract the name: John Smith wants a demo." }],
      OutputConfig = new OutputConfig
      {
          Format = new JsonOutputFormat
          {
              Schema = new Dictionary<string, JsonElement>
              {
                  ["type"] = JsonSerializer.SerializeToElement("object"),
                  ["properties"] = JsonSerializer.SerializeToElement(new { name = new { type = "string" } }),
                  ["required"] = JsonSerializer.SerializeToElement(new[] { "name" }),
                  ["additionalProperties"] = JsonSerializer.SerializeToElement(false),
              },
          },
      },
  });

  if (response.StopReason == "end_turn")
  {
      var textBlock = response.Content.Select(block => block.Value).OfType<TextBlock>().Last();
      var contact = JsonSerializer.Deserialize<JsonElement>(textBlock.Text);
      Console.WriteLine(contact.GetProperty("name"));
  }
  else
  {
      Console.WriteLine($"No usable output: {response.StopReason?.Raw()}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Extract the name: John Smith wants a demo.")),
  	},
  	OutputConfig: anthropic.OutputConfigParam{
  		Format: anthropic.JSONOutputFormatParam{
  			Schema: map[string]any{
  				"type":                 "object",
  				"properties":           map[string]any{"name": map[string]string{"type": "string"}},
  				"required":             []string{"name"},
  				"additionalProperties": false,
  			},
  		},
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  if response.StopReason != anthropic.StopReasonEndTurn {
  	fmt.Printf("No usable output: %s\n", response.StopReason)
  	return
  }

  var text string
  for _, block := range response.Content {
  	if variant, ok := block.AsAny().(anthropic.TextBlock); ok {
  		text = variant.Text
  	}
  }
  var contact struct {
  	Name string `json:"name"`
  }
  if err := json.Unmarshal([]byte(text), &contact); err != nil {
  	log.Fatal(err)
  }
  fmt.Println(contact.Name)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  JsonOutputFormat.Schema schema = JsonOutputFormat.Schema.builder()
      .putAdditionalProperty("type", JsonValue.from("object"))
      .putAdditionalProperty("properties", JsonValue.from(Map.of("name", Map.of("type", "string"))))
      .putAdditionalProperty("required", JsonValue.from(List.of("name")))
      .putAdditionalProperty("additionalProperties", JsonValue.from(false))
      .build();

  Message response = client.messages().create(MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024)
      .outputConfig(OutputConfig.builder()
          .format(JsonOutputFormat.builder().schema(schema).build())
          .build())
      .addUserMessage("Extract the name: John Smith wants a demo.")
      .build());

  StopReason stopReason = response.stopReason().orElseThrow();
  if (stopReason.equals(StopReason.END_TURN)) {
      String text = response.content().stream()
          .flatMap(block -> block.text().stream())
          .toList()
          .getLast()
          .text();
      IO.println(new ObjectMapper().readTree(text).get("name").asText());
  } else {
      IO.println("No usable output: " + stopReason);
  }
  ```

  ```php PHP
  use Anthropic\Messages\JSONOutputFormat;
  use Anthropic\Messages\Model;
  use Anthropic\Messages\OutputConfig;
  use Anthropic\Messages\TextBlock;

  $client = new Client();

  $response = $client->messages->create(
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Extract the name: John Smith wants a demo.']],
      model: Model::CLAUDE_OPUS_5_6,
      outputConfig: OutputConfig::with(format: JSONOutputFormat::with(schema: [
          'type' => 'object',
          'properties' => ['name' => ['type' => 'string']],
          'required' => ['name'],
          'additionalProperties' => false,
      ])),
  );

  $textBlock = array_find(array_reverse($response->content), static fn ($block): bool => $block instanceof TextBlock);
  if ($response->stopReason === 'end_turn' && $textBlock instanceof TextBlock) {
      /** @var array{name: string} $contact */
      $contact = json_decode($textBlock->text, associative: true);
      echo $contact['name'], "\n";
  } else {
      echo "No usable output: {$response->stopReason}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [{ role: "user", content: "Extract the name: John Smith wants a demo." }],
    output_config: {
      format: {
        type: "json_schema",
        schema: {
          type: "object",
          properties: { name: { type: "string" } },
          required: ["name"],
          additionalProperties: false
        }
      }
    }
  )

  if response.stop_reason == :end_turn
    text = response.content.grep(Anthropic::Models::TextBlock).last.text
    puts JSON.parse(text)["name"]
  else
    puts "No usable output: #{response.stop_reason}"
  end
  ```

  ```rust Rust
  // cargo add anthropic schemars serde --features anthropic/schemars,serde/derive
  #[derive(Deserialize, JsonSchema)]
  struct Contact {
      name: String,
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let format = JsonOutputFormat::for_type::<Contact>();
      let question = MessageParam::user("Extract the name: John Smith wants a demo.");
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(1024)
          .messages([question])
          .output_config(OutputConfig::new().format(format))
          .build();
      let response = client.messages().create(params).await?;

      if response.stop_reason == Some(StopReason::EndTurn) {
          let contact: Contact = response.parse_output()?;
          println!("{}", contact.name);
      } else if let Some(stop_reason) = response.stop_reason {
          println!("No usable output: {stop_reason}");
      }
      Ok(())
  }
  ```
</CodeGroup>

### 响应包含的内容

除[结果有所不同的情况](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting#where-the-result-differs)中列出的情形外，此停止原因并不是错误：

* 响应的状态码为 200，且 `stop_reason: "schema_enforcement_failed"`。`stop_details` 为 `null` (python: `None`; ruby: `nil`; java: `Optional.empty()`)。在流中，`message_delta` 事件携带该停止原因。
* `content` 可能为空，JSON 可能被截断或缺失。
* 您需要为该响应付费。
* 不匹配的严格工具调用会被省略，其后的调用也会被省略。之前的调用可以保留。在流中，其块可能保持打开状态。请参阅[流式传输严格工具调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/strict-tool-use#streaming-strict-tool-calls)。

### 结果有所不同的情况

以下平台和功能会改变您收到的内容：

* **Amazon Bedrock：** 请求返回 400 错误，或者在流中以错误结束。对于 JSON 输出，400 错误会说明"the response could not be completed to match the schema"。流中的错误可能不会给出原因。
* **[消息线程](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#after-output-that-does-not-match)：** 响应可能会保留在线程中，因此请在不包含它的情况下开始新线程。已发送部分严格工具调用的流会以 `error` 事件结束。
* **[批处理结果](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing#retrieving-batch-results)：** 结果类型为 `succeeded`。
* **[OpenAI SDK 兼容性](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/libraries/openai-sdk)：** `finish_reason` 为 `length`，与达到令牌限制时相同。

### SDK 辅助方法

遇到 `schema_enforcement_failed` 时，SDK 不会重试请求。在 Python 和 TypeScript 中，辅助方法的行为如下：

* 如果 JSON 被截断，`client.messages.parse()` 会抛出 `pydantic.ValidationError` (typescript: `AnthropicError`)。带有输出格式的流辅助方法也是如此。该错误不会指明停止原因。请捕获该错误，或者调用 `client.messages.create()` 并在解析前检查停止原因。
* 如果 `content` 中没有 `text` 块，`parsed_output` 为 `null` (python: `None`)。请在读取之前检查停止原因。
* 流辅助方法的最终消息可能以一个 `input` 不完整的 `tool_use` 块结尾。
* 工具运行器不会运行保留下来的调用。使用输出格式时，它可能会抛出与 `parse()` 相同的错误。有关例外情况，请参阅工具运行器（SDK）中的[当输出不匹配其 schema 时](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/tool-runner#when-output-does-not-match-its-schema)。

### 测试您的处理方式

要有意获得此停止原因，请使用简短的提示，将以下[原始 JSON schema](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/raw-json-schema) 发送给[会返回该停止原因的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/handling-stop-reasons#schema-enforcement-failed)。每个对象都必须包含另一个对象，因此没有任何 JSON 能够匹配。[不支持递归 schema](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#unsupported-features)，但 API 会接受这个 schema，因此请仅将其用于此测试。请将 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) 设置为至少 1,024，否则请求可能会先因达到该限制而停止。

```json
{
  "type": "object",
  "properties": {
    "next": { "$ref": "#" }
  },
  "required": ["next"],
  "additionalProperties": false
}
```

无论是否使用流式传输，`content` 都只包含思考内容或为空，因此此测试不涵盖 JSON 被截断或严格工具调用的情况。该请求会像其他请求一样向您计费。

## 后续步骤

<CardGroup cols={2}>
  <Card title="结构化输出 schema 规则" icon="check" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules">
    支持的 JSON Schema 功能、属性顺序、复杂度限制和 schema 编译。
  </Card>

  <Card title="结构化输出" icon="book" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs">
    什么是结构化输出、何时使用以及第一个请求。
  </Card>
</CardGroup>
