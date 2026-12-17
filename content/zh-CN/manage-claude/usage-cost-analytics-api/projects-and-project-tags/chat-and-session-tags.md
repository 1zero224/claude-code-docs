---
title: 在报告中包含聊天和会话标签
url: https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags
description: 按标签（例如成本代码）报告 Claude Enterprise 在项目、聊天和会话中的用量和成本。
featureMetadata:
  status: beta
  betaHeader: analytics-usage-cost-2026-08-24
---

“Chat and session tags”（聊天和会话标签）用于标记 claude.ai 项目之外的工作，即聊天中以及 Claude Code 和 Cowork 会话中的工作。[用量和成本分析 API](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api) 报告可以将这些工作与您的项目一并统计。这些报告目前面向符合条件的 Claude Enterprise 组织提供 beta 版本。

## 何时使用聊天和会话标签

在以下情况下使用聊天和会话标签：

* 您需要将成本分摊回部门或客户，而他们的部分工作不在项目中
* 您想找出哪些人的用量未分配到任何部门

如果只统计项目标签，请使用[按项目标签生成的报告](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags)。

## 聊天和会话标签的工作原理

某个项目的标签 `cost_code` 设置为 `CC-4410`，成本为 200 美元。该项目之外的一个聊天带有相同的标签，成本为 50 美元。使用聊天和会话标签时，`CC-4410` 的总计为 250 美元。按项目标签生成的报告显示 200 美元，并将其余部分列为无值。

项目中的用量计入该项目的值。项目之外的用量计入其聊天或会话上的值。

## 开始之前

您需要以下条件：

* **访问权限、标签键和 Analytics API 密钥：** 完成[按项目标签生成报告的前提条件](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags#before-you-begin)。带标签的项目是可选的。
* **成员可以添加到聊天和会话的标签：** 在 claude.ai 的[标签页面](https://claude.ai/admin-settings/tags)上，所有者将该标签的 **Chats and sessions** 设置为 **Optional** 或 **Required**。

之后，成员就可以为不在项目中的聊天或会话[添加标签](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags)。

## 按标签获取某月成本

按 `tags.claude_apps[cost_code]` 分组，以获取 12 月份每个 `cost_code` 值在项目、聊天和会话中的成本。在所有出现 `cost_code` 的地方替换为您自己的标签键。`claude_apps` 保持原样。将 `ANTHROPIC_API_KEY` 设置为您的 Analytics API 密钥。

<CodeGroup>
  ```bash cURL
  curl -g "https://api.anthropic.com/v1/organizations/analytics/cost?\
  starting_at=2026-12-01T00:00:00Z&\
  ending_at=2027-01-01T00:00:00Z&\
  group_by[]=tags.claude_apps[cost_code]&\
  limit=1000" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: analytics-usage-cost-2026-08-24" \
    -H "x-api-key: $ANTHROPIC_API_KEY"
  ```

  ```bash CLI
  ant beta:organization:analytics:cost list \
    --starting-at 2026-12-01T00:00:00Z \
    --ending-at 2027-01-01T00:00:00Z \
    --group-by 'tags.claude_apps[cost_code]' \
    --limit 1000
  ```

  ```python Python
  client = anthropic.Anthropic()

  rows = client.beta.organization.analytics.cost.list(
      starting_at="2026-12-01T00:00:00Z",
      ending_at="2027-01-01T00:00:00Z",
      group_by=["tags.claude_apps[cost_code]"],
      limit=1000,
  )

  for row in rows:
      tags = row.group.tags or {}
      cost_code = tags.get("claude_apps", {}).get("cost_code")
      print(f"{cost_code}: {row.cost.amount} cents")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const rows = await client.beta.organization.analytics.cost.list({
    starting_at: "2026-12-01T00:00:00Z",
    ending_at: "2027-01-01T00:00:00Z",
    group_by: ["tags.claude_apps[cost_code]"],
    limit: 1000
  });

  for await (const row of rows) {
    const costCode = row.group.tags?.claude_apps?.cost_code;
    console.log(`${costCode}: ${row.cost.amount} cents`);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.Organization.Analytics.Cost.List(
      new()
      {
          StartingAt = DateTimeOffset.Parse("2026-12-01T00:00:00Z"),
          EndingAt = DateTimeOffset.Parse("2027-01-01T00:00:00Z"),
          GroupBy = ["tags.claude_apps[cost_code]"],
          Limit = 1000,
      }
  );

  await foreach (var row in page.Paginate())
  {
      var costCode = row.Group.Tags?.GetValueOrDefault("claude_apps")?.GetValueOrDefault("cost_code");
      // 没有标签值的行会输出空白的成本代码
      Console.WriteLine($"{costCode}: {row.Cost.Amount} cents");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  rows := client.Beta.Organization.Analytics.Cost.ListAutoPaging(
  	context.Background(),
  	anthropic.BetaOrganizationAnalyticsCostListParams{
  		StartingAt: time.Date(2026, time.December, 1, 0, 0, 0, 0, time.UTC),
  		EndingAt:   anthropic.Time(time.Date(2027, time.January, 1, 0, 0, 0, 0, time.UTC)),
  		GroupBy:    []anthropic.BetaAnalyticsCostGroupBy{"tags.claude_apps[cost_code]"},
  		Limit:      anthropic.Int(1000),
  	},
  )

  for rows.Next() {
  	row := rows.Current()
  	costCode := row.Group.Tags["claude_apps"]["cost_code"]
  	// 没有标签值的行会打印空白的成本代码
  	fmt.Printf("%s: %s cents\n", costCode, row.Cost.Amount)
  }
  if err := rows.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.organization.analytics.cost.CostListParams;
  import java.time.OffsetDateTime;
  import java.util.Map;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = CostListParams.builder()
          .startingAt(OffsetDateTime.parse("2026-12-01T00:00:00Z"))
          .endingAt(OffsetDateTime.parse("2027-01-01T00:00:00Z"))
          .addGroupBy("tags.claude_apps[cost_code]")
          .limit(1000)
          .build();
      var rows = client.beta().organization().analytics().cost().list(params);

      for (var row : rows.autoPager()) {
          var costCode = row.group().tags()
              .map(tags -> tags._additionalProperties().get("claude_apps"))
              .map(values -> values.convert(Map.class))
              .map(values -> values.get("cost_code"))
              .orElse(null);
          IO.println(costCode + ": " + row.cost().amount() + " cents");
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $rows = $client->beta->organization->analytics->cost->list(
      startingAt: new \DateTimeImmutable('2026-12-01T00:00:00Z'),
      endingAt: new \DateTimeImmutable('2027-01-01T00:00:00Z'),
      groupBy: ['tags.claude_apps[cost_code]'],
      limit: 1000,
  );

  foreach ($rows->pagingEachItem() as $row) {
      $costCode = $row->group->tags['claude_apps']['cost_code'] ?? null;
      // 没有标签值的行会输出空白的成本代码
      echo "{$costCode}: {$row->cost->amount} cents\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  page = client.beta.organization.analytics.cost.list(
    starting_at: Time.utc(2026, 12, 1),
    ending_at: Time.utc(2027, 1, 1),
    group_by: ["tags.claude_apps[cost_code]"],
    limit: 1000
  )

  page.auto_paging_each do |row|
    cost_code = row.group.tags&.dig(:claude_apps, :cost_code)
    # 没有标签值的行会打印空白的成本代码
    puts "#{cost_code}: #{row.cost.amount} cents"
  end
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  use anthropic::{Timestamp, types::beta::organization::analytics::cost::CostListParams};

  let client = anthropic::Client::from_env()?;

  let params = CostListParams::builder()
      .starting_at(Timestamp::try_from("2026-12-01T00:00:00Z")?)
      .ending_at(Timestamp::try_from("2027-01-01T00:00:00Z")?)
      .add_group_by("tags.claude_apps[cost_code]")
      .limit(1000)
      .build();
  let mut rows = client
      .beta()
      .organization()
      .analytics()
      .cost()
      .list(params)
      .auto_pager();

  while let Some(row) = rows.try_next().await? {
      let tags = row.group.tags.unwrap_or_default();
      let cost_code = tags
          .get("claude_apps")
          .and_then(|values| values.get("cost_code")?.as_deref())
          .unwrap_or("none");
      println!("{cost_code}: {} cents", row.cost.amount);
  }
  ```
</CodeGroup>

响应中，每个有用量或成本的标签值各对应一行，另外还有一行对应无值的用量。每行的 `group` 包含其值：

```json
{ "tags": { "claude_apps": { "cost_code": "CC-4410" } } }
```

金额以美分为单位。按项目标签生成报告的指南说明了[金额包含哪些内容以及如何获取所有页面](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags#request-the-report)。

## 更改报告涵盖的内容

从同一请求开始，并按如下方式进行更改：

| 要获取 | 更改 |
| ----- | ----- |
| 每个值的成本中来自项目的部分 | 同时按 `claude_project_id` 分组。对于每个值，将带有项目 ID 的行相加。 |
| 哪些人的用量没有标签值 | 按 `actor` 分组以代替标签，并添加一个值为空的 [`claude_apps` 筛选器](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#chat-and-session-tags)。在 URL 中，即为 `tags[claude_apps][cost_code][]=`。 |

在更改范围或添加其他维度之前，请查看[按 `tags.claude_apps` 分组的限制](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#limits-on-grouping-by-claude-apps)。

## 注意事项

[按项目标签生成报告的注意事项](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags#considerations)同样适用于此处。此外，还需考虑以下几点：

* **较早的用量：** 如果之后有人更改了标签，或将聊天或会话移入或移出项目，用量会保留其原有的值。移动之后，[部分较早的用量](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#which-usage-can-change-projects)属于例外情况。
* **无值的成本：** 即使成员为其所有工作都添加了标签，某些成本也[没有标签值](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting#claude-apps-value-is-null)。
* **未知值：** [以 `anthropic:unknown` 开头](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting#a-tag-value-starts-with-anthropic-unknown)的值不属于该标签的值。
