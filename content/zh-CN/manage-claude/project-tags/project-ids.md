---
title: 用于项目标签的项目 ID
url: https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/project-ids
description: 从何处获取用于项目标签端点的 claude.ai 项目 ID，以及受保护、已升级和已归档的项目如何表现。
featureMetadata:
  status: beta
  betaHeader: ce-project-tags-2026-10-09
---

本页列出了[项目标签](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags)所用项目 ID 的来源，以及需要特殊处理的项目类型。

## 项目 ID 的来源

<Warning>
  如果您使用 Compliance API，请将其 `read:compliance_user_data` 作用域放在单独的密钥上，而不要放在用于设置项目标签的密钥上。具有该作用域的密钥可以读取您组织中的每个聊天、文件和项目。
</Warning>

要获取经典项目的 ID 或一次获取多个 ID，请使用以下来源之一：

* claude.ai 中 **组织设置** 下[按项目或标签划分的支出](https://claude.ai/admin-settings/usage/projects)页面上的 **Export CSV**

  * **您需要：** 可以查看按项目划分的支出的角色
  * **它列出的内容：** 在您选择的时间段内（最长为最近 30 天）有支出的两类项目
  * **ID 所在位置：** 按项目分组时的 **Project ID** 列

* [Claude Enterprise Analytics API](https://platform.claude.com/docs/zh-CN/manage-claude/analytics-api#get-access-to-the-claude-enterprise-analytics-api) 中用于经典项目的 [Get Chat Project Usage](https://platform.claude.com/docs/zh-CN/api/beta/organization/analytics/apps/chat/projects/list)，以及用于新版项目体验的 [`GET /v1/organizations/analytics/projects`](https://platform.claude.com/docs/zh-CN/manage-claude/analytics-api#how-metrics-are-defined)

  * **您需要：** 已开启 Analytics API 并具有 `read:analytics` 作用域
  * **它列出的内容：** 在您请求的时间段内有活动的项目（对于经典项目，指聊天活动）
  * **ID 所在位置：** `project_id`

* [Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api) 中的[列出项目](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/list)

  * **您需要：** 已开启 Compliance API 并具有 `read:compliance_user_data` 作用域
  * **它列出的内容：** 所有项目，包括已删除的经典项目和从未有人使用过的项目
  * **ID 所在位置：** `id`

对于任何未向整个组织开放的项目，CSV 文件会显示 **Private project** 来代替项目名称。

如果您无法获取某个经典项目的 ID，可以由能够编辑该项目的人员在 claude.ai 中为其添加标签。

## 使用哪个 ID 和 Admin API 密钥

以下情况会影响请求需要使用哪个 ID 以及哪个 Admin API 密钥：

* **新版项目体验中的项目：** 响应中的 `claude_project_id` 包含该项目的 `chan_` ID。
* **已归档的项目：** 已归档的经典项目可能是已被升级的项目。请参阅[升级后的项目](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/project-ids#upgraded-projects)。
* **关联组织中的项目：** 在父组织下关联的每个 Claude 组织都需要自己的 Admin API 密钥。

## 通过受信任设备保护的项目

新版项目体验中的项目可以被设置为受保护，使用户只能在其注册为受信任的设备上使用该项目。这会通过以下方式影响项目标签：

* Admin API 密钥不与设备绑定。针对此类项目标签的请求会返回与已删除项目相同的 `404` 错误。
* 项目会保留其标签。
* 没有任何 API 会显示哪些项目受到保护。

如果 **Require trusted devices** 已开启，则用户在受信任设备上创建的私有项目可能从一开始就受到保护。该设置位于 claude.ai 中 **组织设置** 下 [Capabilities](https://claude.ai/admin-settings/capabilities) 页面的 **Remote sessions** 下。即使您的组织之后关闭了该设置，该项目仍会保持受保护状态。

## 升级后的项目

升级会归档经典项目并创建升级后的项目，即新版项目体验中具有自己 ID 的项目。这会通过以下方式影响项目标签：

* **两个 ID 都有效：** 您可以在这些端点中使用任一 ID。
* **新的工作在升级后的项目中进行：** 要为这些工作添加标签，请使用升级后项目的 ID。升级后使用经典 ID 设置的标签会保留在经典项目上，不会应用到升级后的项目。
* **没有字段关联这两个 ID：** 从升级后项目的 claude.ai URL 中复制其 ID，即 `/project/` 之后、任何问号之前的部分，或请参阅[项目 ID 的来源](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/project-ids#sources-of-project-ids)。
* **标签通常会沿用：** 升级后的项目通常会获得经典项目的标签。在 2026 年 11 月 30 日或之前升级的项目可能需要重新添加标签。
* **较早的聊天和会话会保留：** 升级前开始的聊天和会话所产生的用量仍计入经典项目及其标签之下。
