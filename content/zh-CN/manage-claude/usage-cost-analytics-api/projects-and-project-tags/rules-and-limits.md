---
title: 按项目和项目标签生成报告的规则和限制
url: https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits
description: 按项目和项目标签对用量和成本进行分组和筛选时适用的参数、限制和规则，包括父组织和已升级的项目。
featureMetadata:
  status: beta
  betaHeader: analytics-usage-cost-2026-08-24
---

当您[按项目和项目标签报告用量和成本](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags)时，适用以下规则和限制。

## 分组和筛选参数

[用量端点](https://platform.claude.com/docs/zh-CN/api/beta/organization/analytics/usage/list)和[成本端点](https://platform.claude.com/docs/zh-CN/api/beta/organization/analytics/cost/list)都接受以下参数。

<Warning>
  项目标签筛选器的键和值是 URL 的一部分，因此可能出现在请求日志中。请参阅[如何避免某个值出现在 URL 中](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#project-tag-filters-in-request-logs)。
</Warning>

请将 `cost_code` 和 `CC-4410` 替换为您自己的标签键和值，并保持 `claude_project` 原样：

| 要获取 | 发送 |
| ----- | ----- |
| 每个项目一行 | `group_by[]=claude_project_id` |
| 该标签的每个值一行 | `group_by[]=tags.claude_project[cost_code]` |
| 仅限您指定的项目 | `claude_project_ids[]=claude_proj_...` |
| 仅限具有该标签值的用量 | `tags[claude_project][cost_code][]=CC-4410` |

以下规则适用于表中的形式：

* **标签形式：** 两者有所不同。分组值以 `tags.` 开头，而筛选器以 `tags[` 开头。
* **项目 ID：** 请使用报告行中的 `claude_project_id` (java: `claudeProjectId`; php: `claudeProjectID`; csharp, go: `ClaudeProjectID`)，或在项目标签指南中[查找项目的 ID](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags#find-a-projects-id)。对于[已升级的项目](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#if-a-project-was-upgraded)，请为其每个 ID 添加一个条目。
* **特殊字符：** 如果键或值包含特殊字符，请遵循[键和值的规则](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#project-tag-keys-and-values)。
* **cURL 中的方括号：** 请使用 `-g` 选项，以便 cURL 按原样发送它们。

表中显示的是用于 URL 的形式。SDK 和 `ant` CLI 会根据以下参数将相同的形式放入 URL：

* **按项目或项目标签分组：** `group_by` (cli: `--group-by`; java, php: `groupBy`; csharp, go: `GroupBy`) 接受 `group_by[]=` 之后的文本。
* **按项目筛选：** `claude_project_ids` (cli: `--claude-project-id`; java: `claudeProjectIds`; php: `claudeProjectIDs`; csharp: `ClaudeProjectIds`; go: `ClaudeProjectIDs`) 接受 ID。
* **按项目标签筛选：** `tags` (cli: `--tags`; csharp, go: `Tags`) 将每个键及其值嵌套在 `claude_project` (java, php: `claudeProject`; csharp, go: `ClaudeProject`) 下。在 JSON 中，即 `{"claude_project": {"cost_code": ["CC-4410"]}}`。

## 请求日志中的项目标签筛选器

要避免筛选器的值出现在 URL 和请求日志中，请在[分组限制](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#limits-on-grouping)范围内按该标签分组，并使用该值对应的行。分组仍会将标签的键放入 URL 中。

## 项目标签的键和值

以下规则适用于请求和行中的键和值：

* **大小写：** 在报告请求中，值区分大小写，键不区分。
* **行中的键：** 行中显示的是键的存储形式，可能与您发送时的拼写不同。要在代码中从行读取值，请使用键的存储形式。如果您拥有具有 `read:project_tags` 作用域的 Enterprise Admin API 密钥，则可以[列出您的标签键](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags#list-your-tag-keys)的存储形式。
* **包含多个值或键的筛选器：** 同一键的多个值以 OR 组合，不同键之间以 AND 组合。
* **筛选器中的值：** 一个请求最多可以按总计 20 个标签值进行筛选。超过此数量的请求会返回 `400` 错误。
* **特殊字符：** 对包含空格或其他特殊字符（例如 `+` 或 `&`）的值进行 URL 编码。对键中的 `+` 或 `=` 进行 URL 编码。仅在您自己编写的 URL 中执行此操作。SDK 和 `ant` CLI 会为您编码值和键。
* **没有某标签值的用量：** 要筛选出这类用量，请添加一个空条目：`tags[claude_project][cost_code][]=`。使用 SDK 或 `ant` CLI 时，请传递空字符串作为值。
* **您的组织尚未创建的键：** 在筛选器中，此类键上的值不匹配任何内容，而空条目匹配所有用量。

## 按项目或项目标签分组的限制

这些限制适用于按项目、按项目标签或同时按两者分组的请求。它们不适用于仅按项目或项目标签筛选的请求。对于包含聊天和会话标签的报告，请参阅[按 `tags.claude_apps` 分组的限制](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#limits-on-grouping-by-claude-apps)。

这些限制取决于请求是否还按其他维度（例如 `model`）分组。除 `claude_project_id`、项目标签、`cost_type` 和 `token_type` 之外，所有维度都算作其他维度。

| [`group_by[]` 中的其他维度](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api#how-results-are-shaped) | `time_bucket_width` | 最长范围 | `group_by[]` 中的项目标签 |
| ----- | ----- | ----- | ----- |
| 无 | `1d` 或未设置 | 31 天 | 最多 5 个 |
| 无 | `1h` | 3 天 | 最多 1 个 |
| 无 | `1m` | 6 小时 | 最多 1 个 |
| 一个或多个，例如 `model` | `1d` 或未设置 | 3 天 | 最多 5 个 |
| 一个或多个 | `1h` 或 `1m` | 不支持 | 不支持 |

以下规则同样适用：

* **API 对 `group_by` (curl: `group_by[]`; java, php: `groupBy`; csharp, go: `GroupBy`) 中最多五个维度的限制：** `claude_project_id` 计入该限制，项目标签不计入。
* **范围结束：** 如果请求设置了 `time_bucket_width` (java, php: `timeBucketWidth`; csharp, go: `TimeBucketWidth`) 或包含其他维度，则 `ending_at` (java, php: `endingAt`; csharp, go: `EndingAt`) 为必填项。
* **`rbac_group_id`：** 您不能同时按它分组，也不能同时使用 `rbac_group_ids` (curl: `rbac_group_ids[]`; java: `rbacGroupIds`; php: `rbacGroupIDs`; csharp: `RbacGroupIds`; go: `RBACGroupIDs`) 进行筛选。

违反限制的请求会返回 `400` 错误。

## 父组织的密钥

[父组织的密钥](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api#report-across-a-parent-organization)会跨其子组织进行报告。使用该密钥时，适用以下规则：

* **项目标签：** 按项目标签分组或筛选的请求会返回 `400` 错误，因为每个组织都有自己的标签。请改用每个子组织的 Analytics API 密钥。
* **项目：** 如果请求读取的每个组织都有项目标签的访问权限，则按 `claude_project_id` 分组和按 `claude_project_ids` (curl: `claude_project_ids[]`; java: `claudeProjectIds`; php: `claudeProjectIDs`; csharp: `ClaudeProjectIds`; go: `ClaudeProjectIDs`) 筛选均可正常工作。否则，请求会返回 `400` 错误。要排除没有访问权限的组织，请在 `organization_ids` (curl: `organization_ids[]`; java: `organizationIds`; php: `organizationIDs`; csharp: `OrganizationIds`; go: `OrganizationIDs`) 中列出其他组织。
* **限制：** 按 `claude_project_id` 分组还仅限于[限制表](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#limits-on-grouping)的第一行。
* **项目名称：** 您无法调用 [Get Chat Project Usage](https://platform.claude.com/docs/zh-CN/api/beta/organization/analytics/apps/chat/projects/list) 或 [Get Project Usage](https://platform.claude.com/docs/zh-CN/api/beta/organization/analytics/projects/list)，因此请使用每个子组织的 Analytics API 密钥获取名称。

## 用量如何分配给项目

产生时已分配给某个项目的用量会一直留在该项目中。某些用量在产生时可能未分配项目：

* 某些会话中的用量，例如在 claude.ai 上启动的 Cowork 会话，或 [Chat and Cowork unified](https://platform.claude.com/docs/zh-CN/manage-claude/analytics-api#how-metrics-are-defined) 中的聊天。Chat and Cowork unified 将 Cowork 的功能引入 claude.ai 聊天。
* 会话被添加到项目之前产生的用量。

这部分未分配的用量保留在没有项目的行中，除非它产生于 2026 年 12 月 15 日（UTC）之前。该日期之前产生的未分配用量按以下方式处理：

* **列在何处：** 这部分用量可能会列在数据最后一次计算时其会话所属的项目下。仅当该项目的 ID 以 `claude_proj_` 开头时才会这样做。否则，这部分用量会出现在没有项目的行中。
* **如何移动：** 过去某月按项目的拆分可能会重新计算。这部分用量随后可能首次移入某个项目、移入另一个项目，或移入没有项目的行。
* **其标签值：** 移动后，其标签值会变为其新项目在该用量产生时所具有的值。

## 报告中的已升级项目

升级经典项目（将聊天捆绑在一起）会创建一个拥有自己 `chan_` ID 的项目。经典项目保留其 `claude_proj_` ID，因此报告可能会在两个 ID 下列出该项目。项目标签指南中关于[升级后的项目](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/project-ids#upgraded-projects)的规则说明了升级何时会复制标签，以及如何获取升级后项目的 ID。

在按项目标签生成的报告中，升级会产生以下影响：

* **如果升级复制了经典项目的标签：** 两个 ID 的用量归在同一标签值下，直到其中一个项目的标签发生变化。
* **如果未复制：** 在 `chan_` ID 上设置标签之前，该 ID 下的用量没有标签值。

## 聊天和会话标签

要[包含聊天和会话标签](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags)，请在[按标签分组或筛选](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#group-and-filter-parameters)时用 `claude_apps` 代替 `claude_project`。例如，URL 中的筛选器为 `tags[claude_apps][cost_code][]=CC-4410`。使用 SDK 或 `ant` CLI 时，`tags` (cli: `--tags`; csharp, go: `Tags`) 筛选器将每个键及其值嵌套在 `claude_apps` (java, php: `claudeApps`; csharp, go: `ClaudeApps`) 下。

关于[请求日志](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#project-tag-filters-in-request-logs)、[键和值](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#project-tag-keys-and-values)以及[父组织的密钥](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#if-you-use-a-parent-organizations-key)的规则同样适用于这些标签。

如果某个标签在[列出项目标签键](https://platform.claude.com/docs/zh-CN/api/beta/organization/apps/project_tag_keys/list)中的 `allow_on_chats_and_sessions` (java, php: `allowOnChatsAndSessions`; csharp, go: `AllowOnChatsAndSessions`) 为 `true`，则成员可以将该标签添加到聊天和会话中。该请求需要具有 `read:project_tags` 作用域的 Enterprise Admin API 密钥。

### 按 `tags.claude_apps` 分组的限制

`tags.claude_apps[<key>]` 适用[按项目标签分组的限制](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#limits-on-grouping)，但有以下区别：

* **与 `claude_project_id` 一起使用时：** `time_bucket_width` (java, php: `timeBucketWidth`; csharp, go: `TimeBucketWidth`) 必须为 `1d` 或未设置。
* **与任何其他标签（包括项目标签）一起使用时：** 适用与其他维度一起分组时的限制，因此最长范围为 3 天。两种标签都计入五个标签的限制，且都不计入五个维度的限制。
