---
title: 用户配置文件
url: https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles
description: 用户配置文件用于告知 Anthropic 每个请求是为您的哪位客户发出的。这样，限制或封禁就可以仅作用于其中某一位客户，而不是您的整个组织。
---

当您调用 Claude API 时，Anthropic 会将每个请求关联到您的组织。如果您的客户（"终端客户"）通过您的产品或平台使用 Claude（即使他们看不到 Claude 这个名称），他们的请求也会归入您的组织。例如，您可能运营一个供您应用的用户与之对话的支持聊天机器人，或者通过网关等方式向开发者转售 API 访问权限。如果没有"user profiles"（用户配置文件），某一位终端客户的使用可能会导致您的整个组织受到限制或封禁。

用户配置文件用于告知 Anthropic 每个 API 请求是为您的哪位终端客户发出的。这样，限制或封禁就可以仅作用于该终端客户，而不是您的整个组织。如果只有您自己的公司使用 Claude，则不需要用户配置文件。

当您为终端客户创建用户配置文件时，Anthropic 会为该用户配置文件分配一个不透明的 ID，该 ID 不包含您提供的任何详细信息。您需要在为该终端客户发出的每个请求中发送此 ID。

## 选择您的路径

* [用户配置文件的工作原理](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/how-user-profiles-work)：如果您刚开始接触用户配置文件，或不确定是否需要它们。
* [创建用户配置文件并归属请求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests)：如果您负责编写创建用户配置文件并在每个请求中发送用户配置文件 ID 的代码。
* [在云平台上使用用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms)：如果您通过云平台使用 Claude。
* [管理用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/manage-profiles)：如果某个终端客户的详细信息发生了变化，或者 Anthropic 限制或封禁了您的某个终端客户。
* [向终端客户发送 Verification Portal 链接](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles-verification-portal)：如果终端客户希望通过您的平台使用 Anthropic 计划（例如 Cyber Verification Program）。
