---
title: 结构化输出
url: https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs
description: 以遵循您的 schema 的 JSON 形式获取 Claude 的响应。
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
    - claude-opus-5-5
    - claude-opus-5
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

如果您的代码需要解析 Claude 的回答，缺少一个字段就可能导致下一步出错。“Structured outputs”（结构化输出）使 Claude 的响应遵循特定的 schema，确保输出有效且可解析，便于下游处理。结构化输出包含两个功能：JSON 输出（`output_config.format`），用于设置 Claude 响应的格式；以及严格工具使用。本页介绍 JSON 输出。

## 何时使用结构化输出

在以下情况下使用结构化输出：

* 需要从文本或图像中[提取数据](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/extract-data)
* 希望将内容[分类到各个类别中](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/classify-content)
* 生成结构化报告或[格式化 API 响应](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/format-api-responses)
* 即使经过精心设计提示，仍然得到无效的 JSON、缺少字段、类型不一致或其他违反 schema 的情况

如果无效的工具输入会导致您的应用程序出错，请使用[严格工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/strict-tool-use)（`strict: true`）来保证对工具名称和输入进行 schema 验证。您可以单独使用 JSON 输出和严格工具使用，也可以[在同一请求中一起使用](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/combine-with-strict-tool-use)。

## 结构化输出的工作原理

要从一封销售邮件中提取姓名和电子邮件地址，您只需描述这两个字段，Claude 的回答就会是包含这些字段的 JSON。您可以将结构描述为 JSON schema 或您所用语言中的类型，并随请求一起发送。Claude 会在响应的文本内容块中返回与您的 schema 匹配的有效 JSON。

结构化输出保证响应符合 schema：

* **始终有效：**&#x4E0D;再出现 JSON 解析错误
* **类型安全：**&#x4FDD;证字段类型和必填字段
* **可靠：**&#x65E0;需因违反 schema 而重试

对于响应与您的 schema 不匹配的情况，请参阅[结构化输出故障排除](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting)。

响应 schema 仅适用于 Claude 的直接输出，不适用于工具调用、工具结果或[思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)。Claude 可以自由思考，同时仍在最终响应中生成结构化输出。

## 基本用法

在 `output_config.format` 中发送您的 schema，并设置 `type: "json_schema"`，然后从响应中读取 JSON。SDK 辅助工具会为您设置此字段，并将响应解析为您的类型。

<Tabs>
  <Tab title="cURL">
    此请求会发送来自您的 [CLI 登录](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#sign-in-with-the-cli)的访问令牌。工作负载（例如 CI 作业）则改用来自 [工作负载身份联合](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#authenticate-from-your-workload) 的令牌。如果您有开发者 API 密钥，请[发送该密钥来代替令牌](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#run-the-docs-samples-with-a-key)。

    ```bash
    curl https://api.anthropic.com/v1/messages \
      -H "content-type: application/json" \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -d '{
        "model": "claude-opus-5-5",
        "max_tokens": 1024,
        "messages": [
          {
            "role": "user",
            "content": "Extract the key information from this email: John Smith (john@example.com) is interested in our Enterprise plan and wants to schedule a demo for next Tuesday at 2pm."
          }
        ],
        "output_config": {
          "format": {
            "type": "json_schema",
            "schema": {
              "type": "object",
              "properties": {
                "name": {"type": "string"},
                "email": {"type": "string"},
                "plan_interest": {"type": "string"},
                "demo_requested": {"type": "boolean"}
              },
              "required": ["name", "email", "plan_interest", "demo_requested"],
              "additionalProperties": false
            }
          }
        }
      }'
    ```

    Claude 会在响应的文本内容块中返回如下 JSON：

    ```json Output
    {
      "name": "John Smith",
      "email": "john@example.com",
      "plan_interest": "Enterprise",
      "demo_requested": true
    }
    ```
  </Tab>

  <Tab title="CLI">
    ```bash
    ant messages create <<'YAML'
    model: claude-opus-5-5
    max_tokens: 1024
    messages:
      - role: user
        content: >-
          Extract the key information from this email: John Smith
          (john@example.com) is interested in our Enterprise plan and wants
          to schedule a demo for next Tuesday at 2pm.
    output_config:
      format:
        type: json_schema
        schema:
          type: object
          properties:
            name: {type: string}
            email: {type: string}
            plan_interest: {type: string}
            demo_requested: {type: boolean}
          required: [name, email, plan_interest, demo_requested]
          additionalProperties: false
    YAML
    ```

    Claude 会在响应的文本内容块中返回如下 JSON：

    ```json Output
    {
      "name": "John Smith",
      "email": "john@example.com",
      "plan_interest": "Enterprise",
      "demo_requested": true
    }
    ```
  </Tab>

  <Tab title="Python">
    ```python
    from pydantic import BaseModel
    # ...


    class ContactInfo(BaseModel):
        name: str
        email: str
        plan_interest: str
        demo_requested: bool


    client = Anthropic()

    response = client.messages.parse(
        model="claude-opus-5-5",
        max_tokens=1024,
        messages=[
            {
                "role": "user",
                "content": (
                    "Extract the key information from this email: "
                    "John Smith (john@example.com) is interested in our Enterprise plan "
                    "and wants to schedule a demo for next Tuesday at 2pm."
                ),
            }
        ],
        output_format=ContactInfo,
    )

    print(response.parsed_output)
    ```

    将 [Pydantic](https://docs.pydantic.dev/) 模型作为 `output_format` 传递给推荐的方法 `client.messages.parse()`。SDK 会转换该模型的 schema，将其作为 `output_config.format` 发送，验证响应，并在 `parsed_output` 中返回解析后的模型。

    上述示例输出：

    ```text Output wrap
    name='John Smith' email='john@example.com' plan_interest='Enterprise' demo_requested=True
    ```
  </Tab>

  <Tab title="TypeScript">
    ```typescript
    import { z } from "zod";
    import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";

    const ContactInfoSchema = z.object({
      name: z.string(),
      email: z.string(),
      plan_interest: z.string(),
      demo_requested: z.boolean()
    });

    const client = new Anthropic();

    const response = await client.messages.parse({
      model: "claude-opus-5-5",
      max_tokens: 1024,
      messages: [
        {
          role: "user",
          content:
            "Extract the key information from this email: " +
            "John Smith (john@example.com) is interested in our Enterprise plan " +
            "and wants to schedule a demo for next Tuesday at 2pm."
        }
      ],
      output_config: { format: zodOutputFormat(ContactInfoSchema) }
    });

    // 自动解析并验证
    console.log(response.parsed_output);
    ```

    将 [Zod](https://zod.dev/) schema 包装在 `zodOutputFormat()` 中，并将其作为 `output_config.format` 传递给 `client.messages.parse()`。`zodOutputFormat()` 会转换 schema，`parse()` 会验证响应并在 `parsed_output` 中返回解析结果，其类型与 schema 相匹配。

    上述示例输出：

    ```text Output wrap
    {
      name: 'John Smith',
      email: 'john@example.com',
      plan_interest: 'Enterprise',
      demo_requested: true
    }
    ```
  </Tab>

  <Tab title="C#">
    ```csharp
    using Anthropic;
    using Anthropic.Models.Messages;
    using Anthropic.Services;

    var client = new AnthropicClient();

    var response = await client.Messages.Create<ContactInfo>(new MessageCreateParams
    {
        Model = Model.ClaudeOpus5_5,
        MaxTokens = 1024,
        Messages = [
            new UserMessageParam
            {
                Content = "Extract the key information from this email: "
                    + "John Smith (john@example.com) is interested in our Enterprise plan "
                    + "and wants to schedule a demo for next Tuesday at 2pm."
            }
        ],
    });

    if (response.Content.Select(block => block.Parsed()).OfType<ContactInfo>().FirstOrDefault() is { } contact)
    {
        Console.WriteLine(contact);
    }

    public record ContactInfo
    {
        public string Name { get; set; } = "";
        public string Email { get; set; } = "";
        public string PlanInterest { get; set; } = "";
        public bool DemoRequested { get; set; }
    }
    ```

    将普通的 C# 类或 record 传递给泛型 `Create<T>()` 重载。SDK 会从该类型派生 JSON schema，对其进行转换，并将每个文本块解析回该类型。

    上述示例输出：

    ```text Output wrap
    ContactInfo { Name = John Smith, Email = john@example.com, PlanInterest = Enterprise, DemoRequested = True }
    ```
  </Tab>

  <Tab title="Go">
    ```go
    type ContactInfo struct {
    	Name          string `json:"name"`
    	Email         string `json:"email"`
    	PlanInterest  string `json:"plan_interest"`
    	DemoRequested bool   `json:"demo_requested"`
    }

    func main() {
    	client := anthropic.NewClient()

    	var contact ContactInfo
    	_, err := client.Beta.Messages.New(context.Background(), anthropic.BetaMessageNewParams{
    		Model:     anthropic.ModelClaudeOpus5_5,
    		MaxTokens: 1024,
    		Messages: []anthropic.BetaMessageParam{
    			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(
    				"Extract the key information from this email: " +
    					"John Smith (john@example.com) is interested in our Enterprise plan " +
    					"and wants to schedule a demo for next Tuesday at 2pm.",
    			)),
    		},
    		OutputConfig: anthropic.BetaOutputConfigParam{
    			Format: anthropic.BetaJSONOutputFormatParam{Schema: &contact},
    		},
    	})
    	if err != nil {
    		panic(err)
    	}

    	fmt.Printf("%#v\n", contact)
    }
    ```

    SDK 会从结构体生成并转换 JSON schema，并将响应反序列化到该结构体中。在 Go 中，将结构体作为 schema 传递目前处于 beta 阶段，因此本示例使用 `client.Beta.Messages.New`。要使用稳定版 `client.Messages.New`，请传递[原始 JSON schema](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/raw-json-schema)。

    上述示例输出：

    ```text Output wrap
    main.ContactInfo{Name:"John Smith", Email:"john@example.com", PlanInterest:"Enterprise", DemoRequested:true}
    ```
  </Tab>

  <Tab title="Java">
    ```java
    static class ContactInfo {
        public String name;
        public String email;
        public String plan_interest;
        public boolean demo_requested;
    }

    void main() throws Exception {
        AnthropicClient client = AnthropicOkHttpClient.fromEnv();

        StructuredMessageCreateParams<ContactInfo> params = MessageCreateParams.builder()
            .model(Model.CLAUDE_OPUS_5_5)
            .maxTokens(1024)
            .addUserMessage("Extract the key information from this email: "
                + "John Smith (john@example.com) is interested in our Enterprise plan "
                + "and wants to schedule a demo for next Tuesday at 2pm.")
            .outputConfig(ContactInfo.class)
            .build();

        StructuredMessage<ContactInfo> response = client.messages().create(params);
        ContactInfo contact = response.content().stream()
            .flatMap(block -> block.text().stream())
            .findFirst().orElseThrow().text();
        IO.println(new ObjectMapper().writeValueAsString(contact));
    }
    ```

    当您将 Java 类传递给 `outputConfig()` 时，SDK 会从中派生 JSON schema 并验证该 schema。然后构建器会生成一个 `StructuredMessageCreateParams<T>`。SDK 不会转换 schema，而是通过本地验证拒绝 [API 不支持的约束](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#json-schema-limitations)。使用 `response.content().stream().flatMap(block -> block.text().stream()).findFirst().orElseThrow().text()` 读取解析结果。

    上述示例输出：

    ```json Output
    {"name":"John Smith","email":"john@example.com","plan_interest":"Enterprise","demo_requested":true}
    ```

    请将您的 schema 类声明为顶级类或 `static` 嵌套类。有关原因及更多选项，请参阅 [Java SDK 辅助工具](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/sdk-helpers#java)。
  </Tab>

  <Tab title="PHP">
    ```php
    use Anthropic\Lib\Concerns\StructuredOutputModelTrait;
    use Anthropic\Lib\Contracts\StructuredOutputModel;

    $client = new Client();

    class ContactInfo implements StructuredOutputModel
    {
        use StructuredOutputModelTrait;

        public string $name;
        public string $email;
        public string $plan_interest;
        public bool $demo_requested;
    }

    $message = $client->messages->create(
        maxTokens: 1024,
        messages: [
            [
                'role' => 'user',
                'content' => 'Extract the key information from this email: '
                    . 'John Smith (john@example.com) is interested in our Enterprise plan '
                    . 'and wants to schedule a demo for next Tuesday at 2pm.',
            ],
        ],
        model: 'claude-opus-5-5',
        outputConfig: ['format' => ContactInfo::class],
    );

    $contact = $message->parsedOutput();
    if ($contact instanceof ContactInfo) {
        var_dump($contact);
    }
    ```

    定义一个实现 `StructuredOutputModel` 并使用 `StructuredOutputModelTrait` 的类，并在 `outputConfig: ['format' => MyClass::class]` 中传递其名称。SDK 会从该类的 PHP 8 属性类型派生 JSON schema，对其进行转换，并从 `$message->parsedOutput()` 返回类型化的实例。

    `parsedOutput()` 在成功时返回您的模型实例，解析失败时返回 `null`（或错误数组）。在访问字段之前，请使用 `instanceof` 收窄类型。

    上述示例输出：

    ```text Output wrap
    object(ContactInfo)#42 (4) {
      ["name"]=>
      string(10) "John Smith"
      ["email"]=>
      string(16) "john@example.com"
      ["plan_interest"]=>
      string(10) "Enterprise"
      ["demo_requested"]=>
      bool(true)
    }
    ```

    有关类型映射和约束，请参阅 [PHP SDK 辅助工具](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/sdk-helpers#php)。
  </Tab>

  <Tab title="Ruby">
    ```ruby
    client = Anthropic::Client.new

    class ContactInfo < Anthropic::BaseModel
      required :name, String
      required :email, String
      required :plan_interest, String
      required :demo_requested, Anthropic::Boolean
    end

    message = client.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_5,
      max_tokens: 1024,
      messages: [{
        role: "user",
        content: "Extract the key information from this email: " \
          "John Smith (john@example.com) is interested in our Enterprise plan " \
          "and wants to schedule a demo for next Tuesday at 2pm."
      }],
      output_config: { format: ContactInfo }
    )

    contact = message.parsed_output
    puts contact
    ```

    定义一个继承 `Anthropic::BaseModel` 的类，并将其作为 `output_config: { format: Model }` 传递给 `messages.create()`。SDK 会从该类派生 JSON schema，对其进行转换，并将解析结果作为类型化的 Ruby 对象赋值给响应的 `parsed_output` 属性。

    上述示例输出：

    ```text Output wrap
    {name: "John Smith", email: "john@example.com", plan_interest: "Enterprise", demo_requested: true}
    ```

    有关类型化数组、枚举和联合类型，请参阅 [Ruby SDK 辅助工具](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/sdk-helpers#ruby)。
  </Tab>

  <Tab title="Rust">
    ```rust
    // cargo add anthropic schemars serde --features anthropic/schemars,serde/derive
    use anthropic::{
        Client,
        types::messages::{MessageCreateParams, MessageParam, Model},
    };
    use schemars::JsonSchema;
    use serde::Deserialize;

    #[derive(Debug, Deserialize, JsonSchema)]
    struct ContactInfo {
        name: String,
        email: String,
        plan_interest: String,
        demo_requested: bool,
    }

    #[tokio::main]
    async fn main() -> anthropic::Result<()> {
        let client = Client::from_env()?;

        let prompt = "Extract the key information from this email: \
            John Smith (john@example.com) is interested in our Enterprise plan \
            and wants to schedule a demo for next Tuesday at 2pm.";
        let question = MessageParam::user(prompt);
        let params = MessageCreateParams::builder()
            .model(Model::ClaudeOpus5_5)
            .max_tokens(1024)
            .messages([question])
            .build();
        let response = client.messages().parse::<ContactInfo>(params).await?;
        println!("{:?}", response.parsed_output?);
        Ok(())
    }
    ```

    为您的类型派生 `Deserialize` 和 `JsonSchema`（来自 [`schemars` crate](https://docs.rs/schemars)），并在 `parse()` 中指定该类型。SDK 会转换该类型的 schema，将其作为 `output_config.format` 发送，并在 `parsed_output` 中返回反序列化后的值。

    上述示例输出：

    ```text Output wrap
    ContactInfo { name: "John Smith", email: "john@example.com", plan_interest: "Enterprise", demo_requested: true }
    ```
  </Tab>
</Tabs>

请在 schema 中列出对象的每个键，因为 map、字典或 record 类型不会列出任何供 Claude 填写的键。有关在不知道键时应使用什么，请参阅结构化输出 schema 规则中的[具有任意键的对象](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#objects-with-arbitrary-keys)。

## 注意事项

* **无效输出：**&#x4EC5;当停止原因为 `end_turn` 时才解析 JSON 输出。拒绝或达到 `max_tokens` 限制可能会使响应在与您的 schema 不匹配时结束。此外，`enum` 或 `const` 值还可能以[不同的大小写](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting#enum-value-casing)返回，且不会报错。
* **Schema 支持：**&#x7ED3;构化输出支持标准 JSON Schema，但受 [JSON Schema 限制](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#json-schema-limitations)和[复杂度限制](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#schema-complexity-limits)约束。
* **延迟：**&#x7531;于需要[语法编译](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#grammar-compilation-and-caching)，使用某个 schema 的首次请求耗时更长。
* **令牌成本：**&#x43;laude 会自动收到一个额外的"system prompt"（系统提示），用于说明输出格式。它会使您的输入令牌数略有增加，并像其他系统提示一样消耗令牌。有关令牌费率，请参阅[定价](https://platform.claude.com/docs/zh-CN/about-claude/pricing)。
* **提示缓存：**&#x66F4;改 `output_config.format` 会使该对话线程的所有[提示缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching)失效。

## 功能兼容性

结构化输出可与以下功能配合使用：

* **[批处理](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing)：**&#x4EE5; 50% 的折扣大规模处理结构化输出
* **[令牌计数](https://platform.claude.com/docs/zh-CN/build-with-claude/token-counting)：**&#x65E0;需编译 schema 即可计算令牌
* **[流式传输](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming)：**&#x50CF;普通响应一样流式传输结构化输出

JSON 输出与以下功能不兼容：

* **[引用](https://platform.claude.com/docs/zh-CN/build-with-claude/citations)：**&#x5F15;用需要将引用块与文本交错排列，这与严格的 JSON schema 约束相冲突。如果在启用引用的同时使用 `output_config.format`，API 会返回 400 错误。要提取结构化数据并为每个值附带引用，请参阅[获取带引用的结构化数据](https://platform.claude.com/docs/zh-CN/build-with-claude/citations#get-structured-data-with-citations)。
* **消息预填充：**&#x5728;使用 JSON 输出的请求中，您无法预填充 Claude 的响应。

## 从 beta 版迁移

请将您的 schema 从 API 的 `output_format` 字段移至 `output_config.format`，后者不需要 beta 标头。`output_format` 字段已被弃用。如果仍要使用它，请添加 `structured-outputs-2025-11-13` beta 标头。如果没有该标头，API 会返回 400 错误。

在 Python SDK（v1.0 及更高版本）中，以 `output_format={...}` 形式传递的 schema 字典会引发 `TypeError`。请改用 `output_config`。以 `output_format=Model` 形式传递给 `parse()` 或 `stream()` 的 Pydantic 模型无需任何更改、也无需 beta 标头即可正常工作，因为 SDK 会将其作为 `output_config` 发送。有关完整的 `output_config.format` 请求，请参阅[为结构化输出使用原始 JSON schema](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/raw-json-schema)。

## 可用性

结构化输出在所有模型上可用，并具备HIPAA 就绪资格。

### API 支持

* **[Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)**：不可用。

#### Claude API、[Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)、[Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)、[Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)、[Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)、[Microsoft Foundry](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | [所有模型](https://platform.claude.com/docs/zh-CN/models/overview) |

### 数据处理

[数据处理概览](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#feature-eligibility)

| 项目 | 零数据保留 | HIPAA |
| ----- | ----- | ----- |
| 状态 | 具备资格（有条件；[涵盖的模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) 受限制） | 具备资格 |
| 详细信息 | 您的提示和 Claude 的输出不会被存储。仅缓存 JSON schema，自上次使用起最长保留 24 小时。这也涵盖严格工具使用（工具上的 `strict: true`），它使用相同的语法管道。 [了解更多](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs#data-retention) | JSON schema 定义中不得包含 PHI；请参阅 PHI 处理指南。 [了解更多](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#phi-handling-guidelines) |

适用的端点：

* `/v1/messages`

使用结构化输出时，提示和响应会按 ZDR 方式处理。除非适用某个模型自身的[数据保留要求](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)，或者出于遵守法律或打击滥用的需要，否则它们不会在 API 响应之后被保留。出于优化目的，JSON schema 本身会在最后一次使用后临时缓存最多 24 小时。

结构化输出符合 HIPAA 资格，但**不得在 JSON schema 定义中包含 PHI**。API 会将 JSON schema 编译为语法，这些语法与消息内容分开缓存，并且这些缓存的 schema 不会获得与提示和响应相同的 PHI 保护。请勿在 schema 属性名、`enum` 值、`const` 值或 `pattern` 正则表达式中包含 PHI。PHI 只应出现在消息内容（提示和响应）中，在那里它受到 HIPAA 保障措施的保护。

## 后续步骤

<CardGroup cols={2}>
  <Card title="为结构化输出使用原始 JSON schema" icon="code-brackets" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/raw-json-schema">
    从文件、OpenAPI 规范或代码发送 schema。
  </Card>

  <Card title="使用结构化输出提取数据" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/extract-data">
    将非结构化文本转换为类型化字段。
  </Card>

  <Card title="使用结构化输出对内容进行分类" icon="list" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/classify-content">
    将内容分类到各个类别中。
  </Card>

  <Card title="使用结构化输出格式化 API 响应" icon="code" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/format-api-responses">
    生成可直接用于 API 的响应。
  </Card>

  <Card title="组合使用 JSON 输出和严格工具使用" icon="wrench" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/combine-with-strict-tool-use">
    在一个请求中获取有效的工具调用和结构化的回答。
  </Card>

  <Card title="结构化输出 schema 规则" icon="check" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules">
    支持的 JSON Schema 功能、属性顺序、复杂度限制和缓存。
  </Card>

  <Card title="结构化输出 SDK 辅助工具" icon="terminal" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/sdk-helpers">
    SDK 如何转换 schema，以及 Java、PHP 和 Ruby 的选项。
  </Card>

  <Card title="结构化输出故障排除" icon="wrench" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting">
    修复 schema 错误以及与您的 schema 不匹配的输出。
  </Card>

  <Card title="Claude 的工具使用" icon="wrench" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/overview">
    将 Claude 连接到外部工具和 API。了解工具在何处运行以及智能体循环的工作原理。
  </Card>
</CardGroup>
