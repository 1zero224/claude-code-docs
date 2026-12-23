---
title: Amazon Bedrock 上的 Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock
description: 查找 AWS 提供的 Amazon Bedrock 上 Enterprise Frontier Safeguards 设置指南。
---

要在 Amazon Bedrock 上使用 [Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview)（EFS），您需要通过 AWS 获取访问权限并进行设置，而不是在 Claude Console 中进行。Bedrock 上的 EFS 目前处于测试阶段。

要向您自己的客户提供 EFS，请遵循[在 Amazon Bedrock 上提供 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock)，而不是本页面。

请勿将 EFS 用于包含"protected health information"（受保护的健康信息），即 PHI 的流量，即使您已与您的云提供商签订了"Business Associate Agreement"（业务伙伴协议），即 BAA。如果您的公司已与 Anthropic 签订了 BAA，则您的组织目前无法在此平台上使用 EFS。

<Warning>
  只有在您连接自己的 Amazon S3 存储桶之后，EFS 才会生效，即使 Bedrock 已将 EFS 显示为 `enabled`。在此之前，Bedrock 会将您的提示和响应的副本存储在由 AWS 管理的存储中，而这种设置并不属于 EFS。
</Warning>

在为 Claude Opus 5.6 设置 EFS 之前，请查看[该模型在 Bedrock 上的数据保留机制](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#data-retention)。如果 AWS 确认该模型已启用零数据保留，则您无需为其配置存储桶。请勿假定这同样适用于其他模型。在不配置存储桶的情况下使用其他模型之前，请先向 AWS 咨询。

要设置 EFS，请遵循 [AWS 的设置指南](https://docs.aws.amazon.com/bedrock/latest/userguide/anthropic-efs-enterprise-data-controls.html)。存储、密钥和 Safety Cases 也请参考该指南，因为本指南中的其他页面描述的是 Claude Console。

要使用 Cyber Verification Program，请查看[该计划在此平台上的要求](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#amazon-bedrock)。

在测试期间，Bedrock 上的某些控制措施和数据保留可能与本指南所述有所不同。请向 AWS 咨询详细信息。
