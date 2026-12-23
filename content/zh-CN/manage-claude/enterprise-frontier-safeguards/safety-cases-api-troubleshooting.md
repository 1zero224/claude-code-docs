---
title: Safety Cases API 故障排除
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting
description: 修复失败的 Safety Cases API 请求，并调查您无法读取的被标记的消息。
---

根据 [Safety Cases API](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api) 返回的内容查找您遇到的症状。消息读取是指[读取被标记的消息](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message)的请求。对于此处未列出的错误，请参阅[处理 Compliance API 错误](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors)。

## 每个请求都返回 400 错误

请检查以下两项：

* Compliance API 已开启。要开启它，请参阅[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api)。
* 每个请求都发送了 [`anthropic-version`](https://platform.claude.com/docs/zh-CN/api/versioning) 标头。

## 您无法列出 Safety Case

如果请求返回 401、403 或 404 错误，请对照[获取访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access)中的每个步骤检查您的设置。

## 请求返回 429 或 503 错误

请稍后重试该请求。<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">请将消息读取保持在其[速率限制](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-limits)范围内。</Where>

## 消息读取返回 400 错误

在以下列表中找到 `error.details.error_code`，修复原因后重试：

* **`cmek_key_disabled`：** 您的客户管理密钥拒绝了读取。请参阅 [`cmek_key_disabled`](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-troubleshooting#cmek-key-disabled)。
* **`storage_bucket_unreadable`：** 您的存储桶拒绝了读取。请参阅[如果您的存储桶停止工作](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage-manage#if-your-bucket-stops-working)。
* **`customer_storage_refusal_unattributed`：** 您的客户管理密钥或存储桶拒绝了读取。Anthropic 无法判断是哪一个，因此请同时检查两者。

如果错误持续存在，请[联系您的 Anthropic 客户团队](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases#get-help)。

## 消息读取返回 401 错误

您的凭据无效、已过期或已被撤销，因此请获取新的凭据。

<Where cloud="claude" label="Claude Platform">

该凭据是[被标记消息的访问令牌](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message)。如果 `ANTHROPIC_AUTH_TOKEN` 保存的是旧令牌，请取消设置它。

</Where>

## 消息读取返回 403 错误

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

请对照[获取访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access)中的每个步骤检查您的设置。

</Where>

<Where cloud="claude" label="Claude Platform">

请发送[被标记消息的访问令牌](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message)。它需要 `flagged_messages:read` 范围，并且其用户或服务账户需要管理员角色。如果 `ANTHROPIC_API_KEY` 和 `ANTHROPIC_AUTH_TOKEN` 保存的是其他凭据，请取消设置它们。

如果您的组织设置了 [IP 允许列表](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist)，请从列表中的地址发送请求。

</Where>

## 每次消息读取都返回 404 错误

<Where cloud="claude" label="Claude Platform">

请发送[被标记消息的访问令牌](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message)。开发者 API 密钥会返回此错误。如果 `ANTHROPIC_API_KEY` 和 `ANTHROPIC_AUTH_TOKEN` 保存的是其他凭据，请取消设置它们。

</Where>

请对照[消息读取的限制](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-limits)检查您的请求，并稍后重试。如果错误持续存在，请就以下可能的原因[联系您的 Anthropic 客户团队](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases#get-help)：

* Anthropic 尚未为您的组织开启消息读取。
* 您的组织不再拥有 Anthropic 批准的[关闭 Anthropic Human Review](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review)的权限。

## 部分消息读取返回 404 错误

请对照[消息读取的限制](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-limits)检查该请求。然后稍后重试，因为该错误可能是暂时的。如果您仍然无法读取该消息，请[通过其他方式调查](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting#unreadable-message)。

导致持续性错误的可能原因包括：

<Where cloud="claude" label="Claude Platform">

* 该消息已过期或不再被标记。
* 您的所有 Safety Case 均未列出该消息。
* 您使用[用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles)发送了该消息，而您的凭据无法读取此类消息。
* `anthropic-user-profile-id` 标头与该消息不匹配。

</Where>

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

* 该消息已过期或不再被标记。
* 您的所有 Safety Case 均未列出该消息。
* 您使用[用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles)发送了该消息。
* 您在工作区开始使用其[安全数据存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/faq#glossary)之前发送了该消息。
* 您在消息读取功能在您的平台上可用之前发送了该消息。
* 该消息没有存储副本。读取此类消息可能返回此错误，也可能返回[无内容](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting#read-no-content)。

</Where>

## 消息读取持续返回 503 错误

如果工作区有客户管理密钥，请检查该密钥（请参阅 [CMEK 故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-troubleshooting)）。如果您仍然无法读取该消息，请[通过其他方式调查](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting#unreadable-message)。

<Where cloud="aws" label="Claude Platform on AWS">

在工作区开始使用其[安全数据存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/faq#glossary)之前发送的消息可能会持续返回此错误。

</Where>

## 消息读取返回无内容

请使用您自己的日志调查该消息（请参阅[记录消息 ID](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases#log-message-ids)）。

当 Anthropic 无法返回消息的文本时，`details.content` 为 `null`，`details.model` 也可能为 `null`。`details.content_unavailable_reason.type` 会说明原因：

* **`not_captured`：** 未存储副本。
* **`stored_copy_unavailable`：** Anthropic 无法返回存储的副本。

## 您仍然无法读取消息

如果工作区有 [Case 存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/faq#glossary)，请在该存储桶中查找该消息的[对话记录](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-case-files#transcript)。[Safety Case 文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-case-files#safety-case-file)在 `transcripts[].object_key` 中给出了对话记录的位置。

如果没有对话记录，请使用您自己的日志。无论哪种情况，都请在其 7 天期限内[响应该 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases#respond-to-a-case)。
