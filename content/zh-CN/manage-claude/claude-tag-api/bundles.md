---
title: Claude Tag Bundle
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles
description: 查找 Bundle，将其附加到 Slack 频道或工作区，更改其指令，以及将其分离。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

Bundle 是一组具名的访问权限，例如 connectors（连接器）、仓库、plugins（插件）、凭据和域名，并可附带给 Claude 的指令。将 Bundle 附加到 Slack 频道或工作区，Claude 就可以在那里使用团队的工具。

## 何时使用 Bundle

在以下情况下使用 Bundle：

* 希望 Claude 在多个频道中或整个工作区内拥有相同的访问权限
* 通过流水线为团队授予其工具
* 需要收回您授予某个频道或工作区的访问权限
* 需要更新一组工具的指令

若要改为向单个频道或工作区提供指令，请[更改 Claude Tag 设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings)。如果您已经在使用 Terraform，请[使用 Terraform 管理 Claude Tag](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform)。

## Bundle 的工作原理

如果您将名为 Support tools 的 Bundle 附加到支持频道，Claude 就可以在该频道中使用它。如果您将其附加到工作区，Claude 就可以在整个工作区的公共和私有频道中使用它。每个附加称为 “Bundle target”（Bundle 目标）。

组织所有者和 Claude Tag 管理员可以[在 claude.ai 中创建 Bundle](https://claude.com/docs/claude-tag/admins/add-connections#create-a-bundle)。删除 Bundle 也只能在那里进行。

通过 API，您可以附加或分离 Bundle。您还可以更改其中的部分内容，包括以下各项：

* [给 Claude 的指令](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#instructions)
* [GitHub 仓库](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-repositories)
* [Bundle 加载的插件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-plugins)
* [外部服务的凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credentials)
* [允许和阻止的域名](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domains)

## 开始之前

除了 [Claude Tag API 前提条件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#prerequisites)之外，您还需要以下各项：

* **作用域：** `ANTHROPIC_API_KEY` 中的 Enterprise Admin API 密钥需要 `read:claude_tag` 才能读取，需要 `write:claude_tag` 才能进行更改。
* **已完成初始设置的频道或工作区：** 只有[已完成初始设置的频道和工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#set-up-and-ownership)在 API 中才有 ID。附加操作永远不会对频道进行初始设置。

## 查找 Bundle

列出您组织的 Bundle 以获取 Bundle 的 ID，该 ID 以 `capp_` 开头：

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

  // 根据需要自动获取更多页面。
  foreach ($bundles->pagingEachItem() as $bundle) {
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
  // cargo add anthropic --features admin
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

响应是一个[分页列表](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#pagination)，按从新到旧排列：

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

要读取单个 Bundle，请发送其 ID：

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

## 附加 Bundle

频道成员可以通过 Claude 使用该频道的 Bundle，因此请将敏感的 Bundle 仅附加到私有频道。

要将 Bundle 附加到频道，请先[查找频道的 `slch_` ID](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings#change-a-channel)，该 ID 并非 Slack 自身的 ID。将其作为 Slack 频道目标发送：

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

响应是 Bundle 目标。以后要分离该 Bundle，您需要该目标的 ID 和 Bundle 的 ID：

```json Response
{
  "type": "slack_channel",
  "id": "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
  "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
  "created_at": "2026-10-19T16:21:44Z"
}
```

附加到工作区的 Bundle 也会作用于该工作区的频道，包括公共频道。要将 Bundle 附加到工作区，请从 [列出 Slack 工作区](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_workspaces/list) 获取工作区的 `slws_` ID。将其作为 Slack 工作区目标发送：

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

无论发送哪个请求，Claude Tag 都会通知该频道或工作区中[正在运行的会话](https://claude.com/docs/claude-tag/concepts/glossary#session)其访问权限已更改。

在同一位置[再次附加 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#attachments) 会返回现有的 Bundle 目标。如果请求失败，请在 [Claude Tag API 故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting)中查找解决方法。

## 更改 Bundle 的指令

Bundle 的指令与频道或工作区自身的指令相互独立。附加了该 Bundle 的所有位置共享相同的文本。

要替换指令，请发送符合 [Bundle 指令规则](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#instructions)的文本：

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

  // 如需清除指令，请传入空字符串。此方法会省略 null，因此传入 null 不会产生任何更改。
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

只有在更新之后启动的会话才会获得新文本。

要清除指令，请发送空字符串。

## 分离 Bundle

分离操作会移除一个附加。Claude 仍会通过其他任何附加（例如频道所属工作区上的附加）保留该 Bundle 的访问权限。正在运行的会话也可能保留该 Bundle 的插件和指令。

要检查其他附加并获取 Bundle 目标的 ID，请[查看 Bundle 附加在何处](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/audit#bundle-attachments)。将该 ID 与 Bundle 的 ID 一起发送：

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

  print(deleted_target.bundle_target_id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const deletedTarget = await client.beta.organization.claudeTag.bundles.targets.delete(
    "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
    { bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  console.log(deletedTarget.bundle_target_id);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var deletedTarget = await client.Beta.Organization.ClaudeTag.Bundles.Targets.Delete(
      "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
      new() { BundleID = "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  Console.WriteLine(deletedTarget.BundleTargetID);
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

  fmt.Println(deletedTarget.BundleTargetID)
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

      IO.println(deletedTarget.bundleTargetId());
  }
  ```

  ```php PHP
  $client = new Client();

  $deletedTarget = $client->beta->organization->claudeTag->bundles->targets->delete(
      targetID: 'btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  echo "{$deletedTarget->bundleTargetID}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  target_id = "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH"
  deleted_target = client.beta.organization.claude_tag.bundles.targets.delete(
    target_id,
    bundle_id: bundle_id
  )

  puts deleted_target.bundle_target_id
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

  if let Some(id) = &deleted_target.bundle_target_id {
      println!("{id}");
  }
  ```
</CodeGroup>

响应会确认 Bundle 目标已被删除：

```json Response
{
  "type": "bundle_target_deleted",
  "bundle_target_id": "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
  "id": "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH"
}
```

Claude Tag 会通知该频道或工作区中正在运行的会话其访问权限已更改。

## 注意事项

请针对以下情况做好规划：

* **共享频道有所不同：** 与其他工作区共享频道会[改变在该频道中生效的 Bundle](https://claude.com/docs/claude-tag/admins/attach-to-scope#attach-to-a-channel)。
* **您无法读取 Bundle 的机密：** 没有任何端点会返回凭据的机密。
* **某些 Bundle 只能在 claude.ai 中更改：** 请在 claude.ai 中编辑 [API 无法更改的 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-ai-only) 的内容。
* **值班附加无法更改：** API 无法附加或分离[值班设置](https://claude.com/docs/claude-tag/admins/setup-oncall)的 Bundle。如果频道或工作区由该设置管理，API 也无法更改其中的附加。

## 参考

<CardGroup cols={2}>
  <Card title="Bundle 端点" icon="code-brackets" href="https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/bundles">
    列出、获取、更新、附加和分离 Bundle
  </Card>

  <Card title="Claude Tag Bundle 规则与限制" icon="stack" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits">
    查阅附加规则、文本规则以及您无法更改的 Bundle
  </Card>

  <Card title="Claude Tag 活动源事件" icon="clock" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/activity-feed-events">
    查阅 Bundle 更改所记录的事件
  </Card>
</CardGroup>
