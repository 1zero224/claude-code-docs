---
title: 为您的内部组织获取 Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization
description: 如果您向自己的客户提供 Claude，请针对您自己内部对 Claude 的使用获取 Enterprise Frontier Safeguards。
---

如果您的工程师和分析师每天都在使用 Claude，而您的安全负责人希望他们的提示也能受到与您客户的提示相同的保护措施约束，该怎么办？如果您[向客户提供 Enterprise Frontier Safeguards（EFS）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms)，您的内部组织就是供您员工使用 Claude 的单独组织。它可以按照相同的 EFS 条款获取 EFS。

如果您不向客户提供 Claude，请改为参阅[在 Claude Platform 上设置 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console)。如果您客户的流量运行在其他平台上，请从 [EFS 可用性](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#availability)开始。

<Warning>
  Enterprise Frontier Safeguards 处于测试阶段。它依据您与 Anthropic 之间的协议提供，例如“仅限内部使用”条款、[商业服务条款](https://www.anthropic.com/legal/commercial-terms)和[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)。
</Warning>

## 前提条件

您必须是承载客户流量的组织的管理员，以及您关联到该组织的每个组织的管理员。如果您只是内部组织的管理员，请让同时担任两个组织管理员的人来关联它，即使您的客户已经拥有 EFS 也是如此。之后，您可以自行在 Claude Console 中设置 EFS。

## 哪些情况可能会阻止您的内部组织获取 EFS

在 Claude Platform 上，接受条款后，只有[不处理"protected health information"（受保护的健康信息），即 PHI](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#phi) 的组织才能访问 EFS。与 Anthropic 签订的"Business Associate Agreement"（业务伙伴协议），即 BAA，并不会改变这一点。如果签订了 BAA，EFS 目前在 Claude Models on Google Cloud (Google managed) 或 Amazon Bedrock 上不可用。

如果您的公司同时与 Anthropic 签订了"Business Associate Agreement"（业务伙伴协议），即 BAA，并且拥有"Legacy Zero Data Retention"（旧版零数据保留），即 ZDR，请[在新组织中使用 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#baa)。请不要确认您当前的组织不含 PHI，无论是在 Verification Portal 中，还是通过您的客户团队。

请遵循以下规则，以免阻止 EFS 或关联：

* **HIPAA 就绪：** 为您的内部组织保持 [HIPAA 就绪](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#hipaa-readiness)处于关闭状态。一旦开启，您将无法关闭它，并且该组织将无法获取 EFS。
* **门户、条款和 ZDR：** 在您的内部组织完成关联之前，不要使用它打开 [Verification Portal](https://portal.anthropic.com) 或接受条款，也不要为它申请零数据保留（ZDR）。其中任何一项都可能阻止关联。
* **Cyber Verification Program：** 关联还可能使某些 [Cyber Verification Program](https://support.claude.com/en/articles/14604842) 访问级别无法申请。如果您计划申请其中某个级别，请先咨询您的 Anthropic 客户团队。

## 1. 创建或关联您的内部组织

<Warning>
  无论您是创建内部组织还是关联现有组织，这两个组织之间的关联都无法撤消。
</Warning>

关联完成后，只有同时担任所有已关联组织管理员的人才能在门户中进行更改。

承载您客户流量的组织可能已为整个组织开启[旧版零数据保留（Legacy ZDR）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/faq#glossary)。如果是这样，只有当您在创建新的内部组织之前接受 EFS 条款时，Legacy ZDR 才会被复制到该组织。

请阅读[获取 EFS 访问权限会带来哪些变化](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#what-getting-access-changes)和[让 PHI 远离 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#phi)。然后，在门户中选择承载您客户流量的组织，并按照 **Programs** 下 **Enterprise Frontier Safeguards** 卡片上的设置步骤进行操作。

## 2. 等待 Legacy ZDR 复制完成（如有）

如果门户表示会将 ZDR 复制到您创建的组织，请等到该组织中的 Legacy ZDR 开启。在此之前您从该组织发送的请求会被保留。您的其他组织不受影响。

在 Legacy ZDR 开启之前，请不要在该组织中设置 EFS 或[客户管理密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-managed-keys)，也不要[关闭 Anthropic Human Review](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review)。其中任何一项都会中止复制。

要检查 Legacy ZDR 是否已开启，请在 Console 中切换到您的内部组织，然后重新加载其[数据保留](https://platform.claude.com/data-controls/retention)页面。在 **新工作区的政策** 下，Legacy ZDR 开启后，**旧版 ZDR**（Legacy ZDR）会取代 **由 Anthropic 管理**（Anthropic managed）。如果它未开启，请咨询您的 Anthropic 客户团队。

## 3. 在您的内部组织中设置 EFS

在您内部组织的新工作区中[设置 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#plan-your-setup)。如果该组织无法访问 EFS，请在[接受条款](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps)下查找您的情况。

如果您是在门户中创建的内部组织，则它需要拥有自己的额度或合同才能发送请求。如果您还使用[仅限美国的推理](https://platform.claude.com/docs/zh-CN/manage-claude/data-residency#workspace-level-restrictions)，请在发送请求之前检查其每个工作区是否都已进行该设置。

## 验证

请按照 EFS 设置指南中的[检查您的设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#check-your-setup)进行操作。

## 相关主题

<CardGroup cols={2}>
  <Card title="设置您的组织" icon="settings" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up">
    条款、存储桶和工作区，只需设置一次。
  </Card>

  <Card title="故障排除" icon="wrench" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting">
    被拒绝的更改、缺失的控件和错误代码。
  </Card>
</CardGroup>
