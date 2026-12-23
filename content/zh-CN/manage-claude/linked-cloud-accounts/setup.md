---
title: 关联云账户
url: https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts/setup
description: 在 Verification Portal 中指定 AWS 账户、Google Cloud 项目或 Azure 订阅，在您的云中授予验证访问权限，然后进行验证。
---

您在 Verification Portal 中操作，云账户的管理员在您的云中运行一个简短的设置。结果是一个[已关联的云账户](https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts)，您无法自行取消关联。

在以下两种情况下，请勿按照这些步骤进行关联：

* 如果您自己的客户通过您在 Microsoft Foundry 中的 Claude 上构建的产品使用 Claude，请不要自行关联 Azure 订阅。您的 Anthropic 客户团队会改为关联您的 Foundry 组织。有关需要向他们发送的内容，请参阅在云平台上使用用户配置文件中的[如果您使用 Microsoft Foundry](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#microsoft-foundry)。
* 要在 Amazon Bedrock 上获取 Enterprise Frontier Safeguards（EFS）或零数据保留（ZDR），请从 AWS 开始关联。对于 EFS，请按照 [Amazon Bedrock 上的 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock) 操作。对于面向您终端客户的 ZDR，请按照[为您的终端客户设置 ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention?cloud=aws_bedrock#set-up-zdr) 操作。对于您公司自身使用的 ZDR，请向您的客户团队询问如何开始。

## 开始之前

您需要以下条件：

* **可以关联账户的角色：** Claude Console 中的管理员，或 Claude Team 或 Claude Enterprise 计划中的所有者或主要所有者。您需要在门户中与您的组织相关联的每个组织中都拥有该角色。
* **云账户的管理员：** AWS 账户管理员、Google Cloud 项目所有者，或 Azure 目录管理员和订阅所有者。
* **如果两种用途都有，则使用单独的账户：** 将内部使用和供客户使用分别放在不同的账户中。
* **对于 Azure，需要一个 Claude 模型：** 该模型必须已在该订阅中[部署到 Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-claude)。

## 1. 检查是否有需要等待的原因

在以下任何情况下，请在关联之前联系您的客户团队：

* 该账户已有 ZDR 或数据保留豁免。
* 您向终端客户提供 ZDR。在关联任何内容之前，请规划如何[分隔符合条件的流量](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic)。
* 您的另一个 Anthropic 组织使用该账户，例如 Claude Models on Google Cloud (Anthropic managed) 或 Claude Platform on AWS 背后的组织。
* 您想要关联 AWS GovCloud (US) 账户或与其对应的标准账户。

如果您向客户提供 EFS，请暂时不要从您的内部组织打开门户，也不要在门户中切换到该组织。在该组织与为您的客户提供服务的组织相关联之前，这两种操作中的任何一种都可能阻止关联。[为您的内部组织获取 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization) 中列出了应遵循的顺序。

## 2. 在正确的组织中打开门户

<Warning>
  请检查您登录的是哪个组织，因为您无法自行将账户移动到另一个组织。
</Warning>

登录 [Verification Portal](https://portal.anthropic.com)。如果您通过 AWS 或 Google Cloud 登录 Claude Console，请改为在 Console 的[授权或计划](https://platform.claude.com/settings/grants)页面上点击 **打开验证门户**。如果您的公司没有 Anthropic 组织，请在门户中创建一个免费账户，并选择 **公司或组织**。

当前组织的名称位于门户侧边栏的底部，您可以点击它来选择另一个组织。从哪个组织进行关联取决于您关联的原因：

* **用于某个计划：** 拥有该计划或正在申请该计划的组织
* **用于发送用户配置文件 ID：** 创建您的用户配置文件的组织，如[在云平台上使用用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms)中所述
* **两者兼有，且来自两个组织：** 请询问您的客户团队应使用哪个组织

## 3. 输入账户的 ID

打开[您的已关联账户](https://portal.anthropic.com/linked-accounts)并点击 **Link account**（关联账户）。选择您的云，输入账户的 ID，然后点击 **下一步**：

* **AWS：** 12 位数的账户 ID。然后，回答 **Which kind of AWS account is this?**（这是哪种 AWS 账户？）
* **Google Cloud：** 项目 ID，而不是项目编号。
* **Microsoft Azure：** 订阅 ID 和目录（租户）ID。

门户会显示该账户需要运行的设置。

## 4. 授予验证访问权限

在您输入的账户中，完全按照门户显示的内容运行设置，因为验证会检查的正是该设置。该设置会向 Anthropic 授予以下访问权限：

* **AWS：** 一个名为 `AnthropicVerification` 的角色，其唯一权限是读取自身的定义
* **Google Cloud：** 对项目基本详细信息及其 IAM 策略的只读访问权限
* **Microsoft Azure：** 订阅上的 Reader 角色，可以查看其资源和设置，以及部分数据（例如日志）

如果您的云管理员是其他人，请将命令发送给他们。对于 AWS，点击 **Or use the AWS CLI**（或使用 AWS CLI）即可查看命令。对于 Azure，还需发送目录（租户）ID，并将第一条命令交给拥有 Microsoft Entra 角色（例如 Cloud Application Administrator）的人员。第二条命令由订阅所有者运行。

设置完成后，点击 **I’ve granted access**（我已授予访问权限）。从那时起，门户会保存此次尝试，但仅限于该浏览器。

## 5. 说明账户的用途

对于 AWS 账户或 Google Cloud 项目，门户可能会询问该账户的用途。某些访问级别仅适用于 **Internal use**（内部使用），并且您之后需要 Anthropic 支持才能更改该回答：

* **Internal use（内部使用）：** 为您或您的团队提供的助手、编码帮助或数据分析
* **Customer use（供客户使用）：** 供您企业外部人员使用的产品或服务，即使它是免费的，或者您的最终用户无法向模型发送提示

## 6. 验证关联

点击 **Verify**（验证）。当门户显示账户已关联时，请按照任何后续提示操作，然后点击 **Done**（完成）。

**Done** 会打开该账户的页面，其中的状态为 **Linked**（已关联）。门户按项目编号列出 Google Cloud 项目，而不是按您输入的项目 ID。对于任何其他状态或错误，请在[已关联云账户故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts/troubleshooting)中查找解决方法。

## 关联之后

关联之后可能还需要再做一件事：

* **对于 Cyber Verification Program，在 AWS 账户或 Google Cloud 项目上：** [为已关联账户开启计划访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts#turn-on-program-access)。
* **用于发送用户配置文件 ID：** 告诉您的客户团队您关联了哪些账户或项目。

## 移除访问权限或取消关联账户

您可以随时移除在第 4 步中授予的访问权限。门户中该账户的页面在 **How to revoke**（如何撤销）下说明了操作方法。账户会保持关联状态。对于 AWS 账户或 Google Cloud 项目，在您再次授予访问权限之前，您无法[刷新已关联的账户](https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts#refresh-a-linked-account)。

要取消关联账户或将其移动到另一个组织，请联系您的客户团队或 [Anthropic 支持](https://support.claude.com/en/articles/9015913-how-to-get-support)。

## 有关已关联云账户的更多信息

<CardGroup cols={2}>
  <Card title="已关联的云账户" icon="link" href="https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts">
    决定是否关联，并开启计划访问权限
  </Card>

  <Card title="已关联云账户故障排除" icon="wrench" href="https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts/troubleshooting">
    根据您在门户中看到的内容找到对应的解决方法
  </Card>
</CardGroup>
