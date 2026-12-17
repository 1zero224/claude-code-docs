---
title: 项目标签规则和限制
url: https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/rules-and-limits
description: 项目标签 Admin API 的端点、限制和规则，包括归档和报告时效。
featureMetadata:
  status: beta
  betaHeader: ce-project-tags-2026-10-09
---

本页列出了通过 Admin API 管理[项目标签](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags)时适用的规则和限制。

## 项目标签端点

API 参考中列出了每个端点的参数和响应。所有路径都位于 `https://api.anthropic.com/v1/organizations/apps` 下：

| 端点 | 请求 |
| ----- | ----- |
| [列出项目标签键](https://platform.claude.com/docs/zh-CN/api/beta/organization/apps/project_tag_keys/list) | `GET /project_tag_keys` |
| [获取项目标签键](https://platform.claude.com/docs/zh-CN/api/beta/organization/apps/project_tag_keys/retrieve) | `GET /project_tag_keys/{project_tag_key_id}` |
| [列出项目标签值](https://platform.claude.com/docs/zh-CN/api/beta/organization/apps/project_tag_keys/values/list) | `GET /project_tag_keys/{project_tag_key_id}/values` |
| [添加项目标签值](https://platform.claude.com/docs/zh-CN/api/beta/organization/apps/project_tag_keys/values/create) | `POST /project_tag_keys/{project_tag_key_id}/values` |
| [获取项目标签](https://platform.claude.com/docs/zh-CN/api/beta/organization/apps/projects/tags/retrieve) | `GET /projects/{claude_project_id}/tags` |
| [更新项目标签](https://platform.claude.com/docs/zh-CN/api/beta/organization/apps/projects/tags/update) | `POST /projects/{claude_project_id}/tags` |

## 限制

项目标签有以下限制：

| 内容 | 限制 |
| ----- | ----- |
| 组织中处于活动状态的标签键 | 64 |
| 请求之后项目上的标签数（包括其标签键已归档的标签） | 16 |
| 一个设置标签的请求中的标签键数（包括移除项） | 64 |
| 标签键列表中处于活动状态的值 | 250,000 |

## 标签键名称和值的规则

以下规则适用于您发送的名称和值：

* **精确匹配：** `tags` 中的名称必须与标签键的 `key` 完全匹配，包括大小写。API 以相同方式比较值。同一文本的两种 Unicode 形式会被视为两个值。

* **字符：** 值必须满足以下规则：

  * 长度为 1–256 个字符，可以包含空格和逗号。
  * 不能以空白字符开头或结尾，也不能以 `anthropic:` 开头（不区分大小写）。
  * 不能包含制表符、换行符、其他控制字符或不可见字符，例如零宽空格或组合表情符号中的连接符。

## 如果标签键或值已归档

归档不会更改任何项目：项目会保留其已有的标签，API 仍会返回这些标签。您仍然可以执行的操作取决于归档的内容：

* **项目已有的值：** 再次发送该值不会产生任何更改，并且始终会成功，即使标签键或该值已归档。
* **已归档的标签键：** 您可以从项目中移除其值。您不能为项目设置该标签键的新值，也不能向其列表添加值。
* **已归档的值：** 您不能将其设置到尚未拥有该值的项目上。
* **已切换为任意值的标签键：** 它会保留其列表，但 API 不会返回该列表。列表中已归档的值仍会被拒绝。

## 报告何时显示项目标签

更改可能需要数小时才能反映到报告中。在此之前，报告可能会将之后的用量显示在之前的值下或不显示在任何值下。报告通常会在 1 到 2 天内纠正此情况。

## Admin API 密钥可以更改的内容

具有项目标签作用域的 Admin API 密钥不受 claude.ai 中用户所受限制的约束：

* **您无法编辑的项目：** Admin API 密钥可以读取和设置其组织内所有项目（包括私有项目）的标签，但[返回 `404` 错误的项目](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags#which-projects-can-have-tags)除外。在 claude.ai 中，只有可以编辑项目的用户才能设置其标签。
* **必需的标签键：** Admin API 密钥可以移除您的组织要求新建项目必须具有的标签键的值。在 claude.ai 中，用户可以更改该值，但不能移除它。API 不会指明哪些标签键是必需的。

仅具有 `write:project_tags` 的 Admin API 密钥仍然可以看到项目的标签，因为每个设置或移除标签的请求都会返回所有标签。

## 仍需在 claude.ai 中完成的操作

Admin API 无法创建标签键或项目。组织所有者还需要在 claude.ai 的[标签页面](https://claude.ai/admin-settings/tags)中执行以下任务：

* 归档或恢复标签键
* 归档或恢复标签键列表中的值
* 在 **Predefined values only** 和 **Any value** 之间切换标签键
* 将标签键设为新建项目的必需项
* 允许在聊天和会话上使用标签键，或将其设为新聊天和新会话的必需项

## 速率限制

这些端点计入您组织的 [Admin API 速率限制](https://platform.claude.com/docs/zh-CN/manage-claude/user-management#rate-limits)。每个请求只指定一个项目或添加一个值，因此在规划批量作业时请考虑该限制。

有关应重新发送哪些错误的请求，请参阅[请求返回 `429` 或 `503` 错误](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/troubleshooting#retryable-errors)。对于刚刚创建的项目，请参阅[针对单个项目或标签键的请求返回 `404` 错误](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/troubleshooting#one-request-returns-404)。

## Activity Feed 活动

每个进行了更改的请求都会向您组织的 [Compliance API Activity Feed](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed) 添加一个活动。添加值时，其 `type` 为 `claude_project_tag_key_values_updated`；设置或移除标签时，其 `type` 为 `claude_project_tags_updated`。有关其字段，请参阅[查询合规活动](https://platform.claude.com/docs/zh-CN/api/compliance/activities/list)。

如果请求返回 `503` 错误但确实进行了更改，Activity Feed 中可能没有对应的活动。

## 调用这些端点的代码规则

在调用项目标签端点的代码中遵循以下规则：

* 在运行开始时列出您的标签键。如果该请求返回 `404` 错误，请停止运行（请参阅[每个请求都返回 `404` 错误](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/troubleshooting#every-request-returns-404)）。
* 不要在多次运行之间存储 `allow_any_value`。所有者可以随时切换它。
* 将项目 ID 视为不透明字符串，并原样发送。
