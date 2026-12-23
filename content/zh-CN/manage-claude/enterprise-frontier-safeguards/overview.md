---
title: Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview
description: 面向使用 Claude 最强大模型的符合条件组织的零数据保留（ZDR），并将密封的安全数据保存在您自己的云账户中。
---

<Warning>
  Enterprise Frontier Safeguards 处于测试阶段。它依据您与 Anthropic 之间的协议提供，例如“仅限内部使用”条款、[商业服务条款](https://www.anthropic.com/legal/commercial-terms)和[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)。
</Warning>

Enterprise Frontier Safeguards（EFS）是面向使用 [Claude 最强大模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)（例如 Claude Fable 5.2）的符合条件组织的[零数据保留（Zero Data Retention，ZDR）](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention)。Anthropic 不会保留您的提示和响应。[密封的安全数据](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/faq#glossary)会存入您自己拥有的存储中。EFS 要求使用您自己的存储桶。使用 [Anthropic 管理的存储](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/faq#glossary)的工作区不属于 EFS，因为 Anthropic 会存储该工作区提示和响应的加密副本。

如果您希望使用 Claude 最强大模型，但需要将密封的安全数据保存在您自己的云账户中，请使用 EFS。使用 EFS 时，由您组织中的人员（而非 Anthropic 的审查人员）审查 [Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases)。EFS 同时包括：

* [客户自有存储](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-owned-storage)：接收您的密封的安全数据（提示、响应和模型推理，以 Anthropic 的格式加密）的存储桶。即使在您自己的存储桶中，您的团队也无法读取密封的安全数据。
* [由您的团队审查 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases)：Anthropic Human Review 始终处于关闭状态，因此由您自己的团队审查自动化安全监控发现的已标记案例。

<Frame>
  ![EFS、Anthropic managed 与 Legacy ZDR 的比较。在 Anthropic managed 上，Enterprise Data Controls 涵盖审查和密钥。](https://platform.claude.com/docs/zh-CN/images/efs-how-it-works-enterprise-data-controls.svg)

  * 三张卡片
    * Enterprise Frontier Safeguards
      * ZDR
    * Anthropic managed
      * 默认
    * Legacy ZDR
  * 卡片之间的区别
    * 模型
      * Claude 最强大模型
      * Claude 最强大模型
      * 模型和功能访问受限
    * 检查方式
      * 由 Anthropic 运行的自动化安全监控
      * 由 Anthropic 运行的自动化安全监控
      * 无自动化安全监控
    * 密封的安全数据 存储位置
      * 您的存储桶 位于您的云账户中
      * Anthropic 管理的存储
      * 不予保留
    * 谁来审查 Safety Case
      * 您的团队
      * Enterprise Data Controls
      * Anthropic 的一个小型专业团队 或您的团队
    * 加密密钥
      * 您的密钥 （推荐） 或 Anthropic 管理的密钥
      * Anthropic 管理的密钥 或您的密钥
</Frame>

Claude Opus 5.6 要求 30 天数据保留，除非您的组织符合在 ZDR 下使用它的条件。如果您符合 EFS 的条件，则可以对此模型使用 EFS。如果您有 [Legacy ZDR 安排](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope)，则可能不需要这样做。请查看您是否可以[在 Legacy ZDR 下使用 Claude Opus 5.6](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#legacy-zdr-eligibility)。

Amazon Bedrock 上的情况有所不同。在该平台上，EFS 可能不会将此模型的数据写入您的存储桶，符合条件的客户无需存储桶即可[在此模型上获得 ZDR 资格](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#data-retention)。

Claude Models on Google Cloud (Google managed) 上的情况也有所不同。在该平台上，EFS 可能不会将 Claude Opus 5.6 的数据写入您的存储桶，[符合条件的客户](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#legacy-zdr-eligibility)无需存储桶即可在此模型上获得 ZDR 资格。即使您有存储桶，也请在依赖此模型的 ZDR 之前，先请您的 Anthropic 客户团队予以确认。

Anthropic 不对 EFS 收费，EFS 也不会改变模型行为、API 定价或速率限制。您的云服务提供商会照常就您的存储向您收费，包括读取、写入和数据出站传输。

EFS 涵盖在为 EFS 配置的工作区中对 Messages API 的请求，无论使用哪个模型。它不涵盖 Claude Platform 功能为其自身用途而存储的数据，即使是在 Messages API 请求中。示例包括代码执行容器、Files API 上传的文件、Batch API 结果以及 Claude Managed Agents 会话。请参阅常见问题中的[数据与保留](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/faq#data-and-retention)。

<Warning>
  EFS 不是[符合 HIPAA 条件的服务](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#hipaa-readiness)，不在您的"Business Associate Agreement"（业务伙伴协议），即 BAA 的涵盖范围内。请勿将"protected health information"（受保护的健康信息），即 PHI，发送到使用 EFS 的工作区。
</Warning>

## 获取访问权限

在 Claude Platform 上，接受条款后，只有[不处理"protected health information"（受保护的健康信息），即 PHI](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#phi) 的组织才能访问 EFS。与 Anthropic 签订的"Business Associate Agreement"（业务伙伴协议），即 BAA，并不会改变这一点。如果签订了 BAA，EFS 目前在 Claude Models on Google Cloud (Google managed) 或 Amazon Bedrock 上不可用。

如果您的公司同时与 Anthropic 签订了"Business Associate Agreement"（业务伙伴协议），即 BAA，并且拥有"Legacy Zero Data Retention"（旧版零数据保留），即 ZDR，请[在新组织中使用 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#baa)。请不要确认您当前的组织不含 PHI，无论是在 Verification Portal 中，还是通过您的客户团队。

要为您组织自身的使用获取 EFS，请按照以下步骤操作：

1. 如果 Claude Console 中的[计划](https://platform.claude.com/settings/programs)页面未显示 **Enterprise Frontier Safeguards**，请[申请 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply)。
2. Anthropic 确认您的组织符合条件后，由组织管理员在 Claude Console 的[计划](https://platform.claude.com/settings/programs)页面接受条款。
3. 要设置 EFS，请按照[适用于您平台的 EFS 设置指南](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console)进行操作。

在 [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform) 上，您需要通过您的 Anthropic 客户团队获取访问权限。

在 Amazon Bedrock 上，您通过 AWS 获取访问权限。请参阅 [Amazon Bedrock 上的 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock)。

要向您自己的客户提供 EFS，请从[向您的客户提供 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms) 开始。

## 在 Claude Platform 上，EFS 适用于整个工作区

EFS 对某个工作区生效后，即适用于该工作区中对所有模型的每一个请求，包括不要求数据保留的模型。

如果只想让一部分流量使用 EFS，请使用不同的工作区。您发送的[开发者 API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#api-keys-and-resource-scoping)或工作区 ID 决定了请求使用哪个工作区。新工作区不会改变您现有的各个工作区及其开发者 API 密钥。

## Enterprise Data Controls

在 Claude Platform 上，接受 [EFS 和 Enterprise Data Controls 条款](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#get-access)后，您将同时获得两者。借助 Enterprise Data Controls，您可以在 Anthropic 管理的存储上[使用客户管理密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-managed-keys)或[关闭 Anthropic Human Review](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review)。其中任意一项都可能会开启[访问透明度](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#check-access-transparency)。

## 另请参阅

<CardGroup cols={2}>
  <Card title="设置客户自有存储" icon="database" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage">
    将您的密封的安全数据保存在您自己云账户中的存储中。
  </Card>

  <Card title="审查 Safety Case" icon="file" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases">
    接收、调查并响应 Anthropic 发送的 Safety Case。
  </Card>

  <Card title="使用客户管理密钥" icon="lock" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-managed-keys">
    使用您保存在自己的密钥管理服务中的密钥加密您的数据，适用于 EFS 或 Anthropic 管理的存储。
  </Card>

  <Card title="使用 Cyber Verification Program" icon="shield" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/cyber-verification-program">
    了解该计划在哪些平台上可与 EFS 配合使用，以及它需要什么。
  </Card>
</CardGroup>

## 后续步骤

<CardGroup cols={2}>
  <Card title="设置指南" icon="settings" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console">
    获取访问权限，并在您使用的平台上设置 EFS。
  </Card>

  <Card title="Enterprise Frontier Safeguards 常见问题" icon="book" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/faq">
    关于 EFS 的常见问题解答。
  </Card>
</CardGroup>
