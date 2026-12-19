---
title: 通过供应商的链接申请
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply-from-a-link
description: 将您的组织关联到供应商，并就您通过其产品发送的请求向 Anthropic 申请零数据保留或 Enterprise Frontier Safeguards。
---

如果您的公司在软件供应商的产品（例如编码助手或客户支持工具）中使用 Claude，则本页面适用于您。如果该供应商要求您申请零数据保留或 Enterprise Frontier Safeguards，请使用本页面。如果没有供应商要求您申请，请改为参阅[申请 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply)。

您的供应商会向您提供一个链接，用于打开 Verification Portal，即 Anthropic 的计划申请网站。该门户将您的供应商称为平台或合作伙伴。该申请面向 Anthropic 能够通过公开记录核实的成熟组织。Anthropic 会审核每份申请，这可能需要数周时间。

如果 Anthropic 批准了您的公司，您通过供应商发送的请求可以获得以下内容：

* **数据保留豁免：** [受管控模型（Covered Models）](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)，即需要数据保留的模型，将在供应商的[旧版零数据保留（Legacy ZDR）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/faq#glossary)下运行。
* **[Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview)（EFS）：** 如果供应商支持 EFS，您的请求将获得 EFS。

如果 Anthropic 已经批准了您的公司，请在[第 3 步，关联您的组织并申请](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply-from-a-link#submit)中关联您的组织，并跳过申请。然后，前往[第 5 步，完成设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply-from-a-link#accept-the-terms)。

<Warning>
  Enterprise Frontier Safeguards 处于测试阶段。它依据您与 Anthropic 之间的协议提供，例如“仅限内部使用”条款、[商业服务条款](https://www.anthropic.com/legal/commercial-terms)和[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)。
</Warning>

## 开始之前

要提交申请，您需要具备以下条件：

* 在您公司于 Claude API 上的组织中拥有组织管理员角色（个人账户无法申请）
* 在门户中已与该组织关联的每个组织中拥有组织管理员角色
* 使用您公司域名下的工作电子邮件地址登录

## 1. 检查限制

通过供应商获得的批准仅涵盖您公司的内部使用，申请中会要求您确认这一点。

### 数据保留豁免的限制

* 仅当供应商拥有 Legacy ZDR 并已与 Anthropic 完成其自身的步骤时才适用。
* 在某些模型上有时间限制。
* 不涵盖[使用 Cyber Verification Program 的请求](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#legacy-zdr)。

### EFS 的限制

* EFS 仅供您组织内部使用，除非 Anthropic 批准您的公司[向您的客户提供 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms)。
* 已开启 [HIPAA 就绪](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#hipaa-readiness)的组织无法获得 EFS。
* EFS 无法与某些 Anthropic 访问计划结合使用，因此请告知您的 Anthropic 客户团队或 [Anthropic 支持](https://support.claude.com/en/articles/9015913-how-to-get-support)，您的组织使用了哪些计划。您可以将其与 [Cyber Verification Program](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/cyber-verification-program) 结合使用。

在 Claude Platform 上，接受条款后，只有[不处理"protected health information"（受保护的健康信息），即 PHI](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#phi) 的组织才能访问 EFS。与 Anthropic 签订的"Business Associate Agreement"（业务伙伴协议），即 BAA，并不会改变这一点。如果签订了 BAA，EFS 目前在 Claude Models on Google Cloud (Google managed) 或 Amazon Bedrock 上不可用。

如果您的公司同时与 Anthropic 签订了"Business Associate Agreement"（业务伙伴协议），即 BAA，并且拥有"Legacy Zero Data Retention"（旧版零数据保留），即 ZDR，请[在新组织中使用 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#baa)。请不要确认您当前的组织不含 PHI，无论是在 Verification Portal 中，还是通过您的客户团队。

通过供应商时，您持有自己的存储桶和密钥，供应商会帮助您进行设置。您的团队还需审查每个 Safety Case。Enterprise Data Controls 不涵盖通过供应商发送的请求。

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

安全联系人必须使用您的电子邮件域名。

### 公共机构和大学

大学和公共机构（例如政府机构）需要提供不同的信息：

| 类型 | 还需收集 | 可以跳过 |
| ----- | ----- | ----- |
| 公共机构 | 提及您的政府网页 | 财务数据<br />控股所有者<br />注册详情 |
| 私立大学 | 认证 ID | 注册号 |
| 公立大学 | 认证 ID<br />提及您的政府网页 | 财务数据<br />控股所有者<br />注册号 |

独立的法律实体，或政府拥有或控制的实验室、企业或基金，仍需提供其注册详情。

如果门户要求您的政府机构进行企业核查，请在开始核查之前联系您的客户团队或[联系支持人员](https://support.claude.com/en/articles/9015913-how-to-get-support)。

## 3. 关联您的组织并申请

该链接的有效期约为一小时，因此请在准备就绪时向供应商索取新链接。请为您的整个公司申请一次。如果您的公司拥有多个 Claude 组织，请在打开链接之前[选择提交申请的组织](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply#choose-organization)。

当您在申请中关联云账户时，门户可能会询问该账户是用于[内部使用还是供客户使用](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps)。之后更改该回答可能需要提交支持请求。

要关联您的组织并申请，请按照以下步骤操作：

1. 打开链接并登录您公司的组织。如果您的公司没有组织，请创建一个并选择**公司或组织**。
2. 点击**关联个人资料**，将该组织关联到您在供应商处的[用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles)。
3. 从门户提供的计划中，打开 **Enterprise Frontier Safeguards** 并开始申请。
4. 按照提示操作。如果表单询问您的申请方式，请选择 **From a platform’s link**。

提交后，申请页面会显示**审阅中**。如果消息提示您的组织尚不符合条件，则表示门户未发送该申请，因此不会有审核结果。

## 4. 等待审核结果

申请页面会显示预计何时得到审核结果，以及您需要回答或重试的任何内容。

如果您计划使用 EFS，请为满足[计划要求](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#program-requirements)做好准备，满足这些要求可能需要一些时间。

Anthropic 会通过电子邮件向您发送审核结果。您的下一步操作取决于页面显示的内容：

| 您看到的内容 | 您需要做什么 |
| ----- | ----- |
| **已批准**，并显示 **Finish setup** | 请前往[第 5 步，完成设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply-from-a-link#accept-the-terms)。 |
| **You’re approved**，并显示 **Set up organizations** | EFS 条款未向您的公司开放。在适用 Legacy ZDR 的情况下，您仍可以在[第 5 步，完成设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply-from-a-link#accept-the-terms)中获得数据保留豁免。<br />如需 EFS，请点击 **Contact support**。 |
| **Setup isn’t open for this organization yet** | 您已获批准，但此组织无法接受条款。请点击**联系支持人员**。 |
| **Not eligible yet** | Anthropic 未批准该申请，或批准已终止。如果页面注明了您何时可以再次申请，请等到那时再点击 **Apply again**。<br />否则，请点击**联系支持人员**。 |

## 5. 完成设置

请按照符合您需求的部分操作。

### 获取数据保留豁免

获取豁免无需接受任何条款。告知供应商您已获得批准。豁免会在供应商迁移您的请求后生效，因此请向供应商询问何时完成迁移。

### 开启 EFS

<Warning>
  您无法自行撤销某些设置选择，例如关联您的另一个组织、选择 **Customer use** 或接受条款。
</Warning>

要开启 EFS，请按照以下步骤操作：

1. 阅读[获取访问权限会带来哪些变化](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#what-getting-access-changes)。
2. 在 [Verification Portal](https://portal.anthropic.com) 中，打开**项目**下的 **Enterprise Frontier Safeguards**。点击其显示的设置按钮，例如 **Finish setup**。根据设置指南中关于[内部使用和供客户使用](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps)的定义，回答每个组织的使用方式。
3. 确认计划要求并接受条款。
4. 向供应商询问如何设置您的存储桶和密钥。供应商会连接它们并在其产品中开启 EFS。请勿在 Claude Console 中为这些请求添加云资源。

同一批准也涵盖您自行发送给 Anthropic 的请求。要进行相应设置，请参阅主申请页面上的[完成设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply#accept-the-terms)。
