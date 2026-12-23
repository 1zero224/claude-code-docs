---
title: Claude Tag API
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api
description: 更改和审计 Claude Tag 针对 Slack 频道和工作区的设置，并控制 Claude 在其中可以访问的内容。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

[Claude Tag](https://claude.com/docs/claude-tag/overview) 是在 Slack 中作为团队成员工作的 Claude：有人在频道中提及 Claude，Claude 就会在该线程中回答。如果每个新项目都有一个频道，而 Claude 在每个频道中都需要不同的指令，该怎么办？借助 Claude Tag API，您自己的系统可以配置和审计这些频道，无需任何人手动操作。

## 何时使用 Claude Tag API

在以下情况下使用 Claude Tag API：

* 希望[仅在已批准的频道中开启 Claude](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings#approved-channels)
* 将[配置保存在版本控制中](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings#sync)
* 希望[使用 Terraform 管理 Claude Tag](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform)
* 必须[审计 Claude Tag 设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/audit)
* 希望通过脚本[为频道提供其工具](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#attach)

部分[任务仍在 claude.ai 中进行](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#stays-in-claude-ai)，例如连接 Slack 工作区。

## Claude Tag API 的工作原理

Claude Tag 设置存在于三个层级：您组织在 claude.ai 中的 Slack 默认值、每个工作区以及每个频道。每项设置都有其自己的[继承规则](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#inheritance)。例如，频道可以开启 Claude，而其工作区保持 Claude 关闭。频道的指令会追加到其工作区的指令之后。

[Claude Tag Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles) 是一组对您的工具的具名访问权限。Claude Tag API 可将其附加到频道或工作区。该 API 还可以更改 Bundle 的指令、[GitHub 仓库](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-repositories)、[加载的插件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-plugins)、[服务凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credentials)以及[允许或阻止的域名](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domains)。

```mermaid
flowchart LR
  accTitle: Claude Tag settings levels and Bundles
  accDescr: A Slack workspace inherits settings from the Slack defaults, and a Slack channel inherits settings from its workspace. A Bundle can be attached to a workspace or to a channel.
  defaults["Slack defaults"] -->|inherited by| workspace["Slack workspace"]
  workspace -->|inherited by| channel["Slack channel"]
  bundle["Bundle"] -.->|attached to| workspace
  bundle -.->|attached to| channel
```

## 开始之前

您需要以下内容：

* **与 Slack 的连接：**[设置 Claude Tag](https://claude.com/docs/claude-tag/admins/setup-overview)，并至少连接一个 Slack 工作区或 Enterprise Grid。
* **密钥：**&#x8BF7;您的主要所有者[创建 Enterprise Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization)，该密钥需具有 `read:claude_tag` 作用域，若要进行更改还需 `write:claude_tag`。示例从 `ANTHROPIC_API_KEY` 读取该密钥。
* **`experimental-claude-tag-2026-10-21` beta：**&#x5728;每个请求的 [beta 标头](https://platform.claude.com/docs/zh-CN/api/beta-headers)中发送它。SDK 和 [`ant` CLI](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart) 会为您发送。

## 基本用法

对频道进行初始设置可以为其在此 API 中分配一个 ID 并存储其设置。初始设置不会将 Claude 添加到 Slack 中的频道。

<Steps>
  <Step title="列出您的 Slack 工作区">
    若要获取 Slack 自身为您的工作区分配的 ID，请列出您已连接的工作区：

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

      // 根据需要自动获取更多页面。
      foreach ($workspaces->pagingEachItem() as $workspace) {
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

    从响应中复制 `slack.workspace_id`：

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
            "instructions": "Keep answers brief.",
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
  </Step>

  <Step title="对频道进行初始设置">
    <Warning>
      如果频道已完成初始设置，此请求会替换您发送的设置，并保留其他设置。
    </Warning>

    发送 Slack 的工作区 ID、Slack 中频道详细信息里的频道 ID 以及任何设置。此请求存储指令：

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
        slack: { workspace_id: "T01ABCD2EFG", channel_id: "C05HJKL6MNP" },
        settings: { instructions: "Answer in the language of the question." }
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

    响应即为该频道：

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
  </Step>
</Steps>

频道的 JSON 包含以下字段：

* **`id`：**&#x53D1;送此 ID（而不是 Slack 的 ID）来[更改 Claude Tag 设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings)。
* **`settings`：**&#x4EC5;包含频道存储的内容，而不包含其继承的内容。
* **`sources`：**&#x6307;明每个存储值来自哪个层级。

由于 `enabled` 为 `null`，此频道会继承 Claude 是否开启。若要确认，请[读取频道中适用的设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/audit#read-what-applies)。

## 注意事项

请为以下情况做好规划：

* **密钥的有效期长于其创建者：**&#x45;nterprise Admin API 密钥属于组织，在创建者离开后仍然有效。请勿共享该密钥，也不要将其提交到源代码管理中。
* **个人也会更改相同的设置：**&#x4EE5;较晚的更改为准，无论它来自 API、claude.ai 还是 Slack。若要阻止大多数手动更改，请使用 [Claude Tag 只读模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode)。
* **移除操作无法撤销：**&#x5F53;您[从 Claude Tag 中移除频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/remove-a-channel)时，会删除该[频道的会话](https://claude.com/docs/claude-tag/concepts/glossary#session)和记忆。

## 可用性

Claude Tag API 仅适用于 Claude Enterprise 组织。具有[受限合规配置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#compliance-configuration-restricted)（例如零数据保留）的组织只能发送 `GET` 和 `DELETE` 请求。

## 有关 Claude Tag API 的更多内容

<CardGroup cols={2}>
  <Card title="更改 Claude Tag 设置" icon="settings" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings">
    更改 Claude 在频道或工作区中的行为
  </Card>

  <Card title="审计 Claude Tag 设置" icon="magnifying-glass" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/audit">
    查看哪些设置生效以及每项设置的来源
  </Card>

  <Card title="Claude Tag Bundle" icon="stack" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles">
    让 Claude 访问您的工具
  </Card>

  <Card title="Claude Tag API 故障排除" icon="wrench" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting">
    为失败的请求找到对应的解决方法
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="Claude Tag 端点" icon="code-brackets" href="https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag">
    查阅端点参数和响应
  </Card>

  <Card title="Claude Tag 设置值与继承" icon="sliders" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values">
    查阅每项设置的取值、限制和继承规则
  </Card>

  <Card title="Claude Tag 频道和工作区规则" icon="book" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules">
    查阅初始设置、移除和 Enterprise Grid 规则
  </Card>

  <Card title="Claude Tag API 规则与限制" icon="list" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits">
    查阅作用域、ID、分页和速率限制
  </Card>

  <Card title="Claude Tag Bundle 规则与限制" icon="stack" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits">
    查阅 API 接受或拒绝 Bundle 更改的原因
  </Card>

  <Card title="Claude Tag 凭据字段和规则" icon="key" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules">
    查阅凭据端点、类型和限制
  </Card>

  <Card title="Claude Tag 域名字段和规则" icon="link" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules">
    查阅域名端点、匹配字段和限制
  </Card>

  <Card title="Claude Tag 活动源事件" icon="clock" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/activity-feed-events">
    查阅更改所记录的事件
  </Card>
</CardGroup>
