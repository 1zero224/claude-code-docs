---
title: 管理 Claude
url: https://platform.claude.com/docs/zh-CN/manage-claude/administering-claude
description: 了解您拥有哪种 Claude 组织、其各部分如何协同运作，以及从何处开始管理。
---

管理页面面向为公司或团队管理 Claude 的人员。Claude Console 组织用于基于 Claude API 进行构建，而 Claude Enterprise 组织用于使用 claude.ai 等 Claude 应用。这些页面涵盖谁可以使用您的组织、每个成员可以做什么、组织的支出情况以及其数据的处理方式。本页介绍组织的结构以及从何处开始。如果您要编写调用 Claude 的代码，请参阅 [Claude 快速入门](https://platform.claude.com/docs/zh-CN/get-started)。

## 您拥有哪种组织

哪些页面适用于您，取决于您拥有哪种组织：

* **Claude Console 组织：** 您在 [Claude Console](https://platform.claude.com/settings/organization) 中管理它。
* **Claude Enterprise 组织：** 您在 claude.ai 的[组织设置](https://claude.ai/admin-settings)中管理它。

使用 Claude Enterprise 的公司通常还拥有一个 **“parent organization”（父组织）**。它包含"linked organizations"（关联组织），这些组织可以是 Claude Console 组织或 Claude Enterprise 组织。"Single sign-on"（单点登录）在父组织上为所有关联组织统一设置。某些功能（例如 Compliance API）只需在父组织上开启一次，即适用于每个关联组织。Claude Console 组织也可以独立存在，没有父组织。

![使用 Claude Enterprise 时，父组织包含关联组织。Claude Console 组织包含工作区。](https://platform.claude.com/docs/zh-CN/images/admin-organization-structure.svg)

外框是父组织，它随 Claude Enterprise 提供，单点登录在此设置。它包含两个框：一个是 Claude Enterprise 组织，包含成员、聊天、项目和文件；另一个是 Claude Console 组织，包含成员、服务账户和开发者 API 密钥。Claude Console 组织又包含两个框：默认工作区，包含文件、批处理和限制；以及其他工作区，包含成员、文件、批处理和限制。

在云平台上，由您的云账户的访问控制（例如 “identity and access management”（身份和访问管理），即 IAM）决定谁可以使用 Claude。请参阅您所用平台的页面，这些页面列在 API 概述页面的 [Claude API 与云平台](https://platform.claude.com/docs/zh-CN/api/overview#claude-api-vs-cloud-platforms)部分中。

## 在 Claude Console 组织中

* **成员和角色：** 每个成员拥有一个组织角色（例如 admin 或 developer），并在其可使用的每个工作区中拥有一个角色。请参阅 Admin API 页面的[组织角色和权限](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api#organization-roles-and-permissions)部分以及[工作区角色和权限](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#workspace-roles-and-permissions)。
* **工作区：** 每个组织都有一个默认"workspace"（工作区）。您可以添加更多工作区，例如为每个团队或环境各添加一个。您添加的工作区可以拥有自己的成员以及自己的支出限制和速率限制。对 Claude 的每个请求都在一个工作区中运行，请求创建的文件和批处理也保留在该工作区中。
* **密钥：** [开发者 API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys)用于在一个或多个工作区中调用 Claude。Console Admin API 密钥用于管理整个组织，且只有管理员可以创建。请参阅 [Admin API 密钥和令牌](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys)。
* **服务账户：** “Service account”（服务账户）是面向程序而非个人的身份。使用 Workload Identity Federation 或服务账户密钥的代码以服务账户的身份运行。请参阅 Workload Identity Federation 页面的[服务账户](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#service-accounts)部分。
* **用量和成本：** Claude Console 的[用量页面](https://platform.claude.com/spending/api-usage)和[成本页面](https://platform.claude.com/spending/cost)显示组织的用量和支出。
* **合规：** 在 [Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api) 开启之后创建的 Console Admin API 密钥可以通过它读取活动记录。请参阅[查询活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)。
* **数据：** [数据驻留](https://platform.claude.com/docs/zh-CN/manage-claude/data-residency)决定推理在何处运行以及数据存储在何处。有关 Anthropic 保留数据的时长（包括零数据保留），请参阅 [API 与数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention)。

要手动设置 Claude Console 组织，请从[工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces)开始。要选择您的代码调用 Claude 的方式，请参阅[身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/authentication)。

## 在 Claude Enterprise 组织中

* **成员和角色：** 每个成员拥有一个 Claude Enterprise 组织角色，例如主要所有者、组织所有者或用户。群组（用于将成员与自定义角色关联）属于父组织。请参阅用户管理页面的[组织角色](https://platform.claude.com/docs/zh-CN/manage-claude/user-management#organization-roles)和[群组和角色](https://platform.claude.com/docs/zh-CN/manage-claude/user-management#groups-and-roles)部分。
* **用量：** claude.ai 中的[分析仪表板](https://claude.ai/analytics)显示人们如何使用 Claude。
* **合规：** [Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api) 用于读取审计所需的记录。
* **密钥：** Enterprise Admin API 密钥通过其作用域所涵盖的 API 管理组织。请参阅[为 Claude Enterprise 组织创建密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization)。

要设置 Claude Enterprise 组织，请从 claude.ai 中的[组织设置](https://claude.ai/admin-settings)开始。

## 通过代码管理您的组织

首先获取凭据，然后使用适合该任务的 API：

<CardGroup cols={2}>
  <Card title="Admin API 密钥和令牌" icon="key" href="https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys">
    获取程序用于管理任一类型组织的凭据。
  </Card>

  <Card title="用量和成本分析 API" icon="chart" href="https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api">
    报告任一类型组织的令牌用量和成本。
  </Card>

  <Card title="Admin API" icon="settings" href="https://platform.claude.com/docs/zh-CN/manage-claude/admin-api">
    管理 Claude Console 组织的成员、工作区和开发者 API 密钥。
  </Card>

  <Card title="用户管理" icon="building" href="https://platform.claude.com/docs/zh-CN/manage-claude/user-management">
    使用 Admin API 管理 Claude Enterprise 组织的成员和群组。
  </Card>

  <Card title="分析 API" icon="gauge" href="https://platform.claude.com/docs/zh-CN/manage-claude/analytics-api">
    报告 Claude Code 的使用情况，或人们在 Claude Enterprise 中使用 Claude 的情况。
  </Card>

  <Card title="Compliance API" icon="shield" href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api">
    读取活动记录。在 Claude Enterprise 中，还可读取聊天和文件。
  </Card>
</CardGroup>
