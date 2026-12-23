---
title: 用户配置文件的工作原理
url: https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/how-user-profiles-work
description: 用户配置文件让 Anthropic 能够将您客户的流量与您的流量区分开来，也能将不同客户的流量彼此区分开来，且无需任何身份识别信息。了解您何时需要用户配置文件。
---

“User profile”（用户配置文件）让 Anthropic 能够将某位客户的请求与您的请求以及其他客户的请求区分开来，无论该客户是个人还是公司。当您的客户（"终端客户"）通过您的产品或平台使用 Claude 时，这一点很重要，因为他们的请求会归入您的组织。为每位终端客户创建一个用户配置文件后，安全限制或封禁就可以仅作用于一个用户配置文件，而不是您的整个组织。创建和使用用户配置文件不需要终端客户的身份识别信息。

## 工作原理

假设您的平台通过您的组织为两家公司提供服务。您为每家公司创建一个用户配置文件，并在该公司的请求中发送该用户配置文件的 ID。如果某家公司的请求导致了安全执行措施，例如[限制或封禁](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/manage-profiles#check-whether-anthropic-has-restricted-or-banned-a-profile)，该措施可以仅作用于该公司的用户配置文件。在这种情况下，另一家公司的请求不会受到影响。

如果没有用户配置文件，所有这些请求都会归入您的组织，最多只能通过自由文本形式的 [`metadata.user_id`](https://platform.claude.com/docs/zh-CN/api/messages/create) 来区分它们。Anthropic 会对 API 流量运行自动化安全分类器，因此单个终端客户就可能触发作用于您整个组织的执行措施。

您为每位终端客户创建一次用户配置文件，Anthropic 会为该用户配置文件分配一个不透明的 ID，该 ID 不包含您提供的任何详细信息。您在为该终端客户发出的每个请求中发送该 ID。您添加的任何详细信息（例如名称或元数据）都是可选的。要开始使用，请参阅[创建用户配置文件并归属请求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests)。

就其本身而言，用户配置文件不会改变计费或定价。如果您使用 [Linked billing](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/linked-billing)，用户配置文件也是您标识要计费的客户的方式。

### 用户配置文件包含的内容以及 Anthropic 如何使用它

用户配置文件仅包含您发送的有关终端客户的信息，以及 Anthropic 设置的任何[计划状态](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles-verification-portal#after-the-end-customer-links-the-profile)或执行状态。它不包含对话内容。Anthropic 使用您发送的详细信息来归属请求、监控滥用行为、执行[使用政策](https://www.anthropic.com/legal/aup)，以及支持申请和访问受信任访问计划。Anthropic 不会验证这些详细信息。

Anthropic 根据[隐私政策](https://www.anthropic.com/legal/privacy)处理用户配置文件。[功能资格表](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#feature-eligibility)说明了 Anthropic 保留用户配置文件数据的时长。

发送多少信息由您决定，因为每个字段都是可选的。[`POST /v1/user_profiles`](https://platform.claude.com/docs/zh-CN/api/user_profiles/create) 请求甚至可以发送一个空 JSON 对象 `{}`。如果没有 `access_type`，该请求会创建一个 [`application` 用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#decide-who-gets-a-profile)，即面向使用您产品的终端客户的类型。更完整的请求会添加其他详细信息：

```json
{
  "external_user_details": {
    "entity_type": "individual",
    "country": "ES",
    "reference_id": "user-4821",
    "onboarded_at": "2026-03-15T10:00:00Z",
    "account_status": "active",
    "email_hash": "8fac453d04351152e705c17d1ce2a0f079400e2a0edf662e97d803427fd608c9"
  },
  "metadata": {
    "plan": "pro"
  }
}
```

任一请求都会返回带有 `uprof_` ID 的用户配置文件，如[示例响应](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#send-the-create-request)所示。有关这些字段的规则，请参阅[用户配置文件可以包含的详细信息](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#what-to-tell-anthropic-about-an-end-customer)。

## 何时使用

如果您在产品或服务中向公司外部的人员提供 Claude，那么用户配置文件就适合您。这也适用于网关、路由器和转售商。

是否需要用户配置文件取决于请求是为谁发出的：

| 请求 | 用户配置文件 |
| ----- | ----- |
| 为在[某些模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)上从您这里获得[零数据保留（ZDR）](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention)的终端客户发出 | 必需 |
| 为通过您的平台使用 Anthropic 计划（例如 Cyber Verification Program）的终端客户发出 | 必需 |
| 为您的其他终端客户发出 | 如果 Anthropic 已告知您，您的平台必须使用用户配置文件，则为必需 |
| 为您自己的使用量发出 | 不需要 |

对于[某些模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)，您需要先拥有相应条款，才能在[promptable 服务](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings)中向终端客户提供 ZDR。请咨询您的客户团队，了解这是否适用于您提供的模型，以及需要在什么日期之前设置用户配置文件。要以标准数据保留方式提供任何模型，您不需要 [ZDR 条款](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention)。

终端客户获得的 Anthropic 计划（例如 [Cyber Verification Program](https://support.claude.com/en/articles/14604842)）批准属于他们自己，而不属于您的平台。要了解该批准可能如何通过您的平台生效，请参阅[向终端客户发送 Verification Portal 链接](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles-verification-portal)。

如果 Anthropic 尚未告知您的平台需要用户配置文件，或者您不确定产品的某个部分是否需要，请咨询您的客户团队。如果您没有客户团队，请咨询 [Anthropic 支持团队](https://support.claude.com/en/articles/9015913-how-to-get-support)。

终端用户是指您公司以外使用您的产品或服务的人员。如果您的终端用户无法引导模型或向模型发送提示，请在创建任何用户配置文件之前咨询您的客户团队。

如果您向终端客户提供 [Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview)，或在[某些模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)上向他们提供零数据保留，请先[对每项服务进行分类](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings#classify-an-offering)。该分类决定了您需要多少个用户配置文件。
