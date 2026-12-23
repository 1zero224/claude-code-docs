---
title: 从 Claude Tag 中移除频道
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/remove-a-channel
description: 从 Claude Tag 中删除 Slack 频道的设置、会话和记忆。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

移除频道会从 Claude Tag 中删除数据，包括该频道的设置、会话和记忆。[Claude Tag API](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api) 执行的移除操作与组织所有者在 claude.ai 中执行的移除操作相同。移除不会删除、归档或更改 Slack 频道或其中的任何消息。

## 何时移除频道

在以下情况下移除频道：

* 停用曾使用 Claude 的频道
* 不再需要某个频道的会话或记忆

如果要让 Claude 不在某个频道中运行，请改为[更改该频道的设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings#change-a-channel)以关闭 Claude。如果要清除其设置但保留其会话和记忆，请执行[频道重置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#reset)。

## 频道移除的工作原理

移除会从 Claude Tag 中删除以下内容：

* 该频道存储的设置和 [Bundle 附加](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#attach)，但不包括 Bundle 本身或其内容
* API 不显示的该频道配置，例如其自身的插件、技能和[频道管理员](https://claude.com/docs/claude-tag/concepts/glossary#channel-manager)列表
* 其 [Claude Tag 会话](https://claude.com/docs/claude-tag/concepts/glossary#session)及其对话记录，包括正在运行的会话
* 其记忆，即 Claude 在会话之间保留的关于该频道的信息
* 其例程（定时任务）以及从该频道发布的 Artifacts

部分数据可能会保留，包括以下内容：

* 一些已重新启动或已过期的会话及其对话记录
* 现在归某个人所有的 Artifacts，或在频道获得其[当前 ID](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#id-changes) 之前发布的 Artifacts
* Claude 从该频道保存的[工作区笔记](https://claude.com/docs/claude-tag/users/memory#channel-and-workspace-memory)
* 您的自托管运行器上的文件
* 跨 [Enterprise Grid](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#enterprise-grid) 共享的频道的记忆和其他数据

有关删除数据的其他方式，请参阅 Claude Tag 文档中的[删除数据或请求删除](https://claude.com/docs/claude-tag/concepts/data-lifecycle#delete-data-or-request-deletion)。

已移除的频道没有自己的设置，因此它会[继承 Claude 是否开启](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#inheritance)，例如从其 Slack 工作区继承。移除不会更改继承的值：

* **关闭：** Claude 在该频道中保持关闭。
* **开启：** Claude 会在下次被提及时作出回应。该提及会以新的 ID 重新对该频道进行初始设置，该频道没有自己的设置，也不包含任何已删除的记忆。

## 基本用法

在频道中关闭 Claude，检查它继承的内容，然后将其移除。该示例需要在 `ANTHROPIC_API_KEY` 中提供 [Claude Tag API 前提条件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#prerequisites)中的 Enterprise Admin API 密钥。

为了保护正在使用的频道，当 Claude 处于开启状态时，API 通常会拒绝移除请求。

<Steps>
  <Step title="在频道中关闭 Claude">
    按照[更改频道的设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings#change-a-channel)找到其 `slch_` ID，并将 `enabled` (csharp, go: `Enabled`) 设置为 `false`。

    如果使用[受限的合规配置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#compliance-configuration-restricted)（例如零数据保留），则只需找到 ID。您无法更改该设置，并且即使 Claude 处于开启状态，移除操作也能执行。
  </Step>

  <Step title="检查频道继承的内容">
    如果 Claude 必须保持关闭，请调用 [列出 Slack 工作区](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_workspaces/list)，将 `include_inherited` (java, php: `includeInherited`; csharp, go: `IncludeInherited`) 设置为 `true`，然后找到该频道所在的工作区。如果其 `enabled` (csharp, go: `Enabled`) 设置为 `true`，移除会重新开启 Claude，因此请保留该频道。

    对于[跨 Enterprise Grid 共享的频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#grid-inheritance)，此检查是不够的。如果 Claude 必须保持关闭，请保留此类频道并[在其中限制 Claude](https://claude.com/docs/claude-tag/admins/restrict-access#limit-claude-in-a-channel-shared-across-workspaces)。
  </Step>

  <Step title="发送移除请求">
    <Warning>
      移除操作无法撤销，它会[删除该频道的配置、会话、记忆、例程和 Artifacts](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/remove-a-channel#after-removal)。
    </Warning>

    请先在 claude.ai 中检查该频道，因为移除还会删除 API 不显示的配置，例如该频道的插件列表。

    接下来，[导出](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-remote-sessions)您必须保留的所有对话记录。这些对话记录通过频道的 [agent ID](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/activity-feed-events#ids) 来标识该频道。

    然后，使用 `slch_` ID 发送删除请求：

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

      deleted = client.beta.organization.claude_tag.slack_channels.delete(
          "slch_011CZkZmRt4vNq8sHbYw2KdX"
      )

      print(deleted.slack_channel_id)
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const deletedChannel = await client.beta.organization.claudeTag.slackChannels.delete(
        "slch_011CZkZmRt4vNq8sHbYw2KdX"
      );

      console.log(deletedChannel.slack_channel_id);
      ```

      ```csharp C#
      AnthropicClient client = new();

      var deletedChannel = await client.Beta.Organization.ClaudeTag.SlackChannels.Delete(
          "slch_011CZkZmRt4vNq8sHbYw2KdX"
      );

      Console.WriteLine(deletedChannel.SlackChannelID);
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

      fmt.Println(deletedChannel.SlackChannelID)
      ```

      ```java Java
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var deletedChannel = client.beta().organization().claudeTag().slackChannels()
          .delete("slch_011CZkZmRt4vNq8sHbYw2KdX");

      IO.println(deletedChannel.slackChannelId());
      ```

      ```php PHP
      $client = new Client();

      $deletedChannel = $client->beta->organization->claudeTag->slackChannels->delete(
          id: 'slch_011CZkZmRt4vNq8sHbYw2KdX',
      );

      echo "{$deletedChannel->slackChannelID}\n";
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      deleted_channel = client.beta.organization.claude_tag.slack_channels.delete(
        "slch_011CZkZmRt4vNq8sHbYw2KdX"
      )

      puts deleted_channel.slack_channel_id
      ```

      ```rust Rust
      // cargo add anthropic --features admin
      let client = Client::from_env()?;

      let deleted_channel = client
          .beta()
          .organization()
          .claude_tag()
          .slack_channels()
          .delete("slch_011CZkZmRt4vNq8sHbYw2KdX")
          .await?;

      if let Some(id) = &deleted_channel.slack_channel_id {
          println!("{id}");
      }
      ```
    </CodeGroup>

    响应会确认移除：

    ```json Response
    {
      "type": "slack_channel_deleted",
      "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
      "id": "slch_011CZkZmRt4vNq8sHbYw2KdX"
    }
    ```
  </Step>
</Steps>

从此以后，使用该频道 ID 的请求将返回 `404`。其设置和 Bundle 附加会立即消失，其余内容会在后台删除。

如果移除返回 `400`，请查看[频道移除规则](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#cannot-remove)。对于其他失败情况，请参阅 [Claude Tag API 故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting)。

## 参考

<CardGroup cols={2}>
  <Card title="Remove Slack Channel" icon="code-brackets" href="https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_channels/delete">
    查阅该端点的参数和响应
  </Card>

  <Card title="Claude Tag 频道和工作区规则" icon="book" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules">
    查阅初始设置、移除和 Enterprise Grid 规则
  </Card>
</CardGroup>
