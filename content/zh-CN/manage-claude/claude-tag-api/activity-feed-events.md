---
title: Claude Tag 活动源事件
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/activity-feed-events
description: Claude Tag 变更所记录的事件，以及如何解读其字段。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

无论是通过 [Claude Tag API](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api) 还是在 claude.ai 中对 Claude Tag 进行的变更，都会记录相同的活动源事件。少数变更（例如[替换机密](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/activity-feed-events#replaced-secrets)）属于例外。只需[查询活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)一次，即可找到在任一位置进行的变更。

## 何时记录变更

当您的组织开启了 [Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api) 时，活动源会记录变更。以下情况不会记录任何内容：

* 在首次开启 Compliance API 之前或在其关闭期间进行的变更
* `GET` 请求
* 未更改任何内容的请求，除非它们[发送了机密](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/activity-feed-events#replaced-secrets)
* 在存储任何内容之前就被拒绝的请求

如果更改 [Claude Tag Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles) 的请求返回 `503`，活动源可能与实际存储的内容不一致：

* **仓库：** 该请求可能会记录一个其[仓库变更列表](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/activity-feed-events#repository-changes)为空的事件。
* **插件：** 该请求可能不会记录任何事件。
* **凭据和域名条目：** 即使未存储任何内容，该请求也可能记录事件。

如需核实，请读取该 Bundle 的[仓库列表](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-repositories#read)、[插件列表](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-plugins#read)、[凭据列表](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credentials#read)或[域名条目](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domains#read)。

## 事件类型

在事件名称中，agent 指 Slack 频道或 Slack 工作区，proxy profile 指 Bundle。proxy rule 指[域名条目](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domains)，或会收到 [Bundle 凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credentials)的主机和路径。

| 事件 | 记录时机 |
| ----- | ----- |
| `ccr_agent_created` | 频道或工作区[完成初始设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#set-up-and-ownership)时 |
| `ccr_agent_slack_binding_created` | 频道或工作区完成初始设置并与其 Slack ID 关联时 |
| `ccr_agent_updated` | 频道或工作区的某项设置发生变更时 |
| `ccr_agent_deleted` | 频道或工作区被移除时 |
| `ccr_agent_proxy_profile_bound` | 附加 Bundle 时 |
| `ccr_agent_proxy_profile_unbound` | 分离 Bundle 时 |
| `ccr_agent_proxy_profile_updated` | Bundle 的指令、仓库或插件发生变更时 |
| `ccr_agent_proxy_credential_created` | 添加凭据时 |
| `ccr_agent_proxy_credential_updated` | 凭据的名称、主机或 `auth` 发生变更时 |
| `ccr_agent_proxy_credential_rotated` | 凭据的机密在 API 之外被替换时，如[替换的机密](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/activity-feed-events#replaced-secrets)中所列 |
| `ccr_agent_proxy_credential_deleted` | 删除凭据时 |
| `ccr_agent_proxy_rule_created` | 添加域名条目或凭据时 |
| `ccr_agent_proxy_rule_updated` | 域名条目发生变更，或凭据的主机或路径发生变更时 |
| `ccr_agent_proxy_rule_deleted` | 删除域名条目或凭据时 |

以下规则同样适用：

* 对频道进行初始设置的请求会同时记录两个初始设置事件。这也包括返回[频道初始设置错误](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#setup-settings-refused)的请求，因为它会先对该频道进行初始设置。
* 使用 API 附加 Bundle 只会记录 `ccr_agent_proxy_profile_bound`。
* 添加或删除凭据，或更改其主机，会同时记录一个凭据事件和一个规则事件。
* 移除频道也会分离其 Bundle，但不会为每个 Bundle 记录事件。请将 `ccr_agent_deleted` 视为分离了所有这些 Bundle。

如需了解事件的所有字段，请参阅[查询合规活动](https://platform.claude.com/docs/zh-CN/api/compliance/activities/list)。

## 事件中的 ID

在来自 Claude Tag API 的事件中，操作者是一个 `api_actor`，其 ID 为您的 [Enterprise Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys)的 `apikey_` ID。

事件通过以 `cagt_` 为前缀的 agent ID 来标识频道或工作区。Claude Tag API 的任何响应都不包含该 ID。要将其与 Slack 自身的 ID 对应，请找到其 `ccr_agent_slack_binding_created` 事件（如果活动源记录了该事件）。

本页中的每个 `ccr_agent_proxy_` 事件都在 `profile_id` 中包含 Bundle 的 `id`，但某些[替换的机密](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/activity-feed-events#replaced-secrets)除外。事件还包含以下 ID：

| 事件 | ID |
| ----- | ----- |
| `ccr_agent_created`、`ccr_agent_updated`、`ccr_agent_deleted` | `agent_id` 中的 agent ID |
| `ccr_agent_slack_binding_created` | `agent_id` 中的 agent ID，以及 `slack_team_id` 和 `slack_channel_id` 中 Slack 自身的 ID（对于工作区为空） |
| `ccr_agent_proxy_profile_bound`、`ccr_agent_proxy_profile_unbound` | `scope_id` 中的 agent ID |
| `ccr_agent_proxy_credential_created`、`ccr_agent_proxy_credential_updated`、`ccr_agent_proxy_credential_deleted` | `credential_id` 中凭据的 `id` |
| `ccr_agent_proxy_credential_rotated` | `credential_id` 中变更后凭据的 `id`，以及 `previous_credential_id` 中变更前的 ID |
| 域名条目的每个 `ccr_agent_proxy_rule_` 事件 | `rule_id` 中条目的 `id` |
| 凭据的 `ccr_agent_proxy_rule_created` 或 `ccr_agent_proxy_rule_updated` | `injected_credential_id` 中凭据的 `id` |
| 使用 API 删除的凭据的 `ccr_agent_proxy_rule_deleted` | `cascade_trigger_credential_id` 中凭据的 `id` |

要将其他任何规则事件与凭据对应，请找到具有相同 `rule_id` 的 `ccr_agent_proxy_rule_created` 事件（如果活动源记录了该事件），并读取其 `injected_credential_id`。域名条目的事件不会设置该字段。如果之后某个 `ccr_agent_proxy_credential_rotated` 事件的 `previous_credential_id` 中包含该 ID，则凭据的新 `id` 位于该事件的 `credential_id` 中。

## 设置变更

`ccr_agent_updated` 在 `updated_fields` 中列出哪些 [Claude Tag 设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#settings)发生了变更，使用的是活动源自己的名称。

| 设置 | `updated_fields` 中的名称 |
| ----- | ----- |
| `enabled` | `slackbot_version` |
| `instructions` | `system_prompt_addendum` |
| `model` | `default_model` |
| `environment_id` | `default_environment_id` |
| `guest_policy` | `guest_policy` |
| `reply_mode` | 每次变更时同时包含 `self_sleep` 和 `wake_level` |

### `is_virtual` 名称

`updated_fields` 可能会在已变更的设置旁包含 `is_virtual`，尽管它并不对应任何设置。它表示在您的 API 请求之前，没有人在该处存储过设置或附加过 Bundle。它出现在以下情况中：

* 进行初始设置时没有任何设置的频道，例如通过 Claude 的首次使用、有人添加 Claude 或通过 API 进行初始设置的频道
* 从未使用过 Claude 的工作区，除非是在连接其 Enterprise Grid 时完成了初始设置

对于 `is_virtual`，以下内容不算作已存储的设置：

* 代码频道（从另一个频道启动的频道）的初始模型
* 某人在 Slack 中选择的回复模式，即使读取时会返回该模式

## Bundle 变更

`ccr_agent_proxy_profile_updated` 同样在 `updated_fields` 中列出发生变更的内容。

| Bundle 的部分 | `updated_fields` 中的名称 |
| ----- | ----- |
| 指令 | `system_prompt_addendum` |
| 仓库 | `github_installation_permissions` |
| 插件 | `plugin_ids` |

该事件不包含指令的文本。

### 仓库变更

事件的 `github_access_changes` 字段为每个访问权限发生变更的 GitHub 组织包含一项。每项的字段包括以下内容：

| 字段 | 包含的内容 |
| ----- | ----- |
| `repos_added`、`repos_removed` | 获得或失去写入权限的仓库名称 |
| `repo_ids_added`、`repo_ids_removed` | 这些仓库的 GitHub ID |
| `repos_truncated` | 当写入权限变更的长列表被截断时为 `true` |
| `read_only_repo_ids_added`、`read_only_repo_ids_removed` | 变为只读或不再只读的仓库的 GitHub ID |
| `read_only_repo_ids_truncated` | 当只读变更的长列表被截断时为 `true` |

请以 ID 为准，因为名称可能已过时。

当变更添加或移除 [`owner/*` 条目](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#entry-forms)时，该项不会列出获得或失去写入权限的仓库。请改为读取 `access_mode` 和 `previous_access_mode`。其值 `all` 表示 `owner/*`。

在以下情况下，已移除的仓库仅以 ID 形式出现：

* 该变更使用了 API，且您的组织将数据存储在美国境外。
* 您的组织使用、可能使用或无法检查是否使用了[客户管理的加密密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek)。

### 插件变更

事件的 `plugin_ids_added` 和 `plugin_ids_removed` 字段各自最多列出 100 个插件。当列表可能遗漏某些插件时，`plugin_ids_incomplete` 为 `true`，例如以下情况：

* 列表在 100 个插件处被截断。
* 从 Bundle 中移除的某个条目不是有效的插件 ID。
* 您的组织使用了客户管理的加密密钥，或无法检查是否使用了该密钥。此时两个列表都可能为空。

没有 `plugin_ids_incomplete` 值的事件不会指明发生变更的插件。

## 凭据和域名条目变更

任何凭据事件或规则事件都不包含机密，也不包含路径前缀或路径模式的文本。

如果您的组织使用了客户管理的加密密钥，或无法检查是否使用了该密钥，这些事件会省略变更的详细信息。它们会保留其 ID，但无论变更内容是什么，`updated_fields`、`hosts` 和 `methods` 等字段都为空。

### 凭据变更

`ccr_agent_proxy_credential_updated` 在 `updated_fields` 中列出发生变更的内容。

| 凭据字段 | `updated_fields` 中的名称 |
| ----- | ----- |
| `display_name` | `display_name` |
| `allowed_hosts` | `host_constraint` |
| `auth` | `auth` |

仅更改 `path_prefixes` 只会记录 `ccr_agent_proxy_rule_updated`。

用户可以通过 claude.ai 中的[设置链接](https://claude.com/docs/claude-tag/admins/add-connections#send-a-setup-link-to-another-admin)提交凭据以供审批，这也会记录以下事件：

* **已提交：** `ccr_agent_proxy_provisioning_link_submitted`
* **已批准：** `ccr_agent_proxy_provisioning_link_enabled`
* **已拒绝：** `ccr_agent_proxy_provisioning_credential_rejected`

### 替换的机密

替换机密时记录的事件取决于替换方式：

* **向 Claude Tag API 发出的请求：** 活动源记录 `ccr_agent_proxy_credential_updated`，凭据保留其 `id`。
* **用户在 claude.ai 中输入机密：** 活动源记录 `ccr_agent_proxy_credential_rotated`，凭据获得新的 `id`。
* **`oauth2_authorization_code` 凭据的登录或自动续期：** 活动源记录不含 Bundle ID 的 `ccr_agent_proxy_credential_rotated`，凭据保留其 `id`。
* **`mcp_oauth` 凭据的登录：** 活动源记录一个凭据被创建、另一个凭据被删除。

### 域名条目变更

`ccr_agent_proxy_rule_created` 和 `ccr_agent_proxy_rule_updated` 描述的是变更后的域名条目。要查看发生了哪些变更，请将该事件与具有相同 `rule_id` 的上一个事件进行比较。凭据的规则事件具有相同的字段。

| 事件字段 | 包含的内容 |
| ----- | ----- |
| `hosts` | 条目的主机 |
| `ports`、`methods` | 条目的端口和方法（如果匹配所有端口和方法则为空） |
| `hosts_truncated`、`ports_truncated` | 当长列表被截断时为 `true` |
| `path_pattern_count` | 路径模式的数量 |
| `action` | 允许条目为 `allow`，阻止条目为 `deny`，需要审批的条目为 `require_approval` |

比较事件无法显示对路径模式或路径前缀文本的编辑。要获取当前文本，请[读取域名条目](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domains#read)或[读取凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credentials#read)。[只读凭据的路径](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules#read-only)仅在 claude.ai 中显示。
