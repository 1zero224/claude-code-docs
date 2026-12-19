---
title: 为客户终止 Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-offboard
description: 迁移客户的流量、为客户终止 Enterprise Frontier Safeguards，或删除客户的用户配置文件。
---

要为客户终止 [Enterprise Frontier Safeguards（EFS）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms)，请先将其流量迁出 EFS。然后，除非您将以零数据保留（ZDR）为其提供服务，否则请从其[用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#how-it-works)中移除[资格标记](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible)。删除用户配置文件也会移除该标记。

## 将客户的流量迁出 EFS

[不使用 EFS 的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#workspace-without-efs)不使用客户自己的存储桶或密钥。它会应用自己的存储、保留和 [Anthropic Human Review](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review) 设置。对于使用[客户持有的存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#choose-who-holds-keys-and-buckets)的客户，该存储桶和密钥（如有）仍附加在其[已关联的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#link-a-workspace)上。

以下步骤用于迁移客户的流量：

<Steps>
  <Step title="检查是否可能被拒绝">
    查看[如何为不使用 EFS 的客户提供服务](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs)。一旦客户的批准结束，不使用 EFS 的工作区也可能拒绝其请求。
  </Step>

  <Step title="询问客户">
    如果客户持有自己的存储桶，请在迁移其流量之前先询问客户。
  </Step>

  <Step title="迁移请求">
    通过不使用 EFS 的工作区发送其请求，并继续发送其用户配置文件 ID。对于改用 ZDR 的客户，请使用[用于 ZDR 流量的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic)，除非适用[停止 ZDR 的规则](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-with-zdr)。
  </Step>
</Steps>

## 移除标记并保留用户配置文件

同一标记也涵盖 ZDR。如果您将以 ZDR 为客户提供服务，请保留该标记，只需[将其流量迁出 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-offboard#move-off-efs)。

对于任何其他客户，以下步骤用于终止 EFS：

<Steps>
  <Step title="迁移流量">
    按照[将客户的流量迁出 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-offboard#move-off-efs) 进行操作。
  </Step>

  <Step title="移除标记">
    在 Claude Console 中关闭其用户配置文件上的 **符合 EFS 条件**，或[使用 API 移除标记](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#remove-a-mark)。该部分是针对 ZDR 编写的，但 EFS 的请求是相同的。
  </Step>

  <Step title="检查状态">
    检索其用户配置文件。`programs.efs` (csharp, go: `Programs.Efs`) 通常会在几秒钟内变为 `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`)。如果 10 分钟后它仍有值，则某些功能可能仍在生效，请联系您的 Anthropic 客户团队。

    如果 Anthropic 也批准了[客户自己的申请](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-who-apply)，`programs.efs` (csharp, go: `Programs.Efs`) 可能会保留或重新获得其值，因为移除您的标记并不会终止该批准。在这种情况下，迁移流量即可终止通过您提供的 EFS。
  </Step>
</Steps>

## 删除客户的用户配置文件

在您归档所有[关联到该用户配置文件的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#link-a-workspace)之前，API 会拒绝[删除用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/manage-profiles#delete-a-profile)。

如果您仍在为该客户提供服务，则其用户配置文件不应更改。如果您需要替换该用户配置文件，请遵守[更改次数限制](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible)。删除会移除标记，因此请先将仍保留 ZDR 的客户迁移到新的、已获批准的用户配置文件。

<Warning>
  归档无法撤消。归档会停止请求，但并不总是立即停止。归档不会删除工作区的文件或消息批处理结果，并且归档后您将无法下载或删除它们。
</Warning>

以下步骤用于删除具有已关联的工作区的用户配置文件：

<Steps>
  <Step title="停止请求并关闭 Safety Case">
    停止携带该用户配置文件 ID 的所有请求。然后，让客户[响应未结的 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases#respond-to-a-case)，并等待这些 Safety Case 关闭。存储桶分离后，Anthropic 可能不会读取响应。
  </Step>

  <Step title="保存或删除文件">
    下载您需要的文件和结果，并删除您必须清除的文件和结果。
  </Step>

  <Step title="归档工作区">
    按照[针对已附加用户配置文件的步骤](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/manage-profiles#if-the-user-profile-is-attached-to-a-workspace)，[归档每个已关联的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#archive-a-workspace)。归档会分离工作区的存储桶。
  </Step>

  <Step title="等待存储桶分离完成">
    如果附加了存储桶，请等待 3 小时。在此之前，API 会拒绝删除操作。
  </Step>

  <Step title="删除用户配置文件">
    发送删除请求。
  </Step>
</Steps>

请让客户保留该存储桶、密钥（如有）以及 Anthropic 对两者的访问权限，如[更改或停止使用您的存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage-manage?cloud=claude#change-or-stop-using-your-bucket)中所述。在客户移除该访问权限之前，请先与您的 Anthropic 客户团队沟通。

## 相关主题

<CardGroup cols={3}>
  <Card title="客户资格规则" icon="list" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules">
    已获批准的标准、标记和不使用 EFS 的客户。
  </Card>

  <Card title="管理客户" icon="sliders" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers">
    批准、Safety Case 和故障。
  </Card>

  <Card title="故障排除" icon="wrench" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting">
    被拒绝的更改、缺失的控件和错误代码。
  </Card>
</CardGroup>
