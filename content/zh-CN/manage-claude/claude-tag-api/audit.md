---
title: 审计 Claude Tag 设置
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/audit
description: 查看每个频道中适用哪些设置、每项设置的来源，以及 Bundle 附加在何处。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

频道的设置可能来自频道本身、其所在工作区，或您的 Slack 默认值（在 claude.ai 中设置的组织级值）。[Claude Tag API](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api) 会合并这些层级并指明每个值的来源，以便您检查 Claude 是否遵循您的策略。它还会显示每个 [Claude Tag Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles)（一组命名的访问权限，例如连接器和仓库）附加在何处。

## 何时审计 Claude Tag 设置

在以下情况下审计 Claude Tag 设置：

* 无法判断 Claude 为何在某个频道中表现如此
* 需要了解对敏感系统的访问权限附加在何处
* 必须报告 Claude 在每个频道中的配置方式

要根据您所维护的配置检查频道，请[从版本控制同步设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings#sync)。要了解是谁更改了某项设置，请使用 [Claude Tag 活动源事件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/activity-feed-events)。

## 读取频道中适用的设置

读取频道时将 `include_inherited` (java, php: `includeInherited`; csharp, go: `IncludeInherited`) 设置为 `true`，即可获取该频道中适用的设置。

示例需要在 `ANTHROPIC_API_KEY` 中提供来自 [Claude Tag API 前提条件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#prerequisites)的 Enterprise Admin API 密钥。审计只需要 `read:claude_tag` 作用域。

通过[按 Slack ID 查找](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#lookups)获取频道的 `slch_` ID。在 Enterprise Grid 中，还请尝试使用 Grid 的 ID。如果未找到任何结果，请改为带继承值[读取工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#workspace-object)。以下请求读取一个频道：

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
  // cargo add anthropic --features admin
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

在此响应中，Slack 默认值设置了指令，工作区关闭了 Claude，而频道设置了模型：

```json Response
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
    "model": "claude-opus-5-6",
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

要区分频道自身的值与继承的值，请检查 `sources` 中的[来源类型](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#source-types)。类型 `slack_default` 表示您的 Slack 默认值，`default` 表示内置值，因为没有任何层级设置该值。指令会合并每个层级的文本，因此其来源是一个列表。

没有端点可以列出某个频道或工作区的 Bundle，因此还请[查看 Bundle 附加在何处](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/audit#bundle-attachments)。

## 查看 Bundle 附加在何处

Bundle 的目标（target）是它附加到的频道和工作区。要列出这些目标，请发送您在[查找 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#list-bundles) 时获得的 ID：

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

  // 根据需要自动获取更多页面。
  foreach ($targets->pagingEachItem() as $target) {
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

在响应中，工作区目标也涵盖该工作区的频道：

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

[该列表是分页的](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#pagination)。目标并不会显示 [Claude 的全部访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/audit#considerations)。

## 审计每个频道

要根据您的策略检查您的组织，请按照以下步骤操作，并读取[每个列表的每一页](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#pagination)：

1. 调用 [列出 Slack 工作区](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_workspaces/list)，并将 `include_inherited` (java, php: `includeInherited`; csharp, go: `IncludeInherited`) 设置为 `true`。
2. 对于每个工作区，以相同方式调用 [列出 Slack 频道](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_channels/list)。发送工作区在 Slack 中自身的 ID（来自其 `slack.workspace_id` (java: `slack.workspaceId`; php: `slack.workspaceID`; csharp, go: `Slack.WorkspaceID`)），而不是其 `slws_` ID。
3. 如果您的组织连接了 Slack Enterprise Grid，还请列出[存储在 Grid ID 下的频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#grid-channels)。
4. 调用 [列出 Bundle](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/bundles/list) 并列出每个 Bundle 的目标。
5. 将每个目标的 `slch_` ID 与某个频道匹配，或将其 `slws_` ID 与某个工作区及该工作区的频道匹配。
6. 在 claude.ai 中检查[列表未包含的访问权限和频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/audit#considerations)。
7. 标记您的策略所禁止的设置和访问权限。例如，标记 Claude 处于开启状态的未经批准的频道，或[访客策略](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#guest-policy)为 `allow` 的情况。

如果有任何请求失败，请在 [Claude Tag API 故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting)中查找解决方法。

## 注意事项

通过 Claude Tag API 进行审计存在以下缺口：

* **目标仅显示频道和工作区：**&#x5728; claude.ai 中检查附加到其他对象的 Bundle，例如您的 Slack 默认值或[涵盖多个频道的规则](https://claude.com/docs/claude-tag/admins/attach-to-scope#attach-a-bundle-to-channels-by-name)。
* **部分 Bundle 未被列出：**&#x41;PI 不会包含 [Claude Tag 管理的 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-tag-managed)，例如它为某个频道创建的 Bundle。
* **部分频道未被列出：**&#x5217;表仅包含[已完成初始设置的频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#set-up-and-ownership)。其他频道不存储任何设置，因此遵循其所在工作区的设置。
* **部分 Grid 工作区未被列出：**&#x5728; claude.ai 中检查任何[未完成初始设置的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#grid-workspaces-not-set-up)。
* **共享频道可能有所不同：**&#x5728;[跨 Grid 工作区共享的频道](https://claude.com/docs/claude-tag/admins/restrict-access#channels-shared-across-workspaces-in-your-enterprise-grid)中，无论 API 返回什么，Claude 都可能仅使用您的 Slack 默认值。Claude 也可能因为在[另一个工作区下的同一频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#grid-inheritance)中被开启而处于开启状态。与另一个工作区共享频道也会[改变在该频道中适用的 Bundle](https://claude.com/docs/claude-tag/admins/attach-to-scope#attach-to-a-channel)。

## 参考

<CardGroup cols={2}>
  <Card title="Claude Tag 端点" icon="code-brackets" href="https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag">
    查阅每个端点的参数和响应
  </Card>

  <Card title="Claude Tag 设置值与继承" icon="sliders" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values">
    查阅每项设置的值、限制和继承规则
  </Card>

  <Card title="Claude Tag 频道和工作区规则" icon="book" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules">
    查阅初始设置、移除和 Enterprise Grid 规则
  </Card>

  <Card title="Claude Tag API 规则与限制" icon="list" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits">
    查阅作用域、ID、分页和速率限制
  </Card>
</CardGroup>
