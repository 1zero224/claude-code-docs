---
title: Enterprise Frontier Safeguards 状态字段和事件
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events
description: 在您提供 Enterprise Frontier Safeguards 时，查询客户的状态值、功能和状态变化事件。
---

本页面列出了用于报告您的客户在 [Enterprise Frontier Safeguards（EFS）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms)中状态的[用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#how-it-works)字段和事件。

## `programs.efs` 字段

当您使用 `GET /v1/user_profiles/{id}` 检索客户的用户配置文件时，客户的状态位于 `programs.efs` (csharp, go: `Programs.Efs`) 中。列出用户配置文件时，该字段返回为 `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`)。

(See `user_profile_efs_program` on `user_profiles` in [the API reference](https://platform.claude.com/docs/zh-CN/api/user_profiles#user_profile_efs_program).)

对于已获批准的用户配置文件，`programs.efs` 如下所示：

```json
{
  "status": "active",
  "features": {
    "data_retention_exemption": { "status": "active" },
    "cmek": { "status": "active" },
    "storage": { "status": "active" },
    "human_review_exemption": { "status": "active" }
  }
}
```

`status` 字段为 `pending`、`active` 或 `rejected`，具体说明请参阅[等待 Anthropic 的批准](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-status)。

`features` 字段说明批准涵盖的内容。每项功能的 `status` 为 `active` 或 `inactive`。以下是各项功能及其允许客户流量使用的内容：

* `data_retention_exemption`：通常[需要数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)的模型
* `cmek`：[由您或客户持有的加密密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-managed-keys)
* `storage`：[由您或客户持有的存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-owned-storage)
* `human_review_exemption`：[已关闭 Anthropic Human Review](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review) 的工作区

以下规则适用于该字段：

* 对于您已标记的客户，所有四项功能通常会在批准后几秒钟内变为 `active`，但也可能需要几分钟。
* 某项功能可能会变为 `inactive`，而 `programs.efs.status` (csharp, go: `Programs.Efs.Status`) 仍保持 `active`。
* 状态变化并不总是会更新用户配置文件的 `updated_at` (java, php: `updatedAt`; csharp, go: `UpdatedAt`)，因此该字段无法显示需要再次检查哪些客户。
* `programs.edc` 字段不适用。它报告的是 [Enterprise Data Controls](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#enterprise-data-controls)，而您无法向您的客户提供该功能。

## 状态变化事件

`user_profile.program_status_updated` 事件表示客户的 EFS 状态可能已发生变化。例如，当 Anthropic 批准或撤回批准时、当某项功能变为 `inactive` 时，或在您[为客户终止 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-offboard#remove-a-mark) 之后，Anthropic 会发送此事件。要让 webhook 端点订阅此事件并对每个事件采取行动，请按照[接收状态变化事件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#receive-status-change-events)操作。

该事件不包含状态。其 `data.user_profile_id` 指明客户的用户配置文件：

```json
{
  "type": "event",
  "id": "whe_8c1d3e7a2f9b4d6e0a5c7f1b3d9e2a4c",
  "created_at": "2026-11-20T17:02:41Z",
  "data": {
    "type": "user_profile.program_status_updated",
    "user_profile_id": "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    "id": "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    "organization_id": "org_011CZkZBj9RsYd3wNcHvKq6t"
  }
}
```

对于一次变化，您可能会收到多个事件，这些事件具有不同的顶层 `id` 值；您也可能收到一个在 `programs.efs` (csharp, go: `Programs.Efs`) 中没有可见变化的事件。

以下变化不会发送事件，因此需要进行[定期检查](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#respond-to-status-changes)：

* 因您[标记客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible)而变为 `pending`
* 拒绝未获得 EFS 批准的用户配置文件
* 在您注册 webhook 端点之前或在其被禁用期间发生的变化
* 最后一次投递重试失败的变化
* 用户配置文件的删除

## 关于为您的客户提供 EFS 的更多信息

<CardGroup cols={3}>
  <Card title="向您的客户提供 EFS" icon="shield" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms">
    工作原理，以及适合您的路径。
  </Card>

  <Card title="设置您的组织" icon="settings" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up">
    条款、存储桶和工作区，只需设置一次。
  </Card>

  <Card title="故障排除" icon="wrench" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting">
    被拒绝的更改、缺失的控件和错误代码。
  </Card>
</CardGroup>

## 更多参考

<CardGroup cols={2}>
  <Card title="工作区和平台规则" icon="sitemap" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules">
    凭据、访问透明度和其他平台。
  </Card>

  <Card title="存储桶查找和设置文件" icon="file" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files">
    查找存储桶、复用已关联的工作区并审查文件。
  </Card>
</CardGroup>
