---
title: 设置您的组织以提供 Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up
description: 接受条款、连接您的存储桶，并创建承载您客户流量的工作区。此操作只需执行一次。
---

这些步骤帮助您的组织做好准备，以便在 Claude Platform 上[向您的客户提供 Enterprise Frontier Safeguards（EFS）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms)。某些设置无法撤消，因此操作顺序很重要。

在 Amazon Bedrock 上，请改为按照[在 Amazon Bedrock 上提供 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock) 操作。对于其他平台，请从 [EFS 可用性](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#availability)开始。

## 前提条件

请以组织管理员身份，在承载您客户流量的组织中完成每个步骤。您需要：

* **批准：** Anthropic 已批准您的公司[提供 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#become-a-platform-provider)。并非每家获批的公司都能为 [promptable 服务](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#who-must-be-eligible)提供 EFS。
* **您的路径：** 您已[选择路径](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#choose-your-path)，因为步骤 3 和 4 取决于由谁持有密钥和存储桶。

<Where method="api" label="Admin API">

步骤 3 和 4 遵循[客户自有存储的 Admin API 步骤](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api)。请使用[对您的请求进行身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-authenticate)中所述的凭据，而不是用于[接入调用](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#credentials)的凭据。

</Where>

## 1. 接受 EFS 条款

在接受之前，请阅读[获取 EFS 访问权限会带来哪些变化](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#what-getting-access-changes)以及[哪些情况可能会阻止您的内部组织获取 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization#what-can-block-efs-for-the-internal-organization)。如果您客户的流量包含受保护的健康信息（PHI），请先规划[拆分包含 PHI 的流量](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#traffic-with-phi)。

如果您的公司同时与 Anthropic 签订了"Business Associate Agreement"（业务伙伴协议），即 BAA，并且拥有"Legacy Zero Data Retention"（旧版零数据保留），即 ZDR，请[在新组织中使用 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#baa)。请不要确认您当前的组织不含 PHI，无论是在 Verification Portal 中，还是通过您的客户团队。

请用一个组织承载您客户的流量，并用另一个组织承载您自己内部对 Claude 的使用。仅在同一组织中使用不同的工作区是不够的。

在 [Verification Portal](https://portal.anthropic.com) 中，以下选择很难或无法撤消：

* **Customer use：** **Programs** 下的 **Enterprise Frontier Safeguards** 卡片应提及您的客户。如果没有提及，请在门户询问时、在接受之前选择 **Customer use**。您无法自行[从 Customer use 切换回来](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps)。如果没有提供该选项，请停止操作并[咨询您的 Anthropic 客户团队](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#become-a-platform-provider)。
* **内部组织：** 该卡片的设置步骤可以[创建或关联您的内部组织](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization#create-or-link-the-internal-organization)，并且该关联无法撤消。
* **PHI：** 确认某个组织不处理受保护的健康信息（PHI），将使该组织[无法实现 HIPAA 就绪](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#phi)。处理 PHI 的组织无法获得 EFS。如果门户创建或关联了另一个客户用途的组织，请在该组织中完成其余步骤。如果您的组织处理 PHI，且门户未提供其他组织，请停止操作并咨询您的 Anthropic 客户团队。

如果您尚未接受，请在门户的 **Enterprise Frontier Safeguards** 卡片上接受当前条款。这些条款涵盖您自己对 EFS 的使用以及您客户的使用。任何其他条款卡片则对应单独的条款。请按照 EFS 卡片的设置步骤操作，直到这些步骤将您引导至 Claude Console。

## 2. 检查您的访问权限

在 Claude Console 中，选择承载您客户流量的组织。在[计划](https://platform.claude.com/settings/programs)页面上，查看 **Enterprise Frontier Safeguards** 上是否有 **配置** 按钮。该按钮表示该组织拥有 EFS 的访问权限。如果没有该按钮，请在几分钟后重新加载页面。

[客户管理密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-managed-keys)是可选的，获取其访问权限可能需要多花一天时间。如需使用您的密钥或客户的密钥，请在[数据保留](https://platform.claude.com/data-controls/retention)页面上选择 **组织**。请等待 **加密密钥** 在该页面上出现后，再注册密钥或创建工作区。

在继续之前，请检查以下情况：

| 情况 | 处理方法 |
| ----- | ----- |
| 仍然没有 **配置**。 | 请查看[需要额外步骤的情况](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps)。 |
| 该组织当前或曾经仅为您自己的使用而拥有 EFS。 | 请让您的 Anthropic 客户团队确认您可以向您的客户提供 EFS。<br />如果没有客户团队，请联系 [Anthropic 销售团队](https://claude.com/contact-sales)。 |
| 您想使用密钥，但一天后仍然没有 **加密密钥**。 | 请询问您的客户团队或[联系支持](https://support.claude.com/en/articles/9015913-how-to-get-support)。 |

## 3. 连接您的存储桶

如果您的所有客户都[持有自己的密钥和存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket)，请跳过步骤 3 和 4。

请使用可以接收[对话记录和 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#case-and-transcript-bucket) 的存储桶。对话记录是提示和响应的可读副本。如果没有这样的存储桶，对于携带用户配置文件 ID 的请求，您将无法获得任何 Safety Case。

<Where method="console" label="Claude Console">

在 Console 的[数据保留](https://platform.claude.com/data-controls/retention)页面顶部选中 **组织** 后，请与您的云团队一起按照 **存储目标位置** 下的 **连接存储** 进行操作。[设置客户自有存储](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude)介绍了在您云账户中需要完成的部分。如果您使用客户管理密钥，请[创建并注册您的客户管理密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-managed-keys)。

</Where>

<Where method="api" label="Admin API">

[设置客户自有存储](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude)介绍了在您云账户中需要完成的部分。在 Admin API 步骤中，请使用以下设置：

* **[注册存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-register)：** 不发送用户配置文件 ID。
* **[创建并验证您的密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-admin-api#create-validate-attach)：** 如果您使用密钥，请在附加步骤之前停下。

</Where>

## 4. 创建已开启 EFS 的工作区

为新的或现有的工作区开启 EFS 会关闭 Anthropic Human Review，即 Anthropic 团队对安全监控发现内容进行的审查。它还会产生以下影响：

| 领域 | 影响 |
| ----- | ----- |
| 批处理和智能体 | 在[关闭 Human Review](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review) 后，该工作区会拒绝某些功能，例如新的消息批处理和 Claude Managed Agents 会话。<br />现有会话将停止接受新消息。 |
| 访问透明度 | 该工作区的[访问透明度会被永久开启](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#when-it-turns-on)。<br />它会记录 Anthropic 人员何时访问[受涵盖的数据](https://platform.claude.com/docs/zh-CN/manage-claude/access-transparency#what-access-transparency-covers)。开启后，最长 2 小时内可能不会记录任何内容。 |
| Claude Code 数据共享 | 关闭 Human Review 会终止您整个组织在 [Development Partner Program](https://code.claude.com/docs/zh-CN/data-usage#development-partner-program) 中的 Claude Code 数据共享。 |
| 存储桶和密钥 | 附加您的存储桶后，其他任何 Anthropic 组织都无法将其用于客户自有存储。<br />附加客户管理密钥是永久性的。 |

### 创建工作区

<Warning>
  EFS 不是[符合 HIPAA 条件的服务](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#hipaa-readiness)，不在您的"Business Associate Agreement"（业务伙伴协议），即 BAA 的涵盖范围内。请勿将"protected health information"（受保护的健康信息），即 PHI，发送到使用 EFS 的工作区。
</Warning>

此规则也适用于您代表客户发送的 PHI。[规划您的设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#plan-your-setup)说明了应在何处运行包含 PHI 的工作负载。

如需使用已存在的工作区，请改为按照[现有工作区和 Legacy ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#existing-workspaces) 操作。如果该工作区承载流量，某些请求在其保留期间可能始终不受访问透明度涵盖。

<Where method="console" label="Claude Console">

在[工作区](https://platform.claude.com/settings/workspaces)页面上按照 **创建工作区** 进行操作。选择 **Enterprise Frontier Safeguards**，为[两个存储设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-owned-storage#the-two-storage-settings)选择您的存储桶，如果您使用密钥，还需选择您的密钥。

如果页面询问有关您终端用户的问题，请使用 [Promptable 与 non-promptable 服务](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings#classify-an-offering)中的测试作答。如果您回答 **否**，请选择一个[用于您整个应用程序的用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-whole-application)，或让设置流程创建一个，这会将您的回答发送给 Anthropic。

</Where>

<Where method="api" label="Admin API">

Claude Console 可以请求批准[用于您整个应用程序的用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-whole-application)。如果您需要该批准，请[在 Console 中创建工作区](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#console-workspace)。

否则，请[使用 Admin API 创建工作区](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-create-workspace-attached)，并将 `safeguards_storage` (java, php: `safeguardsStorage`; csharp, go: `SafeguardsStorage`) 和 `transcripts_storage` (java, php: `transcriptsStorage`; csharp, go: `TranscriptsStorage`) 都设置为您的存储桶。如果您使用密钥，还需设置 `external_key_id` (java: `externalKeyId`; php: `externalKeyID`; csharp, go: `ExternalKeyID`)。如果请求返回 `baa_confirmation_required`，请改为[在 Claude Console 中创建工作区](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#console-workspace)。

如果这两个存储字段指定了不同的存储桶，对话记录和 Safety Case 可能无法送达，因此请[使用同一个存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-attach-transcripts)。

</Where>

## 5. 可选：为不使用 EFS 的客户创建工作区

在为[不符合 EFS 条件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#confirm-eligibility)的客户提供服务之前，请创建一个单独的工作区，关闭 EFS 并开启 [Human Review](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency)。在该工作区中，[要求 30 天数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)的模型需要使用 **由 Anthropic 管理**（Anthropic managed）卡片，即 Console 中由 Anthropic 运行存储的选项。

## 验证

在[工作区](https://platform.claude.com/settings/workspaces)页面上该工作区的侧边面板中，检查**案例审核方**是否显示为**我的组织**或**我的组织（仅限已获批准的用户档案）**。

在发送真实流量之前，请[确认存储桶更改已生效](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#how-long-changes-take)。在此之前，密封的安全数据可能会发送到 Anthropic 管理的存储。

仅在 Anthropic 批准您的第一个用户配置文件后，才发送[测试请求](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#test-your-setup)。要获得该批准，请[为您的第一个客户完成接入](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard)或[为您的整个应用程序使用一个用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-whole-application)。

## 关于为您的客户提供 EFS 的更多信息

<CardGroup cols={2}>
  <Card title="向您的客户提供 EFS" icon="shield" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms">
    工作原理，以及适合您的路径。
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
