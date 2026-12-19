---
title: CMEK 在 Claude Enterprise 上涵盖的内容
url: https://platform.claude.com/docs/zh-CN/manage-claude/cmek-coverage-claude-enterprise
description: 查看您的密钥加密哪些 Claude Enterprise 数据、哪些功能会关闭或变更，以及哪些数据仍由 Anthropic 的密钥加密。
---

有关 Claude Platform，请参阅 [CMEK 在 Claude Platform 上涵盖的内容](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-coverage-claude-platform)。

## 使用您的密钥加密

* 聊天内容，包括技能和插件。由您的连接器提供的技能有两个例外：缓存的技能列表和已保存的技能批准。请参阅[使用 Anthropic 的密钥加密](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-coverage-claude-enterprise#encrypted-with-anthropics-key)。

* 聊天附件和项目附件。

* 对话和**Artifacts**标签页中的 Artifact 内容。有关独立的 Claude Design 应用，请参阅[使用 Anthropic 的密钥加密](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-coverage-claude-enterprise#encrypted-with-anthropics-key)。Artifact 内容包括以下类型：

  * Claude Design
  * Claude Slides
  * Claude Docs
  * Claude Data
  * Claude Motion
  * Claude Sheets
  * Claude Whiteboards
  * 设计系统（处于 beta 阶段）

* CLI 上的 Claude Code，包括消息内容。

* Claude Desktop 中的 Cowork。

* 统一 Claude 体验中的聊天，适用于网页端、Claude Desktop 和移动应用。统一 Claude 体验将聊天和 Cowork 整合在一起。

* Office agents，包括 Claude for Outlook。

* 统一 Claude 体验中的计划任务：每个任务的名称和指令，以及其每次运行的内容。

* Claude in Chrome。

* Claude Science（处于 beta 阶段）。

* [插件 API](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#customer-managed-encryption-keys) 中的插件版本：每个版本的显示名称、描述、版本号、发行说明、文件以及组件列表（例如其技能和命令）。

* 来自用户机器上会话的 Compliance API [本地会话记录](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-local-sessions)。如果您的密钥无法使用，messages 端点将返回 [503 Service Unavailable](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#local-sessions-temporarily-unavailable)，而不是会话记录内容。会话元数据仍会列出。

* [Security posture 声明的备注](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/attestation-retention#data-handling-settings)，但不包括每条声明的其余部分。

* 备份和快照，它们继承该密钥。

## 关闭或变更的功能

Beta 和研究预览功能可能不在客户管理的加密密钥（CMEK）的涵盖范围内，并且在 CMEK 组织中可能会出现故障。

此列表并非详尽无遗。在设置 CMEK 之前，请与您的团队一起查看此列表。

| 功能 | 用户看到的情况 |
| ----- | ----- |
| 网页版 Claude Code | 关闭。即使所有者开启该产品，成员也无法启动新会话。 |
| Claude Code Desktop | 默认关闭。所有者可以在 claude.ai 中**组织设置**下的 [Claude Code](https://claude.ai/admin-settings/claude-code) 页面上为本地会话开启 Claude Code Desktop。 |
| [Code Review](https://code.claude.com/docs/zh-CN/code-review) | 关闭。Code Review 不会在 pull request（拉取请求）上运行。 |
| Artifact 发布和共享 | 已变更。Artifacts 可以在您的组织内共享，但不能公开共享。 |
| 分析：技能和连接器 | 已变更。技能和连接器的管理员分析不包括聊天中的使用情况，包括统一 Claude 体验中的聊天。它们还会隐藏自定义连接器的名称，并将自定义技能和自定义插件的名称替换为占位符。这些变更适用于 claude.ai 分析仪表板以及通过 [Claude Enterprise Analytics API](https://platform.claude.com/docs/zh-CN/manage-claude/analytics-api) 提供的分析。 |
| 回复评分：点赞和点踩 | 关闭。成员无法对 Claude 的回复进行评分。 |
| [技能和插件安全扫描](https://platform.claude.com/docs/zh-CN/agents-and-tools/agent-skills/enterprise#skill-content-scanning) | 关闭。您无法开启该设置，技能和插件在安装时不经过扫描。 |
| 来自云端 Cowork 会话的 [OpenTelemetry 导出](https://support.claude.com/en/articles/14477985-monitor-claude-cowork-activity-with-opentelemetry) | 关闭。在统一 Claude 体验中，这包括计划任务的云端运行以及聊天中在云端运行的部分。 |
| Computer access | 关闭。您无法开启该设置。该设置允许 Claude 在计划任务的云端运行中，以及在网页端或移动应用的聊天中使用成员的计算机。该设置不控制该计算机上 Claude Desktop 中的聊天。Claude in Chrome 允许 Claude 使用成员的浏览器。您可以通过 claude.ai 中**组织设置**下的 [Claude in Chrome](https://claude.ai/admin-settings/browser-extension) 项进入其设置。 |
| Claude in Slack | 关闭。即使管理员开启该产品，Claude 也会拒绝请求。 |
| 分析：智能报告和贡献指标 | 关闭，无论您组织的设置如何：[Claude 智能报告](https://claude.ai/analytics/insights)以及来自 GitHub 的 [Claude Code 贡献指标](https://claude.ai/analytics/claude-code)。贡献指标处于 beta 阶段。 |
| Claude Security（beta） | 关闭，无论您组织的设置如何。 |

## 使用 Anthropic 的密钥加密

这些数据不使用您的密钥加密。存储这些数据的功能仍然可用，但独立的 Claude Design 应用除外，该应用已退役。您可以在**设置**中关闭其中部分功能。

| 数据 | 详情 |
| ----- | ----- |
| 密钥设置之前的现有数据 | 在[您的密钥生效](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-how-it-works#when-your-key-takes-effect)之前写入的数据。 |
| 密钥设置之前的搜索索引 | 在您的密钥生效之前编入索引的内容将保持使用 Anthropic 的密钥加密，直到其被更新或删除。撤销您的密钥不会锁定这些内容。请参阅[搜索与您的密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-coverage-claude-enterprise#search-and-your-key)。 |
| 独立的 Claude Design 应用（已退役） | 来自位于 claude.ai/design 的独立 Claude Design 应用的数据可能不使用您的密钥加密。有关这些数据的处理方式，请参阅[从独立 Claude Design 迁移到 Claude](https://support.claude.com/en/articles/17440474-move-from-standalone-claude-design-to-claude)。对话和**Artifacts**标签页中的 Claude Design 内容使用您的密钥加密，如[使用您的密钥加密](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-coverage-claude-enterprise#encrypted-with-your-key)中所列。 |
| 个人偏好和 Cowork 全局指令 | Cowork **全局指令**以及[个人偏好](https://claude.ai/new#settings/account)中的 **Claude 指令**部分。这些在账户级别设置，并在用户所属的所有组织之间共享。 |
| 您组织中用户的账户数据 | 包括姓名、电子邮件地址、头像和设备名称。 |
| 来自连接器的技能的缓存列表 | 如果所有者[开启来自连接器的技能](https://code.claude.com/docs/zh-CN/mcp#turn-on-skills-for-an-organization)，Anthropic 会缓存每个连接器的技能列表。该列表包含每个技能的 frontmatter（例如其名称和描述），以及其文件的路径、大小和哈希值。 |
| 已保存的来自连接器的技能批准 | 如果来自连接器的技能已开启，用户可以选择**始终允许**来让 Claude 加载某个技能。Anthropic 会为该用户保存此选择，以及连接器的 ID 和技能的名称与版本。 |
| 保存的记录 | Anthropic 可以[在三种有限的情况下](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-data-retention#limited-preservation-outside-your-key)保存特定记录。 |
| 请求 URL 中的搜索词 | [部分搜索](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-coverage-claude-enterprise#search-and-your-key)会在请求 URL 中发送输入的搜索词，因此这些搜索词可能会被记录在不受您的密钥保护的日志中。 |
| Claude Code 遥测 | 当 Claude Code 通过 LLM 网关或代理（自定义的 `ANTHROPIC_BASE_URL`）连接时，CMEK 不适用于 Claude Code 的运营遥测数据。要关闭此遥测，请将 `DISABLE_TELEMETRY` 环境变量设置为 `1`，如 Claude Code 文档中的[遥测服务](https://code.claude.com/docs/zh-CN/data-usage#telemetry-services)部分所述。 |

### 搜索与您的密钥

您的密钥在添加后最多一天内生效。此后添加或更新的聊天和项目文件将使用您的密钥编入索引。

以下内容在下次更新之前可能不会出现在搜索结果中：

* 在您添加密钥当天添加的内容。
* 如果您在 2026 年 12 月 10 日之前添加了密钥，则为从密钥设置到该日期之间添加的内容。

云端的 Cowork 会话（包括计划任务的云端运行）不会编入索引，因此搜索仅匹配其标题。

在请求 URL 中发送输入的搜索词的搜索包括：

* 在网页端和应用中按名称查找项目、artifacts 或成员等项目的搜索框。移动应用侧边菜单中的搜索面板就是其中之一。
* 低于 1.260916 版本的 Claude for iOS 和低于 1.261123 版本的 Claude for Android 中的聊天搜索。请更新这些应用，以使聊天搜索词不出现在 URL 中。
