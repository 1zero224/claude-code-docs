---
title: 申请 Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply
description: 通过一次申请，申请 Enterprise Frontier Safeguards 和 Enterprise Data Controls，或申请在旧版零数据保留（Legacy ZDR）下使用受管控模型（Covered Models）的豁免。
---

只有经 Anthropic 批准的公司才能开启 [Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview)（EFS）。如果某个软件供应商要求您申请，请按照[通过供应商的链接申请](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply-from-a-link)操作，而不是按照本页面操作。

<Where cloud="aws_bedrock" label="Amazon Bedrock">

在 Amazon Bedrock 上，您通过 AWS 获取访问权限。要开始，请参阅 [Amazon Bedrock 上的 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock)。

</Where>

<Where cloud="google_vertex_ai" label="Claude Models on Google Cloud (Google managed)">

在 Claude Models on Google Cloud (Google managed) 上，您通过您的 Anthropic 客户团队获取访问权限。如果您没有客户团队，请联系 [Anthropic 销售团队](https://claude.com/contact-sales)。在联系他们之前，请阅读 [Claude Models on Google Cloud (Google managed) 上的 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform)。

</Where>

<Where cloud="claude aws gcp" label="Claude Platform or Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

要获得批准，请在 Verification Portal（Anthropic 的计划申请网站）中申请。该计划面向 Anthropic 能够通过公开记录核实的成熟组织。审核可能需要数周时间。

在 Claude Platform 上，该申请还涵盖 [Enterprise Data Controls](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview#enterprise-data-controls)。对于已拥有[旧版零数据保留（Legacy ZDR）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/faq#glossary)的组织，该申请还涵盖针对[受管控模型（Covered Models）](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)（即需要数据保留的模型）的[数据保留豁免](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply#exemption)。

如果 Claude Console 的[计划](https://platform.claude.com/settings/programs)页面显示 **Enterprise Frontier Safeguards**，则您的公司已符合条件。请前往[第 5 步，完成设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply#accept-the-terms)。

<Warning>
  Enterprise Frontier Safeguards 处于测试阶段。它依据您与 Anthropic 之间的协议提供，例如“仅限内部使用”条款、[商业服务条款](https://www.anthropic.com/legal/commercial-terms)和[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)。
</Warning>

## 选择提交申请的组织

请为您的整个公司申请一次，并从您计划使用 EFS 或豁免的组织提交申请。如果您的公司已经申请过，请不要再次申请。每个政府机构需单独申请。

<Where cloud="claude" label="Claude Platform">

获得批准后，您可以关联您的其他 Claude 组织。如果您的公司通过单独的组织为客户提供服务，请从该组织提交申请，并在获得批准后关联您的内部组织。在此之前，请不要从内部组织打开门户，因为这可能会阻止关联，如[为您的内部组织获取 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization)中所述。

</Where>

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

如果您的公司通过单独的组织为客户提供服务，请改为从该组织提交申请。要在您的内部组织中使用 EFS，请联系您的客户团队，而不是从该组织打开门户。

</Where>

## 开始之前

要提交申请，您需要具备以下条件：

<Where cloud="claude" label="Claude Platform">

* 在提交申请的组织中拥有组织管理员角色（个人账户无法申请）
* 在门户中已与该组织关联的每个组织中拥有组织管理员角色
* 使用您公司域名下的工作电子邮件地址登录

</Where>

<Where cloud="aws" label="Claude Platform on AWS">

* 在 Claude Console 中拥有 Admin 角色（您从 AWS Console 登录时选择该角色）
* 在您的公司已在门户中关联的每个 Claude 组织中拥有组织管理员角色

</Where>

<Where cloud="gcp" label="Claude Models on Google Cloud (Anthropic managed)">

* 在其 Claude 组织提交申请的 Google Cloud 项目上拥有 [`roles/claude.admin`](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console)，该角色使您可以从 Google Cloud 打开 Console
* 在您的公司已在门户中关联的每个 Claude 组织中拥有组织管理员角色

</Where>

## 1. 检查限制

门户可能会接受来自无法使用其所申请内容的组织的申请，因此请先检查限制。

### EFS 和 Enterprise Data Controls 的限制

* EFS 仅供您组织内部使用，除非 Anthropic 批准您的公司[向您的客户提供 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms)。
* 已开启 [HIPAA 就绪](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#hipaa-readiness)的组织无法获得 EFS。
* EFS 无法与某些 Anthropic 访问计划结合使用，因此请告知您的 Anthropic 客户团队或 [Anthropic 支持](https://support.claude.com/en/articles/9015913-how-to-get-support)，您的组织使用了哪些计划。您可以将其与 [Cyber Verification Program](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/cyber-verification-program) 结合使用。

在 Claude Platform 上，接受条款后，只有[不处理"protected health information"（受保护的健康信息），即 PHI](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#phi) 的组织才能访问 EFS。与 Anthropic 签订的"Business Associate Agreement"（业务伙伴协议），即 BAA，并不会改变这一点。如果签订了 BAA，EFS 目前在 Claude Models on Google Cloud (Google managed) 或 Amazon Bedrock 上不可用。

如果您的公司同时与 Anthropic 签订了"Business Associate Agreement"（业务伙伴协议），即 BAA，并且拥有"Legacy Zero Data Retention"（旧版零数据保留），即 ZDR，请[在新组织中使用 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#baa)。请不要确认您当前的组织不含 PHI，无论是在 Verification Portal 中，还是通过您的客户团队。

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

同样的 PHI 限制也适用于 Claude Platform on AWS and Claude Models on Google Cloud (Anthropic managed)。

</Where>

如果您公司以外的人员使用您基于 Claude 构建的产品，您仍然可以申请。申请中会告知您批准在哪些情况下不涵盖该流量。

### 数据保留豁免的限制

有了豁免，已拥有 Legacy ZDR 的组织可以在 Legacy ZDR 下使用受支持的受管控模型。以下限制适用：

* 它不会开启 Legacy ZDR。
* 在某些模型上有时间限制。
* 它仅涵盖用于内部使用且未启用 HIPAA 就绪的组织。
* 通过本申请获得的豁免不涵盖[使用 Cyber Verification Program 的请求](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#legacy-zdr)。

要向您产品的客户提供零数据保留，您需要[接受单独的条款](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#before-you-begin)。本申请不能替代这些条款。

## 2. 收集您公司的详细信息

大多数答案来自其他团队，因此请尽早向他们询问。

| 谁掌握信息 | 需要收集的内容 |
| ----- | ----- |
| 您 | 政府签发的身份证件和自拍照（如果您尚未在门户中验证身份） |
| 法务 | 法定名称和地址<br />注册国家/地区、注册号和注册日期<br />控股所有者，以及任何所有权记录 |
| 财务 | 至少一项公开可得的数据（收入、估值、已筹集资金或员工人数），并注明其来源 |
| 云管理员 | 您的其他使用 Claude 的 Claude 组织、AWS 账户、Google Cloud 项目和 Azure 订阅的 ID（Google Cloud 请提供项目编号） |
| 产品 | 您公司以外的人员是否使用您基于 Claude 构建的产品<br />他们是否可以向模型发送提示<br />产品链接，并附简短描述 |
| 安全 | 一位可 24/7 联系到的安全联系人 |

<Where cloud="claude" label="Claude Platform">

安全联系人必须使用您的电子邮件域名。

</Where>

### 公共机构和大学

大学和公共机构（例如政府机构）需要提供不同的信息：

| 类型 | 还需收集 | 可以跳过 |
| ----- | ----- | ----- |
| 公共机构 | 提及您的政府网页 | 财务数据<br />控股所有者<br />注册详情 |
| 私立大学 | 认证 ID | 注册号 |
| 公立大学 | 认证 ID<br />提及您的政府网页 | 财务数据<br />控股所有者<br />注册号 |

独立的法律实体，或政府拥有或控制的实验室、企业或基金，仍需提供其注册详情。

如果门户要求您的政府机构进行企业核查，请在开始核查之前联系您的客户团队或[联系支持人员](https://support.claude.com/en/articles/9015913-how-to-get-support)。

## 3. 提交申请

当您在申请中关联云账户时，门户可能会询问该账户是用于[内部使用还是供客户使用](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps)。之后更改该回答可能需要提交支持请求。

要提交申请，请按照以下步骤操作：

<Where cloud="claude" label="Claude Platform">

1. 打开 [Enterprise Frontier Safeguards 申请](https://portal.anthropic.com/programs/efs-application)，并使用您的 Console 账户登录。如果您创建账户，请选择**公司或组织**。
2. 选择提交申请的组织。
3. 点击**开始申请**并按照提示操作。

</Where>

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

1. 在 Console 的[授权或计划](https://platform.claude.com/settings/grants)页面上，点击**打开验证门户**。您只能从 Console 登录门户。
2. 登录并在 **Enterprise Frontier Safeguards** 卡片上点击**应用**。
3. 点击**开始申请**并按照提示操作。

</Where>

如果门户显示的是**接受条款**等设置按钮而不是申请，则您的公司已符合条件。请前往[第 5 步，完成设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply#accept-the-terms)。

提交后，申请页面会显示**审阅中**。如果消息提示您的组织尚不符合条件，则表示门户未发送该申请，因此不会有审核结果。

## 4. 等待审核结果

申请页面会显示预计何时得到审核结果，以及您需要回答或重试的任何内容。

在等待期间，有两点需要注意：

* 如果您计划接受 EFS 条款，请为满足[计划要求](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#program-requirements)做好准备，满足这些要求可能需要一些时间。
* 除非您的组织已拥有豁免，否则您只能在启用数据保留的情况下使用受管控模型。使用 Legacy ZDR 时，您可以[为工作区启用 30 天保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#enable-30-day-retention-for-a-workspace)，此时 Anthropic 会保留提示和响应。获得批准后，该设置会保持开启状态，直到您在 Console 的[数据保留](https://platform.claude.com/data-controls/retention)页面上更改它。

Anthropic 会通过电子邮件向您发送审核结果<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">，但电子邮件可能无法送达，因此也请查看门户</Where>。您的下一步操作取决于页面显示的内容：

| 您看到的内容 | 您需要做什么 |
| ----- | ----- |
| **已批准**，并显示 **Finish setup** | 请前往[第 5 步，完成设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply#accept-the-terms)。 |
| **You’re approved**，并显示 **Set up organizations** | EFS 条款未向您的公司开放。在适用 Legacy ZDR 的情况下，您仍可以在[第 5 步，完成设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply#accept-the-terms)中获得数据保留豁免。<br />如需 EFS，请点击 **Contact support**。 |
| **Setup isn’t open for this organization yet** | 您已获批准，但此组织无法接受条款。请点击**联系支持人员**。 |
| **Not eligible yet** | Anthropic 未批准该申请，或批准已终止。如果页面注明了您何时可以再次申请，请等到那时再点击 **Apply again**。<br />否则，请点击**联系支持人员**。 |

## 5. 完成设置

<Where cloud="claude" label="Claude Platform">

<Warning>
  您无法自行撤销某些设置选择，例如关联组织或选择 **Customer use**。
</Warning>

</Where>

获得批准会使您的公司符合条件，但在您接受条款并设置工作区之前，EFS 不会开启。

<Where cloud="claude" label="Claude Platform">

开始之前，请阅读设置指南中的[规划您的设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#plan-your-setup)，并决定以下事项：

* **是否接受条款：** 如需 EFS 或 Enterprise Data Controls，请接受条款。[数据保留豁免](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply#exemption)不需要条款，符合条件的 **Internal use** 组织无论如何都会获得该豁免。
* **每个组织的使用方式：** 请根据实际使用情况，按照设置指南中对[内部使用和供客户使用](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps)的定义作答。
* **要关联或创建哪些组织：** 组织在门户中与您的公司关联之前无法使用 EFS。门户仅在您接受条款时才会创建新组织。

在 [Verification Portal](https://portal.anthropic.com) 中，打开**项目**下的 **Enterprise Frontier Safeguards**。点击其显示的设置按钮（例如 **Finish setup**），并按照提示操作。提示会询问每个组织的使用方式以及它是否[处理 PHI](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#phi)。如果提示未提供关联您所需组织的选项且未说明原因，请[联系支持人员](https://support.claude.com/en/articles/9015913-how-to-get-support)。

在条款处停下，并按照符合您决定的部分操作。

</Where>

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

门户不会询问您的组织的使用方式，因此请联系您的客户团队或[联系支持人员](https://support.claude.com/en/articles/9015913-how-to-get-support)，由他们将其设置为[内部使用或供客户使用](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps)。然后，按照符合您需求的部分操作。

</Where>

### 接受 EFS 条款

<Where cloud="claude" label="Claude Platform">

一套条款同时涵盖 EFS 和 Enterprise Data Controls。接受条款后您无法自行撤销，因此请先阅读[获取访问权限会带来哪些变化](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#what-getting-access-changes)，了解其对您已关联组织的影响。确认计划要求并接受条款。

当 Console 的[计划](https://platform.claude.com/settings/programs)页面显示**配置**时，您就拥有了访问权限。您的下一步取决于您使用的内容：

* **EFS：** 继续阅读设置指南中的[添加云资源](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#add-cloud-resources)。
* **仅 Enterprise Data Controls：** 您不需要自己的存储桶。请参阅概述中的 [Enterprise Data Controls](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview#enterprise-data-controls)。

如果页面未显示**配置**，请查看设置指南中[接受条款](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps)部分末尾列出的情况。

</Where>

<Where cloud="aws" label="Claude Platform on AWS">

要使用 EFS，请按照[在 Claude Platform on AWS 上设置 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-claude-platform-on-aws) 操作。

</Where>

<Where cloud="gcp" label="Claude Models on Google Cloud (Anthropic managed)">

要使用 EFS，请按照[在 Claude Models on Google Cloud (Anthropic managed) 上设置 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-claude-models-on-google-cloud-anthropic-managed) 操作。

</Where>

### 不接受条款完成设置，仅获取豁免

<Where cloud="claude" label="Claude Platform">

您标记为 **Internal use** 的符合条件的组织会获得[数据保留豁免](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply#exemption)。如果门户显示 EFS 条款，请点击 **Finish without terms**；如果没有该按钮，请点击**取消**。这两个按钮都会保留您标记的使用方式，您可以稍后再接受条款。

</Where>

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

符合条件的组织一旦被设置为内部使用，就会获得[数据保留豁免](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply#exemption)。

</Where>

要进行检查，请从内部使用组织中的 Legacy ZDR 工作区向受支持的受管控模型[发送请求](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages)。有豁免时，请求会成功。没有豁免时，请求会失败并返回[数据保留错误](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)。豁免不支持的模型也会以同样的方式失败。

</Where>
