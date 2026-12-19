---
title: Enterprise Frontier Safeguards 的客户资格规则
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules
description: 书面标准和您的标记如何生效，以及如何为不使用 Enterprise Frontier Safeguards 的客户提供服务。
---

并非每个客户都能通过您获得 [Enterprise Frontier Safeguards（EFS）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms)。当您[为客户完成接入](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard)时，这些规则规定了您如何确定客户的资格，以及如何在不使用 EFS 的情况下为其提供服务。

## Anthropic 书面批准的标准

如果 Anthropic 已书面批准您的资格标准，请先将这些标准应用于该客户。记录标准、日期和结果。如果客户满足这些标准且[与您签订了直接协议](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-eligibility)，则无需使用列表即可[将客户标记为符合条件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible)。如果客户不满足这些标准，还需检查 Anthropic 的[资格列表](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-eligibility)。

## 您的标记和验证链接

对于您已标记的客户，Anthropic 接受您的标记以代替其自身的验证。在 Claude Platform 上，您无需为该客户创建或发送 EFS 验证链接。当您添加或标记用户配置文件时，Claude Console 可能会显示 [Verification Portal](https://portal.anthropic.com) 链接，您也不需要该链接。

## 向 Anthropic 申请的客户

如果 Anthropic 告知您，您的客户直接申请，则您不会获得资格列表，也无需标记客户。在此路径下，每个客户都必须持有自己的存储桶和密钥。每个客户还需审查自己的 Safety Case。

有关步骤，请参阅[为向 Anthropic 申请的客户完成接入](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#customers-who-apply)。

## 一次完成创建和标记的请求

要一次性创建并标记[用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#how-it-works)，请在[创建请求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#send-the-create-request)中添加两项内容：

* `platform-efs-attestation-2026-11-05` beta
* 来自[标记每个符合条件的终端客户](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer)的 `policy_attestations` (java, php: `policyAttestations`; csharp, go: `PolicyAttestations`)

这两项对于 EFS 和零数据保留（ZDR）都相同。在 SDK 和 CLI 中，调用 beta 创建方法并传入该 beta。

## 不使用 EFS 的客户

对于不符合条件，或者既不从您这里获得 EFS 也不获得 ZDR 的客户，如果其尚无用户配置文件，请为其创建一个，但不要标记它。其请求附带该用户配置文件的 ID，并通过[不使用 EFS 的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#workspace-without-efs)发送。

<Warning>
  如果不使用 EFS 的工作区或您的整个组织开启了[访问透明度](https://platform.claude.com/docs/zh-CN/manage-claude/access-transparency)，Anthropic 可能会拒绝这些请求，因为该用户配置文件未获批准。在发送这些请求之前，请咨询您的 Anthropic 客户团队如何为这些客户提供服务。
</Warning>

切勿使用已开启 EFS 的工作区，因为 EFS 适用于该工作区中的每个请求，并且您的存储桶会持有其安全数据。对于已经使用 EFS 的客户，请按照[将客户的流量迁出 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-offboard#move-off-efs) 操作。

## 获得 ZDR 而非 EFS 的客户

ZDR 使用与 EFS 相同的标记，但它有自己的条款和工作区。要设置这些内容并标记符合条件的客户，请按照[检查哪些终端客户符合条件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility)中的说明操作。如果您的客户直接向 Anthropic 申请，请改为按照[让终端客户申请零数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/end-customer-applications)中的说明操作。

Anthropic 可能会拒绝或撤回您已标记客户的 ZDR，而用于 ZDR 流量的工作区可能仍会为其提供服务且不报任何错误。由于标记是共享的，其状态位于 `programs.efs.status` (csharp, go: `Programs.Efs.Status`) 中。请[定期跟踪状态](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#respond-to-status-changes)，并根据以下结果采取行动：

| 状态 | 操作 |
| ----- | ----- |
| `rejected` | 停止 ZDR，[移除其标记](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#remove-a-mark)，并将其视为[不使用 EFS 的客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs)。 |
| `active`，但 [`data_retention_exemption` 功能](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events#programs-field)保持 `inactive` 超过几分钟 | 停止 ZDR。<br />保留标记，因为移除标记会终止其 EFS 批准。 |
| 在 `active` 之后变为 `pending` | 停止 ZDR。 |

要停止 ZDR，请将其针对您 ZDR 条款所涵盖模型的请求迁移到 [30 天保留](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic)。状态并不会显示每一次拒绝，因此每当 Anthropic 告知您时，也请执行相同操作。

## 向自己的客户提供 Claude 的客户

如果客户向其自己的客户提供 Claude，[接入步骤](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard)只能为该客户的内部使用提供 EFS。如果他们符合条件且需要，请让他们告知您哪些请求属于内部使用。如需咨询为其自己的客户提供 EFS 的事宜，请联系您的 Anthropic 客户团队。

为此客户使用两个用户配置文件，并记录各自的用途：

* **内部使用：** 通过已开启 EFS 的工作区发送这些请求，并使用接入步骤仅为此用途设置的用户配置文件。
* **他们自己的客户：** 通过不使用 EFS 的工作区发送这些请求，并使用另一个用户配置文件。将这些客户整体视为一个[不使用 EFS 的客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs)。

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

  <Card title="为客户终止 EFS" icon="lock" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-offboard">
    迁移流量、移除标记或删除用户配置文件。
  </Card>
</CardGroup>
