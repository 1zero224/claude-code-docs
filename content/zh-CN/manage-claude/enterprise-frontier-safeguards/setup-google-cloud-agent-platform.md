---
title: Google Cloud's Agent Platform 上的 Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform
description: 在 Google Cloud's Agent Platform 上获取 Enterprise Frontier Safeguards 的访问权限，并了解用于设置项目密钥和存储桶的 API。
---

借助 [Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview)（EFS），您的 Google Cloud 项目中的 Cloud Storage 存储桶会保存 EFS 所涵盖的提示和响应的加密副本。EFS 目前处于 beta 阶段。有关支持的模型和注册步骤，请参阅 [Google 的 EFS 文档](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/enterprise-frontier-safeguards)。

要向您自己的客户提供 EFS，请改为按照[面向平台的 Google Cloud 设置步骤](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud)操作。

Access Transparency 不涵盖您对 Claude Models on Google Cloud (Google managed) 的请求。

请勿将 EFS 用于包含"protected health information"（受保护的健康信息），即 PHI 的流量，即使您已与您的云提供商签订了"Business Associate Agreement"（业务伙伴协议），即 BAA。如果您的公司已与 Anthropic 签订了 BAA，则您的组织目前无法在此平台上使用 EFS。

要设置 EFS，请联系您的 Anthropic 客户团队以获取访问权限和设置指南。如果您没有客户团队，请联系 [Anthropic 销售团队](https://claude.com/contact-sales)。如果您项目中的任何 Claude 模型开启了数据保留或数据共享，请先告知他们。EFS 仅涵盖设置指南中列出的端点和模型，并且不涵盖批量预测。

另外，也请向您的客户团队咨询存储、密钥、对话记录和 Safety Cases 相关事宜，因为其他 EFS 页面描述的是 Claude Console。

要使用 Cyber Verification Program，请查看[该计划在此平台上的要求](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#agent-platform)。

## 设置项目的密钥和存储桶

使用目前处于 beta 阶段的[数据控制 API](https://platform.claude.com/docs/zh-CN/api/beta/organization/providers/google/projects/data_controls)，为您的项目设置 Cloud Storage 存储桶和可选的 Cloud KMS 密钥。您需要在 Claude API 上调用它，而不是在 Agent Platform 上调用。您需要：

* 一个不通过云提供商管理的 Claude Console 组织
* 证明您拥有每个发送请求或持有密钥或存储桶的项目
* Anthropic 对设置密钥和存储桶的批准

您的客户团队提供的设置指南包含完整步骤，包括如何满足这些要求。设置存储桶后，在您按照指南所述让项目选择加入之前，EFS 不会使用该存储桶。

### 保持旧密钥或存储桶可用

<Warning>
  在您替换、移除或关闭某个密钥或存储桶设置后，请在 Google Cloud 中保持该密钥或存储桶可用，并保留您已授予的访问权限。Anthropic 仍需要它来处理已存储的数据。
</Warning>

要了解需要保留多长时间，请[检索项目的数据控制](https://platform.claude.com/docs/zh-CN/api/beta/organization/providers/google/projects/data_controls/retrieve)。只有在 EFS 停止将该密钥或存储桶用于新数据后，它才会移至 `retired_keys` (java, php: `retiredKeys`; csharp, go: `RetiredKeys`) 或 `retired_buckets` (java, php: `retiredBuckets`; csharp, go: `RetiredBuckets`)。请将其保留到其中列出的 `expires_at` (java, php: `expiresAt`; csharp, go: `ExpiresAt`) 时间为止。
