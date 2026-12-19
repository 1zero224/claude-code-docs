---
title: 使用客户自己的存储桶和密钥
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket
description: 何时应由客户为 Enterprise Frontier Safeguards 持有自己的存储桶和密钥，以及客户团队可以在该存储桶中读取哪些内容。
---

借助 [Enterprise Frontier Safeguards（EFS）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms)，客户可以在 Amazon S3 或 Google Cloud Storage 中持有自己的存储桶。客户自己的密钥是可选的。

## 何时使用客户自己的存储桶和密钥

在以下情况下，请使用客户自己的存储桶和密钥：

* 您服务的客户需要将安全数据保存在其云账户中
* 您服务的客户需要能够撤销其密钥

## 客户自己的存储桶的工作原理

您通过一个仅关联到该客户的工作区发送客户的流量，客户的团队负责审查其 [Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases)。

持有密钥的一方可以针对使用该密钥的流量撤销密钥。您的密钥或存储桶发生故障会影响流量使用它们的每一位客户。客户的密钥或存储桶发生故障通常只会影响该客户。

在工作区使用该存储桶后，您无法删除其存储目标位置。客户应计划[保留该存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage-manage?cloud=claude#change-or-stop-using-your-bucket)、密钥（如有），以及 Anthropic 对两者的访问权限。

## 您的客户可以看到的内容

客户流量中您的提示和指令会以[密封的安全数据](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-owned-storage#what-is-stored)的形式加密存储在客户的存储桶中，客户的团队无法读取。客户的团队可以读取存储桶中的对话记录（提示和响应的可读副本）和 Safety Case，其中会显示部分此类文本。

<Warning>
  持有存储桶并发送请求的客户可能会推断出您添加到这些请求中的文本，即使没有 Safety Case 也是如此。这包括您的系统提示、工具定义和工具结果。请勿在这些文本中包含机密信息。
</Warning>

以下三条规则适用于对话记录：

* 客户的存储桶仅接收导致 Safety Case 的请求的对话记录。
* 对话记录会显示 Claude 的响应、工具调用及其结果，以及用户消息，包括您添加到其中的文本。
* 在 Claude Platform 上，对话记录不包含您的系统提示、工具定义、MCP 服务器定义和输出 schema。

若不想让客户看到您的提示，请由您自己持有存储桶。

<CardGroup cols={1}>
  <Card title="设置客户自己的存储桶和密钥" icon="rocket" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up">
    一个关联到您客户的工作区，并已附加客户的存储桶和密钥（如有）。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="存储桶查找和设置文件" icon="file" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files">
    查找存储桶、复用已关联的工作区并审查文件。
  </Card>

  <Card title="工作区和平台规则" icon="sitemap" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules">
    凭据、访问透明度和其他平台。
  </Card>
</CardGroup>

## 相关主题

<CardGroup cols={2}>
  <Card title="为客户完成接入" icon="check" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard">
    让客户的用户配置文件获得批准。
  </Card>

  <Card title="管理客户" icon="sliders" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers">
    批准、Safety Case 和故障。
  </Card>
</CardGroup>
