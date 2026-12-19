---
title: Claude Tag API
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api
description: 从您自己的系统管理 Claude Enterprise 组织在 Slack 中的 Claude Tag：读取和更改 Slack 频道与工作区的设置，查看哪些设置生效及其原因，附加访问包，并更改其指令、代码仓库和插件。
---

[Claude Tag](https://claude.com/docs/claude-tag/overview) 是在 Slack 中作为团队成员工作的 Claude：有人在频道中提及 Claude，Claude 就会在该线程中回答。借助 Claude Tag API，您可以从自己的系统读取和更改 Claude Tag 针对 Slack 频道和工作区的设置。如果不使用该 API，则需要由人手动更改这些设置。例如，组织所有者会使用 claude.ai 中的 [Claude Tag 设置](https://claude.ai/admin-settings/claude-tag)页面（**组织设置**下的 **Claude Tag**）。您可以使用该 API 从审批工作流中逐个频道开启 Claude。它还可以让您将配置保存在版本控制中，或审计每个频道中生效的设置。

Claude Tag 是一款 claude.ai 产品。此 API 为 Claude Enterprise 组织管理该产品，与 Claude Platform 工作区、API 用量或 Claude Console 无关。

<Check>
  **需要 Enterprise Admin API 密钥**

  这些端点需要 Enterprise Admin API 密钥。`GET` 端点需要 `read:claude_tag` 作用域，`POST` 和 `DELETE` 端点需要 `write:claude_tag` 作用域。有关详细信息，请参阅[作用域](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#scopes)。
</Check>

Claude Tag API 目前处于 **beta** 阶段，仅适用于 Claude Enterprise 组织。它不适用于 Claude Platform（Claude Console）组织。

每个请求都必须包含 [beta 标头](https://platform.claude.com/docs/zh-CN/api/beta-headers) `anthropic-beta: experimental-claude-tag-2026-10-21`（SDK 和 `ant` CLI 会为您发送）。缺少该标头的请求会返回 `404`，就像该端点不存在一样。

## 端点

下表列出了六种资源上的 19 个端点：

| 资源 | 端点 |
| ----- | ----- |
| **Slack 频道：**&#x8BBE;置频道、列出工作区的频道或通过 Slack ID 查找频道、读取频道、更改其设置、移除频道 | `POST /v1/organizations/claude_tag/slack_channels`<br />`GET /v1/organizations/claude_tag/slack_channels`<br />`GET /v1/organizations/claude_tag/slack_channels/{id}`<br />`POST /v1/organizations/claude_tag/slack_channels/{id}`<br />`DELETE /v1/organizations/claude_tag/slack_channels/{id}` |
| **Slack 工作区：**&#x5217;出您的工作区或通过 Slack ID 查找工作区、读取工作区、更改其设置 | `GET /v1/organizations/claude_tag/slack_workspaces`<br />`GET /v1/organizations/claude_tag/slack_workspaces/{id}`<br />`POST /v1/organizations/claude_tag/slack_workspaces/{id}` |
| **Bundle：**&#x5217;出您组织的访问包、读取某个 Bundle、更改其指令 | `GET /v1/organizations/claude_tag/bundles`<br />`GET /v1/organizations/claude_tag/bundles/{bundle_id}`<br />`POST /v1/organizations/claude_tag/bundles/{bundle_id}` |
| **[Bundle 代码仓库](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-repositories)：**&#x8BFB;取或替换 Bundle 允许 Claude 写入或仅读取的 GitHub 代码仓库 | `GET /v1/organizations/claude_tag/bundles/{bundle_id}/repositories`<br />`POST /v1/organizations/claude_tag/bundles/{bundle_id}/repositories` |
| **[Bundle 插件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-plugins)：**&#x8BFB;取或替换 Bundle 加载的插件 | `GET /v1/organizations/claude_tag/bundles/{bundle_id}/plugins`<br />`POST /v1/organizations/claude_tag/bundles/{bundle_id}/plugins` |
| **Bundle 目标：**&#x5217;出 Bundle 附加的位置、将其附加到频道或工作区、读取某个附加项、将其分离 | `GET /v1/organizations/claude_tag/bundles/{bundle_id}/targets`<br />`POST /v1/organizations/claude_tag/bundles/{bundle_id}/targets`<br />`GET /v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}`<br />`DELETE /v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}` |

此 API 涵盖 Slack。部分任务仍在 claude.ai 中进行，包括以下任务：

* 连接或断开 Slack 工作区或 Enterprise Grid
* 更改您组织的 Slack 默认值
* 创建或删除访问包
* 更改访问包的名称或描述
* 管理 Claude Tag 支出限额
* 更改不属于 `settings` 字段的 Claude Tag 设置（请参阅[此 API 中的设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#settings)）

## 前提条件

* 您的组织必须使用 Claude Enterprise 计划，已[设置 Claude Tag](https://claude.com/docs/claude-tag/admins/setup-overview)，并且至少连接了一个 Slack 工作区或 Enterprise Grid。
* 您的主所有者在 claude.ai 的 [API 设置](https://claude.ai/admin-settings/api-access)页面（**组织设置**下的 **API**）中创建 Enterprise Admin API 密钥。该密钥需要 `read:claude_tag` 作用域、`write:claude_tag` 作用域或两者兼有。请参阅[为 Claude Enterprise 组织创建密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization)。
* 每个 cURL 请求都携带 `x-api-key`、`anthropic-version: 2026-10-21` 和 `anthropic-beta: experimental-claude-tag-2026-10-21` 标头。带有 JSON 正文的请求还携带 `content-type: application/json`。有关 `anthropic-version` 标头的取值，请参阅 [API 版本](https://platform.claude.com/docs/zh-CN/api/versioning)。

SDK 在 `client.beta.organization.claude_tag` (typescript: `client.beta.organization.claudeTag`; csharp, go: `client.Beta.Organization.ClaudeTag`; java: `client.beta().organization().claudeTag()`; php: `$client->beta->organization->claudeTag`; rust: `client.beta().organization().claude_tag()`) 下提供这些端点。[`ant` CLI](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart) 在 `ant beta:organization:claude-tag` 下提供这些端点。SDK 和 CLI 会为您发送 `anthropic-version` 和 `anthropic-beta` 标头。本页示例从 `ANTHROPIC_API_KEY` 环境变量读取 Enterprise Admin API 密钥。当 SDK 或 CLI 为您获取更多页面时，`limit` 设置的是每页大小，而不是总数（请参阅[列表分页](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#pagination)）。

Enterprise Admin API 密钥属于组织，在创建者离开后仍然有效。请勿共享这些密钥，也不要将其提交到源代码管理中。

## 快速入门

列出您组织在 Claude Tag 中的 Slack 工作区：

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/slack_workspaces" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-workspaces list
  ```

  ```python Python
  client = anthropic.Anthropic()

  workspaces = client.beta.organization.claude_tag.slack_workspaces.list()

  # 根据需要自动获取更多页面。
  for workspace in workspaces:
      print(f"{workspace.id}: {workspace.slack.workspace_id}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const workspaces = await client.beta.organization.claudeTag.slackWorkspaces.list();

  for await (const workspace of workspaces) {
    console.log(`${workspace.id}: ${workspace.slack.workspace_id}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.Organization.ClaudeTag.SlackWorkspaces.List();

  await foreach (var workspace in page.Paginate())
  {
      Console.WriteLine($"{workspace.ID}: {workspace.Slack.WorkspaceID}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  workspaces := client.Beta.Organization.ClaudeTag.SlackWorkspaces.ListAutoPaging(
  	context.Background(),
  	anthropic.BetaOrganizationClaudeTagSlackWorkspaceListParams{},
  )

  for workspaces.Next() {
  	workspace := workspaces.Current()
  	fmt.Printf("%s: %s\n", workspace.ID, workspace.Slack.WorkspaceID)
  }
  if err := workspaces.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var workspaces = client.beta().organization().claudeTag().slackWorkspaces().list();

  for (var workspace : workspaces.autoPager()) {
      IO.println(workspace.id() + ": " + workspace.slack().workspaceId());
  }
  ```

  ```php PHP
  $client = new Client();

  $workspaces = $client->beta->organization->claudeTag->slackWorkspaces->list();

  // 仅限当前页；如需下一页，请使用 page: $workspaces->nextPage 再次调用 list()。
  foreach ($workspaces->getItems() as $workspace) {
      echo "{$workspace->id}: {$workspace->slack->workspaceID}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  page = client.beta.organization.claude_tag.slack_workspaces.list

  page.auto_paging_each do |workspace|
    puts "#{workspace.id}: #{workspace.slack.workspace_id}"
  end
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  let client = Client::from_env()?;

  let params = SlackWorkspaceListParams::new();
  let mut workspaces = client
      .beta()
      .organization()
      .claude_tag()
      .slack_workspaces()
      .list(params)
      .auto_pager();

  // 根据需要自动获取更多页面。
  while let Some(workspace) = workspaces.try_next().await? {
      println!("{}: {}", workspace.id, workspace.slack.workspace_id);
  }
  ```
</CodeGroup>

```json Response
{
  "data": [
    {
      "type": "slack_workspace",
      "id": "slws_011CZkZnWa7xPc3uJfZe5LgT",
      "slack": {
        "workspace_id": "T01ABCD2EFG"
      },
      "settings": {
        "enabled": null,
        "instructions": "Answer in English unless asked otherwise.",
        "model": null,
        "environment_id": null,
        "guest_policy": null,
        "reply_mode": null
      },
      "sources": {
        "enabled": null,
        "instructions": [
          {
            "type": "slack_workspace",
            "slack_workspace_id": "slws_011CZkZnWa7xPc3uJfZe5LgT"
          }
        ],
        "model": null,
        "environment_id": null,
        "guest_policy": null,
        "reply_mode": null
      },
      "created_at": "2026-09-02T17:04:11Z",
      "updated_at": "2026-10-06T09:41:53Z"
    }
  ],
  "next_page": null
}
```

`settings` 中为 `null` 的设置表示该工作区未设置此项，因此工作区会继承它，且该设置没有来源。例外是 [`reply_mode`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#reply-mode)，它在工作区上始终为 `null`。若要读取实际生效的值，请参阅[存储值和继承值](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#stored-and-inherited-values)。

## 作用域

| 作用域 | 授予的权限 |
| ----- | ----- |
| `read:claude_tag` | 此 API 的每个 `GET` 端点。 |
| `write:claude_tag` | 此 API 的每个 `POST` 和 `DELETE` 端点。它不授予读取权限，尽管更改请求的响应中包含已更改的资源。 |

一个密钥可以同时具有两个作用域。先查找频道再更改频道的集成需要两者兼有。没有其他作用域可授予对这些端点的访问权限，在 Claude Console 中创建的密钥在此处无效。

密钥必须属于整个组织。组织始终是密钥所属的组织，任何请求都不指定组织。`anthropic-workspace-id` 标头会被忽略，因为这里没有任何内容属于 Claude Platform 工作区。

## 关键概念

### 本页与 claude.ai 中的名称

| 此 API | claude.ai 和 Slack |
| ----- | ----- |
| Slack 工作区 | 一个 Slack 工作区。Slack 自身的 API 称其为 team，因此本页中 Slack 自身的工作区 ID 就是那里的 team ID。它与 Claude Platform 工作区无关，后者的 ID 以 `wrkspc_` 开头。 |
| Slack 默认值 | **默认 Slack 访问权限**：适用于每个工作区和频道的设置。组织所有者在 claude.ai 中更改它们；此 API 显示频道或工作区在何处继承这些设置。 |
| 设置层级 | 一个 [Claude Tag 作用域](https://claude.com/docs/claude-tag/admins/customize)：频道、工作区或 Slack 默认值 |
| Bundle | 一个访问包（[Claude Tag 术语表](https://claude.com/docs/claude-tag/concepts/glossary#access-bundle)） |
| `enabled` | **Enable Claude Tag in Slack（在 Slack 中启用 Claude Tag）** 开关 |
| `settings` 中的 `instructions` | **自定义指令** |
| Bundle 上的 `instructions` | 访问包的**指令** |
| `model` | **模型** |
| `environment_id` | **环境** |
| `guest_policy` | **How should Claude work in channels with guests（Claude 在有访客的频道中应如何工作）**：`restrict` 对应**限制**，`channel_only` 对应**仅限频道**，`allow` 对应**完全访问权限** |
| `reply_mode` | **How Claude participates（Claude 如何参与）**（请参阅[回复模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#reply-mode)） |

### 已设置的频道和工作区

当 Claude Tag 为某个频道或工作区保存了设置记录时，该频道或工作区即为**已设置**。只有已设置的频道或工作区才有 `id`，也只有它们会被列出：工作区的完整频道列表由 Slack 而非此 API 保存。

* 当组织所有者在 claude.ai 中连接**工作区**时，该工作区即被设置。当所有者连接 Slack Enterprise Grid 时，Grid 的各工作区会在稍后被设置。Claude 在某工作区中的首次使用，或您在其中[设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#set-up-a-channel)的第一个频道，如果该工作区尚未设置，则会将其设置。没有其他端点会设置工作区，也没有端点会移除工作区。
* **频道**可在 claude.ai 中设置、通过[设置频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#set-up-a-channel)设置，或通过 Claude 在其中的首次使用设置。首次使用通常发生在有人在 Slack 中将 Claude 添加到该频道时。

当您的组织与某工作区的连接处于活动状态时，您的组织拥有该工作区及其中的频道。Slack Enterprise Grid 将多个工作区归于同一公司之下。当您的组织与某 Grid 的连接处于活动状态时，它还拥有该 Grid 中未被其他组织连接的每个工作区。这样的工作区与其他工作区没有区别：一旦设置，它就有 `id`，会被列出，可以读取、更改和附加 Bundle，其频道也可以列出。Grid 本身不是此 API 的资源，也没有 `id`。您不拥有的频道或工作区会返回与不存在的频道或工作区相同的 `404`。

您的组织仅通过 Grid 拥有的工作区在被设置之前，凡是请求通过 Slack 自身 ID 指定它时都会返回该 `404`：查找该工作区、列出其频道，或查找其中尚未设置的频道时。您仍然可以在其中[设置频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#set-up-a-channel)，这也会设置该工作区，且不存储任何设置。

与整个 Grid 共享的频道可以存储在 Grid 自身的 Slack ID（以 `E` 开头）下，而不是某个工作区的 ID 下。此时该 ID 就是频道的 `slack.workspace_id`，以它作为 `slack_workspace_id` [列出频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#list-channels)会返回这些频道。没有任何工作区对象拥有该 ID：如果所有者在 claude.ai 中对 Grid 本身存储了设置，`sources` 可能会将其标示为一个 `slack_workspace`，而读取其 `id` 会返回 `404`。

### ID

您通过 Slack 显示的 ID 来识别频道。使用[按 Slack ID 查找频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#find-a-channel-by-its-slack-ids)查找一次其 `id`，然后存储并使用该 `id`。

| ID | 前缀 | 出现位置 |
| ----- | ----- | ----- |
| Slack 频道资源 | `slch_` | 频道上的 `id`；请求体和响应中的 `slack_channel_id` |
| Slack 工作区资源 | `slws_` | 工作区上的 `id`；请求体和响应中的 `slack_workspace_id` |
| Bundle | `capp_` | Bundle 上的 `id`；路径中的 `{bundle_id}` |
| Bundle 目标 | `btgt_` | Bundle 目标上的 `id`；路径中的 `{target_id}` |
| Slack 自身的工作区 ID | `T`，Grid 自身的 ID 则为 `E`（请参阅[已设置的频道和工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#set-up-channels-and-workspaces)） | `slack.workspace_id`；`slack_workspace_id` 查询参数 |
| Slack 自身的频道 ID | `C` 或 `G` | `slack.channel_id`；`slack_channel_id` 查询参数 |

<Warning>
  `slack_channel_id` 和 `slack_workspace_id` 各有两种含义。在**查询参数**中，它们是 Slack 自身的 ID（`C05HJKL6MNP`、`T01ABCD2EFG`）。在**请求体或响应**中，它们是此 API 发放的 `id`（`slch_...`、`slws_...`）。请求体或响应中的 Slack 自身 ID 始终位于 `slack` 下。
</Warning>

查询参数或请求体中不以 `C` 或 `G` 开头的 Slack 频道 ID 会返回 `400`；任何在首字母之后包含大写字母和数字以外字符、或长度超过 32 个字符的 Slack ID 也会返回 `400`。

只要频道或工作区保持设置状态，无论您对其做何更改，其 `id` 都不会改变，唯一的例外见[只读模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#read-only-mode)。被移除后再次设置的频道或工作区会获得新的 `id`，旧的 `id` 将持续返回 `404`。当存储的 `id` 返回不带 `error_code` 的 `404` 时，请使用相同的密钥和标头[列出您的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#list-workspaces)。该请求不指定任何频道或工作区，因此如果它返回 `200`，说明该 `id` 已失效：请通过 Slack ID 重新查找该频道或工作区。任何其他状态都不能说明该 `id` 的情况：请保留您存储的 `id` 值，并参阅[错误响应](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#error-responses)。

### 设置

只有频道存储 `reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`)。每个设置层级都可以存储其他五项设置。每项设置均为可选：

| 设置 | 类型 | 描述 |
| ----- | ----- | ----- |
| `enabled` | boolean | Claude 是否开启。 |
| `instructions` | string | Claude 在每个会话中读取的常设指导。去除首尾空白后最多 8,192 个字符。空白文本会清除该设置。 |
| `model` | string | 新会话启动时使用的模型：您的组织可在 Claude Tag 中使用的[模型 ID](https://platform.claude.com/docs/zh-CN/models/overview)。最多 128 个字符。 |
| `environment_id` | string | 会话运行所在的环境：您组织的活动环境，前缀为 `env_`；或您组织中每个成员都可使用的自托管运行器池，前缀为 `ccpool_`。 |
| `guest_policy` | object | 当 Slack 访客在频道中时，Claude 在该频道中对所有人的行为：`{"type": "allow"}`（Claude 回答）、`{"type": "restrict"}`（Claude 不回答）或 `{"type": "channel_only"}`（Claude 仅使用附加到频道本身的 Bundle 回答；如果您的组织无法使用 `channel_only`，设置它的请求会返回 `400`）。关于它在通过 Slack Connect 或跨 Enterprise Grid 共享的频道中的含义，请参阅[限制访客频道](https://claude.com/docs/claude-tag/admins/restrict-access#restrict-guest-channels)。 |
| `reply_mode` | object | Claude 参与频道的方式，例如 `{"type": "mention_only"}`。请参阅[回复模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#reply-mode)。 |

`model` 和 `environment_id` 仅在写入时检查，之后不再检查：如果模型或环境后来发生变化，响应仍会返回存储的值。

仅部分成员可使用的运行器池（受限池）由组织所有者在 claude.ai 中选择；读取置于受限池上的设置层级时，会像其他池一样返回其 `ccpool_` ID。将设置层级置于受限池上的请求，或在存储了受限池的设置层级上更改或清除 `environment_id` 的请求，会返回 `400`，并带有 `error_code: "runner_pool_restricted"`。您的组织没有的池会返回与未知环境相同的 `404`。

### 回复模式

`reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`) 决定 Claude 如何参与频道。其 `type` 为以下之一：

| `type` | claude.ai 中的名称 | 含义 |
| ----- | ----- | ----- |
| `automatic` | **Respond automatically（自动回复）** | Claude 阅读频道，并在能提供帮助时回复。Claude 可能会自行停止阅读冷清或繁忙的频道。 |
| `mention_only` | **Only when @-mentioned（仅在被 @ 提及时）** | 当有人 @ 提及 Claude 时，Claude 会回复。在 Claude 已参与的线程中，Claude 也可以在未被提及的情况下回复。在[代码频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#stored-and-inherited-values)中，Claude 也会在未被提及的情况下回复个人的消息。 |
| `always_awake` | **Always awake（始终唤醒）** | Claude 的行为与 `automatic` 下相同，但不会自行停止阅读频道。如果该频道无法使用此模式，设置它的请求会返回 `400`。 |
| `thread` | **Start a thread session for every top-level message（为每条顶级消息启动线程会话）** | Claude 会在工作区成员发布的每条新顶级消息下的线程中启动会话。有些消息不会启动会话。此模式仅在 Claude 已在该频道中使用过之后才可用。它不适用于代码频道，也不适用于与其他组织共享或跨工作区共享的频道。您的组织可能无法使用此模式。 |

有关每种模式的详细信息，请参阅[控制 Claude Tag 何时回复](https://claude.com/docs/claude-tag/users/when-claude-responds)。

`reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`) 的规则与其他设置不同：

* **只有频道存储它。**&#x5B83;在工作区上始终为 `null`。频道不会继承它。
* **`null` 表示频道未存储回复模式。**&#x4E2A;人在 Slack 中选择的回复模式仍然生效，之后的读取可能会返回它。如果没有人选择过，Claude 使用 `automatic`。如果有人在 Claude 于某频道中被使用之前将该频道附加到[值班设置](https://claude.com/docs/claude-tag/admins/setup-oncall)，该频道可能以 `always_awake` 开始。该人员可以选择其他模式。
* **个人也会更改它。**&#x9891;道可以存储个人在 Slack 或 claude.ai 中选择的回复模式，即使在[只读模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#read-only-mode)开启时也是如此。每次更改都会替换已存储的内容。
* **`409` 并不总是意味着没有任何更改。**&#x5728;跨 Enterprise Grid 的多个工作区共享的频道上，即使请求返回 `409`，更改也可能生效。请重新读取该频道。
* **它可以更改，但永远无法清除。**&#x82E5;要恢复 Claude 的默认行为，请发送 `automatic`。向工作区或未存储回复模式的频道发送 `null` 不会更改任何内容。

在以下任一情况下，请求会返回 `400`：

* 向存储了回复模式的频道发送 `null`。
* 向工作区发送 `null` 以外的值。
* 发送字符串。
* 发送不带 `type` 或带有未知 `type` 的对象。
* 向无法使用 `always_awake` 或 `thread` 模式的频道发送该模式，除非该频道已存储该模式。
* 向无法存储回复模式的频道发送 `null` 以外的值。这可能包括存储在 Enterprise Grid 自身 Slack ID 下的频道。此类频道会保留个人在 Slack 中选择的回复模式。

如果该请求同时[设置了频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#set-up-a-channel)，则 `error_code` 为 `slack_channel_set_up_settings_refused`。否则，响应不带 `error_code`。

### 存储值和继承值

设置存在于三个层级：频道、频道所在的工作区，以及由组织所有者在 claude.ai 中设置的您组织的 Slack 默认值。每个层级只存储在其上设置的内容。频道或工作区对象的 `settings` 可以包含以下两者之一：

* **它存储的内容。**&#x9664;非您另行要求，响应中包含的就是这些内容。未在频道或工作区上设置的设置为 `null`。可用它与您在其他地方保存的配置进行比较。
* **在其中实际生效的内容**，即综合考虑所有层级之后的结果。要获取此内容，请在任何返回频道或工作区的 `GET` 请求（包括这两个列表请求）中添加查询参数 `include_inherited=true`。您可以用它进行审计，或了解 Claude 为何在某个频道中表现出当前的行为。该参数默认为 `false`，非布尔值会返回 `400`。设置频道或更改设置的请求不接受该参数，如果您发送该参数则会返回 `400`；其响应包含的是存储的内容。

在这两种情况下，`sources` 都会为每项设置指明 `settings` 中的值来自哪个层级。不带 `include_inherited` 时，频道或工作区存储的设置，其来源指向该频道或工作区本身；它未存储的设置没有来源：为 `null`，对于 `instructions` 则为空列表。使用 `include_inherited=true` 时，除 `instructions` 外的每项设置都有来源，没有任何层级设置的设置，其来源为 `{"type": "default"}`；当没有层级设置 `instructions` 时，它为 `null`，其来源列表为空。因此，要区分频道或工作区自身设置的值与继承的值，请查看其来源，而不是看该值是否为 `null`。

每项设置单独解析：

| 设置 | 规则 | 没有层级设置时 |
| ----- | ----- | ----- |
| `enabled` | 由设置它的最近层级决定值，因此频道上的 `true` 会在该频道开启 Claude，即使其工作区存储的是 `false`。 | `true` |
| `instructions` | 累加。每个设置了它的层级的文本会从最宽泛的层级开始依次拼接，中间以空行分隔。 | `null` |
| `model` | 由设置它的最近层级决定值。 | `null`：Claude 使用产品的默认模型 |
| `environment_id` | 由设置它的最近层级决定值。 | `null` |
| `guest_policy` | 由设置它的最近层级决定值。 | `restrict` |
| `reply_mode` | 只有频道本身设置它。 | `null`。有关 Claude 此时使用的模式，请参阅[回复模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#reply-mode)。 |

例如，某组织在其 Slack 默认值上存储了指令，在一个工作区上关闭了 Claude，并在该工作区的一个频道上设置了模型。使用 `include_inherited=true` 读取时，该频道会显示这三个值及各自的来源：

```json
{
  "type": "slack_channel",
  "id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
  "slack": {
    "workspace_id": "T01ABCD2EFG",
    "channel_id": "C05HJKL6MNP"
  },
  "settings": {
    "enabled": false,
    "instructions": "Be brief.",
    "model": "claude-opus-5-5",
    "environment_id": null,
    "guest_policy": { "type": "restrict" },
    "reply_mode": null
  },
  "sources": {
    "enabled": {
      "type": "slack_workspace",
      "slack_workspace_id": "slws_011CZkZnWa7xPc3uJfZe5LgT"
    },
    "instructions": [{ "type": "slack_default" }],
    "model": {
      "type": "slack_channel",
      "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX"
    },
    "environment_id": { "type": "default" },
    "guest_policy": { "type": "default" },
    "reply_mode": { "type": "default" }
  },
  "created_at": "2026-10-19T16:20:05Z",
  "updated_at": "2026-10-19T16:24:38Z"
}
```

不带该参数读取时，同一频道的 `settings` 中包含其 `model` 和五个 `null` 设置。在 `sources` 中，`model` 指向该频道，`instructions` 为空列表，其余四项为 `null`。

来源为以下之一：

| `type` | 含义 |
| ----- | ----- |
| `slack_channel` | 频道，在 `slack_channel_id` 中指明。 |
| `slack_workspace` | 工作区，在 `slack_workspace_id` 中指明。 |
| `slack_parent_channel` | 代码频道的父频道，在 `slack_channel_id` 中指明。代码频道是从另一个频道发起的频道。当父频道是同一工作区中的公共频道时，它位于该频道与工作区之间，且仅提供 `instructions` 和 `environment_id`。 |
| `slack_grid_channel` | 在其 Slack Enterprise Grid 的另一个工作区下设置的同一 Slack 频道，通过 `slack` 下的 Slack 自身 ID 指明。它仅提供 `enabled`：当频道及其工作区都未设置 `enabled` 时，该频道在 Grid 另一个工作区下存储的 `true` 生效。 |
| `slack_default` | 您组织的 Slack 默认值，没有 ID。 |
| `default` | 没有层级设置值，因此应用内置默认值。有关 `reply_mode` 的例外情况，请参阅[回复模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#reply-mode)。 |

`sources.instructions` 列出每个提供文本的层级，从最宽泛的开始，这也是它们的文本在 `settings.instructions` 中的顺序；若没有层级提供文本则为空。它说明谁的文本在前，而不说明某一层级的文本在何处结束：要获取某一层级自己的文本，请不带 `include_inherited` 读取该频道或工作区；对于 Slack 默认值，请在 claude.ai 中查看。指向频道或工作区的来源始终携带其 ID，且绝不为 `null`：在 `slack_channel_id` 或 `slack_workspace_id` 中为此 API 的 `id`，或者在 `slack_grid_channel` 上，像频道对象一样在 `slack` 下为 Slack 自身的 ID。

使用 `include_inherited=true` 时，如果某个层级无法读取，请求会以 `503` 失败，而不是在缺少该层级的情况下作答。

### 更改设置

[设置频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#set-up-a-channel)、[更新频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#update-a-channel)和[更新工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#update-a-workspace)都按相同规则接受 `settings` 对象：

* **您省略的设置保持不变。**`{"settings": {"enabled": false}}` 会关闭 Claude，其余设置保持原样。

* **您以 `null` 发送的设置会被清除**，因此该层级会重新继承它。例外是 [`reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`)](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#reply-mode)，它无法被清除。

* **全有或全无。**&#x5982;果请求中的任何值被拒绝，则请求中的任何设置都不会被存储。

* **可安全重复。**&#x6BCF;次更改都会使资源保持为第一次相同请求所留下的状态，因此没有端点接受 `Idempotency-Key`。未改变任何内容的请求不会写入任何内容，也不会记录活动源事件。

* **最后写入者获胜。**&#x6CA1;有请求接受前置条件。两个调用方各自读取资源后更改同一设置，会相互覆盖。

* **`409` 表示另一更改在您的请求运行期间与之重叠。**&#x8BF7;重新读取资源，如仍需要则重新发送更改。API 不会执行您的请求所要求的任何更改或删除，但有两个例外：

  * 设置请求可能已经设置了频道。
  * 在某些频道上，对 [`reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`)](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#reply-mode) 的更改可能已经生效。

更改频道上的 `guest_policy` 可能会结束该频道中正在运行的会话。这些会话在后台结束，响应不会等待其完成。

### 只读模式

**API / Terraform read-only mode（API / Terraform 只读模式）** 是组织所有者在 claude.ai 的 Claude Tag 设置中开启和关闭的一项设置。该名称描述的是 claude.ai 和 Slack，而不是此 API：无论该模式开启与否，此 API 的每个端点都以相同方式响应。没有端点读取或更改该模式。

此模式开启时，claude.ai 和 Slack 会拒绝个人进行的以下更改：

* 更改频道、工作区或 Slack 默认值上的 `enabled`、`instructions`、`model`、`environment_id` 或 `guest_policy`。有两个例外：

  * Slack 中的个人可以更改群组私信上的 `model` 或 `instructions`。
  * 个人可以将频道、工作区或 Slack 默认值置于自托管运行器池上，或将其从中移出。这会更改 `environment_id`。

* 在 claude.ai 的管理设置中设置频道。

* 移除频道，除非该频道包含此 API 不管理的配置。

* 添加已连接 Enterprise Grid 的工作区，或在 claude.ai 中断开工作区或 Grid。

* 将 Bundle 附加到频道、群组私信或工作区，从中分离 Bundle，或删除已附加到其中的 Bundle。个人仍可以对值班 Bundle 和[频道自己的 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#bundles) 进行这些更改。

* 编辑 Bundle 使其成为值班 Bundle，或编辑值班 Bundle 使其成为普通 Bundle。

密钥也无法进行其中某些更改，例如更改 Slack 默认值、断开工作区或将 Bundle 附加到群组私信。若要进行其中某项更改，所有者需先关闭该模式。

个人仍然可以执行以下操作：

* **更改频道上的 `reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`)。**&#x8BF7;参阅[回复模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#reply-mode)。
* **在 claude.ai 中创建 Bundle 或更改其包含的内容。**&#x6240;有者或 [Claude Tag 管理员](https://claude.com/docs/claude-tag/concepts/glossary#claude-tag-admin)可以执行此操作。可以编辑频道的人员也可以更改该频道自己的 Bundle。这包括 [Bundle 的指令](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#update-a-bundle)、[Bundle 代码仓库](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-repositories)和 [Bundle 插件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-plugins)。以较晚的更改为准。
* **以其他方式更改生效的 Bundle。**&#x4E2A;人可以设置在多个频道中应用某个 Bundle 的规则。个人还可以将 Bundle 附加到频道、群组私信或工作区以外的任何对象，或从中分离 Bundle。这些操作中的每一项，以及对值班 Bundle 或频道自己的 Bundle 的附加所做的任何更改，都可能改变 Claude 在某个频道中可以使用的 Bundle。
* **在频道中添加或使用 Claude。**&#x43;laude 的首次使用会设置尚未设置的频道或 Grid 工作区。在 Slack 中将 Claude 添加到频道也可能设置该频道，除非 Claude 在那里处于关闭状态。如果 Claude 无法确认是您组织的正式成员添加了它，即使 Claude 处于关闭状态，Slack Connect 频道也会被设置。该频道随后会存储值为 `restrict` 的 `guest_policy`。
* **在频道上保存该模式不涵盖的设置。**&#x8FD9;可能会设置尚未设置的频道。
* **连接新的工作区或 Grid，或更改不属于 `settings` 字段的 Claude Tag 设置。**&#x7EC4;织所有者可以执行这两项操作。
* **在 Slack 中删除频道或卸载 Claude 的 Slack 应用。**&#x5220;除频道会将其移除。卸载该应用会断开该工作区或 Grid。

此模式关闭时，个人和密钥会更改相同的设置、附加和分离相同的 Bundle。每次更改都会替换已存储的内容。如果您的流水线应成为设置和 Bundle 目标更改的主要来源，请组织所有者开启此模式。

当该模式关闭时，如果有人在 claude.ai 中再次设置某个频道，该频道的记录可能会被替换。此时该频道会获得新的 `id`，旧的 `id` 返回 `404`。这只会发生在同时满足以下两个条件的频道上：

* 它在设置时没有任何设置。例如，由 Claude 的首次使用设置、由有人在 Slack 中将 Claude 添加到其中而设置，或由此 API 在不带 `settings` 的情况下设置。
* 此后无人在其上存储设置或向其附加 Bundle。个人在 Slack 中选择的 `reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`) 不算在内，即使读取会返回它。

任何其他频道在被移除之前都保持其 `id`。

### 群组私信

Slack 群组私信的 ID 与频道格式相同，因此 Claude 在其中的使用会像频道一样设置它：它有 `id`，会被列出，可以读取。通过此 API 设置群组私信、更改其设置、向其附加 Bundle 以及移除它，都会返回 `400`，但对于已设置的群组私信，省略 `settings` 的设置请求会像读取一样以 `200` 返回它。允许从群组私信分离 Bundle。

## 示例工作流

### 仅在已批准的频道中开启 Claude

任何成员都可以邀请 Claude 加入公共频道。要仅在您已批准的地方开启 Claude：

1. 请组织所有者在 claude.ai 中通过**默认 Slack 访问权限**下的 **Enable Claude Tag in Slack** 开关在所有地方关闭 Claude，这会在您组织的 Slack 默认值上将 `enabled` 存储为 `false`。在此期间，[只读模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#read-only-mode)必须处于关闭状态。
2. 当您的审批系统批准某个频道时，使用 `"settings": {"enabled": true}` [设置该频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#set-up-a-channel)。该请求接受 Slack 自身的 ID，即使频道已设置也会返回它，因此可以安全重复。
3. 在同一次运行中，[附加该团队获批的 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#attach-a-bundle)，使频道的第一个会话就已拥有其工具。

### 将配置保存在版本控制中

1. 以 Slack 为每个频道显示的 ID 作为配置的键，并通过这些 ID [查找每个频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#find-a-channel-by-its-slack-ids)。
2. 不带 `include_inherited` 读取每个频道，并将其 `settings` 与您的存储库声明的内容进行比较。带上该参数会混入继承的值。
3. 只发送不同的设置，并为存储库不再声明的设置发送 `null`。[`reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`)](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#reply-mode) 无法被清除，因此除非您的存储库声明了某种模式，否则请省略它。
4. 请组织所有者开启[只读模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#read-only-mode)。这会阻止大多数对相同设置的手动更改。个人仍可以更改 `reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`)，并进行该章节允许的其他更改，例如将频道置于自托管运行器池上。

### 使用 Terraform 管理设置

[Terraform provider](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform) 通过 `anthropic_beta_claude_tag_*` [资源和数据源](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#terraform-resources-and-data-sources)将 Claude Tag 设置保存在配置中。它调用此 API 并为您发送 beta 标头，因此[此 API 中的设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#settings)、[速率限制](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#rate-limiting)和[错误响应](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#error-responses)同样适用。

为 provider 提供密钥和您组织的 ID：

* **密钥：**&#x5C06; `ANTHROPIC_API_KEY` 设置为具有 `read:claude_tag` 作用域的 Enterprise Admin API 密钥，若要应用更改还需 `write:claude_tag`（请参阅[作用域](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#scopes)）。
* **组织 ID：**&#x5728; provider 块中，将 `organization_id` 设置为您的 Claude Enterprise 组织的 ID。如果密钥属于其他组织，provider 会停止（请参阅[组织锁定](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#organization-pin)）。当该组织在 claude.ai 中处于活动状态时，[账户设置](https://claude.ai/settings/account)页面（**设置** > **账户**）会将该 ID 显示为 **Organization ID**（组织 ID）。

Claude Console 组织是另一个组织，因此同时管理两者的配置需要为每个组织各提供一个 provider 块（请参阅[多个身份](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#multiple-identities)）。

#### 管理频道

频道资源会设置频道，或接管已设置的频道。接管频道时，首次 apply 会清除该块中省略的已存储设置（请参阅[Terraform 会清除的内容](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#what-terraform-clears)）。此示例在一个频道上存储两项设置：

```hcl
resource "anthropic_beta_claude_tag_slack_channel" "incidents" {
  slack = {
    workspace_id = "T01ABCD2EFG"
    channel_id   = "C0123456789"
  }

  settings = {
    enabled = true

    instructions = <<-EOT
      Answer in the thread of the alert or report you're asked about.
      Lead with what's broken and who's affected, then the next step.
    EOT
  }
}
```

在 API 请求中为对象的设置（例如 `guest_policy`）在此处采用不同的形式。该资源在 [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs) 上的页面展示了这种形式。

#### Terraform 会清除的内容

`settings` 为必填项。当您在 `settings` 中省略 `enabled`、`instructions`、`model`、`environment_id` 或 `guest_policy` 时，Terraform 会清除该设置，因此频道或工作区会继承该设置（请参阅[存储值和继承值](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#stored-and-inherited-values)）。而 API 则会保持此类设置不变（请参阅[更改设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#changing-settings)）。`settings = {}` 会清除全部五项。

此规则有以下几个影响：

* **首次 apply 也会清除设置。**&#x5F53;资源接管频道或工作区时，其首次 apply 会清除这五项设置中被 `settings` 省略的每一项。规划会对此发出警告，但不会列出存储的值。
* **省略 `enabled` 可能会开启或关闭 Claude。**&#x5F53;没有层级设置 `enabled` 时，Claude 处于开启状态，因此清除存储的 `false` 可能会开启 Claude。若要保持 Claude 关闭，请设置 `enabled = false`。在更宽泛的层级存储了 `false` 的地方，清除存储的 `true` 可能会关闭 Claude。
* **下一次 apply 会还原在其他地方所做的更改。**&#x5B83;会撤销有人在 claude.ai 或 Slack 中对这些设置所做的更改。若要阻止大多数此类更改，请组织所有者开启[只读模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#read-only-mode)，该模式不会阻止 provider。若要改为保留对某项设置的更改，请在 `ignore_changes` 中指明它，例如 `lifecycle { ignore_changes = [settings.instructions] }`。`ignore_changes` 对首次 apply 无效。

<Warning>
  已清除的值无法恢复。若要在首次 apply 之前查看存储的值，请[导入频道或工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#import-a-channel-or-workspace)。
</Warning>

频道的 `reply_mode` 用于设置 Claude 如何参与该频道，当 `settings` 中省略它时，它会保持当前值。

如果频道或工作区存储了[受限池](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#settings)，请将 `environment_id` 设置为该池的 `ccpool_` ID。API 接受已存储的 ID，并拒绝更改或清除它的请求。会执行其中任一操作的 apply 将失败，且该资源的任何更改都不会被存储。这包括首次 apply 和 `settings = {}`。在组织所有者将频道或工作区移到此类池上之后，每次 apply 都会失败，直到 `environment_id` 指向该池。

#### 管理工作区

工作区资源管理一个 Slack 工作区。它不是管理 Claude Platform 工作区的 `anthropic_workspace`。只有已设置的工作区才有 ID，因此首次 apply 总是会接管该工作区。请在 `settings` 中写入您想保留的每项设置，或先[导入工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#import-a-channel-or-workspace)。

该资源接受工作区的 `slws_` ID。此示例在数据源上使用 `find_one_by`，通过 Slack 自身的 ID 查找该 ID。它会在该工作区中每个自身未存储 `enabled` 的频道中开启 Claude：

```hcl
data "anthropic_beta_claude_tag_slack_workspace" "main" {
  find_one_by = {
    slack_workspace_id = "T01ABCD2EFG"
  }
}

resource "anthropic_beta_claude_tag_slack_workspace" "main" {
  id = data.anthropic_beta_claude_tag_slack_workspace.main.id

  settings = {
    enabled = true
  }
}
```

销毁 `anthropic_beta_claude_tag_slack_workspace` 只会停止管理该工作区，工作区会保留其设置。若要清除这些设置，请在销毁资源之前 apply `settings = {}`。

#### 导入频道或工作区

若要管理已设置的频道并保留其存储的设置，请导入它：

1. 添加一个带有频道 `slch_` ID 的 `import` 块来代替资源块（请参阅[按 Slack ID 查找频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#find-a-channel-by-its-slack-ids)）：

   ```hcl
   import {
     to = anthropic_beta_claude_tag_slack_channel.incidents
     id = "slch_011CZkZmRt4vNq8sHbYw2KdX"
   }
   ```

2. 运行 `terraform plan -generate-config-out=channel.tf`。Terraform 会将包含存储设置的资源块写入 `channel.tf`。

3. 检查生成的块。

4. 运行 `terraform apply` 以导入该频道。之后您可以删除 `import` 块。

以相同方式使用工作区的 `slws_` ID 导入工作区（请参阅[列出工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#list-workspaces)）。

#### 停止管理或移除频道

若要停止管理某个频道并保留 Claude Tag 为其保存的所有内容，请将资源块替换为 `removed` 块：

```hcl
removed {
  from = anthropic_beta_claude_tag_slack_channel.incidents

  lifecycle {
    destroy = false
  }
}
```

或者，运行 `terraform state rm`，然后删除资源块。对该频道的 `anthropic_beta_claude_tag_bundle_target` 资源执行相同操作，因为销毁其中一个会分离其 Bundle。

而销毁频道资源会将该频道从 Claude Tag 中[移除](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#remove-a-channel)，因此该资源具有 “deletion protection”（删除保护）。其 `deletion_protection` 参数默认为 `true`，包括您导入的频道。当该参数在状态中为 `true` 时，以下每项操作的规划都会失败：

* 运行 `terraform destroy`
* 删除资源块
* 更改 `slack`，这会替换该资源

删除保护不会阻止 `removed` 块或 `terraform state rm`。provider 从状态而不是从您的配置中读取 `deletion_protection`。因此，一次 apply 无法同时关闭保护并移除频道。有关删除保护涵盖的其他内容，请参阅[删除保护](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#deletion-protection)。

当 Claude 在频道中开启时，API 通常会拒绝移除该频道（请参阅[移除频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#remove-a-channel)）。若要查看 Claude 是否开启，请使用 `include_inherited = true` 从该频道的数据源读取 `settings.enabled`。

对于包含其不管理的配置（例如受限运行器池）的频道，API 始终会拒绝移除。该拒绝是不带 `error_code` 的 `400`，关闭 Claude 也无济于事。请改为停止管理此类频道，并请组织所有者在 claude.ai 中移除它。

移除并不能让 Claude 远离该频道，因为它也会删除存储的 `enabled = false`。若要保持 Claude 关闭，请保留该资源并设置 `enabled = false`。

<Warning>
  在关闭保护的情况下，销毁资源、删除其块或更改 `slack` 都会移除该频道，即使是您的配置所接管的频道。移除会删除该频道的会话、记忆以及[移除频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#remove-a-channel)中列出的其余内容。此操作无法撤销。
</Warning>

若要移除频道，请按以下步骤操作：

1. 设置 `deletion_protection = false`。如果 Claude 在该频道中开启，还要在 `settings` 中设置 `enabled = false`。
2. 运行 `terraform apply`。
3. 删除资源块，然后再次运行 `terraform apply`。

若要替换频道，请在第 3 步中更改 `slack`，而不是删除该块。该 apply 会移除旧频道，其会话和记忆都不会转移到新频道。如果新频道已设置，该 apply 会接管它。之后，设置 `deletion_protection = true` 以及新频道所需的 `enabled` 值，并第三次运行 `terraform apply`。

#### Terraform 资源和数据源

该 provider 有三种 Claude Tag 资源。有关每种资源的参数和属性，请参阅其在 [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs) 上的页面。

| 资源 | 管理内容 |
| ----- | ----- |
| `anthropic_beta_claude_tag_slack_channel` | 一个频道：设置它、其设置以及移除它。 |
| `anthropic_beta_claude_tag_slack_workspace` | 一个工作区的设置。 |
| `anthropic_beta_claude_tag_bundle_target` | Bundle 到频道或工作区的附加。销毁它会分离该 Bundle。 |

数据源成对出现。一个读取单个对象，另一个读取列表。频道数据源上的 `find_one_by` 通过 Slack 的 ID 查找频道的 `slch_` ID，就像工作区示例对工作区所做的那样。若要读取在频道或工作区中生效的内容，请在其数据源中添加 `include_inherited = true`。

| 数据源 | 读取内容 |
| ----- | ----- |
| `anthropic_beta_claude_tag_slack_channel`、`anthropic_beta_claude_tag_slack_channels` | 一个频道，或某个工作区中已设置的频道。 |
| `anthropic_beta_claude_tag_slack_workspace`、`anthropic_beta_claude_tag_slack_workspaces` | 一个工作区，或您已设置的工作区。 |
| `anthropic_beta_claude_tag_bundle`、`anthropic_beta_claude_tag_bundles` | 一个 Bundle，或您组织的 Bundle。 |
| `anthropic_beta_claude_tag_bundle_target`、`anthropic_beta_claude_tag_bundle_targets` | 一个附加项，或某个 Bundle 所附加到的位置。 |

### 审计所有地方生效的设置

1. [列出您的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#list-workspaces)，然后[列出每个工作区的频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#list-channels)，两者都使用 `include_inherited=true`，使每一项都包含在其中生效的内容。如果您的组织连接了 Enterprise Grid，还要列出存储在 Grid 自身 Slack ID 下的频道。请参阅[已设置的频道和工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#set-up-channels-and-workspaces)。
2. 标记您的策略所禁止的情况，例如 `enabled` 为 `true` 但没有存档审批的频道，或 `guest_policy` 为 `allow` 的频道。
3. [列出您的 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#list-bundles)，然后列出[每个 Bundle 的目标](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#list-a-bundles-targets)，以查看对敏感系统的访问附加在何处。只会列出附加到频道和工作区的记录，不包括**默认 Slack 访问权限**或规则。

## Slack 频道

频道对象描述一个 Slack 频道：

| 字段 | 描述 |
| ----- | ----- |
| `type` | `slack_channel`。 |
| `id` | 前缀为 `slch_`。请参阅 [ID](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#ids)。 |
| `slack` | Slack 自身的 ID：`workspace_id` 为频道所在的工作区，`channel_id` 为频道。 |
| `settings` | 频道本身存储的内容，或者在使用 `include_inherited=true` 时，在其中生效的内容。始终存在，包含全部六项[频道设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#settings)；未设置的为 `null`。请参阅[存储值和继承值](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#stored-and-inherited-values)。 |
| `sources` | 每项设置对应 `settings` 中的值所来自的层级。始终存在。 |
| `created_at` | 频道被设置的时间。 |
| `updated_at` | Claude Tag 对该频道的记录最后一次变更的时间。每次设置发生变化时它都会更新，无论是在此处、在 claude.ai 中还是在 Slack 中，也可能因此处任何响应都未显示的变化而更新。个人在跨 Enterprise Grid 的多个工作区共享的频道上对 `reply_mode` 所做的更改可能不会使其更新。请将较新的值视为重新读取频道的理由，而不是设置已变化的证据。附加或分离 Bundle 本身不会使其更新。 |

不是有效 `slch_` 标识符的 `id` 会返回 `400`。有效但不指向您组织任何频道的 `id` 会返回 `404`。

### 设置频道

`POST /v1/organizations/claude_tag/slack_channels` 设置一个 Slack 频道并返回它。`slack.workspace_id` 和 `slack.channel_id` 为必填项，且是 Slack 自身的 ID。`settings` 为可选项，遵循[更改设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#changing-settings)。如果频道已设置，请求会返回现有频道并应用 `settings`；两种情况下响应均为 `200`。需要 `write:claude_tag` 作用域。

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{
      "slack": {"workspace_id": "T01ABCD2EFG", "channel_id": "C05HJKL6MNP"},
      "settings": {"instructions": "Answer in the language of the question."}
    }'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-channels create \
    --slack '{workspace_id: T01ABCD2EFG, channel_id: C05HJKL6MNP}' \
    --settings '{instructions: "Answer in the language of the question."}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  channel = client.beta.organization.claude_tag.slack_channels.create(
      slack={"workspace_id": "T01ABCD2EFG", "channel_id": "C05HJKL6MNP"},
      settings={"instructions": "Answer in the language of the question."},
  )

  print(channel.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const channel = await client.beta.organization.claudeTag.slackChannels.create({
    slack: { workspace_id: "T01ABCD2EFG", channel_id: "C05HJKL6MNP" },
    settings: { instructions: "Answer in the language of the question." }
  });

  console.log(channel.id);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var channel = await client.Beta.Organization.ClaudeTag.SlackChannels.Create(
      new()
      {
          Slack = new() { WorkspaceID = "T01ABCD2EFG", ChannelID = "C05HJKL6MNP" },
          Settings = new() { Instructions = "Answer in the language of the question." },
      }
  );

  Console.WriteLine(channel.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  channel, err := client.Beta.Organization.ClaudeTag.SlackChannels.New(
  	context.Background(),
  	anthropic.BetaOrganizationClaudeTagSlackChannelNewParams{
  		Slack: anthropic.BetaClaudeTagSlackChannelIdentifiersParam{
  			WorkspaceID: "T01ABCD2EFG",
  			ChannelID:   "C05HJKL6MNP",
  		},
  		Settings: anthropic.BetaClaudeTagSettingsCreateParam{
  			Instructions: anthropic.String("Answer in the language of the question."),
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(channel.ID)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.BetaClaudeTagSettingsCreate;
  import com.anthropic.models.beta.organization.claudetag.BetaClaudeTagSlackChannelIdentifiers;
  import com.anthropic.models.beta.organization.claudetag.slackchannels.SlackChannelCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = SlackChannelCreateParams.builder()
          .slack(BetaClaudeTagSlackChannelIdentifiers.builder()
              .workspaceId("T01ABCD2EFG")
              .channelId("C05HJKL6MNP")
              .build())
          .settings(BetaClaudeTagSettingsCreate.builder()
              .instructions("Answer in the language of the question.")
              .build())
          .build();
      var channel = client.beta().organization().claudeTag().slackChannels().create(params);

      IO.println(channel.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $channel = $client->beta->organization->claudeTag->slackChannels->create(
      slack: ['workspaceID' => 'T01ABCD2EFG', 'channelID' => 'C05HJKL6MNP'],
      settings: ['instructions' => 'Answer in the language of the question.'],
  );

  echo "{$channel->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  channel = client.beta.organization.claude_tag.slack_channels.create(
    slack: {workspace_id: "T01ABCD2EFG", channel_id: "C05HJKL6MNP"},
    settings: {instructions: "Answer in the language of the question."}
  )

  puts channel.id
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let slack = BetaClaudeTagSlackChannelIdentifiers::builder()
      .workspace_id("T01ABCD2EFG")
      .channel_id("C05HJKL6MNP")
      .build();
  let settings =
      BetaClaudeTagSettingsCreate::new().instructions("Answer in the language of the question.");
  let params = SlackChannelCreateParams::new(slack).settings(settings);
  let channel = client
      .beta()
      .organization()
      .claude_tag()
      .slack_channels()
      .create(params)
      .await?;

  println!("{}", channel.id);
  ```
</CodeGroup>

```json Response
{
  "type": "slack_channel",
  "id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
  "slack": {
    "workspace_id": "T01ABCD2EFG",
    "channel_id": "C05HJKL6MNP"
  },
  "settings": {
    "enabled": null,
    "instructions": "Answer in the language of the question.",
    "model": null,
    "environment_id": null,
    "guest_policy": null,
    "reply_mode": null
  },
  "sources": {
    "enabled": null,
    "instructions": [
      {
        "type": "slack_channel",
        "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX"
      }
    ],
    "model": null,
    "environment_id": null,
    "guest_policy": null,
    "reply_mode": null
  },
  "created_at": "2026-10-19T16:20:05Z",
  "updated_at": "2026-10-19T16:20:05Z"
}
```

在设置频道之前，Claude 的 Slack 应用会向 Slack 确认该频道在该工作区中、未被归档且对应用可见。未通过该检查的频道会返回 `404`，未安装 Claude 的 Slack 应用的工作区也会返回 `404`。对于您的组织通过 Enterprise Grid 拥有的工作区，该应用必须安装在 Grid 上。

设置频道和应用 `settings` 是两个步骤。此请求可能会设置频道，随后以 `400`、`404` 或 `409` 拒绝 `settings`。此时响应即为该拒绝，频道保持已设置状态且不存储任何内容。在 `409` 之后，有两个例外：

* 重叠的更改可能已移除或替换了该频道。
* 在某些频道上，对 [`reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`)](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#reply-mode) 的更改可能已经生效。

该拒绝带有以 `slack_channel_set_up_` 开头的 `error_code`，并在 `error.details.slack_channel_id` 中包含新频道的 `id`（请参阅[错误响应](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#error-responses)）。在 `400` 或 `404` 之后，请更正 `settings` 并通过[频道更新](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#update-a-channel)发送到该 `id`，或再次发送更正后的设置请求。在 `409` 之后，如仍需要，请再次发送设置请求。

如果频道之前已设置，被拒绝的 `settings` 会返回与[频道更新](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#update-a-channel)相同的错误。频道保留其存储的内容，但在 `409` 之后，`reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`) 存在相同的例外。

两种情况下的 `500` 或 `503` 都不带 `error_code`，也不说明频道是否已设置或 `settings` 是否已存储。请再次发送设置请求。

### 列出频道

`GET /v1/organizations/claude_tag/slack_channels` 列出某个工作区中已设置的频道，按 `created_at` 从新到旧排序。`slack_workspace_id` 为必填项，是 Slack 自身的工作区 ID。添加 `include_inherited=true` 可使每个频道包含在其中生效的内容（请参阅[存储值和继承值](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#stored-and-inherited-values)）。一个页面可能包含少于 `limit` 个频道，甚至没有频道，而 `next_page` 仍被设置，因此请持续请求页面直到 `next_page` 为 `null`（请参阅[分页](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#pagination)）。需要 `read:claude_tag` 作用域。

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels?slack_workspace_id=T01ABCD2EFG" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-channels list --slack-workspace-id T01ABCD2EFG
  ```

  ```python Python
  client = anthropic.Anthropic()

  channels = client.beta.organization.claude_tag.slack_channels.list(
      slack_workspace_id="T01ABCD2EFG"
  )

  # 根据需要自动获取更多页面。
  for channel in channels:
      print(f"{channel.id}: {channel.slack.channel_id}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const channels = await client.beta.organization.claudeTag.slackChannels.list({
    slack_workspace_id: "T01ABCD2EFG"
  });

  for await (const channel of channels) {
    console.log(`${channel.id}: ${channel.slack.channel_id}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.Organization.ClaudeTag.SlackChannels.List(
      new() { SlackWorkspaceID = "T01ABCD2EFG" }
  );

  await foreach (var channel in page.Paginate())
  {
      Console.WriteLine($"{channel.ID}: {channel.Slack.ChannelID}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  channels := client.Beta.Organization.ClaudeTag.SlackChannels.ListAutoPaging(
  	context.Background(),
  	anthropic.BetaOrganizationClaudeTagSlackChannelListParams{
  		SlackWorkspaceID: "T01ABCD2EFG",
  	},
  )

  for channels.Next() {
  	channel := channels.Current()
  	fmt.Printf("%s: %s\n", channel.ID, channel.Slack.ChannelID)
  }
  if err := channels.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.slackchannels.SlackChannelListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = SlackChannelListParams.builder()
          .slackWorkspaceId("T01ABCD2EFG")
          .build();
      var channels = client.beta().organization().claudeTag().slackChannels().list(params);

      for (var channel : channels.autoPager()) {
          IO.println(channel.id() + ": " + channel.slack().channelId());
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $channels = $client->beta->organization->claudeTag->slackChannels->list(
      slackWorkspaceID: 'T01ABCD2EFG',
  );

  // 仅限当前页；如需下一页，请使用 page: $channels->nextPage 再次调用 list()。
  foreach ($channels->getItems() as $channel) {
      echo "{$channel->id}: {$channel->slack->channelID}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  page = client.beta.organization.claude_tag.slack_channels.list(slack_workspace_id: "T01ABCD2EFG")

  page.auto_paging_each do |channel|
    puts "#{channel.id}: #{channel.slack.channel_id}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = SlackChannelListParams::new("T01ABCD2EFG");
  let mut channels = client
      .beta()
      .organization()
      .claude_tag()
      .slack_channels()
      .list(params)
      .auto_pager();

  // 根据需要自动获取更多页面。
  while let Some(channel) = channels.try_next().await? {
      println!("{}: {}", channel.id, channel.slack.channel_id);
  }
  ```
</CodeGroup>

响应为 `{"data": [...], "next_page": ...}`，其中每一项都是一个频道对象。指向您组织不拥有的工作区的 `slack_workspace_id` 会返回 `404`；指向您组织仅通过 Enterprise Grid 拥有的工作区的也会返回 `404`，直到该工作区被设置（请参阅[已设置的频道和工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#set-up-channels-and-workspaces)）。

### 按 Slack ID 查找频道

添加 `slack_channel_id`（Slack 自身的频道 ID）可查找单个频道。`data` 包含该频道，如果频道未设置则为空。在尚未设置且您的组织仅通过 Enterprise Grid 拥有的工作区中，未设置的频道会改为返回 `404`。查找不分页：它会忽略 `page` 以及 1 到 100 之间的任何 `limit`（超出该范围的 `limit` 仍返回 `400`），其 `next_page` 为 `null`。这就是查找频道 `id` 的方法。

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels?slack_workspace_id=T01ABCD2EFG&slack_channel_id=C05HJKL6MNP" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-channels list \
    --slack-workspace-id T01ABCD2EFG \
    --slack-channel-id C05HJKL6MNP
  ```

  ```python Python
  client = anthropic.Anthropic()

  page = client.beta.organization.claude_tag.slack_channels.list(
      slack_workspace_id="T01ABCD2EFG",
      slack_channel_id="C05HJKL6MNP",
  )

  for channel in page.data:
      print(channel.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const page = await client.beta.organization.claudeTag.slackChannels.list({
    slack_workspace_id: "T01ABCD2EFG",
    slack_channel_id: "C05HJKL6MNP"
  });

  for (const channel of page.data) {
    console.log(channel.id);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.Organization.ClaudeTag.SlackChannels.List(
      new() { SlackWorkspaceID = "T01ABCD2EFG", SlackChannelID = "C05HJKL6MNP" }
  );

  foreach (var channel in page.Items)
  {
      Console.WriteLine(channel.ID);
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  page, err := client.Beta.Organization.ClaudeTag.SlackChannels.List(
  	context.Background(),
  	anthropic.BetaOrganizationClaudeTagSlackChannelListParams{
  		SlackWorkspaceID: "T01ABCD2EFG",
  		SlackChannelID:   anthropic.String("C05HJKL6MNP"),
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for _, channel := range page.Data {
  	fmt.Println(channel.ID)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.slackchannels.SlackChannelListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = SlackChannelListParams.builder()
          .slackWorkspaceId("T01ABCD2EFG")
          .slackChannelId("C05HJKL6MNP")
          .build();
      var page = client.beta().organization().claudeTag().slackChannels().list(params);

      for (var channel : page.items()) {
          IO.println(channel.id());
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $channels = $client->beta->organization->claudeTag->slackChannels->list(
      slackWorkspaceID: 'T01ABCD2EFG',
      slackChannelID: 'C05HJKL6MNP',
  );

  foreach ($channels->getItems() as $channel) {
      echo "{$channel->id}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  page = client.beta.organization.claude_tag.slack_channels.list(
    slack_workspace_id: "T01ABCD2EFG",
    slack_channel_id: "C05HJKL6MNP"
  )

  page.data&.each do |channel|
    puts channel.id
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = SlackChannelListParams::new("T01ABCD2EFG").slack_channel_id("C05HJKL6MNP");
  let page = client
      .beta()
      .organization()
      .claude_tag()
      .slack_channels()
      .list(params)
      .await?;

  for channel in page {
      println!("{}", channel.id);
  }
  ```
</CodeGroup>

将 `slch_` ID 作为 `slack_channel_id` 传递会返回 `400`。

### 获取频道

`GET /v1/organizations/claude_tag/slack_channels/{id}` 返回频道对象，其中包含频道存储的内容。若要改为读取在其中生效的内容，请参阅[读取频道中生效的内容](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#read-what-applies-in-a-channel)。需要 `read:claude_tag` 作用域。

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels/slch_011CZkZmRt4vNq8sHbYw2KdX" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-channels retrieve \
    --id slch_011CZkZmRt4vNq8sHbYw2KdX
  ```

  ```python Python
  client = anthropic.Anthropic()

  channel = client.beta.organization.claude_tag.slack_channels.retrieve(
      "slch_011CZkZmRt4vNq8sHbYw2KdX"
  )

  print(channel.settings.enabled)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const channel = await client.beta.organization.claudeTag.slackChannels.retrieve(
    "slch_011CZkZmRt4vNq8sHbYw2KdX"
  );

  console.log(channel.settings.enabled);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var channel = await client.Beta.Organization.ClaudeTag.SlackChannels.Retrieve(
      "slch_011CZkZmRt4vNq8sHbYw2KdX"
  );

  Console.WriteLine(channel.Settings.Enabled);
  ```

  ```go Go
  client := anthropic.NewClient()

  channel, err := client.Beta.Organization.ClaudeTag.SlackChannels.Get(
  	context.Background(),
  	"slch_011CZkZmRt4vNq8sHbYw2KdX",
  	anthropic.BetaOrganizationClaudeTagSlackChannelGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(channel.Settings.Enabled)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var channel = client.beta().organization().claudeTag().slackChannels()
      .retrieve("slch_011CZkZmRt4vNq8sHbYw2KdX");

  IO.println(channel.settings().enabled().orElse(null));
  ```

  ```php PHP
  $client = new Client();

  $channel = $client->beta->organization->claudeTag->slackChannels->retrieve(
      id: 'slch_011CZkZmRt4vNq8sHbYw2KdX',
  );

  echo json_encode($channel->settings->enabled) . "\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  channel_id = "slch_011CZkZmRt4vNq8sHbYw2KdX"
  channel = client.beta.organization.claude_tag.slack_channels.retrieve(channel_id)

  puts channel.settings.enabled
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let channel = client
      .beta()
      .organization()
      .claude_tag()
      .slack_channels()
      .retrieve("slch_011CZkZmRt4vNq8sHbYw2KdX")
      .await?;

  println!("{:?}", channel.settings.enabled);
  ```
</CodeGroup>

### 读取频道中生效的内容

带有 `include_inherited=true` 的同一请求会返回频道对象，其中 `settings` 包含频道中生效的内容，`sources` 说明每个值的来源。[存储值和继承值](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#stored-and-inherited-values)展示了完整的响应；其中 `enabled` 和 `guest_policy` 永远不会为 `null`。如果某个层级无法读取，请求会以 `503` 失败，而不是在缺少该层级的情况下作答。需要 `read:claude_tag` 作用域。

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels/slch_011CZkZmRt4vNq8sHbYw2KdX?include_inherited=true" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-channels retrieve \
    --id slch_011CZkZmRt4vNq8sHbYw2KdX \
    --include-inherited
  ```

  ```python Python
  client = anthropic.Anthropic()

  channel = client.beta.organization.claude_tag.slack_channels.retrieve(
      "slch_011CZkZmRt4vNq8sHbYw2KdX",
      include_inherited=True,
  )

  print(channel.settings.instructions)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const channel = await client.beta.organization.claudeTag.slackChannels.retrieve(
    "slch_011CZkZmRt4vNq8sHbYw2KdX",
    { include_inherited: true }
  );

  console.log(channel.settings.instructions);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var channel = await client.Beta.Organization.ClaudeTag.SlackChannels.Retrieve(
      "slch_011CZkZmRt4vNq8sHbYw2KdX",
      new() { IncludeInherited = true }
  );

  Console.WriteLine(channel.Settings.Instructions);
  ```

  ```go Go
  client := anthropic.NewClient()

  channel, err := client.Beta.Organization.ClaudeTag.SlackChannels.Get(
  	context.Background(),
  	"slch_011CZkZmRt4vNq8sHbYw2KdX",
  	anthropic.BetaOrganizationClaudeTagSlackChannelGetParams{
  		IncludeInherited: anthropic.Bool(true),
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(channel.Settings.Instructions)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.slackchannels.SlackChannelRetrieveParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = SlackChannelRetrieveParams.builder()
          .includeInherited(true)
          .build();
      var channel = client.beta().organization().claudeTag().slackChannels()
          .retrieve("slch_011CZkZmRt4vNq8sHbYw2KdX", params);

      IO.println(channel.settings().instructions().orElse(null));
  }
  ```

  ```php PHP
  $client = new Client();

  $channel = $client->beta->organization->claudeTag->slackChannels->retrieve(
      id: 'slch_011CZkZmRt4vNq8sHbYw2KdX',
      includeInherited: true,
  );

  echo "{$channel->settings->instructions}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  channel_id = "slch_011CZkZmRt4vNq8sHbYw2KdX"
  channel = client.beta.organization.claude_tag.slack_channels.retrieve(channel_id, include_inherited: true)

  puts channel.settings.instructions
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params =
      SlackChannelRetrieveParams::new("slch_011CZkZmRt4vNq8sHbYw2KdX").include_inherited(true);
  let channel = client
      .beta()
      .organization()
      .claude_tag()
      .slack_channels()
      .retrieve(params)
      .await?;

  println!(
      "{}",
      channel.settings.instructions.as_deref().unwrap_or("none")
  );
  ```
</CodeGroup>

### 更新频道

`POST /v1/organizations/claude_tag/slack_channels/{id}` 更改频道的设置并返回频道对象。`settings` 为必填项，并遵循[更改设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#changing-settings)中的规则。需要 `write:claude_tag` 作用域。

在一个频道中关闭 Claude，并保持其他设置不变：

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels/slch_011CZkZmRt4vNq8sHbYw2KdX" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{"settings": {"enabled": false}}'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-channels update \
    --id slch_011CZkZmRt4vNq8sHbYw2KdX \
    --settings '{enabled: false}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  channel = client.beta.organization.claude_tag.slack_channels.update(
      "slch_011CZkZmRt4vNq8sHbYw2KdX",
      settings={"enabled": False},
  )

  print(channel.settings.enabled)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const channel = await client.beta.organization.claudeTag.slackChannels.update(
    "slch_011CZkZmRt4vNq8sHbYw2KdX",
    { settings: { enabled: false } }
  );

  console.log(channel.settings.enabled);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var channel = await client.Beta.Organization.ClaudeTag.SlackChannels.Update(
      "slch_011CZkZmRt4vNq8sHbYw2KdX",
      new() { Settings = new() { Enabled = false } }
  );

  Console.WriteLine(channel.Settings.Enabled);
  ```

  ```go Go
  client := anthropic.NewClient()

  channel, err := client.Beta.Organization.ClaudeTag.SlackChannels.Update(
  	context.Background(),
  	"slch_011CZkZmRt4vNq8sHbYw2KdX",
  	anthropic.BetaOrganizationClaudeTagSlackChannelUpdateParams{
  		Settings: anthropic.BetaClaudeTagSettingsUpdateParam{
  			Enabled: anthropic.Bool(false),
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(channel.Settings.Enabled)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.BetaClaudeTagSettingsUpdate;
  import com.anthropic.models.beta.organization.claudetag.slackchannels.SlackChannelUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = SlackChannelUpdateParams.builder()
          .settings(BetaClaudeTagSettingsUpdate.builder()
              .enabled(false)
              .build())
          .build();
      var channel = client.beta().organization().claudeTag().slackChannels()
          .update("slch_011CZkZmRt4vNq8sHbYw2KdX", params);

      IO.println(channel.settings().enabled().orElse(null));
  }
  ```

  ```php PHP
  $client = new Client();

  $channel = $client->beta->organization->claudeTag->slackChannels->update(
      id: 'slch_011CZkZmRt4vNq8sHbYw2KdX',
      settings: ['enabled' => false],
  );

  echo json_encode($channel->settings->enabled) . "\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  channel_id = "slch_011CZkZmRt4vNq8sHbYw2KdX"
  channel = client.beta.organization.claude_tag.slack_channels.update(
    channel_id,
    settings: {enabled: false}
  )

  puts channel.settings.enabled
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = SlackChannelUpdateParams::builder()
      .id("slch_011CZkZmRt4vNq8sHbYw2KdX")
      .settings(BetaClaudeTagSettingsUpdate::new().enabled(false))
      .build();
  let channel = client
      .beta()
      .organization()
      .claude_tag()
      .slack_channels()
      .update(params)
      .await?;

  if let Some(enabled) = channel.settings.enabled {
      println!("{enabled}");
  }
  ```
</CodeGroup>

清除频道的指令，使只有继承的指令生效：

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels/slch_011CZkZmRt4vNq8sHbYw2KdX" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{"settings": {"instructions": null}}'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-channels update \
    --id slch_011CZkZmRt4vNq8sHbYw2KdX \
    --settings '{instructions: null}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  channel = client.beta.organization.claude_tag.slack_channels.update(
      "slch_011CZkZmRt4vNq8sHbYw2KdX",
      settings={"instructions": None},
  )

  print(channel.settings.instructions)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const channel = await client.beta.organization.claudeTag.slackChannels.update(
    "slch_011CZkZmRt4vNq8sHbYw2KdX",
    { settings: { instructions: null } }
  );

  console.log(channel.settings.instructions);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var channel = await client.Beta.Organization.ClaudeTag.SlackChannels.Update(
      "slch_011CZkZmRt4vNq8sHbYw2KdX",
      new() { Settings = new() { Instructions = null } }
  );

  Console.WriteLine(channel.Settings.Instructions);
  ```

  ```go Go
  client := anthropic.NewClient()

  channel, err := client.Beta.Organization.ClaudeTag.SlackChannels.Update(
  	context.Background(),
  	"slch_011CZkZmRt4vNq8sHbYw2KdX",
  	anthropic.BetaOrganizationClaudeTagSlackChannelUpdateParams{
  		Settings: anthropic.BetaClaudeTagSettingsUpdateParam{
  			Instructions: param.Null[string](),
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(channel.Settings.Instructions)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.BetaClaudeTagSettingsUpdate;
  import com.anthropic.models.beta.organization.claudetag.slackchannels.SlackChannelUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = SlackChannelUpdateParams.builder()
          .settings(BetaClaudeTagSettingsUpdate.builder()
              .instructions(Optional.empty())
              .build())
          .build();
      var channel = client.beta().organization().claudeTag().slackChannels()
          .update("slch_011CZkZmRt4vNq8sHbYw2KdX", params);

      IO.println(channel.settings().instructions().orElse(null));
  }
  ```

  ```php PHP
  use Anthropic\Beta\Organization\ClaudeTag\ClaudeTagSettingsUpdate;
  // ...

  $client = new Client();

  // update() 会丢弃数组中的 null 值，因此需构建 settings 对象以发送 null。
  $channel = $client->beta->organization->claudeTag->slackChannels->update(
      id: 'slch_011CZkZmRt4vNq8sHbYw2KdX',
      settings: (new ClaudeTagSettingsUpdate())->withInstructions(null),
  );

  echo "{$channel->settings->instructions}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  channel_id = "slch_011CZkZmRt4vNq8sHbYw2KdX"
  channel = client.beta.organization.claude_tag.slack_channels.update(
    channel_id,
    settings: {instructions: nil}
  )

  puts channel.settings.instructions
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = SlackChannelUpdateParams::builder()
      .id("slch_011CZkZmRt4vNq8sHbYw2KdX")
      .settings(BetaClaudeTagSettingsUpdate::new().instructions(Nullable::Null))
      .build();
  let channel = client
      .beta()
      .organization()
      .claude_tag()
      .slack_channels()
      .update(params)
      .await?;

  println!("{:?}", channel.settings.instructions);
  ```
</CodeGroup>

### 移除频道

`DELETE /v1/organizations/claude_tag/slack_channels/{id}` 将频道从 Claude Tag 中移除。它与组织所有者在 claude.ai 中执行的移除操作相同，效果也相同。它不会删除、归档或更改 Slack 中的频道，也不会影响其中的任何消息。需要 `write:claude_tag` 作用域。

<Warning>
  移除操作无法撤销。它会删除 Claude Tag 为该频道保存的内容：

  * 其存储的设置及其 Bundle 目标
  * 其会话及会话记录，包括正在运行的会话
  * 其记忆，即 Claude 在不同会话之间保留的关于该频道的信息
  * 其例程以及从中发布的 artifacts
</Warning>

**只有在频道中 Claude 处于关闭状态时才能移除该频道。**&#x5F53; `enabled` 对该频道解析为 `true`（如[读取频道中生效的内容](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#read-what-applies-in-a-channel)所返回的那样）时，请求会返回 `400`，并带有 `error_code: "slack_channel_enabled"`。请先在频道上将 `enabled` 设置为 `false`，然后再次发送请求。唯一的例外是具有[受限合规配置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#error-responses)的组织：它无法进行该更改，因此即使 Claude 在频道中开启，其请求也会移除该频道。如果此检查所需的某个层级无法读取，请求会返回 `503` 且不移除任何内容。

该检查用于防止误删正在使用的频道。它不会在之后阻止 Claude 进入该频道。移除会删除频道自身的设置，包括值为 `false` 的 `enabled`，因此此后只有频道继承的内容决定 Claude 是否在其中开启。如果继承的内容开启了 Claude，Claude 会在下次被提及时再次在该频道中回答，而这次使用会重新设置该频道：新的 `id`、没有自己的设置，也没有被移除频道的任何记忆。

* 若要让 Claude 远离某个频道，请保持该频道的设置状态并将 `enabled` 设为 `false`，而不是移除它；或者确保它将继承的内容（移除操作不会触及这些内容）使 Claude 保持关闭。
* 若要保留频道的会话和记忆并移除其存储的内容，请改为清除每项设置并分离每个 Bundle。请省略无法被清除的 [`reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`)](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#reply-mode)，使频道保留其回复模式。

有两类频道无论 Claude 在其中开启还是关闭，都完全无法在此处移除，会返回不带 `error_code` 的 `400`：[群组私信](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#group-direct-messages)，以及包含此 API 不管理的配置（例如受限运行器池或仅 claude.ai 拥有的设置）的频道。这些检查在检查 `enabled` 之前进行，因此关闭 Claude 无济于事；第二类频道由组织所有者在 claude.ai 中移除。

<CodeGroup>
  ```bash cURL
  curl -X DELETE "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels/slch_011CZkZmRt4vNq8sHbYw2KdX" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-channels delete \
    --id slch_011CZkZmRt4vNq8sHbYw2KdX
  ```

  ```python Python
  client = anthropic.Anthropic()

  deleted_channel = client.beta.organization.claude_tag.slack_channels.delete(
      "slch_011CZkZmRt4vNq8sHbYw2KdX"
  )

  print(deleted_channel.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const deletedChannel = await client.beta.organization.claudeTag.slackChannels.delete(
    "slch_011CZkZmRt4vNq8sHbYw2KdX"
  );

  console.log(deletedChannel.id);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var deletedChannel = await client.Beta.Organization.ClaudeTag.SlackChannels.Delete(
      "slch_011CZkZmRt4vNq8sHbYw2KdX"
  );

  Console.WriteLine(deletedChannel.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  deletedChannel, err := client.Beta.Organization.ClaudeTag.SlackChannels.Delete(
  	context.Background(),
  	"slch_011CZkZmRt4vNq8sHbYw2KdX",
  	anthropic.BetaOrganizationClaudeTagSlackChannelDeleteParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(deletedChannel.ID)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var deletedChannel = client.beta().organization().claudeTag().slackChannels()
      .delete("slch_011CZkZmRt4vNq8sHbYw2KdX");

  IO.println(deletedChannel.id());
  ```

  ```php PHP
  $client = new Client();

  $deletedChannel = $client->beta->organization->claudeTag->slackChannels->delete(
      id: 'slch_011CZkZmRt4vNq8sHbYw2KdX',
  );

  echo "{$deletedChannel->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  channel_id = "slch_011CZkZmRt4vNq8sHbYw2KdX"
  deleted_channel = client.beta.organization.claude_tag.slack_channels.delete(channel_id)

  puts deleted_channel.id
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let deleted_channel = client
      .beta()
      .organization()
      .claude_tag()
      .slack_channels()
      .delete("slch_011CZkZmRt4vNq8sHbYw2KdX")
      .await?;

  println!("{}", deleted_channel.id);
  ```
</CodeGroup>

```json Response
{
  "type": "slack_channel_deleted",
  "id": "slch_011CZkZmRt4vNq8sHbYw2KdX"
}
```

请求返回后，该 `id` 立即返回 `404`，其余内容在后台删除。重复移除会返回 `404`，因此如果您在 `503` 之后重新发送移除请求，随后的 `404` 表示该频道已被移除。

## Slack 工作区

工作区对象描述一个 Slack 工作区。它具有与[频道对象](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#slack-channels)相同的字段，只是 `type` 为 `slack_workspace`，`id` 前缀为 `slws_`，`slack` 仅包含 `workspace_id`。[快速入门](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#quick-start)的响应展示了一个完整的工作区对象。使用 `include_inherited=true` 读取时，工作区会显示由工作区和 Slack 默认值解析出的每项设置。工作区中的频道会继承该值，除非更近的层级设置了该项。频道不会继承 [`reply_mode`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#reply-mode)。

不是有效 `slws_` 标识符的 `id` 会返回 `400`。有效但不指向您组织任何工作区的 `id` 会返回 `404`。

### 列出工作区

`GET /v1/organizations/claude_tag/slack_workspaces` 列出您组织拥有的已设置工作区，按 `created_at` 从新到旧排序。[快速入门](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#quick-start)展示了请求和响应。若要通过 Slack 自身的 ID 查找某个工作区，请添加 `slack_workspace_id`：`data` 包含该工作区，如果未设置则为空；您的组织不拥有的工作区会返回 `404`。您的组织仅通过 Enterprise Grid 拥有的工作区在被设置之前也会返回 `404`。添加 `include_inherited=true` 可使每个工作区包含在其中生效的内容（请参阅[存储值和继承值](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#stored-and-inherited-values)）。需要 `read:claude_tag` 作用域。

### 获取工作区

`GET /v1/organizations/claude_tag/slack_workspaces/{id}` 返回工作区对象，其中包含工作区存储的内容；或者如[读取频道中生效的内容](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#read-what-applies-in-a-channel)那样在查询中使用 `include_inherited=true` 时，包含在其中生效的内容。需要 `read:claude_tag` 作用域。

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/slack_workspaces/slws_011CZkZnWa7xPc3uJfZe5LgT" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-workspaces retrieve \
    --id slws_011CZkZnWa7xPc3uJfZe5LgT
  ```

  ```python Python
  client = anthropic.Anthropic()

  workspace = client.beta.organization.claude_tag.slack_workspaces.retrieve(
      "slws_011CZkZnWa7xPc3uJfZe5LgT"
  )

  print(workspace.settings.instructions)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const workspace = await client.beta.organization.claudeTag.slackWorkspaces.retrieve(
    "slws_011CZkZnWa7xPc3uJfZe5LgT"
  );

  console.log(workspace.settings.instructions);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var workspace = await client.Beta.Organization.ClaudeTag.SlackWorkspaces.Retrieve(
      "slws_011CZkZnWa7xPc3uJfZe5LgT"
  );

  Console.WriteLine(workspace.Settings.Instructions);
  ```

  ```go Go
  client := anthropic.NewClient()

  workspace, err := client.Beta.Organization.ClaudeTag.SlackWorkspaces.Get(
  	context.Background(),
  	"slws_011CZkZnWa7xPc3uJfZe5LgT",
  	anthropic.BetaOrganizationClaudeTagSlackWorkspaceGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(workspace.Settings.Instructions)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var workspace = client.beta().organization().claudeTag().slackWorkspaces()
      .retrieve("slws_011CZkZnWa7xPc3uJfZe5LgT");

  IO.println(workspace.settings().instructions().orElse(null));
  ```

  ```php PHP
  $client = new Client();

  $workspace = $client->beta->organization->claudeTag->slackWorkspaces->retrieve(
      id: 'slws_011CZkZnWa7xPc3uJfZe5LgT',
  );

  echo "{$workspace->settings->instructions}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  workspace_id = "slws_011CZkZnWa7xPc3uJfZe5LgT"
  workspace = client.beta.organization.claude_tag.slack_workspaces.retrieve(workspace_id)

  puts workspace.settings.instructions
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let workspace = client
      .beta()
      .organization()
      .claude_tag()
      .slack_workspaces()
      .retrieve("slws_011CZkZnWa7xPc3uJfZe5LgT")
      .await?;

  println!(
      "{}",
      workspace.settings.instructions.as_deref().unwrap_or("none")
  );
  ```
</CodeGroup>

### 更新工作区

`POST /v1/organizations/claude_tag/slack_workspaces/{id}` 更改工作区的设置并返回工作区对象。`settings` 为必填项，遵循[更改设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#changing-settings)。您在此处设置的内容适用于工作区中未设置自身值的每个频道，但 `instructions` 除外：每个频道会在其上追加自己的指令，而不是替换它。需要 `write:claude_tag` 作用域。

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/slack_workspaces/slws_011CZkZnWa7xPc3uJfZe5LgT" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{"settings": {"guest_policy": {"type": "restrict"}}}'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-workspaces update \
    --id slws_011CZkZnWa7xPc3uJfZe5LgT \
    --settings '{guest_policy: {type: restrict}}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  workspace = client.beta.organization.claude_tag.slack_workspaces.update(
      "slws_011CZkZnWa7xPc3uJfZe5LgT",
      settings={"guest_policy": {"type": "restrict"}},
  )

  print(workspace.settings.guest_policy)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const workspace = await client.beta.organization.claudeTag.slackWorkspaces.update(
    "slws_011CZkZnWa7xPc3uJfZe5LgT",
    { settings: { guest_policy: { type: "restrict" } } }
  );

  console.log(workspace.settings.guest_policy?.type);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag;

  AnthropicClient client = new();

  var workspace = await client.Beta.Organization.ClaudeTag.SlackWorkspaces.Update(
      "slws_011CZkZnWa7xPc3uJfZe5LgT",
      new() { Settings = new() { GuestPolicy = new BetaClaudeTagGuestPolicyRestrict() } }
  );

  Console.WriteLine(workspace.Settings.GuestPolicy?.Type.Raw());
  ```

  ```go Go
  client := anthropic.NewClient()

  workspace, err := client.Beta.Organization.ClaudeTag.SlackWorkspaces.Update(
  	context.Background(),
  	"slws_011CZkZnWa7xPc3uJfZe5LgT",
  	anthropic.BetaOrganizationClaudeTagSlackWorkspaceUpdateParams{
  		Settings: anthropic.BetaClaudeTagSettingsUpdateParam{
  			GuestPolicy: anthropic.BetaClaudeTagGuestPolicyUnionParam{
  				OfRestrict: &anthropic.BetaClaudeTagGuestPolicyRestrictParam{},
  			},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(workspace.Settings.GuestPolicy.Type)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.BetaClaudeTagGuestPolicyRestrict;
  import com.anthropic.models.beta.organization.claudetag.BetaClaudeTagSettingsUpdate;
  import com.anthropic.models.beta.organization.claudetag.slackworkspaces.SlackWorkspaceUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = SlackWorkspaceUpdateParams.builder()
          .settings(BetaClaudeTagSettingsUpdate.builder()
              .guestPolicy(BetaClaudeTagGuestPolicyRestrict.builder().build())
              .build())
          .build();
      var workspace = client.beta().organization().claudeTag().slackWorkspaces()
          .update("slws_011CZkZnWa7xPc3uJfZe5LgT", params);

      IO.println(workspace.settings().guestPolicy().map(policy -> policy.type().asString()).orElse(null));
  }
  ```

  ```php PHP
  $client = new Client();

  $workspace = $client->beta->organization->claudeTag->slackWorkspaces->update(
      id: 'slws_011CZkZnWa7xPc3uJfZe5LgT',
      settings: ['guestPolicy' => ['type' => 'restrict']],
  );

  echo "{$workspace->settings->guestPolicy?->type}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  workspace_id = "slws_011CZkZnWa7xPc3uJfZe5LgT"
  workspace = client.beta.organization.claude_tag.slack_workspaces.update(
    workspace_id,
    settings: {guest_policy: {type: :restrict}}
  )

  puts workspace.settings.guest_policy&.type
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::{
          BetaClaudeTagGuestPolicy, BetaClaudeTagSettingsUpdate,
          slack_workspaces::SlackWorkspaceUpdateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let settings =
          BetaClaudeTagSettingsUpdate::new().guest_policy(BetaClaudeTagGuestPolicy::restrict());
      let params = SlackWorkspaceUpdateParams::builder()
          .id("slws_011CZkZnWa7xPc3uJfZe5LgT")
          .settings(settings)
          .build();
      let workspace = client
          .beta()
          .organization()
          .claude_tag()
          .slack_workspaces()
          .update(params)
          .await?;

      if let Some(guest_policy) = &workspace.settings.guest_policy {
          println!("{guest_policy:?}");
      }
      Ok(())
  }
  ```
</CodeGroup>

## Bundle

Bundle 即 claude.ai 中所称的访问包（请参阅[访问包设置](https://claude.com/docs/claude-tag/admins/add-connections)）。它是一组具名的访问权限，Claude 可以在频道或工作区中使用它们，例如连接器、代码仓库和凭据。

组织所有者和 Claude Tag 管理员在 claude.ai 中创建、编辑和删除 Bundle。只有组织所有者可以删除被规则应用的 Bundle。频道管理者和值班成员可以对某些 Bundle 进行有限的更改。

此 API 用于列出 Bundle、附加 Bundle，以及更改其包含的部分内容。Bundle 对象不包含 Bundle 所授予的内容。若要读取或替换其中的一部分，请参阅[管理 Claude Tag Bundle 的代码仓库](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-repositories)和[管理 Claude Tag Bundle 的插件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-plugins)。没有端点会返回凭据的密钥。

| 字段 | 描述 |
| ----- | ----- |
| `type` | `bundle`。 |
| `id` | 前缀为 `capp_`。 |
| `display_name` | Bundle 的名称。 |
| `description` | Bundle 的用途。没有描述时为 `null`。 |
| `instructions` | 给 Claude 的指令。Bundle 没有指令时为 `null`。 |
| `created_at`、`updated_at` | Bundle 的创建时间和最后更改时间。 |

Bundle 的 `instructions` (csharp, go: `Instructions`) 与频道或工作区的 `instructions` (csharp, go: `Instructions`) 设置相互独立（请参阅[此 API 中的设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#settings)）。使用 `include_inherited=true` 读取频道或工作区时，不会将其添加到 `settings` 中。

不是有效 `capp_` 标识符的 `bundle_id` 会返回 `400`。有效但不存在或属于其他组织的 `bundle_id` 会返回 `404`，无论请求中包含什么其他内容。Claude Tag 为自身管理的 Bundle 不会被列出，并会返回 `404`。其中一个例子是**频道自己的 Bundle**，它由 Claude Tag 为频道创建，并由个人在 claude.ai 中更改。

### 列出 Bundle

`GET /v1/organizations/claude_tag/bundles` 列出您组织的 Bundle，按 `created_at` 从新到旧排序。需要 `read:claude_tag` 作用域。

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles list
  ```

  ```python Python
  client = anthropic.Anthropic()

  bundles = client.beta.organization.claude_tag.bundles.list()

  # 根据需要自动获取更多页面。
  for bundle in bundles:
      print(f"{bundle.id}: {bundle.display_name}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const bundles = await client.beta.organization.claudeTag.bundles.list();

  for await (const bundle of bundles) {
    console.log(`${bundle.id}: ${bundle.display_name}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.Organization.ClaudeTag.Bundles.List();

  await foreach (var bundle in page.Paginate())
  {
      Console.WriteLine($"{bundle.ID}: {bundle.DisplayName}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  bundles := client.Beta.Organization.ClaudeTag.Bundles.ListAutoPaging(
  	context.Background(),
  	anthropic.BetaOrganizationClaudeTagBundleListParams{},
  )

  for bundles.Next() {
  	bundle := bundles.Current()
  	fmt.Printf("%s: %s\n", bundle.ID, bundle.DisplayName)
  }
  if err := bundles.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var bundles = client.beta().organization().claudeTag().bundles().list();

  for (var bundle : bundles.autoPager()) {
      IO.println(bundle.id() + ": " + bundle.displayName());
  }
  ```

  ```php PHP
  $client = new Client();

  $bundles = $client->beta->organization->claudeTag->bundles->list();

  // 仅限本页；如需下一页，请使用 page: $bundles->nextPage 再次调用 list()。
  foreach ($bundles->getItems() as $bundle) {
      echo "{$bundle->id}: {$bundle->displayName}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  page = client.beta.organization.claude_tag.bundles.list

  page.auto_paging_each do |bundle|
    puts "#{bundle.id}: #{bundle.display_name}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = BundleListParams::new();
  let mut bundles = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .list(params)
      .auto_pager();

  // 根据需要自动获取更多页面。
  while let Some(bundle) = bundles.try_next().await? {
      println!("{}: {}", bundle.id, bundle.display_name);
  }
  ```
</CodeGroup>

```json Response
{
  "data": [
    {
      "type": "bundle",
      "id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
      "display_name": "Support tools",
      "description": "Issue tracker and the support runbooks repository.",
      "instructions": "Check the support runbooks before you answer a customer question.",
      "created_at": "2026-09-12T08:15:30Z",
      "updated_at": "2026-09-30T13:02:47Z"
    }
  ],
  "next_page": null
}
```

### 获取 Bundle

`GET /v1/organizations/claude_tag/bundles/{bundle_id}` 返回 Bundle 对象。需要 `read:claude_tag` 作用域。

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles retrieve \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq
  ```

  ```python Python
  client = anthropic.Anthropic()

  bundle = client.beta.organization.claude_tag.bundles.retrieve(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  )

  print(bundle.display_name)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const bundle = await client.beta.organization.claudeTag.bundles.retrieve(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  console.log(bundle.display_name);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var bundle = await client.Beta.Organization.ClaudeTag.Bundles.Retrieve(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  Console.WriteLine(bundle.DisplayName);
  ```

  ```go Go
  client := anthropic.NewClient()

  bundle, err := client.Beta.Organization.ClaudeTag.Bundles.Get(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(bundle.DisplayName)
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var bundle = client.beta().organization().claudeTag().bundles()
      .retrieve("capp_011CZkZjLP1cWxj5EtMmdgbq");

  IO.println(bundle.displayName());
  ```

  ```php PHP
  $client = new Client();

  $bundle = $client->beta->organization->claudeTag->bundles->retrieve(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  echo "{$bundle->displayName}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  bundle = client.beta.organization.claude_tag.bundles.retrieve(bundle_id)

  puts bundle.display_name
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let bundle = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .retrieve("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .await?;

  println!("{}", bundle.display_name);
  ```
</CodeGroup>

### 更新 Bundle

`POST /v1/organizations/claude_tag/bundles/{bundle_id}` 更改 Bundle 的指令并返回 Bundle 对象。`instructions` (csharp, go: `Instructions`) 是请求体接受的唯一字段：任何其他字段都会返回 `400`。需要 `write:claude_tag` 作用域。

替换 Bundle 的指令：

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{"instructions": "Look for an open issue before you file one."}'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles update \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --instructions "Look for an open issue before you file one."
  ```

  ```python Python
  client = anthropic.Anthropic()

  bundle = client.beta.organization.claude_tag.bundles.update(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      instructions="Look for an open issue before you file one.",
  )

  print(bundle.instructions)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const bundle = await client.beta.organization.claudeTag.bundles.update(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    { instructions: "Look for an open issue before you file one." }
  );

  console.log(bundle.instructions);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var bundle = await client.Beta.Organization.ClaudeTag.Bundles.Update(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new() { Instructions = "Look for an open issue before you file one." }
  );

  Console.WriteLine(bundle.Instructions);
  ```

  ```go Go
  client := anthropic.NewClient()

  bundle, err := client.Beta.Organization.ClaudeTag.Bundles.Update(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleUpdateParams{
  		Instructions: anthropic.String("Look for an open issue before you file one."),
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(bundle.Instructions)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.BundleUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = BundleUpdateParams.builder()
          .instructions("Look for an open issue before you file one.")
          .build();
      var bundle = client.beta().organization().claudeTag().bundles()
          .update("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      IO.println(bundle.instructions().orElse(""));
  }
  ```

  ```php PHP
  $client = new Client();

  // 如需清除指令，请传入空字符串。此方法会忽略 null，即不做任何更改。
  $bundle = $client->beta->organization->claudeTag->bundles->update(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      instructions: 'Look for an open issue before you file one.',
  );

  echo "{$bundle->instructions}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  bundle = client.beta.organization.claude_tag.bundles.update(
    bundle_id,
    instructions: "Look for an open issue before you file one."
  )

  puts bundle.instructions
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = BundleUpdateParams::new("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .instructions("Look for an open issue before you file one.");
  let bundle = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .update(params)
      .await?;

  println!("{}", bundle.instructions.as_deref().unwrap_or("none"));
  ```
</CodeGroup>

您在 `instructions` (csharp, go: `Instructions`) 中发送的内容决定结果：

| 值 | 结果 |
| ----- | ----- |
| 文本 | 替换指令。文本按发送原样存储，不做去除空白处理。 |
| 空字符串或请求体中的 `null` | 清除指令。 |
| 省略 | 指令保持不变。 |

更新仅适用于新会话。已在运行的会话保留其启动时使用的指令。

在以下情况下，请求会返回 `400`：

* 文本长度超过 10,000 字节（不是字符）的 UTF-8。
* 文本没有可见字符，例如仅包含空白。
* 文本包含隐藏字符，例如控制字符、方向格式字符或连续的不可见字符。允许使用制表符、换行符和回车符。

对可见字符和隐藏字符的检查会跳过与已存储指令完全相同的文本。这些规则与频道或工作区的 `instructions` (csharp, go: `Instructions`) 设置不同，后者中没有可见字符的文本会清除该设置。

两次更新中较晚的一次会替换较早的一次。再次发送已存储文本的更新不会更改任何内容。

`409` 表示对该 Bundle 的另一更改与您的请求重叠，且未存储任何内容。请重新读取该 Bundle，如仍需要则重新发送更新。

某些 Bundle 的指令只能在 claude.ai 中更改。请参阅[错误响应](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#error-responses)中的 `bundle_on_call` 和 `bundle_attachment_not_supported`。

## Bundle 目标

Bundle 目标是一个 Bundle 附加到一个频道或一个工作区的记录。附加到工作区的 Bundle 可以在该工作区及其中的每个频道中使用。附加到频道的 Bundle 只能在该频道中使用。

| 字段 | 描述 |
| ----- | ----- |
| `type` | `slack_channel` 或 `slack_workspace`。 |
| `id` | 前缀为 `btgt_`。它是路径中的 `{target_id}`，绝不是频道或工作区自身的 `id`。 |
| `slack_channel_id` | 在 `slack_channel` 目标上：频道的 `id`，前缀为 `slch_`。 |
| `slack_workspace_id` | 在 `slack_workspace` 目标上：工作区的 `id`，前缀为 `slws_`。 |
| `created_at` | Bundle 的附加时间。 |

一个 Bundle 最多只能附加到某个频道或工作区一次，并且同一组配对始终具有相同的 `id`，即使在分离后重新附加也是如此。该 `id` 是不透明的：请从附加操作的响应或列表中获取它。Bundle 目标不包含其 Bundle 的 `id`，而其路径同样需要该 `id`，因此请将两者一起保存。

附加或分离不会更改任何存储的设置。正在该频道或工作区中运行的会话会收到其访问权限已变化的通知。

claude.ai 在值班（on-call）设置中附加的 Bundle 会被列出且可以读取，但无法在此处附加或分离；对于由值班设置管理的频道或工作区，也无法在其上附加或分离任何内容。这些请求均会返回 `400`。

### 列出 Bundle 的目标

`GET /v1/organizations/claude_tag/bundles/{bundle_id}/targets` 列出该 Bundle 所附加到的频道和工作区，按 `created_at` 从新到旧排序。需要 `read:claude_tag` 作用域。

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/targets" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:targets list \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq
  ```

  ```python Python
  client = anthropic.Anthropic()

  targets = client.beta.organization.claude_tag.bundles.targets.list(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  )

  # 根据需要自动获取更多页面。
  for target in targets:
      print(f"{target.id}: {target.type}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const targets = await client.beta.organization.claudeTag.bundles.targets.list(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  for await (const target of targets) {
    console.log(`${target.id}: ${target.type}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.Organization.ClaudeTag.Bundles.Targets.List(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  await foreach (var target in page.Paginate())
  {
      Console.WriteLine($"{target.ID}: {target.Type.Raw()}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  targets := client.Beta.Organization.ClaudeTag.Bundles.Targets.ListAutoPaging(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleTargetListParams{},
  )

  for targets.Next() {
  	target := targets.Current()
  	fmt.Printf("%s: %s\n", target.ID, target.Type)
  }
  if err := targets.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var targets = client.beta().organization().claudeTag().bundles().targets()
      .list("capp_011CZkZjLP1cWxj5EtMmdgbq");

  for (var target : targets.autoPager()) {
      IO.println(target.id() + ": " + target.type().asString());
  }
  ```

  ```php PHP
  $client = new Client();

  $targets = $client->beta->organization->claudeTag->bundles->targets->list(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  // 仅限本页；如需下一页，请使用 page: $targets->nextPage 再次调用 list()。
  foreach ($targets->getItems() as $target) {
      echo "{$target->id}: {$target->type}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  page = client.beta.organization.claude_tag.bundles.targets.list(bundle_id)

  page.auto_paging_each do |target|
    puts "#{target.id}: #{target.type}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let mut targets = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .targets()
      .list("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .auto_pager();

  // 根据需要自动获取更多页面。
  while let Some(target) = targets.try_next().await? {
      println!("{}: {}", target.id().unwrap_or("none"), target.kind());
  }
  ```
</CodeGroup>

```json Response
{
  "data": [
    {
      "type": "slack_channel",
      "id": "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
      "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
      "created_at": "2026-10-19T16:21:44Z"
    },
    {
      "type": "slack_workspace",
      "id": "btgt_011CZkZuMc3dVk7xQpGw9StZ1CZkZxRe6gTk9uNyVs4adJ",
      "slack_workspace_id": "slws_011CZkZnWa7xPc3uJfZe5LgT",
      "created_at": "2026-09-12T08:17:02Z"
    }
  ],
  "next_page": null
}
```

仅列出附加到频道和工作区的记录。在 claude.ai 中附加到其他对象（例如**默认 Slack 访问权限**）的 Bundle 没有对应的 Bundle 目标，将某个 Bundle 同时应用于多个频道的规则也没有。因此，Claude 在某个频道中可以使用的 Bundle 可能多于指向该频道的目标。没有任何端点可以列出附加到某个频道或工作区的 Bundle。

### 附加 Bundle

`POST /v1/organizations/claude_tag/bundles/{bundle_id}/targets` 附加该 Bundle 并返回 Bundle 目标。请求体指定 `type` 及相应的 `id`。频道或工作区必须已经完成设置：附加操作永远不会设置频道。附加一个已附加的配对会返回 `200` 以及现有的 Bundle 目标。需要 `write:claude_tag` 作用域。

将 Bundle 附加到频道：

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/targets" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{
      "type": "slack_channel",
      "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX"
    }'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:targets create \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --target '{type: slack_channel, slack_channel_id: slch_011CZkZmRt4vNq8sHbYw2KdX}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  target = client.beta.organization.claude_tag.bundles.targets.create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      target={
          "type": "slack_channel",
          "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
      },
  )

  print(target.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const target = await client.beta.organization.claudeTag.bundles.targets.create(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    { target: { type: "slack_channel", slack_channel_id: "slch_011CZkZmRt4vNq8sHbYw2KdX" } }
  );

  console.log(target.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag.Bundles.Targets;

  AnthropicClient client = new();

  var target = await client.Beta.Organization.ClaudeTag.Bundles.Targets.Create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new()
      {
          Target = new BetaClaudeTagSlackChannelBundleTargetCreate
          {
              SlackChannelID = "slch_011CZkZmRt4vNq8sHbYw2KdX",
          },
      }
  );

  Console.WriteLine(target.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  target, err := client.Beta.Organization.ClaudeTag.Bundles.Targets.New(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleTargetNewParams{
  		Target: anthropic.BetaClaudeTagBundleTargetCreateUnionParam{
  			OfSlackChannel: &anthropic.BetaClaudeTagSlackChannelBundleTargetCreateParam{
  				SlackChannelID: "slch_011CZkZmRt4vNq8sHbYw2KdX",
  			},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(target.ID)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.targets.TargetCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = TargetCreateParams.builder()
          .slackChannelTarget("slch_011CZkZmRt4vNq8sHbYw2KdX")
          .build();
      var target = client.beta().organization().claudeTag().bundles().targets()
          .create("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      IO.println(target.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $target = $client->beta->organization->claudeTag->bundles->targets->create(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      target: [
          'type' => 'slack_channel',
          'slackChannelID' => 'slch_011CZkZmRt4vNq8sHbYw2KdX',
      ],
  );

  echo "{$target->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  target = client.beta.organization.claude_tag.bundles.targets.create(
    bundle_id,
    target: {
      type: :slack_channel,
      slack_channel_id: "slch_011CZkZmRt4vNq8sHbYw2KdX"
    }
  )

  puts target.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::bundles::targets::{
          BetaClaudeTagBundleTargetCreate, TargetCreateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let channel = BetaClaudeTagBundleTargetCreate::slack_channel("slch_011CZkZmRt4vNq8sHbYw2KdX");
      let params = TargetCreateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .target(channel)
          .build();
      let target = client
          .beta()
          .organization()
          .claude_tag()
          .bundles()
          .targets()
          .create(params)
          .await?;

      if let Some(id) = target.id() {
          println!("{id}");
      }
      Ok(())
  }
  ```
</CodeGroup>

```json Response
{
  "type": "slack_channel",
  "id": "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
  "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
  "created_at": "2026-10-19T16:21:44Z"
}
```

将 Bundle 附加到工作区：

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/targets" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{
      "type": "slack_workspace",
      "slack_workspace_id": "slws_011CZkZnWa7xPc3uJfZe5LgT"
    }'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:targets create \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --target '{type: slack_workspace, slack_workspace_id: slws_011CZkZnWa7xPc3uJfZe5LgT}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  target = client.beta.organization.claude_tag.bundles.targets.create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      target={
          "type": "slack_workspace",
          "slack_workspace_id": "slws_011CZkZnWa7xPc3uJfZe5LgT",
      },
  )

  print(target.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const target = await client.beta.organization.claudeTag.bundles.targets.create(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    { target: { type: "slack_workspace", slack_workspace_id: "slws_011CZkZnWa7xPc3uJfZe5LgT" } }
  );

  console.log(target.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag.Bundles.Targets;

  AnthropicClient client = new();

  var target = await client.Beta.Organization.ClaudeTag.Bundles.Targets.Create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new()
      {
          Target = new BetaClaudeTagSlackWorkspaceBundleTargetCreate
          {
              SlackWorkspaceID = "slws_011CZkZnWa7xPc3uJfZe5LgT",
          },
      }
  );

  Console.WriteLine(target.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  target, err := client.Beta.Organization.ClaudeTag.Bundles.Targets.New(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleTargetNewParams{
  		Target: anthropic.BetaClaudeTagBundleTargetCreateUnionParam{
  			OfSlackWorkspace: &anthropic.BetaClaudeTagSlackWorkspaceBundleTargetCreateParam{
  				SlackWorkspaceID: "slws_011CZkZnWa7xPc3uJfZe5LgT",
  			},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(target.ID)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.targets.TargetCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = TargetCreateParams.builder()
          .slackWorkspaceTarget("slws_011CZkZnWa7xPc3uJfZe5LgT")
          .build();
      var target = client.beta().organization().claudeTag().bundles().targets()
          .create("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      IO.println(target.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $target = $client->beta->organization->claudeTag->bundles->targets->create(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      target: [
          'type' => 'slack_workspace',
          'slackWorkspaceID' => 'slws_011CZkZnWa7xPc3uJfZe5LgT',
      ],
  );

  echo "{$target->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  target = client.beta.organization.claude_tag.bundles.targets.create(
    bundle_id,
    target: {
      type: :slack_workspace,
      slack_workspace_id: "slws_011CZkZnWa7xPc3uJfZe5LgT"
    }
  )

  puts target.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::bundles::targets::{
          BetaClaudeTagBundleTargetCreate, TargetCreateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let workspace =
          BetaClaudeTagBundleTargetCreate::slack_workspace("slws_011CZkZnWa7xPc3uJfZe5LgT");
      let params = TargetCreateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .target(workspace)
          .build();
      let target = client
          .beta()
          .organization()
          .claude_tag()
          .bundles()
          .targets()
          .create(params)
          .await?;

      if let Some(id) = target.id() {
          println!("{id}");
      }
      Ok(())
  }
  ```
</CodeGroup>

### 获取 Bundle 目标

`GET /v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}` 返回 Bundle 目标。不是有效 `btgt_` 标识符的 `target_id` 会返回 `400`。有效但属于另一个 Bundle、已被分离，或指向不再处于设置状态的频道或工作区的 `target_id` 会返回 `404`。需要 `read:claude_tag` 作用域。

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/targets/btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:targets retrieve \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --target-id btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH
  ```

  ```python Python
  client = anthropic.Anthropic()

  target = client.beta.organization.claude_tag.bundles.targets.retrieve(
      "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
  )

  print(target.type)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const target = await client.beta.organization.claudeTag.bundles.targets.retrieve(
    "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
    { bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  console.log(target.type);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var target = await client.Beta.Organization.ClaudeTag.Bundles.Targets.Retrieve(
      "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
      new() { BundleID = "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  Console.WriteLine(target.Type.Raw());
  ```

  ```go Go
  client := anthropic.NewClient()

  target, err := client.Beta.Organization.ClaudeTag.Bundles.Targets.Get(
  	context.Background(),
  	"btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
  	anthropic.BetaOrganizationClaudeTagBundleTargetGetParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(target.Type)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.targets.TargetRetrieveParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = TargetRetrieveParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .build();
      var target = client.beta().organization().claudeTag().bundles().targets()
          .retrieve("btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH", params);

      IO.println(target.type().asString());
  }
  ```

  ```php PHP
  $client = new Client();

  $target = $client->beta->organization->claudeTag->bundles->targets->retrieve(
      targetID: 'btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  echo "{$target->type}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  target_id = "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH"
  target = client.beta.organization.claude_tag.bundles.targets.retrieve(
    target_id,
    bundle_id: bundle_id
  )

  puts target.type
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = TargetRetrieveParams::builder()
      .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .target_id("btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH")
      .build();
  let target = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .targets()
      .retrieve(params)
      .await?;

  println!("{}", target.kind());
  ```
</CodeGroup>

### 分离 Bundle

`DELETE /v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}` 分离 Bundle。重复分离会返回 `404`，因此在 `503` 之后，重新发送的分离请求若返回 `404`，表示该 Bundle 目标已不存在。需要 `write:claude_tag` 作用域。

<CodeGroup>
  ```bash cURL
  curl -X DELETE "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/targets/btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:targets delete \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --target-id btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH
  ```

  ```python Python
  client = anthropic.Anthropic()

  deleted_target = client.beta.organization.claude_tag.bundles.targets.delete(
      "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
  )

  print(deleted_target.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const deletedTarget = await client.beta.organization.claudeTag.bundles.targets.delete(
    "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
    { bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  console.log(deletedTarget.id);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var deletedTarget = await client.Beta.Organization.ClaudeTag.Bundles.Targets.Delete(
      "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
      new() { BundleID = "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  Console.WriteLine(deletedTarget.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  deletedTarget, err := client.Beta.Organization.ClaudeTag.Bundles.Targets.Delete(
  	context.Background(),
  	"btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
  	anthropic.BetaOrganizationClaudeTagBundleTargetDeleteParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(deletedTarget.ID)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.targets.TargetDeleteParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = TargetDeleteParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .build();
      var deletedTarget = client.beta().organization().claudeTag().bundles().targets()
          .delete("btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH", params);

      IO.println(deletedTarget.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $deletedTarget = $client->beta->organization->claudeTag->bundles->targets->delete(
      targetID: 'btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  echo "{$deletedTarget->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  target_id = "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH"
  deleted_target = client.beta.organization.claude_tag.bundles.targets.delete(
    target_id,
    bundle_id: bundle_id
  )

  puts deleted_target.id
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = TargetDeleteParams::builder()
      .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .target_id("btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH")
      .build();
  let deleted_target = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .targets()
      .delete(params)
      .await?;

  println!("{}", deleted_target.id);
  ```
</CodeGroup>

```json Response
{
  "type": "bundle_target_deleted",
  "id": "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH"
}
```

## 无法识别的值

`guest_policy.type`、`reply_mode.type`、来源的 `type`、Bundle 目标的 `type` 以及错误代码随时可能新增取值。对于您无法识别的值，请像对待任何未知字符串一样处理，而不是直接失败。

## 速率限制

请求按组织进行限制，分为两个预算，由您组织的所有密钥共享，并与您组织的其他 Admin API 限制相互独立。每个预算允许一次突发，然后以稳定速率补充：

| 预算 | 请求 | 突发 | 补充 |
| ----- | ----- | ----- | ----- |
| 读取 | 每个 `GET` | 120 | 每秒 2 个 |
| 更改 | 每个 `POST` 和 `DELETE` | 60 | 每秒 1 个 |

超出预算的请求会返回 **429 Too Many Requests**，并带有 `retry-after` 标头：等待相应的秒数，然后再次发送请求。已到达其预算检查阶段的请求，无论结果如何，都会获得该预算的 `anthropic-ratelimit-requests-limit`、`anthropic-ratelimit-requests-remaining` 和 `anthropic-ratelimit-requests-reset` 标头；在此之前就被拒绝的请求（例如因其密钥、作用域或标头，或因 API、更改或新存储未对您的组织启用）则不会获得这些标头。

## 分页

列表端点使用**不透明游标**。第一个请求最多返回 `limit` 行以及一个 `next_page` 游标；在下一个请求中将该游标原样作为 `page` 参数传递，其他查询参数保持不变，并重复此过程直到 `next_page` 为 `null`。游标仅适用于返回该游标的请求所使用的 `include_inherited` 值。如果使用另一个值，请求会返回 `400`。请将游标字符串视为不透明：不要自行解析、修改或构造它。[列出频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#list-channels)可能返回少于 `limit` 个频道甚至没有频道的页面，而 `next_page` 仍被设置，因此请持续请求页面直到 `next_page` 为 `null`。除 PHP 外，每个 SDK 的列表迭代器都会为您完成此操作。CLI 也是如此，但使用 `--format raw` 时除外。在 PHP 和 cURL 中，请自行请求每个页面，并将其 `next_page` 作为 `page` 传递。

`limit` 默认为 20，最小为 1，最大为 100；超出该范围的值在每个列表上都会返回 `400`。每个列表都按 `created_at` 从新到旧排序，且不接受其他排序方式。

## 错误响应

错误响应遵循 [Claude API 错误](https://platform.claude.com/docs/zh-CN/api/errors)中记录的标准格式。联系支持时，请提供响应正文中的 `request_id`。

| 状态 | 含义 |
| ----- | ----- |
| 400 | 输入无效，或该操作不适用于此频道、工作区或 Bundle（请参阅各端点的章节）。 |
| 401 | 缺少 `x-api-key` 标头，或密钥无法识别。 |
| 403 | 密钥不是组织级别的作用域密钥、缺少所需的作用域，或您的组织无法进行此更改。 |
| 404 | 未找到资源，或资源不属于您的组织。当请求缺少此 API 的 beta 或 API 未对您的组织启用时也会返回，因此这些端点看起来不存在。 |
| 409 | 在请求运行期间，其他操作更改或移除了该资源。API 未执行请求所要求的任何内容：没有存储设置，没有附加、分离或移除任何内容。有两个例外。设置请求可能在其 `settings` 遇到冲突之前已经设置了频道（`slack_channel_set_up_settings_conflict`）。在某些频道上，对 [`reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`)](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#reply-mode) 的更改可能已经生效。请重新读取资源，如仍需要则重新发送请求。 |
| 429 | 超出速率限制。请参阅[速率限制](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#rate-limiting)。 |
| 500 | 内部错误。 |
| 503 | 通常为临时错误。有关持续性原因，请参阅[失败的代码仓库请求](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-repositories#if-a-request-fails)和[失败的插件请求](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-plugins#if-a-request-fails)。对于更改操作，它不说明更改是否已存储。每次更改都可以安全重复，因此请原样再次发送请求。对于 Bundle 的代码仓库或插件，请先重新读取列表，然后使用指数退避进行重试。如果重新发送的 `DELETE` 随后返回 `404`，则该频道或 Bundle 目标已不存在。 |

当同一状态有多种需要您以不同方式处理的原因时，错误中还会包含 `error.details.error_code`：

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "...",
    "details": {
      "error_code": "slack_channel_set_up_settings_refused",
      "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX"
    }
  },
  "request_id": "req_018EeWyXxfu5pfWkrYcMdjWG"
}
```

| `error_code` | 状态 | 含义及处理方法 |
| ----- | ----- | ----- |
| `organization_level_scoped_api_key_required` | 403 | 凭据不是属于整个组织的 Enterprise Admin API 密钥。请向您的主所有者申请一个。 |
| `api_key_scope_missing` | 403 | 密钥缺少端点所需的 `read:claude_tag` 或 `write:claude_tag`。 |
| `claude_tag_writes_not_enabled` | 403 | 您的组织可以通过此 API 读取，但未启用更改。 |
| `compliance_configuration_restricted` | 403 | 您的组织具有使 Claude Tag 不存储任何新内容的合规配置，例如零数据保留。每个 `POST` 请求都会被拒绝，即使是仅清除某个值的请求。`DELETE` 请求不会被拒绝。此类组织可以[移除频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#remove-a-channel)，即使 Claude 在该频道中处于开启状态也可以。使用客户管理的加密密钥的组织在某些请求上也可能收到此代码。请参阅[受限的代码仓库更改](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-repositories#organizations-with-restricted-changes)和[受限的插件更改](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-plugins#organizations-with-restricted-changes)。 |
| `environment_not_found` | 404 | `environment_id` 未指向您的组织可在此处使用的任何环境或运行器池。路径中的 `id` 没有问题。 |
| `environment_archived` | 400 | `environment_id` 指向已归档的环境。 |
| `runner_pool_restricted` | 400 | 该请求会将设置层级置于受限运行器池上，或在存储了受限运行器池的设置层级上更改或清除 `environment_id`。此更改由组织所有者在 claude.ai 中进行。请参阅[设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#settings)。 |
| `slack_channel_set_up_settings_refused` | 400 | 请求设置了频道，随后 `settings` 被拒绝。`details.slack_channel_id` 是该频道。请参阅[设置频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#set-up-a-channel)。 |
| `slack_channel_set_up_environment_not_found` | 404 | 请求设置了频道，随后未找到 `environment_id`。`details.slack_channel_id` 是该频道。请参阅[设置频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#set-up-a-channel)。 |
| `slack_channel_set_up_settings_conflict` | 409 | 请求设置了频道，随后另一更改与 `settings` 重叠。`settings` 中的任何内容都未存储，[`reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`)](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#reply-mode) 可能除外。`details.slack_channel_id` 是该频道。请参阅[设置频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#set-up-a-channel)。 |
| `slack_channel_enabled` | 400 | Claude 在该频道中处于开启状态（`enabled` 解析为 `true`），因此无法移除该频道。请先将 `enabled` 设置为 `false`。请参阅[移除频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#remove-a-channel)。 |
| `bundle_on_call` | 400 | 该请求会更改属于您组织[值班设置](https://claude.com/docs/claude-tag/admins/setup-oncall)的 Bundle 的指令、代码仓库或插件。请在 claude.ai 中更改该 Bundle。即使请求不会更改任何内容也会返回。 |
| `bundle_attachment_not_supported` | 400 | 该请求会更改具有不受支持附加项的 Bundle 的指令、代码仓库或插件。受支持的附加对象为 Slack 频道、群组私信、Slack 工作区或**默认 Slack 访问权限**。附加到项目或整个 Enterprise Grid 不受支持。大多数不受支持的附加项没有 [Bundle 目标](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#bundle-targets)，因此响应中可能不会列出它们。请在 claude.ai 中更改该 Bundle。即使请求不会更改任何内容也会返回。在多个频道中应用该 Bundle 的规则不会导致此错误。 |

有关更多代码，请参阅[失败的代码仓库请求](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-repositories#if-a-request-fails)、[失败的插件请求](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-plugins#if-a-request-fails)和[更改受限的组织](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-repositories#organizations-with-restricted-changes)。如果您无法识别某个 `error_code`，请按其 HTTP 状态处理该响应。

不带 `error_code` 的 `404` 有两种可能的原因：

* 请求指定的某项内容未找到或不属于您的组织。这可能是路径中的 `id`，也可能是请求体或查询中的 Slack 频道或工作区。
* 请求缺少此 API 的 beta，或 API 未对您的组织启用。此时每个端点都会返回 `404`，就像它不存在一样。

要区分两者，请使用相同的密钥和标头、且不带 `slack_workspace_id` [列出您的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#list-workspaces)。该请求不指定任何内容，因此只有在第二种情况下才会返回 `404`。

## 活动源事件

当 Compliance API 开启时，通过此 API 进行的更改会记录在您组织的 Compliance API 活动源中。在首次启用 Compliance API 之前或其关闭期间进行的更改不会被记录。尽管返回 `503` 但仍被存储的 Bundle 插件更改也可能不会记录任何事件。若要读取活动源，请参阅[查询活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)。来自此 API 的每个事件都会以 `api_actor` 的形式指明 Enterprise Admin API 密钥及其 `apikey_` ID。这些事件与在 claude.ai 中进行相同更改时活动源所记录的事件相同，因此无论更改是在哪里进行的，一次查询即可找到它。

| 事件 | 触发时机 |
| ----- | ----- |
| `ccr_agent_created` | 频道被设置。 |
| `ccr_agent_slack_binding_created` | 频道被设置。该事件包含频道的 `agent_id` 及其 Slack ID（位于 `slack_team_id` 和 `slack_channel_id` 中）。 |
| `ccr_agent_updated` | 频道或工作区上的设置发生变化。 |
| `ccr_agent_deleted` | 频道被移除。其 Bundle 目标随之移除，不会单独触发事件。 |
| `ccr_agent_proxy_profile_bound` | Bundle 被附加。 |
| `ccr_agent_proxy_profile_unbound` | Bundle 被分离。 |
| `ccr_agent_proxy_profile_updated` | Bundle 的指令、代码仓库或插件发生变化。请参阅[代码仓库事件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-repositories#what-the-activity-feed-records)和[插件事件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-plugins#what-the-activity-feed-records)。 |

在这些事件中，频道或工作区由 `agent_id`（前缀为 `cagt_`）标识，而不是由此 API 中的 `id` 标识。此 API 的任何响应都不包含 `agent_id`。附加和分离事件在 `profile_id` 中包含 Bundle 的 `id`，并在 `scope_id` 中包含频道或工作区的 `agent_id`。

对于 Bundle 指令的更改，`ccr_agent_proxy_profile_updated` 事件在 `profile_id` 中包含 Bundle 的 `id`，并在 `updated_fields` 中列出 `system_prompt_addendum`。它不包含指令的文本。

`ccr_agent_updated` 事件会在 `updated_fields` 中列出所更改的内容，使用的是活动源自己的名称：

| 设置 | 在 `updated_fields` 中的名称 |
| ----- | ----- |
| `enabled` | `slackbot_version` |
| `instructions` | `system_prompt_addendum` |
| `model` | `default_model` |
| `environment_id` | `default_environment_id` |
| `guest_policy` | `guest_policy` |
| `reply_mode` | `self_sleep` 和 `wake_level`，每次更改时两者都会出现 |

`updated_fields` 还可能包含 `is_virtual`，它不对应任何设置。当通过此 API 进行的更改是任何人首次在该处存储内容时，它会与已更改设置的名称一起出现。只要尚无人在此处或 claude.ai 中存储设置或附加 Bundle，这适用于以下对象：

* 在设置时没有任何设置的频道，例如由 Claude 的首次使用或由添加 Claude 的人员设置的频道
* 由此 API 在不带 `settings` 的情况下设置的频道
* 从未使用过 Claude 的工作区

代码频道启动时使用的 `model` 不算作已存储。个人在 Slack 中选择的 `reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`) 也不算，即使读取会返回它。附加 Bundle 仅记录 `ccr_agent_proxy_profile_bound`。

读取操作、未更改任何内容的请求，以及在存储任何内容之前即被拒绝的请求，都不会记录任何事件。如果一个设置请求设置了频道，但其 `settings` 随后被拒绝，则会记录 `ccr_agent_created` 和 `ccr_agent_slack_binding_created`。

## 另请参阅

<CardGroup cols={2}>
  <Card title="Admin API 密钥和令牌" href="https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys">
    您的主所有者在此创建具有作用域的密钥。
  </Card>

  <Card title="Claude Tag 文档" href="https://claude.com/docs/claude-tag/overview">
    了解 Claude Tag 是什么、如何设置，以及每项设置在 Slack 中的作用。
  </Card>

  <Card title="查询活动源" href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed">
    通过此 API 和在 claude.ai 中所做更改的记录。
  </Card>

  <Card title="插件 API" href="https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api">
    管理您的 Claude Enterprise 组织中的插件。
  </Card>
</CardGroup>
