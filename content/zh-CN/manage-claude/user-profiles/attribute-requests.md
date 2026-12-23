---
title: 创建用户配置文件并归属请求
url: https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests
description: 为每个终端客户创建用户配置文件，并在为其发出的每个请求中发送该用户配置文件的 ID。这样，安全限制或封禁就可以仅作用于该用户配置文件。
---

用户配置文件让 Anthropic 能够将每个终端客户的 API 流量与您自己的使用量以及您其他终端客户的流量区分开来。这样，安全执行措施（例如限制或封禁）就可以仅作用于某一个用户配置文件，而不是您的整个组织。您无需向 Anthropic 提供有关终端客户的身份识别信息，即可创建或使用用户配置文件。如果您不确定是否需要用户配置文件，请参阅[用户配置文件的工作原理](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/how-user-profiles-work)。

在为终端客户提供服务的代码中，您需使用 `POST /v1/user_profiles` 为每个终端客户创建用户配置文件。您保存返回的不透明 `uprof_` ID，并在您为其发出的每个请求中发送该 ID。然后，您再检查他们的请求是否携带了该 ID。

如果您通过云平台使用 Claude，则由该平台决定哪个组织持有您的用户配置文件以及您如何发送用户配置文件 ID。在创建第一个用户配置文件之前，请阅读[在云平台上使用用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms)。

您无需自己编写代码，而是可以使用 Claude Code 附带的 [Claude API 技能](https://platform.claude.com/docs/zh-CN/agents-and-tools/agent-skills/claude-api-skill) 的 `user-profiles` 子命令。它会在您批准其计划后编辑您的代码，并在发送 API 请求以测试更改之前征求您的同意。请让一位工程师审查新代码。在您开启该子命令在其最终报告中指明的设置之前，这些代码不会发送 ID。

当您准备好[开始之前](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#before-you-begin)中列出的内容后，请运行 `claude update`。然后，在构建您请求的代码仓库中，于 Claude Code 内运行该子命令：

让 Claude Code 将用户配置文件添加到您的代码中

```text
/claude-api user-profiles
```

## 开始之前

您需要准备以下内容：

* **一个用于终端客户流量的组织：** 您需要在为终端客户提供服务的组织中创建用户配置文件。要了解您自己的使用量是否需要单独的组织，请咨询您的客户团队；如果您没有客户团队，请咨询 [Anthropic 支持团队](https://support.claude.com/en/articles/9015913-how-to-get-support)。
* **用于创建和管理用户配置文件的凭据：** 请使用该组织具有 `workspace:developer` 范围的"Workload Identity Federation"（[工作负载身份联合](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation)）令牌或 OAuth 令牌。凭据还需要具有[开发者或更高级别的角色](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#which-role-a-credential-needs)。您不需要 Admin API 密钥。
* **用于发送用户配置文件 ID 的凭据：** 该组织中任何可以调用 Messages API 的凭据都可以使用。

## 确定为谁创建用户配置文件

每个终端客户对应一个用户配置文件，因此一家公司只对应一个用户配置文件，而不是为公司中的每个人分别创建。在您为该公司中任何人发出的每个请求中，都发送该用户配置文件的 ID。如果还要让 Anthropic 区分来自同一公司中不同人员的请求，请参阅[识别公司内的某一个人](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#identify-individual-users-within-a-company)。

您设置的 `access_type` 取决于终端客户是使用您的产品，还是从您这里购买 API 访问权限（例如通过您的网关）：

| 终端客户 | `access_type` |
| ----- | ----- |
| 使用您的产品 | `application`（默认值，省略 `access_type` 时即为此值） |
| 是从您这里购买 API 访问权限的公司 | `passthrough`（非默认值，因此您必须发送它） |

您自己的使用量不需要用户配置文件。

请勿为工作区创建用户配置文件。用户配置文件属于您的整个组织，因此其 ID 可用于通过该组织中任何工作区发出的请求。例外情况是[附加了其他用户配置文件的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#if-a-workspace-has-a-profile-attached)。您无法替换或移除该附加关系。

## 为每个终端客户创建用户配置文件

请为每个终端客户创建一个用户配置文件，并在您发送带有该用户配置文件 ID 的第一个请求之前完成创建。终端客户入驻流程是常见的创建时机。由于 `POST /v1/user_profiles` 不是幂等的，每次调用都会创建一个新的用户配置文件，即使 `reference_id`（您为该终端客户使用的 ID）与现有用户配置文件相同也是如此。请存储返回的 ID 并重复使用它。

如果您已有尚未创建用户配置文件的终端客户，请参阅[注册现有客户群](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#register-existing-end-customers)。

### 用户配置文件可以包含的详细信息

所有字段都是可选的，但对于从您这里购买 API 访问权限的终端客户，需要将 `access_type` 设置为 `passthrough`。除 `access_type` 外，您还可以发送 `name`、`metadata`，以及 `external_user_details` 中的以下字段：`entity_type`、`country`、`reference_id`、`onboarded_at`、`account_status`、`name_hash` 和 `email_hash`。有关每个字段的类型、格式和长度限制，请参阅[创建用户配置文件](https://platform.claude.com/docs/zh-CN/api/user_profiles/create)参考文档。

填写这些字段时请遵循以下规则：

* **名称：** 如果您发送 `name`，请使用终端客户的真实名称。对于公司，如果您知道该公司的法定名称，请填写该名称。
* **无法共享的名称：** 省略 `name`，改为发送 `external_user_details.name_hash`。
* **电子邮件地址：** 发送 `external_user_details.email_hash`，因为用户配置文件没有用于存放电子邮件地址本身的字段。
* **哈希值：** 请使用您选择的函数自行计算哈希值。这些哈希值可以让 Anthropic 看出您的哪些用户配置文件具有相同的名称或电子邮件地址。由于只有以相同方式计算的值才能匹配，因此对于每个用户配置文件，请使用相同的函数，并以相同的方式处理大小写和空白。
* **国家/地区：** `country` 是终端客户所在的国家/地区，而不是您所在的国家/地区。
* **您自己的 ID：** `reference_id` 接受您为该终端客户使用的稳定标识符，它不必是唯一的。
* **健康信息：** 请勿在用户配置文件中包含"protected health information"（受保护的健康信息），即 PHI，因为用户配置文件 API [不是符合 HIPAA 资格的服务](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#feature-eligibility)。

如需了解更多信息，请参阅[用户配置文件包含的内容以及 Anthropic 如何使用它](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/how-user-profiles-work#what-a-profile-contains-and-how-anthropic-uses-it)。

<Warning>
  如果您不知道某个值，请省略它，而不是发送占位值。您之后可以替换 `external_user_details` 中的值，但无法清除它。
</Warning>

### 发送创建请求

以下示例为一家从您这里购买 API 访问权限的公司创建用户配置文件，因此将 `access_type` 设置为 `passthrough`。对于 `application` 用户配置文件，请省略 `access_type`。

<CodeGroup>
  <CodeGroupItem>
    此示例以及本页面上的其他类似示例会从 `ANTHROPIC_AUTH_TOKEN` 发送访问令牌，例如[工作负载身份联合令牌](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#authenticate-from-your-workload)。请仅在运行这些示例的 shell 中设置该变量。SDK 和 CLI 也会读取该变量，并且它的优先级高于联合环境变量和联合配置文件。

    ```bash cURL
    curl https://api.anthropic.com/v1/user_profiles \
      -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
      -H "anthropic-version: 2026-10-21" \
      -H "content-type: application/json" \
      -d '{
        "access_type": "passthrough",
        "external_user_details": {
          "reference_id": "cust-8f2a1c",
          "country": "US"
        }
      }'
    ```
  </CodeGroupItem>

  ```bash CLI
  ant user-profiles create \
    --access-type passthrough \
    --external-user-details '{reference_id: cust-8f2a1c, country: US}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  profile = client.user_profiles.create(
      access_type="passthrough",
      external_user_details={"reference_id": "cust-8f2a1c", "country": "US"},
  )

  print(profile.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const profile = await client.userProfiles.create({
    access_type: "passthrough",
    external_user_details: { reference_id: "cust-8f2a1c", country: "US" }
  });

  console.log(profile.id);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var profile = await client.UserProfiles.Create(new()
  {
      AccessType = UserProfileAccessType.Passthrough,
      ExternalUserDetails = new()
      {
          ReferenceID = "cust-8f2a1c",
          Country = "US"
      }
  });

  Console.WriteLine(profile.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  profile, err := client.UserProfiles.New(context.Background(), anthropic.UserProfileNewParams{
  	AccessType: anthropic.UserProfileAccessTypePassthrough,
  	ExternalUserDetails: anthropic.UserProfileExternalUserDetailsParams{
  		ReferenceID: anthropic.String("cust-8f2a1c"),
  		Country:     anthropic.String("US"),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(profile.ID)
  ```

  ```java Java
  import com.anthropic.models.userprofiles.UserProfileAccessType;
  import com.anthropic.models.userprofiles.UserProfileCreateParams;
  import com.anthropic.models.userprofiles.UserProfileExternalUserDetailsParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = UserProfileCreateParams.builder()
          .accessType(UserProfileAccessType.PASSTHROUGH)
          .externalUserDetails(UserProfileExternalUserDetailsParams.builder()
              .referenceId("cust-8f2a1c")
              .country("US")
              .build())
          .build();
      var profile = client.userProfiles().create(params);

      IO.println(profile.id());
      // ...
  }
  ```

  ```php PHP
  $client = new Client();

  $profile = $client->userProfiles->create(
      accessType: 'passthrough',
      externalUserDetails: ['referenceID' => 'cust-8f2a1c', 'country' => 'US'],
  );

  echo $profile->id, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  profile = client.user_profiles.create(
    access_type: :passthrough,
    external_user_details: { reference_id: "cust-8f2a1c", country: "US" }
  )

  puts profile.id
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let details = UserProfileExternalUserDetailsParams::new()
      .reference_id("cust-8f2a1c")
      .country("US");
  let params = UserProfileCreateParams::new()
      .access_type(UserProfileAccessType::Passthrough)
      .external_user_details(details);
  let profile = client.user_profiles().create(params).await?;

  println!("{}", profile.id);
  ```
</CodeGroup>

响应即为新的用户配置文件，此处为节选：

```json
{
  "type": "user_profile",
  "id": "uprof_011CZkZCu8hGbp5mYRQgUmz9",
  "name": null,
  "access_type": "passthrough",
  "external_user_details": {
    "reference_id": "cust-8f2a1c",
    "onboarded_at": null,
    "account_status": null,
    "entity_type": null,
    "country": "US",
    "name_hash": null,
    "email_hash": null
  },
  "metadata": {},
  "programs": {
    "cyber": null
  },
  "enforcement_status": "unrestricted",
  "enforcement_actions": [],
  "created_at": "2026-03-15T10:00:00Z",
  "updated_at": "2026-03-15T10:00:00Z"
}
```

请将 `id` 存储在您的客户记录中，并让您的服务实例从那里读取它，而不是各自创建用户配置文件。

以下字段由 Anthropic 自行设置，因此请勿在您的请求中包含它们：

* `programs`：终端客户在 API 报告的每个 Anthropic 计划（例如 Cyber Verification Program）中的状态。归属不会使用此字段。有关其取值的含义，请参阅[用户配置文件的计划状态](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles-verification-portal#after-the-end-customer-links-the-profile)。
* `enforcement_status` 和 `enforcement_actions`：Anthropic 针对该用户配置文件施加且处于开启状态的限制或封禁。请参阅[检查 Anthropic 是否已限制或封禁某个用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/manage-profiles#check-whether-anthropic-has-restricted-or-banned-a-profile)。

### 注册现有客户群

一个组织可以拥有任意数量的用户配置文件，但用户配置文件的创建受"rate limit"（速率限制）约束。如果超出限制，API 会返回带有 `retry-after` 标头的 `429` 错误。在批量注册现有客户群之前，请联系您的 Anthropic 客户团队，他们可以为此提高限制。

## 归属每个请求

在您为终端客户发出的每个请求中，都请在 `anthropic-user-profile-id` 标头中发送用户配置文件的 `uprof_` ID，而不是您为该终端客户使用的 ID。当您设置 `user_profile_id` (java: `.userProfileId()`; php: `userProfileID`; csharp, go: `UserProfileID`; cli: `--user-profile-id`) 时，SDK 和 [`ant` CLI](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart) 会为您添加该标头。

请从您自己关于已登录终端客户的记录中获取 ID，切勿从其客户端发送的值中获取。否则，一个终端客户可能会以另一个终端客户的用户配置文件发送请求。请在一个共享位置设置该 ID，例如您的网关或 API 客户端封装。

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-user-profile-id: $PROFILE_ID" \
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
    --message '{role: user, content: "Hello, Claude"}' \
    --user-profile-id "$PROFILE_ID"
  ```

  ```python Python
  client = anthropic.Anthropic()

  message = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
      user_profile_id=profile_id,
  )

  print(message)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const message = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    user_profile_id: profileId
  });

  console.log(message);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello, Claude" }],
      UserProfileID = profileId
  };
  var message = await client.Messages.Create(parameters);

  Console.WriteLine(message);
  ```

  ```go Go
  client := anthropic.NewClient()

  message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, Claude")),
  	},
  	UserProfileID: anthropic.String(profileID),
  })
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(message)
  ```

  ```java Java
  import com.anthropic.models.messages.MessageCreateParams;
  import com.anthropic.models.messages.Model;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024L)
          .addUserMessage("Hello, Claude")
          .userProfileId(profileId)
          .build();
      var message = client.messages().create(params);

      IO.println(message);
  }
  ```

  ```php PHP
  $client = new Client();

  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
      model: Model::CLAUDE_OPUS_5_6,
      userProfileID: $profileId,
  );

  echo json_encode($message, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    user_profile_id: profile_id
  )

  puts message
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = MessageParam::user("Hello, Claude");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages([question])
      .user_profile_id(&profile_id)
      .build();
  let message = client.messages().create(params).await?;

  println!("{message:#?}");
  ```
</CodeGroup>

在[令牌计数](https://platform.claude.com/docs/zh-CN/build-with-claude/token-counting)、[Message Batches](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing) 和 [OpenAI SDK 兼容性](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/libraries/openai-sdk)请求中，以相同方式发送该标头。在 `/v1/chat/completions` 上，API 会忽略请求体中的 `user_profile_id`，因此在那里也请使用该标头。批处理的标头适用于其中的每个请求，因此每个批处理中只应放入一个终端客户的请求。

在 Amazon Bedrock 上，[ID 改为放在请求体中](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#amazon-bedrock)。对于其他云平台，请参阅[在云平台上使用用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms)。要从 Claude Agent SDK 或 Claude Code 发送该 ID，请参阅[如果您使用 Claude Agent SDK 或 Claude Code](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#if-you-use-the-agent-sdk-or-claude-code)。Claude Managed Agents 会话会[忽略用户配置文件 ID](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#if-you-use-claude-managed-agents)。

API 对 ID 的处理方式如下：

* **没有 ID：** 该请求不会归属到任何终端客户。
* **格式错误或无法识别的 ID：** Claude API 会以 `400` 拒绝该请求。请参阅[如果请求返回 `400`](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#if-a-request-returns-a-400)。
* **在对话中途切换到 `passthrough` ID 或从其切换出去：** 对话可能会丢失其较早的思考块。请参阅[如果 ID 在对话期间发生变化](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#if-the-id-changes-during-a-conversation)。

要将某个用户配置文件的请求计费到该客户自己的 Claude 组织，请参阅 [Linked billing](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/linked-billing)。

### 识别公司内的某一个人

公司的用户配置文件代表的是该公司，而不是发出请求的个人。如果请求来自您能够识别的某一个人，还请在 Messages 请求中将 [`metadata.user_id`](https://platform.claude.com/docs/zh-CN/api/messages/create) 设置为该人的标识符。此字段位于请求自身的 `metadata` 对象中，而不是用户配置文件的 `metadata` 字段中。该标识符是可选的。

## 检查您的终端客户请求是否携带用户配置文件 ID

成功的响应并不能证明用户配置文件 ID 已到达 API，因为响应不会重复该 ID。您遗漏的代码路径可能会漏掉该 ID，代理或网关也可能会丢弃该标头。

在 Claude API 和 Claude Models on Google Cloud (Anthropic managed) 上，您可以通过用量报告衡量 Anthropic 实际收到的内容。调用[用量端点](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api#usage-endpoint)，设置 `group_by[]=user_profile_id` 和 `limit=1000`，不设置 `time_bucket_width`，并使用一个较短的近期时间范围，例如一天。[用量和成本分析 API](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api) 处于 beta 阶段，因此请查看其页面，了解需要发送的 beta 标头和凭据。

该报告为每个有用量的用户配置文件提供一行。另外还有一行的 `user_profile_id` 为 `null`，涵盖未指定任何用户配置文件的用量。请逐页获取整个报告，然后将该行的 `requests` 与所有行的总数进行比较。在信任结果之前，请参阅[如果您使用用量报告进行衡量](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#if-you-measure-with-the-usage-report)。

您还可以通过以下不需要用量报告的方式进行检查：

* **在您自己的日志中计数：** 为每个请求记录 ID，然后统计未携带 ID 发出的终端客户请求数量。不过，您的日志显示的是您发送的内容，而不是实际到达的内容。
* **测试每个代码路径：** 发送一个带有格式错误 ID（例如 `not-a-profile`）的请求，再发送一个带有真实 ID 的相同请求。如果第一个返回 `400` 而第二个成功，则说明 API 在该路径上读取了 ID。如果第一个成功，则说明没有读取。
* **抽查单个请求：** 在 Claude API 上，在 Claude Console 的 [**Logs（日志）**](https://platform.claude.com/messages/logs)页面中打开一个请求。如果该请求携带了用户配置文件 ID，则会将该 ID 显示为 **User profile（用户配置文件）**。该页面列出最近 30 天的 Messages API 请求，但不包括批处理、Claude Code、Claude Agent SDK 或 Claude Managed Agents 请求。
* **寻求确认：** 向您的客户团队询问您的终端客户请求中有多大比例携带了用户配置文件 ID。

如果您希望提供零数据保留，请继续阅读[向您的终端客户提供零数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention)。

## 规则和特殊情况

### 凭据需要哪种角色

这些规则适用于创建或管理用户配置文件的凭据。如果凭据属于某个人，则此人需要在组织中具有开发者、管理员、所有者或主要所有者角色。如果凭据属于服务账户，则在组织或工作区中具有开发者或管理员角色即可。

### 如果工作区附加了用户配置文件

一旦工作区附加了用户配置文件，通过该工作区发出的每个推理请求都必须携带该用户配置文件的 ID。API 会拒绝携带其他 ID 或不带 ID 的请求。

要[删除该用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/manage-profiles#delete-a-profile)，您必须先归档该工作区，而归档操作无法撤销。请参阅[如果用户配置文件附加到工作区](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/manage-profiles#if-the-user-profile-is-attached-to-a-workspace)。

您可以通过在[创建工作区](https://platform.claude.com/docs/zh-CN/api/organization/workspaces/create)或[更新工作区](https://platform.claude.com/docs/zh-CN/api/organization/workspaces/update)中设置 `user_profile_id` 来附加用户配置文件。

### 如果 ID 在对话期间发生变化

请在一个对话的每个请求中发送相同的 `passthrough` 用户配置文件 ID。在该 ID 与任何其他 ID（或不带 ID）之间切换会产生以下影响：

* **思考块：** API 可能会丢弃较早的思考块，就像它处理[来自其他账户的思考块](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking#account-bound-thinking)一样。Claude 随后会在没有这些推理的情况下作答。
* **令牌计数：** 计数可能会遗漏这些思考块，因此在计数令牌时也请发送该 ID。
* **消息线程：** 如果您使用[消息线程](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads)，继续该线程的请求会返回 `404` 错误。SDK 线程辅助工具随后会[在新线程中重放该对话](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#recover)。

当您首次开始发送某个终端客户的 `passthrough` ID 时，其正在进行的对话中预计会出现这些影响。无论如何都请发送该 ID。

### 如果请求返回 `400`

Claude API 和 Claude Platform on AWS 会对每个请求检查该 ID。Claude Models on Google Cloud (Anthropic managed) 和[托管在 Anthropic 上](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#hosting-options)的 Microsoft Foundry 部署也是如此。如果检查失败，它们会返回类型为 `invalid_request_error` 的 `400` 错误。检查可能失败的情况包括：

* ID 格式错误。
* 在 Microsoft Foundry 之外，请求和用户配置文件来自不同的组织。这两个组织可能都属于您，例如一个在 Claude API 上，一个在 Claude Platform on AWS 上。您的 Anthropic 客户团队可以让其中一个组织与另一个组织共享其用户配置文件。
* 在托管在 Anthropic 上的 Microsoft Foundry 部署中，[持有您 Foundry 资源的组织未关联](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#microsoft-foundry)到创建该用户配置文件的组织。

对于 Claude Models on Google Cloud (Google managed) 和 Amazon Bedrock，请参阅[各平台如何检查 ID](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#how-each-platform-checks-the-id)。

### 如果您发送批处理

除非工作区[附加了用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#if-a-workspace-has-a-profile-attached)，否则创建消息批处理时只检查 ID 的格式。如果格式正确的 ID 无法通过[其余检查](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#if-a-request-returns-a-400)，批处理仍会被创建。其中的每个请求随后都会失败，返回包含 `invalid_request_error` 的 `errored` 结果。

### 如果创建调用超时

由于 SDK 可能会重试超时的请求，一次创建调用可能会为您留下两个用户配置文件。请仅存储和发送响应返回的 ID。另一个用户配置文件是无害的，您可以将其删除。

### 如果您使用用量报告进行衡量

请记住该报告的以下局限：

* **只有 `null` 行：** 该报告可能会遗漏您的用户配置文件，因此请[使用其他检查方式](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#check-your-traffic)。
* **`null` 行中的其他用量：** 该行还会统计不属于请求的用量，例如代码执行容器时间。要将其区分出来，请同时按 `product` 分组，并忽略 `product` 为 `null` 的行。
* **时间范围：** 较长的时间范围可能会导致请求超时，并且还会统计您开始发送用户配置文件 ID 之前的流量。
* **延迟：** 数据通常在 4 小时内出现，最长可能需要 24 小时。请参阅[数据新鲜度](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api#data-freshness)。

### 如果您使用 Claude Managed Agents

[Claude Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) 会话会忽略用户配置文件 ID 标头，因此其用量不会归属到终端客户。如果您使用它们为终端客户提供服务，请联系您的客户团队。

### 如果您使用 Claude Agent SDK 或 Claude Code

在 Claude Agent SDK 或 Claude Code 发出的请求中将 `anthropic-user-profile-id` 添加为[自定义标头](https://code.claude.com/docs/en/env-vars)。自定义标头作用于整个进程，因此请为每个终端客户运行单独的进程。请使用来自创建该用户配置文件的组织的凭据，而不是 claude.ai 登录。在 Amazon Bedrock 上，请改为联系您的客户团队。
