---
title: 管理 Claude Tag Bundle 的仓库
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-repositories
description: 读取和替换 Bundle 允许 Claude 写入或仅读取的 GitHub 仓库。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

[Claude Tag Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles) 可以在您于 Slack 中附加该 Bundle 的任何位置，为 Claude 提供对 GitHub 仓库的访问权限。从您自己的系统管理 Bundle 的仓库，以便 Claude 可以在 Slack 中处理每个团队的代码。

## 何时使用 Bundle 仓库

在以下情况下使用 Bundle 仓库：

* 维护一份受版本控制的仓库列表，其中列出 Claude 可以在 Slack 中使用的仓库
* 通过流水线授予或移除某个团队的仓库
* 希望 Claude 读取某个仓库但不写入该仓库

对于一次性更改，请[在 claude.ai 中编辑 Bundle](https://claude.com/docs/claude-tag/admins/configure-github#grant-repositories-through-a-bundle)。

## Bundle 仓库的工作原理

一个 Bundle 可能允许 Claude 写入您应用的仓库，但只能读取您文档的仓库。每个 Bundle 都有一个写入权限列表和一个只读列表。写入权限包括读取权限。

Claude 通过其 GitHub App 访问仓库，该 App 安装在[已连接的 GitHub 组织](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#connected-organizations)中。安装决定了 GitHub App 可以访问哪些仓库。

## 开始之前

除了 [Claude Tag API 前提条件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#prerequisites)之外，您还需要以下内容：

* **Enterprise Admin API 密钥：** 将其放入 `ANTHROPIC_API_KEY`。它需要以下作用域：

  * `read:claude_tag`，用于读取列表
  * `write:claude_tag`，用于更改列表

* **Bundle ID：** [查找 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#list-bundles) 以获取其 `capp_` ID。

* **GitHub：** 您添加的每个仓库都必须位于已连接的 GitHub 组织中，且 GitHub App 可以访问该仓库。

## 读取 Bundle 的仓库

发送 Bundle 的 ID。一个请求会返回两个列表：

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/repositories" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:repositories retrieve \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq
  ```

  ```python Python
  client = anthropic.Anthropic()

  result = client.beta.organization.claude_tag.bundles.repositories.retrieve(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  )

  for repository in result.repositories:
      print(repository)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const result = await client.beta.organization.claudeTag.bundles.repositories.retrieve(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  for (const repository of result.repositories) {
    console.log(repository);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var result = await client.Beta.Organization.ClaudeTag.Bundles.Repositories.Retrieve(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  foreach (var repository in result.Repositories)
  {
      Console.WriteLine(repository);
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  result, err := client.Beta.Organization.ClaudeTag.Bundles.Repositories.Get(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleRepositoryGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for _, repository := range result.Repositories {
  	fmt.Println(repository)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var result = client.beta().organization().claudeTag().bundles().repositories()
      .retrieve("capp_011CZkZjLP1cWxj5EtMmdgbq");

  result.repositories().forEach(IO::println);
  ```

  ```php PHP
  $client = new Client();

  $result = $client->beta->organization->claudeTag->bundles->repositories->retrieve(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  foreach ($result->repositories as $repository) {
      echo "{$repository}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  result = client.beta.organization.claude_tag.bundles.repositories.retrieve(bundle_id)

  puts result.repositories
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  let client = Client::from_env()?;

  let result = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .repositories()
      .retrieve("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .await?;

  for repository in result.repositories {
      println!("{repository}");
  }
  ```
</CodeGroup>

JSON 响应中，写入权限列表位于 `repositories`，只读列表位于 `read_only_repositories`：

```json Response
{
  "type": "bundle_repositories",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "repositories": ["acme-labs/*", "acme/api"],
  "read_only_repositories": ["acme/docs"]
}
```

每个条目采用一种[仓库条目格式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#entry-forms)。`owner/*` 条目（例如 `acme-labs/*`）涵盖 GitHub App 在该 GitHub 组织中可访问的每个仓库，包括之后才能访问的仓库。

## 添加或移除仓库

更新会替换您发送的每个列表，并保留另一个列表。

如果您存储了某个列表，请先通过重新读取来更新其中的名称。[已重命名仓库的旧名称](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#renamed-repositories)可能会授予对使用了该名称的另一个仓库的访问权限。

<Warning>
  更新 Bundle 的仓库会移除您在所发送列表中遗漏的每个仓库。这包括在您读取列表后于 claude.ai 中添加的仓库。
</Warning>

要添加仓库，请发送所有当前条目以及新条目。此请求将 `acme/web` 添加到上一个响应中的写入权限列表：

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/repositories" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{
      "repositories": ["acme-labs/*", "acme/api", "acme/web"]
    }'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:repositories update \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --repository 'acme-labs/*' \
    --repository 'acme/api' \
    --repository 'acme/web'
  ```

  ```python Python
  client = anthropic.Anthropic()

  result = client.beta.organization.claude_tag.bundles.repositories.update(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      repositories=["acme-labs/*", "acme/api", "acme/web"],
  )

  for repository in result.repositories:
      print(repository)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const result = await client.beta.organization.claudeTag.bundles.repositories.update(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    { repositories: ["acme-labs/*", "acme/api", "acme/web"] }
  );

  for (const repository of result.repositories) {
    console.log(repository);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var result = await client.Beta.Organization.ClaudeTag.Bundles.Repositories.Update(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new() { Repositories = ["acme-labs/*", "acme/api", "acme/web"] }
  );

  foreach (var repository in result.Repositories)
  {
      Console.WriteLine(repository);
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  result, err := client.Beta.Organization.ClaudeTag.Bundles.Repositories.Update(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleRepositoryUpdateParams{
  		// 要清空列表，请使用 []string{}。nil 切片会被省略，不会产生任何更改。
  		Repositories: []string{"acme-labs/*", "acme/api", "acme/web"},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for _, repository := range result.Repositories {
  	fmt.Println(repository)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.repositories.RepositoryUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = RepositoryUpdateParams.builder()
          .repositories(List.of("acme-labs/*", "acme/api", "acme/web"))
          .build();
      var result = client.beta().organization().claudeTag().bundles().repositories()
          .update("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      result.repositories().forEach(IO::println);
  }
  ```

  ```php PHP
  $client = new Client();

  $result = $client->beta->organization->claudeTag->bundles->repositories->update(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      repositories: ['acme-labs/*', 'acme/api', 'acme/web'],
  );

  foreach ($result->repositories as $repository) {
      echo "{$repository}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  result = client.beta.organization.claude_tag.bundles.repositories.update(
    bundle_id,
    repositories: ["acme-labs/*", "acme/api", "acme/web"]
  )

  puts result.repositories
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = RepositoryUpdateParams::new("capp_011CZkZjLP1cWxj5EtMmdgbq").repositories([
      "acme-labs/*",
      "acme/api",
      "acme/web",
  ]);
  let result = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .repositories()
      .update(params)
      .await?;

  for repository in result.repositories {
      println!("{repository}");
  }
  ```
</CodeGroup>

响应包含两个列表以及新条目：

```json Response
{
  "type": "bundle_repositories",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "repositories": ["acme-labs/*", "acme/api", "acme/web"],
  "read_only_repositories": ["acme/docs"]
}
```

在移除仓库之前，请检查[移除后仍保留的访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#access-that-a-removal-leaves)，例如通过另一个 Bundle 获得的访问权限。然后，发送不包含该仓库的列表。要移除所有条目，请[发送空列表](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#what-you-can-send)。

如果某个 `owner/*` 条目涵盖该仓库，请将该条目替换为要保留的仓库。这被视为添加这些仓库，而[更改受限的组织](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations)无法执行此操作。之后，该列表将不再涵盖 GitHub App 之后才能访问的仓库。

## 在写入和只读权限之间切换

要将仓库从一个列表移到另一个列表，请在一个请求中发送两个列表。两个列表不能重叠，因此要将仓库设为只读，还需[替换涵盖它的任何 `owner/*` 条目](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-repositories#replace)。

此请求将 `acme/api` 设为只读：

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/repositories" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{
      "repositories": ["acme-labs/*", "acme/web"],
      "read_only_repositories": ["acme/api", "acme/docs"]
    }'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:repositories update \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --repository 'acme-labs/*' \
    --repository 'acme/web' \
    --read-only-repository 'acme/api' \
    --read-only-repository 'acme/docs'
  ```

  ```python Python
  client = anthropic.Anthropic()

  result = client.beta.organization.claude_tag.bundles.repositories.update(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      repositories=["acme-labs/*", "acme/web"],
      read_only_repositories=["acme/api", "acme/docs"],
  )

  for repository in result.read_only_repositories:
      print(repository)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const result = await client.beta.organization.claudeTag.bundles.repositories.update(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    {
      repositories: ["acme-labs/*", "acme/web"],
      read_only_repositories: ["acme/api", "acme/docs"]
    }
  );

  for (const repository of result.read_only_repositories) {
    console.log(repository);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var result = await client.Beta.Organization.ClaudeTag.Bundles.Repositories.Update(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new()
      {
          Repositories = ["acme-labs/*", "acme/web"],
          ReadOnlyRepositories = ["acme/api", "acme/docs"],
      }
  );

  foreach (var repository in result.ReadOnlyRepositories)
  {
      Console.WriteLine(repository);
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  result, err := client.Beta.Organization.ClaudeTag.Bundles.Repositories.Update(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleRepositoryUpdateParams{
  		Repositories:         []string{"acme-labs/*", "acme/web"},
  		ReadOnlyRepositories: []string{"acme/api", "acme/docs"},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for _, repository := range result.ReadOnlyRepositories {
  	fmt.Println(repository)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.repositories.RepositoryUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = RepositoryUpdateParams.builder()
          .repositories(List.of("acme-labs/*", "acme/web"))
          .readOnlyRepositories(List.of("acme/api", "acme/docs"))
          .build();
      var result = client.beta().organization().claudeTag().bundles().repositories()
          .update("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      result.readOnlyRepositories().forEach(IO::println);
  }
  ```

  ```php PHP
  $client = new Client();

  $result = $client->beta->organization->claudeTag->bundles->repositories->update(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      repositories: ['acme-labs/*', 'acme/web'],
      readOnlyRepositories: ['acme/api', 'acme/docs'],
  );

  foreach ($result->readOnlyRepositories as $repository) {
      echo "{$repository}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  result = client.beta.organization.claude_tag.bundles.repositories.update(
    bundle_id,
    repositories: ["acme-labs/*", "acme/web"],
    read_only_repositories: ["acme/api", "acme/docs"]
  )

  puts result.read_only_repositories
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = RepositoryUpdateParams::new("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .repositories(["acme-labs/*", "acme/web"])
      .read_only_repositories(["acme/api", "acme/docs"]);
  let result = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .repositories()
      .update(params)
      .await?;

  for repository in result.read_only_repositories {
      println!("{repository}");
  }
  ```
</CodeGroup>

响应显示 `acme/api` 位于只读列表中：

```json Response
{
  "type": "bundle_repositories",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "repositories": ["acme-labs/*", "acme/web"],
  "read_only_repositories": ["acme/api", "acme/docs"]
}
```

在另一个 Bundle 授予写入权限的任何频道中，Claude 仍然可以写入只读仓库。

如果请求失败，请在 [Claude Tag API 故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting)中查找解决方法。

## 注意事项

请为以下情况做好规划：

* **列表并非完整的审计：** 即使两个列表均为空，Bundle 仍可能持有[列表中未包含的访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#unlisted-access)，例如对个人账户仓库的访问权限。
* **您无法锁定列表：** 即使您[限制了手动更改](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode)，用户仍可以在 claude.ai 中编辑列表。以较晚的更改为准。
* **某些组织无法添加仓库：** [更改受限的组织](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations)包括在美国境外存储数据的组织。
* **某些 Bundle 只能在 claude.ai 中更改：** 请在 claude.ai 中编辑 [API 无法更改的 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-ai-only)。

## 参考

<CardGroup cols={2}>
  <Card title="Bundle 仓库端点" icon="code-brackets" href="https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/bundles/repositories">
    获取和更新 Bundle 的仓库
  </Card>

  <Card title="Claude Tag Bundle 规则与限制" icon="stack" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits">
    查阅条目规则、限制以及重命名的影响
  </Card>

  <Card title="Claude Tag 活动源事件" icon="clock" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/activity-feed-events">
    查阅仓库更改所记录的事件
  </Card>
</CardGroup>
