---
title: 在 Claude Platform 上设置 Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console
description: 为 Claude Platform 工作区开启 Enterprise Frontier Safeguards，并选择其存储和密钥。
---

<Warning>
  Enterprise Frontier Safeguards 处于测试阶段。它依据您与 Anthropic 之间的协议提供，例如“仅限内部使用”条款、[商业服务条款](https://www.anthropic.com/legal/commercial-terms)和[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)。
</Warning>

您需要在 Claude Console 中设置 [Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview)（EFS）。EFS 适用于您开启它的[工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces)中发往每个模型的每个请求。要决定哪些工作区应使用它，请参阅[规划您的设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#plan-your-setup)。

设置分为五个部分：

1. 获取访问权限。
2. 添加云资源：您的存储桶和加密密钥。
3. 为工作区开启 EFS。
4. （可选）为新工作区设置策略。
5. 检查您的设置。

## 规划您的设置

请先规划您的设置，因为有些选择无法撤消。

首先，决定哪些[工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces)使用 Enterprise Frontier Safeguards。在 Claude Platform 上，EFS 涵盖[工作区中对每个模型的每个请求](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview#workspace-scope)。如需仅对部分流量使用 EFS，请使用单独的工作区。Default Workspace（默认工作区）无法使用 EFS。

### 让 PHI 远离 EFS

在 Claude Platform 上，接受条款仅会为不处理受保护健康信息（protected health information，PHI）的组织提供 EFS 访问权限。您与 Anthropic 签订的业务伙伴协议（Business Associate Agreement，BAA）不会改变这一点。

<Warning>
  EFS 不是[符合 HIPAA 条件的服务](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#hipaa-readiness)，不在您的"Business Associate Agreement"（业务伙伴协议），即 BAA 的涵盖范围内。请勿将"protected health information"（受保护的健康信息），即 PHI，发送到使用 EFS 的工作区。
</Warning>

在 [Verification Portal](https://portal.anthropic.com) 中，您需要确认哪些组织不处理 PHI。在该门户中创建或关联组织时通常包含此确认。Anthropic 会保留该确认的记录，这会产生三个影响：

* **PHI 不得进入整个组织。** 仅使用单独的工作区是不够的，因此请在不获得 EFS 的组织中运行这些工作负载。
* **该组织无法开启 [HIPAA 就绪](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#hipaa-readiness)。**
* **只有 [Anthropic 支持团队](https://support.claude.com/en/articles/9015913-how-to-get-support)可以删除该记录。** 删除该记录可能会终止该组织对 EFS 的访问权限，并导致其 API 请求失败。

### 如果您的公司已签订或需要签订 BAA

签订 BAA 后，您在何处运行 EFS 和包含 PHI 的工作负载取决于 [Legacy Zero Data Retention（ZDR）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/faq#glossary)。要查看您的 BAA 涵盖哪些内容，请参阅 [HIPAA 实施指南](https://trust.anthropic.com/resources)。

| 您的公司拥有 | 在何处运行 EFS | 在何处运行包含 PHI 的工作负载 |
| ----- | ----- | ----- |
| 您的 BAA 覆盖范围所依赖的 Legacy ZDR | 一个新组织 | 您的 Legacy ZDR 工作区，位于没有[不处理 PHI 记录](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#phi)的组织中 |
| 您的 BAA 覆盖范围不依赖的 Legacy ZDR | 一个新组织 | 一个已开启 HIPAA 就绪的单独组织 |
| 没有 Legacy ZDR | 任何工作区中都没有 PHI 的组织 | 一个已开启 HIPAA 就绪的单独组织 |

如果拥有 Legacy ZDR，请在接受条款之前，就新组织事宜联系您的 Anthropic 客户团队。

<Warning>
  如果拥有 BAA 和 Legacy ZDR，您当前的组织可能已经保存了 PHI，因此请不要让它产生不处理 PHI 的记录。不要将它的 PHI 问题回答为 **No**，不要从其他组织关联它，也不要申请该记录。
</Warning>

HIPAA 就绪需要与 Anthropic 签订 BAA。签订 BAA 后，EFS 目前在 Claude Models on Google Cloud (Google managed) 或 Amazon Bedrock 上不可用。如果您已经在这些平台上使用 EFS，请在开启 HIPAA 就绪之前咨询您的 Anthropic 客户团队。

### 检查您的其他选择

然后，查看哪些步骤可以撤消，以及每个步骤还会改变什么。只有[客户管理密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-managed-keys)是可选的。

| 步骤 | 能否撤消？ | 还会改变什么 |
| ----- | ----- | ----- |
| 为组织获取访问权限 | 无法自行撤消。如需移除您组织的访问权限，请联系您的 Anthropic 客户团队。 | 为您的组织开启 [Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api)。获取访问权限不会为任何工作区开启 EFS。 |
| [附加客户管理密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-managed-keys#attach-a-customer-managed-key) | 不能。此操作是永久性的。 | 可能会永久开启[访问透明度](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#check-access-transparency)。还会关闭部分功能。请参阅[附加密钥后的变化](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-coverage-claude-platform#turned-off-or-changed)。 |
| 使用[客户自有存储](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage) | 部分可以。您可以[更改或停止使用您的存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage-manage#change-or-stop-using-your-bucket)，但停止使用会使该工作区退出 EFS。 | 可能会永久开启访问透明度。需要关闭 Anthropic 的 [Human Review](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review)，因此必须由您组织中的人员审查 [Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases#where-cases-arrive)。请计划仅将该存储桶用于[一个 Anthropic 组织](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage#before-you-begin)。 |

最后，请回答以下问题：

<AccordionGroup>
  <Accordion title="我的存储桶应该放在哪里？费用是多少？">
    在开始之前，请选择存储桶所在的云账户和区域：

    * **Amazon S3：** 请参阅[创建并连接您的存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage#create-the-bucket-and-roles)和[受支持的 AWS 区域](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage#create-the-bucket)。Anthropic 建议使用 `us-east-1`。
    * **Google Cloud Storage：** 请参阅[存储桶及其项目的要求](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage#gcs-before-you-begin)和[受支持的区域](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage#supported-regions)。

    如果您的 AWS 组织使用资源控制策略（RCP）阻止外部账户，请尽早申请[为 Anthropic 的 AWS 账户设置例外](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage#if-an-aws-organization-policy-blocks-anthropic)。

    Anthropic 不对 EFS 收费，但您的云提供商会向您收取存储、读取、写入和密钥操作费用，以及任何适用的网络传输费用。Anthropic 从其自身的区域读写您的存储桶，这可能会影响您的网络传输费用。
  </Accordion>

  <Accordion title="我的团队中需要哪些人员参与？">
    要设置 EFS 并在之后审查 Safety Case，您需要以下人员：

    | 人员 | 职责 |
    | ----- | ----- |
    | 云管理员 | 针对 [Amazon S3](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage#create-the-bucket-and-roles) 或 [Google Cloud Storage](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage#gcs-create-the-bucket)，运行来自 Claude Console 的设置文件，以创建存储桶和密钥，并向 Anthropic 授予访问权限。 |
    | 组织管理员 | 在 Claude Console 中连接存储桶、为每个工作区开启 EFS，并附加任何密钥。 |
    | 您的审查人员 | [审查 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases)。 |
  </Accordion>
</AccordionGroup>

## 开始之前

要设置 Enterprise Frontier Safeguards，您需要满足以下条件：

* 在 Claude Console 中拥有组织管理员角色。

## 1. 获取访问权限

要在 Claude Platform 上获得访问权限，需由组织管理员为您的组织接受条款。接受条款还使组织管理员能够关闭 Anthropic Human Review。如果您的 Anthropic 客户团队已为您的组织提供了访问权限，请跳过本节。

<Warning>
  接受条款会为您的组织以及关联到您 [Verification Portal](https://portal.anthropic.com) 配置文件的任何其他符合资格的组织开启 Compliance API。
</Warning>

### 获取访问权限会带来哪些变化

只有符合条件的组织才能获得 Enterprise Frontier Safeguards。如果 Anthropic 尚未批准您的组织，请先[申请 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply)。以下限制适用：

* EFS 仅供您组织内部使用，除非 Anthropic 批准您的公司[向您的客户提供 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms)。
* 已开启 [HIPAA 就绪](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#hipaa-readiness)的组织无法获得 EFS。
* EFS 无法与某些 Anthropic 访问计划结合使用，因此请告知您的 Anthropic 客户团队或 [Anthropic 支持](https://support.claude.com/en/articles/9015913-how-to-get-support)，您的组织使用了哪些计划。您可以将其与 [Cyber Verification Program](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/cyber-verification-program) 结合使用。

接受条款所改变的不仅仅是您计划使用的工作区。请在接受之前阅读以下主要变化：

<AccordionGroup>
  <Accordion title="访问透明度一旦开启，您将无法关闭它">
    [Access Transparency（访问透明度）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#check-access-transparency)会记录 Anthropic 人员对[访问透明度所涵盖数据](https://platform.claude.com/docs/zh-CN/manage-claude/access-transparency#what-access-transparency-covers)的访问。它何时开启取决于您在何处使用 Claude：

    * **Claude Platform 或 Claude Models on Google Cloud (Anthropic managed)：** 它每次针对一个工作区开启，即在您为该工作区开启 EFS、附加客户管理密钥或关闭 Anthropic Human Review 时开启。
    * **Claude Platform on AWS：** 它每次针对一个工作区开启，即在您为该工作区开启 EFS 或为其附加客户管理密钥时开启。
    * **以上任一平台，如果您向客户提供 EFS：** [不同的访问透明度规则](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#when-it-turns-on)仅适用于承载您客户流量的组织，并且仅在 Anthropic 设置好该组织之后适用。

    要了解您的哪些组织和工作区开启了访问透明度，请询问您的 Anthropic 客户团队。
  </Accordion>

  <Accordion title="Compliance API 将开启并开始记录活动">
    在具有 Enterprise Frontier Safeguards 的 Claude Console 组织中，您无法自行关闭 Compliance API。在您接受条款后关联到您的 [Verification Portal](https://portal.anthropic.com) 配置文件的组织也可能会开启 Compliance API。

    如果某个 Claude Console 组织有[父组织](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#which-key-do-you-need)，Compliance API 不会扩展到该父组织或其下的其他组织。要了解哪个密钥可以读取该组织的活动，请参阅[具有 Enterprise Frontier Safeguards 的关联 Claude Console 组织](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#linked-organizations-with-efs)。
  </Accordion>

  <Accordion title="Anthropic 可能会将数据复制到您的存储中">
    获得访问权限还意味着，配置为保留数据的工作区（无论是保留在 Anthropic 管理的存储中还是您自己的存储桶中）可能会保留您的 API 请求和响应的副本。只有当您连接 **Safety Case and Transcript storage**，或者当 Anthropic [将某份副本标记供您审查](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases)时，您的团队才能读取该副本。之后重新配置工作区或组织设置不会删除已保留的副本。
  </Accordion>
</AccordionGroup>

### 为计划要求做好准备

在您接受条款之前，Verification Portal 可能会要求您确认您的公司将满足以下要求：

* 在 48 小时内响应 Anthropic 的警报，并在 7 天内反馈结果。
* 使用防网络钓鱼的多重身份验证。
* 在 2 周内使用工作区分隔流量。对于 [**Customer use**](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps)，还需使用[用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles)分隔流量。

要确认某项要求涵盖哪些内容，请在接受之前咨询您的 Anthropic 客户团队或[联系支持团队](https://support.claude.com/en/articles/9015913-how-to-get-support)。

### 接受条款

Verification Portal 可能会询问您的公司如何使用您的组织以及与其关联的其他组织，以及每个组织是否[处理 PHI](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#phi)。它会在您接受条款之前询问。您关于用途的回答可能会立即生效：

* **Internal use（内部使用）：** 只有您的团队使用 Claude，例如用于编码帮助。
* **Customer use（供客户使用）：** 您企业以外的人员使用您的产品或服务，即使该产品或服务是免费的，或者您的最终用户无法向模型发送提示。切换到 **Customer use** 会终止仅限内部使用的访问权限，并可能阻止某些请求。

<Warning>
  您无法自行从 **Customer use** 切换回 **Internal use**，也无法删除某个组织不处理 PHI 的记录。请[联系支持团队](https://support.claude.com/en/articles/9015913-how-to-get-support)。
</Warning>

如果一个组织同时有这两种用途，请选择 **Customer use**。该门户可以为您创建或关联一个单独的 **Internal use** 组织。无论采用哪种方式，它都会将这两个组织关联起来，并且该关联无法撤消。然后，将内部流量迁移到该 **Internal use** 组织。

要接受条款，请前往 Claude Console 中的[计划](https://platform.claude.com/settings/programs)页面，并在 **Enterprise Frontier Safeguards** 卡片上点击**接受条款**。如果您在那里看不到**接受条款**，请登录 [Verification Portal](https://portal.anthropic.com)，选择您的组织，然后点击**接受条款**。

如果您的组织已获得访问权限，[计划](https://platform.claude.com/settings/programs)页面会显示 **Enterprise Frontier Safeguards** 以及**配置**按钮。

某些情况需要额外的步骤：

* 如果门户的 **Enterprise Frontier Safeguards** 卡片显示**应用**，请前往[申请 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply)。
* 如果该卡片显示 **View**，说明您的公司已经申请过，请参阅该页面上的[等待审核结果](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply#wait-for-the-decision)。
* 如果某个关联组织不处理 PHI 但没有 EFS 的访问权限，请点击门户 **Enterprise Frontier Safeguards** 页面末尾的 **Change**，然后回答 PHI 问题。如果您看不到 **Change** 或该问题，请咨询您的客户团队。如果您拥有 BAA 和 Legacy ZDR，请先阅读[如果您的公司已签订或需要签订 BAA](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#baa)。
* 某些从 **Internal use** 到 **Customer use** 的切换由支持团队处理。这类情况包括所属公司已接受条款的组织，以及拥有 [Cyber Verification Program](https://support.claude.com/en/articles/14604842) 访问权限或任何形式的[零数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention)的组织。
* 如果您无法登录该门户，或者以上情况都无法解释您为何没有访问权限，请咨询您的 Anthropic 客户团队或[联系支持团队](https://support.claude.com/en/articles/9015913-how-to-get-support)。

## 2. 添加云资源

要使用 Enterprise Frontier Safeguards，您需要自己的存储桶。您自己的加密密钥是可选的。如果没有，工作区将使用 Anthropic 管理的密钥。要添加您的存储桶、密钥，请在 Claude Console 中前往[数据保留](https://platform.claude.com/data-controls/retention)页面，然后在页面顶部选择**组织**。

要使用您自己的密钥，请在您自己的密钥管理服务中创建[客户管理密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-managed-keys)，然后在**加密密钥**下向 Anthropic 注册该密钥。

要为[客户自有存储](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage)设置您的存储桶，请按照适用于您的云提供商的步骤操作：

* **Amazon S3：** 按照[在 Amazon S3 上设置客户自有存储](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage#amazon-s3)操作，直至完成[创建并连接您的存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage#create-the-bucket-and-roles)。
* **Google Cloud Storage：** 按照[在 Google Cloud Storage 上设置客户自有存储](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage#google-cloud-storage)操作，直至完成[创建并测试存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage#gcs-create-the-bucket)。

**Test setup** 通过后，工作区即可使用您的存储桶。

## 3. 为工作区开启 EFS

要为工作区开启 Enterprise Frontier Safeguards，请在 Claude Console 中前往[数据保留](https://platform.claude.com/data-controls/retention)页面。首先为该工作区选择 **Enterprise Frontier Safeguards**，然后选择您的存储，再选择您自己的密钥（如果需要），然后保存。

使用 EFS 时，Anthropic Human Review 始终处于关闭状态，因此您的组织将负责审查 Anthropic 发送给您的所有 [Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases)。保存时，Claude Console 会为该工作区关闭 [Anthropic Human Review](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review)。

请确定您团队中由谁来审查 Safety Case。要了解 Safety Case 如何到达您的团队，请参阅[获取 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases#prepare)。

部分已获得 EFS 访问权限的组织还需要再完成一个步骤。如果您的组织与 Anthropic 同时签订了 [Legacy Zero Data Retention (ZDR)](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/faq#glossary)（旧版零数据保留）安排和 Business Associate Agreement (BAA)（业务伙伴协议），则适用此步骤。每次您为工作区开启 EFS 时，Claude Console 都会显示一个关于受保护健康信息的必选复选框。

<Steps>
  <Step title="选择 Enterprise Frontier Safeguards">
    要在创建工作区时选择 **Enterprise Frontier Safeguards** 卡片，请先阅读本部分的其余内容。然后，在[工作区](https://platform.claude.com/settings/workspaces)页面上创建该工作区，并选择 **Enterprise Frontier Safeguards**、您的存储以及您的密钥（如果使用）。然后，前往[检查您的设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#check-your-setup)。

    如果您在创建工作区时无法选择您的存储桶，请检查它是否已通过 **Test setup**。如果这无济于事，或者 Claude Console 未能完成工作区的创建，请联系您的 Anthropic 客户团队。

    要为已有的工作区选择该卡片，请在[数据保留](https://platform.claude.com/data-controls/retention)页面顶部从**组织**切换到该工作区。您无法为 Default Workspace（默认工作区）选择 **Enterprise Frontier Safeguards**。

    如果该工作区处理 PHI，请不要将其迁移到 EFS。请参阅[让 PHI 远离 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#phi)。

    否则，选择 **Enterprise Frontier Safeguards** 卡片。如果 Claude Console 将该卡片标记为 **Ineligible**，该标记的工具提示会说明原因以及您该怎么做。
  </Step>

  <Step title="选择您的存储">
    <Warning>
      在[您选择的存储桶生效](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage#how-long-changes-take)之前，即使来自新工作区，并且即使您的组织有 Legacy Zero Data Retention（ZDR）安排，密封的安全数据也可能会进入 Anthropic 管理的存储。在第一个新对象出现在您存储桶中的 `slab/` 或 `safeguards-data/slab/` 下之后满 10 分钟之前，请仅向此工作区发送不含敏感数据的测试请求。
    </Warning>

    一个例外是处于 **Legacy ZDR** 状态、并在此步骤中首次获得存储桶的现有工作区。在您选择的存储桶生效之前，Anthropic 对该工作区数据的保留不会超过 Legacy ZDR 下的保留范围。

    在 **Sealed Safety Data storage** 下选择您的存储桶。没有存储桶，Claude Console 就无法创建使用 **Enterprise Frontier Safeguards** 的工作区。您也可以选择现在或稍后在 **Safety Case and Transcript storage** 下选择该存储桶。工作区有两项存储设置：

    * **Sealed Safety Data storage：** 设置 Anthropic 发送[密封的安全数据](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-owned-storage#what-is-stored)（即以 Anthropic 格式加密的提示、响应和模型推理）的位置。即使在您自己的存储桶中，您的团队也无法读取密封的安全数据。
    * **Safety Case and Transcript storage：** 设置 Anthropic 发送对话记录和 Safety Case 以供您的团队读取的位置。要在您的存储桶中接收它们，请参阅[您存储桶中的对话记录和 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage#case-and-transcript-bucket)。

    如果您将 **Safety Case and Transcript storage** 保留为 **Not copied to your storage**，只有在您的组织拥有 [Safety Cases API 的访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access)时，您的团队才能获取 Safety Case。

    一旦有工作区使用您的存储桶，该存储桶就会与此组织关联。请将这种关联视为永久性的。对于 Google Cloud Storage 存储桶，请在保存之前同时阅读[在工作区中使用您的 Cloud Storage 存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage#gcs-use-your-bucket-in-a-workspace)。

    <Warning>
      在发送请求之前，请确认 Compliance API 已开启，并保持其开启。在其关闭期间发送的请求没有对话记录，因此您的团队之后无法审查这些请求。要找到该设置，请参阅[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api)。
    </Warning>
  </Step>

  <Step title="附加客户管理密钥">
    要使用您自己的密钥加密数据，请在**加密密钥**下选择该密钥。在您[创建并注册密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-managed-keys#attach-a-customer-managed-key)后，即可选择它。附加密钥是永久性的，因此请在保存之前阅读[客户管理密钥的限制](https://platform.claude.com/docs/zh-CN/manage-claude/cmek#what-you-commit-to)。

    对于已在处理流量的工作区，密钥在您保存后最多可能需要一天才能生效。

    密钥还会关闭某些功能。请参阅[使用密钥后会发生哪些变化](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-coverage-claude-platform#turned-off-or-changed)。
  </Step>
</Steps>

## 4. 为新工作区设置策略

您可以（可选）设置一项组织范围的策略，使新工作区使用 EFS 控制措施。通过策略，您可以为新工作区选定设置。您可以要求 [Anthropic Human Review](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review) 处于开启或关闭状态（在 **Who reviews flagged cases?** 下），要求使用客户自有存储或客户管理密钥，或指定特定的存储桶或密钥。

请先[注册密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#add-cloud-resources)或[添加存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage)，再设置相应要求，否则任何人都无法创建保留密封的安全数据的工作区。

要设置或更改该策略，请在 Claude Console 中[数据保留](https://platform.claude.com/data-controls/retention)页面的顶部选择**组织**，然后找到 **Policy for new workspaces**。

该策略适用于新工作区，不会更改已存在的工作区。要更改现有工作区，请参阅[为工作区开启 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#turn-on-efs-for-a-workspace)。如果创建或更改工作区的请求违反该策略，Anthropic 会拒绝该请求。

## 5. 检查您的设置

向该工作区发送不含敏感数据的测试请求。在[您选择的存储桶生效](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage#how-long-changes-take)后，新对象会出现在您在 **Sealed Safety Data storage** 下选择的存储桶中的 `slab/` 或 `safeguards-data/slab/` 下。在第一个新对象出现后，请等待 10 分钟再发送真实流量。如果已有其他工作区向此存储桶发送数据，新对象并不能表明此更改已生效，因此请在发送真实流量之前询问您的 Anthropic 客户团队。

## 检查谁在访问您的存储桶和密钥

要查看谁在访问您的 Amazon S3 存储桶和您的客户管理密钥，请检查您自己的日志。如果您发现其他调用方，请联系您的 Anthropic 客户团队。

* **Amazon S3 存储桶：** 在 `us-east-2` 中打开 AWS CloudTrail 的 **Event history**，即使您的存储桶位于其他区域也是如此。每个针对您的设置所创建的 IAM 角色的 `AssumeRole` 调用都应来自您的设置文件中指定的 Anthropic AWS 账户。Claude Console 的设置文件指定的账户为 `804820989669`。要同时记录对象的读取、写入和删除操作，请参阅[Anthropic 在 AWS CloudTrail 中的调用](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage-manage#cloudtrail)。
* **客户管理密钥：** 在[您的密钥生效](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-how-it-works#when-your-key-takes-effect)后，您密钥的审计日志会显示来自 Anthropic 的调用，但并非每个请求都有一条。您团队之外的每个调用都应来自[您密钥所用服务的设置页面](https://platform.claude.com/docs/zh-CN/manage-claude/cmek#set-it-up)中指定的身份。在 AWS CloudTrail 中，该身份显示 `userIdentity.accountId` `915198916910`，以及以 `:anthropic-cmek` 结尾的 `userIdentity.principalId`。

## 后续步骤

<CardGroup cols={2}>
  <Card title="审查 Safety Case" icon="file" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases">
    接收、调查并响应 Anthropic 发送的 Safety Case。
  </Card>

  <Card title="如果您的密钥停止工作" icon="lock" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-managed-keys#if-your-key-stops-working">
    请求会发生什么，以及您该怎么做。
  </Card>

  <Card title="如果您的存储桶停止工作" icon="database" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage-manage#if-your-bucket-stops-working">
    您的数据会发生什么，以及如何恢复正常运行。
  </Card>

  <Card title="更改或停止使用您的存储桶" icon="sliders" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage-manage#change-or-stop-using-your-bucket">
    迁移到新的存储桶，或让工作区停用 EFS。
  </Card>
</CardGroup>
