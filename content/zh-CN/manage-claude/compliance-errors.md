---
title: 处理 Compliance API 错误
url: https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors
description: 按 HTTP 状态码列出的 Compliance API 错误响应，以及每种错误的原因和修复方法。
---

<Note>
  要启用 Compliance API，请参阅[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access)。
</Note>

本页按 HTTP 状态码列出常见的 Compliance API 错误响应，以及每种错误的原因和修复方法。

Compliance API 以 [Claude API 错误](https://platform.claude.com/docs/zh-CN/api/errors)中所述的标准格式返回错误：一个非 2xx 状态码、一个 `request-id` 响应头，以及一个 JSON 正文，其中包含带有 `type` 和 `message` 的 `error` 对象。当您向支持团队上报问题时，请附上 `request-id` 响应头的值。

```json
{
  "error": {
    "type": "permission_error",
    "message": "Missing required scopes. Got: ['read:compliance_activities'] Needed one of: ['read:compliance_user_data', 'read:org_audit']"
  }
}
```

在本页中，本地会话（local sessions）运行在用户的机器上，远程会话（remote sessions）运行在云端；请参阅[检索会话对话记录](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions)。

请根据 HTTP 状态码和 `error.type` 进行匹配，而不是根据消息字符串。消息足够稳定，可以复制到运维手册中，但可能会随时间被改写；状态码和类型值是 API 契约的一部分。少数共享相同状态码和类型的响应，在响应携带错误代码时通过 `error.details.error_code` 中的错误代码加以区分，否则通过其消息区分；每种情况都会在适用之处特别说明。

下表说明是否应重试。后面的每个章节都展示了原文错误正文和修复方法。

| 状态 | 是否重试？ | 何时 |
| ----- | ----- | ----- |
| [400 Bad Request](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#400-bad-request) | 否 | 修正请求，或者如果消息表明 Compliance API 未启用，则启用它，然后重新发送。如果 `error.details.error_code` 为 `transcript_page_read_limit_exceeded`（消息表明会话记录的某一页太大而无法读取），请不要重新发送相同的请求；[记录页面过大](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#transcript-page-too-large)说明了应改为如何处理。如果该代码为 `api_key_not_restricted_to_organization`，请按照[密钥未限定于该组织](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#key-not-restricted-to-the-organization)中的说明创建新密钥。 |
| [401 Unauthorized](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#401-unauthorized) | 否 | 密钥无法识别、已被停用或已过期；重新启用或替换密钥，然后重新发送。 |
| [403 Forbidden](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#403-forbidden) | 否 | 创建一个带有所缺作用域的密钥或使用正确的密钥类型，然后重新发送。对于项目或文件删除返回的 403，另请参阅[删除被组织设置拒绝](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#delete-refused-by-organization-settings)。 |
| [404 Not Found](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#404-not-found) | 通常否 | 如果消息中指明了某个资源，则通常表示该资源已被删除或从未存在；请将其从您的队列中移除。有关例外情况，请参阅[含义不同的 404](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#404-not-found)。 |
| [409 Conflict](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#409-conflict) | 否 | 请求与资源的当前状态冲突；解决冲突（例如解除子资源的关联），然后重试。 |
| [429 Too Many Requests](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#429-too-many-requests) | 是，在 `retry-after` 之后 | 等待 `retry-after` 中指定的秒数，然后重试；不要推进您的游标。 |
| [500 Internal Server Error](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#500-internal-server-error) | 取决于 `x-should-retry` | 重试前请检查 `x-should-retry` 响应头。 |
| [502, 503, 504, 529](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#500-internal-server-error) | 是，使用退避 | 这些错误是暂时性的。请使用指数退避进行重试，但当 `x-should-retry` 为 `false` 时不要重试。有关例外情况，请参阅[本地会话暂时不可用](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#local-sessions-temporarily-unavailable)、[删除未执行](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#delete-not-run)以及 [Security posture 错误](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/results-reference#handle-errors)。 |

## 400 Bad Request

请求在语法上有效，但服务器拒绝了某个参数或请求头，或者该组织未启用 Compliance API。请修正消息中指出的原因并重新发送。有一种 400 有所不同：[记录页面过大](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#transcript-page-too-large)。即使每个参数都有效，本地会话消息端点也可能针对非常大的会话的某一页返回此错误。该错误的条目说明了应如何处理，而不是重新发送。

### Compliance API 未启用

**类型：** `invalid_request_error`

```text wrap
Compliance API is not enabled for this organization
```

**原因：** 密钥有效，但该密钥所属的组织或父组织未启用 Compliance API。在启用该 API 之前，每个端点都会返回此响应；如果管理员关闭了该 API，也会再次返回此响应。

例外情况是[带有 Enterprise Frontier Safeguards 的关联 Claude Console 组织](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#linked-organizations-with-efs)。当其父组织的 Compliance API 处于关闭状态时，该处列出的端点对其仍可正常使用。

**修复：** 按照[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api) 启用 Compliance API，然后重新发送请求。

### 密钥未限定于该组织

**类型：** `invalid_request_error`

**错误代码：** `api_key_not_restricted_to_organization`，在 `error.details.error_code` 中返回

```text wrap
The Compliance API is on for this organization and off for its parent organization, and this key is not restricted to this organization. Create a new key restricted to this organization.
```

**原因：** 该密钥是在[带有 Enterprise Frontier Safeguards 的关联 Claude Console 组织](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#linked-organizations-with-efs)中创建的，且创建时间早于 Compliance API 单独为该组织开启之时。此类密钥可以涵盖父组织下的每个组织。

**修复：** 在该组织中[创建一个新的 Console Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#create-an-admin-api-key)，然后重新发送请求。新密钥仅限于该组织。

### 缺少版本请求头或版本请求头无效

**类型：** `invalid_request_error`

```text wrap
anthropic-version: header is required
```

```text wrap
anthropic-version: "2026-10" is not a valid version
```

**原因：** 第一条消息表示请求省略了 `anthropic-version` 请求头。只有部分端点会返回此消息，例如 [Security posture 端点](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/results-reference#request)。有关其他端点的处理方式，请参阅[版本控制](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api#versioning)。第二条消息表示该值为空或不是可用的版本。每个端点都会返回此消息，其中会回显所发送的值。

**修复：** 在每个请求中，将 `anthropic-version` 设置为 [API 版本](https://platform.claude.com/docs/zh-CN/api/versioning)中列出的某个版本。

### 未知的查询参数

**类型：** `invalid_request_error`

```text wrap
Unknown query parameter: 'created_at[gte]'. Did you mean 'created_at.gte'?
```

**原因：** 请求中包含了端点未定义的查询参数；Compliance API 会拒绝无法识别的参数，而不是忽略它们。消息会指出该参数的名称；对于相近的错误写法（例如用方括号表示法代替点号，或缺少 `[]` 后缀），消息还会建议正确的参数名称。

**修复：** 使用端点对应的 [Compliance API 参考](https://platform.claude.com/docs/zh-CN/api/compliance)页面中列出的参数名称。范围筛选器使用点号表示法（例如 `created_at.gte`），数组筛选器需要 `[]` 后缀（例如 `activity_types[]`），分页参数则根据端点不同为 `after_id`、`before_id` 或 `page`。[Safety Cases API](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api) 是例外：其范围筛选器使用方括号（例如 `updated_at[gte]`）。

### 无效的参数值

**类型：** `invalid_request_error`

```text wrap
limit: Input should be less than or equal to 1000
```

```text wrap
created_at.gte: Input should be a valid datetime or date, invalid character in year
```

```text wrap
activity_types[].0: Input is not one of the permitted values.
```

**原因：** 某个查询参数的值未通过验证。消息以参数名称开头（对于数组参数，后面会跟上元素的位置），然后说明未满足的约束条件。上面展示了三种常见情况：`limit` 超过了端点的最大值（消息中的数字即该端点的最大值）；`created_at.*` 或 `updated_at.*` 的值无法解析为日期或时间戳；`activity_types[]` 的值不是受支持的活动类型。

**修复：** 修正消息中指出的参数。每个列表端点都有各自的 `limit` 范围；请参阅相应 [Compliance API 参考](https://platform.claude.com/docs/zh-CN/api/compliance)页面中的参数约束。请以 RFC 3339 格式发送时间戳，并带有明确的 UTC 偏移量，例如 `2024-03-01T00:00:00Z` 或 `2024-03-01T00:00:00+00:00`；本地会话列表会拒绝不带偏移量的时间戳（`created_at.gte: Input should have timezone info`）。有关受支持的 `activity_types[]` 值，请参阅[查询合规活动](https://platform.claude.com/docs/zh-CN/api/compliance/activities/list)。

当您同时提供下限（`created_at.gte` 或 `created_at.gt`）和上限（`created_at.lt` 或 `created_at.lte`），且上限不晚于下限时，本地会话列表（`GET /v1/compliance/apps/sessions/local`）也会返回 400 `invalid_request_error`。仅当 `created_at.gte` 与 `created_at.lte` 搭配使用时才允许上下限相等。消息会指出这两个参数，例如：

```text wrap
created_at.lt must be strictly after created_at.gte.
```

```text wrap
created_at.lte must be at or after created_at.gte.
```

请发送晚于下限的上限，或省略其中一个边界。

会话记录端点（`GET /v1/compliance/apps/sessions/local/{session_id}/messages` 和 `GET /v1/compliance/apps/sessions/remote/{session_id}/messages`）以相同方式验证其截断参数：`tool_use_input_max_bytes` 和 `tool_result_max_bytes` 均接受正的字节数或 `-1`（服务器最大值），因此诸如 `0` 之类的值会返回相同的 400 `invalid_request_error`。

### 无效的分页游标

**类型：** `invalid_request_error`

```text wrap
Invalid activity_id format: 'activity_invalid123'
```

```text wrap
Invalid pagination cursor for 'after_id'
```

**原因：** 某个 “pagination cursor”（分页游标）无法解码。在活动源上，如果 `after_id` 或 `before_id` 的值既不是 API 签发的游标，也不是格式正确的活动 ID，则返回第一个正文，其中会回显所发送的值。在聊天和聊天消息端点上，如果 `after_id` 或 `before_id` 的值无法解码，则返回第二个正文，其中会指出该参数的名称。

**修复：** 将分页游标视为不透明字符串。始终复制上一页返回的 `first_id` 或 `last_id` 值；当 `has_more` 为 `false` 时停止。不要根据对象 ID 构造游标。

目录、项目和会话端点（组织、用户、角色、角色权限、组、组成员、项目、项目附件、本地和远程会话以及会话消息）使用不透明的 `page` 令牌进行分页，而不是 `after_id` 和 `before_id`。同样的建议也适用：原样传递上一个响应中的 `next_page` 值，并在 `has_more` 为 `false` 时停止（对于不返回 `has_more` 的会话端点，则在 `next_page` 为 `null` 时停止）。格式错误的 `page` 令牌会返回与格式错误的 `after_id` 或 `before_id` 相同的 400 `invalid_request_error`，但消息内容因端点而异。

两个分页的本地会话端点（列表端点和消息端点）对任何无法解码的 `page` 值返回以下 400 `invalid_request_error`。示例包括在您存储后被截断或修改的令牌，以及由其他端点或在其他父组织下签发的令牌。在本地会话消息端点（`GET /v1/compliance/apps/sessions/local/{session_id}/messages`）上，每个 `page` 游标还绑定到其签发时对应的会话和 `order`，因此为其他会话或排序顺序签发的游标会返回相同的正文：

```text wrap
The page parameter is not a valid cursor for this request.
```

messages 端点上的游标还会在遍历（walk，即对各页的一次完整遍历）开始 24 小时后过期。过期的游标会返回：

```text wrap
The page cursor has expired. Restart the walk without a page parameter; results will reflect the current retention boundary.
```

对于第一个正文，请将上一响应中未经修改的 `next_page` 值重新发送到签发它的端点和会话。对于过期的游标，请在不带 `page` 参数的情况下重新开始；新的遍历反映其开始时生效的保留边界，因此在此期间已超出保留期的消息将不再返回（请参阅[检索本地会话对话记录](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-a-local-session-transcript)）。

### 无效的项目筛选器

**类型：** `invalid_request_error`

```text wrap
project_ids[] holds a value that is not a valid project id.
```

```text wrap
project_ids[] does not take this kind of project yet. Each session names its project in claude_project_id.
```

```text wrap
project_ids[] cannot be combined with user_ids[].
```

```text wrap
project_ids[] requires exactly one organization_ids[] value.
```

```text wrap
The projects in project_ids[] have too many sessions to list by project. Send fewer projects, or list without project_ids[]: each session names its project in claude_project_id.
```

**原因：** 调用 `GET /v1/compliance/apps/sessions/remote` 时使用了其无法应用的 `project_ids[]` 筛选器。第二个正文表示某个值是经典项目的 ID。该筛选器仅接受新版项目体验中项目的 ID。最后一个正文表示所指定的项目合计包含超过 5,000 个会话。当请求只指定一个项目时，该正文的第二句以 `List without project_ids[]` 开头。

**修复：** 遵循[列出项目的会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#list-a-projects-sessions)中的规则。其中两个正文有各自的修复方法：

* 对于第二个正文，请不带该筛选器进行列出。根据每个会话的 `claude_project_id` 进行匹配。
* 对于最后一个正文，请执行相同操作，或发送更少的项目。

如该章节所述，不带筛选器的列表会遗漏一些会话。

### 无效的远程会话排序或筛选器

**类型：** `invalid_request_error`

```text wrap
order_by=updated_at requires updated_at.gte or updated_at.gt, and allows no other filter except organization_ids[].
```

```text wrap
With order_by=updated_at, updated_at.gte or updated_at.gt must be within the last 30 days. To read older sessions, use order_by=created_at.
```

```text wrap
updated_at filters require order_by=updated_at, which takes updated_at.gte and updated_at.gt.
```

**原因：** 调用 `GET /v1/compliance/apps/sessions/remote` 时使用了其 `order_by` 值不允许的筛选器。或者调用时使用了 `order_by=updated_at` 但未提供 `updated_at.gte` 或 `updated_at.gt`，或者首页边界早于 30 天前。

**修复：** 遵循[轮询有新活动的会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#poll-for-sessions-with-new-activity)中的规则。要读取较旧的会话，请按默认顺序列出。上限（`updated_at.lt` 和 `updated_at.lte`）不可用。

### 无效的文件 ID

**类型：** `invalid_request_error`

```text wrap
Invalid claude_gen_file_id format: 'claude_file_01Qm7RzKdTgWnYbVx3HcLpE5'
```

```text wrap
Invalid claude_file_id format: 'claude_gen_file_01TbR8wAcCeFhJkLnPqStUvX'
```

**原因：** 路径中的 ID 不是该端点所接受的格式。生成文件端点（`/v1/compliance/apps/chats/generated-files/*`）仅接受 `claude_gen_file_...` ID，对于任何其他值都会返回第一个正文。文件端点（`/v1/compliance/apps/chats/files/*`）仅接受 `claude_file_...` ID 以及新版项目体验中文件的 `claude_proj_file_...` ID，并对于任何其他值都返回第二个正文。聊天消息上的 `generated_files` 数组可能同时包含 `claude_gen_file_...` 和 `claude_file_...` ID。

**修复：** 根据 ID 的前缀来选择端点，而不是根据 ID 所来自的数组；请参阅[检索文件和 artifacts](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#retrieve-files-and-artifacts)。如果前缀已与端点匹配，则说明该 ID 被截断或修改；请从返回该 ID 的响应中重新复制。

### 记录页面过大

**类型：** `invalid_request_error`

**错误代码：** `transcript_page_read_limit_exceeded`，在 `error.details.error_code` 中返回

```text wrap
This page of the session's transcript is too large to read, and retrying will not help. If you are reading newest first (order=desc), read this session oldest first instead: omit the order and page parameters, then follow next_page.
```

**原因：** `GET /v1/compliance/apps/sessions/local/{session_id}/messages` 可能会针对非常大的会话的某一页返回此错误。只有此端点会返回此错误。它与其他 400 共享 `invalid_request_error` 类型，因此请通过其错误代码来识别它，而不是通过可能被改写的消息文本。

**修复：** 不要重试该请求。如果请求使用了 `order=desc`，请改为从最旧的开始读取该会话：

* 不带 `order`（或使用 `order=asc`）且不带 `page` 重新开始该会话的遍历（对其各页的一次完整读取；请参阅[检索本地会话对话记录](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-a-local-session-transcript)），并跟随 `next_page` 直到其为 `null`。您已从最新优先读取中存储的消息保持相同的 `id`，因此请根据 `id` 去重。
* 为此次遍历将客户端的请求超时设置为至少 5 分钟。
* 降低 `limit` 并不是避免此错误的可靠方法。

如果最旧优先的请求也返回此错误，同样不要重试。保留您已读取的页面，将该会话记录为不完整，继续导出其余内容，并联系您的 Anthropic 代表，附上 `request-id` 响应头。

## 401 Unauthorized

请求携带的 Compliance Access Key（`sk-ant-api01-...`）或 Admin API 密钥（`sk-ant-admin01-...`）未能通过身份验证。如果请求未携带密钥，或携带的是其他类型的密钥，则除组织设置和 Security posture 端点外，所有端点都会改为返回 404（[请求未通过身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#request-not-authenticated)）。权限范围不正确的有效密钥会返回 [403 Forbidden](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#403-forbidden)。

发送访问令牌的被标记消息读取请求无需密钥。当令牌无效、已过期或已被撤销时，它会返回 401 错误。有关修复方法，请参阅[消息读取返回 401 错误](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting#read-401)。

### API 密钥无效、已停用或已过期

**类型：** `authentication_error`

```text wrap
API key is invalid.
```

```text wrap
API key has been deactivated.
```

```text wrap
API key has expired.
```

**原因：** `API key is invalid.` 表示发送的值与任何可用的密钥都不匹配，例如因为该值在存储时被截断或修改。`API key has been deactivated.` 表示该密钥已被禁用或删除。`API key has expired.` 表示 Console Admin API 密钥已超过其过期日期；Compliance Access Key 在创建时不设置过期日期。

**修复：** 按如下方式处理每条消息：

* 对于 `API key is invalid.`，请将客户端发送的值与创建密钥时您存储的密钥值进行比较。完整的密钥值只显示一次，因此如果您存储的副本有误，请创建新密钥。
* 对于 `API key has been deactivated.`，如果密钥只是被禁用，请重新启用它。Compliance Access Key 在 claude.ai 的 [API 设置](https://claude.ai/admin-settings/api-access)页面（**组织设置**下的 **API**）中重新启用。Console Admin API 密钥在 Claude Console 的[管理员密钥](https://platform.claude.com/keys/admin-keys)页面（`platform.claude.com/keys/admin-keys`）中重新启用。如果您的父组织已加入 [Centralized Management](https://support.claude.com/en/articles/18232924-get-started-with-centralized-management)，则由父组织所有者重新启用适用于所有组织的密钥。所有者在 [admin.claude.com 的 API 密钥页面](https://admin.claude.com/api-keys)上执行此操作。已删除的密钥无法恢复，因此请创建新密钥。
* 对于 `API key has expired.`，请创建新密钥。

要将您的集成切换到新密钥，请参阅[管理和轮换密钥](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#manage-and-rotate-keys)。

## 403 Forbidden

`x-api-key` 中的密钥有效，但不具备端点所接受的 “scope”（作用域）。原样消息会显示该密钥具备的作用域以及端点接受的作用域，因此您无需打开 Claude Console 或 claude.ai 即可检查它们：

* **`Got:`** 该密钥具备这些作用域。
* **`Needed one of:`** 读取端点接受这些作用域中的任意一个。
* **`Needed:`** 删除端点需要此作用域。

在读取端点上，`Needed one of:` 列表还包括 `read:org_audit`。这一只读审计作用域涵盖所有 Compliance API 读取端点（请参阅 [Enterprise Admin API 密钥作用域](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-admin-api-key-scopes#across-several-apis)）。

Compliance Access Key 的作用域在创建后不可更改。要添加作用域，请创建新密钥。

独立的 Claude Console 组织是指没有父组织的组织。它无法创建 Compliance Access Key，因此需要此类密钥的修复方法不适用于它。借助在 Compliance API 启用期间创建的 Console Admin API 密钥，它可以查询活动源。

在 Safety Cases API 上，修复方法取决于您请求的内容：

* **Safety Cases：** 在该 API 对您的组织可用期间创建一个 [Console Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#create-an-admin-api-key)。较早创建的密钥会收到 403 错误。
* **被标记消息：** 此错误可能有其他原因和消息。请参阅[消息读取返回 403 错误](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting#read-403)。

对于新版项目体验中的项目，项目删除和文件删除还可能返回与作用域无关的 403。它通常带有错误代码。请参阅[删除被组织设置拒绝](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#delete-refused-by-organization-settings)。

### 作用域不足：活动源

**类型：** `permission_error`

```text wrap
Missing required scopes. Got: ['read:compliance_user_data'] Needed one of: ['read:compliance_activities', 'read:org_audit']
```

**原因：** 使用了不带 `read:compliance_activities` 的密钥调用 `GET /v1/compliance/activities`。导致此错误的常见途径有两种：

* Compliance Access Key（`sk-ant-api01-...`）在创建时未包含 `read:compliance_activities` 作用域。
* Console Admin API 密钥（`sk-ant-admin01-...`）是在组织未启用 Compliance API 时创建的。在 Compliance API 未启用时创建的密钥不具备该作用域；请参阅[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api)。

**修复：** Compliance Access Key 的作用域在创建后不可更改。创建一个包含 `read:compliance_activities` 的新密钥，或使用 Console Admin API 密钥。有关 Admin API 密钥在何种条件下具备此作用域，请参阅[您需要哪种密钥？](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#which-key-do-you-need)。

### 作用域不足：组织数据

**类型：** `permission_error`

```text wrap
Missing required scopes. Got: ['read:compliance_user_data'] Needed one of: ['read:compliance_org_data', 'read:org_audit']
```

**原因：** 使用了不带 `read:compliance_org_data` 的密钥调用组织、角色、群组或有效设置端点，或 Security posture 端点。导致此错误的常见途径有两种：

* Compliance Access Key（`sk-ant-api01-...`）在创建时未包含 `read:compliance_org_data` 作用域。
* 使用了 Console Admin API 密钥（`sk-ant-admin01-...`）。在 Claude Console 的[管理员密钥](https://platform.claude.com/keys/admin-keys)页面上创建的密钥无法具备 `read:compliance_org_data`，因此无法读取组织元数据。

**修复：** [创建一个新的 Compliance Access Key](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api)，并选中 `read:compliance_org_data`。

### 已停用的作用域：组织设置

**类型：** `permission_error`

```text wrap
Missing required scopes. Got: ['read:compliance_org_settings'] Needed one of: ['read:compliance_org_data', 'read:org_audit']
```

**原因：** `read:compliance_org_settings` 作用域已停用，不会授权任何请求。`GET /v1/compliance/organizations/{organization_id}/settings` 需要 `read:compliance_org_data`，与其他组织端点相同的作用域。仅具备 `read:compliance_org_settings` 的 Compliance Access Key 在每次调用设置端点时都会返回此错误。创建密钥时，您无法选择或授予已停用的作用域。

**修复：** Compliance Access Key 的作用域在创建后不可更改。[创建一个新的 Compliance Access Key](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api)，并选中 `read:compliance_org_data`，更新您的集成以使用它，然后删除旧密钥。已具备 `read:compliance_org_data` 的密钥不受此次停用的影响。

### 作用域不足：用户数据

**类型：** `permission_error`

```text wrap
Missing required scopes. Got: ['read:compliance_activities'] Needed one of: ['read:compliance_user_data', 'read:org_audit']
```

**原因：** 使用了不带 `read:compliance_user_data` 的密钥调用聊天、消息、文件、Artifacts、项目、会话、组织用户、用户偏好设置或群组成员端点。导致此错误的常见途径有两种：

* Compliance Access Key（`sk-ant-api01-...`）在创建时未包含 `read:compliance_user_data` 作用域。
* 使用了 Console Admin API 密钥（`sk-ant-admin01-...`）。在 Claude Console 的[管理员密钥](https://platform.claude.com/keys/admin-keys)页面上创建的密钥无法具备 `read:compliance_user_data`。

**修复：** 使用在 claude.ai 中创建并选中 `read:compliance_user_data` 的 [Compliance Access Key](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api)。如果该请求确实应仅限于活动源，请改为将 Admin API 密钥指向 `GET /v1/compliance/activities`。

### 作用域不足：删除

**类型：** `permission_error`

```text wrap
Missing required scopes. Got: ['read:compliance_user_data'] Needed: ['delete:compliance_user_data']
```

**原因：** 使用了不带 `delete:compliance_user_data` 的 Compliance Access Key 调用聊天、文件、项目或代码 Artifacts 上的 `DELETE` 端点。

**修复：** [创建一个新的 Compliance Access Key](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api)，并选中 `delete:compliance_user_data`。删除作用域与 `read:compliance_user_data` 是分开的，以便只读审计密钥无法删除内容。

### 删除被组织设置拒绝

**类型：** `permission_error`

**错误代码：** `organization_requires_own_api_key` 或 `organization_compliance_restricted`，在 `error.details.error_code` 中返回

```text wrap
The project's organization has compliance settings under which only an API key created in that organization can delete this kind of project. Nothing was deleted.
```

```text wrap
One of the organizations your API key reaches has compliance settings that do not allow this kind of project to be deleted through the Compliance API, so this request cannot tell whether the project exists. Nothing was deleted.
```

**原因：** 阻止删除的是某个组织的合规设置，而不是密钥的作用域。以下任一调用都可能发生这种情况：

* 对新版项目体验中的项目调用 `DELETE /v1/compliance/apps/projects/{project_id}`
* 对该项目的某个文件调用 `DELETE /v1/compliance/apps/chats/files/{claude_file_id}`

上面展示的是项目删除的正文。文件删除的措辞有所不同，因此请通过错误代码来识别每个响应。

不带错误代码的 403 的消息可能以 `Your API key can delete this kind of` 开头。它表示该密钥只能在其自身所属的组织中执行删除，而该组织并不拥有此项目。

密钥可以在何处删除新版项目体验中的项目取决于密钥：

* 2026 年 6 月之后在 claude.ai 中创建的 Compliance Access Key 仅能在其创建时所在的组织中删除这些项目。
* [在 admin.claude.com 创建的](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#keys-under-centralized-management)密钥以及大多数适用于所有组织的较旧密钥，可以在您父组织下的任何组织中删除这些项目。

**修复：** 按如下方式处理每个响应：

* 对于 `organization_requires_own_api_key`，请使用仅涵盖该项目所属组织的 [Compliance Access Key](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api) 发送请求。
* 对于 `organization_compliance_restricted`，不要重试。如果您需要删除这些内容，请联系您的 Anthropic 代表。
* 对于不带错误代码的 403，请使用仅涵盖该项目所属组织的密钥发送请求。

`organization_compliance_restricted` 响应以及不带错误代码的 403 也可能出现在先前的调用已删除该项目之后。要检查该项目是否已不存在，请参阅[删除新版项目体验中的项目或文件](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience)。

## 404 Not Found

如果 404 的消息中指明了某个资源或资源类型，则表示路径中的 ID 不存在或已被删除。Compliance API 的删除操作是永久的，因此对先前已知的 ID 返回 404 通常意味着内容已不存在。它已被 Compliance API 删除调用或保留策略移除。对于文件或 Artifact，也可能是用户在 claude.ai 中删除了其所属聊天。

以下 404 含义不同：

* **仅为 `Not found`：** 请求未通过身份验证，或路径不存在。任何端点（包括列表端点）都可能返回此响应。请参阅[请求未通过身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#request-not-authenticated)。
* **Security posture 端点返回的仅为 `Not found` 的消息：** 它并不表示请求未通过身份验证。[Security posture 结果参考](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/results-reference#handle-errors)列出了其原因。
* **`Local sessions are not available.`：** 当这些端点对您的父组织不可用时，每次本地会话调用（包括列表调用）都会返回此消息。该响应与会话 ID 无关，并且可能是暂时的。请保留您队列中的 ID，并参阅[未找到本地会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#local-session-not-found)。
* **`pending` 远程会话的消息端点返回的 404：** 仍在预配中的会话尚无会话记录。在会话启动之前，其消息端点会返回 404。请参阅[未找到远程会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#remote-session-not-found)。
* **新版项目体验中的文件：** 文件最后一次保存之前的 ID 通常会返回 404，而该文件仍然存在。请参阅[未找到文件](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#file-not-found)。
* **新版项目体验中的项目：** 并非所有此类项目都会由该 API 返回，因此 404 并不能证明该项目或其文件已不存在。请参阅[删除新版项目体验中的项目或文件](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience)。

各修复方法中引用的活动类型字符串（例如 `claude_chat_created`）是可以传递给活动源 `activity_types[]` 筛选器的值。有关所有受支持的值，请参阅[查询合规活动](https://platform.claude.com/docs/zh-CN/api/compliance/activities/list)。

### 请求未通过身份验证

**类型：** `not_found_error`

```text wrap
Not found
```

**原因：** 请求未携带 Compliance API 接受的凭据。要么您未发送 API 密钥，要么密钥既不是 Compliance Access Key（`sk-ant-api01-...`）也不是 Console Admin API 密钥（`sk-ant-admin01-...`）。例如，开发者 API 密钥（`sk-ant-api03-...`）无法使用。

其状态、类型和消息与路径不存在时相同。它们与端点或任何资源 ID 无关。诸如 `GET /v1/compliance/activities` 之类的列表端点也会返回此正文。有两个端点对此类请求返回 401 `authentication_error`：`GET /v1/compliance/organizations/{organization_id}/settings` 和 Security posture 端点 `GET /v1/compliance/organizations/{organization_id}/security_posture`。在所有端点上，未能通过身份验证的 Compliance Access Key 或 Console Admin API 密钥都会改为返回 [401 Unauthorized](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#401-unauthorized)。

**修复：** 请按照与您的情况对应的步骤操作：

* **缺少密钥或密钥错误：** 在 `x-api-key` 请求头中发送密钥，并检查其是否以 `sk-ant-api01-` 或 `sk-ant-admin01-` 开头。有关密钥类型，请参阅[您需要哪种密钥？](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#which-key-do-you-need)。
* **被标记消息读取：** 请发送[被标记消息的访问令牌](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message)，而不是密钥。有关其他原因，请参阅[每次消息读取都返回 404 错误](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting#every-read-404)。
* **某个路径返回 `Not found` 而其他路径正常：** 如果请求头和密钥都正确，请对照 [Compliance API 参考](https://platform.claude.com/docs/zh-CN/api/compliance)检查该路径。
* **Security posture 端点：** 请改为参阅 [Security posture 结果参考中的错误](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/results-reference#handle-errors)。
* **透明度日志端点：** 使用有效密钥时，仅为 `Not found` 的消息可能表示不存在该密钥可读取的日志。请参阅[透明度日志指南中的错误](https://platform.claude.com/docs/zh-CN/manage-claude/access-transparency-log#errors)。
* **[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed) 和 [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)：** 请使用该平台的凭据而不是密钥。请参阅 [Compliance API 的工作原理](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api#how-the-compliance-api-works)。

### 未找到聊天

**类型：** `not_found_error`

```text wrap
Chat conversation not found: 'claude_chat_01H5CWunD7RpVJ5bHa8RCkja'
```

**原因：** 路径中的聊天 ID 与可通过 Compliance API 读取的聊天不匹配。该聊天可能已通过先前的 Compliance API 调用被硬删除，或被您组织的保留策略移除，也可能属于调用密钥无法读取的组织。用户在 claude.ai 中删除的聊天不会返回 404；它们仍然可读，`deleted_at` 已填充，但不包含其消息内容。

**修复：** 对照最近的 `claude_chat_created` 或 `claude_chat_viewed` 活动确认聊天 ID。如果活动是最近的而读取仍然失败，则该聊天已被硬删除（通过此 API 或因保留策略到期），或属于您密钥作用域之外的组织。

### 未找到文件

**类型：** `not_found_error`

```text wrap
File not found: 0d3b8f72-6c1e-4a59-b2de-7f4c9a1e5b60
```

```text wrap
No file is found with the provided id.
```

**原因：** 该文件 ID 在您的密钥可读取的组织中不存在，或者该文件已被删除。在 claude.ai 中删除聊天通常也会删除附加到该聊天的文件，尽管聊天本身仍会出现在列表中。有关例外情况，请参阅[删除后保留的内容](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#content-that-remains-after-a-delete)。

元数据、内容和删除端点返回的正文取决于 ID 类型：

* **`claude_file_...` ID：** 第一个正文。它通过文件的底层 UUID 来标识文件，而不是请求中发送的 ID。
* **`claude_proj_file_...` ID：** 第二个正文。每次保存都会为文件分配一个新 ID，因此最后一次保存之前的 ID 通常会返回此正文，即使该文件仍然存在。

**修复：** 按照 ID 类型对应的步骤操作：

* **`claude_proj_file_...` ID：** 使用 `GET /v1/compliance/apps/projects/{project_id}/attachments` 列出项目的附件，以找到该文件的当前 ID。
* **`claude_file_...` ID：** 与最近的 `claude_file_uploaded` 或 `claude_file_deleted` 活动进行核对。

核对时，还需检查该聊天的 `claude_chat_deleted` 活动，因为随聊天一起删除的文件没有 `claude_file_deleted` 活动。当您组织的保留策略删除某个聊天时，活动源不会记录 `claude_chat_deleted` 活动。

如果文件已被删除，则其内容已不复存在。其活动记录会在 6 年的保留期内保留在活动源中。

### 未找到生成的文件或 Artifact

**类型：** `not_found_error`

```text wrap
Generated file not found: 'claude_gen_file_01TbR8wAcCeFhJkLnPqStUvX'
```

```text wrap
Generated file content not found: 'claude_gen_file_01TbR8wAcCeFhJkLnPqStUvX'
```

```text wrap
Artifact version not found: 'claude_artifact_version_01KmNpQrSt3UvWxYz5AbCdEfG'
```

**原因：** 路径中的 ID 与任何可通过 Compliance API 读取的工具生成文件或 Artifact 版本都不匹配。生成文件的元数据端点返回第一个正文，内容端点返回第二个正文，两个 Artifact 端点都返回第三个正文。生成的文件和 Artifact 会随其所在的聊天一起被删除，包括用户在 claude.ai 中删除该聊天的情况。

**修复：** 使用[获取聊天消息](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/messages/list)查找该 ID 所来自的聊天。如果该聊天的 `deleted_at` 已填充，或者某个 `claude_chat_deleted` 活动指明了该聊天，则说明内容已不复存在；请将该 ID 从您的队列中移除。否则，请根据该聊天消息上的 `generated_files` 和 `artifacts` 数组确认该 ID。当您组织的保留策略删除某个聊天时，活动源不会记录 `claude_chat_deleted` 活动。

### 未找到项目

**类型：** `not_found_error`

```text wrap
No project is found with the provided id.
```

```text wrap
No project found with provided id, or it has already been deleted.
```

**原因：** 该项目 ID 不存在或已被删除。项目详情、附件和协作者端点返回第一个正文；`DELETE /v1/compliance/apps/projects/{project_id}` 返回第二个正文。

并非新版项目体验中的每个项目都会由该 API 返回，因此对于仍然存在的项目也可能出现这些错误。

**修复：** 与最近的 `claude_project_created` 或 `claude_project_deleted` 活动进行核对。即使项目本身已不存在，活动源仍会继续公开该项目的生命周期事件。当您组织的保留策略删除某个项目时，活动源不会记录 `claude_project_deleted` 活动。

### 未找到项目文档

**类型：** `not_found_error`

```text wrap
No project document found with the provided id.
```

```text wrap
No project document found with the provided id, or it has already been deleted.
```

**原因：** 该项目文档 ID 不存在或已被删除。文档内容和元数据端点返回第一个正文；`DELETE /v1/compliance/apps/projects/documents/{document_id}` 返回第二个正文。此错误适用于文本项目文档（`claude_proj_doc_...`），不适用于项目文件。

**修复：** 使用 `GET /v1/compliance/apps/projects/{project_id}/attachments` 列出当前附件。如果文档缺失，则说明它已被删除；如果您只需要元数据，可以通过 `claude_project_document_uploaded` 活动记录检索。活动记录会显示谁上传了该文档、何时上传以及上传到哪个项目，但不包含该文档的名称。

### 未找到本地会话

**类型：** `not_found_error`

```text wrap
Local session not found.
```

**原因：** 传递给 `GET /v1/compliance/apps/sessions/local/{session_id}` 或 `GET /v1/compliance/apps/sessions/local/{session_id}/messages` 的会话 ID 与可通过 Compliance API 读取的本地会话不匹配。在以下任一情况下，这两个端点都会返回这一条消息，而不区分具体原因：

* 该 ID 不是您的密钥可读取的组织中的会话（包括属于其他父组织的 ID）。
* 该会话从未存在过。
* 该会话启用了[零数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope)。
* 该会话的所有活动都已超过运行它的组织所适用的保留期限。

`Local session not found.` 响应没有暂时性的形式，因为本地会话没有预配（`pending`）状态；请对比[未找到远程会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#remote-session-not-found)，其中 `pending` 会话在启动之前会返回 404。如果会话 ID 不是格式正确的 `clls_` 标识符，则会改为返回 [400 Bad Request](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#400-bad-request)。

当本地会话端点本身对您的父组织不可用时，这些端点（包括列表端点）会返回一条不同的 404 消息 `Local sessions are not available.`。该响应不依赖于会话 ID；客户侧的任何密钥、作用域或设置都无法改变它，并且它可能是暂时的。两种响应都带有 `not_found_error` 类型；区分它们的是消息文本。

**修复：** 对照 `GET /v1/compliance/apps/sessions/local` 确认会话 ID；请参阅[用户机器上的会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-local-sessions)。如果该会话不再出现在列表中，则其内容已超出保留期（或该会话因其他原因不再位于您的密钥可读取的组织中），其记录无法检索；请将该 ID 从您的队列中移除。如果每次调用（包括列表调用）都返回 `Local sessions are not available.`，请保留您队列中的会话 ID，并在下一次计划运行时重试；如果该响应持续存在，请联系您的 Anthropic 代表并附上 `request-id` 响应头。

### 未找到远程会话

**类型：** `not_found_error`

```text wrap
Remote session not found.
```

**原因：** 传递给 `GET /v1/compliance/apps/sessions/remote/{session_id}/messages` 的会话 ID 与可通过 Compliance API 读取的会话记录不匹配。这会在以下任一情况下发生：

* 会话 ID（`cse_...`）不存在，或会话已被删除。
* 该会话属于您的密钥无法读取的组织。
* 会话的 `status` 仍为 `pending`：待处理的会话还没有记录，因此在会话启动之前，消息端点会返回 404。

如果会话 ID 不是格式正确的 `cse_` 标识符，则会改为返回 [400 Bad Request](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#400-bad-request)。

**修复：** 对照 `GET /v1/compliance/apps/sessions/remote` 确认会话 ID 及其 `status`；请参阅[云端会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-remote-sessions)。如果会话为 `pending`，请在其离开该状态后重试。如果该会话不再出现在列表中，则它已被删除，其记录无法检索。

### 未找到组织、角色或群组

**类型：** `not_found_error`

```text wrap
The "ce86b5f3-7c16-48b3-a9f3-e1d2c4b8a0f1" organization does not exist or the requester is not authorized to access it.
```

组织、角色和群组端点以标准错误格式返回 404 `not_found_error`。组织消息会指出 `org_uuid`；角色和群组消息是通用的（`Role not found.`、`Group not found.`）。当路径 ID（`org_uuid`、`role_id` 或 `group_id`）不存在或不再属于调用密钥可读取的树时，会发生这种情况。

**原因：** 路径中的 ID 与可通过 Compliance API 读取的记录不匹配。角色和群组可以被删除，组织可以从父树中取消关联。

**修复：** 对照相应的列表端点验证 ID，并对照[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)中最近的组织、角色或群组活动进行核对。

### 组织设置不可用

**类型：** `not_found_error`

```text wrap
organization `91012d09-e48b-438e-a489-1bebfd8fa6f9` not found in this organization's hierarchy
```

**原因：** `GET /v1/compliance/organizations/{organization_id}/settings` 在以下三种情况下返回此 404：

* `organization_id` 不是您的密钥所涵盖的组织之一。
* `organization_id` 不是有效的 UUID。
* 您的父组织未启用设置端点。

该端点在这三种情况下有意返回相同的正文，因此 404 不会透露组织是否存在。

**修复：** 对照[列出组织](https://platform.claude.com/docs/zh-CN/api/compliance/organizations/list)验证 ID。如果已知有效的组织 ID 仍返回 404，则设置端点未为您的父组织启用；请联系您的 Anthropic 代表。

## 409 Conflict

请求格式正确且已获授权，但与资源的当前状态冲突。正文带有 `invalid_request_error` 类型，400 响应也使用该类型，因此请通过 409 状态码而不是 `error.type` 来识别冲突。

### 项目有附加的聊天

**类型：** `invalid_request_error`

```text wrap
The "claude_proj_01KGp4eZNug9ri4kE35RSppq" project cannot be deleted as it has chats attached to it. Delete or detach all chats, and try deleting the project again.
```

**原因：** 对仍有聊天附加的经典项目（`is_coordinated` 为 `false`）调用了 `DELETE /v1/compliance/apps/projects/{project_id}`。

**修复：** 使用 `GET /v1/compliance/apps/chats?user_ids[]={user_id}&project_ids[]={project_id}` 列出项目的聊天（`project_ids[]` 筛选器需要至少一个 `user_ids[]` 值；请通过[列出组织用户](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data#list-organization-users)枚举 ID），使用 `DELETE /v1/compliance/apps/chats/{claude_chat_id}` 逐一删除，然后重试项目删除。

### 项目包含此 API 无法删除的会话

**类型：** `invalid_request_error`

```text wrap
The "chan_01Hq7ZkXw3Tn5vB8mRc2LdPy" project was not deleted as it has sessions attached to it that this API cannot delete.
```

**原因：** 对新版项目体验中的项目调用了 `DELETE /v1/compliance/apps/projects/{project_id}`。以下任一情况都可能导致此错误：

* 项目包含此端点无法删除的会话。例如连接到所有者计算机的线程，以及由其他用户拥有或发起的线程会话。
* 有聊天连接到所有者的计算机。
* 项目包含超过 5,000 个会话。

此请求未删除任何内容。先前针对该项目的请求所删除的会话仍保持已删除状态。

**修复：** 在消除原因之前，重试会返回相同的响应。对于连接到所有者计算机的线程，所有者可以执行以下操作之一：

* 在 Claude 中将计算机与该线程断开连接。
* 解决该线程。
* 删除该线程。

然后，再次发送删除请求。

在大多数情况下，所有者可以改为在 Claude 中删除该项目。该删除操作也可能留下部分会话。

如果两种方法都不奏效，请联系您的 Anthropic 代表，并附上 `request-id` 响应头。

## 429 Too Many Requests

对 Compliance API 的请求限制为**每个[父组织](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api#how-the-compliance-api-works)每分钟 600 个请求**。该限制是一个在父组织下所有密钥（Compliance Access Keys 以及所有关联组织的 Admin API 密钥）之间以及所有 `/v1/compliance/*` 端点之间共享的预算。某些请求还会计入每个父组织的另一项限制。远程会话端点还有第二个请求预算，并且其列表对带有 `order_by=updated_at` 的请求有更低的限制。Security posture 端点有其自身更低的限制。对于没有父组织的独立 Claude Console 组织，这 600 个请求的预算适用于该组织本身，并在其 Admin API 密钥之间共享。如果您的集成需要更高的限制，请联系您的 Anthropic 代表。

有一种 429 与众不同：对于非常大的会话，本地会话消息端点可能会返回[服务器正忙于读取大型记录](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#server-busy-reading-large-transcripts)，这既不是 “rate limit”（速率限制），也不是对您组织的限制。本节末尾的相应条目说明了如何识别它以及应如何处理。

一旦您的 API 密钥通过身份验证，Compliance API 响应就会报告共享预算，以便您的客户端可以主动限流，而不是等待 429。Security posture 的响应以及带有 `order_by=updated_at` 的远程会话列表的响应则可以改为报告其自身的限制，如本节后文所述。每个响应都使用标准的[速率限制响应头](https://platform.claude.com/docs/zh-CN/api/rate-limits#response-headers)：

* `anthropic-ratelimit-requests-limit` 是每分钟的请求预算。
* `anthropic-ratelimit-requests-remaining` 是当前窗口中剩余的预算。
* `anthropic-ratelimit-requests-reset` 是窗口重置并恢复全部预算时的 RFC 3339 时间戳。

429 响应还带有一个 `retry-after` 响应头，其中包含发送下一个请求之前需要等待的秒数。该值可能在 `anthropic-ratelimit-requests-reset` 之外包含一个小的安全余量；请遵循 `retry-after`。

```http
HTTP/1.1 429 Too Many Requests
date: Tue, 21 Apr 2026 14:38:02 GMT
retry-after: 25
anthropic-ratelimit-requests-limit: 600
anthropic-ratelimit-requests-remaining: 0
anthropic-ratelimit-requests-reset: 2026-04-21T14:38:25Z
```

```json
{
  "error": {
    "type": "rate_limit_error",
    "message": "Compliance API rate limit of 600 requests per minute per parent organization has been exceeded. Retry after the time indicated by the retry-after header. Quote the request-id response header when contacting Anthropic support."
  }
}
```

**原因：** 您的请求耗尽了以下限制之一：

* 共享限制。您的父组织（或独立 Claude Console 组织）在 1 分钟窗口内向 `/v1/compliance/*` 发送了超过 600 个请求。该计数涵盖所有共享其预算的密钥。
* 远程会话端点的第二个请求预算。
* 远程会话列表针对 `order_by=updated_at` 的限制。
* Security posture 端点自身的限额。
* 您父组织的单独删除预算。新版项目体验中的项目或文件删除可能会耗尽该预算。

本节其余部分介绍第一项之后的各项限制。

**修复：** 等待 `retry-after` 响应头中的秒数，然后重试。如果该响应头不存在（例如被中间层剥离），请回退到指数退避（从 1 秒开始，加倍直至 60 秒）。不要在 429 时推进您的分页游标：失败的请求未返回任何数据，因此上一个成功页面的游标仍然正确。

身份验证失败的请求（缺失或无法识别的密钥，或使用 Claude API 密钥而非 Compliance Access Key 或 Admin API 密钥）会在速率限制器之前被拒绝，不消耗配额。缺少端点所需作用域的有效密钥会在返回 403 之前消耗一个配额单位。在 Security posture 上，作用域会在速率限制之前检查，因此该 403 不消耗配额。该端点还有其自身的更低限制，与共享限制一样以您的父组织为键。在该端点上，通过共享限制的请求也会计入该端点自身的限制，因此被该端点自身限制拒绝的请求仍然已占用共享限制中的一次请求。该端点的 `anthropic-ratelimit-requests-*` 响应头描述拒绝该请求的限制，否则描述剩余请求较少的那个限制。因 Security posture 对所请求的组织不可用、针对该组织 Security posture 页面已被关闭或该端点不为该组织提供服务而返回的 404 会同时计入两个限制。

[本地会话端点](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-local-sessions)仅计入共享限制。[远程会话端点](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-remote-sessions)在共享限制之上还有第二个请求预算，与共享限制一样以您的父组织为键。来自该预算的 429 带有一个始终为 `1` 的 `retry-after` 响应头（这是最短等待时间，而不是实际的重置时间）。该响应上的任何 `anthropic-ratelimit-*` 响应头描述的是共享限制而不是此预算，因此如果 429 重复出现，请使用指数退避。通过共享限制的带有 `order_by=updated_at` 的远程会话列表请求还会计入针对该排序的更低限制。其 `anthropic-ratelimit-requests-*` 响应头描述这两个限制中拒绝该请求的那个，否则描述两者中剩余请求较少的那个。有一种 429 并非来自任何请求预算：[服务器正忙于读取大型记录](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#server-busy-reading-large-transcripts)，只有本地会话消息端点会返回它。

新版项目体验中的以下删除操作，除共享限制外，还会计入您父组织的删除预算：

* 对新版项目体验中的项目执行的项目删除（`DELETE /v1/compliance/apps/projects/{project_id}`）
* 对其某个文件执行的文件删除（`DELETE /v1/compliance/apps/chats/files/{claude_file_id}`）

来自该预算的 429 带有值为 `1` 的 `retry-after` 响应头。这是最短等待时间，因此如果 429 重复出现，请使用指数退避。有关项目删除如何通过多次调用完成，请参阅[删除新版项目体验中的项目或文件](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience)。

如果您按计划轮询[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)，请将您的总请求速率（跨所有密钥、关联组织和并发工作进程）控制在共享限制以下。观察 `anthropic-ratelimit-requests-remaining`，以便在达到限制之前减速。有关在窗口轮询和游标驱动摄取之间进行选择，请参阅[设计您的合规集成](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-integration-patterns#choose-a-feed-consumption-pattern)。

### 服务器正忙于读取大型记录

**类型：** `rate_limit_error`

**错误代码：** `transcript_read_server_busy`，在 `error.details.error_code` 中返回

```text wrap
Too many large session transcripts are being read at once. This is not a limit on your organization. Retry this request after the number of seconds in the retry-after header.
```

**原因：** `GET /v1/compliance/apps/sessions/local/{session_id}/messages` 在返回非常大的会话的某一页时可能会返回此 429。只有此端点会返回此错误，并且无论 `order` 取哪个值都可能出现。它既不是速率限制，也不是对您组织的限制：它并不表示您超出了共享限制或任何其他请求预算。此错误与速率限制响应共享 429 状态码和 `rate_limit_error` 类型，因此请通过其错误代码来识别它，而不是通过消息文本，因为消息文本可能会被改写。

**修复：** 等待 `retry-after` 响应头中指定的秒数，然后原样再次发送相同的请求：保持相同的 `page` 值，如果原请求没有该值则同样不带。如果重试再次返回此错误，请以相同方式等待并重试。如果 `retry-after` 响应头不存在，则回退到指数退避（从 1 秒开始，每次加倍，最多 60 秒）。如果此错误在多次运行中持续出现，请联系您的 Anthropic 代表，并提供 `request-id` 响应头。

## 500 Internal Server Error

当故障是确定性的时，来自 Compliance API 的 500 会带有 `x-should-retry: false` 响应头。Anthropic SDK 会自动遵循此响应头。如果您使用的是对每个 5xx 都进行重试的通用 HTTP 重试库，请在 `x-should-retry` 为 `false` 时禁止重试；重试此错误在每次尝试时都会以相同方式失败。

不带 `x-should-retry: false` 标头的 500 是暂时性的。请使用指数退避进行重试（从 1 秒开始，逐次加倍，最长 60 秒）。这同样适用于 502、503、504 和 529 响应，但以下 503 除外：

* 一小部分[本地会话 503](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#local-sessions-temporarily-unavailable)。它们取决于组织的设置或加密密钥，而非负载。
* `error.details.error_code` 为 `deletion_not_run` 且带有 `x-should-retry: false` 的 503。请参阅[删除未执行](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#delete-not-run)。
* 代码为 `organization_data_location_unknown` 的 503。请参阅[删除未执行](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#delete-not-run)。
* Security posture 的 503，它可能针对某一个组织反复出现。请参阅 [Security posture 错误](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/results-reference#handle-errors)。

在新版项目体验的项目删除和文件删除上，不带错误代码的 503 表示删除可能已部分或全部执行。请像超时后那样重试。请参阅[删除新版项目体验中的项目或文件](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience)。

有关平台范围的重试语义，请参阅 [Claude API 错误](https://platform.claude.com/docs/zh-CN/api/errors)。

### 本地会话暂时不可用

**类型：** `overloaded_error`

```text wrap
The local-sessions index is temporarily unavailable. Try again shortly.
```

```text wrap
Captured content is temporarily unavailable. Try again shortly.
```

```text wrap
The local-sessions index cannot currently evaluate retention overrides for this page. Try again later.
```

```text wrap
The tags of one or more sessions can't be read right now. Try again after the number of seconds in the `Retry-After` header.
```

**原因：** [本地会话端点](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-local-sessions)返回带有以下正文之一的 503。四者共享 `overloaded_error` 类型，因此这是本页上少数需要通过消息文本而非 `error.type` 来区分情况的错误之一：

* `index is temporarily unavailable` 响应体表示由于负载或后端状况，会话列表暂时不可用。这是暂时性的。
* `Captured content` 响应体表示当前无法返回某个会话的对话记录内容。这通常也是暂时性的。在使用[客户管理的加密密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek)的组织中，如果某个页面包含您的客户管理密钥无法解密的内容（例如因为您禁用、撤销或销毁了该密钥，或者该密钥无法访问），messages 端点也会针对每个这样的页面返回此响应体。在这种情况下，只要该密钥无法使用，该错误就会一直存在。无论哪种情况，消息文本都相同，因此判断密钥是原因的唯一信号是该错误在该组织中反复出现。不可用的密钥永远不会被报告为 `not_captured`。
* `retention overrides` 响应体表示适用于所请求范围内一个或多个会话的保留或数据处理设置暂时无法评估。在 retrieve 和 messages 端点上，其内容为 `for this session`，而不是 `for this page`。它取决于运行该会话的组织的数据和设置，而非负载，并且可能会持续较长时间。
* `tags of one or more sessions` 正文表示该 API 无法读取某个[会话的标签](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#tags-on-a-local-session)。

**修复：** 按如下方式处理每个正文：

* 对于两个 `Try again shortly.` 正文，请使用指数退避重试，并且不要推进您的 `page` 游标，因为失败的请求未返回任何数据。
* 如果 `Captured content` 正文在使用客户管理密钥的组织的 messages 端点上持续重复出现，请将其视为持久性错误：停止遍历该组织的记录，并在您的密钥管理服务中检查密钥状态。其他关联组织中的记录以及所有地方的会话元数据均不受影响。如果您在之后的运行中重试，请在不带 `page` 的情况下重新开始每个会话的遍历，因为 messages 页面游标会在遍历的第一页之后 24 小时过期。
* 对于 `Try again later.` 正文，不要保持遍历处于打开状态等待其清除。在列表端点上，要么稍后通过不带 `page` 参数重新开始来重试（超过 24 小时的列表页面令牌仍被接受，但会根据当前保留边界重新评估，因此搁置的遍历可能会跳过会话），要么缩小 `created_at` 窗口直到请求成功，并在之后的运行中单独导出跳过的范围。在检索和 messages 端点上，跳过该会话 ID，继续进行其余的导出，并在之后的运行中重试该会话。messages 页面游标会在遍历的第一页之后 24 小时过期，因此当您返回该会话时，请在不带 `page` 的情况下重新开始该会话的遍历。
* 对于 `tags of one or more sessions` 正文，请使用指数退避重试，且等待时间至少为 `retry-after` 响应头中的秒数。不要推进您的 `page` 游标。

如果上述任何情况在多次运行中反复出现，请联系您的 Anthropic 代表，并提供 `request-id` 响应头。对于客户管理密钥的情况，仅当该密钥可用时错误仍然持续，才需要这样做。

对于服务范围的事件，请查看 [status.anthropic.com](https://status.anthropic.com)。

### 删除未执行

**类型：** `overloaded_error`

**错误代码：** `deletion_not_run`，在 `error.details.error_code` 中返回

```text wrap
The delete was not run, and nothing was deleted.
```

**原因：** 以下删除之一无法执行：

* 对[新版项目体验](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#the-new-projects-experience)中的项目执行的 `DELETE /v1/compliance/apps/projects/{project_id}`
* 对其某个文件执行的 `DELETE /v1/compliance/apps/chats/files/{claude_file_id}`

此请求未删除任何内容。但先前针对同一项目的请求可能已删除其部分会话。

这些端点还可能返回错误代码为 `organization_data_location_unknown` 且正文如下的 503：

```text wrap
Anthropic cannot establish where an organization's data is stored, so nothing was deleted.
```

**修复：** 检查 `x-should-retry` 响应头：

* 如果其为 `true`，请使用指数退避进行重试。该状况可能会持续一段时间。
* 如果其为 `false`，不要重试，因为重试会返回相同的响应。对于 `organization_data_location_unknown`，该响应头始终为 `false`。

先前的调用可能已经删除了该项目。要进行检查，请参阅[删除新版项目体验中的项目或文件](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience)。如果您仍需要删除这些内容，请联系您的 Anthropic 代表，并附上 `request-id` 响应头。

## 后续步骤

<CardGroup cols={2}>
  <Card title="Compliance API 常见问题" href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-faq">
    有关访问、作用域、保留和集成的常见问题。
  </Card>

  <Card title="Claude API 错误" href="https://platform.claude.com/docs/zh-CN/api/errors">
    平台范围的错误目录和重试语义。
  </Card>
</CardGroup>
