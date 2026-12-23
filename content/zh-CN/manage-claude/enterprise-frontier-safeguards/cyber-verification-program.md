---
title: 将 Cyber Verification Program 与 Enterprise Frontier Safeguards 结合使用
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/cyber-verification-program
description: 了解在哪些平台上可以将 Cyber Verification Program 与 Enterprise Frontier Safeguards 结合使用，以及在您的平台上或使用 Legacy ZDR 时需要满足哪些条件。
---

<Warning>
  Enterprise Frontier Safeguards 处于测试阶段。它依据您与 Anthropic 之间的协议提供，例如“仅限内部使用”条款、[商业服务条款](https://www.anthropic.com/legal/commercial-terms)和[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)。
</Warning>

[Cyber Verification Program](https://support.claude.com/en/articles/14604842) 帮助您的安全团队使用 Claude 完成会被标准网络安全防护措施阻止的工作。[Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview)（EFS）将存储的提示和响应保留在您组织自己的云账户中。您可以在[部分平台](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#platforms)上将该计划与 EFS 结合使用。

## 该计划可与 EFS 结合使用的平台

该计划可在以下平台上与 EFS 结合使用：

* Claude Platform
* Claude Platform on AWS
* Claude Models on Google Cloud (Anthropic managed)
* Claude Models on Google Cloud (Google managed)，前提是您已[让项目选择加入 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#agent-platform)

EFS 不会为您注册该计划，因此请单独申请。该计划有其自己的[数据保留规则](https://support.claude.com/en/articles/14604842#h_1f03346398)。

## 如果您使用 Legacy ZDR

数据保留豁免是 Anthropic 授权您在 [Legacy ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/faq#glossary) 下使用 [Claude Fable 或 Claude Mythos 模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)的许可。如果 Anthropic 在 2026 年 12 月 15 日之前向您的组织提供了此类豁免，您可以在 Legacy ZDR 下将该计划用于内部用途。请向您的 Anthropic 客户团队了解更多信息，包括您的豁免是否涵盖该计划。

目前，对于该计划，您的豁免不涵盖第三方产品从其供应商账户发送的请求。即使是您的员工在使用该产品（例如编码工具），情况也是如此。

如果没有涵盖该计划的豁免，使用 Legacy ZDR 的工作区将无法获得该计划的访问权限，即使您是从 EFS 将其切换过去的也是如此。其请求将获得标准网络安全防护措施，并且该计划附带的 Claude Mythos 模型将不可用。

请改为从已开启该计划并使用 EFS 或 [Anthropic 管理的存储](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/faq#glossary)的工作区发送需要该计划的请求。

如果您没有涵盖该计划的豁免，请联系您的 Anthropic 客户团队讨论您的选择。如果您没有客户团队，请联系 [Anthropic 销售团队](https://claude.com/contact-sales)。

## 如果您使用 Amazon Bedrock

要使用该计划，您的组织需要拥有涵盖该计划的[数据保留豁免](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#legacy-zdr)。[Amazon Bedrock 上的 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock) 本身并不会使该计划可用。

## 如果您使用 Claude Models on Google Cloud (Google managed)

要在 [Google Cloud’s Agent Platform 上的 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform) 中使用该计划，请按照您的 Anthropic 客户团队提供的设置指南完成以下步骤：

1. 设置您的存储桶。
2. 让项目选择加入 EFS。Google 的注册步骤和您的存储桶设置都不会让项目选择加入。

此外，还必须为该项目开启该计划。之后，一旦 EFS 所涵盖请求的提示和响应的加密副本发送到您的存储桶，这些请求即可获得该计划的访问权限。

如果您的组织拥有涵盖该计划的[数据保留豁免](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#legacy-zdr)，则项目无需选择加入。
