---
title: 向您的终端客户提供零数据保留
url: https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention
description: 接受条款，检查哪些终端客户符合条件，并将流量拆分到不同的工作区，以便您向他们提供零数据保留（ZDR）。
---

某些公司可以在[某些模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)上向其客户（"终端客户"）提供[零数据保留（ZDR）](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope)。要在[promptable 服务](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings)中提供 ZDR，您必须接受条款，并检查哪些终端客户符合条件。

<Where cloud="claude" label="Claude Platform">

在 Claude Platform 上，ZDR 适用于工作区。有关步骤，请参阅[为您的终端客户设置 ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention#set-up-zdr)。

</Where>

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

在 Claude Platform on AWS and Claude Models on Google Cloud (Anthropic managed) 上，ZDR 适用于工作区。有关步骤，请参阅[为您的终端客户设置 ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention#set-up-zdr)。

</Where>

<Where cloud="aws_bedrock" label="Amazon Bedrock">

在 Amazon Bedrock 上，ZDR 适用于整个 AWS 账户。有关步骤，请参阅[为您的终端客户设置 ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention#set-up-zdr)。

</Where>

<Where cloud="google_vertex_ai" label="Claude Models on Google Cloud (Google managed)">

在 Claude Models on Google Cloud (Google managed) 上，ZDR 可以涵盖整个 Google Cloud 项目。有关步骤，请参阅[为您的终端客户设置 ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention#set-up-zdr)。

</Where>

如果 Anthropic 告知您，您的终端客户需直接向 Anthropic 申请，请改为按照[让终端客户申请零数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/end-customer-applications)进行操作。

在您以 ZDR 方式在这些模型上为终端客户提供服务之前，请完成本页中的步骤。如果 Anthropic 为特定模型给出了更晚的日期，请改为最迟在该日期针对该模型完成这些步骤。您可能需要在该日期之前接受条款。

## 何时提供 ZDR

当您在[需要数据保留的模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)上运行符合条件的终端客户的请求时，请向他们提供 ZDR。要了解您的公司是否可以提供 ZDR，请从[为您的终端客户设置 ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention#set-up-zdr)开始。

如果使用您产品的人员无法引导模型或向模型发送提示，请先[检查您是否需要这些条款](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#if-your-end-users-cant-prompt-the-model)。

## 提供 ZDR 的工作原理

在您的条款所涵盖的模型上，仅向符合条件的企业客户提供 ZDR。并非所有终端客户都符合条件，拥有用户配置文件并不会使他们符合条件。

对于这些模型，您需要[将请求分为两组](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic)，例如为每组各使用一个工作区：

| 终端客户 | 其请求的数据保留 |
| ----- | ----- |
| 符合条件 | ZDR |
| 不符合条件 | 标准 |

如果终端客户向其自己的客户提供 Claude，则只有其内部使用可以获得 ZDR。

## 开始之前

要提供 ZDR，您需要以下各项。您可以在完成前两项设置之前获取条款。

* **一个用于终端客户流量的组织：** 要了解您自己的使用量是否需要单独的组织，请参阅[分隔符合条件的流量](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic)。
* **请求中的用户配置文件 ID：** 在为您向其提供 ZDR 的终端客户发出的请求中发送用户配置文件 ID。为此，请[创建用户配置文件并归属请求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests)，然后[检查您的流量](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#check-your-traffic)。在云平台上，请查看[需要先关联什么](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms)。
* **一位可以接受条款的管理员：** 了解[谁可以接受条款](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#accept-the-terms)以及如何打开 Verification Portal。

## 为您的终端客户设置 ZDR

<Where cloud="claude aws gcp google_vertex_ai" label="Claude Platform or Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed) or Claude Models on Google Cloud (Google managed)">

请按照以下步骤接受条款、标记符合条件的终端客户，并将其流量迁移到启用 ZDR 的工作区：

<Steps>
  <Step title="获取条款">
    如果您之前接受过 ZDR 条款，请询问您的客户团队是否需要接受新条款。然后，在 [Verification Portal](https://portal.anthropic.com/programs/platform-terms) 的 **Platform Zero Data Retention terms** 下查找涵盖您终端客户流量的条款。对于使用 Claude Models on Google Cloud (Anthropic managed) 或 Claude Platform on AWS 的组织，请[从 Claude Console 打开该门户](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#accept-the-terms)。

    如果门户中没有显示这些条款，请向您的客户团队询问您是否可以提供 ZDR、适用哪些条款以及如何接受这些条款。如果您没有客户团队，请询问 [Anthropic 销售团队](https://claude.com/contact-sales)。

    在任何云平台上，请在接受之前联系您的 Anthropic 客户团队，因为他们可能需要设置访问权限。在他们确认之前，请勿假定该平台上已开启 ZDR。在 Amazon Bedrock、Claude Models on Google Cloud (Google managed) 和 Microsoft Foundry 上，ZDR 可以涵盖整个账户、项目或订阅。
  </Step>

  <Step title="接受条款">
    <Warning>
      对于 [Legacy ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope)，在门户中接受条款会开启对您的条款所涵盖模型的 ZDR 访问权限。访问权限涵盖为您的终端客户提供服务的组织中每个未启用 30 天保留的工作区。在接受之前，请阅读[分隔符合条件的流量](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic)。
    </Warning>

    在 Claude Models on Google Cloud (Google managed) 上，接受条款还可能为整个关联项目启用 ZDR：请参阅[将 Google Cloud 项目排除在 ZDR 之外](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#keep-zdr-off-a-google-cloud-project)。

    请让管理员在[每个需要这些条款的组织](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#accept-the-terms)中接受条款。
  </Step>

  <Step title="检查资格并迁移流量">
    按照[检查哪些终端客户符合条件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility)来检查资格、标记符合条件的终端客户并迁移其流量。

    在访问权限开启，并且您已记录该客户符合条件、已对其进行标记，并已迁移其流量之前，请勿告知终端客户 ZDR 适用于他们。
  </Step>
</Steps>

</Where>

<Where cloud="aws_bedrock" label="Amazon Bedrock">

为每个为您的终端客户提供服务的 AWS 账户设置 ZDR。

如果 Anthropic 告知您，您的终端客户需直接向 Anthropic 申请，则他们只有在 Anthropic 批准后才符合条件。请不要自行检查资格，而是[向每个终端客户发送注册链接并检查批准情况](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/end-customer-applications#create-user-profiles)。

如果您已经接受了 Verification Portal 中显示的条款版本，则无需再次接受。AWS 也可能已经为您的某些账户开启了 ZDR。请询问您的 Anthropic 客户团队哪些账户已开启：

* **已开启 ZDR 的账户：** 您无需选择加入。[检查哪些终端客户符合条件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility)，并将所有其他流量迁移到未开启 ZDR 的账户。然后，继续执行**检查模型并设置保留模式**。
* **其他账户：** 从**在 AWS 中请求访问权限**开始，即使您已经在 Verification Portal 中关联了该账户。

开始之前，请执行以下操作：

* **询问您的 Anthropic 客户团队：** 告诉他们您计划使用哪些 AWS 账户，以及其中哪些账户提供 Claude Fable 服务。如果有账户提供该服务，请在为其选择加入之前等待他们的答复。询问您是否可以提供 ZDR，以及您之前接受的条款是否涵盖这一点。
* **选择 AWS 账户：** 在您为某个账户选择加入后，ZDR 会涵盖该账户发送到 AWS 计划中模型的所有内容。该计划可能不包括您的条款所涵盖的每个模型。您将在**检查模型并设置保留模式**中进行检查。对于不符合条件的终端客户以及您公司自己的使用量，请[使用另一个账户](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic)，并且不要在此处为该账户选择加入。如果某个账户已在使用 [Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock) 为终端客户提供服务，请为 ZDR 选择另一个账户。
* **如果您没有组织，请创建一个：** 如果您的公司仅通过 Amazon Bedrock 使用 Claude，则可能没有 Anthropic 组织。在这种情况下，请让管理员在请求访问权限之前在 [Verification Portal](https://portal.anthropic.com) 中创建一个免费账户。管理员选择 **Company or organization**。之后，您将在该组织中创建用户配置文件。
* **选择 Anthropic 组织：** 使用 Claude API 上保存您的用户配置文件的组织，因为您无法自行取消关联 AWS 账户。如果您的用户配置文件位于 Claude Platform on AWS 上，请询问您的 Anthropic 客户团队如何获得 ZDR。
* **检查 Legacy ZDR：** 如果该组织具有 [Legacy ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope)，并且还在 Claude Platform 上为终端客户提供服务，则接受条款也会在那里开启 ZDR。它会涵盖每个未启用 30 天保留的工作区。请先[分隔该流量](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic)。
* **让管理员做好准备：** 在 AWS 打开 Verification Portal 后，[可以接受条款的管理员](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#accept-the-terms)有 10 分钟时间在该浏览器中关联账户。如果管理员是其他人，请在第一步中使用 AWS CLI。它会为您提供一个可发送给管理员的链接。

<Steps>
  <Step title="在 AWS 中请求访问权限">
    在管理员准备就绪后，为每个账户执行一次此操作，而不是在每个区域中执行。如果管理员是其他人、控制台不允许您请求访问权限，或者您有许多账户，请使用 AWS CLI。

    <Tabs>
      <Tab title="Amazon Bedrock 控制台">
        登录您正在设置的 AWS 账户。在 Amazon Bedrock 控制台中，打开 [**Trusted access programs**](https://us-east-1.console.aws.amazon.com/bedrock-runtime/trusted-access-programs)，然后：

        1. 在 **Zero Data Retention for Platforms** 卡片上，点击 **Request access**。
        2. 点击 **Generate token**，复制申请令牌，然后点击 **Continue to Anthropic**。AWS 会打开 Anthropic Verification Portal。
        3. 当门户要求提供申请令牌时，粘贴该令牌并点击 **Continue**。

        如果该页面未显示此计划或 **Request access** 按钮，请使用 AWS CLI。
      </Tab>

      <Tab title="AWS CLI">
        您需要 AWS CLI 2.42.0 或更高版本。您还需要该账户中可以运行以下命令的角色。该角色必须具有 `sts:GetWebIdentityToken` 和 `sts:TagGetWebIdentityToken` 权限。您的 AWS 会话必须至少还剩一小时，因此请使用允许会话时长超过一小时的角色。有关详细信息，请参阅 [AWS 的可信访问计划指南](https://docs.aws.amazon.com/bedrock/latest/userguide/trusted-access-programs.html)。

        1. 在账户中开启出站身份联合，这使 AWS 能够向 Anthropic 确认该账户属于您。如果 AWS 返回 `FeatureEnabled` 错误，则表示该功能已开启。

           ```bash
           aws iam enable-outbound-web-identity-federation
           ```

        2. 请求访问权限。响应中包含一个 `applicationToken`。如果 AWS 返回 `ResourceNotFoundException`，则表示它未向此账户提供该计划。请将 AWS 账户 ID 发送给您的 Anthropic 客户团队。

           ```bash
           aws bedrock start-trusted-access-program-account-application \
             --program-identifier anthropic-zdr-platform \
             --region us-east-1
           ```

        3. 将该令牌放入此链接中，并以机密方式将链接发送给管理员。该链接在一小时内有效。同时发送 AWS 账户 ID、要登录的组织以及下一步中的说明。

           ```text wrap
           https://portal.anthropic.com/partner-login/aws#applicationToken=<application token>
           ```
      </Tab>
    </Tabs>
  </Step>

  <Step title="关联账户并接受条款">
    Verification Portal 打开后，管理员需在 10 分钟内执行以下操作：

    1. 登录您选择的组织，即使浏览器已处于登录状态。
    2. 关联 AWS 账户，即使该账户已关联到此组织。如果门户询问该账户的用途，请选择 **Customer use**。
    3. 接受 **Platform Zero Data Retention terms**。如果您的公司已经接受了这些条款，则关联账户即可。

    如果出现问题，请查找您的情况：

    * **10 分钟已用完：** 再次在 AWS 中请求访问权限。
    * **该账户已关联到另一个组织：** 如果该组织保存着您的用户配置文件，请再次在 AWS 中请求访问权限并登录该组织。否则，请联系您的 Anthropic 客户团队。
    * **门户未显示这些条款：** 请联系您的 Anthropic 客户团队。
  </Step>

  <Step title="检查并标记您的终端客户">
    按照[检查哪些终端客户符合条件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility)获取列表并标记每个符合条件的终端客户。然后，将其他所有人的流量迁出该账户。
  </Step>

  <Step title="选择加入">
    仅在所有不符合条件的流量都已离开该账户后再选择加入。首先，等待 Anthropic 批准该 AWS 账户。此批准针对的是您的 AWS 账户，与您的终端客户无关。在您接受条款后，可能需要几分钟才能生效。如果超过一小时，请联系您的 Anthropic 客户团队。

    <Tabs>
      <Tab title="Amazon Bedrock 控制台">
        在同一 AWS 账户中，返回 [**Trusted access programs**](https://us-east-1.console.aws.amazon.com/bedrock-runtime/trusted-access-programs)。Anthropic 批准该账户后，卡片会显示 **Opt in**。点击它，然后再次点击 **Opt in** 进行确认。如果该页面未显示该按钮，请使用 AWS CLI。
      </Tab>

      <Tab title="AWS CLI">
        1. 检查状态是否为 `eligible`：

           ```bash
           aws bedrock get-trusted-access-program \
             --program-identifier anthropic-zdr-platform \
             --region us-east-1
           ```

        2. 选择加入。当状态为 `enabled` 时，表示该账户已选择加入：

           ```bash
           aws bedrock put-trusted-access-program-account-enrollment \
             --program-identifier anthropic-zdr-platform \
             --opt-in enabled \
             --region us-east-1
           ```
      </Tab>
    </Tabs>
  </Step>

  <Step title="检查模型并设置保留模式">
    在您使用的每个 AWS 区域中执行此操作，并且仅在已开启 ZDR 的账户中执行。如果您为 [Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock) 设置了该账户或某个项目，请在更改其模式之前询问您的 Anthropic 客户团队。

    在此步骤中，您将账户的保留模式设置为 `none`，以便 Amazon Bedrock 阻止任何会存储请求或响应的模型。请先检查您的模型：

    * **如果该账户或项目提供 Claude Fable 服务：** 请勿更改模式，因为 `none` 可能会阻止 Claude Fable。请改为联系您的 Anthropic 客户团队。

    * **对于您使用的其他每个模型：** 发送 [AWS 数据保留指南](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)中"Check a model’s effective mode and allowed modes"下的请求。只有 `bedrock-mantle` 端点具有此请求。

      * 如果 `allowed_modes` 包含 `none`，您的账户可以在 ZDR 下使用该模型。如果不包含，请勿更改模式，并联系您的 Anthropic 客户团队。
      * 如果该请求找不到该模型，Amazon Bedrock 可能仅在 `bedrock-runtime` 端点上提供该模型。您将在设置模式后对其进行测试。

    然后，设置模式：

    1. 记下当前模式，以便您可以重新设置它。在 `bedrock-runtime` 上，以下命令会显示当前模式：

       ```bash
       aws bedrock get-account-data-retention --region us-east-1
       ```

    2. 将模式设置为 `none`。每个端点都有自己的设置：

       * **`bedrock-runtime`：**

         ```bash
         aws bedrock put-account-data-retention --mode none --region us-east-1
         ```

       * **`bedrock-mantle`：** 发送同一指南中"Set account-wide data retention in a specific Region"下的请求，模式为 `none`。您在项目上设置的模式会覆盖账户的模式，因此请更改每个具有自己模式的项目。

    3. 向检查未找到的每个模型发送测试请求。如果 Amazon Bedrock 作出响应，则您的账户可以在 ZDR 下使用该模型。如果它返回有关保留模式的 `ValidationException`，请重新设置之前的模式并联系您的 Anthropic 客户团队。
  </Step>

  <Step title="确认访问权限并发送流量">
    请您的 Anthropic 客户团队确认 ZDR 已开启。然后，将符合条件的终端客户的流量迁移到该账户，并在每个请求中附带其[请求体中的用户配置文件 ID](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#send-the-id-on-amazon-bedrock)。在此之前，请勿告知终端客户 ZDR 适用于他们。
  </Step>
</Steps>

</Where>

## 注意事项

请牢记以下关于用户配置文件的要点：

* **ZDR 不涵盖哪些内容：** ZDR 不涵盖用户配置文件本身。有关 Anthropic 如何使用用户配置文件，请参阅[用户配置文件包含的内容以及 Anthropic 如何使用它](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/how-user-profiles-work#what-a-profile-contains-and-how-anthropic-uses-it)。
* **哪些操作无需这些条款：** 您无需这些条款即可创建用户配置文件并发送其 ID。
* **不符合条件的终端客户：** 要了解他们的请求是否需要用户配置文件 ID，请参阅[何时使用用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/how-user-profiles-work#when-to-use-it)。

## 相关主题

<CardGroup cols={2}>
  <Card title="检查哪些终端客户符合条件" href="https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility">
    检查资格、分隔流量并标记符合条件的终端客户。
  </Card>

  <Card title="在云平台上使用用户配置文件" href="https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms">
    了解在何处创建用户配置文件、需要关联什么以及 ID 放在何处。
  </Card>
</CardGroup>
