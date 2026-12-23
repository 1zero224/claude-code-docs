---
title: Microsoft Foundry 中 Claude 的数据处理
url: https://platform.claude.com/docs/zh-CN/manage-claude/microsoft-foundry-data-handling
description: 通过 Microsoft Foundry 调用 Claude 时的数据使用条款、账户标识符、保留设置、旧版零数据保留以及 HIPAA 就绪。
---

本页介绍通过 [Microsoft Foundry](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry) 对 Claude 的调用，涵盖两种托管选项：托管在 Azure 上和托管在 Anthropic 上。有关每种选项下推理的运行位置，以及托管在 Azure 上时的数据存储位置，请参阅 [Microsoft Foundry 中 Claude 的托管选项](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#hosting-options)。

有关 Anthropic 提供的数据处理安排（例如 “legacy zero data retention”（旧版零数据保留），即 Legacy ZDR）以及每种安排所涵盖的功能，请参阅 [API 与数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention)。

## 数据使用条款

Anthropic 的[数据使用条款](https://www.anthropic.com/legal)适用于这些调用，Microsoft 的条款也适用于您对 Foundry 的使用。

有关 Anthropic 的数据使用条款，请参阅[商业服务条款](https://www.anthropic.com/legal/commercial-terms)和[数据处理附录](https://www.anthropic.com/legal/data-processing-addendum)。如果您与 Anthropic 协商签订了涵盖 Foundry 的协议，请改为参阅该协议。

## 账户标识符

在每个 Microsoft Foundry 调用中，Anthropic 会从 Microsoft 接收您 Azure 账户的标识符。其中包括该调用所发往的租户、订阅和 Foundry 资源。

## 保留设置

Anthropic 会针对每个 Azure 订阅配置 Anthropic 从这些调用中保留的内容。如需咨询某个订阅的保留设置，请联系您的 Anthropic 客户团队或您的 Microsoft 销售人员。

如果您还拥有 Claude Console 组织，其数据保留设置（包括任何类型的 ZDR）均不适用于这些调用。

有关 Anthropic 在任何安排下都可能保留的内容，请参阅[无论何种安排都适用的保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#retention-regardless-of-arrangement)。

## 旧版零数据保留

在 Foundry 上，[Legacy ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope) 在两种托管选项下均可供符合条件的客户按需申请使用，但须经 Anthropic 批准。如需申请，请联系您的 Anthropic 客户团队或您的 Microsoft 销售人员。以下是 Legacy ZDR 对这些调用的适用方式：

* **启用位置：**&#x5728; Foundry 上，除非 Anthropic 已为您的 Azure 订阅启用 Legacy ZDR，否则 Legacy ZDR 处于关闭状态。Claude Console 组织或其他 Azure 订阅上的 ZDR 不会延续过来。
* **涵盖范围：**&#x4C;egacy ZDR 涵盖[功能资格表](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#feature-eligibility)中标记为符合资格的功能。要查看其中哪些功能由 Microsoft Foundry 提供，请参阅 [Microsoft Foundry 中 Claude 的功能支持](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#feature-support)。有关排除项，请参阅 [Legacy ZDR 不涵盖的范围](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#what-zdr-does-not-cover)。
* **[自托管 Claude Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted)：**&#x5982;果为包含您的 Foundry 资源的订阅启用了 Legacy ZDR，则 Legacy ZDR 会以与其他 Foundry 调用相同的方式涵盖您服务器的模型调用。
* **[受管控模型（Covered Models）](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)：**&#x8FD9;些模型需要 30 天数据保留，除非您符合在零数据保留下使用它们的条件。即使您的订阅已启用 Legacy ZDR，也请向您的 Anthropic 客户团队确认您是否符合条件。要在 Foundry 上以 30 天保留使用这些模型，请按照[受管控模型的数据保留做法](https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models)支持文章操作，而不是 [Claude Console 步骤](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#enable-30-day-retention-for-a-workspace)。

## HIPAA 就绪

如果您的组织处理 “protected health information”（受保护的健康信息），即 PHI，则应使用 [HIPAA 就绪](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#hipaa-readiness)这一安排。您无需另外使用 Legacy ZDR。

如果您具备以下条件，Microsoft Foundry 中的 Claude 是符合 HIPAA 就绪条件的服务：

* 与 Anthropic 签订的 “Business Associate Agreement”（业务伙伴协议），即 BAA
* 在 Azure 订阅上启用的 HIPAA 配置
* 对于托管在 Azure 上的部署，与 Microsoft 签订的 BAA

请通过您的 Anthropic 客户团队申请 HIPAA 配置。有关要求和涵盖的功能，请参阅 [HIPAA 实施指南](https://trust.anthropic.com/resources)。

HIPAA 就绪不涵盖通过 Microsoft Foundry 使用的 Claude Code，因此请勿在这些会话中使用 PHI。在发送 PHI 之前，请查看 [HIPAA 就绪不涵盖的范围](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#what-hipaa-readiness-does-not-cover)以了解其他排除项。
