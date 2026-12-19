---
title: Promptable 与 non-promptable 服务的要求
url: https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/requirements
description: 每种服务可以为哪些终端客户提供服务、每种服务需要多少个用户配置文件，以及适用于两者的组织规则。
---

当您向自己的客户（"终端客户"）提供 [Enterprise Frontier Safeguards (EFS)](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview) 时，这些要求适用。其中大多数要求取决于服务是否为 promptable，如 [Promptable 与 non-promptable 服务](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings)中所述。对于 “zero data retention”（零数据保留），即 ZDR，请改为从[检查哪些终端客户符合条件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility)开始。

对于[云平台](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms)（包括 Claude Platform on AWS）上的 non-promptable 服务，请在创建任何用户配置文件之前，向您的客户团队确认适用哪些要求。[EFS 可用性](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#availability)说明了在您的平台上应从何处着手。

## 您可以服务的终端客户

对于每项服务，其分类决定了您可以使用 EFS 服务哪些终端客户：

* **Promptable：** 您只能服务[符合条件的终端客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#confirm-eligibility)。他们在您首次为其提供服务时必须符合条件。
* **Non-promptable：** 在 Claude Platform 上，您可以为该服务的所有终端客户提供服务。只有[自行存储其安全数据](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket)并[自行审查其 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases) 的终端客户必须符合条件。

您仍然可以按照 [Covered models](https://support.claude.com/en/articles/15425695-covered-models) 中的说明，以标准数据保留和人工审核的方式，为 promptable 服务的[其他终端客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#other-customers)提供服务。

## 用户配置文件

对于每项服务，其分类决定了您需要多少个[用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles)：

* **Promptable：** 为每个终端客户仅使用一个用户配置文件，或者[如果他们向自己的客户提供 Claude，则使用两个](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-who-serve-claude)。
* **Non-promptable：** 在 Claude Platform 上，[一个标记为 non-promptable 的用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-whole-application)可以涵盖该服务的所有终端客户，但[必须符合条件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/requirements#end-customers)的终端客户除外。请为其中每个终端客户分别创建一个用户配置文件。

对共享用户配置文件的[限制或封禁](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/how-user-profiles-work)将影响其涵盖的所有终端客户。请勿在共享用户配置文件下发送 promptable 服务的流量，即使同一产品同时包含这两种服务。

终端客户的用户配置文件不应更改。如果您需要更改，请勿在任意 30 天期间内更改超过一次。

[创建用户配置文件并归属请求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests)介绍了如何在每个请求中发送用户配置文件 ID。

## 组织

请使用外部组织为您的所有终端客户提供服务。请将其与您内部使用的组织分开。Promptable 与 non-promptable 服务可以共享该外部组织。

在以下情况下，请改为通过单独的项目或账户为您的终端客户提供服务。两种服务均可共享它：

* **Claude Models on Google Cloud (Google managed)：** 单独的项目
* **Amazon Bedrock：** 单独的账户

[在云平台上使用用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms)介绍了在这些情况下应在何处创建用户配置文件。

## 参考

<CardGroup cols={2}>
  <Card title="Promptable 与 non-promptable 服务的示例" icon="table" href="https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/examples">
    每种类型的典型服务。
  </Card>

  <Card title="使服务成为 non-promptable 的防护措施" icon="shield" href="https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/guardrails">
    强制执行 non-promptable 服务的限制。
  </Card>
</CardGroup>
