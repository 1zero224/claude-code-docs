---
title: Promptable 与 non-promptable 服务
url: https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings
description: 在使用 Enterprise Frontier Safeguards 或零数据保留为终端客户提供服务之前，先将服务分类为 promptable 或 non-promptable。
---

Promptable 服务允许您自己的客户（"终端客户"）向 Claude 提供开放式指令并获得开放式输出。Non-promptable 服务则可靠地限制指令、输出或两者。如果您在 Claude Platform 上通过一个编程助手和一项欺诈检查来提供 [Enterprise Frontier Safeguards (EFS)](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview)，这一区别将决定每项服务可以面向哪些客户。使用 EFS 时，promptable 的编程助手只能为[符合条件的终端客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#confirm-eligibility)提供服务，而 non-promptable 的欺诈检查也可以为其他客户提供服务。

## Promptable 服务何时会影响您

当您向自己的客户提供 EFS，或在[某些模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)上提供 “zero data retention”（零数据保留），即 ZDR 时，promptable 与 non-promptable 服务之间的区别就很重要，尤其是当您：

* 希望为不符合条件的终端客户提供服务
* 拥有一个以多种方式使用 Claude 的产品，例如摘要和聊天
* 计划更改终端客户可以输入或看到的内容

## Promptable 服务的工作原理

在 promptable 服务中，终端客户对 Claude 拥有接近通用 API 访问的权限，并自行决定 Claude 的用途。因此，在您首次使用 EFS 为每位终端客户提供服务时，该终端客户都必须[符合 EFS 的条件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#confirm-eligibility)。同样的规则也适用于 [ZDR 资格](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility)。您仍然可以按照 [Covered models](https://support.claude.com/en/articles/15425695-covered-models) 中所述，以标准的数据保留和人工审核为其他终端客户提供服务。

在 non-promptable 服务中，由您的产品决定 Claude 可以用于什么。哪些终端客户必须符合条件，取决于您提供的内容以及提供的位置：

* **Claude Platform 上的 EFS：** 您可以为该服务的所有终端客户提供服务。只有那些[自行存储安全数据](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket)并[自行审查 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases) 的终端客户必须符合条件。
* **云平台（包括 Claude Platform on AWS）上的 EFS：** 请先查看[每种服务类型的要求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/requirements)。
* **ZDR：** 请向您的 Anthropic 客户团队询问[资格检查如何适用](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#if-your-end-users-cant-prompt-the-model)。

![四项服务，以及每项服务是否限制发给 Claude 的指令、Claude 的输出或两者](https://platform.claude.com/docs/zh-CN/images/promptable-offerings-limits.svg)

在每项服务中，指令发给 Claude，输出返回。编程助手为 promptable：用户可以要求任何内容，并获得 Claude 编写的代码。另外三项服务为 non-promptable。会议摘要限制指令：由您编写指令，用户获得一份摘要。购物助手限制输出：用户用自己的话提问，只获得您的商品列表。欺诈检查两者都限制：用户进行购买，看到“已批准”或“已拒绝”。

服务的分类决定了您可以为哪些终端客户提供服务，以及您需要多少个[用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles)。[Promptable 与 non-promptable 服务的要求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/requirements)列出了 EFS 的规则。

## 对服务进行分类

请分别对产品中的每项服务进行分类。如果一个产品包含固定的摘要和开放式聊天，那么虽然摘要不是 promptable，但聊天是 promptable。

要确定一项服务是否为 promptable，请针对终端客户在该服务中可以执行的操作提出两个问题：

<Steps>
  <Step title="他们能否用自己的话告诉 Claude 要做什么？">
    * **是，指令是开放式的：** 他们可以输入自己的请求，即使您的产品添加了系统提示。
    * **否，指令是受限的：** 他们点击按钮、选择选项或提供内容，只有您编写指令。
  </Step>

  <Step title="他们能否要求什么就得到什么？">
    * **是，输出是开放式的：** 他们几乎可以让 Claude 生成任何内容，例如代码、文章或任何场景的视频。
    * **否，输出是受限的：** 他们只能得到您的产品允许的内容，例如您目录中的商品列表或有关他们自己预订的回答。
  </Step>
</Steps>

这两个答案决定了服务的分类：

* **两者都为是：** 该服务为 promptable。
* **其中一个或两个为否：** 该服务为 non-promptable。只有当您的产品强制执行该限制时，"否"才成立。

仅靠系统提示是不够的。您的产品需要[使服务成为 non-promptable 的防护措施](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/guardrails)。

如果终端客户可以用自己的话提问并按原样获得 Claude 的回答，那么即使助手只涵盖一个领域（例如法律研究），它仍然是 promptable。

如果您不确定，请在上线之前联系您的 Anthropic 客户团队。描述终端客户可以输入什么、他们看到什么，以及您如何强制执行限制。在获得答复之前，请将该服务视为 promptable。

## 注意事项

* **产品变更：** 在进行以下任何变更之前，请重新对服务进行分类：

  * 添加聊天框、自定义指令字段或 API
  * 在以前只显示您自己数据的地方显示 Claude 的输出
  * 允许用户通过提示来编辑或扩展结果
  * 接受新类型的内容，例如链接或文件上传

* **使用政策：** [使用政策](https://www.anthropic.com/legal/aup)适用于每一项服务，无论是否为 promptable。

## 参考

<CardGroup cols={2}>
  <Card title="Promptable 与 non-promptable 服务的示例" icon="table" href="https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/examples">
    每种类型的典型服务。
  </Card>

  <Card title="使服务成为 non-promptable 的防护措施" icon="shield" href="https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/guardrails">
    强制执行 non-promptable 服务的限制。
  </Card>
</CardGroup>

## 相关主题

<CardGroup cols={2}>
  <Card title="Promptable 与 non-promptable 服务的要求" icon="list" href="https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/requirements">
    每种分类的要求。
  </Card>
</CardGroup>
