---
title: 管理 Claude Tag Bundle 的插件
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-plugins
description: 读取、添加和移除 Bundle 加载的插件，或阻止某个插件在 Slack 中加载。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

[Claude Tag Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles) 在其所附加的 Slack 频道和工作区中为 Claude 提供工具。它可以将插件加载到 [Claude 的会话](https://claude.com/docs/claude-tag/concepts/glossary#session)中，添加 skills、hooks 和 MCP 服务器等[插件组件](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#plugins-and-components)。从您自己的系统管理 Bundle 的插件，让 Claude 在 Slack 中掌握每个团队的工作流程。

## 何时使用 Bundle 插件

在以下情况下使用 Bundle 插件：

* 维护一份受版本控制的插件列表，列出 Claude 应在 Slack 中加载的插件
* 通过流水线（pipeline）为团队提供插件
* 需要让某个插件停止在 Slack 中加载

要上传插件或更改其内容，请使用[插件 API](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api)。

## 开始之前

除了 [Claude Tag API 前提条件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#prerequisites)之外，您还需要以下内容：

* **一个 Enterprise Admin API 密钥：** 将其放入 `ANTHROPIC_API_KEY`。它需要以下作用域（scope）：

  * `read:claude_tag`，用于读取 Bundle 的插件
  * `write:claude_tag`，用于更改插件
  * `read:plugins`，用于查找您组织的插件 ID

* **一个 Bundle ID：** [查找 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#list-bundles) 以获取其 `capp_` ID。

## 读取 Bundle 的插件

发送 Bundle 的 ID 以获取其插件列表：

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/plugins" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:plugins retrieve \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq
  ```

  ```python Python
  client = anthropic.Anthropic()

  result = client.beta.organization.claude_tag.bundles.plugins.retrieve(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  )

  for plugin_id in result.plugin_ids:
      print(plugin_id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const result = await client.beta.organization.claudeTag.bundles.plugins.retrieve(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  for (const pluginId of result.plugin_ids) {
    console.log(pluginId);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var result = await client.Beta.Organization.ClaudeTag.Bundles.Plugins.Retrieve(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  foreach (var pluginId in result.PluginIds)
  {
      Console.WriteLine(pluginId);
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  result, err := client.Beta.Organization.ClaudeTag.Bundles.Plugins.Get(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundlePluginGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for _, pluginID := range result.PluginIDs {
  	fmt.Println(pluginID)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var result = client.beta().organization().claudeTag().bundles().plugins()
      .retrieve("capp_011CZkZjLP1cWxj5EtMmdgbq");

  result.pluginIds().forEach(IO::println);
  ```

  ```php PHP
  $client = new Client();

  $result = $client->beta->organization->claudeTag->bundles->plugins->retrieve(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  foreach ($result->pluginIDs as $pluginID) {
      echo "{$pluginID}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  result = client.beta.organization.claude_tag.bundles.plugins.retrieve(bundle_id)

  puts result.plugin_ids
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  let client = Client::from_env()?;

  let result = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .plugins()
      .retrieve("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .await?;

  for plugin_id in result.plugin_ids {
      println!("{plugin_id}");
  }
  ```
</CodeGroup>

JSON 响应在 `plugin_ids` 中列出每个插件的 ID：

```json Response
{
  "type": "bundle_plugins",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "plugin_ids": ["plugin_01Hq3vX8kZcN2mB7pR4tY9wL"]
}
```

该列表可能包含[不会加载的插件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#plugin-reads)，例如已删除的插件。

## 查找插件 ID

要添加插件，您需要其 ID，该 ID 以 `plugin_` 开头。在哪里找到它取决于插件的发布者：

* **您的组织：** 使用 插件 API [列出插件](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#list-plugins)，按 `owner_type=organization` 筛选，并获取每个插件的 `id`。
* **Anthropic：** 插件 API 不会列出这些插件。[读取](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-plugins#read)应运行该插件的 Bundle 的插件，然后在 claude.ai 中将其添加到该 Bundle。再次读取以找到新 ID，该 ID 也适用于其他 Bundle。

对于不满足[添加插件条件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#plugins-you-can-add)的插件，API 会拒绝添加。

## 添加或移除插件

更新会替换 Bundle 的整个插件列表。它还会产生以下影响：

* **添加的插件会运行代码：** 它们的 hooks 和 MCP 服务器会在使用该 Bundle 的会话中运行。
* **工作可能被中断：** 更新可能会结束使用该 Bundle 的频道中正在运行的会话，并启动一个新会话取而代之。
* **移除可能难以撤销：** API 无法重新添加某些[已移除的插件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#removed-plugins)，例如仅限于某一成员组的插件。[更改受限的组织](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations)可能无法重新添加任何插件。

<Warning>
  更新会移除您遗漏的每个插件，包括在您读取列表之后于 claude.ai 中添加的插件。
</Warning>

发送一份来自最新读取结果的完整列表，并在其中添加或省略某个 ID。您可以将不会加载的条目一并发回。以下请求在上一个响应的列表中添加第二个插件：

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/plugins" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{
      "plugin_ids": [
        "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
        "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"
      ]
    }'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:plugins update \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --plugin-id plugin_01Hq3vX8kZcN2mB7pR4tY9wL \
    --plugin-id plugin_01Mr2wP7sU3aJ8vX5cY6nS9t
  ```

  ```python Python
  client = anthropic.Anthropic()

  result = client.beta.organization.claude_tag.bundles.plugins.update(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      plugin_ids=["plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"],
  )

  for plugin_id in result.plugin_ids:
      print(plugin_id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const result = await client.beta.organization.claudeTag.bundles.plugins.update(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    { plugin_ids: ["plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"] }
  );

  for (const pluginId of result.plugin_ids) {
    console.log(pluginId);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var result = await client.Beta.Organization.ClaudeTag.Bundles.Plugins.Update(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new() { PluginIds = ["plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"] }
  );

  foreach (var pluginId in result.PluginIds)
  {
      Console.WriteLine(pluginId);
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  result, err := client.Beta.Organization.ClaudeTag.Bundles.Plugins.Update(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundlePluginUpdateParams{
  		// 要清空列表，请使用 []string{}。nil 切片会被省略，不会产生任何更改。
  		PluginIDs: []string{"plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for _, pluginID := range result.PluginIDs {
  	fmt.Println(pluginID)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.plugins.PluginUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = PluginUpdateParams.builder()
          .pluginIds(List.of("plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"))
          .build();
      var result = client.beta().organization().claudeTag().bundles().plugins()
          .update("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      result.pluginIds().forEach(IO::println);
  }
  ```

  ```php PHP
  $client = new Client();

  $result = $client->beta->organization->claudeTag->bundles->plugins->update(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      pluginIDs: ['plugin_01Hq3vX8kZcN2mB7pR4tY9wL', 'plugin_01Mr2wP7sU3aJ8vX5cY6nS9t'],
  );

  foreach ($result->pluginIDs as $pluginID) {
      echo "{$pluginID}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  result = client.beta.organization.claude_tag.bundles.plugins.update(
    bundle_id,
    plugin_ids: ["plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"]
  )

  puts result.plugin_ids
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = PluginUpdateParams::new("capp_011CZkZjLP1cWxj5EtMmdgbq").plugin_ids([
      "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
      "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t",
  ]);
  let result = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .plugins()
      .update(params)
      .await?;

  for plugin_id in result.plugin_ids {
      println!("{plugin_id}");
  }
  ```
</CodeGroup>

响应包含新的列表：

```json Response
{
  "type": "bundle_plugins",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "plugin_ids": ["plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"]
}
```

空列表会移除所有插件，[插件更新规则](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#plugin-updates)说明了如何发送空列表。

如果请求失败，请在 [Claude Tag API 故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting)中查找解决方法。

## 阻止插件加载

即使 Bundle 中某个插件的[安装设置](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#installation-settings)将其设为 `not_available` 或仅限于某一成员组，该插件仍可能继续加载。

以下步骤会从所有添加了该插件的位置移除它，但已在运行的会话可能仍会保留它：

1. 从您的流水线发送的任何列表中移除该插件，以免它被重新添加。

2. [列出您的 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#list-bundles) 并读取每个 Bundle 的插件。记下哪些 Bundle 包含该插件。

3. 从每个这样的 Bundle 中[移除该插件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-plugins#replace)。

4. 如果 API 拒绝了某个[它无法更改的 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-ai-only)，请在 claude.ai 中从该 Bundle 移除该插件。

5. 在 claude.ai 中，从其他[附加插件的位置](https://claude.com/docs/claude-tag/admins/add-connections#attach-plugins)移除该插件，第 2 步可能会遗漏这些位置。它们包括：

   * 整个 Slack
   * 某个 Slack 工作区
   * 管理员或成员添加了该插件的 Slack 频道

## 注意事项

请针对以下情况做好规划：

* **密钥可以向会话添加代码：** 仅 `write:claude_tag` 作用域就足以添加插件，因此请限制持有此类密钥的人员。
* **某些组织无法添加插件：** [更改受限的组织](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations)包括在美国境外存储数据的组织。

## 参考

<CardGroup cols={2}>
  <Card title="Bundle 插件端点" icon="code-brackets" href="https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/bundles/plugins">
    获取和更新 Bundle 的插件
  </Card>

  <Card title="Claude Tag Bundle 规则与限制" icon="stack" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits">
    查询您可以添加哪些插件、条目规则和限制
  </Card>

  <Card title="Claude Tag 活动源事件" icon="clock" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/activity-feed-events">
    查询插件更改所记录的事件
  </Card>
</CardGroup>
