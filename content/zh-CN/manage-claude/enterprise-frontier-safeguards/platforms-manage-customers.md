---
title: 管理使用 Enterprise Frontier Safeguards 的客户
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers
description: 跟踪批准状态、审查 Safety Case、追溯访问记录，并在客户的密钥或存储桶发生故障时做出响应。
---

Anthropic 可以撤回客户的 [Enterprise Frontier Safeguards（EFS）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms)批准，然后在已开启 EFS 的工作区中拒绝该客户的请求。在您[为客户完成接入](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard)后定期检查，可以比请求失败更早地发现此类变化。

## 跟踪批准状态

定期检索每个客户的[用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#how-it-works)并读取 `programs.efs` (csharp, go: `Programs.Efs`)，方法与[等待 Anthropic 的批准](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-status)中相同。[状态变化事件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#receive-status-change-events)可让您更早进行检查，但并不涵盖所有变化，因此请保留定期检查。

| 您读取到的内容 | 应采取的操作 |
| ----- | ----- |
| `programs.efs.status` (csharp, go: `Programs.Efs.Status`) 为 `rejected` | [将客户的流量迁出 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-offboard#move-off-efs)。 |
| 在您移除[资格标记](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible)后，`programs.efs` (csharp, go: `Programs.Efs`) 为 `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`) | 这是预期行为。 |
| `programs.efs` (csharp, go: `Programs.Efs`) 为 `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`)，且您未移除标记 | 按照[客户没有状态](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting#no-status)进行处理。 |
| 您[依赖的某项功能](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events#programs-field)为 `inactive` | 如果您未移除标记，请咨询您的 Anthropic 客户团队。 |

对于获得零数据保留（ZDR）而非 EFS 的客户，请按照[停止 ZDR 的规则](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-with-zdr)进行处理，而不是按照 `rejected` 和 `inactive` 这两行进行处理。

### 接收状态变化事件

组织 webhook 仅在 Claude Platform 上可用，已获批准提供 EFS 的组织通常无需申请其访问权限。以下步骤可让您在客户的状态可能发生变化时收到事件：

<Steps>
  <Step title="订阅该事件">
    在 Claude Console 中为组织 webhook 端点订阅 **已更新计划状态**，或通过 API 在 `enabled_events` (java, php: `enabledEvents`; csharp, go: `EnabledEvents`) 中列出 `user_profile.program_status_updated`。有关注册端点、验证签名和处理重复事件的信息，请参阅[组织 webhook](https://platform.claude.com/docs/zh-CN/manage-claude/organization-webhooks)。
  </Step>

  <Step title="处理每个事件">
    对于每个事件，检索 `data.user_profile_id` 所指定的用户配置文件，并按照[跟踪批准状态](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#respond-to-status-changes)中的方法根据其 `programs.efs` (csharp, go: `Programs.Efs`) 采取操作。该状态可能比事件更新。该请求返回 404 错误表示用户配置文件已被删除。
  </Step>
</Steps>

[状态变化事件参考](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events#status-change-events)列出了该事件的字段以及它不报告的变化。如果注册端点时返回 403 或 404 错误，请按照 [webhook 注册问题的解决方法](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting#webhook-errors)进行处理。

## 使用最新的资格列表

[检查是否有新版本](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#when-theres-a-new-version)的[资格列表](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-eligibility)，并将其用于您尚未标记的客户。

在您首次为客户提供 EFS 服务时符合条件的客户，即使之后不再出现在列表中，也仍然符合条件，除非 Anthropic 另行通知您。

## 审查您客户的 Safety Case

当您[持有客户的存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#choose-who-holds-keys-and-buckets)时，您的团队需按照[审查 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases) 进行操作。要将您的[轮询 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#poll) 范围缩小到该客户，请将其用户配置文件 ID 添加为 `user_profile_id` (java: `userProfileId`; php: `userProfileID`; csharp, go: `UserProfileID`) 查询参数。该筛选条件可能会遗漏某个 Safety Case。如需检查，请在不使用该筛选条件的情况下列出，并匹配 `transcripts[].user_profile_id` (java: `transcripts[].userProfileId`; php: `transcripts[].userProfileID`; csharp, go: `Transcripts[].UserProfileID`)。

要查找某条消息对应的客户，请在您的[消息 ID 日志](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#name-the-customer)中查找该消息 ID。

<Warning>
  指定某个客户用户配置文件的 Safety Case 也可能列出其他客户的消息。在向该客户展示之前，请只保留您使用其用户配置文件发送的消息。
</Warning>

持有自己存储桶的客户会审查自己的 Safety Case，您无法响应这些 Safety Case。您仍然是客户在 Safety Case 方面的联系人，而且 [Enterprise Frontier Safeguards 常见问题](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/faq)不涵盖通过您获得 EFS 的公司。

## 将访问透明度记录追溯到客户

访问透明度记录会发送到您的 [Compliance API 活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)，而不是直接发送给您的客户。请在那里[检查访问透明度](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#check-access-transparency)。

要查找某条记录对应的客户，请读取其 `user_profile_id`。如果该记录没有此字段，请将其 `resource_details.id`（即消息 ID）与您的日志进行匹配。两个字段都没有的记录不指向任何客户。

在 Claude Platform 上，目前存储桶中的安全数据没有[访问透明度](https://platform.claude.com/docs/zh-CN/manage-claude/access-transparency)记录，因此您客户的[密封的安全数据](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-owned-storage#what-is-stored)也没有此类记录。

## 在客户的密钥或存储桶发生故障时告知客户

当密钥被撤销或禁用，或存储桶未通过[每日检查](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage-manage#bucket-health)时，Anthropic 通常会向您的组织（而非您的客户）发送电子邮件。请告知持有该密钥或存储桶的客户，以便他们在自己的云账户中修复故障。不要仅依赖该电子邮件。请让拥有自己存储桶的客户检查新对象是否持续到达。

在 Claude Platform 上，您还可以订阅[加密密钥事件](https://platform.claude.com/docs/zh-CN/manage-claude/organization-webhooks#encryption-key-events)和[客户自有存储事件](https://platform.claude.com/docs/zh-CN/manage-claude/organization-webhooks#customer-owned-storage-events)。恢复方式与任何[故障密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-managed-keys#if-your-key-stops-working)或[故障存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage-manage#if-your-bucket-stops-working)相同。

## 参考

<CardGroup cols={2}>
  <Card title="状态字段和事件" icon="book" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events">
    状态值、功能和状态变化事件。
  </Card>

  <Card title="存储桶查找和设置文件" icon="file" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files">
    查找存储桶、复用已关联的工作区并审查文件。
  </Card>
</CardGroup>

## 相关主题

<CardGroup cols={2}>
  <Card title="为客户终止 EFS" icon="lock" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-offboard">
    迁移流量、移除标记或删除用户配置文件。
  </Card>

  <Card title="故障排除" icon="wrench" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting">
    被拒绝的更改、缺失的控件和错误代码。
  </Card>
</CardGroup>
