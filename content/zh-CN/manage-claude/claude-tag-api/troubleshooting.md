---
title: Claude Tag API 故障排除
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting
description: 根据 HTTP 状态或错误代码修复失败的 Claude Tag API 请求。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

如果您使用 SDK 或 `ant` CLI 调用 [Claude Tag API](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api)，请先从[客户端 SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview#client-sdks) 或 [CLI 安装](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart#installation)安装最新版本。

错误遵循 [Claude API 错误](https://platform.claude.com/docs/zh-CN/api/errors)中的标准结构。当一个状态有多种原因时，响应可能包含 `error.details.error_code`。请在本页的[错误代码列表](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#errors)中查找该代码。如果没有代码，则根据状态进行判断。

## 请求返回 `404` 且没有错误代码

如果该请求用于对频道进行初始设置，请先检查[频道初始设置的条件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#setup-404)。

使用相同的密钥和标头、不加任何筛选条件[列出您的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#basic-usage)。该请求不指定任何资源，因此其状态可以表明原因：

* **`200`：**&#x66F4;正失败请求中的 ID。其路径、请求体或查询中的某个 ID 指向的内容不存在或不属于您的组织。指向[尚未完成初始设置的 Enterprise Grid 工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#grid-workspaces-not-set-up)的 ID 也会返回 `404`。

* **`404`：**&#x6240;有端点都因以下原因之一返回 `404`：

  * 缺少 beta 标头。请发送 `anthropic-beta: experimental-claude-tag-2026-10-21`。
  * 您的组织未启用该 API。请确认您的组织是 [Claude Enterprise 组织](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#availability)。

* **任何其他状态：**&#x8BF7;先修复该错误。

### 已存储的频道或工作区 ID 返回 `404`

查找当前 ID：在工作区列表中找到该工作区，或[通过 Slack 自身的 ID 查找频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings#change-a-channel)。该频道或工作区已被移除或获得了另一个 ID，详见 [ID 何时变更](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#id-changes)。

如果列出工作区也失败，该 ID 可能仍然有效。请保留它，并先修复该错误。

### 凭据的 ID 返回 `404`

[列出 Bundle 的凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credentials#read)，查找名称和主机相同的凭据。当有人在 claude.ai 中替换凭据的机密时，该凭据会获得另一个 ID，因此 `404` 并不意味着它已被删除。

### 对频道进行初始设置返回 `404`

在 Slack 中检查以下条件。初始设置请求（[设置 Slack 频道](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_channels/create)）会首先确认这些条件：

* 该频道位于该工作区中。
* 该频道未被归档。
* 该频道对 Claude 的 Slack 应用可见。
* 该工作区已安装该应用。如果您的组织通过 [Enterprise Grid](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#enterprise-grid) 拥有该工作区，则该应用必须安装在 Grid 上。

## 请求返回 `401`

在 `x-api-key` 标头中发送 [Enterprise Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization)。该标头缺失，或 API 无法识别该密钥。

## 请求返回 `403`

在[访问错误](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#access-errors)中查找响应的代码。原因在于密钥的类型、其作用域，或您的组织无法进行的更改。

如果响应没有代码，请检查以下原因：

* **请求来自网络访问受限的 Claude 沙箱：**&#x8BF7;从沙箱外部发送请求。
* **您的组织使用[客户管理的加密密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek)，即 CMEK：**&#x5BF9; [Claude Tag Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles) 的仓库、插件、凭据或域名条目的任何请求都可能返回 `403`，即使是读取请求。请向您的 Anthropic 客户团队询问适用哪些 [Bundle 更改限制](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations)。

## 请求返回 `400` 且没有错误代码

更正消息中指出的内容。输入无效，或该操作不适用于此频道、工作区、Bundle 或组织。

例如，以下内容在 Bundle 请求中无效：

* 不符合任何[仓库条目格式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#entry-forms)的仓库条目
* 插件请求中的未知字段
* 不是插件 ID 的新增插件条目

## 更改返回 `409`

如果响应包含错误代码，请在[错误代码列表](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#errors)中查找。

否则，请重新读取该资源，如果仍需要该更改，请重新发送。在您的请求执行期间，有其他操作更改或移除了该资源。

在您的读取和写入之间完成的更改不会导致 `409`，详见[重复和重叠的更改](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#repeats)。

发生 `409` 后，API 未执行您请求的任何更改，但有两个例外：

* 初始设置请求可能已经完成了频道的初始设置，此时会返回 [`slack_channel_set_up_settings_conflict`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#slack-channel-set-up-settings-conflict)。
* 对于在 Enterprise Grid 的多个工作区之间共享的频道，对[回复模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#reply-mode-rules)的更改可能已经生效。请读取该频道进行检查。

## 请求返回 `429`

等待 `retry-after` 标头中指定的秒数，然后重新发送请求。您的组织超出了某项 [Claude Tag API 速率限制](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#rate-limits)，或 Slack 限制了初始设置请求的频道查询。

## 请求返回 `500`

按照[请求返回 `503`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#503) 处理。`500` 是内部错误。

## 请求返回 `503`

使用 “exponential backoff”（指数退避）重新发送未更改的请求，除非该请求是[创建 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#repeats)，或针对 [Bundle 的仓库或插件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#503-bundle-lists)。`503` 通常是暂时性的。

响应不会说明更改是否已存储：

* **对于初始设置请求：**&#x5B83;没有错误代码，频道可能已完成初始设置。
* **对于添加凭据或域名条目的请求：**&#x5982;果第一次请求已被存储，重新发送将返回 [`credential_already_exists`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#credential-already-exists) 或 [`domain_already_exists`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#domain-already-exists)。
* **对于 `DELETE` 请求：**&#x5982;果重新发送返回 `404`，则该资源已不存在。对于凭据，请先[检查其 ID 是否未变更](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#credential-id-404)。

请限制重试次数。如果全部失败，请参阅 [`503` 持续出现](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#503-persists)。

### 仓库或插件上的 `503`

重新读取列表以查看已存储的内容。如果仍需要该更改，请使用指数退避重试。请限制重试次数，因为某些原因会持续存在。

如果失败的请求添加了大量插件，请将其拆分为多个请求。每个请求都会替换整个列表，因此请发送当前列表再加上少量插件。

原因取决于列表：

| 列表 | 原因 | API 可能已存储的内容 |
| ----- | ----- | ----- |
| 仓库 | GitHub 处理失败或拒绝了 Claude 的请求，或 Anthropic 无法完成检查。 | 部分或全部更改 |
| 插件 | Anthropic 无法读取列表或完成检查。 | 该更改 |

### `503` 持续出现

停止重试，并检查以下原因：

* **请求在 Bundle 中添加或更新内容：**&#x8BF7;向您的 Anthropic 客户团队询问您的组织是否在美国境外存储数据。此类组织每次添加仓库或插件时都会收到 `503`。添加或更新凭据或域名条目时同样如此。
* **请求针对仓库：**&#x8BF7;检查 Bundle 中没有任何 GitHub 组织阻止 Claude 的 GitHub App，例如通过 IP 允许列表。

如果以上都不适用，请联系支持团队。

## 错误

对于未列出的代码，请按其 HTTP 状态处理。

在消息中，花括号标记会变化的部分，“place” 指频道或工作区。

### 访问错误

访问错误的状态为 `403`。

#### `organization_level_scoped_api_key_required`

```text wrap
this API takes a scoped API key that is bound at the organization level
```

您发送的不是属于整个组织的 Enterprise Admin API 密钥。请向您的主要所有者索取一个。

#### `api_key_scope_missing`

```text wrap
the API key lacks the scope this request needs: `read:claude_tag` for a read, `write:claude_tag` for a change
```

该密钥缺少端点所需的作用域。请使用具有正确 [Claude Tag 作用域](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#scopes)的密钥。

#### `claude_tag_writes_not_enabled`

```text wrap
changes through the Claude Tag API are not enabled for this organization
```

您的组织只能通过此 API 进行读取。请向您的 Anthropic 客户团队询问您的组织可以更改哪些内容。

#### `claude_tag_credentials_not_enabled`

```text wrap
Bundle Credentials are not enabled for this organization; an organization owner can delete the credential in claude.ai
```

您尝试删除凭据，但您的组织无法使用凭据端点。请让组织所有者在 claude.ai 中删除它。

#### `compliance_configuration_restricted`

```text wrap
this organization's compliance configuration does not let Claude Tag store anything new
```

此代码有两种原因：

* **受限的合规配置，例如 “zero data retention”（零数据保留）：**&#x41;PI 会拒绝所有 `POST` 请求，即使是仅清除某个值的请求。
* **客户管理的加密密钥：**&#x41;PI 可能会拒绝某些请求，详见[更改受限的组织](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations)。

无论哪种情况，请向您的 Anthropic 客户团队询问您的组织可以更改哪些内容。

在受限的合规配置下，API 仍接受 `DELETE` 请求。与其他组织不同，您的组织可以在 Claude 处于开启状态时[移除频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/remove-a-channel#remove)。

#### `remote_sessions_not_enabled`

```text wrap
adding {repositories, Plugins, credentials, or domains} through the Claude Tag API is not enabled for this organization
```

您的组织未启用在云端运行 Claude 会话的功能，因此无法添加仓库或插件，也无法添加或更新凭据或域名条目。请向您的 Anthropic 客户团队询问您的组织可以更改哪些内容。

### 设置和频道错误

设置和频道错误的状态为 `400`，但 `environment_not_found` 除外，其状态为 `404`。

#### `environment_not_found`

```text wrap
settings.environment_id: names no environment the organization can use
```

环境设置指定的[环境或运行器池](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#accepted-values)不是您的组织在此处可以使用的。请更正该设置，而不是路径中的 ID。

#### `environment_archived`

```text wrap
settings.environment_id: the environment is archived
```

环境设置指定了一个已归档的环境。请指定一个活动的环境。

#### `runner_pool_restricted`

消息为以下之一：

```text wrap
settings.environment_id: names a restricted runner pool, which an organization owner chooses in claude.ai
```

```text wrap
settings.environment_id: this place runs on a restricted runner pool, which an organization owner changes in claude.ai
```

该请求会将频道或工作区放入[受限运行器池](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#restricted-pools)或将其移出。请让组织所有者在 claude.ai 中进行更改。

#### `slack_channel_enabled`

```text wrap
id: Claude is on in this channel; set `enabled` to false on the channel and then remove it
```

您尝试移除的频道，其自身或继承的设置开启了 Claude。请先在该频道中关闭 Claude，然后再移除它。

### 频道初始设置错误

初始设置请求会先对频道进行初始设置，然后应用其设置。频道初始设置错误意味着只有第一步成功。响应会在 `error.details.slack_channel_id` 中包含新频道的 ID：

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "settings.model: must be a model the organization is offered",
    "details": {
      "error_code": "slack_channel_set_up_settings_refused",
      "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX"
    }
  },
  "request_id": "req_018EeWyXxfu5pfWkrYcMdjWG"
}
```

对于已完成初始设置的频道，初始设置请求的作用与更新相同，并返回更新的错误。被拒绝后，频道保留其已存储的内容，但 `409` 之后的[回复模式例外](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#409)除外。

#### `slack_channel_set_up_settings_refused`

```text wrap
settings.{setting}: {reason}
```

API 以状态 `400` 拒绝了某项设置，频道保持已完成初始设置的状态但未存储任何内容。请更正该设置，然后[更改频道的设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings#change-a-channel)或再次发送初始设置请求。

#### `slack_channel_set_up_environment_not_found`

```text wrap
settings.environment_id: names no environment the organization can use
```

API 未找到该环境并返回状态 `404`。频道保持已完成初始设置的状态但未存储任何内容。请更正环境设置，然后更改频道的设置或再次发送初始设置请求。

#### `slack_channel_set_up_settings_conflict`

消息为以下之一：

```text wrap
the settings changed while this request ran; read them again and retry
```

```text wrap
the place was removed while this request ran; read it again and retry
```

```text wrap
the channel changed while this request ran
```

另一项更改与您的请求重叠，您的请求返回状态 `409` 且未存储任何设置，但[回复模式例外](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#409)除外。该更改可能已移除或替换了该频道，因此请不要依赖返回的 ID。如果仍需要，请再次发送初始设置请求。

### Bundle 错误

Bundle 错误的状态为 `400`。它们来自更改 Bundle 的指令、仓库、插件、凭据或域名条目的请求。[更改受限的组织](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations)说明了哪些组织会收到各个 CMEK 代码。

#### `bundle_on_call`

```text wrap
bundle_id: the on-call bundle is edited in claude.ai
```

该 Bundle 属于您组织的[值班设置](https://claude.com/docs/claude-tag/admins/setup-oncall)，因此 API 甚至会拒绝不会更改任何内容的请求。请在 claude.ai 中更改该 Bundle。

#### `bundle_attachment_not_supported`

消息为以下之一：

```text wrap
bundle_id: the bundle has an attachment this API doesn't support editing, such as the organization, an environment, a member's account, a project, a member's one-to-one chat with Claude or an Enterprise Grid as a whole; it is edited in claude.ai
```

```text wrap
bundle_id: the bundle has an attachment this API doesn't support editing; its {plugins or credentials} are edited in claude.ai
```

该 Bundle 具有[不受支持的附加](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#unsupported-attachments)，因此 API 甚至会拒绝不会更改任何内容的请求。您仍然可以使用 API 删除其凭据。其他更改请在 claude.ai 中进行。

#### `cmek_operation_unsupported`

消息为以下之一：

```text wrap
{field}: entries cannot be added through this API for an organization that uses customer-managed encryption keys
```

```text wrap
this API stores no {credential or domain} for an organization that uses customer-managed encryption keys
```

您的组织使用 CMEK，因此无法添加仓库或插件，也无法添加或更新凭据或域名条目。请向您的 Anthropic 客户团队询问您的组织可以更改哪些内容。

#### `cmek_not_ruled_out`

消息为以下之一：

```text wrap
{field}: entries cannot be added through this API for an organization that may use customer-managed encryption keys
```

```text wrap
this API stores no {credential or domain} for an organization that may use customer-managed encryption keys
```

您的组织使用 CMEK、已获准使用 CMEK，或者其设置使 Anthropic 无法排除使用 CMEK 的可能。API 拒绝的更改与 [`cmek_operation_unsupported`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#cmek-operation-unsupported) 相同。请向您的 Anthropic 客户团队询问您的组织可以更改哪些内容。

### 仓库错误

仓库错误的状态为 `400`。它们来自包含[新增仓库条目](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#what-you-can-send)的请求。如果某个条目不在当前读取结果的同一列表中，则视为新增条目。

#### `repository_not_available`

```text wrap
an entry names nothing that Claude's GitHub App reaches in a GitHub organization connected in claude.ai; `details.repositories` lists each one
```

某个新增条目指向的内容不在 GitHub App 可访问的[已连接 GitHub 组织](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#connected-organizations)范围内。请对照 claude.ai 中的连接和该 App 的安装情况检查 `error.details.repositories` 中的每个条目。

#### `repository_read_only`

```text wrap
repositories: an entry would raise read-only access that the bundle grants; send `read_only_repositories` too; `details.repositories` lists each one
```

您仅发送了 `repositories` (csharp, go: `Repositories`)，即写入权限列表。某个新增条目涵盖了在 Bundle 中为只读的仓库。请执行以下操作之一：

* [发送两个列表](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-repositories#change-access)以授予写入权限。
* 删除 `error.details.repositories` 中的条目以保留只读访问权限。

#### `repository_writable`

```text wrap
read_only_repositories: the bundle grants write access to what an entry names; send `repositories` too; `details.repositories` lists each one
```

您仅发送了 `read_only_repositories` (java, php: `readOnlyRepositories`; csharp, go: `ReadOnlyRepositories`)。某个新增条目指向 Bundle 授予了写入权限的仓库。请执行以下操作之一：

* [发送两个列表](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-repositories#change-access)以将其设为只读。
* 删除 `error.details.repositories` 中的条目以保留写入权限。

#### `repository_renamed`

```text wrap
an entry is a repository's former name; `details.current_names` gives the entry to send
```

某个新增条目是[已重命名仓库](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#renamed-repositories)的旧名称。请将其替换为 `error.details.current_names` 中的名称，然后再次发送列表。

#### `repository_limit_exceeded`

消息为以下之一：

```text wrap
a list to which the update adds an entry holds at most 1000 entries; `owner/*` in `repositories` grants a whole GitHub organization
```

```text wrap
the bundle would hold access in more GitHub accounts, or to more repositories in one, than a bundle can
```

该请求超出了某项[仓库限制](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#repository-limits)。请发送符合限制的列表。

### 插件错误

插件错误的状态为 `400`。它们来自向 Bundle 添加插件的请求。

#### `plugin_not_available`

```text wrap
plugin_ids: names a Plugin that is not available to the organization
```

某个新增 ID 指向的不是您可以添加的插件。请对照[添加插件的条件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#plugins-you-can-add)检查 `error.details.plugin_ids` 中的每个 ID。

如果您在上传插件后立即收到此错误，请在其[内容扫描](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#content-scanning)完成后重试。

#### `plugin_limit_exceeded`

```text wrap
plugin_ids: must hold at most 200 distinct entries when it adds one
```

该请求添加了插件，且包含超过 200 个不同的 ID。请发送 200 个或更少。

### 凭据错误

凭据错误来自更改 [Bundle 凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credentials)的请求。它们的状态为 `400`，但以下情况除外：

* **状态 `409`：**`credential_already_exists` 和 `credential_host_in_use`
* **状态 `503`：**`create_outcome_unknown`

#### `credential_already_exists`

```text wrap
another credential of the bundle has the same allowed_hosts and path_prefixes
```

该 Bundle 已有一个具有这些主机和路径前缀的凭据。其 ID 位于 `error.details.credential_id` 中。

如果您重新发送了添加凭据的请求，这通常就是您第一次请求添加的凭据，因此您无需执行其他操作。否则，请在更改之前先读取它，因为它可能包含其他人的机密，而您无法恢复该机密。

如果您的凭据应替换它，请比较两者的类型：

* **您的凭据类型相同：**&#x4F7F;用您的机密和设置[更新现有凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credentials#update)，并将每个未使用的可选字段设为 `null`。如果您之前在更新另一个凭据，可以删除那个凭据。
* **您的凭据类型不同：**[删除现有凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credentials#delete)（此操作无法撤消），然后重新发送您的请求。该请求仍可能因其他错误而失败。

更新被拒绝后，您的凭据保留其原有的主机和路径。

#### `credential_host_in_use`

```text wrap
allowed_hosts: covers a host that a read-only credential of the bundle also covers
```

Bundle 中的某个[只读凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules#read-only)涵盖了您的某个主机。请从您的请求中删除该主机，或在 claude.ai 中将其从该凭据中移除。其 ID 位于 `error.details.credential_id` 中。

#### `credential_auth_required`

```text wrap
auth: must include the secret in an update that lets the credential match more requests or changes another field of auth
```

您发送的[凭据更新](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules#updates)需要机密。请在 `auth` (csharp, go: `Auth`) 中附上机密后再次发送。

#### `credential_read_only`

```text wrap
the credential is read-only; it is changed in claude.ai
```

您尝试更新或删除[只读凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules#read-only)。请在 claude.ai 中进行更改。

#### `credential_host_not_allowed`

```text wrap
{allowed_hosts or auth.token_endpoint}: includes a host that no credential may reach
```

该请求涵盖了任何凭据都无法访问的主机，例如 Anthropic 自己的主机。请删除该主机。

#### `credential_host_restricted`

```text wrap
{allowed_hosts or auth.token_endpoint}: a network rule of the organization blocks requests to a host, or holds them for approval
```

如果请求针对域名条目，请参阅[域名条目上的 `credential_host_restricted`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#domain-host-restricted)。

某个域名条目（消息中称之为网络规则）阻止了该凭据的某个主机或其令牌端点。该条目可以位于任何 Bundle 中，即使是附加到其他位置的 Bundle。即使它只阻止某些方法或路径，也同样计算在内。

如果您不需要该主机，请将其删除。否则，请找到并更改该条目：

1. [列出您的 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#list-bundles) 并[读取每个 Bundle 的域名条目](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domains#read)。
2. 查找与该主机匹配的阻止条目。需要审批的条目也会显示为阻止条目。
3. 如果在该条目所属 Bundle 适用的所有位置解除阻止都是安全的，请更新该条目。仅列出必须保持阻止的主机，并替换涵盖您主机的任何通配符。如果没有需要保持阻止的主机，请删除该条目。如果 API 拒绝，请在 claude.ai 中进行更改。

如果找不到该条目，请在 claude.ai 中查找，因为 API 不会列出 [Claude Tag 管理的 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-tag-managed)。如果那里也没有，请咨询您的 Anthropic 客户团队。

#### `credential_limit_exceeded`

```text wrap
the bundle holds as many credentials as it can
```

该 Bundle 已达到其[凭据限制](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules#limits)。请先删除一个凭据，或使用另一个 Bundle。

#### `create_outcome_unknown`

```text wrap
the credential may or may not have been stored; send the request again, which adds no duplicate
```

API 无法确认是否已添加该凭据。请按照[请求返回 `503`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#503) 中的说明重新发送请求。

### 域名错误

域名错误来自更改 [Bundle 域名条目](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domains)的请求，消息中将其称为 Bundle Domains。这些错误的状态为 `400`，但 `domain_already_exists` 除外，其状态为 `409`。

#### `domain_already_exists`

```text wrap
another Bundle Domain of the bundle has the same match and action
```

该 Bundle 已有一个具有相同 `match` (csharp, go: `Match`; rust: `request_match`) 和 `action` (csharp, go: `Action`) 的域名条目。`match` (csharp, go: `Match`; rust: `request_match`) 中各列表的顺序无关紧要。该条目的 ID 位于 `error.details.domain_id` 中。具体操作取决于您的请求：

* **您添加了条目：**&#x8BF7;使用现有条目，它具有相同的效果。
* **您更新了条目：**&#x5B83;仍然允许或阻止之前的内容。如果现有条目可以替代它，请删除您尝试更新的那个条目。

#### `domain_read_only`

```text wrap
the Bundle Domain is read-only
```

您尝试更新或删除[只读条目](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#read-only)。请在 claude.ai 中编辑或移除该条目。如果那里没有列出该条目，请咨询您的 Anthropic 客户团队。

#### `domain_limit_exceeded`

```text wrap
the bundle holds as many Bundle Domains as it can
```

该 Bundle 已达到其[域名限制](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#limits)。请先删除一个条目，或将该主机添加到具有您所需操作、端口、方法和路径的现有条目中。

#### 域名条目上的 `credential_host_restricted`

```text wrap
match.hosts: a network rule of the organization that this API cannot change blocks requests to a host
```

您尝试[允许主机](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domains#allow)，但您的组织使用 API 无法更改的条目阻止了该主机。例如只读条目，以及位于 [API 无法更改的 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-ai-only) 中的条目。

请删除该主机，或在 claude.ai 中更改该阻止条目。如果那里没有列出该条目，请咨询您的 Anthropic 客户团队。

## 调试技巧

* **检查生效内容：**[读取频道中适用的设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/audit#read-what-applies)，查看每项设置及其来源。
* **检查更改内容：**[Claude Tag 活动源事件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/activity-feed-events)会显示某项更改涉及了哪些设置。
* **提供请求 ID：**&#x8054;系支持团队时，请附上响应体中的 `request_id`。

## 参考

<CardGroup cols={2}>
  <Card title="Claude Tag API 规则与限制" icon="list" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits">
    查询作用域、ID、分页和速率限制
  </Card>

  <Card title="Claude Tag Bundle 规则与限制" icon="stack" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits">
    查询 Bundle 更改被接受或拒绝的原因
  </Card>
</CardGroup>
