---
title: 向您的客户提供 Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms
description: 如果您向自己的客户提供 Claude，请选择如何为他们设置 Enterprise Frontier Safeguards。
featureMetadata:
  status: beta
  supportedModels:
    - claude-fable-5-2
    - claude-fable-5-1
    - claude-fable-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-haiku-4-5-20251001
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: 如需开始，请按照 [Amazon Bedrock 的设置步骤](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock)操作。
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed):
      availability: beta
      note: 如需开始，请按照[此平台的设置步骤](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud)操作。
---

假设某个客户希望在您的产品中使用 [Claude 最强大的模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)，但他们的安全团队询问安全数据存储在哪里、由谁来审查。[Enterprise Frontier Safeguards（EFS）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview)让您符合条件的客户能够使用[受支持的模型](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#feature-availability)，同时将他们的安全数据存放在由您或他们持有的存储桶中。这些页面是对 EFS 指南的补充，介绍您客户的流量有哪些不同之处。

<Warning>
  向您的客户提供 Enterprise Frontier Safeguards 的功能目前处于测试阶段。它依据您与 Anthropic 之间的协议提供，例如[商业服务条款](https://www.anthropic.com/legal/commercial-terms)和[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)。
</Warning>

## 何时为您的客户使用 EFS

在以下情况下，请为您的客户使用 EFS：

* 您向希望使用[需要 30 天数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)的模型的客户提供 Claude
* 您服务的客户希望自行选择由谁持有其安全数据
* 您服务的客户希望由您的团队或他们的团队（而不是 Anthropic 的团队）来审查安全监控发现的内容

如需将 EFS 用于您自己团队的工作，请[为您的内部组织获取 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization)。如果您仅接受了零数据保留（ZDR）条款，而没有接受 EFS 条款，请改为参阅[用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles)。

### 谁可以提供 EFS

您的公司需要获得 Anthropic 的批准才能提供 EFS。如需咨询批准事宜，请联系您的 Anthropic 客户团队；如果您还没有 Anthropic 客户团队，请联系 [Anthropic 销售团队](https://claude.com/contact-sales)。如果您的公司尚未获准自行使用 EFS，请先[申请 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply)。

在 Amazon Bedrock 上，请按照[在 Amazon Bedrock 上提供 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock) 提交申请并设置 EFS。

在 Claude Models on Google Cloud (Google managed) 上，请按照[面向平台的 Google Cloud 设置步骤](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud)进行操作，而不是本指南中的其他设置步骤。

在 Claude Platform 上，接受条款后，只有[不处理"protected health information"（受保护的健康信息），即 PHI](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#phi) 的组织才能访问 EFS。与 Anthropic 签订的"Business Associate Agreement"（业务伙伴协议），即 BAA，并不会改变这一点。如果签订了 BAA，EFS 目前在 Claude Models on Google Cloud (Google managed) 或 Amazon Bedrock 上不可用。

如果您的公司同时与 Anthropic 签订了"Business Associate Agreement"（业务伙伴协议），即 BAA，并且拥有"Legacy Zero Data Retention"（旧版零数据保留），即 ZDR，请[在新组织中使用 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#baa)。请不要确认您当前的组织不含 PHI，无论是在 Verification Portal 中，还是通过您的客户团队。

## 面向您客户的 EFS 的工作原理

借助 EFS，客户的[密封的安全数据](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-owned-storage#what-is-stored)（提示和响应的加密副本）以及相关元数据会发送到由您或该客户持有的存储桶。由持有存储桶的一方审查 [Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases)；当自动化安全监控发现潜在的使用政策违规行为时，Anthropic 可能会创建 Safety Case。

EFS 适用于已开启 EFS 的[工作区中的每个请求](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview#workspace-scope)，可选的[客户管理密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-managed-keys)会加密该工作区的数据。一个工作区可以承载许多客户的请求，因此每个请求都会携带一个用户配置文件的 ID。用户配置文件是一条 API 记录，让 Anthropic 能够将某个客户或应用程序的请求与您的请求以及您其他客户的请求区分开来。

<Frame>
  ![请求发送到已开启 EFS 的工作区，安全数据发送到存储桶，由存储桶持有方的团队审查 Safety Case](https://platform.claude.com/docs/zh-CN/images/efs-for-your-customers.svg)

  两行从左到右展示相同的流程。当您持有密钥和存储桶时，每个都携带用户配置文件 ID 的请求会发送到已开启 Enterprise Frontier Safeguards（EFS）的工作区，如果您有密钥，该工作区会使用您的密钥。密封的安全数据和 Safety Case 会发送到您的存储桶，并由您的团队审查 Safety Case。当客户持有密钥和存储桶时，携带该客户用户配置文件 ID 的请求会发送到其已关联且已开启 EFS 的工作区，如果客户有密钥，该工作区会使用客户的密钥。密封的安全数据和 Safety Case 会发送到客户的存储桶，并由客户的团队审查 Safety Case。
</Frame>

<CardGroup cols={1}>
  <Card title="设置您的组织" icon="rocket" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up">
    接受条款、连接您的存储桶并创建您的工作区。此操作只需执行一次。
  </Card>
</CardGroup>

## 选择您的路径

每条路径都从这一次性设置开始，其余部分由两个问题决定。

### 终端用户能否发送开放式提示并获得开放式输出？

答案会影响哪些客户必须符合 EFS 的条件。如需回答，请使用 [Promptable 与 non-promptable 服务](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings#classify-an-offering)中的测试。回答"是"表示您的服务为 promptable。

并非每家获得批准的公司都可以为 promptable 服务提供 EFS。如果您的服务为 promptable，且您不确定您的公司是否可以提供，请在开始设置之前咨询 Anthropic。[谁可以提供 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#become-a-platform-provider) 说明了应联系谁。

### 由谁持有密钥和存储桶？

除非某个客户需要[他们自己的存储桶和密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket)，否则 Anthropic 建议由您持有。这一选择还决定了[密钥或存储桶故障会影响谁](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket#how-it-works)，以及客户是否可能[看到您提示的部分内容](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket#what-your-customer-can-see)。

当您持有存储桶时，由您的团队按照 EFS 条款的说明审查 Safety Case。如果您的团队未响应某个客户的 Safety Case，Anthropic 可能会暂停该客户或您的访问权限。

### 哪些客户可以获得 EFS

在客户必须符合条件的情况下，您需要在自己的系统上[检查每个客户的资格](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-eligibility)，并将其用户配置文件标记为符合条件。然后由 Anthropic 批准或拒绝。[客户资格规则](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules)涵盖了特殊情况。

如果 Anthropic 告知您，您的客户需直接提交申请，则您无需检查或标记这些客户。每个客户都持有自己的存储桶和密钥。有关步骤，请参阅[为向 Anthropic 申请的客户完成接入](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#customers-who-apply)。

不符合条件的客户无法通过您获得 EFS。他们的请求会经过一个关闭 EFS 的[单独工作区](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs)。如果您的客户向其自己的客户提供 Claude，您客户的客户无法通过您获得 EFS。

### 您的路径

| 您的回答 | 您的路径 |
| ----- | ----- |
| 是，且由您持有密钥和存储桶 | 每个客户都必须符合条件。<br />[为客户完成接入](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard)。 |
| 否，且由您持有密钥和存储桶 | 在 Claude Platform 上，无需资格检查。<br />[为您的整个应用程序使用一个用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-whole-application)。<br />在云平台上（包括 Claude Platform on AWS），请先咨询您的客户团队。 |
| 任一答案，且由客户持有密钥和存储桶 | 该客户必须符合条件。<br />[为该客户完成接入](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard)直至获得 Anthropic 的批准，然后[设置客户自己的存储桶和密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up)。 |

## 关于为您的客户提供 EFS 的更多信息

<CardGroup cols={2}>
  <Card title="设置您的组织" icon="settings" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up">
    条款、存储桶和工作区，只需设置一次。
  </Card>

  <Card title="故障排除" icon="wrench" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting">
    被拒绝的更改、缺失的控件和错误代码。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="工作区和平台规则" icon="sitemap" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules">
    凭据、访问透明度和其他平台。
  </Card>

  <Card title="状态字段和事件" icon="book" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events">
    状态值、功能和状态变化事件。
  </Card>
</CardGroup>

## 相关主题

<CardGroup cols={2}>
  <Card title="为客户完成接入" icon="check" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard">
    让客户的用户配置文件获得批准。
  </Card>

  <Card title="客户资格规则" icon="list" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules">
    已获批准的标准、标记和不使用 EFS 的客户。
  </Card>

  <Card title="为您的整个应用程序使用一个用户配置文件" icon="fingerprint" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-whole-application">
    适用于无需资格检查的路径。
  </Card>

  <Card title="管理客户" icon="sliders" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers">
    批准、Safety Case 和故障。
  </Card>

  <Card title="为客户终止 EFS" icon="lock" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-offboard">
    迁移流量、移除标记或删除用户配置文件。
  </Card>

  <Card title="使用客户自己的存储桶和密钥" icon="database" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket">
    适用场景，以及您的客户可以看到的内容。
  </Card>
</CardGroup>

## 可用性

面向客户流量的 Enterprise Frontier Safeguards在部分模型上处于 beta 阶段。

本指南中的主要设置步骤适用于 Claude Platform。在 Amazon Bedrock 上，请按照[在 Amazon Bedrock 上提供 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock) 进行操作。在 Claude Models on Google Cloud (Anthropic managed) 和 Claude Platform on AWS 上，请按照[其他平台上的设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#other-surfaces)进行操作。在 Claude Models on Google Cloud (Google managed) 上，请按照[面向平台的 Google Cloud 设置步骤](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud)进行操作。在您可以提供 EFS 的任何其他平台上，请联系您云提供商的客户团队。

### API 支持

#### Claude API、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview)、[Claude Fable 5.1](https://platform.claude.com/docs/zh-CN/models/fable-5-1/overview)、[Claude Fable 5](https://platform.claude.com/docs/zh-CN/models/fable-5/overview)、[Claude Opus 5.6](https://platform.claude.com/docs/zh-CN/models/opus-5-6/overview)、[Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview)、[Claude Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview)、[Claude Opus 4.8](https://platform.claude.com/docs/zh-CN/models/opus-4-8/overview)、[Claude Opus 4.7](https://platform.claude.com/docs/zh-CN/models/opus-4-7/overview)、[Claude Opus 4.6](https://platform.claude.com/docs/zh-CN/models/opus-4-6/overview)、[Claude Opus 4.5](https://platform.claude.com/docs/zh-CN/models/opus-4-5/overview)、[Claude Sonnet 5.6](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/overview)、[Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview)、[Claude Sonnet 5](https://platform.claude.com/docs/zh-CN/models/sonnet-5/overview)、[Claude Sonnet 4.6](https://platform.claude.com/docs/zh-CN/models/sonnet-4-6/overview)、[Claude Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview)、[Claude Haiku 4.5](https://platform.claude.com/docs/zh-CN/models/haiku-4-5/overview) |

#### [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5 |

1. 如需开始，请按照 [Amazon Bedrock 的设置步骤](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock)操作。

#### [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | [所有模型](https://platform.claude.com/docs/zh-CN/models/overview) |

#### [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta<sup>1</sup> | Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5 |

1. 如需开始，请按照[此平台的设置步骤](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud)操作。
