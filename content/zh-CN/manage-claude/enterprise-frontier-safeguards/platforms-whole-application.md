---
title: 为您的整个应用程序使用一个用户配置文件
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-whole-application
description: 当您的路径无需资格检查时，让一个用户配置文件为您的整个应用程序获得批准，并在每个请求中发送其 ID。
---

如果您对[关于终端用户的问题](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#who-must-be-eligible)回答"否"，并且由您持有密钥和存储桶，那么一个用户配置文件即可覆盖您的整个应用程序，用于 [Enterprise Frontier Safeguards（EFS）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms)。这种情况下无需资格检查，也不添加[资格标记](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible)。请仅将该用户配置文件与该密钥和存储桶一起使用。

此路径适用于 Claude Platform。在[云平台](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms)上（包括 Claude Platform on AWS），请在创建任何用户配置文件之前咨询您的客户团队。[EFS 可用性](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#availability)说明了在您的平台上应从何处着手。

## 1. 让用户配置文件获得批准

如果您尚未完成，请先[设置您的组织](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up)，并使用 Claude Console 完成其中的工作区步骤。

您需要一个已获批准用于您整个应用程序的用户配置文件。即使设置过程中创建了另一个用户配置文件，也请继续使用任何已获得该批准的用户配置文件。

在您[创建已开启 EFS 的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#set-up-key-and-bucket)或为工作区开启 EFS 时，Claude Console 可能会询问有关您终端用户的问题。如果您的应用程序还没有已获批准的用户配置文件，下一步操作取决于 Console 是否询问了该问题：

* **如果询问了：** 在选择 EFS 的情况下回答**否**会创建或选择用户配置文件，该用户配置文件已被[标记为 non-promptable](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings)。从 Console 的**用户个人资料**页面复制其 ID，然后[等待 Anthropic 的批准](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-status)。
* **如果没有询问，或者您是通过 Admin API 开启的 EFS：** [创建一个 `application` 用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#send-the-create-request)，并为其申请 EFS 批准。

如需申请批准或跟进批准进度，请联系您的 Anthropic 客户团队。如果您没有客户团队，请联系 [Anthropic 销售团队](https://claude.com/contact-sales)。

## 2. 在每个请求中发送用户配置文件 ID

通过已开启 EFS 的工作区，在 `anthropic-user-profile-id` 标头中发送该 ID。[将用户配置文件 ID 添加到每个请求中](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#name-the-customer)提供了 API 详细信息。

该用户配置文件无法区分您的各个客户，因此请将您用于该客户的 ID 与每个消息 ID 一起记录下来。

## 验证

在获得批准之后、发送真实流量之前，[发送测试请求](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#test-your-setup)，并检查新对象是否出现在您的存储桶中。

## 参考

<CardGroup cols={2}>
  <Card title="工作区和平台规则" icon="sitemap" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules">
    凭据、访问透明度和其他平台。
  </Card>

  <Card title="状态字段和事件" icon="book" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events">
    状态值、功能和状态变化事件。
  </Card>
</CardGroup>
