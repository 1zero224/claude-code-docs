---
title: 更改 Claude Tag 设置
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings
description: 更改或清除 Slack 频道和工作区上的 Claude Tag 设置，仅在已批准的频道中开启 Claude，并从版本控制同步设置。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

Claude Tag 设置控制 Claude 是否在 Slack 中开启以及它的行为方式，例如它的指令和模型。使用 [Claude Tag API](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api) 更改这些设置，即可让 Claude 适配每个团队，而无需在 claude.ai 中逐个编辑频道。

## 何时调整 Claude Tag 设置

在以下情况下调整 Claude Tag 设置：

* 需要在某个频道中开启或关闭 Claude
* 希望工作区的所有频道具有相同的行为
* 必须先批准每个频道，Claude 才能在其中回答
* 将您的 Slack 配置保存在仓库中

默认情况下，频道会从其工作区以及您组织的 Slack 默认值[继承其设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#inheritance)，这些默认值由组织所有者在 claude.ai 中设置。当频道应遵循这些设置时，请保持该设置不变。

如果您已经在使用 Terraform，请改为[使用 Terraform 管理 Claude Tag](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform)。

## 更改频道的设置

找到频道的 `slch_` ID，并仅发送需要更改的设置。示例需要在 `ANTHROPIC_API_KEY` 中设置来自 [Claude Tag API 前提条件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#prerequisites)的 Enterprise Admin API 密钥。

<Steps>
  <Step title="查找频道">
    列出频道，并按 Slack 自身的工作区 ID 和频道 ID 进行筛选：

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
      // cargo add anthropic --features admin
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

    保存返回的频道 ID，它以 `slch_` 开头。

    如果列表为空，请[对该频道进行初始设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#basic-usage)以为其分配 ID。在 Slack Enterprise Grid 中，请先[在 Grid 的 ID 下](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#grid-channels)查找该频道。如果返回 `404`，请参阅[按 Slack ID 查找](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#lookups)。
  </Step>

  <Step title="更新频道">
    <Warning>
      更改频道的[访客策略](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#guest-policy)——即设置当有 Slack 访客在场时 Claude 的行为——可能会结束 Claude 在该频道中[正在运行的会话](https://claude.com/docs/claude-tag/concepts/glossary#session)。
    </Warning>

    发送 `slch_` ID 和需要更改的设置。此请求将 `enabled` (csharp, go: `Enabled`) 设置为 `false`，从而关闭 Claude，并保持其他设置不变：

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
        settings: { enabled: false }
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

    响应为该频道，包含其存储的设置，但不包含其继承的设置。
  </Step>
</Steps>

如果 API 拒绝了频道或工作区的某一项设置，它将不会存储任何设置。请在 [Claude Tag API 故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting)中查找解决方法。

## 更改工作区的设置

更改工作区的设置，可将其应用于每个未自行设置该项的频道。指令是例外：频道会将自己的指令添加到工作区的指令之上。

<Warning>
  更改工作区的[访客策略](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#guest-policy)可能会结束 Claude 在继承该策略的频道中正在运行的会话。
</Warning>

发送工作区的 `slws_` ID，该 ID 由 [列出 Slack 工作区](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_workspaces/list) 返回。此请求将访客策略设置为 `restrict`，这样当频道中有访客时，Claude 不会回答：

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
    settings: { guest_policy: { type: :restrict } }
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

## 清除设置

要让频道或工作区重新继承某项设置，请将其设置为 `null`。您未包含的设置会保留其值。清除已存储的 `false` 可能会开启 Claude。清除值为 `restrict` 的访客策略可能会使 Claude 在频道中有 Slack 访客时进行回答。

此请求清除频道的指令：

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
  import (
  	"context"
  	"fmt"
  	"log"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  	"github.com/anthropics/anthropic-sdk-go/v2/packages/param"
  )

  func main() {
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
  }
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
    settings: { instructions: nil }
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

响应中没有指令，仅应用继承的指令。

清除以下任一已存储值的请求会返回 `400`：

* [回复模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#reply-mode)，用于设置 Claude 参与频道的方式
* 属于[受限运行器池](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#restricted-pools)的环境，只有部分成员可以使用，由组织所有者在 claude.ai 中选择

## 仅在已批准的频道中开启 Claude

任何成员都可以邀请 Claude 加入公共频道。要将 Claude 限制在已批准的频道中，请在每个已批准的频道中开启它，并默认关闭它。

### 在频道中开启 Claude

要在已批准的频道中开启 Claude，请按以下步骤操作：

1. [对该频道进行初始设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#basic-usage)，并将 `enabled` (csharp, go: `Enabled`) 设置为 `true`。如果该频道已完成初始设置，它会保留其他设置。
2. 紧接着，[附加该频道所需的每个 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#attach)（一组命名的访问权限），使其第一个会话即可使用相应工具。

### 默认关闭 Claude

<Warning>
  这些步骤会在正在使用的频道中关闭 Claude，因此请先在已批准的频道中开启它。
</Warning>

这些步骤还会在群组私信中关闭 Claude。它们可能会在跨 Enterprise Grid 共享的已批准频道中关闭 Claude。

要在所有其他频道中关闭 Claude，请执行一次以下步骤：

1. 如果 [Claude Tag 只读模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode)已开启，请让组织所有者将其关闭。
2. 请所有者在 claude.ai 中 [Claude Tag 设置的 **Slack** 页面](https://claude.ai/admin-settings/claude-tag/channels/slack)上关闭默认设置 **Enable Claude Tag in Slack**。
3. 要阻止他人手动开启 Claude，请让所有者[开启只读模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode#turn-on)，该模式不会阻止 API 请求。
4. [审计每个频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/audit#audit-every-channel)和工作区。在每个存储了 `true` 的工作区和未批准频道上[清除设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings#clear-a-setting) `enabled` (csharp, go: `Enabled`)。

之后邀请 Claude 加入的频道会继承默认设置，因此 Claude 在其中保持关闭状态。

这些步骤不涵盖一对一私信。要限制这些私信或 Grid 的共享频道，请参阅 Claude Tag 文档中的[将 Claude Tag 限制在特定频道](https://claude.com/docs/claude-tag/admins/restrict-access#limit-claude-tag-to-specific-channels)。

## 从版本控制同步设置

<Warning>
  同步可能会结束正在运行的会话，或使 Claude 在之前不回答的地方进行回答。
</Warning>

同步之前，请检查以下更改：

* 更改访客策略可能会结束正在运行的会话。
* 清除已存储的 `false` 可能会开启 Claude。
* 清除值为 `restrict` 的访客策略可能会使 Claude 在频道中有 Slack 访客时进行回答。

要使您的频道与配置保持一致，请按以下步骤操作：

1. 以 Slack 自身的 ID 作为配置的键，并通过这些 ID [查找每个频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings#change-a-channel)。对任何缺失的频道进行初始设置。
2. 将每个返回频道的[已存储值](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#stored-and-inherited)与您的配置进行比较。
3. 发送存在差异的设置，并清除您的配置中未声明的设置。

第 3 步有两个例外：

* **回复模式：** 您无法清除它，因此除非您的配置声明了回复模式，否则请不要包含它。
* **受限运行器池：** 如果 API 以 `runner_pool_restricted` 拒绝该环境，请重新发送其他设置，并将差异报告给组织所有者。

要在两次运行之间阻止大多数手动更改，请让组织所有者[开启只读模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode#turn-on)。

## 参考

<CardGroup cols={2}>
  <Card title="Slack 频道端点" icon="code-brackets" href="https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_channels">
    查看频道的请求
  </Card>

  <Card title="Slack 工作区端点" icon="code-brackets" href="https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_workspaces">
    查看工作区的请求
  </Card>

  <Card title="Claude Tag 设置值与继承" icon="sliders" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values">
    查看每项设置的值、限制和继承规则
  </Card>

  <Card title="Claude Tag 频道和工作区规则" icon="book" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules">
    查看初始设置、移除和 Enterprise Grid 规则
  </Card>
</CardGroup>
