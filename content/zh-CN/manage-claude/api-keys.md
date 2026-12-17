---
title: 开发者 API 密钥
url: https://platform.claude.com/docs/zh-CN/manage-claude/api-keys
description: 比较开发者 API 密钥的类型，使用密钥、选择工作区并管理过期时间。
---

开发者 API 密钥是您在 Claude Console 中创建并随每个请求发送的密钥。密钥适用于要求提供密钥的工具，以及没有可用[身份提供商](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#workload-identity-federation)的服务器。

**这是您需要的密钥吗？** “Developer API key”（开发者 API 密钥）用于调用 Claude，而 [Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys)用于管理组织。如需比较两者，请参阅[两种 API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#api-keys)。

**您可能不需要密钥。** 要选择不使用密钥的方法，请参阅身份验证页面上的[选择您的方式](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#choose-your-path)。

## 密钥类型

当您创建密钥时，**已关联账户**设置决定其类型。选择您自己以创建个人密钥，或选择某个服务账户以创建服务账户密钥。**未链接**会创建旧版工作区密钥。

如果某个只有您自己运行的工具要求提供密钥，请使用个人密钥。如果共享或无人值守的工作负载必须使用密钥，请为其提供服务账户密钥，这种密钥不会因某个人离开而失效。

类型决定了密钥代表谁的身份、在哪里有效以及何时停止工作：

* **个人密钥：**&#x5B83;代表您本人，具有您的角色。它在单个工作区中有效，或在您的角色允许使用 API 的工作区中有效（请参阅工作区页面上的[工作区角色和权限](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#workspace-roles-and-permissions)）。当您离开组织或被移出组织时，它会停止工作。
* **服务账户密钥：**&#x5B83;代表一个[服务账户](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#service-accounts)。它在单个工作区中有效，或在该服务账户的角色允许使用 API 的工作区中有效。当服务账户被归档时，它会停止工作。
* **工作区密钥（旧版）：**&#x5B83;不代表任何人。它在创建它的工作区中有效。当该工作区被归档时，它会停止工作。

个人密钥和服务账户密钥与某个身份绑定，因此不会比拥有它们的人员或服务账户存续得更久。

工作区密钥属于旧版，因此对于新的集成，请使用个人密钥或服务账户密钥。要停止使用工作区密钥，请参阅[替换工作区密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#replacing-workspace-api-keys)。

### 范围

个人密钥或服务账户密钥的范围限定为单个工作区或整个组织：

* **限定到单个工作区：**&#x5BC6;钥仅在该工作区中有效。当其所有者失去对该工作区的访问权限或该工作区被归档时，它也会停止工作。
* **限定到组织：**&#x5BC6;钥在多个工作区中有效，因此每个 Claude API 请求都需指定一个工作区（请参阅[选择工作区](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#select-a-workspace)）。

## 密钥过期

您在 Claude Console 的 [API 密钥](https://platform.claude.com/keys/api-keys)页面（`platform.claude.com/keys/api-keys`）上创建密钥时选择其过期时间，之后无法更改过期时间。可选项包括：

* 预设值：3 小时、1 天、7 天或 30 天
* 自定义日期和时间
* **从不**，适用于存储在密钥管理器中并由您自行轮换的密钥

如果您的组织设有最长过期时间策略，Console 会将预设值和自定义日期限制在该最大值以内，并且不提供**从不**选项。

如果密钥的有效期至少为 3 天，Anthropic 会在其过期前向密钥的创建者发送电子邮件。

密钥过期后，使用它发出的请求将返回 401 `authentication_error`。过期的密钥只能被删除，无法重新启用，因此请创建新密钥以恢复访问。

Console 中的 API 密钥表格会显示每个密钥的过期时间。[Admin API](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api) 会在[列出 API 密钥](https://platform.claude.com/docs/zh-CN/api/organization/api_keys/list)和[检索 API 密钥](https://platform.claude.com/docs/zh-CN/api/organization/api_keys/retrieve)上报告每个密钥的 `expires_at`，以便您在密钥过期前进行轮换。

## 谁可以创建哪种密钥

| 密钥 | 谁可以创建 |
| ----- | ----- |
| 个人密钥，限定到单个工作区 | 该工作区中的 Workspace Developer、Workspace Limited Developer 或 Workspace Admin。属于该工作区成员的组织开发者也可以创建。组织管理员在每个工作区中都拥有 Workspace Admin 角色。 |
| 个人密钥，限定到组织 | 组织开发者和管理员 |
| 服务账户密钥 | 组织管理员 |
| 工作区密钥（旧版） | 该工作区中的 Workspace Developer、Workspace Limited Developer 或 Workspace Admin。组织管理员在每个工作区中都拥有 Workspace Admin 角色。 |

默认工作区没有成员列表，因此组织开发者和管理员可以在其中创建个人密钥和工作区密钥。

有关每个角色允许的操作，请参阅 Admin API 页面上的[组织角色和权限](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api#organization-roles-and-permissions)以及工作区页面上的[工作区角色和权限](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#workspace-roles-and-permissions)。

组织管理员可以在 Claude Console 的[安全](https://platform.claude.com/settings/security)页面上关闭密钥创建。**允许创建新的 API 密钥**控制整个组织。**允许在默认工作区中创建新的 API 密钥**仅控制限定到默认工作区的密钥。

如果您无法创建所需的密钥，处理方式取决于原因：

* **您拥有组织用户角色：**&#x4F7F;用一个您在其中担任 Workspace Developer、Workspace Limited Developer 或 Workspace Admin 的工作区。在 [API 密钥](https://platform.claude.com/keys/api-keys)页面上，点击**创建密钥**。如果对话框首先提供其他连接方式，请点击**其他位置**或**使用 API 密钥继续**。然后，将**范围**设置为该工作区。
* **创建密钥按钮缺失或已禁用，或 Console 提示您没有权限：**&#x8BF7;联系组织管理员。他们可以更改您的角色、更改密钥创建设置，或为您的工作负载创建服务账户密钥。

## 创建和使用密钥

要逐步创建密钥，请参阅[获取您的 Claude API 密钥](https://platform.claude.com/docs/zh-CN/get-api-key)。

SDK 和 CLI 会从 `ANTHROPIC_API_KEY` 环境变量中读取密钥。直接 HTTP 请求会在 `Authorization` 标头中 `Bearer` 之后发送密钥，也可以改为在旧版的 `x-api-key` 标头中发送。只能发送其中一个。使用 `Authorization` 时，请求如下所示：

```http
POST /v1/messages
Authorization: Bearer YOUR_API_KEY
anthropic-version: 2026-10-21
content-type: application/json
```

请勿将密钥放入源代码控制、客户端代码和提示中。要在您的 shell 中（包括在 Windows 上）设置 `ANTHROPIC_API_KEY`，请参阅 CLI 身份验证选项页面上的 [API 密钥](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#api-key)。

以下示例展示了每种工具如何获取密钥：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-5",
      "max_tokens": 1024,
      "messages": [{"role": "user", "content": "Hello, Claude"}]
    }'
  ```

  ```bash CLI
  export ANTHROPIC_API_KEY=sk-ant-...
  ```

  ```python Python
  client = Anthropic()  # reads ANTHROPIC_API_KEY
  # 或者传入您从密钥管理器中加载的密钥：
  # client = Anthropic(api_key=key_from_your_secrets_manager)
  ```

  ```typescript TypeScript
  const client = new Anthropic(); // reads ANTHROPIC_API_KEY
  // 或者传入您从密钥管理器加载的密钥：
  // const client = new Anthropic({ apiKey: keyFromYourSecretsManager });
  ```

  ```csharp C#
  AnthropicClient client = new(); // reads ANTHROPIC_API_KEY
  // 或者传入从密钥管理器加载的密钥：
  // AnthropicClient client = new() { ApiKey = keyFromYourSecretsManager };
  ```

  ```go Go
  client := anthropic.NewClient() // reads ANTHROPIC_API_KEY
  // 或者传入您从 secrets manager（密钥管理器）加载的密钥
  // （import github.com/anthropics/anthropic-sdk-go/v2/option）：
  // client := anthropic.NewClient(option.WithAPIKey(keyFromYourSecretsManager))
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv(); // reads ANTHROPIC_API_KEY
  // 或者传入从密钥管理器（secrets manager）加载的密钥：
  // AnthropicClient client = AnthropicOkHttpClient.builder()
  //     .apiKey(keyFromYourSecretsManager)
  //     .build();
  ```

  ```php PHP
  $client = new Client(); // reads ANTHROPIC_API_KEY
  // 或者传入从 secrets manager（密钥管理器）加载的密钥：
  // $client = new Client(apiKey: $keyFromYourSecretsManager);
  ```

  ```ruby Ruby
  client = Anthropic::Client.new # reads ANTHROPIC_API_KEY
  # 或者传入从密钥管理器加载的密钥：
  # client = Anthropic::Client.new(api_key: key_from_your_secrets_manager)
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?; // reads ANTHROPIC_API_KEY

  // 或者传入从 secrets manager（密钥管理器）中加载的密钥：
  // let client = anthropic::Client::new(key_from_your_secrets_manager)?;
  ```
</CodeGroup>

### 使用密钥运行文档中的示例

首先，将 `ANTHROPIC_API_KEY` 设置为您的密钥。如果密钥限定到组织，每个 Claude API 示例还必须指定一个工作区（请参阅[选择工作区](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#select-a-workspace)）。其他需要更改的内容取决于示例：

* **SDK 和 CLI 示例，以及发送 `x-api-key` 的 cURL 示例：**&#x65E0;需其他更改。它们会读取 `ANTHROPIC_API_KEY`。
* **使用 CLI 登录的 cURL 示例：**&#x8FD9;些示例发送 `Authorization: Bearer $(ant auth print-credentials --access-token)`。请将其改为 `Authorization: Bearer $ANTHROPIC_API_KEY`。

## 选择工作区

请求是否需要指定工作区取决于密钥的范围：

* **限定到单个工作区：**&#x8BF7;求可以省略 `anthropic-workspace-id` 标头。如果您发送该标头，它必须指定密钥自己的工作区。
* **限定到组织：**&#x6BCF;个 Claude API 请求都必须在 `anthropic-workspace-id` 标头中指定一个工作区。Admin API 请求会拒绝该标头，因此请勿在其中包含它。

要查找工作区的 ID，可以使用以下任一方式：

* Claude Console 中 [工作区](https://platform.claude.com/settings/workspaces) 页面上的 **ID** 列。该页面也会列出默认工作区。
* Admin API 中的 [列出工作区](https://platform.claude.com/docs/zh-CN/api/organization/workspaces/list)。仅当您传入 `include_default=true` 时，它才会包含默认工作区。

以下示例在单个请求上设置该标头。使用 SDK 时，您也可以为来自某个客户端的所有请求统一设置一次：

<CodeGroup>
  ```bash cURL
  # 对于作用域为组织的密钥，每个 Claude API 请求都必须提供。
  # 对于作用域为单个工作区的密钥，请省略 anthropic-workspace-id 标头。
  curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-workspace-id: wrkspc_01AbCdEfGhJkLmNpQrStUvWx" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-5",
      "max_tokens": 1024,
      "messages": [{"role": "user", "content": "Hello, Claude"}]
    }'
  ```

  ```bash CLI
  # 对于作用域为组织的密钥，每个 Claude API 请求都必须包含此项。
  # 对于作用域为单个工作区的密钥，请省略 --workspace-id。
  ant messages create \
    --workspace-id wrkspc_01AbCdEfGhJkLmNpQrStUvWx \
    --model claude-opus-5-5 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello, Claude"}'
  ```

  ```python Python
  client = Anthropic()  # reads ANTHROPIC_API_KEY

  # 对于作用域为组织的密钥，每个 Claude API 请求都必须包含此项。
  # 对于作用域为单个工作区的密钥，请省略 extra_headers。
  message = client.messages.create(
      model="claude-opus-5-5",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
      extra_headers={"anthropic-workspace-id": "wrkspc_01AbCdEfGhJkLmNpQrStUvWx"},
  )
  print(message.content)

  # 或者为此客户端的所有请求统一设置一次：
  workspace_client = Anthropic(
      default_headers={"anthropic-workspace-id": "wrkspc_01AbCdEfGhJkLmNpQrStUvWx"},
  )
  ```

  ```typescript TypeScript
  const client = new Anthropic(); // reads ANTHROPIC_API_KEY

  // 对于作用域为组织的密钥，每个 Claude API 请求都必须提供。
  // 对于作用域为单个工作区的密钥，请省略第二个参数。
  const message = await client.messages.create(
    {
      model: "claude-opus-5-5",
      max_tokens: 1024,
      messages: [{ role: "user", content: "Hello, Claude" }]
    },
    { headers: { "anthropic-workspace-id": "wrkspc_01AbCdEfGhJkLmNpQrStUvWx" } }
  );
  console.log(message.content);

  // 或者为此客户端的所有请求统一设置一次：
  const workspaceClient = new Anthropic({
    defaultHeaders: { "anthropic-workspace-id": "wrkspc_01AbCdEfGhJkLmNpQrStUvWx" }
  });
  ```

  ```csharp C#
  AnthropicClient client = new(); // reads ANTHROPIC_API_KEY

  MessageCreateParams parameters = new()
  {
      Model = Model.ClaudeOpus5_5,
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello, Claude" }],
  };

  // 对于作用域为组织的密钥，每个 Claude API 请求都必须提供此项。
  // 对于作用域为单个工作区的密钥，请直接调用 client.Messages.Create(parameters)。
  var message = await client
      .WithOptions(options =>
          options with
          {
              ExtraHeaders = new Dictionary<string, string>
              {
                  ["anthropic-workspace-id"] = "wrkspc_01AbCdEfGhJkLmNpQrStUvWx",
              },
          }
      )
      .Messages.Create(parameters);
  Console.WriteLine(message);

  // 或者为此客户端的所有请求统一设置一次：
  AnthropicClient workspaceClient = new(new ClientOptions
  {
      ExtraHeaders = new Dictionary<string, string>
      {
          ["anthropic-workspace-id"] = "wrkspc_01AbCdEfGhJkLmNpQrStUvWx",
      },
  });
  ```

  ```go Go
  client := anthropic.NewClient() // reads ANTHROPIC_API_KEY

  // 对于作用域为组织的密钥，每个 Claude API 请求都必须提供此项。
  // 对于作用域为单个工作区的密钥，请省略此选项。
  message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_5,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, Claude")),
  	},
  }, option.WithHeader("anthropic-workspace-id", "wrkspc_01AbCdEfGhJkLmNpQrStUvWx"))
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(message.Content)

  // 或者为此客户端的所有请求统一设置一次：
  workspaceClient := anthropic.NewClient(
  	option.WithHeader("anthropic-workspace-id", "wrkspc_01AbCdEfGhJkLmNpQrStUvWx"),
  )
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv(); // reads ANTHROPIC_API_KEY

  // 对于作用域为组织的密钥，每个 Claude API 请求都必须包含此项。
  // 对于作用域为单个工作区的密钥，请省略 putAdditionalHeader。
  Message message = client.messages().create(MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_5)
      .maxTokens(1024)
      .addUserMessage("Hello, Claude")
      .putAdditionalHeader("anthropic-workspace-id", "wrkspc_01AbCdEfGhJkLmNpQrStUvWx")
      .build());

  IO.println(message.content());

  // 或者为此客户端的所有请求统一设置一次：
  AnthropicClient workspaceClient = AnthropicOkHttpClient.builder()
      .fromEnv()
      .putHeader("anthropic-workspace-id", "wrkspc_01AbCdEfGhJkLmNpQrStUvWx")
      .build();
  ```

  ```php PHP
  use Psr\Http\Message\RequestInterface;
  use Psr\Http\Message\ResponseInterface;

  $client = new Client(); // reads ANTHROPIC_API_KEY

  // 对于作用域为组织的密钥，每个 Claude API 请求都必须提供。
  // 对于作用域为单个工作区的密钥，请省略 workspaceID。
  $message = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_5,
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
      workspaceID: 'wrkspc_01AbCdEfGhJkLmNpQrStUvWx',
  );

  echo json_encode($message->content), PHP_EOL;

  // 或者为此客户端的所有请求统一设置一次：
  $workspaceMiddleware = function (RequestInterface $request, callable $next): ResponseInterface {
      if (!$request->hasHeader('anthropic-workspace-id')) {
          $request = $request->withHeader('anthropic-workspace-id', 'wrkspc_01AbCdEfGhJkLmNpQrStUvWx');
      }

      return $next($request);
  };

  $workspaceClient = new Client(requestOptions: ['middleware' => [$workspaceMiddleware]]);
  ```

  ```ruby Ruby
  client = Anthropic::Client.new # reads ANTHROPIC_API_KEY

  # 对于作用域为组织的密钥，每个 Claude API 请求都必须提供此项。
  # 对于作用域为单个工作区的密钥，请省略 workspace_id。
  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_5,
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    workspace_id: "wrkspc_01AbCdEfGhJkLmNpQrStUvWx"
  )

  puts message.content

  # 或者为此客户端的所有请求统一设置一次：
  workspace_middleware = lambda do |request, call_next|
    headers = { "anthropic-workspace-id" => "wrkspc_01AbCdEfGhJkLmNpQrStUvWx", **request.headers }
    call_next.call(request.with(headers:))
  end

  workspace_client = Anthropic::Client.new(middleware: [workspace_middleware])
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?; // reads ANTHROPIC_API_KEY

  let question = MessageParam::user("Hello, Claude");
  let params = MessageCreateParams::new(Model::ClaudeOpus5_5, [question], 1024);

  // 对于作用域为组织的密钥，每个 Claude API 请求都必须包含此项。
  // 对于作用域为单个工作区的密钥，请省略此标头。
  let message = client
      .messages()
      .create(params)
      .header("anthropic-workspace-id", "wrkspc_01AbCdEfGhJkLmNpQrStUvWx")
      .await?;
  println!("{:?}", message.content);

  // 或者为此客户端的所有请求统一设置一次：
  let workspace_client = anthropic::ClientBuilder::from_env()
      .default_header("anthropic-workspace-id", "wrkspc_01AbCdEfGhJkLmNpQrStUvWx")
      .build()?;
  ```
</CodeGroup>

如果使用限定到组织的密钥发出的请求省略了该标头，API 将返回 400 `invalid_request_error`：

```json JSON
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "This API key is not scoped to a workspace, so this request must include the anthropic-workspace-id header with the ID of the workspace to use. Add the header, or use an API key that is scoped to a workspace."
  },
  "request_id": "req_011CSHoEeqs5C35K2UUqR7Fy"
}
```

标头本身也可能导致错误：

* **值不是有效的工作区 ID：**&#x41;PI 返回 400 `invalid_request_error`，消息为 `anthropic-workspace-id header must be a valid workspace ID.`
* **工作区超出密钥的访问范围：**&#x41;PI 返回 404 `not_found_error`，消息为 ``Workspace `<uuid>` not found.``，其中以 UUID 而非 `wrkspc_` ID 指代该工作区。例如，该工作区不存在，或者密钥仅在另一个工作区中有效。对于限定到组织的密钥，该错误也可能意味着密钥的所有者无法访问该工作区。
* **密钥所有者在该工作区中的角色不允许该请求：**&#x41;PI 返回 403 `permission_error`，消息类似于 `The account linked to this API key does not have permission for this endpoint.` 例如，Workspace User 和 Workspace Billing 角色无法发送 Messages 请求。

## 确保密钥安全

请将 API 密钥存储在密钥管理器中，定期轮换，并禁用或删除任何您怀疑已泄露的密钥。Claude Console 中的 [API 密钥](https://platform.claude.com/keys/api-keys)页面提供两种停用密钥的方式：

* **禁用**可以撤销：**重新启用**会重新开启该密钥。当**允许创建新的 API 密钥**处于关闭状态时，您无法重新启用密钥（请参阅[谁可以创建哪种密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#who-can-create-which-key)）。
* **删除**是永久性的。

Admin API 会将已禁用密钥的 `status` 报告为 `"inactive"`，将重新启用的密钥报告为 `"active"`。已删除的密钥仍会以 `status: "archived"` 出现在[列出 API 密钥](https://platform.claude.com/docs/zh-CN/api/organization/api_keys/list)中。

要限制密钥泄露后可被使用的时长，请在创建时设置[密钥过期](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-expiration)时间。要限制泄露的密钥可在何处使用，请启用 [IP 允许列表](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist)，该功能目前处于 beta 阶段。

## 替换工作区密钥

在设置工作区密钥的人员离开后，该密钥仍会继续有效。替换它可以提供更好的安全性和可观测性。

用什么替换工作区密钥取决于代码的运行位置：

* **具有身份提供商的工作负载：**&#x4F7F;用工作负载身份联合，它不需要长期有效的密钥。请参阅工作负载身份联合页面上的[从 API 密钥迁移](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#migrate-from-api-keys)。
* **在您自己计算机上运行的代码：**&#x4F7F;用 CLI 登录。请参阅身份验证页面的[使用 CLI 登录](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#sign-in-with-the-cli)部分。
* **其他代码：**&#x4F7F;用个人密钥或服务账户密钥。

如果您需要新的服务账户，由组织管理员在 Claude Console 的[服务账户](https://platform.claude.com/keys/service-accounts)页面上创建。管理员还需将其添加到该工作区。

要用个人或服务账户密钥替换工作区密钥：

1. **确定密钥类型。**&#x672C;页的[密钥类型](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-types)部分说明了应使用哪种类型。
2. **创建新密钥。**&#x9664;非集成需要访问多个工作区，否则请将其限定到旧密钥所在的工作区。对于服务账户密钥，请让组织管理员创建。
3. **部署新密钥。**&#x5728;集成读取密钥的所有位置替换旧密钥，通常是 `ANTHROPIC_API_KEY` 环境变量或密钥管理器中的条目。对于限定到组织的密钥，还需发送 `anthropic-workspace-id` 标头（请参阅[选择工作区](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#select-a-workspace)）。
4. **停用旧密钥。**&#x5728; Claude Console 的 [API 密钥](https://platform.claude.com/keys/api-keys)页面上禁用该工作区密钥。确认请求仍然成功后，再将其删除。

## 使用 Admin API 管理密钥

需要自动化密钥管理的组织管理员可以使用 [Admin API 参考](https://platform.claude.com/docs/zh-CN/api/organization)中的端点，例如[列出 API 密钥](https://platform.claude.com/docs/zh-CN/api/organization/api_keys/list)和[检索 API 密钥](https://platform.claude.com/docs/zh-CN/api/organization/api_keys/retrieve)。有关这些端点接受的凭据，请参阅 [Admin API 身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api#authentication)。要获取 Console Admin API 密钥，请参阅[为 Claude Console 组织创建密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#create-a-key-for-a-claude-console-organization)。

这些端点返回的是密钥的部分隐藏提示，而绝不会返回密钥本身。要获取密钥，请在 Claude Console 的 [API 密钥](https://platform.claude.com/keys/api-keys)页面上创建一个。

## 特殊情况

### 如果您使用 Claude Platform on AWS

Claude Platform on AWS 使用其自己的密钥，您需要在 AWS Console 中创建这些密钥。要发送此类密钥，请参阅 Claude Platform on AWS 页面上的 [API 密钥身份验证](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#api-key-authentication)。
