---
title: 按项目和项目标签报告用量和成本
url: https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags
description: 按项目或成本代码跟踪支出。按 claude.ai 项目或按项目标签细分 Claude Enterprise 的用量和成本。
featureMetadata:
  status: beta
  betaHeader: analytics-usage-cost-2026-08-24
---

假设每个部门都为其自己的 claude.ai 项目中的工作付费，而您需要获取每个项目及其成本代码上个月的支出。按项目和"project tag"（项目标签）分组的[用量和成本分析 API](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api) 报告可以同时为您提供这两项数据。项目标签是您的组织添加到 claude.ai 项目上的标记。它包含一个"tag key"（标签键），例如 `cost_code`，以及一个值，例如 `CC-4410`。

## 何时使用按项目和项目标签生成的报告

在以下情况下，请使用按项目和项目标签生成的报告：

* 将项目中工作的费用分摊回成本中心、客户事务编号或其他代码
* 想了解哪些项目成本最高
* 只需要某一个项目或某一个代码的数据
* 将每个项目的用量和成本加载到您自己的系统中

在以下情况下，请使用其他方式：

* 想在不编写代码的情况下获取总计或 CSV 文件：claude.ai 中的[按项目或标签查看支出](https://claude.ai/admin-settings/usage/projects)页面，适用于该页面提供的时间段
* 想获取包含聊天和会话上的标签的总计（与支出页面的总计一样）：[在报告中包含聊天和会话标签](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags)
* 想为每位成员设置支出限额：[支出限额 API](https://platform.claude.com/docs/zh-CN/manage-claude/spend-limits-api)

这些报告仅适用于 Claude Enterprise 组织。在 Claude Console 组织中，请使用[用量和成本分析 API](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api) 按工作区细分成本。

## 按项目和项目标签生成的报告的工作原理

您可以按项目、按项目标签或同时按两者对报告进行分组。同时按两者分组时，每个具有用量或成本的项目与值组合对应一行。例如，某月的报告可能包含以下各行（此处以名称代替项目 ID 显示）：

| 项目 | `cost_code` | 成本（美元） |
| ----- | ----- | ----- |
| 市场分析 | `CC-4410` | $864 |
| `null` | `null` | $500 |
| 合同审查 | `CC-4410` | $300 |
| 办公室搬迁 | `null` | $150 |

`null` 表示没有项目或没有值的用量。仅按 `cost_code` 分组时，同一个月有两行：`CC-4410` 为 1,164 美元，`null` 为 650 美元。

用量计入产生该用量时其项目所具有的值，因此设置、更改或移除项目标签不会移动之前的用量。只有项目自身的标签才会计入：在这些报告中，项目之外的用量没有标签值，即使其聊天或会话带有标签也是如此。

## 开始之前

您需要以下内容：

* **项目标签的访问权限：** 有关谁拥有访问权限、如何设置标签以及哪些产品会记录项目，请参阅[Track spend by cost code with project tags](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags)。
* **标签键：** 即 claude.ai 中**组织设置**下[标签页面](https://claude.ai/admin-settings/tags)上的标签名称，采用小写形式，并将每个空格替换为下划线。例如，对于 **Cost code**，请使用 `cost_code`。
* **已添加标签的项目：** 在 claude.ai 中或[通过 Admin API](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags#tag-a-project) 为您的项目设置标签。
* **具有 `read:analytics` 作用域的 Analytics API 密钥：** 您的主要所有者会[启用 Analytics API 并创建密钥](https://platform.claude.com/docs/zh-CN/manage-claude/analytics-api#get-access-to-the-claude-enterprise-analytics-api)。[父组织的密钥](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#if-you-use-a-parent-organizations-key)无法按项目标签生成报告。
* **最新版 SDK 或 `ant` CLI（如果您使用）：** 请参阅[客户端 SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview#client-sdks) 或 [CLI 安装](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart#installation)。

示例从 `ANTHROPIC_API_KEY` 环境变量中读取 Analytics API 密钥。

## 按项目和项目标签获取某月的成本

按项目和 `cost_code` 值获取 11 月的成本，并将项目 ID 与名称对应。

### 请求报告

在发送请求之前，请在 `cost_code` 出现的所有位置将其替换为您自己的标签键，并保持 `claude_project` 原样。如需其他月份，请更改两个日期。

<CodeGroup>
  ```bash cURL
  curl -g "https://api.anthropic.com/v1/organizations/analytics/cost?\
  starting_at=2026-11-01T00:00:00Z&\
  ending_at=2026-12-01T00:00:00Z&\
  group_by[]=claude_project_id&\
  group_by[]=tags.claude_project[cost_code]&\
  limit=1000" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: analytics-usage-cost-2026-08-24" \
    -H "x-api-key: $ANTHROPIC_API_KEY"
  ```

  ```bash CLI
  ant beta:organization:analytics:cost list \
    --starting-at 2026-11-01T00:00:00Z \
    --ending-at 2026-12-01T00:00:00Z \
    --group-by claude_project_id \
    --group-by 'tags.claude_project[cost_code]' \
    --limit 1000
  ```

  ```python Python
  client = anthropic.Anthropic()

  rows = client.beta.organization.analytics.cost.list(
      starting_at="2026-11-01T00:00:00Z",
      ending_at="2026-12-01T00:00:00Z",
      group_by=["claude_project_id", "tags.claude_project[cost_code]"],
      limit=1000,
  )

  for row in rows:
      tags = row.group.tags or {}
      cost_code = tags.get("claude_project", {}).get("cost_code")
      print(f"{row.group.claude_project_id}, {cost_code}: {row.cost.amount}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const rows = await client.beta.organization.analytics.cost.list({
    starting_at: "2026-11-01T00:00:00Z",
    ending_at: "2026-12-01T00:00:00Z",
    group_by: ["claude_project_id", "tags.claude_project[cost_code]"],
    limit: 1000
  });

  for await (const row of rows) {
    const costCode = row.group.tags?.claude_project?.cost_code;
    console.log(`${row.group.claude_project_id}, ${costCode}: ${row.cost.amount}`);
  }
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.Analytics.Cost;

  AnthropicClient client = new();

  var page = await client.Beta.Organization.Analytics.Cost.List(
      new()
      {
          StartingAt = DateTimeOffset.Parse("2026-11-01T00:00:00Z"),
          EndingAt = DateTimeOffset.Parse("2026-12-01T00:00:00Z"),
          GroupBy = [BetaAnalyticsCostGroupBy.ClaudeProjectID, "tags.claude_project[cost_code]"],
          Limit = 1000,
      }
  );

  await foreach (var row in page.Paginate())
  {
      var costCode = row.Group.Tags
          ?.GetValueOrDefault("claude_project")
          ?.GetValueOrDefault("cost_code");
      Console.WriteLine($"{row.Group.ClaudeProjectID}, {costCode}: {row.Cost.Amount}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  rows := client.Beta.Organization.Analytics.Cost.ListAutoPaging(
  	context.Background(),
  	anthropic.BetaOrganizationAnalyticsCostListParams{
  		StartingAt: time.Date(2026, time.November, 1, 0, 0, 0, 0, time.UTC),
  		EndingAt:   anthropic.Time(time.Date(2026, time.December, 1, 0, 0, 0, 0, time.UTC)),
  		GroupBy: []anthropic.BetaAnalyticsCostGroupBy{
  			anthropic.BetaAnalyticsCostGroupByClaudeProjectID,
  			"tags.claude_project[cost_code]",
  		},
  		Limit: anthropic.Int(1000),
  	},
  )

  for rows.Next() {
  	row := rows.Current()
  	costCode := row.Group.Tags["claude_project"]["cost_code"]
  	fmt.Printf("%s, %s: %s\n", row.Group.ClaudeProjectID, costCode, row.Cost.Amount)
  }
  if err := rows.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.organization.analytics.cost.BetaAnalyticsCostGroupBy;
  import com.anthropic.models.beta.organization.analytics.cost.CostListParams;
  import java.time.OffsetDateTime;
  import java.util.Map;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = CostListParams.builder()
          .startingAt(OffsetDateTime.parse("2026-11-01T00:00:00Z"))
          .endingAt(OffsetDateTime.parse("2026-12-01T00:00:00Z"))
          .addGroupBy(BetaAnalyticsCostGroupBy.CLAUDE_PROJECT_ID)
          .addGroupBy("tags.claude_project[cost_code]")
          .limit(1000)
          .build();
      var rows = client.beta().organization().analytics().cost().list(params);

      for (var row : rows.autoPager()) {
          var costCode = row.group().tags()
              .map(tags -> tags._additionalProperties().get("claude_project"))
              .map(project -> project.convert(Map.class))
              .map(project -> project.get("cost_code"))
              .orElse(null);
          var projectId = row.group().claudeProjectId().orElse(null);
          IO.println(projectId + ", " + costCode + ": " + row.cost().amount());
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $rows = $client->beta->organization->analytics->cost->list(
      startingAt: new \DateTimeImmutable('2026-11-01T00:00:00Z'),
      endingAt: new \DateTimeImmutable('2026-12-01T00:00:00Z'),
      groupBy: ['claude_project_id', 'tags.claude_project[cost_code]'],
      limit: 1000,
  );

  foreach ($rows->pagingEachItem() as $row) {
      $costCode = $row->group->tags['claude_project']['cost_code'] ?? null;
      echo "{$row->group->claudeProjectID}, {$costCode}: {$row->cost->amount}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  page = client.beta.organization.analytics.cost.list(
    starting_at: Time.utc(2026, 11, 1),
    ending_at: Time.utc(2026, 12, 1),
    group_by: [:claude_project_id, "tags.claude_project[cost_code]"],
    limit: 1000
  )

  page.auto_paging_each do |row|
    cost_code = row.group.tags&.dig(:claude_project, :cost_code)
    puts "#{row.group.claude_project_id}, #{cost_code}: #{row.cost.amount}"
  end
  ```
</CodeGroup>

响应的 `data` 列表包含各行。以下是其中一行，`group` 已作缩略：

```json
{
  "starting_at": "2026-11-01T00:00:00Z",
  "ending_at": "2026-12-01T00:00:00Z",
  "group": {
    ...,
    "claude_project_id": "claude_proj_01KGp4eZNug9ri4kE35RSppq",
    ...,
    "tags": {
      "claude_project": {
        "cost_code": "CC-4410"
      }
    },
    ...
  },
  "cost": {
    "currency": "USD",
    "amount": "86400.000000",
    "list_amount": "96000.000000",
    "requests": 3120
  }
}
```

金额是以美分为单位的十进制字符串，因此 `"86400.000000"` 表示 864.00 美元。每行包含两个金额：

* `amount` 是扣除折扣后、抵扣任何额度之前的成本。向各部门分摊费用时请使用它。它可能与您的发票不一致。
* `list_amount` 是按标价计算的成本。

在基于席位的 Enterprise 计划中，这两个金额都不包括席位所涵盖的用量。

SDK 和 `ant` CLI 会为您请求每一页。使用 cURL 时，请自行请求每一页。要获取所有行，请再次发送相同的请求，并将 `page` 设置为响应中的 `next_page` 值，直到其 `has_more` 为 `false`。

### 将项目 ID 与名称对应

报告以 ID 而非名称显示项目。要获取 11 月的项目名称，请使用相同的 Analytics API 密钥调用与该 ID 相符的 Claude Enterprise Analytics API 端点。发送 `starting_date=2026-11-01` 和 `ending_date=2026-12-01`（不包含该日期）。

| ID 开头为 | 端点 |
| ----- | ----- |
| `claude_proj_` | [Get Chat Project Usage](https://platform.claude.com/docs/zh-CN/api/beta/organization/analytics/apps/chat/projects/list) |
| `chan_`，用于[新版项目体验](https://code.claude.com/docs/zh-CN/claude-projects) | [Get Project Usage](https://platform.claude.com/docs/zh-CN/api/beta/organization/analytics/projects/list) |

两个端点都是分页的，因此请再次发送每个请求，并将 `page` 设置为 `next_page`，直到 `next_page` 为 `null`。SDK 和 `ant` CLI 可以为您完成此操作。

将每个报告行的 `claude_project_id` (java: `claudeProjectId`; php: `claudeProjectID`; csharp, go: `ClaudeProjectID`) 与响应中的 `project_id` (java: `projectId`; php: `projectID`; csharp, go: `ProjectID`) 对应，并读取其 `project_name` (java, php: `projectName`; csharp, go: `ProjectName`)。任一端点都可能出现[项目没有名称](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting#a-project-has-no-name)的情况。

## 检查结果

省略两个分组值后再次发送示例请求。它会返回汇总整个范围的单独一行。除最后几位小数的舍入误差外，报告所有页面中各行的 `amount` (csharp, go: `Amount`) 值之和等于该总计。如果不一致，请查明[各行之和不一致](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting#if-the-rows-dont-add-up)的原因。

## 更改报告涵盖的内容

从相同的请求开始，并更改其中一部分：

| 要获取 | 更改 |
| ----- | ----- |
| 项目标签每个值的一个总计 | 省略 `claude_project_id` 分组值。 |
| 每个项目的一个总计 | 省略 `tags.claude_project[cost_code]` 分组值。 |
| 仅某一个项目或某一个代码的行 | 添加[项目或项目标签筛选器](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#group-and-filter-parameters)。 |
| 每天单独的行 | 将 `time_bucket_width` (java, php: `timeBucketWidth`; csharp, go: `TimeBucketWidth`) 设置为 `1d`。 |
| 令牌用量 | 将相同的参数发送到[用量端点](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api#usage-endpoint)。其各行包含 `usage` (csharp, go: `Usage`)，而不是 `cost` (csharp, go: `Cost`)。 |

与示例请求一样，其中每个请求最多可涵盖 31 天。[按项目或项目标签分组的限制](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#limits-on-grouping)涵盖了更短的时间桶和其他维度。

## 注意事项

在根据这些报告分摊成本之前，请为以下情况做好规划：

* **没有项目的成本：** 报告会将部分成本列在无项目下，例如每次 claude.ai Research 运行的部分成本，以及在您的组织可以按项目报告之前产生的大部分用量。请参阅[没有项目的行包含哪些内容](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting#rows-with-no-project-or-tag-value)。
* **项目标签时机：** 请在项目中开始工作之前为其添加标签。项目标签指南说明了[报告何时显示项目标签](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/rules-and-limits#when-reports-show-a-tag)。
* **过去的月份：** 过去某月某个项目或标签值的总计可能会发生变化，即使其各行之和一致也是如此，且没有固定的日期将其标记为最终数据。请保存每个月的报告，并在之后再次请求该月，以查看[其各行是否发生变化](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting#a-past-months-rows-changed)。
* **自行报告的项目和标签：** 用户为自己的工作选择项目，并为该项目选择标签。Claude 不会检查该工作是否确实属于该项目或标签。
* **已升级的项目：** 报告可能会将[已升级到新版项目体验](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#if-a-project-was-upgraded)的项目列在两个 ID 下，因此它可能有两行。

## 可用性

按项目分组和按项目标签分组均处于 beta 阶段，仅适用于有权访问项目标签的 Claude Enterprise 组织。

## 有关按项目和项目标签生成的报告的更多内容

<CardGroup cols={2}>
  <Card title="排查按项目和项目标签生成的报告问题" icon="wrench" href="https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting">
    将错误或意外的行与其原因对应
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="按项目和项目标签生成报告的规则和限制" icon="list" href="https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits">
    查阅分组和筛选参数、限制以及特殊情况
  </Card>
</CardGroup>

## 相关主题

<CardGroup cols={2}>
  <Card title="使用项目标签对 Claude Enterprise 用量和成本进行分类" icon="key" href="https://platform.claude.com/docs/zh-CN/manage-claude/project-tags">
    通过 Admin API 从您自己的系统设置项目标签
  </Card>
</CardGroup>
