---
title: 用户配置文件
url: https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles
description: 用户配置文件让 Anthropic 能够区分您各位客户的流量，而无需您披露身份识别信息。这样，限制或封禁就可以仅作用于某一个用户配置文件，而不是您的整个组织。
---

当您调用 Claude API 时，Anthropic 会将每个请求关联到您的组织。如果您的客户（"终端客户"）通过您的产品或平台使用 Claude（即使他们看不到 Claude 这个名称），他们的请求也会归入您的组织。例如，您可能运营一个供您应用的用户与之对话的支持聊天机器人，或者通过网关等方式向开发者转售 API 访问权限。如果没有"user profiles"（用户配置文件），某一位终端客户的使用可能会导致您的整个组织受到限制或封禁。

用户配置文件让 Anthropic 能够将每个终端客户的 API 流量与您自己的使用量以及您其他终端客户的流量区分开来。这样，限制或封禁就可以仅作用于某一个用户配置文件，而不是您的整个组织。您无需共享终端客户的身份识别信息即可创建或使用用户配置文件。如果只有您自己的公司使用 Claude，则不需要用户配置文件。

当您为终端客户创建用户配置文件时，Anthropic 会为该用户配置文件分配一个不透明的 ID，该 ID 不包含您提供的任何详细信息。您需要在为该终端客户发出的每个请求中发送此 ID。

您是否需要用户配置文件[取决于请求是为谁发出的](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/how-user-profiles-work#when-to-use-it)。

要设置用户配置文件，您需要执行以下操作：

1. [为每个终端客户创建用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests)，并在您为其发出的每个请求中发送该用户配置文件的 ID。
2. [检查您的终端客户请求是否携带用户配置文件 ID](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#check-your-traffic)。
3. 如果您在[某些模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)上的[promptable 服务](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings)中向终端客户提供"zero data retention"（零数据保留），即 ZDR，请接受涵盖其流量的条款。然后，检查哪些终端客户符合条件，并将您的流量拆分到不同的工作区中。您可以在完成其他步骤之前就开始此步骤。请参阅[向您的终端客户提供零数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention)。

如果您通过云平台使用 Claude，请从[在云平台上使用用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms)开始。如果您计划提供 ZDR，请先向您的客户团队询问是否可以提供。

## 选择您的路径

* [用户配置文件的工作原理](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/how-user-profiles-work)：如果您刚开始接触用户配置文件，或不确定是否需要它们。
* [创建用户配置文件并归属请求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests)：如果您负责编写创建用户配置文件并在每个请求中发送用户配置文件 ID 的代码。
* [检查哪些终端客户符合条件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility)：如果您向终端客户提供零数据保留（ZDR），并且需要检查其中哪些客户符合条件。
* [让终端客户申请零数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/end-customer-applications)：如果 Anthropic 告知您，您的终端客户需向 Anthropic 申请 ZDR，因此您无需自行检查他们。
* [向您的终端客户提供零数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention)：如果您向终端客户提供 ZDR，并且必须接受涵盖其流量的条款。
* [在云平台上使用用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms)：如果您通过云平台使用 Claude。
* [管理用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/manage-profiles)：如果某个终端客户的详细信息发生了变化，或者 Anthropic 限制或封禁了您的某个用户配置文件。
* [向终端客户发送 Verification Portal 链接](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles-verification-portal)：如果终端客户希望通过您的平台使用 Anthropic 计划（例如 Cyber Verification Program）。
* [向您的客户提供 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms)：如果您接受 Enterprise Frontier Safeguards（EFS）条款，并向终端客户提供 EFS。
