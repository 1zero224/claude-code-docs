---
title: 已关联的云账户
url: https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts
description: 将 AWS 账户、Google Cloud 项目或 Azure 订阅关联到您的 Anthropic 组织，使您获批的计划能够在您使用 Claude 的地方生效。
---

您的安全团队可能已获批加入 [Cyber Verification Program](https://support.claude.com/en/articles/14604842)，这是为获批组织提供更多访问权限的计划之一。如果该团队从 AWS 账户调用 Claude，Anthropic 无法判断该账户属于您。“linked cloud account”（已关联的云账户）是指您已证明由您管理的 AWS 账户、Google Cloud 项目或 Azure 订阅，这样您组织的计划就可以在其中生效。

## 何时使用已关联的云账户

在以下情况下使用已关联的云账户：

* 通过 AWS、Google Cloud 或 Microsoft Azure 使用 Claude，并希望某个 Anthropic 计划在其中生效
* 开始在另一个需要相同计划的账户、项目或订阅中使用 Claude
* 从 Claude Models on Google Cloud (Google managed) 或 Amazon Bedrock 发送[用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles) ID

在两种情况下需要以其他方式关联：

* 如果您自己的客户通过您在 Microsoft Foundry 中的 Claude 上构建的产品使用 Claude，请不要自行关联 Azure 订阅。您的 Anthropic 客户团队会改为关联您的 Foundry 组织。有关需要向他们发送的内容，请参阅在云平台上使用用户配置文件中的[如果您使用 Microsoft Foundry](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#microsoft-foundry)。
* 要在 Amazon Bedrock 上获取 Enterprise Frontier Safeguards（EFS）或零数据保留（ZDR），请从 AWS 开始关联。对于 EFS，请按照 [Amazon Bedrock 上的 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock) 操作。对于面向您终端客户的 ZDR，请按照[为您的终端客户设置 ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention?cloud=aws_bedrock#set-up-zdr) 操作。对于您公司自身使用的 ZDR，请向您的客户团队询问如何开始。

## 已关联云账户的工作原理

您在 Verification Portal 中输入账户的 ID，组织在该门户中申请 Anthropic 的计划。该账户的管理员在您的云中运行简短的设置，然后门户检查结果。只有管理该账户的人员才能运行设置，因此关联向 Anthropic 表明该账户属于您。

关联并不等于批准。您的组织仍需要获得每个计划的批准，并且某些计划具有需要为每个账户单独开启的访问级别。账户关联后，您已获批的计划即可生效，因此请只关联应当享有这些计划的账户。

<CardGroup cols={1}>
  <Card title="关联云账户" icon="rocket" href="https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts/setup">
    最终使账户在 Verification Portal 中显示为 Linked（已关联）
  </Card>
</CardGroup>

## 为已关联账户开启计划访问权限

Cyber Verification Program 具有需要为每个已关联的 AWS 账户或 Google Cloud 项目开启的访问级别。在您的组织获批后，请在门户中该计划页面的 **Access on linked accounts**（已关联账户上的访问权限）下开启这些访问级别。门户可能会先要求您提供计费详细信息，并且更改可能需要一段时间才能应用到该账户。

有关每个平台的要求，请参阅 Claude 帮助中心中的[获批后该做什么](https://support.claude.com/en/articles/14604842-cyber-verification-program#h_f043681e51)。如果使用 EFS，请先阅读[将 Cyber Verification Program 与 Enterprise Frontier Safeguards 结合使用](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/cyber-verification-program)，因为某些平台需要不同的步骤。

## 刷新已关联的账户

您可能会在关联账户后设置 Claude Models on Google Cloud (Anthropic managed) 或 Claude Platform on AWS。刷新会再次验证该账户，并将其新的 Claude Platform 组织关联到您的组织。

您无法自行撤销该关联，因此请像关联账户之前一样，先[检查是否有需要等待的原因](https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts/setup#check-first)。

要刷新，请在门户的 **Linked accounts**（已关联账户）页面上打开该账户，然后点击 **Refresh**（刷新）。只有您按照[关联云账户](https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts/setup)中的步骤关联的 AWS 账户或 Google Cloud 项目才有此按钮。

## 注意事项

在关联云账户之前，请对以下事项做好规划：

* **数据保留：** 如果该账户已有 ZDR 或数据保留豁免，或者您向终端客户提供 ZDR，请先联系您的 Anthropic 客户团队。设置的第一步是[检查是否有需要等待的原因](https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts/setup#check-first)。
* **取消关联：** 只有 Anthropic 可以取消关联账户或将其移至另一个组织，如[移除访问权限或取消关联账户](https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts/setup#remove-access)中所述。
* **计划可用性：** 关联无法使计划在不提供该计划的平台上生效。Claude 帮助中心列出了[提供 Cyber Verification Program 的平台](https://support.claude.com/en/articles/14604842-cyber-verification-program#h_fd157f3bb1)。
* **对您的云的访问：** 当您[授予验证访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts/setup#grant-verification-access)时，Anthropic 会获得因云而异的读取权限。您之后可以将其移除。
* **限制：** 一个账户同一时间只能关联到一个组织。默认情况下，您在每个云上可以关联 10 个账户，在门户中相互关联的组织共享该限制。达到上限后，门户会显示[“Account limit reached”](https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts/troubleshooting#account-limit-reached)（已达到账户上限）。

## 可用性

关联涵盖账户中的以下平台：

| 您关联的对象 | 关联涵盖的平台 |
| ----- | ----- |
| AWS 账户 | Amazon Bedrock 和 Claude Platform on AWS |
| Google Cloud 项目 | Claude Models on Google Cloud (Anthropic managed) 和 Claude Models on Google Cloud (Google managed) |
| Azure 订阅 | Microsoft Foundry 中的 Claude |

## 有关已关联云账户的更多信息

<CardGroup cols={2}>
  <Card title="关联云账户" icon="settings" href="https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts/setup">
    指定账户、授予验证访问权限并进行验证
  </Card>

  <Card title="已关联云账户故障排除" icon="wrench" href="https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts/troubleshooting">
    根据您在门户中看到的内容找到对应的解决方法
  </Card>
</CardGroup>
