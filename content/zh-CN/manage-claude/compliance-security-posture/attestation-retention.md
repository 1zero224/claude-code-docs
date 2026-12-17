---
title: 声明的保留与加密
url: https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/attestation-retention
description: 了解有人在 Security posture 页面上进行声明时 Anthropic 会存储哪些内容、存储多长时间，以及您的数据处理设置如何适用。
---

本页列出了 [Security posture 声明](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/overview#attestations)的存储规则。声明记录了您的组织在某个安全控制项上所处的状况。

## Anthropic 存储的内容

Anthropic 将某个控制项的最新声明分为两部分存储：其字段和其备注。

**字段**包括：

* 控制项
* 声明的值：“已完成”、“已接受风险”或“未通过”
* 做出声明的时间，以及结束日期（如有）
* 进行声明的人员的账户
* 在某些情况下，还包括[自动控制项或仅供参考控制项](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/overview#controls)当前值的副本，该副本在该人员进行声明时获取

claude.ai 中的 Security posture 页面可以在有人进行声明时提出一个问题。**备注**是与声明一起保存的书面回答。

## Anthropic 存储声明的时长

Anthropic 会一直存储字段和备注，直到有人撤销该声明，或 Anthropic 在删除您的组织时将其一并删除。其他事件的影响如下：

| 事件 | 字段 | 备注 |
| ----- | ----- | ----- |
| 有人再次进行声明，除非[保存被拒绝](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/refused-saves) | 被替换 | 保留、被替换或被删除 |
| 声明[到达其结束日期或自动终止](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/overview#what-ends-an-attestation) | 保留 | 保留 |
| 您组织的自定义对话保留期已过 | 保留 | 保留 |
| 进行声明的人员的账户被删除 | 保留，但不含该人员的账户 | 保留 |
| Security posture [已关闭或对您的组织不可用](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/overview#availability) | 保留 | 保留 |

在 Security posture 关闭或不可用期间，任何人都无法在 Security posture 页面上查看或撤销声明或备注。

如果在有人撤销或替换声明时发生错误，其备注可能仍会保持存储状态。

[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)可能会保存一条单独的记录，记录谁进行了声明，该记录[从不包含备注](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/events-reference#what-the-feed-does-not-record)。撤销或替换声明不会删除该记录，删除账户或您的组织也不会删除该记录。关于活动源保留此记录的时长，请参阅[谁可以看到声明者](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/overview#who-can-see-who-attested)。

## 数据处理设置如何适用

在以下每种数据处理设置下，Anthropic 都会存储声明。这些设置都不会缩短 Anthropic 存储字段或已保存备注的时长。

| 设置 | 字段 | 备注 |
| ----- | ----- | ----- |
| [客户管理的加密密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek)（CMEK） | 已存储，未使用您的密钥加密 | 已存储，使用您的密钥加密 |
| 适用于 Claude Code 的[零数据保留](https://code.claude.com/docs/en/zero-data-retention)（ZDR） | 已存储 | 已存储 |
| [HIPAA 就绪的 Enterprise 计划](https://support.claude.com/en/articles/13296973-hipaa-ready-enterprise-plans) | 已存储 | 通常[无法保存](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/attestation-retention#if-your-organization-cannot-save-comments)。任何已保存的备注都会被存储。 |

使用 CMEK 时，您的密钥可能不会在您设置后立即生效。在[您的密钥生效](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-how-it-works#when-your-key-takes-effect)之前保存的备注仍使用 Anthropic 的密钥。

## 如果您的组织无法保存备注

如果您的组织无法保存备注，则在有人进行声明时，Security posture 页面不会显示备注框，也不会要求提供回答。某些数据处理设置（例如 HIPAA 就绪的 Enterprise 计划的设置）可能会产生这种效果。如果您有此类设置，即使您同时使用 CMEK 或适用于 Claude Code 的 ZDR，该设置也仍然适用。

在这些设置生效之前保存的备注仍会被存储，但页面会将其隐藏。为保护隐藏的备注，当有人再次对该控制项进行声明时，页面[通常会拒绝保存](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/refused-saves#if-your-organization-cannot-see-the-comment)。

<Warning>
  在这些设置生效之前进行的声明可能带有隐藏的备注。撤销该声明会删除该备注；如果保存未被拒绝，再次进行声明也可能删除该备注。如果您可能需要该备注，请先联系您的 Anthropic 客户团队。
</Warning>
