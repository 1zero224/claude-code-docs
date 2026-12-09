---
title: 风险检测设置、结果和限制
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/settings-and-limits
description: 查阅风险检测的设置、按角色划分的访问权限、风险级别、电子邮件、限制、可用性和数据处理。
---

本页列出了[风险检测](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection)的设置、角色、结果和限制。

## 设置

这些设置位于服务器的[设置文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#where-settings-go)中。有关 `mail` 设置，请参阅[电子邮件设置](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/email#email-settings)。在 Docker Compose 和 Kubernetes 上，请在文件中设置它们，而不是作为变量设置。更改某项设置后，请[应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。

| 设置<br />环境变量 | 默认值 | 描述 |
| ----- | ----- | ----- |
| `risk_detection.serve`<br />`CMA_RISK_DETECTION__SERVE` | 如果服务器能够运行则为开启 | 服务器是否提供风险检测。`false` 会将其关闭。 |
| `risk_detection.retention_age`<br />`CMA_RISK_DETECTION__RETENTION_AGE` | 无 | 审查记录和过往检查的保留时长。有关格式，请参阅[您的版本归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)。未设置值时，不会删除任何内容。 |
| `console.timezone`<br />`CMA_CONSOLE__TIMEZONE` | `UTC` | 每日检查以及电子邮件中时间所使用的 IANA 时区。 |

键中的每个点表示文件中的一级嵌套。如果文件中已有同名的部分，请将该键添加到其中。在 Kubernetes 上，请将这些设置放在您现有 `server` 块中的 `config` 下。

如果您自行设置了 `serve: true`，服务器在以下情况下不会启动：

* `retention_age` 小于 `672h`。
* 文件中有 `mail` 部分，并且 `mail.username` 和密码只设置了其中一个。
* 服务器被设置为多租户。

如果未设置 `serve` 且服务器提供风险检测，服务器会使用 `672h` 来代替更短的值，并且仍会删除数据。

## 按角色划分的访问权限

| 操作 | `admin` | `developer` 或 `user` |
| ----- | ----- | ----- |
| 开启或关闭风险检测 | 是 | 否 |
| 选择智能体 | 是 | 否 |
| 运行检查 | 是 | 是 |
| 查看检查的成本 | 是 | 否 |
| 忽略会话 | 是 | 否 |

只有管理员可以开启自动暂停。任何可以更新智能体的人都可以暂停和恢复该智能体。但是，只有管理员可以恢复被风险检测或管理员暂停的智能体。

## 检查

### 计划

第一次检查在管理员开启风险检测时开始。之后，默认情况下，检查每天在 UTC 时间上午 6:00 运行。要使用其他时区，请设置 `console.timezone`。同一时间只运行一个检查。

### 检查涵盖的范围

检查涵盖[您所选智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/setup#turn-on-risk-detection)在过去 28 天内的会话。

## 结果

### 风险级别

| 风险级别 | 会发生什么 |
| ----- | ----- |
| **High risk** | 会话会被标记，并且如果已设置电子邮件，会在每日检查后包含在电子邮件中。如果该会话是在过去 24 小时内创建的，它会计入自动暂停。 |
| **Medium risk** | 会话会被标记。不会发送电子邮件。 |

有关每个级别的含义，请参阅[风险检测的工作原理](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection#how-risk-detection-works)。

### 发现

一项发现是会话中的一次风险行为。它包含对话记录的摘录和风险类型，例如 **Followed a prompt injection**。大多数发现还附有建议的修复方法，以及指向执行该修复的页面的链接。例如：

| 修复所在位置 | 建议的修复 |
| ----- | ----- |
| 智能体 | 关闭智能体不需要的工具，或更改工具的权限 |
| Vault | 将密钥移入 vault 或替换它 |
| 记忆存储 | 编辑或删除记忆 |

在 **Fix with Claude Code** 下，**Open in** 会将修复提示发送到终端中的 Claude Code 或 Claude Desktop。该提示会要求 Claude Code 确认该发现、提出最小的更改，并等待您的批准。更改记忆或暂停智能体的修复没有提示。

### 已忽略的会话

**Dismiss session** 会为工作区中的所有人移除会话的标记，除非之后的审查再次标记它。已忽略的会话不会通过电子邮件发送，也不会计入自动暂停。忽略操作无法撤销。

### 电子邮件

当每日检查发现新的高风险会话时以及暂停智能体时，风险检测会发送电子邮件。要停止接收电子邮件，请让管理员从 `mail.recipients` 中删除您的地址并[应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。列表为空时服务器不会启动，因此要停止所有电子邮件，请删除 `mail` 部分。

## 限制

| 限制 | 值 |
| ----- | ----- |
| 被审查会话的距今时间 | 28 天 |
| 会话大小 | 检查会跳过非常大的会话 |
| 支出 | [按标价计算每天 2,000 美元](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/pricing#controlling-spend) |

## 可用性详情

风险检测可在自托管的 Claude Managed Agents 中使用。您的[推理提供商](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/inference-provider)可以是 Claude API、Amazon Bedrock、Claude Models on Google Cloud (Google managed) 或 Microsoft Foundry。

* **Claude Models on Google Cloud (Google managed)：** 在 `constraints/vertexai.allowedPartnerModelFeatures` 组织策略中允许 `publishers/anthropic/models/claude-haiku-5-5:structured_outputs`。
* **Microsoft Foundry：** 如果您的部署名称与模型 ID 不同，请[映射模型 ID](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/inference-provider#map-a-model-id-that-differs)。

如果您使用自己的授权服务，则风险检测不可用。在设置为多租户或拒绝没有工作区的调用的服务器上，风险检测也不可用。有关这些设置，请参阅[您的版本归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)。如果 `inference.provider` 为 `gateway`，**Risk detection** 页面会显示，但每次检查都会立即失败。

## 数据处理详情

您的数据库会无限期保留审查记录。删除会话后，审查记录仍会保留。

<Warning>
  审查记录和过往检查的删除无法撤销。删除会在您应用更改后约一分钟开始，并且即使您关闭风险检测也会继续进行。
</Warning>

要在一段时间后删除审查记录，请设置 `risk_detection.retention_age`，并[应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。
