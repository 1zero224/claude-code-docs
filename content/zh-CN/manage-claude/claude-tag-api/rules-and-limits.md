---
title: Claude Tag API 规则与限制
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits
description: 适用于所有 Claude Tag API 端点的规则：作用域、标头、保留在 claude.ai 中的任务、ID、重复更改、分页、速率限制以及无法识别的值。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

## 密钥和作用域

[Claude Tag API](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api) 接受具有以下一个或两个 “scope”（作用域）的 [Enterprise Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization)。其他作用域均不授予访问权限。示例从 `ANTHROPIC_API_KEY` 读取密钥。

| 作用域 | 授予 |
| ----- | ----- |
| `read:claude_tag` | 所有 `GET` 端点 |
| `write:claude_tag` | 所有 `POST` 和 `DELETE` 端点 |

`write:claude_tag` 作用域不授予读取权限。即使密钥仅具有该作用域，更改请求的响应中仍会包含被更改的资源。

您的主要所有者在 claude.ai 中 **组织设置 > API** 下的 [API 设置](https://claude.ai/admin-settings/api-access)页面创建密钥。在 Claude Console 中创建的密钥无法使用。

该密钥必须属于您的整个 Claude Enterprise 组织。每个请求都作用于密钥所属的组织，且任何请求都不需要指定组织。

## 客户端和标头

SDK 在 `client.beta.organization.claude_tag` (typescript: `client.beta.organization.claudeTag`; csharp, go: `client.Beta.Organization.ClaudeTag`; java: `client.beta().organization().claudeTag()`; php: `$client->beta->organization->claudeTag`; rust: `client.beta().organization().claude_tag()`) 下公开这些端点。[`ant` CLI](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart) 在 `ant beta:organization:claude-tag` 下公开这些端点。两者都会为您发送 `anthropic-version` 和 `anthropic-beta` 标头。

cURL 请求携带以下标头：

| 标头 | 值 | 发送于 |
| ----- | ----- | ----- |
| `x-api-key` | 您的密钥 | 每个请求 |
| `anthropic-version` | `2026-10-21` | 每个请求 |
| `anthropic-beta` | `experimental-claude-tag-2026-10-21` | 每个请求 |
| `content-type` | `application/json` | 带有 JSON 正文的请求 |

如果没有 beta 标头，[每个请求都会返回 `404`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#every-request-404)，就像端点不存在一样。有关 `anthropic-version` 可接受的值，请参阅 [API 版本](https://platform.claude.com/docs/zh-CN/api/versioning)。

API 会忽略 `anthropic-workspace-id` 标头，因为 Claude Tag 中的任何内容都不属于 Claude Platform 工作区。

## 保留在 claude.ai 中的任务

Claude Tag 是 claude.ai 的产品，与 Claude Console 以及 Claude Platform 的组织、工作区和 API 使用无关。

Claude Tag API 用于管理 Slack 中的 Claude Tag。部分任务仍需在 claude.ai 中完成，包括：

* 连接或断开 Slack 工作区或 [Enterprise Grid](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#enterprise-grid)
* 更改组织的 Slack 默认值（Claude Tag 设置中的 **Slack** 页面）
* 删除 [Claude Tag Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles)
* 管理 Claude Tag 支出限额
* 更改不属于 [API 的六项设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#settings)的 Claude Tag 设置

## ID

`slack_channel_id` (java: `slackChannelId`; php: `slackChannelID`; csharp, go: `SlackChannelID`) 和 `slack_workspace_id` (java: `slackWorkspaceId`; php: `slackWorkspaceID`; csharp, go: `SlackWorkspaceID`) 各有两种含义：

* **在查询参数中：**&#x5B83;是 Slack 自己的 ID。
* **在请求正文或响应中：**&#x5B83;是此 API 颁发的 `id`。

在正文或响应中，Slack 自己的 ID 始终位于 `slack` 下。Slack 的 API 将工作区称为 team，因此其工作区 ID 就是 team ID。以 `wrkspc_` 开头的 Claude Platform 工作区 ID 与此无关。

| ID | 开头 | 出现位置 |
| ----- | ----- | ----- |
| 此 API 的频道 ID | `slch_` | 频道上的 `id`，正文和响应中的 `slack_channel_id` |
| 此 API 的工作区 ID | `slws_` | 工作区上的 `id`，正文和响应中的 `slack_workspace_id` |
| Bundle | `capp_` | Bundle 上的 `id`，路径中的 `{bundle_id}` |
| [Bundle 目标](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#how) | `btgt_` | Bundle 目标上的 `id`，路径中的 `{target_id}` |
| [Bundle 凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credentials) | `apc_` | 凭据上的 `id`，路径中的 `{credential_id}` |
| [域名条目](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domains) | `apr_` | 域名条目上的 `id`，路径中的 `{domain_id}` |
| Slack 自己的工作区 ID | `T`，Grid 则为 `E` | `slack.workspace_id`，`slack_workspace_id` 查询参数 |
| Slack 自己的频道 ID | `C` 或 `G` | `slack.channel_id`，`slack_channel_id` 查询参数 |

### 无效和未知的 ID

不是其类型有效标识符的 `id` 会返回 `400`。有效的标识符在以下情况下返回 `404`：

* **频道或工作区：**&#x5B83;不指向您组织的任何频道或工作区。
* **Bundle：**&#x5B83;不存在或属于其他组织。格式正确的请求即使存在其他错误，也会收到此 `404`。
* **Bundle 目标：**&#x5B83;属于另一个 Bundle、已被分离，或者指向的频道或工作区已不再[在 Claude Tag 中处于已完成初始设置的状态](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#set-up-and-ownership)。
* **凭据或域名条目：**&#x8DEF;径中的 Bundle 不包含它。

查询参数中或请求正文 `slack` 下的 Slack 自己的 ID 在以下情况下返回 `400`：

* 它以错误的字母开头，例如 `slch_` 或 `slws_` ID。
* 它的首字母之后包含除大写字母和数字以外的任何字符。
* 它的长度超过 32 个字符。

## 重复和重叠的更改

没有端点接受 `Idempotency-Key`。重复创建 Bundle 的请求会创建第二个 Bundle。如果该请求超时或返回 `5xx` 错误，请稍等片刻并[列出您的 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#list-bundles)，然后再重新发送。

其他所有更改都可以安全地重复：

* 重复的请求会使资源保持第一次请求后的状态。例如，再次附加 Bundle 会返回 `200` 以及现有的 Bundle 目标。
* 再次添加相同的凭据或域名条目不会产生重复项。它会返回 `409` 以及 [`credential_already_exists`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#credential-already-exists) 或 [`domain_already_exists`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#domain-already-exists)。
* 不做任何修改的请求不会写入任何内容，除非它发送了凭据的机密。发送机密的请求总是会更新凭据的 `updated_at` (java, php: `updatedAt`; csharp, go: `UpdatedAt`)。
* 重复的 `DELETE` 会返回 `404`，因为资源已不存在。当有人在 claude.ai 中替换凭据的机密后，[该凭据的 ID 也会返回 `404`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#credential-id-404)。

当两个调用方更改同一设置或同一 [Bundle 的指令](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#instructions)时，结果取决于时序：

* **先后进行：**&#x6700;后一次写入生效。没有请求接受前置条件，因此您的写入会覆盖自您读取以来所做的更改。
* **在您的请求运行期间：**&#x60A8;的请求可能会返回 [`409` 冲突错误](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#409)。

## 分页

每个列表都按 `created_at` (java, php: `createdAt`; csharp, go: `CreatedAt`) 从新到旧排序，且不提供其他排序方式。

`limit` (csharp, go: `Limit`) 设置页面大小。默认值为 20，超出 1–100 范围的值在所有列表上都会返回 `400`。

当仍有更多页面时，响应中会包含一个 “cursor”（游标），即 JSON 中的 `next_page`。要获取其余内容，请遵循以下规则：

* 在下一个请求中将游标原样作为 `page` (csharp, go: `Page`) 传递。
* 保持其他查询参数不变。更改用于选择[存储值或继承值](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#stored-and-inherited)的 `include_inherited` (java, php: `includeInherited`; csharp, go: `IncludeInherited`) 会返回 `400`。
* 重复请求，直到响应中没有游标，即 JSON 中的 `"next_page": null`。
* 不要在页面较短时停止。一页频道所包含的频道数可能少于限制值，甚至为零，但仍然带有游标。
* 不要解析、修改或构造游标。

SDK 的[自动分页迭代器](https://platform.claude.com/docs/zh-CN/api/overview#pagination)和 CLI 会为您请求更多页面，因此限制值不会限制总数。使用 cURL 或 CLI 的 `--format raw` 时，请自行请求每一页。

此示例使用 Slack 自己的工作区 ID 分页遍历工作区的频道：

<CodeGroup>
  ```bash cURL
  # 第一页
  curl "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels?slack_workspace_id=T01ABCD2EFG" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"

  # 下一页：将 page 设置为上一个响应的 next_page
  curl "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels?slack_workspace_id=T01ABCD2EFG&page=page_xK9f2LqT7vNw3pRzBd8sHy" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:slack-channels list \
    --slack-workspace-id T01ABCD2EFG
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

  // 根据需要自动获取更多页面。
  foreach ($channels->pagingEachItem() as $channel) {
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
  // cargo add anthropic --features admin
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

添加 `slack_channel_id` (java: `slackChannelId`; php: `slackChannelID`; csharp, go: `SlackChannelID`) 后，列表请求会[查找单个频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#lookups)且不分页。它会忽略游标和任何有效的限制值，其响应中也没有游标。

## 速率限制

每个组织有两个预算，其所有密钥共享这两个预算。它们独立于组织的其他 Admin API 限制。每个预算允许一次突发，然后以稳定的速率补充。

| 限制 | 值 | 达到限制时 |
| ----- | ----- | ----- |
| 读取（所有 `GET`） | 突发 120 次，之后每秒 2 次 | `429 Too Many Requests` |
| 更改（所有 `POST` 和 `DELETE`） | 突发 60 次，之后每秒 1 次 | `429 Too Many Requests` |

对频道进行初始设置的请求也可能因 Slack 自身的速率限制而返回 `429`。收到任何 `429` 后，请等待 `retry-after` 标头中指定的秒数，然后重新发送请求。

一旦 API 根据预算检查了请求，无论响应状态如何，响应中都会包含该预算的以下标头：

* `anthropic-ratelimit-requests-limit`
* `anthropic-ratelimit-requests-remaining`
* `anthropic-ratelimit-requests-reset`

在该检查之前被拒绝的请求不会收到这些标头，例如以下情况：

* 其密钥、作用域或标头有误。
* 您的组织没有此 API，因此[每个请求都返回 `404`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#every-request-404)。
* 您的组织未启用更改功能或具有受限的合规配置，因此会收到[访问错误](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#access-errors)。

## 无法识别的值

以下字段可能随时新增值：

* [访客策略](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#guest-policy)或[回复模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#reply-mode)的 `type`
* [设置来源](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#source-types)或 Bundle 目标的 `type`
* 凭据身份验证或域名条目操作的 `type`
* 错误的 `error.details.error_code`

编写代码时，请将无法识别的值作为普通字符串接受，而不是因此失败。对于无法识别的 `error_code`，请根据其 HTTP 状态处理响应。
