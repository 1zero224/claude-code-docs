---
title: 使用项目标签对 Claude Enterprise 用量和成本进行分类
url: https://platform.claude.com/docs/zh-CN/manage-claude/project-tags
description: 按成本中心或任何其他类别跟踪支出。通过 Admin API 为 claude.ai 项目添加标签，报告会按项目标签对您的 Claude Enterprise 用量和成本进行分组。
featureMetadata:
  status: beta
  betaHeader: ce-project-tags-2026-10-09
---

假设您的财务团队询问每个项目的支出属于哪个成本中心。“Project tag”（项目标签）是您的组织附加在 claude.ai 项目上的标签，例如将 `cost_code` 设置为 `CC-4410`。项目标签让您可以按组织已在使用的代码对 Claude Enterprise 用量和成本进行分类。Admin API 让您自己的系统能够设置它们。

## 何时使用项目标签

在以下情况下使用项目标签：

* 需要将 Claude 支出分摊回成本中心、客户事务编号或其他代码
* 希望获得一组项目的总计
* 在其他系统中维护代码，并希望 claude.ai 与之保持一致
* 项目太多，无法在 claude.ai 中手动添加标签

在以下情况下，请使用其他方式：

* 希望为每位成员设置支出限额：[支出限额 API](https://platform.claude.com/docs/zh-CN/manage-claude/spend-limits-api)
* 希望更改 Claude 在 Slack 中的设置（与项目标签无关）：[Claude Tag API](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api)

项目标签适用于 Claude Enterprise 组织。在 Claude Console 组织中，请使用[用量和成本分析 API](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api)按工作区细分成本。

## 项目标签的工作原理

项目标签由两部分组成：

* **“Tag key”（标签键）：** 您进行报告所依据的类别，例如 `cost_code`。在 claude.ai 中，标签键被称为标签。
* **值：** 代码本身，例如 `CC-4410`。标签键接受任何有效值，或者只接受其保留的列表中的值。

一个项目可以有多个项目标签，每个标签键对应一个值。

<Frame>
  ![所有者创建标签键，您的系统设置每个项目的值，报告按值汇总用量和成本](https://platform.claude.com/docs/zh-CN/images/project-tags-how-they-work.svg)

  该图从左到右分为三列。在第一列中，组织所有者在 claude.ai 中创建标签键 cost\_code 和 team。一个箭头向下指向您的系统，您的系统通过 Admin API 设置每个项目的值。箭头从您的系统指向第二列中的三个项目。市场分析的 cost\_code 为 CC-4410，team 为 research。合同审查的 cost\_code 为 CC-4410，team 为 legal。招聘计划的 cost\_code 为 CC-2075，team 为 people。第三列是按 cost\_code 分组的报告。来自市场分析和合同审查的箭头指向一个总计 CC-4410。来自招聘计划的箭头指向第二个总计 CC-2075。
</Frame>

项目中的用量计入该项目在用量产生时所具有的值。有关 Admin API 无法完成的任务，请参阅[仍需在 claude.ai 中完成的操作](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/rules-and-limits#what-stays-in-claude-ai)。

## 开始之前

您需要以下内容：

* **项目标签的访问权限：** 请参阅[项目标签可用性](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags#availability)。

* **一个标签键：** 由组织所有者在 claude.ai 中**组织设置**下的[标签页面](https://claude.ai/admin-settings/tags)创建。

* **一个 Enterprise Admin API 密钥：** 由您的主要所有者在 claude.ai 中包含这些项目的组织内创建。请参阅[为 Claude Enterprise 组织创建密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization)。Admin API 密钥创建后无法再添加作用域，因此请申请您需要的所有作用域：

  * `read:project_tags` 用于 `GET` 请求，`write:project_tags` 用于 `POST` 请求
  * 如果您计划从 Analytics API 获取项目 ID，则需要 `read:analytics`（请参阅[项目 ID 的来源](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/project-ids#sources-of-project-ids)）

* **`ce-project-tags-2026-10-09` beta：** 在向这些端点发送的每个请求的 [beta 标头](https://platform.claude.com/docs/zh-CN/api/beta-headers)中发送它。SDK 和 `ant` CLI 会自动为您发送它。

* **最新版本的 SDK 或 `ant` CLI（如果您使用的话）：** 请参阅[客户端 SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview#client-sdks) 或 [CLI 安装](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart#installation)。

示例从 `ANTHROPIC_API_KEY` 环境变量中读取 Admin API 密钥。

## 为项目添加标签

查找标签键，如果标签键需要，则添加您的值，找到项目的 ID，然后设置标签。报告随后会将该项目的用量计入该值下。

### 列出您的标签键

此请求列出您组织中处于活动状态的标签键，最新的排在最前：

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/apps/project_tag_keys" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: ce-project-tags-2026-10-09"
  ```

  ```bash CLI
  ant beta:organization:apps:project-tag-keys list
  ```

  ```python Python
  client = anthropic.Anthropic()

  for tag_key in client.beta.organization.apps.project_tag_keys.list():
      print(f"{tag_key.key}: {tag_key.id}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  for await (const tagKey of client.beta.organization.apps.projectTagKeys.list()) {
    console.log(`${tagKey.key}: ${tagKey.id}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.Organization.Apps.ProjectTagKeys.List();

  await foreach (var tagKey in page.Paginate())
  {
      Console.WriteLine($"{tagKey.Key}: {tagKey.ID}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  tagKeys := client.Beta.Organization.Apps.ProjectTagKeys.ListAutoPaging(
  	context.Background(),
  	anthropic.BetaOrganizationAppProjectTagKeyListParams{},
  )

  for tagKeys.Next() {
  	tagKey := tagKeys.Current()
  	fmt.Printf("%s: %s\n", tagKey.Key, tagKey.ID)
  }
  if err := tagKeys.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var tagKeys = client.beta().organization().apps().projectTagKeys().list();

  for (var tagKey : tagKeys.autoPager()) {
      IO.println(tagKey.key() + ": " + tagKey.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $tagKeys = $client->beta->organization->apps->projectTagKeys->list();

  foreach ($tagKeys->pagingEachItem() as $tagKey) {
      echo "{$tagKey->key}: {$tagKey->id}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  tag_keys = client.beta.organization.apps.project_tag_keys.list

  tag_keys.auto_paging_each do |tag_key|
    puts "#{tag_key.key}: #{tag_key.id}"
  end
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  let client = anthropic::Client::from_env()?;

  let params = ProjectTagKeyListParams::new();
  let mut tag_keys = client
      .beta()
      .organization()
      .apps()
      .project_tag_keys()
      .list(params)
      .auto_pager();

  while let Some(tag_key) = tag_keys.try_next().await? {
      println!("{}: {}", tag_key.key, tag_key.id);
  }
  ```
</CodeGroup>

响应中每个标签键对应一个对象：

```json
{
  "data": [
    {
      "type": "project_tag_key",
      "id": "tkey_011CBw5RtN2mKq8sHbYx3LdZ",
      "key": "team",
      "allow_any_value": true,
      "created_at": "2026-11-12T16:40:09Z",
      "archived_at": null
    },
    {
      "type": "project_tag_key",
      "id": "tkey_011CApj74oBi3YEPAowfXi4W",
      "key": "cost_code",
      "allow_any_value": false,
      "created_at": "2026-11-06T18:02:00Z",
      "archived_at": null
    }
  ],
  "next_page": null
}
```

您将在其他任务中用到其中三个字段：

* **`key`：** 设置或移除项目标签时发送的名称。
* **`id`：** 向标签键的列表中添加值时发送的 ID。
* **`allow_any_value`：** 项目可以取的值。`false` 表示只允许标签键列表中的值（claude.ai 中的**Predefined values only**）。`true` 表示允许除[已归档值](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/rules-and-limits#if-a-tag-key-or-a-value-is-archived)以外的任何有效值（claude.ai 中的**Any value**）。

除非您请求更多，否则一个响应最多包含 20 个标签键。请参阅[列出项目标签键](https://platform.claude.com/docs/zh-CN/api/beta/organization/apps/project_tag_keys/list)。

### 向标签键的列表中添加值

<Warning>
  您组织中的每个人都可以看到标签键名称和值，因此请勿在其中包含敏感信息。
</Warning>

当标签键只接受其列表中的值且您的值尚不在列表中时，请添加值。使用标签键的 ID 发送它：

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/apps/project_tag_keys/tkey_011CApj74oBi3YEPAowfXi4W/values" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: ce-project-tags-2026-10-09" \
    -d '{"value": "CC-4410"}'
  ```

  ```bash CLI
  ant beta:organization:apps:project-tag-keys:values create \
    --project-tag-key-id tkey_011CApj74oBi3YEPAowfXi4W \
    --value CC-4410
  ```

  ```python Python
  client = anthropic.Anthropic()

  tag_value = client.beta.organization.apps.project_tag_keys.values.create(
      "tkey_011CApj74oBi3YEPAowfXi4W",
      value="CC-4410",
  )

  print(tag_value.value)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const tagValue = await client.beta.organization.apps.projectTagKeys.values.create(
    "tkey_011CApj74oBi3YEPAowfXi4W",
    { value: "CC-4410" }
  );

  console.log(tagValue.value);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var tagValue = await client.Beta.Organization.Apps.ProjectTagKeys.Values.Create(
      "tkey_011CApj74oBi3YEPAowfXi4W",
      new() { Value = "CC-4410" }
  );

  Console.WriteLine(tagValue.Value);
  ```

  ```go Go
  client := anthropic.NewClient()

  tagValue, err := client.Beta.Organization.Apps.ProjectTagKeys.Values.New(
  	context.Background(),
  	"tkey_011CApj74oBi3YEPAowfXi4W",
  	anthropic.BetaOrganizationAppProjectTagKeyValueNewParams{
  		Value: "CC-4410",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(tagValue.Value)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.apps.projecttagkeys.values.ValueCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = ValueCreateParams.builder()
          .projectTagKeyId("tkey_011CApj74oBi3YEPAowfXi4W")
          .value("CC-4410")
          .build();
      var tagValue = client.beta().organization().apps().projectTagKeys().values().create(params);

      IO.println(tagValue.value());
  }
  ```

  ```php PHP
  $client = new Client();

  $tagValue = $client->beta->organization->apps->projectTagKeys->values->create(
      projectTagKeyID: 'tkey_011CApj74oBi3YEPAowfXi4W',
      value: 'CC-4410',
  );

  echo "{$tagValue->value}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  tag_value = client.beta.organization.apps.project_tag_keys.values.create(
    "tkey_011CApj74oBi3YEPAowfXi4W",
    value: "CC-4410"
  )

  puts tag_value.value
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let params = ValueCreateParams::builder()
      .project_tag_key_id("tkey_011CApj74oBi3YEPAowfXi4W")
      .value("CC-4410")
      .build();
  let tag_value = client
      .beta()
      .organization()
      .apps()
      .project_tag_keys()
      .values()
      .create(params)
      .await?;

  println!("{}", tag_value.value);
  ```
</CodeGroup>

响应是该值在列表中的当前状态：

```json
{
  "type": "project_tag_value",
  "project_tag_key_id": "tkey_011CApj74oBi3YEPAowfXi4W",
  "value": "CC-4410",
  "created_at": "2026-12-01T17:15:42Z",
  "archived_at": null
}
```

该请求可以安全地重复发送。已在列表中的值会原样返回。如果 `archived_at` 包含时间戳，则[该值已归档](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/rules-and-limits#if-a-tag-key-or-a-value-is-archived)。

每个请求添加一个值。要一次添加多个值，所有者可以从 claude.ai 的[标签页面](https://claude.ai/admin-settings/tags)导入 CSV 文件。

### 查找项目的 ID

项目标签端点不会列出项目。在何处查找 ID 取决于您拥有的是两种项目中的哪一种：

* **[新版项目体验](https://code.claude.com/docs/zh-CN/claude-projects)中的项目：** 该项目是一个持续进行的对话，Claude 在其中协调相关工作。其 ID 以 `chan_` 开头。任何能够打开该项目的人都可以从其 claude.ai URL 中 `/project/` 之后、任何问号之前的部分复制该 ID。在示例显示 `claude_proj_` ID 的位置发送该 ID。
* **经典项目：** 该项目用于归集聊天。其 ID 以 `claude_proj_` 开头，且不是项目 claude.ai URL 中的 ID。可以从 claude.ai 中的 CSV 导出、Analytics API 或 Compliance API 获取该 ID。

有关每个来源的要求和所列出的内容，以及如何一次获取多个 ID，请参阅[项目 ID 的来源](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/project-ids#sources-of-project-ids)。

### 设置项目的标签

项目标签仅从您设置它的时间起计入报告。请在项目中开始工作之前为其添加标签。

发送您要设置或更改的每个标签的标签键名称和值：

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/apps/projects/claude_proj_01KGp4eZNug9ri4kE35RSppq/tags" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: ce-project-tags-2026-10-09" \
    -d '{"tags": {"cost_code": "CC-4410", "team": "research"}}'
  ```

  ```bash CLI
  ant beta:organization:apps:projects:tags update \
    --claude-project-id claude_proj_01KGp4eZNug9ri4kE35RSppq \
    --tags '{cost_code: CC-4410, team: research}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  project_tags = client.beta.organization.apps.projects.tags.update(
      "claude_proj_01KGp4eZNug9ri4kE35RSppq",
      tags={"cost_code": "CC-4410", "team": "research"},
  )

  for key, value in project_tags.tags.items():
      print(f"{key}: {value}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const projectTags = await client.beta.organization.apps.projects.tags.update(
    "claude_proj_01KGp4eZNug9ri4kE35RSppq",
    { tags: { cost_code: "CC-4410", team: "research" } }
  );

  for (const [key, value] of Object.entries(projectTags.tags)) {
    console.log(`${key}: ${value}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var projectTags = await client.Beta.Organization.Apps.Projects.Tags.Update(
      "claude_proj_01KGp4eZNug9ri4kE35RSppq",
      new()
      {
          Tags = new Dictionary<string, string?>
          {
              ["cost_code"] = "CC-4410",
              ["team"] = "research",
          },
      }
  );

  foreach (var (key, value) in projectTags.Tags)
  {
      Console.WriteLine($"{key}: {value}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  projectTags, err := client.Beta.Organization.Apps.Projects.Tags.Update(
  	context.Background(),
  	"claude_proj_01KGp4eZNug9ri4kE35RSppq",
  	anthropic.BetaOrganizationAppProjectTagUpdateParams{
  		Tags: map[string]string{
  			"cost_code": "CC-4410",
  			"team":      "research",
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for key, value := range projectTags.Tags {
  	fmt.Printf("%s: %s\n", key, value)
  }
  ```

  ```java Java
  import com.anthropic.core.JsonValue;
  import com.anthropic.models.beta.organization.apps.projects.tags.TagUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = TagUpdateParams.builder()
          .claudeProjectId("claude_proj_01KGp4eZNug9ri4kE35RSppq")
          .tags(TagUpdateParams.Tags.builder()
              .putAdditionalProperty("cost_code", JsonValue.from("CC-4410"))
              .putAdditionalProperty("team", JsonValue.from("research"))
              .build())
          .build();
      var projectTags = client.beta().organization().apps().projects().tags().update(params);

      projectTags.tags()._additionalProperties().forEach((key, value) ->
          IO.println(key + ": " + value.asStringOrThrow())
      );
  }
  ```

  ```php PHP
  $client = new Client();

  $projectTags = $client->beta->organization->apps->projects->tags->update(
      claudeProjectID: 'claude_proj_01KGp4eZNug9ri4kE35RSppq',
      tags: ['cost_code' => 'CC-4410', 'team' => 'research'],
  );

  foreach ($projectTags->tags as $key => $value) {
      echo "{$key}: {$value}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  project_tags = client.beta.organization.apps.projects.tags.update(
    "claude_proj_01KGp4eZNug9ri4kE35RSppq",
    tags: { cost_code: "CC-4410", team: "research" }
  )

  project_tags.tags.each do |key, value|
    puts "#{key}: #{value}"
  end
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let params = TagUpdateParams::builder()
      .claude_project_id("claude_proj_01KGp4eZNug9ri4kE35RSppq")
      .tags([("cost_code", "CC-4410"), ("team", "research")])
      .build();
  let project_tags = client
      .beta()
      .organization()
      .apps()
      .projects()
      .tags()
      .update(params)
      .await?;

  for (key, value) in project_tags.tags {
      println!("{key}: {value}");
  }
  ```
</CodeGroup>

响应包含更改后项目的所有标签：

```json
{
  "type": "project_tags",
  "claude_project_id": "claude_proj_01KGp4eZNug9ri4kE35RSppq",
  "tags": {
    "cost_code": "CC-4410",
    "team": "research"
  }
}
```

该请求仅更改其中指定的标签。如果 API 拒绝其中任何一个标签，则不会进行任何更改。

## 读取项目的标签

要检查更改，或在更改之前查看项目已有的标签，请读取其标签：

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/apps/projects/claude_proj_01KGp4eZNug9ri4kE35RSppq/tags" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: ce-project-tags-2026-10-09"
  ```

  ```bash CLI
  ant beta:organization:apps:projects:tags retrieve \
    --claude-project-id claude_proj_01KGp4eZNug9ri4kE35RSppq
  ```

  ```python Python
  client = anthropic.Anthropic()

  project_tags = client.beta.organization.apps.projects.tags.retrieve(
      "claude_proj_01KGp4eZNug9ri4kE35RSppq"
  )

  for key, value in project_tags.tags.items():
      print(f"{key}: {value}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const projectTags = await client.beta.organization.apps.projects.tags.retrieve(
    "claude_proj_01KGp4eZNug9ri4kE35RSppq"
  );

  for (const [key, value] of Object.entries(projectTags.tags)) {
    console.log(`${key}: ${value}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var projectTags = await client.Beta.Organization.Apps.Projects.Tags.Retrieve(
      "claude_proj_01KGp4eZNug9ri4kE35RSppq"
  );

  foreach (var (key, value) in projectTags.Tags)
  {
      Console.WriteLine($"{key}: {value}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  projectTags, err := client.Beta.Organization.Apps.Projects.Tags.Get(
  	context.Background(),
  	"claude_proj_01KGp4eZNug9ri4kE35RSppq",
  	anthropic.BetaOrganizationAppProjectTagGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for key, value := range projectTags.Tags {
  	fmt.Printf("%s: %s\n", key, value)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var projectTags = client.beta().organization().apps().projects().tags()
      .retrieve("claude_proj_01KGp4eZNug9ri4kE35RSppq");

  projectTags.tags()._additionalProperties().forEach((key, value) ->
      IO.println(key + ": " + value.asStringOrThrow())
  );
  ```

  ```php PHP
  $client = new Client();

  $projectTags = $client->beta->organization->apps->projects->tags->retrieve(
      claudeProjectID: 'claude_proj_01KGp4eZNug9ri4kE35RSppq',
  );

  foreach ($projectTags->tags as $key => $value) {
      echo "{$key}: {$value}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  project_tags = client.beta.organization.apps.projects.tags.retrieve(
    "claude_proj_01KGp4eZNug9ri4kE35RSppq"
  )

  project_tags.tags.each do |key, value|
    puts "#{key}: #{value}"
  end
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let project_tags = client
      .beta()
      .organization()
      .apps()
      .projects()
      .tags()
      .retrieve("claude_proj_01KGp4eZNug9ri4kE35RSppq")
      .await?;

  for (key, value) in project_tags.tags {
      println!("{key}: {value}");
  }
  ```
</CodeGroup>

响应的格式与设置标签时相同。对于没有标签的项目，`tags` 为 `{}`。

## 从项目中移除标签

<Warning>
  在项目没有某个标签键的值期间产生的用量，在报告中会保持未标记状态，即使您之后再次设置该标签也是如此。
</Warning>

如果标签键或值已归档，[您将无法再次设置该标签](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/rules-and-limits#if-a-tag-key-or-a-value-is-archived)。

要移除标签，请将其标签键设置为 `null`：

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/apps/projects/claude_proj_01KGp4eZNug9ri4kE35RSppq/tags" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: ce-project-tags-2026-10-09" \
    -d '{"tags": {"team": null}}'
  ```

  ```bash CLI
  ant beta:organization:apps:projects:tags update \
    --claude-project-id claude_proj_01KGp4eZNug9ri4kE35RSppq \
    --tags '{team: null}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  project_tags = client.beta.organization.apps.projects.tags.update(
      "claude_proj_01KGp4eZNug9ri4kE35RSppq",
      tags={"team": None},
  )

  for key, value in project_tags.tags.items():
      print(f"{key}: {value}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const projectTags = await client.beta.organization.apps.projects.tags.update(
    "claude_proj_01KGp4eZNug9ri4kE35RSppq",
    { tags: { team: null } }
  );

  for (const [key, value] of Object.entries(projectTags.tags)) {
    console.log(`${key}: ${value}`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var projectTags = await client.Beta.Organization.Apps.Projects.Tags.Update(
      "claude_proj_01KGp4eZNug9ri4kE35RSppq",
      new() { Tags = new Dictionary<string, string?> { ["team"] = null } }
  );

  foreach (var (key, value) in projectTags.Tags)
  {
      Console.WriteLine($"{key}: {value}");
  }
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

  	// Tags 字段不能为 null，因此这里将整个请求体作为 map 发送。
  	projectTags, err := client.Beta.Organization.Apps.Projects.Tags.Update(
  		context.Background(),
  		"claude_proj_01KGp4eZNug9ri4kE35RSppq",
  		param.Override[anthropic.BetaOrganizationAppProjectTagUpdateParams](map[string]any{
  			"tags": map[string]any{"team": nil},
  		}),
  	)
  	if err != nil {
  		log.Fatal(err)
  	}

  	for key, value := range projectTags.Tags {
  		fmt.Printf("%s: %s\n", key, value)
  	}
  }
  ```

  ```java Java
  import com.anthropic.core.JsonValue;
  import com.anthropic.models.beta.organization.apps.projects.tags.TagUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = TagUpdateParams.builder()
          .claudeProjectId("claude_proj_01KGp4eZNug9ri4kE35RSppq")
          .tags(TagUpdateParams.Tags.builder()
              .putAdditionalProperty("team", JsonValue.from(null))
              .build())
          .build();
      var projectTags = client.beta().organization().apps().projects().tags().update(params);

      projectTags.tags()._additionalProperties().forEach((key, value) ->
          IO.println(key + ": " + value.asStringOrThrow())
      );
  }
  ```

  ```php PHP
  $client = new Client();

  $projectTags = $client->beta->organization->apps->projects->tags->update(
      claudeProjectID: 'claude_proj_01KGp4eZNug9ri4kE35RSppq',
      tags: ['team' => null],
  );

  foreach ($projectTags->tags as $key => $value) {
      echo "{$key}: {$value}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  project_tags = client.beta.organization.apps.projects.tags.update(
    "claude_proj_01KGp4eZNug9ri4kE35RSppq",
    tags: { team: nil }
  )

  project_tags.tags.each do |key, value|
    puts "#{key}: #{value}"
  end
  ```

  ```rust Rust
  let client = anthropic::Client::from_env()?;

  let params = TagUpdateParams::builder()
      .claude_project_id("claude_proj_01KGp4eZNug9ri4kE35RSppq")
      .tags([("team", None)])
      .build();
  let project_tags = client
      .beta()
      .organization()
      .apps()
      .projects()
      .tags()
      .update(params)
      .await?;

  for (key, value) in project_tags.tags {
      println!("{key}: {value}");
  }
  ```
</CodeGroup>

响应包含剩余的标签。

## 按项目标签查看用量和成本

要查看总计，请打开 claude.ai 中**组织设置**下的[按项目或标签划分的支出](https://claude.ai/admin-settings/usage/projects)页面，并按您的标签键分组。要从您自己的系统获取按项目标签划分的用量和成本，请参阅[按项目和项目标签报告用量和成本](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags)。

支出页面的总计包括聊天和会话上的标签。要将它们包含在您自己的报告中，请参阅[在报告中包含聊天和会话标签](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags)。

## 注意事项

在基于项目标签进行构建之前，请针对以下情况做好规划：

* **Admin API 密钥的权限范围比个人更广：** 它也可以读取和设置私有项目的项目标签。请参阅[Admin API 密钥可以更改的内容](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/rules-and-limits#what-an-admin-api-key-can-change)。
* **更改需要时间才能显示：** 更改可能需要几个小时才能反映到报告中。请参阅[报告何时显示项目标签](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/rules-and-limits#when-reports-show-a-tag)。
* **部分用量没有项目：** 项目的标签仅对该项目内的用量计数，并且仅限于[部分 Claude 产品](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags)。
* **升级会转移新工作：** 经典项目升级到新版项目体验后，新工作会在升级后的项目中运行，该项目具有自己的 ID。请参阅[升级后的项目](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/project-ids#upgraded-projects)。

## 可用性

用于项目标签的 Admin API 目前面向符合条件的 Claude Enterprise 组织提供 beta 版本。符合条件的组织无需开启任何设置即可访问。要了解您的组织是否符合条件，请参阅 Claude 帮助中心的[Track spend by cost code with project tags](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags)。

### 哪些项目可以添加标签

项目标签端点适用于[两种项目](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags#find-a-projects-id)：经典项目和新版项目体验中的项目。您可以像其他项目一样读取和设置已归档项目的标签。

对以下项目（以及其他一些项目）的请求会返回 `404` 错误：

* [通过受信任设备保护的项目](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/project-ids#projects-protected-with-trusted-devices)
* 已删除的项目和其他组织的项目
* claude.ai 为其自身功能创建的项目

有关如何处理该错误，请参阅[针对单个项目或标签键的请求返回 `404` 错误](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/troubleshooting#one-request-returns-404)。

## 有关项目标签的更多信息

<CardGroup cols={2}>
  <Card title="用于项目标签的项目 ID" icon="key" href="https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/project-ids">
    批量获取项目 ID，并处理受保护的项目和升级后的项目
  </Card>

  <Card title="项目标签故障排除" icon="wrench" href="https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/troubleshooting">
    根据错误或异常报告找到相应的解决方法
  </Card>

  <Card title="项目标签规则和限制" icon="list" href="https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/rules-and-limits">
    查阅限制、值规则、归档和报告时效
  </Card>

  <Card title="Enterprise Admin API 密钥作用域" icon="lock" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-admin-api-key-scopes">
    了解每个作用域允许的操作以及谁可以选择它
  </Card>
</CardGroup>
