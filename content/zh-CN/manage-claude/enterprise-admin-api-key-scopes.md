---
title: Enterprise Admin API 密钥作用域
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-admin-api-key-scopes
description: 了解 Enterprise Admin API 密钥的各作用域允许执行的操作、谁可以选择这些作用域，以及密钥可以访问哪些组织。
---

本页列出了 [Enterprise Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization)可以拥有的"scope"（作用域）、每个作用域允许执行的操作，以及谁可以选择它。

## 谁可以选择哪些作用域

* **[主要所有者](https://platform.claude.com/docs/zh-CN/manage-claude/user-management#organization-roles)：**&#x53EF;以选择任意作用域。
* **组织所有者：**&#x53EA;能选择 Compliance API 作用域，且仅限用于其自身组织的密钥。其他情况均需向主要所有者申请。

## 按 API 划分的作用域

### Admin API 用户管理

* `read:members`：列出和查找成员及邀请；读取角色及其权限。
* `write:members`：更改成员角色、移除成员、[将成员从所有位置登出](https://platform.claude.com/docs/zh-CN/manage-claude/user-management#sign-a-member-out-everywhere)（beta）、以及创建和撤回邀请。
* `read:rbac_groups`：读取群组及其成员。
* `write:rbac_groups`：创建、重命名和删除群组；添加和移除群组成员。

有关这些作用域涵盖的端点，请参阅[用户管理](https://platform.claude.com/docs/zh-CN/manage-claude/user-management)。

### Admin API 项目标签

* `read:project_tags`：读取您组织的标签、每个标签的值列表，以及每个项目上设置的标签。
* `write:project_tags`：向标签的值列表中添加值；设置或移除每个项目上的标签。

这两个作用域都作用于您整个组织范围内的项目，包括私有项目。

项目标签的 Admin API 目前处于 beta 阶段。Claude 帮助中心的[使用项目标签按成本代码跟踪支出](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags)一文说明了哪些组织可以使用项目标签。

有关这些作用域涵盖的端点，请参阅[使用项目标签对 Claude Enterprise 用量和成本进行分类](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags)。

### Admin API IP 允许列表

* `read:ip_allowlist`：读取您组织的 IP 允许列表。
* `write:ip_allowlist`：读取和替换您组织的 IP 允许列表。

[IP 允许列表端点](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist-api)目前处于 beta 阶段。

### Admin API Claude Academy 注册记录

拥有 `read:academy` 作用域时，密钥可以[读取 Claude Academy 注册记录](https://platform.claude.com/docs/zh-CN/manage-claude/academy-enrollments)，包括成员的电子邮件地址。

### 插件 API

* `read:plugins`：读取插件及其设置，并下载插件文件。
* `write:plugins`：上传插件和版本、选择向成员提供哪个版本、删除插件（包括成员的个人插件），以及更改安装设置。

有关每个作用域允许的操作及其可读取哪些组织的更多信息，请参阅[插件 API 作用域](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#scopes)。

### 连接器 API

* `read:connectors`：读取您组织的连接器、每个自定义角色对这些连接器允许的操作、成员的连接器请求，以及禁止项。
* `write:connector_requests`：批准和拒绝连接器请求；设置和移除禁止项。

连接器 API 目前处于 beta 阶段。有关其读取端点返回的内容，请参阅[读取连接器和连接器请求](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data#read-connectors-and-connector-requests)。

### Claude Tag API

Claude Tag 是在 Slack 中作为团队成员工作的 Claude。[Claude Tag Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles) 是一组已命名的访问权限（例如连接器和代码仓库），Claude 可以在 Slack 频道或工作区中使用这些权限。

* `read:claude_tag`：读取 Claude Tag 的 Slack 设置和 Bundle。
* `write:claude_tag`：设置和移除频道；更改设置；更改 Bundle 的指令、代码仓库、插件、凭据和域名；以及附加和分离 Bundle。

有关这些作用域涵盖的端点，请参阅 [Claude Tag API](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api)。

### Claude Code 托管设置 API

* `read:claude_code_managed_settings`：读取以下设置：

  * Claude Code 托管设置是在组织范围内应用还是按群组应用，以及群组顺序
  * 每个群组的设置
  * 适用于其他所有人的默认设置

* `write:claude_code_managed_settings`：执行以下更改：

  * 更改 Claude Code 托管设置是在组织范围内应用还是按群组应用，并更改群组顺序
  * 创建、替换和删除每个群组的设置
  * 设置、替换和清除默认设置

[Claude Code 托管设置 API](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_code/managed_settings) 目前处于 beta 阶段。这些作用域仅作用于您创建密钥时所在的组织。

### 支出限额 API

* `read:spend_limits`：读取适用于每个成员的支出限额；读取成员的提额请求。
* `write:spend_limits`：设置或清除每用户支出限额；批准或拒绝提额请求。

有关这些作用域涵盖的端点，请参阅[支出限额 API](https://platform.claude.com/docs/zh-CN/manage-claude/spend-limits-api)。

### 分析 API

* `read:analytics`：通过以下 API 读取报告：

  * 通过 [Claude Enterprise Analytics API](https://platform.claude.com/docs/zh-CN/manage-claude/analytics-api) 读取参与度、采用率、成本和使用情况报告
  * 通过[用量和成本分析 API](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api) 读取令牌用量和成本报告

### Compliance API

* `read:compliance_activities`：读取[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)。

* `read:compliance_user_data`：读取以下记录：

  * [聊天、文件、项目和 Artifacts](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data)
  * [会话记录](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions)
  * [组织用户](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data#list-organization-users)
  * [用户偏好设置](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data#list-user-preferences)（beta）
  * [群组成员](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data#list-groups-and-members)

* `delete:compliance_user_data`：删除聊天、文件、项目、项目文档和代码 Artifacts（例如 Claude Docs 文档）。删除聊天会同时删除其其他 Artifacts，但不会删除其代码 Artifacts。请参阅"检索和删除聊天、文件和项目"页面上的[删除后保留的内容](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#content-that-remains-after-a-delete)。

* `read:compliance_org_data`：读取以下记录并调用以下端点：

  * [组织元数据](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data)：名称、类型、角色和群组
  * 有效设置
  * [Security posture](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/results-reference)
  * 每个插件 API `GET` 端点
  * 每个[连接器 API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data#read-connectors-and-connector-requests) `GET` 端点（beta）

有关这些作用域涵盖的端点，请参阅 [Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api)。这些作用域仅在 Compliance API 启用时有效。

### 跨多个 API

* `read:org_audit`：调用以下端点：

  * Admin API 用户管理的每个读取端点
  * Compliance API 的每个读取端点
  * 每个插件 API `GET` 端点
  * 每个[连接器 API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data#read-connectors-and-connector-requests) `GET` 端点（beta）
  * [IP 允许列表](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist-api)读取端点（beta）

在启用了 Compliance API 的情况下，此作用域可读取成员的聊天、文件、项目、Artifacts 和会话记录。

`read:org_audit` 为只读作用域，适用于安全审计。它不涵盖本页上的其他 API，例如支出限额 API 或分析 API。

## 可组合使用或有限制的作用域

* **来自多个 API 的作用域：** 一个密钥可以包含来自多个 API 的作用域，例如 `read:analytics` 和 `read:spend_limits`。
* **写入和删除作用域：**&#x672C;页上的写入和删除作用域不涵盖读取端点（`write:ip_allowlist` 除外）。若要同时调用读取端点，还需选择相应的读取作用域，例如将 `read:plugins` 与 `write:plugins` 一起选择。
* **`managed` 角色：**&#x82E5;要在角色变更或邀请中分配 [`managed` 角色](https://platform.claude.com/docs/zh-CN/manage-claude/user-management#organization-roles)，请同时选择 `write:members` 和 `write:rbac_groups`。同样这一对作用域也可在邀请中分配群组。
* **Security posture 声明：**&#x62E5;有 `read:org_audit`，或同时拥有 `read:compliance_user_data` 和 `read:compliance_org_data` 时，在端点为该组织返回该信息的情况下，密钥还可读取谁作出了 [Security posture 声明](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/results-reference#who-attested-and-comments)。

## 密钥可以访问哪些组织

大多数作用域仅作用于您创建密钥时所在的组织。Claude Enterprise 组织通常隶属于一个[父组织](https://platform.claude.com/docs/zh-CN/manage-claude/administering-claude#which-organization-you-have)，父组织可以包含多个关联组织。具有 Compliance API、群组或审计作用域的密钥可以访问更多组织：

* **Compliance API 作用域：**&#x5BF9;于新密钥，仅当您在 admin.claude.com 创建时，这些作用域才可访问所有关联组织。请参阅 [Centralized Management 下的密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#keys-under-centralized-management)。
* **群组作用域（`read:rbac_groups` 和 `write:rbac_groups`）：**&#x8FD9;些作用域作用于群组。群组属于父组织，并由其关联组织共享。有关哪些密钥可以包含这些作用域，请参阅"用户管理"页面上的[群组和角色](https://platform.claude.com/docs/zh-CN/manage-claude/user-management#groups-and-roles)。
* **审计作用域（`read:org_audit`）：**&#x53EA;有主要所有者可以创建具有此作用域的密钥。新密钥仅可访问您创建密钥时所在的组织。可访问所有关联组织的密钥可以读取每个关联组织的 Compliance API，以及任何有权访问插件 API 的关联组织的插件 API。请参阅插件 API 页面上的[读取同一父组织下的其他组织](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#reading-another-organization-under-the-same-parent)。
