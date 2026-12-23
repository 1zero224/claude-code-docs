---
title: Claude Tag 频道和工作区规则
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules
description: Claude Tag API 中 Slack 频道和工作区的规则：初始设置、查找、对象、ID 变更、频道移除、Enterprise Grid 以及群组私信。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

## 初始设置和所有权

当 Claude Tag 为某个频道或工作区保存了设置记录时，该频道或工作区即为已完成初始设置。只有这样，它才会在 [Claude Tag API](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api) 中拥有 ID 并出现在该 API 的列表中。工作区频道的完整列表由 Slack 而非此 API 保存。

组织所有者在 claude.ai 中将 Slack 工作区连接到您的组织。在该连接处于活动状态期间，您的组织拥有该工作区及其频道。您不拥有的频道或工作区会返回与不存在的频道或工作区相同的 `404`。

### 工作区初始设置

当所有者连接工作区时，该工作区即完成初始设置。当所有者连接 [Enterprise Grid](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#enterprise-grid) 时，其中最多 200 个工作区会在不久之后完成初始设置。

以下任一操作都会对一个您拥有但尚未完成初始设置的工作区进行初始设置：

* Claude 在其中的首次使用
* 您首次针对其中某个频道发出的 [设置 Slack 频道](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_channels/create) 请求

没有其他端点会对工作区进行初始设置，也没有端点会移除工作区。

### 频道初始设置

频道可通过以下任一方式进行初始设置：

* 有人在 claude.ai 中对它进行初始设置。
* Claude 首次在其中被使用，这通常发生在有人在 Slack 中将 Claude 添加到该频道时。
* 您调用 Set Up Slack Channel，这需要 Slack 自身的工作区 ID 和频道 ID。

对于已完成初始设置的频道，该请求会返回该频道并应用您发送的任何设置，其他设置保持不变。它返回 `200`，与新进行初始设置时相同。

## 按 Slack ID 查找

要在此 API 中查找频道或工作区的 ID，请按 Slack 自身的 ID 筛选列表：

| 请求 | 查询参数 |
| ----- | ----- |
| [列出 Slack 工作区](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_workspaces/list) | `slack_workspace_id` (java: `slackWorkspaceId`; php: `slackWorkspaceID`; csharp, go: `SlackWorkspaceID`) |
| [列出 Slack 频道](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_channels/list) | `slack_workspace_id` (java: `slackWorkspaceId`; php: `slackWorkspaceID`; csharp, go: `SlackWorkspaceID`)（必需）和 `slack_channel_id` (java: `slackChannelId`; php: `slackChannelID`; csharp, go: `SlackChannelID`) |

提供所列的每个参数时，任一请求都会得到以下结果之一：

* **一个条目：**&#x8BE5;频道或工作区已完成初始设置。
* **空列表：**&#x5B83;未在这些 ID 下完成初始设置。与整个 Grid 共享的频道可能[存储在 Grid 的 ID 下](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#grid-channels)。
* **`404` 错误：**&#x8BE5;工作区不属于您，或者是[未完成初始设置的 Grid 工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#grid-workspaces-not-set-up)之一。

## 频道对象

频道对象包含其 ID、其[设置及其来源](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#stored-and-inherited)，以及它的初始设置时间和最后更改时间。在其 JSON 中，`type` 为 `slack_channel`，`slack` 包含 Slack 自身的 `workspace_id` 和 `channel_id`。

(See `beta_claude_tag_slack_channel` on `beta/organization/claude_tag/slack_channels` in [the API reference](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_channels#beta_claude_tag_slack_channel).)

[获取 Slack 频道](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_channels/retrieve) 接受通过查找获得的 `slch_` ID。如果不使用 `include_inherited` (java, php: `includeInherited`; csharp, go: `IncludeInherited`)，它会返回存储的值，因此继承的设置在 JSON 中为 `null`。要了解 Claude 是否已开启，请[读取频道中适用的设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/audit#read-what-applies)。

此请求使用 `ANTHROPIC_API_KEY` 中的 [Enterprise Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#prerequisites)读取频道的存储值：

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
  // cargo add anthropic --features admin
  let client = Client::from_env()?;

  let channel = client
      .beta()
      .organization()
      .claude_tag()
      .slack_channels()
      .retrieve("slch_011CZkZmRt4vNq8sHbYw2KdX")
      .await?;

  match channel.settings.enabled {
      Some(enabled) => println!("{enabled}"),
      None => println!("not set"),
  }
  ```
</CodeGroup>

### `updated_at` 何时变化

当设置通过此 API、在 claude.ai 中或在 Slack 中发生更改时，频道的 `updated_at` (java, php: `updatedAt`; csharp, go: `UpdatedAt`) 会变化。对于任何响应中都不显示的更改，它也可能变化。请将较新的值视为重新读取频道的理由，而不是设置已更改的证据。

有两种更改可能使其保持不变：

* **Bundle 附加：**&#x9644;加或分离 [Claude Tag Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles) 本身不会使其变化。要跟踪附加情况，请[查看 Bundle 附加在何处](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/audit#bundle-attachments)。
* **回复模式：**&#x5F53;有人更改在 Enterprise Grid 的多个工作区之间共享的频道的[回复模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#reply-mode)时，它可能不会变化。

## 工作区对象

工作区对象具有与频道对象相同的字段。在其 JSON 中，`type` 为 `slack_workspace`，`slack` 仅包含 `workspace_id`。

(See `beta_claude_tag_slack_workspace` on `beta/organization/claude_tag/slack_workspaces` in [the API reference](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_workspaces#beta_claude_tag_slack_workspace).)

[获取 Slack 工作区](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_workspaces/retrieve) 接受通过查找获得的 `slws_` ID：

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

## ID 何时变更

只有两种事件会更改 `slch_` 或 `slws_` ID，之后旧 ID 会返回 `404`：

* **移除：**&#x9891;道或工作区被移除后又重新进行初始设置。
* **替换：**&#x6709;人在[只读模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode)关闭时在 claude.ai 中重新对频道进行初始设置，这可能会替换其记录。

只有同时满足以下两个条件的频道才可能被替换：

* **初始设置时没有任何设置：**&#x4F8B;如，它是通过 Claude 的首次使用、在 Slack 中添加 Claude 或不带设置的请求而完成初始设置的。
* **此后没有存储任何内容：**&#x6B64;后没有人在其上存储设置或为其附加 Bundle。[代码频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#code-channels)初始使用的模型不算作已存储。有人在 Slack 中选择的回复模式也不算，即使读取时会返回它。

请以 Slack 自身的 ID 作为记录的键，以便您可以再次查找频道。要检查旧 ID，请参阅 Claude Tag API 故障排除中的[存储的频道或工作区 ID 返回 `404`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#stored-id-404)。

## 频道移除规则

[从 Claude Tag 中移除频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/remove-a-channel)的请求通常需要 Claude 处于关闭状态。具有[受限合规配置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#compliance-configuration-restricted)（例如零数据保留）的组织无法通过 API 关闭 Claude。其请求即使在 Claude 开启时也会移除频道。

在以下情况下，请求不会移除任何内容：

| 情况 | 结果 | 处理方式 |
| ----- | ----- | ----- |
| 该频道是[群组私信](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#group-direct-messages)。 | `400`，不带 `error_code` | 跳过它。 |
| 该频道具有组织所有者在 claude.ai 中管理的某些设置，例如[受限运行器池](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#restricted-pools)。 | `400`，不带 `error_code` | 请组织所有者在 claude.ai 中移除该频道。 |
| Claude 因频道自身的设置或继承的设置而处于开启状态。 | `400`，带 `slack_channel_enabled` | 在频道本身（而非其工作区）上关闭 Claude。 |
| API 无法读取检查 Claude 是否开启所需的设置。 | `503` | 重新发送请求。 |

两种不带 `error_code` 的 `400` 情况适用于所有组织，无论 Claude 是开启还是关闭。

频道的插件、技能和频道管理员不会阻止移除。请参阅[移除会删除哪些内容](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/remove-a-channel#after-removal)。

### 频道重置

要重置频道但保留其会话和记忆，请[清除每项设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings#clear-a-setting)，[回复模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#reply-mode)除外，因为它无法清除。如果请求返回 `runner_pool_restricted`，请在不带环境设置的情况下重新发送。重置后，频道会继承 Claude 是否开启的设置。如果还要移除其自身的 Bundle 附加，请[分离每个 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#detach)。

## Enterprise Grid

Slack Enterprise Grid 将多个工作区归于一家公司之下。Grid 本身不是此 API 的资源，在其中也没有 ID。

当您的组织与某个 Grid 存在活动连接时，它还拥有该 Grid 中所有未被其他组织连接的工作区。一旦此类工作区完成初始设置，API 就会像对待其他工作区一样对待它。

### 未完成初始设置的工作区

在完成初始设置之前，仅通过 Grid 归您所有的工作区在以下情况下会返回 `404`：

* 按其 [Slack 自身的 ID](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#ids) 筛选 List Slack Workspaces
* 列出其频道
* 查找其中未完成初始设置的频道

您仍然可以对该工作区中的频道进行初始设置。这样做也会以不带任何设置的方式对该工作区进行初始设置。

### 存储在 Grid ID 下的频道

与整个 Grid 共享的频道可能存储在 Grid 自身的 Slack ID 下，而不是工作区的 ID 下。Grid 的 ID 是其 [Slack 组织 ID](https://slack.com/help/articles/221769328-Locate-your-Slack-URL-or-ID)，以 `E` 开头。它就是此类频道的 `slack.workspace_id` (java: `slack.workspaceId`; php: `slack.workspaceID`; csharp, go: `Slack.WorkspaceID`)。要获取这些频道，请调用 [列出 Slack 频道](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_channels/list)，并将 Grid 的 ID 作为 `slack_workspace_id` (java: `slackWorkspaceId`; php: `slackWorkspaceID`; csharp, go: `SlackWorkspaceID`)。

### 存储在 Grid 上的设置

存储在 Grid ID 下的频道会继承所有者在 Grid 本身上存储的任何设置。[设置的来源](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#sources)会将其标记为 `slack_workspace`，但 Get Slack Workspace 对该来源的 ID 会返回 `404`。请在 claude.ai 中查看这些设置。

## 群组私信

群组私信的 Slack ID 与频道的 ID 具有相同的形式。在群组私信中使用 Claude 会像频道一样对它进行初始设置：它拥有 ID、会被列出并且可以读取。没有字段将其标记为群组私信，但被拒绝的更改的错误消息会指明这一点。

| 请求 | 结果 |
| ----- | ----- |
| 为未完成初始设置的群组私信发送初始设置请求 | `400` |
| 为已完成初始设置的群组私信发送不带 settings 对象的初始设置请求 | `200`，与读取相同 |
| 在初始设置请求或更新中发送设置 | `400` |
| 附加 Bundle | `400` |
| 分离由某人附加的 Bundle | 允许 |
| 移除它 | `400` |
