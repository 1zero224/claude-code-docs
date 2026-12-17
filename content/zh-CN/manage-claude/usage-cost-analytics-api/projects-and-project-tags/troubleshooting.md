---
title: 排查按项目和项目标签生成的报告问题
url: https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting
description: 修复按项目或项目标签进行分组或筛选的请求所返回的错误，并了解行为何为 null、发生变化或各行之和不一致。
featureMetadata:
  status: beta
  betaHeader: analytics-usage-cost-2026-08-24
---

本页列出用量和成本分析 API 针对[按项目和项目标签生成的报告](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags)返回的 `400` 错误，以及可能看起来有误的行。

## 从最新版本开始

如果您使用 SDK 或 `ant` CLI，请确保您使用的是最新版本。请参阅[客户端 SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview#client-sdks) 或 [CLI 安装](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart#installation)。

## 请求返回 `400` 错误

找到与您的请求相符的原因：

| 原因 | 修复方法 |
| ----- | ----- |
| 您的组织没有项目标签的访问权限。 | 在[Track spend by cost code with project tags](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags)中查看谁拥有访问权限。 |
| 请求按您的组织尚未创建的"tag key"（标签键）进行分组。 | 将标签键与 claude.ai 中[标签页面](https://claude.ai/admin-settings/tags)上该标签的名称进行核对。 |
| 请求违反了分组限制。错误消息会说明该限制。 | 修改请求，使其符合[按项目或项目标签分组的限制](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#limits-on-grouping)。 |
| 请求按总计超过 20 个标签值进行筛选。 | 在每个请求中发送更少的值。 |
| 请求使用父组织的密钥按项目标签进行分组或筛选。 | 请改用每个子组织的 Analytics API 密钥。 |
| 请求使用父组织的密钥按项目进行分组或筛选，而它读取的某个组织没有项目标签的访问权限。 | 在 `organization_ids` (curl: `organization_ids[]`; java: `organizationIds`; php: `organizationIDs`; csharp: `OrganizationIds`; go: `OrganizationIDs`) 中列出其他组织。其他[父组织规则](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#if-you-use-a-parent-organizations-key)仍然适用。 |

## 每一行都没有项目或没有标签值

请检查以下原因：

* **请求未按该维度分组：** 除非您按 `claude_project_id` (java: `claudeProjectId`; php: `claudeProjectID`; csharp, go: `ClaudeProjectID`) 分组，否则每一行中它都为 `null` (python: `None`; ruby: `nil`; java: `Optional.empty()`; go: `""`)。除非您按标签分组，否则每一行中的 `tags` (csharp, go: `Tags`) 都为 `null` (python: `None`; ruby, go: `nil`; java: `Optional.empty()`)。
* **您的代码以另一种拼写读取该值：** 请使用[标签键的存储形式](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#project-tag-keys-and-values)，即行中显示的拼写。

如果以上原因都不符合，请参阅[部分行没有项目或没有标签值](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting#rows-with-no-project-or-tag-value)。

## 部分行没有项目或没有标签值

如果您的报告包含聊天和会话标签，请改为参阅[`tags.claude_apps` 值为 `null`](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting#claude-apps-value-is-null)。

这些行是预期的。这类行分为两种，同时按项目和项目标签分组的报告会将它们区分开来。

在该报告中，没有项目 ID 的行也没有标签值。它包含以下用量和成本：

* **项目之外：** 项目之外的用量，即使[其聊天或会话有标签](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags#h_bad620a140)。
* **其他产品：** 来自[不记录项目的产品](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags)的用量。
* **按项目报告之前：** 在您的组织可以按项目报告之前产生的大部分用量。
* **当时未分配项目：** 某些[产生时未分配项目的用量](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#which-usage-can-change-projects)，尽管其会话有项目。
* **个人无法打开的项目：** 某些在个人自己的计算机上通过 Claude Code 或 Cowork 产生的用量，如果该用量是为其无法打开的项目产生的。该项目可能已删除、位于您组织之外，或是其他人的私有项目。
* **Research：** 每次 claude.ai Research 运行的部分成本。该聊天本身的消息仍计入其项目。

有项目 ID 但没有标签值的行，包含产生用量时所在项目没有该标签的值的用量。例如[升级后未复制标签的项目](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#if-a-project-was-upgraded)。

要只列出没有标签值的行，请[筛选没有值的用量](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#project-tag-keys-and-values)。

## 已设置标签的项目显示先前的值或没有值

如果您最近更改了项目标签，请稍后再次查看报告。项目标签指南列出了[报告显示之前的值或没有值](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/troubleshooting#report-shows-previous-value)的其他原因。

## 各行之和与总计不一致

总计来自[省略分组值的同一请求](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags#check-the-result)。最后几位小数的差异是由舍入造成的。要查找更大差异的原因，请按顺序检查以下各项：

1. 检查您是否加上了没有项目或没有标签值的行。
2. 比较报告和总计的 `data_refreshed_at` (java, php: `dataRefreshedAt`; csharp, go: `DataRefreshedAt`) 时间戳。每个响应都在 `data` (csharp, go: `Data`) 旁边包含一个时间戳。如果时间戳不同，说明数据在两次请求之间已刷新，因此请重新发送这两个请求。
3. 如果时间戳相同，请检查您是否读取了每一页。
4. 如果您已读取每一页，请重新发送这两个请求，因为结果可能在分页之间发生变化。

时间戳不会反映分页之间的变化。报告的每一页都会重复第一页的时间戳。

## 过去某月的行发生了变化

这些变化是预期的，因为没有固定日期将某个月标记为最终数据。请先检查以下原因。如果您组织的总计也发生了变化，则适用第一个原因：

* **用量和成本发生了变化：** 根据该 API 的[数据新鲜度](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api#data-freshness)规则，它们可能在之后发生变化。即使某月的各行之和一致，且 `data_refreshed_at` (java, php: `dataRefreshedAt`; csharp, go: `DataRefreshedAt`) 晚于该月月末，该月的数据仍可能不完整。
* **用量在项目之间移动：** 2026 年 12 月 15 日（UTC）之前的某些用量[可能会更换项目](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#which-usage-can-change-projects)。这种移动不会改变您组织的总计。

## 项目标签筛选器未返回任何行或返回所有用量

根据[键和值的规则](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#project-tag-keys-and-values)检查筛选器的值和标签键：

* **没有行：** 请匹配值的大小写，因为值区分大小写。您的组织尚未创建的标签键上的值不匹配任何内容。
* **所有用量：** 您的组织尚未创建的标签键上的空条目匹配所有用量。

## 一个项目出现在多行中

这是预期行为。比较这些行的 ID 和标签值：

* **ID 相同，值相同：** 请求设置了 `time_bucket_width` (java, php: `timeBucketWidth`; csharp, go: `TimeBucketWidth`) 或按另一个维度分组，因此每个时间段或组合各有一行。
* **ID 相同，值不同：** 项目的标签值在该范围内被设置、更改或移除。每个具有用量或成本的值各有一行。
* **ID 不同：** 该项目[已升级](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#if-a-project-was-upgraded)，因此报告可能会将其列在一个 `claude_proj_` ID 和一个 `chan_` ID 下。

## 项目没有名称

检查项目的 ID：

* **以 `chan_` 开头的 ID：** 请调用 [Get Project Usage](https://platform.claude.com/docs/zh-CN/api/beta/organization/analytics/projects/list)，而不是 Get Chat Project Usage。对于私有项目、已删除的项目或没有名称的项目，其 `project_name` (java, php: `projectName`; csharp, go: `ProjectName`) 为 `null` (python: `None`; ruby: `nil`; java: `Optional.empty()`; go: `""`)。您可能无法将这些 ID 与名称对应。
* **以 `claude_proj_` 开头的 ID：** [Get Chat Project Usage](https://platform.claude.com/docs/zh-CN/api/beta/organization/analytics/apps/chat/projects/list) 不包括在从 `starting_date` (java, php: `startingDate`; csharp, go: `StartingDate`) 到 `ending_date` (java, php: `endingDate`; csharp, go: `EndingDate`) 的范围内没有聊天活动的项目。如果某个项目在该范围之外有聊天活动，使用更宽的范围可以返回其名称。范围最早可以从 2026 年 1 月 1 日开始。

## `tags.claude_apps` 值为 `null`

如果每一行都没有值，请检查请求是否按 `tags.claude_apps[<key>]` 分组，以及您的代码是否使用[标签键的存储形式](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits#project-tag-keys-and-values)从 `claude_apps` 读取该值。还请检查该标签是否[允许用于聊天和会话](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags#before-you-begin)。

没有值的行是预期的，即使该标签是必需的。它们包含以下用量和成本：

* 在没有该标签值的项目中产生的用量，即使其聊天或会话在移入该项目之前有值
* 在没有该标签值的聊天或会话中产生的用量，其中包括每个无痕聊天
* 来自[成员无法设置标签的应用](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags)的用量
* 在项目中产生但未记录项目的用量
* 已加标签的聊天或会话中的部分用量，因为应用未随其发送该标签
* 每次 claude.ai Research 运行的部分成本，即使该聊天有标签

## `tags.claude_apps` 值以 `anthropic:unknown` 开头

要找出应向谁询问正确的值，请按该行显示的文本进行筛选，并按 `actor` 分组以代替该标签。当成员的 Claude 应用发送的值与该标签的任何值都不匹配时，就会显示此文本。
