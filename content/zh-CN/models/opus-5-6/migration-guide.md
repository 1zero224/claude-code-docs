---
title: Claude Opus 5.6 迁移指南
url: https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide
description: 通过本迁移指南，从 Claude Opus 5.5、更早的 Opus 模型或 Claude Sonnet 5 及更高版本切换到 Claude Opus 5.6。启用 Claude Opus 5.6 的指导内容包括新的模型 ID、思考块规则、会返回错误的请求设置，以及针对每个起始模型的检查清单。
---

让 Claude 帮助您迁移代码

迁移现有项目:

```text
/claude-api migrate 将此项目迁移到 claude-opus-5-6
```

检查哪些内容会出问题:

```text
/claude-api 列出迁移到 claude-opus-5-6 时会出问题的内容。不要编辑代码。
```

Explain it:

```text
阅读 https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide 并解释迁移到 Claude Opus 5.6 会带来哪些变化
```

<Note>
  本指南涵盖 [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) 代码的迁移。如果您使用 [Claude Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)，请按照[将智能体迁移到新模型的步骤](https://platform.claude.com/docs/zh-CN/managed-agents/migration#prepare-for-the-new-model)进行操作。
</Note>

如果您只更改模型 ID，在当前模型上可以正常工作的请求在 Claude Opus 5.6 上可能会返回 400 错误。有关背景信息，请阅读 [Claude Opus 5.6 的新功能](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6)。

<Where from-model="opus-5-5" label="Claude Opus 5.5">

Claude Opus 5.6 与 Claude Opus 5.5 的[价格相同](https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing)，您的思考和工具选择设置也可以沿用。请先检查两件事：[数据保留要求](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#data-retention)，以及您的代码是否会[编辑之前的轮次](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#keep-earlier-turns-unchanged)。

</Where>

<Where from-model="opus-5" label="Claude Opus 5">

Claude Opus 5.6 的[每令牌成本](https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing)低于 Claude Opus 5。除其他变化外，您无法禁用思考或强制工具调用，并且默认 effort 更低。

</Where>

<Where from-model="opus-4-8" label="Claude Opus 4.8">

Claude Opus 5.6 的[每令牌成本](https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing)低于 Claude Opus 4.8。除其他变化外，思考始终开启，您无法强制工具调用，并且默认 effort 更低。

</Where>

<Where from-model="opus-4-7" label="Claude Opus 4.7">

Claude Opus 5.6 的[每令牌成本](https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing)低于 Claude Opus 4.7。除其他变化外，思考始终开启，您无法强制工具调用，并且默认 effort 更低。

</Where>

<Where from-model="opus-4-6" label="Claude Opus 4.6">

Claude Opus 5.6 的[每令牌成本](https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing)低于 Claude Opus 4.6，但相同的文本可能占用更多令牌。除其他变化外，思考始终开启，并且模型会拒绝思考预算和采样参数。

</Where>

<Where from-model="opus-4-5" label="Claude Opus 4.5">

Claude Opus 5.6 的[每令牌成本](https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing)低于 Claude Opus 4.5，但相同的文本可能占用更多令牌。除其他变化外，思考始终开启，并且模型会拒绝思考预算、采样参数和预填充。

</Where>

<Where from-model="opus-4-1" label="Claude Opus 4.1">

Claude Opus 5.6 的[每令牌成本](https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing)低于 Claude Opus 4.1，但相同的文本可能占用更多令牌。除其他变化外，思考始终开启，并且模型会拒绝思考预算、采样参数和预填充。

</Where>

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

Claude Opus 5.6 的[输入和输出价格](https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing)高于 Claude Sonnet 5.5。除其他变化外，它有[数据保留要求](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#data-retention)，默认 effort 更低，并且会拒绝 `between_tools` 思考类型。

</Where>

<Where from-model="sonnet-5" label="Claude Sonnet 5">

Claude Opus 5.6 的[输入和输出价格](https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing)高于 Claude Sonnet 5。除其他变化外，您无法禁用思考或强制工具调用，并且默认 effort 更低。

</Where>

<Where from-model="sonnet-5-6" label="Claude Sonnet 5.6">

Claude Opus 5.6 的[输入和输出价格](https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing)高于 Claude Sonnet 5.6。您的思考和工具选择设置可以沿用，并且两个模型的默认 effort 都是 `medium`。请检查[数据保留要求](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#data-retention)，并[替换您指定为顾问或回退模型的任何 Sonnet 模型](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#request-requirements)。

</Where>

在 **迁移来源** 下选择您的模型，以查看其变化及其[迁移检查清单](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#migration-checklist)。对于 Claude Opus 4.1 之前的 Opus 模型，请选择 Claude Opus 4.1。对于 Claude Sonnet 5 之前的 Sonnet 模型，请先按照[迁移指南](https://platform.claude.com/docs/zh-CN/about-claude/models/migration-guide)中的 Claude Sonnet 指南操作。

## 更新模型 ID

将您的模型 ID（例如 <Where from-model="opus-5-5" label="Claude Opus 5.5">`claude-opus-5-5`</Where> <Where from-model="opus-5" label="Claude Opus 5">`claude-opus-5`</Where> <Where from-model="opus-4-8" label="Claude Opus 4.8">`claude-opus-4-8`</Where> <Where from-model="opus-4-7" label="Claude Opus 4.7">`claude-opus-4-7`</Where> <Where from-model="opus-4-6" label="Claude Opus 4.6">`claude-opus-4-6`</Where> <Where from-model="opus-4-5" label="Claude Opus 4.5">`claude-opus-4-5`</Where> <Where from-model="opus-4-1" label="Claude Opus 4.1">`claude-opus-4-1`</Where> <Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">`claude-sonnet-5-5`</Where> <Where from-model="sonnet-5" label="Claude Sonnet 5">`claude-sonnet-5`</Where> <Where from-model="sonnet-5-6" label="Claude Sonnet 5.6">`claude-sonnet-5-6`</Where>）替换为您所用平台的 Claude Opus 5.6 ID：

| 平台 | Claude Opus 5.6 |
| ----- | ----- |
| Claude API | `claude-opus-5-6` |
| Amazon Bedrock（`bedrock-runtime`） | `global.anthropic.claude-opus-5-6` |
| Claude Platform on AWS | `claude-opus-5-6` |
| Claude Models on Google Cloud (Anthropic managed) | `claude-opus-5-6` |
| Claude Models on Google Cloud (Google managed) | `claude-opus-5-6` |
| Microsoft Foundry | `claude-opus-5-6` |

`claude-opus-5-6` 是一个固定的模型 ID，没有日期后缀，也没有单独的别名。某些设置需要额外的步骤：

* **SDK 常量：**&#x66F4;新到[您的 SDK 的最新版本](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview#latest-versions)以获取该模型的常量。如果这是一个新的主版本，还需[迁移到 API 版本 `2026-10-21`](https://platform.claude.com/docs/zh-CN/api/migration-2026-10-21)。
* **框架和网关：**&#x5982;果您使用的框架或网关会根据模型 ID 调整请求，请检查您的版本是否能识别此 ID。否则，它可能会拒绝该 ID，或发送 Claude Opus 5.6 会拒绝的设置。
* **Amazon Bedrock 端点：**&#x8868;中的 ID 适用于 `bedrock-runtime`（`InvokeModel` 和 `Converse` API）。如果您调用 `bedrock-mantle`，请查看其[支持的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock#supported-models)。如果 Claude Opus 5.6 未列出，请改为调用 `bedrock-runtime`。在更换端点之前，请检查[您所使用功能的支持情况](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#feature-support)，例如令牌计数。
* **Amazon Bedrock 区域：**`global` 前缀允许 AWS 在全球范围内路由您的请求。若要将请求保留在一个地理区域内，您需要该地理区域的前缀。在切换之前，请[检查 Claude Opus 5.6 支持哪些前缀](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#api-model-ids)，因为它可能不支持您的前缀。
* **Microsoft Foundry：**&#x521B;建一个 Claude Opus 5.6 部署，并将其名称作为模型 ID 发送。该模型[仅托管在 Anthropic 上](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#hosting-options)。<Where from-model="opus-5-5 opus-5 opus-4-8 sonnet-5-5 sonnet-5 sonnet-5-6" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Sonnet 5.5 or Claude Sonnet 5 or Claude Sonnet 5.6">如果您当前的部署托管在 Azure 上，此切换会改变您的提示的处理位置。</Where>

<Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* **Claude Models on Google Cloud (Google managed)：**&#x533A;域端点不提供 Claude Opus 5.6，因此请使用[全局或多区域端点](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed#global-multi-region-and-regional-endpoints)。

</Where>

## 请求要求

无论您从哪个模型开始，违反以下任一规则的请求都可能返回 400 错误：

* **数据保留：**&#x6EE1;足该模型的[数据保留要求](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#data-retention)。
* **思考：**&#x7701;略 `thinking` (csharp, go: `Thinking`)，或将其类型设置为 `"adaptive"`。无论哪种方式，[自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)都会开启。<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">若要减少思考，请[降低 effort 级别](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#thinking-cant-be-disabled)。</Where>
* **历史记录：**&#x5F53;您回传思考块时，请[保持之前的轮次不变](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#keep-earlier-turns-unchanged)。
* **工具选择：**&#x4F7F;用 `tool_choice` (java, php: `toolChoice`; csharp, go: `ToolChoice`) 类型 `auto`（默认值）或 `none`。<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">若要获得工具调用，请[在提示中提出要求](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#forced-tool-use)。</Where>
* **采样参数：**&#x7701;略 [`temperature`、`top_p` 和 `top_k`](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#sampling-parameters)。
* **预填充：**&#x4E0D;要以预填充的助手轮次结束 `messages` (csharp, go: `Messages`)。
* **计算机使用：**&#x58F0;明 `computer_toolset_20260801` 工具集，而不是更早的工具版本。<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">该工具集还会[改变您的智能体循环](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#computer-use-toolset)。</Where>
* **顾问工具（beta）：**&#x4F7F;用[受支持的顾问](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/advisor-tool#model-compatibility)。API 会拒绝 Sonnet 模型、Haiku 模型以及 Claude Opus 5 之前的 Opus 模型。<Where from-model="opus-4-8 opus-4-7 opus-4-6 sonnet-5" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Sonnet 5">每个受支持的顾问都会[以加密形式返回其建议](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/advisor-tool#result-variants)，因此请更新任何读取建议文本的代码。</Where>
* **回退模型（beta）：**&#x5728; `fallbacks` (csharp, go: `Fallbacks`) 列表中，只指定[允许的回退模型](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#fallback-models)。

以下请求满足这些规则。其 [effort 级别](https://platform.claude.com/docs/zh-CN/build-with-claude/effort#recommended-effort-levels)控制模型的思考量：`low`、`medium`（默认值）、`high`、`xhigh` 或 `max`。

<CodeGroup>
  <CodeGroupItem>
    此请求发送来自您的 [CLI 登录](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#sign-in-with-the-cli)的访问令牌。工作负载（例如 CI 作业）则改用来自 [Workload Identity Federation](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#authenticate-from-your-workload) 的令牌。如果您有开发者 API 密钥，请[发送该密钥来代替令牌](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#run-the-docs-samples-with-a-key)。

    ```bash cURL
    curl https://api.anthropic.com/v1/messages \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -H "content-type: application/json" \
      -d '{
        "model": "claude-opus-5-6",
        "max_tokens": 4096,
        "messages": [{
          "role": "user",
          "content": "Analyze the trade-offs between microservices and monolithic architectures"
        }],
        "output_config": {
          "effort": "medium"
        }
      }'
    ```
  </CodeGroupItem>

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 4096 \
    --output-config '{effort: medium}' \
    --message '{role: user, content: "Analyze the trade-offs between microservices and monolithic architectures"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=4096,
      messages=[
          {
              "role": "user",
              "content": "Analyze the trade-offs between microservices and monolithic architectures",
          }
      ],
      output_config={"effort": "medium"},
  )

  for block in response.content:
      if block.type == "text":
          print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 4096,
    messages: [
      {
        role: "user",
        content: "Analyze the trade-offs between microservices and monolithic architectures"
      }
    ],
    output_config: {
      effort: "medium"
    }
  });

  const textBlock = response.content.find((block) => block.type === "text");
  console.log(textBlock?.text);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 4096,
      Messages = [
          new UserMessageParam
          {
              Content = "Analyze the trade-offs between microservices and monolithic architectures"
          }
      ],
      OutputConfig = new OutputConfig
      {
          Effort = Effort.Medium
      }
  };

  var message = await client.Messages.Create(parameters);
  foreach (var block in message.Content)
  {
      if (block.TryPickText(out var textBlock))
      {
          Console.WriteLine(textBlock.Text);
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 4096,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Analyze the trade-offs between microservices and monolithic architectures")),
  	},
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortMedium,
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  for _, block := range response.Content {
  	if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
  		fmt.Println(textBlock.Text)
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(4096L)
      .addUserMessage("Analyze the trade-offs between microservices and monolithic architectures")
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.MEDIUM)
          .build())
      .build();

  Message response = client.messages().create(params);
  response.content().stream()
      .flatMap(block -> block.text().stream())
      .forEach(textBlock -> IO.println(textBlock.text()));
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 4096,
      messages: [
          ['role' => 'user', 'content' => 'Analyze the trade-offs between microservices and monolithic architectures']
      ],
      model: Model::CLAUDE_OPUS_5_6,
      outputConfig: ['effort' => 'medium'],
  );

  foreach ($message->content as $block) {
      if ($block instanceof \Anthropic\Messages\TextBlock) {
          echo $block->text, PHP_EOL;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 4096,
    messages: [
      { role: "user", content: "Analyze the trade-offs between microservices and monolithic architectures" }
    ],
    output_config: {
      effort: "medium"
    }
  )

  message.content.each do |block|
    puts block.text if block.is_a?(Anthropic::Models::TextBlock)
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = MessageParam::user(
      "Analyze the trade-offs between microservices and monolithic architectures",
  );
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(4096)
      .messages([question])
      .output_config(OutputConfig::new().effort(EffortLevel::Medium))
      .build();
  let response = client.messages().create(params).await?;

  println!("{}", response.text());
  ```
</CodeGroup>

请按块类型读取响应，因为 `thinking` 块可能排在最前面。本页的示例设置了较低的输出限制，因此在复制示例时请[重新审视该限制](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-5-5)。

## 破坏性变更

这些变更可能导致请求失败，或破坏处理其响应的代码。

### 必须启用 30 天数据保留，符合条件的组织除外

Claude Opus 5.6 [要求 30 天数据保留](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#data-retention)，除非您的组织有资格以零数据保留（ZDR）方式使用它。它是[受管控模型（Covered Model）](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)，而您当前的模型不是。

在 Claude API 上，不满足该要求的请求会返回 400 错误。您需要采取的措施取决于您组织的安排：

* **标准数据保留：**&#x65E0;需任何更改。
* **[Enterprise Frontier Safeguards ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview)：**&#x60A8;可以在此安排下使用 Claude Opus 5.6。
* **[Legacy ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope)：**&#x6307;任何其他 ZDR 安排。在迁移流量之前，请[检查您能否在 Legacy ZDR 下使用该模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#legacy-zdr-eligibility)。并非每个组织都可以，有些组织需要先获得批准或接受条款。

如果您的 Legacy ZDR 安排不涵盖 Claude Opus 5.6，请[为某个工作区启用 30 天保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#enable-30-day-retention-for-a-workspace)，并从该工作区调用模型。该设置适用于整个工作区，因此请将任何需要 Legacy ZDR 的工作负载保留在另一个工作区中，并使用不要求数据保留的模型。

该要求同样适用于云平台，在云平台上您[可能需要开启数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)。在 Amazon Bedrock 上，您的账户已为其他模型开启的数据保留也可能适用于此模型。在切换之前，请阅读 [Amazon Bedrock 上的数据保留](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#data-retention)，包括谁可以在 AWS GovCloud (US) 中使用该模型。

在 Claude Models on Google Cloud (Google managed) 上，在您[开启数据共享](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed#data-sharing)之前，请求会返回 403 错误。已获批以 ZDR 方式使用该模型的项目不受此限制。

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

### 无法禁用思考

带有 `thinking: {"type": "disabled"}` 的请求会返回 400 错误：

```text wrap
"thinking.type.disabled" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
```

将类型更改为 `"adaptive"`，或省略 `thinking` (csharp, go: `Thinking`)。如果您之前禁用思考是为了节省令牌，请改用较低的 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 级别。

之前，在 Claude Opus 5 等模型上：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5",
      "max_tokens": 16000,
      "thinking": {"type": "disabled"},
      "messages": [{"role": "user", "content": "..."}]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5 \
    --max-tokens 16000 \
    --thinking '{type: disabled}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-opus-5",
      max_tokens=16000,
      thinking={"type": "disabled"},
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-opus-5",
    max_tokens: 16000,
    thinking: { type: "disabled" },
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigDisabled(),
      Messages = [new UserMessageParam { Content = "..." }],
  });
  ```

  ```go Go
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfDisabled: &anthropic.ThinkingConfigDisabledParam{},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5)
      .maxTokens(16000L)
      .thinking(ThinkingConfigDisabled.builder().build())
      .addUserMessage("...")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_OPUS_5,
      maxTokens: 16000,
      thinking: ThinkingConfigDisabled::with(),
      messages: [['role' => 'user', 'content' => '...']],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5,
    max_tokens: 16000,
    thinking: Anthropic::ThinkingConfigDisabled.new,
    messages: [{ role: "user", content: "..." }]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5)
      .max_tokens(16_000)
      .thinking(ThinkingConfigParam::disabled())
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

之后，在 Claude Opus 5.6 上：

<CodeGroup>
  ```bash cURL
  # 思考始终开启；由 effort 控制
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "output_config": {"effort": "low"},
      "messages": [{"role": "user", "content": "..."}]
    }'
  ```

  ```bash CLI
  # 思考始终开启；由 effort 进行控制
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 16000 \
    --output-config '{effort: low}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      output_config={"effort": "low"},  # thinking is always on; effort is the control
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    output_config: { effort: "low" }, // thinking is always on; effort is the control
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      OutputConfig = new() { Effort = Effort.Low }, // thinking is always on; effort is the control
      Messages = [new UserMessageParam { Content = "..." }],
  });
  ```

  ```go Go
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortLow, // thinking is always on; effort is the control
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      // 思考始终开启；由 effort 控制
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.LOW)
          .build())
      .addUserMessage("...")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 16000,
      // 思考始终开启；通过 effort 进行控制
      outputConfig: OutputConfig::with(effort: Effort::LOW),
      messages: [['role' => 'user', 'content' => '...']],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16000,
    # 思考始终开启；effort 是控制参数
    output_config: { effort: Anthropic::OutputConfig::Effort::LOW },
    messages: [{ role: "user", content: "..." }]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(16_000)
      // 思考始终开启；由 effort 控制
      .output_config(OutputConfig::new().effort(EffortLevel::Low))
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

</Where>

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

### `between_tools` 思考类型会返回错误

带有 `thinking: {"type": "between_tools"}`（在 Claude Sonnet 5.5 上会关闭预先思考）的请求会返回 400 错误。将类型更改为 `"adaptive"`，或省略 `thinking` (csharp, go: `Thinking`)。在您希望减少思考的地方使用较低的 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 级别，并提高 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) 为思考留出空间。

之前，在 Claude Sonnet 5.5 上：

```json
{
  "model": "claude-sonnet-5-5",
  "max_tokens": 4096,
  "thinking": { "type": "between_tools" },
  "messages": [{ "role": "user", "content": "..." }]
}
```

之后，在 Claude Opus 5.6 上：

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 16000,
  "output_config": { "effort": "low" },
  "messages": [{ "role": "user", "content": "..." }]
}
```

</Where>

<Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

### 思考预算会返回错误

带有 `thinking: {"type": "enabled", "budget_tokens": N}` 的请求会返回 400 错误：

```text wrap
"thinking.type.enabled" is not supported for this model. Use "thinking.type.adaptive" and "output_config.effort" to control thinking behavior.
```

将类型更改为 `"adaptive"`，并用某个 [effort 级别](https://platform.claude.com/docs/zh-CN/build-with-claude/effort#effort-levels)替换预算。从 `medium` 开始，并在您自己的任务上测试几个级别，而不是换算 `budget_tokens` (java, php: `budgetTokens`; csharp, go: `BudgetTokens`) 值。

之前，在 Claude Opus 4.6 等模型上：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-4-6",
      "max_tokens": 16000,
      "thinking": {
        "type": "enabled",
        "budget_tokens": 10000
      },
      "messages": [
        {
          "role": "user",
          "content": "..."
        }
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-4-6 \
    --max-tokens 16000 \
    --thinking '{type: enabled, budget_tokens: 10000}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-opus-4-6",
      max_tokens=16000,
      thinking={"type": "enabled", "budget_tokens": 10000},
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-opus-4-6",
    max_tokens: 16000,
    thinking: { type: "enabled", budget_tokens: 10000 },
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus4_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigEnabled(budgetTokens: 10000),
      Messages = [new UserMessageParam { Content = "..." }]
  };

  var response = await client.Messages.Create(parameters);
  Console.WriteLine(response);
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus4_6,
  	MaxTokens: 16000,
  	Thinking:  anthropic.ThinkingConfigParamOfEnabled(10000),
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_4_6)
      .maxTokens(16000L)
      .enabledThinking(10000L)
      .addUserMessage("...")
      .build();

  Message response = client.messages().create(params);
  IO.println(response);
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 16000,
      messages: [['role' => 'user', 'content' => '...']],
      model: Model::CLAUDE_OPUS_4_6,
      thinking: ['type' => 'enabled', 'budgetTokens' => 10000],
  );
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_4_6,
    max_tokens: 16000,
    thinking: {
      type: "enabled",
      budget_tokens: 10000
    },
    messages: [
      { role: "user", content: "..." }
    ]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus4_6)
      .max_tokens(16_000)
      .thinking(ThinkingConfigParam::enabled(10_000))
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

之后，在 Claude Opus 5.6 上：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 16000,
      "thinking": {
        "type": "adaptive"
      },
      "output_config": {
        "effort": "medium"
      },
      "messages": [
        {
          "role": "user",
          "content": "..."
        }
      ]
    }'
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 16000 \
    --thinking '{type: adaptive}' \
    --output-config '{effort: medium}' \
    --message '{role: user, content: "..."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-opus-5-6",
      max_tokens=16000,
      thinking={"type": "adaptive"},
      output_config={"effort": "medium"},  # or "max", "xhigh", "high", "low"
      messages=[{"role": "user", "content": "..."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 16000,
    thinking: { type: "adaptive" },
    output_config: { effort: "medium" }, // or "max", "xhigh", "high", "low"
    messages: [{ role: "user", content: "..." }]
  });
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 16000,
      Thinking = new ThinkingConfigAdaptive(),
      OutputConfig = new OutputConfig { Effort = Effort.Medium }, // or Max, Xhigh, High, Low
      Messages = [new UserMessageParam { Content = "..." }]
  };

  var response = await client.Messages.Create(parameters);
  Console.WriteLine(response);
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 16000,
  	Thinking: anthropic.ThinkingConfigParamUnion{
  		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
  	},
  	OutputConfig: anthropic.OutputConfigParam{
  		Effort: anthropic.OutputConfigEffortMedium, // or Max, Xhigh, High, Low
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(response)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(16000L)
      .thinking(ThinkingConfigAdaptive.builder().build())
      .outputConfig(OutputConfig.builder()
          .effort(OutputConfig.Effort.MEDIUM) // or MAX, XHIGH, HIGH, LOW
          .build())
      .addUserMessage("...")
      .build();

  Message response = client.messages().create(params);
  IO.println(response);
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 16000,
      messages: [['role' => 'user', 'content' => '...']],
      model: Model::CLAUDE_OPUS_5_6,
      thinking: ['type' => 'adaptive'],
      outputConfig: ['effort' => 'medium'], // or 'max', 'xhigh', 'high', 'low'
  );
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 16000,
    thinking: {
      type: "adaptive"
    },
    output_config: {
      effort: "medium" # or "max", "xhigh", "high", "low"
    },
    messages: [
      { role: "user", content: "..." }
    ]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(16_000)
      .thinking(ThinkingConfigParam::adaptive())
      .output_config(OutputConfig::new().effort(EffortLevel::Medium)) // or Max, XHigh, High, Low
      .messages([MessageParam::user("...")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

</Where>

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

### 响应可能以思考块开头

每个 Claude Opus 5.6 请求都会开启思考，因此任何响应都可能以 `thinking` 块开头。<Where from-model="opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">在您当前的模型上，除非您要求，否则思考是关闭的。</Where>如果您尚未进行以下更改，请进行这些更改：

* **按类型读取块：**&#x6309;内容块的 `type` 而不是位置来选择它们。诸如 `content[0].text` 之类的代码会出错，将第一个块视为文本的流处理程序也会出错。
* **原样回传思考块：**&#x5F53;您返回工具结果时，[按收到的样子原样回传助手消息](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#send-thinking-blocks-back)，包括空块。经过编辑、重新排序或部分丢弃的思考块会返回 400 错误。
* **为思考令牌预留预算：**&#x5B83;们计入 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`)，并[按输出令牌计费](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/pricing)，即使其文本未被返回。若要减少消耗，请降低 effort 级别。
* **更新替代思考的提示：**&#x8981;求写出推理过程的提示（例如 `<thinking>` 部分）[可能会被拒绝](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction)。请审查所有[为禁用思考而编写的提示](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-5#prompts-written-for-thinking-disabled)。

#### 显示思考文本或进度更新

默认情况下，`thinking` 块为空。这会隐藏模型的推理及其[进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates)：即工具调用之间长度超过一两句话的任何文本。较短的文本保留在 `text` 块中。

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">您当前的模型会在 `text` 块中返回工具调用之间的所有文本。</Where> <Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">使用 `between_tools` 时，Claude Sonnet 5.5 会在每个进度更新中返回摘要。</Where> <Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">开启思考后，它默认还会对其推理进行摘要。</Where>切换后，您的界面可能会停止显示这些内容，且不会出现错误。若要[获取摘要](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#display-values)，请将 `thinking` (csharp, go: `Thinking`) 的 `display` (ruby: `display_`; csharp, go: `Display`) 字段设置为以下值之一：

* **`"updates"`（beta）：**&#x8FD4;回每个进度更新的摘要，并保持推理隐藏。它需要 `thinking-display-updates-2026-08-18` beta 标头。
* **`"summarized"`：**&#x8FD4;回进度更新和推理的摘要，两者混合在一起。

以下示例请求这两种摘要：

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    在请求正文中，将 `thinking` 设置为 `{"type": "adaptive", "display": "summarized"}`。
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    在请求正文中，将 `thinking` 设置为 `{"type": "adaptive", "display": "summarized"}`。
  </CodeGroupItem>

  ```python Python
  thinking = {
      "type": "adaptive",
      "display": "summarized",
  }
  ```

  ```typescript TypeScript
  const thinking = {
    type: "adaptive",
    display: "summarized"
  };
  ```

  ```csharp C#
  var thinking = new ThinkingConfigAdaptive { Display = Display.Summarized };
  ```

  ```go Go
  thinking := anthropic.ThinkingConfigParamUnion{
  	OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{
  		Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
  	},
  }
  ```

  ```java Java
  ThinkingConfigAdaptive thinking = ThinkingConfigAdaptive.builder()
      .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
      .build();
  ```

  ```php PHP
  $thinking = ['type' => 'adaptive', 'display' => 'summarized'];
  ```

  ```ruby Ruby
  thinking = {
    type: "adaptive",
    display: "summarized"
  }
  ```

  ```rust Rust
  let thinking = ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized);
  ```
</CodeGroup>

按顺序渲染每个 `text` 块和每个非空的 `thinking` 块。摘要仅用于显示，因为它们不是模型的原始措辞。您也可以[通过提示请求进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#user-facing-progress-updates)。

</Where>

### 默认情况下，编辑之前的轮次会返回错误

在 Claude Opus 5.6 上，[对话需要是仅追加的](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#editing-earlier-turns)。当您回传思考块时，API 会检查 `system` (ruby: `system_`; csharp, go: `System`) 提示、`tools` (csharp, go: `Tools`) 以及该块之前的消息是否未发生变化。默认情况下，未通过此[前缀检查](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#prefix-check)的请求会返回["bound to a different conversation" 400 错误](https://platform.claude.com/docs/zh-CN/api/errors#thinking-block-conversation-mismatch)。<Where from-model="opus-5-5 sonnet-5-5" label="Claude Opus 5.5 or Claude Sonnet 5.5">在您当前的模型上，相同的请求[可能不会返回错误](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#possible-400-error)。</Where> <Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">该检查不会在您当前的模型上运行。</Where> <Where from-model="sonnet-5-6" label="Claude Sonnet 5.6">您当前的模型也有相同的规则。当对话切换模型时，同样要保持之前的轮次不变。</Where>

如果 Claude Agent SDK 等产品管理您的历史记录，请了解[该检查是否会影响您](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#who-is-affected)。

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

准备您的代码：

1. **找出编辑操作。**&#x5C06;您的代码与[常见编辑表](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#what-to-check)进行比较。

2. **替换每个编辑操作。**&#x4F7F;用其对应的[仅追加模式](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/change-tools-or-instructions)。以下两种常见模式还能保持您的[提示缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching)命中：

   * **指令：**&#x5728;[受支持的平台](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages#feature-availability)上，追加一条 [`role: "system"` 消息](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages)。<Where from-model="opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">您当前的模型不支持这些消息，因此请在切换时进行此更改。</Where>
   * **工具（beta）：**&#x5728;系统消息中添加或移除工具，并发送[适用于您平台的 beta 标头](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages#mid-conversation-tool-changes)。

3. **将每个思考块回传到其原始位置。**&#x5305;括空块和[进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates)，即保存工具调用之间文本的 `thinking` 块。

4. **固定 MCP 工具列表（beta）。**&#x5982;果您在使用 MCP 连接器时没有[固定列表](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#pin-mcp-tool-list)，服务器工具的变化可能导致检查失败。

5. **通过测试找出您遗漏的编辑操作。**&#x5728; Claude Opus 5.6 上运行[前缀检查测试](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation#how-to-tell-whether-your-integration-is-impacted)。<Where from-model="opus-5-5" label="Claude Opus 5.5">您可以先在 Claude Opus 5.5 上开始测试，但那次运行不涵盖进度更新或 MCP 工具列表。</Where>

</Where>

未通过检查的 [Message Batches 项](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation#batches)默认不会收到错误，API 可能会改为丢弃未通过检查的块。

#### 如果您无法避免编辑

正在进行的对话可能已经包含编辑，或者需要本指南所要求的某项编辑，例如更改的工具定义。<Where from-model="opus-5-5 sonnet-5-5 sonnet-5-6" label="Claude Opus 5.5 or Claude Sonnet 5.5 or Claude Sonnet 5.6">该检查也涵盖切换之前的思考块。</Where> <Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">只有当对话中已经包含来自[具有保留思考功能的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#outcomes)（例如 Claude Opus 5.6）的块时，编辑才可能导致检查失败。</Where>如果检查会失败，您可以在当前模型上完成对话而不应用本指南中的更改，或者让 API 丢弃未通过检查的块。

若要丢弃这些块，请更改该对话的每个剩余请求。发送标头 `anthropic-beta: thinking-binding-controls-2026-08-01`，并在 `thinking` 字段中添加 `block_binding`，放在任何 `display` 设置旁边：

```json
{
  "thinking": {
    "type": "adaptive",
    "block_binding": { "prefix_mismatch_behavior": "drop_block" }
  }
}
```

此后，请求会成功，但不包含这些块中的推理。请将 `"drop_block"` 视为权宜之计，因为[丢弃块可能会增加输出令牌](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation#drop-block-cost)。

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

### 不支持强制工具使用

`tool_choice` (java, php: `toolChoice`; csharp, go: `ToolChoice`) 类型 `any` 和 `tool` 会返回 400 错误，在令牌计数端点上也是如此：

```text wrap
tool_choice: type "tool" and "any" are not supported for this model.
```

将 `auto` 与[严格工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/strict-tool-use)（strict tool use）或[结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs)（structured outputs）一起使用，并在提示中说明何时适用该工具。模型可能不会调用该工具，因此请处理不含 `tool_use` 块的响应。

之前，在 Claude Opus 5 等模型上：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5",
      "max_tokens": 1024,
      "tools": [{
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "input_schema": {
          "type": "object",
          "properties": {
            "location": {
              "type": "string",
              "description": "The city and state, e.g. San Francisco, CA"
            }
          },
          "required": ["location"],
          "additionalProperties": false
        }
      }],
      "tool_choice": {"type": "tool", "name": "get_weather"},
      "messages": [{"role": "user", "content": "What is the weather in Paris?"}]
    }'
  ```

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-opus-5
  max_tokens: 1024
  tools:
    - name: get_weather
      description: Get the current weather in a given location
      input_schema:
        type: object
        properties:
          location:
            type: string
            description: The city and state, e.g. San Francisco, CA
        required: [location]
        additionalProperties: false
  tool_choice:
    type: tool
    name: get_weather
  messages:
    - role: user
      content: What is the weather in Paris?
  YAML
  ```

  ```python Python
  client.messages.create(
      model="claude-opus-5",
      max_tokens=1024,
      tools=tools,
      tool_choice={"type": "tool", "name": "get_weather"},
      messages=[{"role": "user", "content": "What is the weather in Paris?"}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-opus-5",
    max_tokens: 1024,
    tools,
    tool_choice: { type: "tool", name: "get_weather" },
    messages: [{ role: "user", content: "What is the weather in Paris?" }]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5,
      MaxTokens = 1024,
      Tools = [.. tools],
      ToolChoice = new ToolChoiceTool { Name = "get_weather" },
      Messages = [new UserMessageParam { Content = "What is the weather in Paris?" }],
  });
  ```

  ```go Go
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:      anthropic.ModelClaudeOpus5,
  	MaxTokens:  1024,
  	Tools:      tools,
  	ToolChoice: anthropic.ToolChoiceParamOfTool("get_weather"),
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("What is the weather in Paris?")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5)
      .maxTokens(1024L)
      .tools(tools)
      .toolChoice(ToolChoiceTool.of("get_weather"))
      .addUserMessage("What is the weather in Paris?")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_OPUS_5,
      maxTokens: 1024,
      tools: $tools,
      toolChoice: ToolChoiceTool::with(name: 'get_weather'),
      messages: [['role' => 'user', 'content' => 'What is the weather in Paris?']],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5,
    max_tokens: 1024,
    tools: tools,
    tool_choice: Anthropic::ToolChoiceTool.new(name: "get_weather"),
    messages: [{ role: "user", content: "What is the weather in Paris?" }]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5)
      .max_tokens(1024)
      .tools(tools)
      .tool_choice(ToolChoice::tool("get_weather"))
      .messages([MessageParam::user("What is the weather in Paris?")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

之后，在 Claude Opus 5.6 上：

<CodeGroup>
  ```bash cURL
  # 启用严格工具使用
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "tools": [{
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "input_schema": {
          "type": "object",
          "properties": {
            "location": {
              "type": "string",
              "description": "The city and state, e.g. San Francisco, CA"
            }
          },
          "required": ["location"],
          "additionalProperties": false
        },
        "strict": true
      }],
      "tool_choice": {"type": "auto"},
      "messages": [{
        "role": "user",
        "content": "What is the weather in Paris? Use the get_weather tool."
      }]
    }'
  ```

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 1024
  tools:
    - name: get_weather
      description: Get the current weather in a given location
      input_schema:
        type: object
        properties:
          location:
            type: string
            description: The city and state, e.g. San Francisco, CA
        required: [location]
        additionalProperties: false
      # 开启严格工具使用
      strict: true
  tool_choice:
    type: auto
  messages:
    - role: user
      content: What is the weather in Paris? Use the get_weather tool.
  YAML
  ```

  ```python Python
  client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      # 启用严格工具使用
      tools=[{**tool, "strict": True} for tool in tools],
      tool_choice={"type": "auto"},
      messages=[
          {
              "role": "user",
              "content": "What is the weather in Paris? Use the get_weather tool.",
          }
      ],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    // 启用严格工具使用
    tools: tools.map((tool) => ({ ...tool, strict: true })),
    tool_choice: { type: "auto" },
    messages: [
      {
        role: "user",
        content: "What is the weather in Paris? Use the get_weather tool."
      }
    ]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      // 启用严格工具使用
      Tools = [.. tools.Select(tool => tool with { Strict = true })],
      ToolChoice = new ToolChoiceAuto(),
      Messages =
      [
          new UserMessageParam { Content = "What is the weather in Paris? Use the get_weather tool." },
      ],
  });
  ```

  ```go Go
  // 启用严格工具使用
  var strictTools []anthropic.ToolUnionParam
  for _, tool := range tools {
  	strictTool := *tool.OfTool
  	strictTool.Strict = anthropic.Bool(true)
  	strictTools = append(strictTools, anthropic.ToolUnionParam{OfTool: &strictTool})
  }
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:      anthropic.ModelClaudeOpus5_6,
  	MaxTokens:  1024,
  	Tools:      strictTools,
  	ToolChoice: anthropic.ToolChoiceUnionParam{OfAuto: &anthropic.ToolChoiceAutoParam{}},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(
  			anthropic.NewTextBlock("What is the weather in Paris? Use the get_weather tool."),
  		),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024L)
      // 启用严格工具使用
      .tools(tools.stream()
          .map(tool -> tool.tool()
              .map(customTool -> customTool.toBuilder()
                  .strict(true)
                  .build())
              .map(ToolUnion::ofTool)
              .orElse(tool))
          .toList())
      .toolChoice(ToolChoiceAuto.builder().build())
      .addUserMessage("What is the weather in Paris? Use the get_weather tool.")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 1024,
      // 启用严格的工具使用
      tools: array_map(fn (Tool $tool) => $tool->withStrict(true), $tools),
      toolChoice: ToolChoiceAuto::with(),
      messages: [
          [
              'role' => 'user',
              'content' => 'What is the weather in Paris? Use the get_weather tool.',
          ],
      ],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    # 启用严格工具使用
    tools: tools.map { |tool| tool.merge(strict: true) },
    tool_choice: Anthropic::ToolChoiceAuto.new,
    messages: [
      { role: "user", content: "What is the weather in Paris? Use the get_weather tool." }
    ]
  )
  ```

  ```rust Rust
  let question = MessageParam::user("What is the weather in Paris? Use the get_weather tool.");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      // 启用严格工具使用
      .tools(tools.map(|tool| tool.strict(true)))
      .tool_choice(ToolChoice::auto())
      .messages([question])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

此示例将每个工具都设为严格模式。在您的代码中，只对其 `input_schema` (java, php: `inputSchema`; csharp, go: `InputSchema`) 符合 [JSON Schema 限制](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#json-schema-limitations)的自定义工具添加 `strict: true`。例如，每个对象都必须设置 `additionalProperties: false`。使用严格工具时，还需[处理不符合您 schema 的输出](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#schema-checks)并[移除非标准 schema 关键字](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#schema-keywords)。

</Where>

<Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

### 采样参数会返回错误

发送 `temperature`、`top_p` 或 `top_k` [可能会返回 400 错误](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#sampling-parameters)，即使使用默认值也是如此。请省略它们，并使用提示来引导模型的行为。

</Where>

<Where from-model="opus-4-5 opus-4-1" label="Claude Opus 4.5 or Claude Opus 4.1">

### 预填充会返回错误

以预填充的助手轮次结束的请求会返回 400 错误。请改用[结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs)或系统提示指令。

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

### 结构化输出针对罕见的 schema 不匹配情况新增了停止原因

不符合您的 schema 的响应可能带有停止原因 `schema_enforcement_failed`，而您当前的模型不会返回此停止原因。Amazon Bedrock 则会返回错误。这适用于[结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs)和[严格工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/strict-tool-use)。如需了解更多信息，请参阅[结构化输出故障排除](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed)。

迁移到[您的 SDK 的最新版本](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview#latest-versions)，并更新读取响应的代码：

* **先检查停止原因：**&#x4EC5;在 `end_turn` 时使用 JSON 输出，仅在 `tool_use` 时运行工具调用。
* **处理 `schema_enforcement_failed`：**&#x4E22;弃该响应，并进行有限次数的重试。
* **从最后一个 `text` 块读取 JSON 输出：**&#x8F83;早的块可能包含不完整的 JSON。
* **按键名读取值：**&#x53EF;选字段以及严格工具输入的所有字段都可能以任意顺序出现。
* **捕获解析错误：**&#x5728; Python 和 TypeScript 中，`client.messages.parse()` 可能会引发 JSON 错误。

然后，更新您的请求：

* **允许值缺失：**&#x5982;果 schema 要求的某个值在您的源文本中不存在，模型可能会编造一个值，或无法符合 schema。重试可能没有帮助，因此请将该字段设为可选或允许 `null`。如果您的提示要求 `null`，schema 必须允许它。
* **在 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) 中留出空间：**&#x54CD;应使用的输出令牌可能多于其返回的内容。请预留约为预期输出两倍的空间，包括思考。
* **重试 429 和 529 错误：**&#x41;PI 在[编译 JSON 输出 schema](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#schema-compilation) 时可能会返回这些错误。

如果您使用流式传输，还需进行两项更改：

* **提高较短的空闲超时：**&#x8F93;出以更大的片段到达，事件之间的间隔最长可达 30 秒。
* **丢弃不完整的工具调用：**&#x5982;果某个调用没有 `content_block_stop` 事件，请不要运行它或将其回传。该流可能以 `error` 事件结束。

### 大多数非标准 schema 关键字会返回错误

使用结构化输出或严格工具使用时，大多数[不属于 JSON Schema 的关键字](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#schema-keywords)会返回 400 错误。请移除它们，并将 `nullable` 替换为列出原始 schema 和 `{"type": "null"}` 的 `anyOf`。更改工具的 schema [算作一次编辑](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#keep-earlier-turns-unchanged)，因此请尽可能在新对话中进行。

其他 [JSON Schema 限制](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#json-schema-limitations)仍然适用，但[复杂度限制](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#explicit-limits)高于 Claude 5.5 及更早的模型。一个请求可以有 256 个严格工具，而不是 20 个，并且对可选参数和联合类型参数的限制不再适用。

</Where>

<Where from-model="opus-4-5 opus-4-1" label="Claude Opus 4.5 or Claude Opus 4.1">

### `output_format` 参数可能会返回错误

用于结构化输出的 `output_format` 参数已被弃用。请将其值移至 `output_config.format` (ruby: `output_config.format_`; java, php: `outputConfig.format`; csharp, go: `OutputConfig.Format`)。已弃用的参数是否失败取决于您的发送方式：

* **在请求正文中：**&#x9664;非您添加 `structured-outputs-2025-11-13` beta 标头，否则 API 会返回 400 错误。
* **作为 Python SDK（v1.0 及更高版本）中的 schema 字典：**&#x53;DK 会引发 `TypeError`。
* **作为传递给 `parse()` 或 `stream()` 的 Pydantic 模型：**&#x65E0;需更改，也无需 beta 标头即可正常工作，因为 SDK 会将其作为 `output_config` 发送。

</Where>

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

### 计算机使用需要工具集

Claude Opus 5.6 通过 `computer_toolset_20260801` 工具集支持[计算机使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/computer-use-tool)。任何更早的版本（例如 `computer_20251124` 或 `computer_20250124`）都会返回 400 错误。在 Claude API 上，错误消息以 `'claude-opus-5-6' does not support tool types:` 开头，并指出被拒绝的类型。

迁移到工具集：

1. 删除旧版本的 beta 标头，并发送不带 `name` (csharp, go: `Name`) 或显示尺寸的 `computer_toolset_20260801` 条目。以下示例展示了在 Claude API 上执行此步骤。
2. 在您的智能体循环中，处理一个轮次中的每个 `tool_use` 块，因为 Claude 可能同时发送多个操作。
3. 从每个块的 `name` (csharp, go: `Name`) 读取操作，而不是从 `input.action` 读取。
4. 在对应的结果中回显每个块的 `toolset_name` (java, php: `toolsetName`; csharp, go: `ToolsetName`)。
5. 完成[从 `computer_20251124` 迁移](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/computer-use-tool#migrate-from-computer-20251124)中的其余更改。

之前，在 Claude Opus 5 等模型上：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: computer-use-2025-11-24" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5",
      "max_tokens": 4096,
      "tools": [{
        "type": "computer_20251124",
        "name": "computer",
        "display_width_px": 1024,
        "display_height_px": 768
      }],
      "messages": [{"role": "user", "content": "Open the display settings."}]
    }'
  ```

  ```bash CLI
  ant beta:messages create --beta computer-use-2025-11-24 <<'YAML'
  model: claude-opus-5
  max_tokens: 4096
  tools:
    - type: computer_20251124
      name: computer
      display_width_px: 1024
      display_height_px: 768
  messages:
    - role: user
      content: Open the display settings.
  YAML
  ```

  ```python Python
  client.beta.messages.create(
      model="claude-opus-5",
      max_tokens=4096,
      betas=["computer-use-2025-11-24"],
      tools=[
          {
              "type": "computer_20251124",
              "name": "computer",
              "display_width_px": 1024,
              "display_height_px": 768,
          }
      ],
      messages=[{"role": "user", "content": "Open the display settings."}],
  )
  ```

  ```typescript TypeScript
  await client.beta.messages.create({
    model: "claude-opus-5",
    max_tokens: 4096,
    betas: ["computer-use-2025-11-24"],
    tools: [
      {
        type: "computer_20251124",
        name: "computer",
        display_width_px: 1024,
        display_height_px: 768
      }
    ],
    messages: [{ role: "user", content: "Open the display settings." }]
  });
  ```

  ```csharp C#
  await client.Beta.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5,
      MaxTokens = 4096,
      Betas = [AnthropicBeta.ComputerUse2025_11_24],
      Tools =
      [
          new BetaToolComputerUse20251124
          {
              DisplayWidthPx = 1024,
              DisplayHeightPx = 768,
          },
      ],
      Messages = [new BetaUserMessageParam { Content = "Open the display settings." }],
  });
  ```

  ```go Go
  client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5,
  	MaxTokens: 4096,
  	Betas:     []anthropic.AnthropicBeta{anthropic.AnthropicBetaComputerUse2025_11_24},
  	Tools: []anthropic.BetaToolUnionParam{
  		{OfComputerUseTool20251124: &anthropic.BetaToolComputerUse20251124Param{
  			DisplayWidthPx:  1024,
  			DisplayHeightPx: 768,
  		}},
  	},
  	Messages: []anthropic.BetaMessageParam{
  		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Open the display settings.")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5)
      .maxTokens(4096L)
      .addBeta(AnthropicBeta.COMPUTER_USE_2025_11_24)
      .addTool(BetaToolComputerUse20251124.builder()
          .displayWidthPx(1024L)
          .displayHeightPx(768L)
          .build())
      .addUserMessage("Open the display settings.")
      .build();

  client.beta().messages().create(params);
  ```

  ```php PHP
  $client->beta->messages->create(
      model: Model::CLAUDE_OPUS_5,
      maxTokens: 4096,
      betas: [AnthropicBeta::COMPUTER_USE_2025_11_24],
      tools: [
          BetaToolComputerUse20251124::with(
              displayWidthPx: 1024,
              displayHeightPx: 768,
          ),
      ],
      messages: [['role' => 'user', 'content' => 'Open the display settings.']],
  );
  ```

  ```ruby Ruby
  client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5,
    max_tokens: 4096,
    betas: [Anthropic::AnthropicBeta::COMPUTER_USE_2025_11_24],
    tools: [
      Anthropic::Beta::BetaToolComputerUse20251124.new(
        name: :computer,
        display_width_px: 1024,
        display_height_px: 768
      )
    ],
    messages: [{ role: "user", content: "Open the display settings." }]
  )
  ```

  ```rust Rust
  let computer = BetaToolComputerUse20251124::builder()
      .display_width_px(1024)
      .display_height_px(768)
      .build();
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5)
      .max_tokens(4096)
      .add_beta(AnthropicBeta::ComputerUse2025_11_24)
      .add_tool(computer)
      .messages([BetaMessageParam::user("Open the display settings.")])
      .build();
  client.beta().messages().create(params).await?;
  ```
</CodeGroup>

之后，在 Claude Opus 5.6 上：

<CodeGroup>
  ```bash cURL
  # 无需 beta 请求头；该 toolset 条目不接受 name 或显示尺寸参数
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 4096,
      "tools": [{"type": "computer_toolset_20260801"}],
      "messages": [{"role": "user", "content": "Open the display settings."}]
    }'
  ```

  ```bash CLI
  # 无需 beta 标头；该 toolset 条目不接受 name 或显示尺寸参数
  ant messages create \
    --model claude-opus-5-6 \
    --max-tokens 4096 \
    --tool '{type: computer_toolset_20260801}' \
    --message '{role: user, content: "Open the display settings."}'
  ```

  ```python Python
  client.messages.create(
      model="claude-opus-5-6",
      max_tokens=4096,
      # 无需 beta 标头；该 toolset 条目不接受 name 或显示尺寸参数
      tools=[{"type": "computer_toolset_20260801"}],
      messages=[{"role": "user", "content": "Open the display settings."}],
  )
  ```

  ```typescript TypeScript
  await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 4096,
    // 无需 beta 标头；toolset 条目不接受名称或显示尺寸
    tools: [{ type: "computer_toolset_20260801" }],
    messages: [{ role: "user", content: "Open the display settings." }]
  });
  ```

  ```csharp C#
  await client.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 4096,
      // 无需 beta 标头；toolset 条目不接受 name 或显示尺寸
      Tools = [new ComputerToolset20260801()],
      Messages = [new UserMessageParam { Content = "Open the display settings." }],
  });
  ```

  ```go Go
  client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 4096,
  	// 无需 beta 标头；toolset 条目不接受 name 或显示尺寸参数
  	Tools: []anthropic.ToolUnionParam{
  		{OfComputerToolset20260801: &anthropic.ComputerToolset20260801Param{}},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Open the display settings.")),
  	},
  })
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(4096L)
      // 无需 beta 标头；toolset 条目不接受名称或显示尺寸
      .addTool(ComputerToolset20260801.builder().build())
      .addUserMessage("Open the display settings.")
      .build();

  client.messages().create(params);
  ```

  ```php PHP
  $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 4096,
      // 无需 beta 标头；toolset 条目不接受名称或显示尺寸
      tools: [ComputerToolset20260801::with()],
      messages: [['role' => 'user', 'content' => 'Open the display settings.']],
  );
  ```

  ```ruby Ruby
  client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 4096,
    # 无需 beta 标头；该工具集条目不接受名称或显示尺寸
    tools: [Anthropic::ComputerToolset20260801.new],
    messages: [{ role: "user", content: "Open the display settings." }]
  )
  ```

  ```rust Rust
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(4096)
      // 无 beta 标头；toolset 条目不接受名称或显示尺寸
      .add_tool(ComputerToolset20260801::new())
      .messages([MessageParam::user("Open the display settings.")])
      .build();
  client.messages().create(params).await?;
  ```
</CodeGroup>

</Where>

<Where from-model="opus-5-5 sonnet-5-5" label="Claude Opus 5.5 or Claude Sonnet 5.5">

### Amazon Bedrock 上的计算机使用需要工具集

在 Amazon Bedrock 上，Claude Opus 5.6 会以 400 错误[拒绝 `computer_20251124` 工具](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#computer-use-toolset)，尽管您当前的模型接受它。若要[迁移到工具集](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/computer-use-tool#migrate-from-computer-20251124)，请声明 `computer_toolset_20260801`，删除旧版本的 beta 标头，并更新您的智能体循环。

</Where>

<Where from-model="opus-4-1" label="Claude Opus 4.1">

### 更早的工具版本需要更新

Claude Opus 5.6 仅接受 `text_editor_20250728` 版本的[文本编辑器工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/text-editor-tool)。请以名称 `str_replace_based_edit_tool` 声明它，并移除任何使用 `undo_edit` 命令的代码：

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    在请求正文中，将文本编辑器的 `tools` 条目替换为 `{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}`。
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    在请求正文中，将文本编辑器的 `tools` 条目替换为 `{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}`。
  </CodeGroupItem>

  ```python Python
  # 之前
  tools = [{"type": "text_editor_20250124", "name": "str_replace_editor"}]

  # 之后
  tools = [{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}]
  ```

  ```typescript TypeScript
  // 之前
  const legacyTools = [{ type: "text_editor_20250124", name: "str_replace_editor" }];

  // 之后
  const tools = [{ type: "text_editor_20250728", name: "str_replace_based_edit_tool" }];
  ```

  ```csharp C#
  var parameters = new MessageCreateParams
  {
      // 之前：{"type": "text_editor_20250124", "name": "str_replace_editor"}
      // 之后：
      Tools = [new ToolTextEditor20250728()],
      // ...
  };
  ```

  ```go Go
  params := anthropic.MessageNewParams{
  	// 之前：{"type": "text_editor_20250124", "name": "str_replace_editor"}
  	// 之后：
  	Tools: []anthropic.ToolUnionParam{
  		{OfTextEditor20250728: &anthropic.ToolTextEditor20250728Param{}},
  	},
  	// ...
  }
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      // 之前：{"type": "text_editor_20250124", "name": "str_replace_editor"}
      // 之后：
      .addTool(ToolTextEditor20250728.builder().build())
      // ...
      .build();
  ```

  ```php PHP
  $message = $client->messages->create(
      // 之前：['type' => 'text_editor_20250124', 'name' => 'str_replace_editor']
      // 之后：
      tools: [new ToolTextEditor20250728()],
      // ...
  );
  ```

  ```ruby Ruby
  # 之前
  legacy_tools = [{ type: "text_editor_20250124", name: "str_replace_editor" }]

  # 之后
  tools = [{ type: "text_editor_20250728", name: "str_replace_based_edit_tool" }]
  ```

  ```rust Rust
  // 之前
  let tools = [ToolTextEditor20250124::new()];

  // 之后
  let tools = [ToolTextEditor20250728::new()];
  ```
</CodeGroup>

如果您使用 `code_execution_20250522`，也请考虑[升级到 `code_execution_20260521`](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/code-execution-tool#upgrade-to-latest-tool-version)。

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

### 某些 MCP 服务器名称会返回错误

使用 [MCP 连接器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector)时，Claude Opus 5.6 会[拒绝某些服务器名称](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#mcp-server-names)，例如包含冒号的 `localhost:8080`。由 ASCII 字母、数字、连字符和下划线组成的短名称（例如 `example-mcp`）无需更改。

若要检查其他名称，请发送测试请求。如果请求失败，400 错误会给出命名规则。修复被拒绝的名称：

* **在新对话中：**&#x5728; `mcp_servers` (java, php: `mcpServers`; csharp: `McpServers`; go: `MCPServers`) 和 `tools` (csharp, go: `Tools`) 中重命名该服务器。
* **在正在进行的对话中：**&#x8FD8;要在您回传的每个 `mcp_tool_use` 块的 `server_name` (java, php: `serverName`; csharp, go: `ServerName`) 中重命名它。这会编辑之前的轮次，因此您可能需要[丢弃未通过检查的块](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#drop-failing-blocks)。

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-6" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.6">

### 快速模式请求可能会返回错误

如果[快速模式](https://platform.claude.com/docs/zh-CN/build-with-claude/fast-mode)不适用于您的 Claude Opus 5.6 请求，[`speed: "fast"` 会返回错误](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#fast-mode)。在切换之前，请[检查快速模式的可用位置](https://platform.claude.com/docs/zh-CN/build-with-claude/fast-mode#feature-availability)。Claude Opus 5.6 在 Claude Models on Google Cloud (Anthropic managed) 和 Claude Models on Google Cloud (Google managed) 上提供该模式。

<Where from-model="opus-5-5 opus-5" label="Claude Opus 5.5 or Claude Opus 5">

在不可用的地方，请使用 Claude Opus 5.5，或将请求改为标准速度：

</Where>

<Where from-model="opus-4-6" label="Claude Opus 4.6">

您的代码可能仍在发送 `speed: "fast"`，因为 Claude Opus 4.6 可以接受它并以标准速度运行。[在 Claude Opus 5.6 提供快速模式的地方](https://platform.claude.com/docs/zh-CN/build-with-claude/fast-mode#feature-availability)，这些请求会按溢价计费。若要保持标准速度：

</Where>

* **Messages API：**&#x79FB;除 `speed` (csharp, go: `Speed`)，如果您发送了 `fast-mode-2026-02-01` beta 标头，也将其移除。
* **Claude Managed Agents：**&#x4ECE;智能体的 `model` (csharp, go: `Model`) 对象中移除 `speed` (csharp, go: `Speed`)。

<Where from-model="opus-5-5" label="Claude Opus 5.5">

之前，在 Claude Opus 5.5 上：

```json
{
  "model": "claude-opus-5-5",
  "max_tokens": 4096,
  "speed": "fast",
  "messages": [{ "role": "user", "content": "..." }]
}
```

之后，在 Claude Opus 5.6 上以标准速度运行：

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 4096,
  "messages": [{ "role": "user", "content": "..." }]
}
```

在 Microsoft Foundry 上，速度由部署决定。若要使用标准速度，请使用 `claude-opus-5-6` 部署。若要使用快速模式，请保留您的 `claude-opus-5-5-fast` 部署。

</Where>

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Sonnet 5.5 or Claude Sonnet 5">

### 扩展批处理输出不可用

在 Claude Opus 5.6 上，`max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) [超过 128,000 的批处理请求会返回错误](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#extended-batch-output)，即使带有 `output-300k-2026-03-24` beta 标头也是如此。在您当前的模型上，该标头会[将上限提高到 300,000](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing#extended-output-beta)。请求的令牌数请勿超过 128,000 个。如果某个工作负载需要在单个轮次中获得更长的输出，请将其保留在您当前的模型上。

</Where>

<Where from-model="opus-4-1" label="Claude Opus 4.1">

### 响应可能在达到上下文窗口限制时停止

填满上下文窗口的响应会以 `model_context_window_exceeded` 停止。在没有 `model-context-window-exceeded-2025-08-26` beta 标头的情况下，当您的输入加上 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) 超过窗口时，Claude Opus 4.1 会返回 400 错误。只要输入能放入窗口，Claude Opus 5.6 就会接受请求，因此请处理此停止原因：

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    此工作流需要的逻辑超出了单个 shell 命令所能实现的范围。请使用 Anthropic SDK 运行它。
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    此工作流需要的逻辑超出了单个 shell 命令所能实现的范围。请使用 Anthropic SDK 运行它。
  </CodeGroupItem>

  ```python Python
  response = client.messages.create(...)

  if response.stop_reason == "model_context_window_exceeded":
      # 妥善处理上下文窗口限制
      pass
  ```

  ```typescript TypeScript
  const response = await client.messages.create(/* ... */);

  if (response.stop_reason === "model_context_window_exceeded") {
    // 妥善处理上下文窗口限制
  }
  ```

  ```csharp C#
  var response = await client.Messages.Create(...);

  if (response.StopReason?.Raw() == "model_context_window_exceeded")
  {
      // 妥善处理上下文窗口限制
  }
  ```

  ```go Go
  response, _ := client.Messages.New(ctx, params) // your existing request

  if response.StopReason == "model_context_window_exceeded" {
  	// 妥善处理上下文窗口限制
  }
  ```

  ```java Java
  Message response = client.messages().create(...);

  StopReason reason = response.stopReason().orElse(StopReason.END_TURN);
  if (reason.equals(StopReason.of("model_context_window_exceeded"))) {
      // 妥善处理上下文窗口限制
  }
  ```

  ```php PHP
  $response = $client->messages->create(...);

  if ($response->stopReason === 'model_context_window_exceeded') {
      // 适当处理上下文窗口限制
  }
  ```

  ```ruby Ruby
  response = client.messages.create(...)

  if response.stop_reason == :model_context_window_exceeded
    # 妥善处理上下文窗口限制
  end
  ```

  ```rust Rust
  let response = client.messages().create(params).await?; // your existing request

  if response.stop_reason == Some(StopReason::ModelContextWindowExceeded) {
      // 妥善处理上下文窗口限制
  }
  ```
</CodeGroup>

</Where>

## 其他变更

即使每个请求都成功，这些变更也可能影响您的应用程序：

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 sonnet-5-5 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Sonnet 5.5 or Claude Sonnet 5">

* **默认 effort：**&#x9ED8;认值从 `high` 降为 `medium`，因此省略 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 的请求会以低一级的级别运行。将 `output_config.effort` (java, php: `outputConfig.effort`; csharp, go: `OutputConfig.Effort`) 设置为 `high` 以保持您当前的级别。您也可以[测试几个级别](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-5-5)。

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

* **思考摘要：**&#x6BCF;个摘要[只在推理结束后才会到达](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream)。如果您的界面以流式方式显示摘要，请[以其他方式显示进度](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#showing-progress)，或将摘要替换为处于 beta 阶段的[思考标题](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/titles)。如果您使用 LiteLLM 或等待文本的客户端，请[提高超时时间](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#avoiding-timeouts)。

</Where>

* **模型切换：**&#x5F53;对话[切换模型](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking#switching-models)时，请继续发送其完整历史记录。API 会丢弃模型无法读取的任何思考块，且不会为其计费。

  * **切换到 Claude Opus 5.6：**&#x63A8;理可从 Claude Opus 5.5、Claude Sonnet 5.6、Claude Haiku 5.5 以及这些类别中的更早模型沿用。在 Claude Fable 和 Claude Mythos 模型中，推理仅可从 Claude Fable 5.2 和 Claude Mythos 5.2 沿用。
  * **从 Claude Opus 5.6 切换：**&#x5176;推理不会沿用到任何其他模型，即使在回滚或拒绝回退时也是如此。如果您切换回来，模型会再次读取它自己的块。

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

* **账户：**&#x43;laude Opus 5.6 的思考块[只在生成它们的账户](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking#account-bound-thinking)或与其关联的账户中有效，在其他地方 API 会丢弃它们。如果您使用多个账户（在 Claude API 上即多个组织），请通过每个已存储对话的原始账户重放该对话。若要在您自己的组织之间迁移对话，请咨询您的客户团队以关联这些组织。

</Where>

* **压缩（beta）：**&#x43;laude Opus 5.6 会编写较长的[压缩](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction)摘要，因此较低的 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) 可能导致摘要被截断或缺失。在可能进行压缩的请求上，请将限制设置为至少 16,000。在 `xhigh` 或 `max` effort 下，请将其设置为至少 64,000。

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

* **上下文编辑（beta）：**&#x43;laude 5.5 及更早的模型会在[上下文编辑](https://platform.claude.com/docs/zh-CN/build-with-claude/context-editing)清除工具结果之前收到警告，而 Claude Opus 5.6 不会。请检查您的智能体是否及时保存了它所需的结果，例如使用[记忆工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/memory-tool)。如果没有，请在 [`exclude_tools` 选项](https://platform.claude.com/docs/zh-CN/build-with-claude/context-editing#configuration-options-for-tool-result-clearing)中列出返回这些结果的工具。

</Where>

* **系统消息：**&#x5728;紧跟工具结果之后的系统消息中，模型可能会忽略诸如决策或交接说明之类的文本。请[以一行介绍该文本的内容开头](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages#placement-after-tool-results)。
* **不含文本的响应：**&#x5982;果模型通过工具（例如向用户发送消息的工具）作答，模型对工具结果的响应可能不含 `text` 块。请在读取该块之前检查它是否存在。
* **速率限制：**&#x5728; Claude API 上，Claude Opus 5.6 与 Claude Opus 5.5 共享其[速率限制](https://platform.claude.com/docs/zh-CN/api/rate-limits#rate-limits)，包括任何自定义限制。它有自己的[爬坡限制](https://platform.claude.com/docs/zh-CN/api/rate-limits#ramp-limits)，因此请逐步迁移大流量。

<Where from-model="opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

### 来自更早版本的变更

<Where from-model="sonnet-5" label="Claude Sonnet 5">

[最小可缓存提示](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching#cache-limitations)从 1,024 个令牌降至 512 个，因此较短的提示无需更改代码即可被缓存。

</Where>

<Where from-model="opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

Claude Opus 5.6 还包含在您的模型之后发布的模型所带来的以下变更：

</Where>

<Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* **分词器：**&#x76F8;同的文本最多可能多占用约 35% 的令牌。请为 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`)、压缩触发条件和成本估算增加余量。请对照[令牌计数](https://platform.claude.com/docs/zh-CN/build-with-claude/token-counting)检查任何客户端估算。

* **图像：**[高分辨率图像支持](https://platform.claude.com/docs/zh-CN/build-with-claude/vision#high-resolution-image-support-on-claude-opus-4-7)是自动的。长边限制从 1,568 像素提高到 2,576 像素，视觉令牌限制从 1,568 提高到 4,784。

  * **成本：**&#x5168;分辨率图像可能使用约三倍的令牌。如果您不需要额外的细节，请对其进行降采样。
  * **坐标：**&#x5982;果您的代码[重新缩放点或边界框坐标](https://platform.claude.com/docs/zh-CN/build-with-claude/vision-coordinates#rescale-coordinates-when-you-cannot-pre-resize)，请使用更高的限制。较低的限制可能会产生错误的坐标。

* **进度更新：**&#x43;laude Opus 5.6 会在长时间的智能体任务中自行编写更新。如果您按计划强制发送状态消息（例如每三次工具调用之后），请改为[通过提示请求进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#user-facing-progress-updates)。

</Where>

<Where from-model="opus-4-5 opus-4-1" label="Claude Opus 4.5 or Claude Opus 4.1">

* **工具输入：**&#x6A21;型转义 Unicode 字符或正斜杠的方式可能不同，因此请使用标准 JSON 解析器读取工具调用的 `input` (csharp, go: `Input`)。<Where from-model="opus-4-1" label="Claude Opus 4.1">字符串参数还会保留其开头和结尾的换行符，因此请检查任何精确匹配字符串的工具。</Where>
* **上下文窗口：**[上下文窗口](https://platform.claude.com/docs/zh-CN/build-with-claude/context-windows)从 200k 增加到 1M 令牌，无需 beta 标头。

</Where>

<Where from-model="opus-4-1" label="Claude Opus 4.1">

* **之前的思考：**&#x6765;自之前轮次的思考块[会保留在上下文中](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/context-and-caching#blocks-kept-by-model)，并计为输入令牌。Claude Opus 4.1 会将它们剥离。

</Where>

<Where from-model="opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* **Priority Tier：**&#x43;laude Opus 5.6 不支持 [Priority Tier](https://platform.claude.com/docs/zh-CN/api/service-tiers#supported-models)。如果您的组织有承诺用量，请单独规划容量。
* **提示缓存：**[最小可缓存提示](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching#cache-limitations)降至 512 个令牌，因此较短的提示无需更改代码即可被缓存。

</Where>

<Where from-model="opus-4-7 opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* **浏览器使用：**&#x43;laude Opus 5.6 支持用于网页内任务的[浏览器使用工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/browser-use-tool)。

</Where>

</Where>

### 拒绝和回退

Claude Opus 5.6 的安全分类器可能会拒绝请求。此时响应带有 `stop_reason: "refusal"`，并且 `stop_details.category` (java, php: `stopDetails.category`; csharp, go: `StopDetails.Category`) 会给出[拒绝类别](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories)。<Where from-model="opus-5-5" label="Claude Opus 5.5">已能读取拒绝响应的代码无需更改。</Where> <Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">这些类别与 Claude Sonnet 5.5 的不同，因此如果您的代码根据类别进行分支，请添加 `cryptanalysis` 并审查其余类别。</Where> <Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">以下示例会[检查拒绝](https://platform.claude.com/docs/zh-CN/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals)：</Where>

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    此工作流需要的逻辑超出了单个 shell 命令所能实现的范围。请使用 Anthropic SDK 运行它。
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    此工作流需要的逻辑超出了单个 shell 命令所能实现的范围。请使用 Anthropic SDK 运行它。
  </CodeGroupItem>

  ```python Python
  response = client.messages.create(...)

  if response.stop_reason == "refusal":
      # 妥善处理拒绝情况
      pass
  ```

  ```typescript TypeScript
  const response = await client.messages.create(/* ... */);

  if (response.stop_reason === "refusal") {
    // 妥善处理拒绝情况
  }
  ```

  ```csharp C#
  var response = await client.Messages.Create(...);

  if (response.StopReason?.Value() == StopReason.Refusal)
  {
      // 妥善处理拒绝响应
  }
  ```

  ```go Go
  response, _ := client.Messages.New(ctx, params) // your existing request

  if response.StopReason == anthropic.StopReasonRefusal {
  	// 妥善处理拒绝情况
  }
  ```

  ```java Java
  Message response = client.messages().create(...);

  StopReason reason = response.stopReason().orElse(StopReason.END_TURN);
  if (reason.equals(StopReason.REFUSAL)) {
      // 妥善处理拒绝响应
  }
  ```

  ```php PHP
  $response = $client->messages->create(...);

  if ($response->stopReason === 'refusal') {
      // 妥善处理拒绝响应
  }
  ```

  ```ruby Ruby
  response = client.messages.create(...)

  if response.stop_reason == :refusal
    # 妥善处理拒绝情况
  end
  ```

  ```rust Rust
  let response = client.messages().create(params).await?; // your existing request

  if response.stop_reason == Some(StopReason::Refusal) {
      // 妥善处理拒绝响应
  }
  ```
</CodeGroup>

</Where>

您可以在另一个模型上重试被拒绝的请求。Claude Opus 5.6 允许的回退模型是 `claude-opus-5-5`、`claude-opus-5` 和 `claude-opus-4-8`。请选择以下[回退方法](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback#picking-a-fallback-approach)之一：

* **[服务端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback)（beta）：**&#x5728;[受支持的平台](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback#feature-availability)上，发送 `server-side-fallback-2026-07-01` beta 标头。将 `fallbacks` (csharp, go: `Fallbacks`) 设置为[允许的模型列表](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback#name-your-own-fallback-models)，或设置为 `"default"`。

  * 使用 `"default"` 时，[由拒绝的类别决定模型](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/requests#default-routing)。如果该类别没有默认模型，拒绝将保持不变。
  * 即使您指定了回退模型，`general_harms` 或 `reasoning_extraction` 拒绝也会保持不变。对于 `reasoning_extraction`，请改为[修改提示](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction)。

* **客户端回退：**&#x4F7F;用 [SDK 中间件](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback)或[您自己的重试逻辑](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model)。[回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit)（beta）适用于允许的模型。

<Where from-model="opus-5-5" label="Claude Opus 5.5">在 LLM 开发以及[密码学和数学研究](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#math-research-refusals)中，与 Claude Opus 5.5 相比，Claude Opus 5.6 可能会拒绝更多请求。它还可能拒绝一些 Claude Opus 5.5 会回答的生物学请求。</Where> <Where from-model="opus-5" label="Claude Opus 5">Claude Opus 5.6 的分类器涵盖的类别比 Claude Opus 5 更多。</Where> <Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">与 Claude Sonnet 5.5 相比，Claude Opus 5.6 可能会拒绝更多的生物学请求。</Where>如果您在以下领域工作，请为[安全防护拒绝](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#safeguard-refusals)做好规划：

* **生物学研究：**&#x62D2;绝的类别为 `bio`。如果它们影响了您组织在 Claude API 上的生命科学工作，请申请 [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program)。
* **LLM 开发：**&#x62D2;绝的类别为 `frontier_llm`。有关背景信息，请参阅 Anthropic [关于 AI 研究安全防护的文章](https://www.anthropic.com/news/expanding-safeguards-ai-research)。
* **密码学和数学研究：**&#x62D2;绝的类别为 `cryptanalysis`。
* **网络安全：**&#x5982;果合法的安全工作收到 `cyber` 拒绝，请申请 [Cyber Verification Program](https://support.claude.com/en/articles/14604842-real-time-cyber-safeguards-on-claude-opus-and-sonnet)。该计划不会解除密码学方面的拒绝。

## 推荐的更改

若要针对 Claude Opus 5.6 调整您的应用程序，请进行以下更改：

* **测试几个 effort 级别：**&#x540C;一级别在不同模型上并不代表相同的思考量。从 `medium` 开始，并在您自己的任务上[比较质量、成本和延迟](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#calibrate-effort)。
* **重新审视 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`)：**&#x601D;考会计入该限制，因此较低的限制可能会截断较长的轮次。对于智能体编码，从 128,000 开始；对于在 `xhigh` 或 `max` effort 下的其他工作，从 64,000 开始。在这些限制下，请[以流式方式传输响应](https://platform.claude.com/docs/zh-CN/api/errors#long-requests)。
* **检查您的工具循环：**&#x4E0E; Claude Opus 5.5 相比，Claude Opus 5.6 更频繁地[同时调用服务器工具和客户端工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/server-tools#mixing-server-tools-and-client-tools-in-one-turn)。对这类响应只能回复 `tool_result` 块，否则请求会返回 400 错误。
* **审查您的提示：**&#x4E0E; Claude Opus 5.5 相比，该模型的写作更简洁，在研究任务中可能会阅读更多内容。它还可能在陈述计划之前就开始调用工具。它的[时间估算](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#time-estimates)通常假设由它自己完成工作。如果工作将由人来完成，请在提示中说明。若要引导这些行为，请遵循[为 Claude Opus 5.6 编写提示](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)。<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">另外，请对照[为 Claude Opus 5.5 编写提示](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) 检查为您当前模型调整的任何指令。</Where>

<Where from-model="opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* **试用任务预算：**[任务预算](https://platform.claude.com/docs/zh-CN/build-with-claude/task-budgets)（beta）告诉模型它在一个完整的智能体循环中有多少令牌可用。它需要 `task-budgets-2026-03-13` beta 标头。

</Where>

<Where from-model="opus-4-7 opus-4-6" label="Claude Opus 4.7 or Claude Opus 4.6">

* **移除 beta 标头：**&#x43;laude Opus 5.6 无需 beta 标头即可提供完整的 1M 令牌[上下文窗口](https://platform.claude.com/docs/zh-CN/build-with-claude/context-windows)，因此请移除您为此发送的任何标头。

</Where>

<Where from-model="opus-4-5 opus-4-1" label="Claude Opus 4.5 or Claude Opus 4.1">

* **移除 beta 标头：**&#x43;laude Opus 5.6 需要的标头更少，因此请更新您的请求：

  * 移除 `interleaved-thinking-2025-05-14`。<Where from-model="opus-4-5" label="Claude Opus 4.5">同时移除 `effort-2025-11-24`。</Where> <Where from-model="opus-4-1" label="Claude Opus 4.1">同时移除 `token-efficient-tools-2025-02-19` 和 `output-128k-2025-02-19`。</Where>
  * 将 `fine-grained-tool-streaming-2025-05-14` 替换为在每个需要细粒度流式传输的用户定义工具上设置 `eager_input_streaming: true`。
  * 一旦请求不再使用任何 beta 功能，请使用 SDK 的标准 Messages 方法发送它。

</Where>

## 迁移检查清单

步骤因起始模型而异，因此请在 **迁移来源** 下选择您的模型。

如果某项会更改 `system` (ruby: `system_`; csharp, go: `System`) 或 `tools` (csharp, go: `Tools`)，请在新对话中应用它。若要在正在进行的对话中应用，您可能需要[丢弃未通过检查的块](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#drop-failing-blocks)。

<Where from-model="opus-5-5" label="Claude Opus 5.5">

若要迁移到 Claude Opus 5.6，请进行以下更改：

</Where>

<Where from-model="opus-5" label="Claude Opus 5">

若要迁移到 Claude Opus 5.6，请进行以下更改：

</Where>

<Where from-model="opus-4-8" label="Claude Opus 4.8">

若要迁移到 Claude Opus 5.6，请进行以下更改：

</Where>

<Where from-model="opus-4-7" label="Claude Opus 4.7">

若要迁移到 Claude Opus 5.6，请进行以下更改：

</Where>

<Where from-model="opus-4-6" label="Claude Opus 4.6">

若要迁移到 Claude Opus 5.6，请进行以下更改：

</Where>

<Where from-model="opus-4-5" label="Claude Opus 4.5">

若要迁移到 Claude Opus 5.6，请进行以下更改：

</Where>

<Where from-model="opus-4-1" label="Claude Opus 4.1">

若要迁移到 Claude Opus 5.6，请进行以下更改：

</Where>

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

若要迁移到 Claude Opus 5.6，请进行以下更改：

</Where>

<Where from-model="sonnet-5" label="Claude Sonnet 5">

若要迁移到 Claude Opus 5.6，请进行以下更改：

</Where>

<Where from-model="sonnet-5-6" label="Claude Sonnet 5.6">

若要迁移到 Claude Opus 5.6，请进行以下更改：

</Where>

* 检查您的平台是否提供 Claude Opus 5.6。然后，[更新模型 ID](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#use-the-claude-opus-5-6-model-id) 以及任何需要识别它的 SDK、框架或网关。
* 在 Amazon Bedrock 上[检查您的端点和区域前缀](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#use-the-claude-opus-5-6-model-id)。
* 如果您使用 Microsoft Foundry，请[创建托管在 Anthropic 上的部署](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#use-the-claude-opus-5-6-model-id)。

<Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* 如果您通过 Claude Models on Google Cloud (Google managed) 调用该模型，请[使用全局或多区域端点](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#use-the-claude-opus-5-6-model-id)。

</Where>

<Where from-model="opus-4-8 opus-4-7 opus-4-6 sonnet-5" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Sonnet 5">

* 在顾问工具中[使用受支持的顾问](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#request-requirements)，并预期收到加密的建议。

</Where>

<Where from-model="sonnet-5-5 sonnet-5-6" label="Claude Sonnet 5.5 or Claude Sonnet 5.6">

* [替换您指定为顾问或回退模型的任何 Sonnet 模型](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#request-requirements)。

</Where>

* 如果您使用 ZDR 或云平台，请[满足数据保留要求](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#data-retention)。

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

* [移除 `disabled` 思考类型](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#thinking-cant-be-disabled)。

</Where>

<Where from-model="sonnet-5-5" label="Claude Sonnet 5.5">

* [移除 `between_tools` 思考类型](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#remove-between-tools)。

</Where>

<Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* [用 effort 级别替换思考预算](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#choosing-an-effort-level)。

</Where>

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

* 在每个响应中[处理思考块](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#thinking-in-every-response)，并为其令牌预留预算。
* 如果您显示思考或工具调用之间的文本，请使用 `display` (ruby: `display_`; csharp, go: `Display`) [请求摘要](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#text-between-tool-calls)。

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

* [保持之前的轮次不变](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#keep-earlier-turns-unchanged)，并回传每个思考块。
* 如果您使用 MCP 连接器，请[固定 MCP 工具列表](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#keep-earlier-turns-unchanged)（beta）。

</Where>

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

* [用 `auto` 替换强制工具使用](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#forced-tool-use)。

</Where>

<Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* [移除采样参数](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#opus-46-breaking-changes)。

</Where>

<Where from-model="opus-4-5 opus-4-1" label="Claude Opus 4.5 or Claude Opus 4.1">

* [移除预填充的助手轮次](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#breaking-changes-from-claude-opus-45)。

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

* 如果您使用结构化输出或严格工具，请[处理不符合您 schema 的输出](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#schema-checks)。
* 从输出 schema 和严格工具中[移除非标准 schema 关键字](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#schema-keywords)，例如 `nullable`。

</Where>

<Where from-model="opus-4-5 opus-4-1" label="Claude Opus 4.5 or Claude Opus 4.1">

* [将 `output_format` 替换](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#output-format)为 `output_config.format` (ruby: `output_config.format_`; java, php: `outputConfig.format`; csharp, go: `OutputConfig.Format`)。

</Where>

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

* [将计算机使用迁移到工具集](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#computer-use-toolset)，并更新您的智能体循环。

</Where>

<Where from-model="opus-5-5 sonnet-5-5" label="Claude Opus 5.5 or Claude Sonnet 5.5">

* 在 Amazon Bedrock 上[用工具集替换 `computer_20251124` 工具](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#computer-use-on-amazon-bedrock)。

</Where>

<Where from-model="opus-4-1" label="Claude Opus 4.1">

* 如果您使用更早的版本，请[更新文本编辑器工具](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#additional-breaking-changes)。

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

* [重命名 API 拒绝的任何 MCP 服务器](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#mcp-server-names)。

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-6" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.6">

* [检查要求使用快速模式的请求](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#fast-mode)。

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Sonnet 5.5 or Claude Sonnet 5">

* [将每个批处理请求限制](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#batch-output)为 128,000 个输出令牌。

</Where>

<Where from-model="opus-4-1" label="Claude Opus 4.1">

* [处理 `model_context_window_exceeded` 停止原因](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#context-window-stop-reason)。

</Where>

<Where from-model="opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 sonnet-5-5 sonnet-5" label="Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Sonnet 5.5 or Claude Sonnet 5">

* 显式[设置 effort 级别](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#recommended-changes)。

</Where>

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

* 如果您以流式方式传输摘要、使用 LiteLLM 或有等待文本的客户端，请[显示进度并避免超时](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#thinking-summaries)。

</Where>

* 当对话切换模型时，[继续发送完整历史记录](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#switching-models)。

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5">

* 如果您使用多个账户，请[将每个对话保留在其原始账户](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#replay-thinking-blocks-through-the-producing-account)或关联账户中。

</Where>

* 如果您使用压缩，请[为较长的摘要留出空间](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#compaction-max-tokens)。

<Where from-model="opus-5-5 opus-5 opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1 sonnet-5-5 sonnet-5" label="Claude Opus 5.5 or Claude Opus 5 or Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1 or Claude Sonnet 5.5 or Claude Sonnet 5">

* 如果您的智能体使用上下文编辑，请[检查它是否保存了工具结果](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#context-editing-warning)。

</Where>

* 如果您在工具结果之后的系统消息中发送决策或交接说明，请[添加一行介绍性文字](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#system-messages-after-tool-results)。
* 如果模型通过工具作答，请[处理不含文本的响应](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#responses-with-no-text)。
* 在 Claude API 上[逐步迁移大流量](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#rate-limits)。

<Where from-model="opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* 在您的限制和估算中[考虑更高的令牌数](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#token-counting)。
* 如果您发送图像，请[重新检查成本和坐标](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#image-limits)。
* [用进度更新替换强制状态消息](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#behavior-changes)。

</Where>

<Where from-model="opus-4-5 opus-4-1" label="Claude Opus 4.5 or Claude Opus 4.1">

* [检查您读取工具输入的方式](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#tool-parameter-quoting)。

</Where>

<Where from-model="opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* 如果您有承诺用量，请[在没有 Priority Tier 的情况下规划容量](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#other-differences)。

</Where>

* [为拒绝做好规划](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#fallback-models)，并设置回退。
* [测试几个 effort 级别](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-5-5)。
* [重新审视您的输出令牌限制](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-5-5)。
* 如果您同时使用服务器工具和客户端工具，请[检查您的工具循环](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-5-5)。
* [审查您的提示](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-5-5)。

<Where from-model="opus-4-8 opus-4-7 opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.8 or Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* 为智能体工作[试用任务预算](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-4-8)（beta）。

</Where>

<Where from-model="opus-4-7 opus-4-6 opus-4-5 opus-4-1" label="Claude Opus 4.7 or Claude Opus 4.6 or Claude Opus 4.5 or Claude Opus 4.1">

* [移除模型不需要的 beta 标头](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-5-5)。

</Where>

* 在切换生产流量之前，先在开发环境中进行测试。

## 关于 Claude Opus 5.6 的更多信息

<CardGroup cols={3}>
  <Card title="Claude Opus 5.6" icon="book" href="https://platform.claude.com/docs/zh-CN/models/opus-5-6/overview">
    模型 ID、限制和价格。
  </Card>

  <Card title="Claude Opus 5.6 的新功能" icon="sparkle" href="https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6">
    相对于 Claude Opus 5.5 的变化。
  </Card>

  <Card title="为 Claude Opus 5.6 编写提示" icon="lightbulb" href="https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6">
    您的提示中需要更改的内容。
  </Card>
</CardGroup>
