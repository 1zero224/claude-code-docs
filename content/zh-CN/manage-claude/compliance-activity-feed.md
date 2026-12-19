---
title: 查询活动源
url: https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed
description: 检索、筛选和分页浏览您组织的 Compliance API 活动源。
---

<Note>
  要启用 Compliance API，请参阅[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access)。
</Note>

<Check>
  **所需权限范围：** Compliance Access Key 或 Admin API 密钥上的 `read:compliance_activities`。

  带有此权限范围的 Compliance Access Key（`sk-ant-api01-...`）和 Admin API 密钥（`sk-ant-admin01-...`）均可调用活动源。有关每种密钥类型在何种条件下带有此权限范围，请参阅[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access)。
</Check>

Activity Feed（活动源）记录您组织内的身份验证、聊天、文件、项目、管理和平台活动，并按时间倒序返回这些活动。

* **可用性：** 活动在发生后 1 分钟内即可查询，但有两个例外。部分 `ccr_session_deleted` 活动需要更长时间；请参阅[了解 Activity 对象](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed#understand-the-activity-object)。Security posture 活动也可能需要更长时间；请参阅[将 Security posture 事件发送到您的 SIEM](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/send-events#run-it-on-a-schedule)。
* **保留期：** 活动保留 6 年。
* **不回填：** 记录从您的组织首次启用 Compliance API 时开始。更早的活动不会被回填。
* **Access Transparency：** 如果您的组织已注册[访问透明度](https://platform.claude.com/docs/zh-CN/manage-claude/access-transparency)，即使 Compliance API 处于关闭状态，这些事件也会被记录，因此活动源中可能包含一些在首次启用 Compliance API 之前发生的事件。

```bash cURL
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/activities?limit=1" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

```json Response
{
  "data": [
    {
      "id": "activity_01DeFgHjKmNpQrStUvWxYzAb",
      "created_at": "2026-04-10T08:09:10Z",
      "organization_id": "org_01Wv6QeBcDfGhJkLmNpQrSt8",
      "organization_uuid": "abcdef01-2345-6789-abcd-ef0123456789",
      "actor": {
        "type": "user_actor",
        "email_address": "user@example.com",
        "user_id": "user_01TuVwXyZaBcDeFgH2JkLmN4",
        "ip_address": "192.0.2.34",
        "user_agent": "Mozilla/5.0..."
      },
      "type": "claude_chat_created",
      "claude_chat_id": "claude_chat_01CdEfGhJkMnPqRsTuVwXyZa",
      "claude_project_id": "claude_proj_01KGp4eZNug9ri4kE35RSppq"
    }
  ],
  "has_more": true,
  "first_id": "activity_01DeFgHjKmNpQrStUvWxYzAb",
  "last_id": "activity_01DeFgHjKmNpQrStUvWxYzAb"
}
```

在 [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed) 和 [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws) 上，请使用该平台的基础 URL 和凭据，而不是密钥。请参阅 [Compliance API 的工作原理](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api#how-the-compliance-api-works)。

## 筛选活动

您可以按组织、执行者、活动类型进行筛选，也可以使用点分子参数 `created_at.gte`、`.gt`、`.lte` 和 `.lt` 按 `created_at` 时间窗口进行筛选。有关每个参数的类型和可接受的值，请参阅 [API 参考](https://platform.claude.com/docs/zh-CN/api/compliance/activities/list)。

可重复参数使用数组方括号查询语法：对每个值分别传递一次 `activity_types[]=...`、`actor_ids[]=...` 或 `organization_ids[]=...`。按 `organization_ids[]` 筛选的请求不会返回[属于账户的活动](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed#activities-that-belong-to-an-account)。要读取某个组织的登录和退出登录活动，请使用仅限于该组织的密钥；请参阅[复制到各个组织的活动](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed#activities-copied-to-each-organization)。

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/activities" \
  --data-urlencode "activity_types[]=claude_file_uploaded" \
  --data-urlencode "activity_types[]=claude_chat_created" \
  --data-urlencode "created_at.gte=2026-04-01T00:00:00Z" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

活动源会产生数百种不同的活动类型。有关 `activity_types[]` 可接受的完整值列表，请参阅 API 参考中的[查询合规活动](https://platform.claude.com/docs/zh-CN/api/compliance/activities/list)。

## 分页浏览结果

活动按从新到旧的顺序返回，`created_at` 相同时按活动 ID 排序，每个响应最多返回 `limit` 条结果（默认 100，最大 5,000）。有关完整的响应架构，请参阅 [API 参考](https://platform.claude.com/docs/zh-CN/api/compliance/activities/list)。

Compliance API 根据端点系列使用两种分页方案：

| 端点系列 | 排序顺序 | 方案 | 参数 |
| ----- | ----- | ----- | ----- |
| 活动 | 从新到旧 | 游标 | `after_id`、`before_id`（以 `first_id`、`last_id` 返回） |
| 聊天和聊天消息 | 从旧到新 | 游标 | `after_id`、`before_id`（以 `first_id`、`last_id` 返回） |
| 组织、项目、项目附件、用户、角色、角色权限、群组、群组成员 | 因端点而异 | 页面令牌 | `page`（以 `next_page` 返回） |
| 本地和远程会话及会话消息 | 会话从新到旧；消息默认从旧到新 | 页面令牌 | `page`（以 `next_page` 返回） |

文件不分页：它们按 ID 单独检索。

“Pagination cursor”（分页游标）和 “page token”（页面令牌）是不透明字符串：请原样传回。它们的内部格式并不稳定，解析它们的做法会在没有通知的情况下失效。每个请求中只能设置 `after_id` 或 `before_id` 其中之一，两种方案都会返回 `has_more`，以便您知道何时停止。会话端点（本地和远程）是例外：它们返回 `next_page` 但不返回 `has_more`，因此请在 `next_page` 为 `null` 时停止。

要分页浏览活动：

* 将响应中的 `last_id` 作为 `after_id` 传递，以按结果顺序前进到下一页。由于活动按从新到旧排序，下一页包含更早的条目。
* 将 `first_id` 作为 `before_id` 传递，以返回上一页。
* 当 `has_more` 为 `false` 时停止。在 `has_more` 为 `true` 时，一页中的活动数量也可能少于 `limit`。

游标参数决定翻页方向；端点的排序顺序决定时间方向。在这里，同一个 `after_id` 参数会获取更早的活动。聊天按从旧到新排序；有关其游标语义，请参阅[检索和删除聊天、文件和项目](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data)。

<Note>
  **游标可在重试时安全复用。** 来自成功返回页面的游标或页面令牌仍然有效； 失败的请求（5xx、超时、网络错误）不会推进您的位置。请使用相同的游标重试 相同的请求。只有在您存储了游标所指向之前的页面后，才移动到下一个游标。

  在较长的暂停期间，本地会话端点上的页面令牌是例外。在[本地会话消息端点](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-a-local-session-transcript)上，一次遍历的 `page` 令牌会在其第一页之后 24 小时过期（一次遍历是指对所有页面的一次完整浏览），因此请在该时间窗口内完成或恢复遍历，或者不带 `page` 参数重新开始。在[本地会话列表](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-local-sessions)上，较旧的 `page` 令牌仍会被接受，但会根据当前的保留边界重新评估，并可能跳过某些会话，因此也请在 24 小时内完成列表遍历。
</Note>

```bash cURL
# 获取第一页（最新的活动排在最前）。
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/activities?limit=2" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"

# LAST_ID 是第一次响应中的 last_id。将其原样传回即可获取下一页（更早的）。
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/activities" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21" \
  --data-urlencode "limit=2" \
  --data-urlencode "after_id=$LAST_ID"
```

生产环境中的 **“backfill”（回填）** 循环通过 `has_more` 和 `last_id` 驱动迭代，分页浏览更早的活动：

1. 从您存储的游标开始（或省略 `after_id` 以从头开始）。
2. 使用 `after_id=<last_id>` 分页浏览，直到 `has_more` 为 `false`。
3. 只有在存储了最终 `last_id` 所涵盖的每一页之后，才持久化该 `last_id`。

```text
cursor = stored_cursor
loop:
  if cursor is not null:
    page = GET /v1/compliance/activities?after_id={cursor}&limit=100
  else:
    page = GET /v1/compliance/activities?limit=100
  store(page.data)
  if page.last_id is not null:
    cursor = page.last_id
  if not page.has_more: break
persist(cursor)
```

## 了解 Activity 对象

`data` 中的每个条目都是一个 Activity，其顶层结构如下：

| 字段 | 类型 | 描述 |
| ----- | ----- | ----- |
| `id` | string | 活动的唯一标识符。 |
| `created_at` | RFC 3339 string | 活动发生的时间。 |
| `organization_id` | string 或 null | 活动发生所在的组织；对于不与组织关联的事件（例如[属于账户的活动](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed#activities-that-belong-to-an-account)），则为 `null`。对于[活动的副本](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed#activities-copied-to-each-organization)，则为该副本被复制到的组织。 |
| `organization_uuid` | string 或 null | 范围与 `organization_id` 相同，以 UUID 形式表示。 |
| `actor` | Actor 联合类型 | 执行该活动的人员或实体。请参阅下面的 actor 表。 |
| `type` | string | 活动类型，例如 `claude_chat_created`。 |
| *其他字段* | 不定 | 特定于类型的字段，例如聊天事件上的 `claude_chat_id` 或文件事件上的 `claude_file_id`。有关每种类型的字段列表，请参阅 API 参考中的[查询合规活动](https://platform.claude.com/docs/zh-CN/api/compliance/activities/list)。 |

`actor` 字段是一个 “discriminated union”（可辨识联合类型）。`type` 判别字段会告诉您存在哪些其他字段：

| `actor.type` | 出现时机 | 关键字段 |
| ----- | ----- | ----- |
| `user_actor` | 已登录的 claude.ai 或 Claude Console 用户执行了该操作。Anthropic 代表用户运行的进程也可能显示为此类型；请参阅此表后面的段落。 | `email_address`、`user_id`、`ip_address`、`user_agent` |
| `api_actor` | 某个请求使用客户签发的 API 密钥调用了 Claude API 或 Compliance API。对于 Compliance Access Key 和 Admin API 密钥，Compliance API 调用都会产生此 actor 类型。 | `api_key_id`、`ip_address`、`user_agent` |
| `admin_api_key_actor` | 组织管理员使用 Admin API 密钥管理用户、邀请、工作区或 API 密钥。 | `admin_api_key_id`、`ip_address`、`user_agent` |
| `unauthenticated_user_actor` | 操作发生在登录完成之前，例如 `sso_login_initiated`。 | `unauthenticated_email_address`、`ip_address`、`user_agent` |
| `anthropic_actor` | Anthropic 对组织执行了操作，例如通过内部工具。 | `email_address`（始终为 `null`；存在此字段是为了与 `user_actor` 保持结构一致，因为 Anthropic 操作人员不以个人电子邮件表示） |
| `system_actor` | 由 Anthropic 系统执行的自动后台处理，不涉及用户或客户凭据。 | `service`（可为 null；在已知时为执行该操作的自动化进程的名称） |
| `scim_directory_sync_actor` | 身份提供商（例如 Okta、Microsoft Entra ID 或 JumpCloud）通过 SCIM 目录同步推送了更改。 | `workos_event_id`、`directory_id`、`idp_connection_type`（可为 null；例如 `OktaSCIMV2`、`AzureSCIMV2`） |

`user_actor` 活动并不总是意味着该用户执行了操作。Anthropic 代表用户运行的进程可能会以该用户的 `user_actor` 身份出现，而不是 `system_actor`。

在记忆活动 `platform_memory_store_created`、`platform_memory_created`、`platform_memory_updated` 和 `platform_memory_deleted` 上，`ip_address` 为 `0.0.0.0` 表示未记录客户端地址。该值并不能表明是用户还是 Anthropic 执行了操作。

`claude_*_viewed` 活动表示某个 Claude 应用加载了内容，而不是某个人查看了该内容。诸如 `claude_chat_viewed`、`claude_file_viewed` 和 `claude_project_viewed` 之类的类型，会在 Claude 应用每次从 Anthropic 的服务器加载聊天、文件或项目时被记录。重复加载不会去重。网页版、桌面版和移动版应用会在不同时刻加载内容，有时在后台加载，并且可能在不加载的情况下显示缓存副本。因此，这些活动的计数因平台而异，并且与发送的消息数或查看的屏幕数并不对应。

缺少 `*_deleted` 活动并不意味着内容仍然存在。当您组织的保留策略删除聊天、项目或已发布的 artifact 时，活动源不会记录 `claude_chat_deleted`、`claude_project_deleted` 或 `claude_published_artifact_deleted` 活动。管理员对该策略的更改会作为 `claude_organization_settings_updated` 中的 `data_retention_periods` 更新进行记录。

`ccr_session_deleted` 活动记录云端会话的删除。在 Compliance API 或您的保留策略删除该会话的聊天后，该活动可能需要数小时或数天才会到达。其 `created_at` 是删除发生的时间，因此要收集它，请重新查询较早的时间窗口，并按 `id` 去重。因用户删除计划任务而被删除的会话不会产生此类活动；请参阅[计划任务的限制](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#limits-for-scheduled-tasks)。

诸如 `claude_organization_settings_updated` 之类的活动记录的是某人保存到设置的更改。当 Anthropic 更改某项设置的默认值时，活动源不会记录任何活动。要获取设置的当前值，请调用[获取有效组织设置](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data#get-effective-organization-settings)。

与文件、项目文档或工件相关的活动不包含其名称或标题。自 2026 年 9 月 24 日起，这些活动上的 `filename` 和 `title` 字段始终为 `null`、空字符串或被省略，包括在该日期之前记录的活动。要查找名称或标题，请使用带有 `read:compliance_user_data` 权限范围的 Compliance Access Key，将活动的 `claude_file_*`、`claude_proj_doc_*` 或 `claude_artifact_version_*` ID 传递给[检索文件和 artifacts](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#retrieve-files-and-artifacts)中对应的元数据端点。在文件、文档或工件被删除后，或者当活动没有此类 ID 时，您将无法查找名称或标题。

<Note>
  **构建向前兼容的处理程序。** 对无法识别的 `type` 和 `actor.type` 值直接透传，并忽略处理程序未预期的字段，这样在新的活动类型 发布时，您的集成仍能继续正常工作。
</Note>

## 复制到各个组织的活动

登录、退出登录以及部分设置更改会为您的[父组织](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api#how-the-compliance-api-works)记录一次。活动源还会为该活动适用的每个关联组织记录一份副本。[仅限于一个组织的密钥](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api)可读取其所在组织的副本。

活动源仅复制以下活动类型：

| 活动 | 类型 | 获得副本的关联组织 |
| ----- | ----- | ----- |
| 登录或退出登录 | `sso_login_succeeded`、`magic_link_login_succeeded`、`social_login_succeeded`、`user_logged_out` | 该成员所属的组织 |
| 登录失败 | `sso_login_failed`、`magic_link_login_failed` | 使用该电子邮件地址的成员所属的组织 |
| 安全设置更改 | `org_sso_toggled`、`org_domain_sso_enforcement_updated`、`org_connector_domain_guard_updated`、`org_compliance_api_settings_updated` | 该设置适用的每个组织 |

如果某项设置是从某个组织的设置页面更改的，则该组织拥有的是原始活动，而不是副本。

您使用的密钥决定请求是否返回副本：

* **单个组织的密钥：** 请求返回该组织的副本。
* **父组织的密钥：** 请求永远不会返回副本，即使按 `organization_ids[]` 筛选也是如此。要读取原始活动，请省略该筛选条件。

副本拥有自己的 `id`，其 `organization_id` 是该副本被复制到的组织。

活动源不会回填副本。2026 年 12 月之前的活动没有副本。

## 属于账户的活动

某些活动属于成员的账户，而不属于某一个组织，因此它们的 `organization_id` 为 `null`。活动源仅为电子邮件地址位于您的[父组织](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api#how-the-compliance-api-works)已验证域名下的成员记录这些活动。这些活动如下：

* 通过电子邮件链接或社交登录进行的登录：`magic_link_login_succeeded`、`social_login_succeeded`
* 退出登录：`user_logged_out`
* 账户删除：`account_deleted`
* 受信任设备：`trusted_device_enrolled`、`trusted_device_credential_rotated`、`trusted_device_revoked`
* “Step-up verification”（升级验证）：`step_up_authentication_succeeded`、`step_up_authentication_failed`、`step_up_credential_enrolled`
* 个人设置更改：`claude_user_settings_updated`

部分 `claude_user_settings_updated` 活动带有 `organization_id`。这些活动属于该组织，本节内容不适用于它们。SSO 登录活动（`sso_login_*`）不在此列表中。

在 2026 年 11 月 13 日 UTC 时间约 17:00 之前，活动源也可能为其他域名下的成员记录这些活动。这些活动会保留在活动源中。

只有[父组织的密钥](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api)才会返回这些活动。没有父组织的组织不会收到这些活动。单个关联组织的密钥则会返回[登录和退出登录活动的副本](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed#activities-copied-to-each-organization)。

要为其他域名下的成员记录这些活动，请验证这些域名。

如果这些活动是为位于您尚未验证的域名下的成员记录的，活动源会为其中的部分详细信息返回占位值。`ip_address` 为 `0.0.0.0`，`user_agent` 为 `UNKNOWN`。在 `claude_user_settings_updated` 中，每个 `previous_value` 和 `current_value` 均为 `null`。验证该域名可恢复其中大部分详细信息。

<Warning>
  如果您的父组织要求使用 SSO，那么新验证的域名也会要求使用 SSO，适用的产品相同。此后，所有电子邮件地址位于该域名下的人（无论是否为成员）都必须通过 SSO 登录。在这种情况下，任何未在您的身份提供商中设置的人都将无法登录。
</Warning>

要验证域名，请按照[设置单点登录 (SSO)](https://support.claude.com/en/articles/13132885-set-up-single-sign-on-sso) 中的 **Verify your domain(s)** 步骤操作。每个子域名单独计算：验证 `example.com` 并不涵盖 `eu.example.com`。记录从您验证域名时开始，活动源不会回填更早的活动。对于您无法验证其域名的成员（例如 `gmail.com`），活动源不会记录这些活动。

## 同意活动

无论同意活动（`user_consent_recorded`、`user_consent_revoked`）于何时记录，活动源仅在它们带有 `organization_id` 时才会返回这些活动。

## Microsoft Purview 敏感度标签（MIP 标签）

活动源会显示成员上传到聊天或项目中的文件的敏感度标签。请参阅 [Microsoft Purview 敏感度标签（MIP 标签）](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#sensitivity-labels)。

## 后续步骤

<CardGroup cols={2}>
  <Card title="API 参考" href="https://platform.claude.com/docs/zh-CN/api/compliance/activities/list">
    `GET /v1/compliance/activities` 的完整请求和响应架构，包括所有受支持的 `activity_types[]` 值。
  </Card>

  <Card title="检索和删除聊天、文件和项目" href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data">
    查询和删除您在活动源中找到的活动所对应的底层内容（需要 Compliance Access Key）。
  </Card>

  <Card title="设计您的合规集成" href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-integration-patterns">
    选择轮询或批量消费模式，并规划 SIEM 关联。
  </Card>

  <Card title="处理 Compliance API 错误" href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors">
    完整的错误目录。
  </Card>
</CardGroup>
