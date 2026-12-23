---
title: 检索和删除聊天、文件及项目
url: https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data
description: 通过 Compliance API 访问 claude.ai 组织的聊天内容、文件附件和项目。
---

<Note>
  本页面上的端点仅对 Claude Enterprise 组织可用。它们用于检索和删除 claude.ai 的聊天、文件和项目；Cowork 和 Claude Code 等应用中的会话记录请参阅[检索会话记录](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions)。请参阅[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access)。
</Note>

<Check>
  **所需作用域：** Compliance Access Key 上的 `read:compliance_user_data`。删除端点还需要 `delete:compliance_user_data`。

  **前提条件：** 在组织范围内列出聊天无需前提条件。若要将聊天列表筛选到特定用户，您需要从[列出组织用户](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data#list-organization-users)获取用户 ID。本页面上的其他端点直接接受资源 ID。
</Check>

本页面上的端点向合规审查人员公开 Claude Enterprise 的聊天内容、文件上传、项目和项目附件。它们支持 “eDiscovery”（电子取证）导出、“data loss prevention”（数据丢失防护），即 DLP 的执行，以及账户删除响应。聊天、文件和项目内容的保留时长取决于您组织的保留策略。当用户在 claude.ai 中删除聊天时，其消息内容、附加文件、工具生成的文件和 artifacts 会随之一并删除，但[删除后保留的内容](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#content-that-remains-after-a-delete)中所述的情况除外。Compliance API 仍会列出该聊天，其 `deleted_at` 字段已填充且 `name` 为空，并返回不含内容的消息。已被硬删除的聊天（通过 Compliance API 本身删除，或在组织的保留窗口到期后删除）无法检索。

这两个作用域仅授予在 claude.ai 中创建的 Compliance Access Key（`sk-ant-api01-...`）；请参阅[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access) 以配置一个。`read:compliance_user_data` 作用域涵盖检索操作；`delete:compliance_user_data` 仅在使用删除端点时需要。聊天、文件、项目和附件端点不对 Admin API 密钥（`sk-ant-admin01-...`）开放；使用 Admin API 密钥进行身份验证的调用会返回 [403 Forbidden](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#403-forbidden)。

本页面上的端点有两种分页方式；完整参考请参阅[分页结果](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed#paginate-results)。每个章节都会注明适用哪种方案。

## 检索聊天和消息

使用[列出聊天](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/list)分页浏览聊天元数据，然后使用[获取聊天消息](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/messages/list)获取单个聊天的完整消息内容。

统一 Claude 体验中的聊天与其他聊天一样由这些端点返回：在云端会话中继续进行的聊天会作为一个聊天返回。Claude 在其中完成的工作会出现在每条消息的 `content` 中，表现为 `tool_use` 块（工具的 `name` 和 `input`）和 `tool_result` 块（其输出，通过 `tool_use_id` 匹配）。`tool_result` 块也可能包含[保存在文件中的连接器文本](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#connector-text-in-files)。有关例外情况，请参阅[聊天消息不返回的内容](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#what-chat-messages-do-not-return)。

聊天列表端点默认采用整个组织范围：省略 `user_ids[]` 即可包含您的密钥所涵盖的所有聊天。添加 `order_by=updated_at` 可按最后更新时间排序。这种组合是导出聊天并保持导出内容最新的推荐方式，因为只需一个分页循环即可获取所有用户的新聊天、有新消息的聊天以及在 claude.ai 中被删除的聊天，而无需先枚举用户。以下请求列出自指定日期以来更新过的聊天。

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/apps/chats" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21" \
  --data-urlencode "order_by=updated_at" \
  --data-urlencode "updated_at.gte=2025-06-01T00:00:00Z" \
  --data-urlencode "limit=100"
```

```json Response
{
  "data": [
    {
      "id": "claude_chat_01H5CWunD7RpVJ5bHa8RCkja",
      "name": "Product Requirements Discussion",
      "created_at": "2026-04-10T08:09:10Z",
      "updated_at": "2026-04-10T09:10:11Z",
      "deleted_at": null,
      "href": "https://claude.ai/chat/abcdef01-2345-6789-abcd-ef0123456789",
      "model": "claude-opus-5-6",
      "organization_uuid": "91012d09-e48b-438e-a489-1bebfd8fa6f9",
      "project_id": null,
      "user": {
        "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
        "email_address": "user@example.com"
      },
      "tags": {
        "cost_code": "CC-4410"
      }
    }
  ],
  "has_more": true,
  "first_id": "eyJrIjogInVwZGF0ZWRfYXQiLCAidCI6ICIyMDI2LTA0LTEwVDA5OjEwOjExKzAwOjAwIiwgImlkIjogImFiY2RlZjAxLS4uLiJ9",
  "last_id": "eyJrIjogInVwZGF0ZWRfYXQiLCAidCI6ICIyMDI2LTA0LTEwVDA5OjEwOjExKzAwOjAwIiwgImlkIjogImFiY2RlZjAxLS4uLiJ9"
}
```

结果按 `order_by` 字段升序排序，最旧的在前，相同值时按 `id` 排序。分页使用[分页结果](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed#paginate-results)中描述的标准 `first_id`/`last_id`/`has_more` 游标字段。若要向前遍历到较新的聊天，请在下一次请求中将响应的 `last_id` 作为 `after_id` 传回。

这种向前遍历也是在多次运行之间保持导出内容最新的方法：保存最后一页的 `last_id`，并在下次运行时将其作为 `after_id` 从该位置继续。由于列表按 `updated_at` 排序，当聊天收到新消息、被移入或移出项目，或在 claude.ai 中被删除时，它会重新出现在您保存的游标之后。因此，每次增量运行都会同时返回全新的聊天以及此后以上述方式发生变化的较旧聊天。其他编辑（例如重命名）不保证会使聊天重新出现。请以聊天 `id` 为键对结果进行幂等处理，以应对这些重复出现的情况。重新出现且 `deleted_at` 已填充的聊天已没有可获取的内容，因此应将其视为已删除，而非已更新。

这些组织范围的查询有一些限制。游标是不透明的且与排序键绑定，因此在一个 `order_by` 值下签发的 `after_id` 在另一个值下会被拒绝并返回 400 错误。时间筛选边界也必须与排序键匹配：`updated_at.*` 边界应与 `order_by=updated_at` 搭配，`created_at.*` 边界应与默认的 `order_by=created_at` 搭配。不支持使用 `before_id` 向后分页，且 `project_ids[]` 筛选器不可用。完整的筛选器参考请参阅[列出聊天](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/list)。

如果要将列表范围限定为特定用户（例如，对指定保管人实施法律保留），请传入 1–10 个 `user_ids[]` 值。这些 ID 可通过[列出组织用户](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data#list-organization-users)获取。按用户筛选的查询始终按 `created_at` 排序（传入 `order_by=updated_at` 会返回 400 错误），并且同时支持 `after_id` 和 `before_id`。按 `project_ids[]` 筛选仅在这种按用户筛选的形式中可用。将 `user_ids[]` 与任何 `updated_at.*` 边界组合使用的方式已被弃用，2026 年 9 月 22 日之后将以 400 错误被拒绝。如需按更新时间使保管人集合保持最新，请在不带 `user_ids[]` 的情况下运行组织范围的 `order_by=updated_at` 遍历，并从其结果中选出这些保管人的聊天。对于按 `created_at` 排序的导出，请继续使用按用户筛选的列表。

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/apps/chats" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21" \
  --data-urlencode "user_ids[]=user_01WxYzAbCdEfGhJkMnPqRsTu" \
  --data-urlencode "created_at.gte=2025-06-01T00:00:00Z" \
  --data-urlencode "limit=100"
```

列表响应仅包含聊天元数据。若要获取实际的聊天内容、附加文件和内联 artifacts（Claude 在聊天中生成的结构化文档），请针对每个聊天 ID 继续调用消息端点：

```bash cURL
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/apps/chats/claude_chat_01H5CWunD7RpVJ5bHa8RCkja/messages" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

消息端点返回聊天的元数据以及按 `created_at` 排序的 `chat_messages` 数组。省略 `limit` 时，完整的消息集会在一个响应中返回；传入 `limit`、`after_id` 或 `before_id` 可对非常长的聊天进行分页。该端点还接受 `created_at.*` 和 `updated_at.*` 范围边界（`gt`、`gte`、`lt`、`lte`）以及 `order` 参数（`asc` 或 `desc`）。完整的参数列表请参阅[获取聊天消息](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/messages/list)。对于用户消息，`created_at` 是消息发送的时间；对于助手消息，它是 Claude 完成生成该消息的时间。每条消息都包含其文本内容，以及（如果存在）任何上传的文件（通常在用户消息上）、任何工具生成的文件，以及助手生成或更新的任何 artifacts（通常在助手消息上）：

```json Response
{
  "id": "claude_chat_01H5CWunD7RpVJ5bHa8RCkja",
  "name": "Product Requirements Discussion",
  "created_at": "2026-04-10T08:09:10Z",
  "updated_at": "2026-04-10T09:10:11Z",
  "deleted_at": null,
  "href": "https://claude.ai/chat/abcdef01-2345-6789-abcd-ef0123456789",
  "model": "claude-opus-5-6",
  "organization_uuid": "91012d09-e48b-438e-a489-1bebfd8fa6f9",
  "project_id": null,
  "user": {
    "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
    "email_address": "user@example.com"
  },
  "tags": {
    "cost_code": "CC-4410"
  },
  "chat_messages": [
    {
      "id": "claude_chat_msg_01VnBPkLmtj7YdW5QrXKEA8c",
      "role": "user",
      "created_at": "2026-04-10T08:09:10Z",
      "content": [
        {
          "type": "text",
          "text": "Can you help me draft requirements for our new dashboard feature?"
        }
      ],
      "files": [
        {
          "id": "claude_file_01UaT9wBcDfGhJkLmNpQrSv7",
          "filename": "dashboard_mockup_v1.pdf",
          "mime_type": "application/pdf",
          "size_bytes": 482133,
          "md5": "56367e4d2705cc9c025ad07424e944f0",
          "created_at": "2026-04-10T08:09:10Z"
        }
      ]
    },
    {
      "id": "claude_chat_msg_01M8tFcHwbQ2kY6NpEjRZv4D",
      "role": "assistant",
      "created_at": "2026-04-10T08:09:11Z",
      "content": [
        {
          "type": "text",
          "text": "I'd be happy to help you draft requirements for your dashboard feature..."
        }
      ],
      "generated_files": [
        {
          "id": "claude_gen_file_01TbR8wAcCeFhJkLnPqStUvX",
          "filename": "requirements_summary.csv",
          "mime_type": "text/csv",
          "size_bytes": 2048,
          "md5": "89968669461d95416549937168269d6b"
        },
        {
          "id": "claude_file_01Qm7RzKdTgWnYbVx3HcLpE5",
          "filename": "requirements_tracker.xlsx",
          "mime_type": "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
          "size_bytes": 18432,
          "md5": "5ccf4e7dd3bdfa729883d6764631ac60"
        }
      ],
      "artifacts": [
        {
          "id": "claude_artifact_01HqRsTuVwXyZa2BcDeFgH4J",
          "version_id": "claude_artifact_version_01KmNpQrSt3UvWxYz5AbCdEfG",
          "title": "Dashboard Requirements Draft",
          "artifact_type": "text/markdown"
        }
      ]
    }
  ],
  "has_more": false,
  "first_id": "eyJtc2dfdXVpZCI6ICIwZjcwYjA2Ni0uLi4ifQ==",
  "last_id": "eyJtc2dfdXVpZCI6ICJhNGUwYjE3Mi0uLi4ifQ=="
}
```

在给定消息上，`files`、`generated_files` 和 `artifacts` 各自都可能为 `null`。`files` 是用户附加到消息的文件和文本附件（例如 PDF、图像、电子表格、文档和粘贴的文本），以 claude.ai 存储它们的形式呈现。在助手消息上，`files` 还可能包含 Claude 从云端会话中提供给用户的文件。`generated_files` 是助手在对话过程中通过工具使用创建的二进制文件（例如 PDF、电子表格或幻灯片）。`artifacts` 是助手在其响应中生成或更新的带版本的文档（例如代码或 Markdown）；一个 artifact 可以在同一聊天的多个助手轮次中被修订，每次修订都会以同一 artifact `id` 下的新 `version_id` 出现。将每个条目的 `id`（对于 artifacts 则为 `version_id`）传给[检索文件和 artifacts](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#retrieve-files-and-artifacts) 中对应的内容端点即可下载。`generated_files` 中的 `id` 以 `claude_gen_file_` 或 `claude_file_` 开头。请根据前缀选择端点，而不是根据条目来自哪个数组。

Claude 在聊天中创建的 artifact 也可能是代码 artifact（ID 前缀为 `cart_`）。代码 artifacts 不在 `artifacts` 中。[列出代码 artifacts](https://platform.claude.com/docs/zh-CN/api/compliance/apps/code/artifacts/list) 会返回它们，但不会标明每个代码 artifact 来自哪个聊天。

### 聊天上的标签

用户可以在不属于任何项目的聊天上设置标签，例如成本代码。标签面向符合条件的 Claude Enterprise 组织提供。若要了解您的组织是否符合条件，请参阅 Claude 帮助中心的[使用项目标签按成本代码跟踪支出](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags)。

[列出聊天](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/list)和[获取聊天消息](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/messages/list)会在 `tags` 对象中返回聊天的标签。该对象将每个标签的键映射到该标签的当前值，例如 `{"cost_code": "CC-4410"}`。

`tags` 永远不会为 `null`：没有标签的聊天为 `{}`。在以下等情况下，聊天也为 `{}`：

* 聊天位于项目中。`tags` 永远不会包含[项目的标签](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#tags-on-a-project)。如果聊天被移出项目，`tags` 会重新包含该聊天自己的标签。
* 聊天已被删除，因此 `deleted_at` 已设置。
* 聊天所属的组织不符合使用标签的条件。

如果 API 无法读取聊天的标签，请求会返回 503 错误。请按照 [500 Internal Server Error](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#500-internal-server-error) 中的说明，使用退避策略重试请求。在列出聊天中，只要有一个聊天的标签无法读取，整页结果都会失败。

标签更改可能不会改变聊天的 `updated_at`，因此按 `updated_at` 保持最新的导出可能会遗漏标签更改。若要跟踪标签更改，请读取[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)中的 `claude_chat_tags_updated` 活动。该活动有以下限制：

* 该活动列出发生更改的标签键的 ID（ID 前缀为 `tkey_`），从不包含标签键的文本或值。若要读取标签键的文本，请使用具有 [`read:project_tags` 作用域](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-admin-api-key-scopes#admin-api-project-tags)的 Enterprise Admin API 密钥[按 ID 获取标签键](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/rules-and-limits#endpoints)。
* 将聊天移入或移出项目不会记录该活动。

用户也可以在会话上设置标签。请参阅[本地会话上的标签](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#tags-on-a-local-session)和[远程会话上的标签](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#tags-on-a-remote-session)。

### 聊天消息不返回的内容

当聊天在云端会话中继续进行时，[获取聊天消息](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/messages/list)不会返回会话中发生的所有内容：

* **Claude 未提供给用户的文件：** 某些文件会留在会话中，例如脚本写入的中间文件。它们不在 `files` 或 `generated_files` 中，也没有任何端点可以下载它们。
* **子智能体工具调用：** 当 Claude 将工作委派给 “subagent”（子智能体）时，聊天会包含该委派、其结果，以及子智能体创建或发送的文件和 artifacts。子智能体的其他工具调用（包括连接器和网络调用）位于[远程会话对话记录](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-a-remote-session-transcript)中，在那里它们不会被标记为属于子智能体。由子智能体运行的技能或其他子智能体内部的调用并不总是会被返回。
* **网络连接：** 没有任何端点会列出会话尝试建立的网络连接。网络活动只能通过端点返回的工具调用和结果看到。

## 检索文件和 artifacts

文件和 artifacts 通过 ID 下载。它们不会被单独列出，但[列出代码 artifacts](https://platform.claude.com/docs/zh-CN/api/compliance/apps/code/artifacts/list) 返回的 artifacts（例如 Claude Docs 文档，请参阅本节末尾）除外。所有其他 ID 均来自[检索聊天和消息](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#retrieve-chats-and-messages)中的聊天消息端点（每条消息上的 `files`、`generated_files` 和 `artifacts` 数组），对于项目级上传，则来自[项目附件端点](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#retrieve-projects-and-attachments)。

请选择与您的 ID 前缀以及所需数据相匹配的端点。同一个文件内容端点可用于聊天文件、项目文件，以及 ID 以 `claude_file_` 开头的 `generated_files` 条目。文件端点和生成文件端点会以 400 错误拒绝对方的 ID；请参阅[无效的文件 ID](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#invalid-file-id)。

| 您拥有 | 您想要 | 使用此端点 |
| ----- | ----- | ----- |
| `claude_file_*` 或 `claude_proj_file_*` ID | 文件的内容 | [下载文件内容](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/files/download) |
| `claude_file_*` 或 `claude_proj_file_*` ID | 仅文件的元数据 | [获取文件元数据](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/files/retrieve) |
| `claude_gen_file_*` ID | 工具生成文件的二进制内容 | [下载 Claude 生成的文件](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/generated_files/download) |
| `claude_gen_file_*` ID | 仅工具生成文件的元数据 | [获取生成文件的元数据](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/generated_files/retrieve) |
| `claude_artifact_version_*` ID | 一个 artifact 版本的文本 | [下载 artifact 内容](https://platform.claude.com/docs/zh-CN/api/compliance/apps/artifacts/download) |
| `claude_artifact_version_*` ID | 仅 artifact 版本的元数据 | [获取 artifact 元数据](https://platform.claude.com/docs/zh-CN/api/compliance/apps/artifacts/retrieve) |
| `claude_proj_doc_*` ID | 项目文档的纯文本内容 | [获取项目文档内容](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/documents/retrieve) |
| `claude_proj_doc_*` ID | 仅项目文档的元数据 | [获取项目文档元数据](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/documents/metadata) |

文件内容端点以分块二进制响应的形式流式传输 claude.ai 为该文件存储的内容。该内容并不总是与用户上传的文件完全相同。图像可能以处理后的副本而非上传的原始字节提供。某些附加到聊天的文档（例如 Word 文件、PowerPoint 文件和部分 PDF）以 claude.ai 从中提取的文本形式存储。对于这些文档，端点会以原始文件名返回提取的文本，而原始文档无法通过 Compliance API 获取。`size_bytes` 和 `md5` 字段描述的是存储的内容而非上传的文件。文件名和 `mime_type` 仍可能标示上传文档的格式。请根据返回的字节而非其名称或声明的类型来识别文件格式。

响应包含以下标头：

* `Content-Disposition: attachment; filename*=utf-8''<percent-encoded filename>` 以 RFC 5987 扩展形式携带文件名。所有文件名都使用扩展形式，而不仅仅是非 ASCII 文件名。
* `Content-Type` 携带为存储内容记录的 MIME 类型，对于以提取文本形式存储的文档，它仍可能标示原始文档格式。
* `Content-MD5` 携带所提供字节的 MD5 摘要，按 RFC 1864 的规定进行 base64 编码。
* `Transfer-Encoding: chunked` 始终会设置。

```bash cURL
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/apps/chats/files/claude_file_01UaT9wBcDfGhJkLmNpQrSv7/content" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21" \
  --output "dashboard_mockup_v1.pdf"
```

在 curl 中，`--remote-header-name`（`-J`）选项通常会以 `Content-Disposition` 中的文件名保存下载内容，但它不会读取 `filename*` 形式，因此请使用 `--output` 自行为保存的文件命名。在脚本中，可以从聊天消息或[获取文件元数据](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/files/retrieve)响应中文件的 `filename` 字段获取名称，或者解码 `filename*`。无论采用哪种方式，在将其用作输出路径之前，都应将其视为不可信：

* 仅保留基本名称。
* 仅允许在您的文件系统上安全的字符。
* 拒绝以 `-` 或 `.` 开头的名称。

与文件内容端点不同，artifact 内容端点返回一个 JSON 对象。请传入助手消息 `artifacts` 数组中某个条目的 `version_id`，而不是 artifact 的稳定 `id`；artifact 的每个新版本都有自己的 `version_id`。响应的 `content` 字段恰好包含该版本的文本，其 `title` 和 `artifact_type` 字段描述该 artifact。[获取 artifact 元数据](https://platform.claude.com/docs/zh-CN/api/compliance/apps/artifacts/retrieve)基于该文本的 UTF-8 编码计算 `size_bytes` 和 `md5`，因此请将它们与 `content` 值进行比较，而不是与整个响应正文比较。

Claude Docs 文档通过[列出代码 artifacts](https://platform.claude.com/docs/zh-CN/api/compliance/apps/code/artifacts/list) 单独列出，其 `artifact_type` 设置为 `claude_docs`。文档的 `versions` 列表为空，其 `published_version_id` 为 `null`。要下载文档的当前文本，请调用 `GET /v1/compliance/apps/code/artifacts/{artifact_id}/content?multi_file_format=zip`。它会返回一个 ZIP 归档，其中每个包含文本的标签页对应一个 Word（.docx）文件。不包括评论、上传的文件和编辑历史。通过 Compliance API 下载 Claude Docs 处于 beta 阶段。

### Microsoft Purview 敏感度标签（MIP 标签）

Compliance API 中的以下位置可以返回文件在上传时所带有的敏感度标签：

* [获取文件元数据](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/files/retrieve)，适用于聊天中的文件
* [获取聊天消息](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/messages/list)的 `files` 条目
* [活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)中的 `claude_file_uploaded`、`claude_project_file_uploaded` 和 `claude_project_document_uploaded` 活动

组织使用 Microsoft Purview Information Protection 为文件分配[敏感度标签](https://learn.microsoft.com/purview/sensitivity-labels)（MIP 标签），例如 Confidential。Compliance API 会显示成员上传到聊天或项目中的 Word、Excel、PowerPoint 和 PDF 文件的 “sensitivity labels”（敏感度标签）。Anthropic 从文件中读取这些标签，因此无需在 Microsoft Purview 中进行任何设置。

标签以 beta 形式面向 Claude Enterprise 组织提供，无需开启任何选项。部分组织（例如使用支持 HIPAA 的 Enterprise 计划或启用零数据保留的组织）无法获得这些标签。

某些仅以文本形式到达 Claude 的内容在这些位置没有标签。示例包括：

* 来自 [Claude 连接器](https://claude.com/docs/connectors/getting-started)的文本
* claude.ai 上项目中的 Word 和 PowerPoint 文件
* 关闭了[代码执行](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude)的聊天中的 Word 和 PowerPoint 文件

每个位置都可能包含以下字段：

```json
{
  "purview_sensitivity_labels": {
    "type": "found",
    "labels": [
      {
        "label_id": "1e5447a7-0548-4856-b1af-4c253c3ad016",
        "entra_tenant_id": "f44a5b26-9898-45b5-9cf1-e62a1a758d3c",
        "set_at": "2026-09-30T14:02:11Z",
        "has_protection": false
      }
    ]
  }
}
```

`type` 字段表明 Anthropic 是否读取了标签：

| `type` | 含义 |
| ----- | ----- |
| `found` | `labels` 列出 Anthropic 找到的最多 16 个标签。该列表可能为空或不完整。 |
| `unreadable` | Anthropic 无法读取标签，例如来自已损坏、受密码保护或旧格式的 Office 文件。 |
| `not_applicable` | Anthropic 不会从此类文件（例如图像）中读取标签。 |
| `not_checked` | Anthropic 未读取标签，例如文件超过 30 MiB，或读取未完成。 |
| 无此字段，或为 `null` | Anthropic 未记录任何结果。原因包括组织无法获得标签、上传发生在标签功能开启之前，以及某些添加文件的方式。 |

将不在此表中的 `type` 视为 `not_checked`。

在文件元数据和聊天消息中，对于项目文件，`purview_sensitivity_labels` 始终不存在或为 `null`。没有该字段的文件仍可能带有标签，活动源可能会显示该标签。

`labels` 中的每个条目都有 `label_id`，即标签的 GUID。其他字段可能为 `null` 或不存在。任何可以编辑该文件的人都可以在上传之前更改或删除这些值。有关字段说明，请参阅[获取文件元数据](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/files/retrieve)。

`labels` 中的条目可以包含 `label_name`，即存储在文件中的标签名称。文件元数据和聊天消息可以返回它，但活动源不会返回。2026 年 12 月 9 日之前上传的文件没有 `label_name`，部分较新的文件也不存储该名称。

`label_name` 可能与该标签在 Microsoft Purview 中的显示名称不同。要将每个 `label_id` 映射到其显示名称，请[在 Microsoft Purview 中列出您的标签](https://learn.microsoft.com/purview/create-sensitivity-labels)。

要按标签允许或拒绝上传，请参阅[推理钩子中的标签检查](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#check-labels-only)。

## 检索项目和附件

项目将相关聊天与自定义指令、知识库内容以及附加的文件或文本文档捆绑在一起。Compliance API 公开项目元数据、项目详情以及属于某个项目的附件列表。

* [列出项目](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/list)
* [获取项目详情](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/retrieve)
* [列出项目附件](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/attachments/list)
* [获取项目文档内容](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/documents/retrieve)

相同的端点还会返回新版项目体验中的项目，Claude 会在其中以[远程会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-remote-sessions)形式运行工作。有关它们的区别，请参阅[新版项目体验](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#the-new-projects-experience)。

项目结果按创建日期升序排序。附件结果按 `created_at` 升序排序，相同值时按 `id` 排序。项目列表和附件列表响应使用不透明的 `next_page` 页面令牌进行分页，而不是聊天和活动源所使用的 `first_id`/`last_id` 游标。请在下一次请求中将该令牌作为 `page` 查询参数传回。即使 `has_more` 为 `true`，这两种列表的某一页包含的条目也可能少于 `limit`，甚至没有条目。请持续分页，直到 `has_more` 为 `false`。对于新版项目体验中的项目，附件结果按文件路径而非 `created_at` 排序。

### 项目上的标签

[获取项目详情](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/retrieve)会在 `tags` 对象中返回项目的标签。[列出项目](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/list)不返回标签。

项目的 `tags` 对象与[聊天的 `tags` 对象](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#tags-on-a-chat)的工作方式相同。该对象永远不会为 `null`。在项目已删除或组织不符合使用标签的条件等情况下，它为 `{}`。如果 API 无法读取标签，请求会返回 503 错误。标签更改可能不会改变 `updated_at`。

若要跟踪标签更改，请读取[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)中的 `claude_project_tags_updated` 活动。该活动列出发生更改的标签键的 ID，从不包含标签键的文本或值。若要读取标签键的文本，请参阅[聊天上的标签](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#tags-on-a-chat)。

### 项目文件与项目文档

项目附件有两种形态之一。每个条目上的 `type` 字段会指明是哪一种。

| `type` | 包含的内容 | ID 前缀 | 内容端点 |
| ----- | ----- | ----- | ----- |
| `project_file` | 文件上传，例如 PDF、图像或电子表格 | `claude_file_`，在新版项目体验中则为 `claude_proj_file_` | [下载文件内容](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/files/download) |
| `project_doc` | 纯文本文档（始终为 `text/plain`）。这包括 Word 文件等在添加到项目时由 claude.ai 转换为文本的文档。 | `claude_proj_doc_` | [获取项目文档内容](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/documents/retrieve) |

遍历附件列表的使用方必须根据 `type` 进行分支，并为每个条目调用对应的内容端点。以下请求列出一页附件；通过将 `next_page` 作为 `page` 参数传回进行分页，直到 `has_more` 为 `false`。

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/apps/projects/claude_proj_01KGp4eZNug9ri4kE35RSppq/attachments" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

```json Response
{
  "data": [
    {
      "id": "claude_file_01UaT9wBcDfGhJkLmNpQrSv7",
      "created_at": "2026-04-10T08:09:10Z",
      "filename": "dashboard_mockup_v1.pdf",
      "mime_type": "application/pdf",
      "size_bytes": 482133,
      "md5": "56367e4d2705cc9c025ad07424e944f0",
      "type": "project_file"
    },
    {
      "id": "claude_proj_doc_01YnT8sBcWvUtXzQpMkRfDgH",
      "created_at": "2026-04-10T08:09:11Z",
      "filename": "requirements.md",
      "mime_type": "text/plain",
      "type": "project_doc"
    }
  ],
  "has_more": false,
  "next_page": null
}
```

### 新版项目体验

在新版项目体验中，项目是一个持续进行的对话，Claude 在其中协调相关工作，并为每项任务启动一个线程。请参阅[让 Claude 通过 Projects 协调持续进行的工作](https://code.claude.com/docs/zh-CN/claude-projects)。经典项目用于捆绑聊天。

项目端点在同一个列表中以相同的字段返回这两种项目。`is_coordinated` 指明项目属于哪一种：新版项目体验中的项目为 `true`，经典项目为 `false`。

新版项目体验中的项目与经典项目的区别如下：

* **ID：** 其 ID 以 `chan_` 而非 `claude_proj_` 开头。请将项目 ID 视为不透明字符串，并通过读取 `is_coordinated`（而非前缀）来区分这两种项目。本页面上所有按 ID 读取项目的端点都接受这两种形式。
* **对话：** 它包含远程会话而非聊天。其 `chats_count` 统计这些会话，最多 5,000 个。若要检索它们，请参阅[列出项目的会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#list-a-projects-sessions)。
* **文件：** 每次保存文件都会为其分配一个新 ID，之前的 ID 随后会返回 404。该 404 并不意味着文件已不存在。若要获取当前 ID，请再次调用[列出项目附件](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/attachments/list)。
* **已删除的项目：** 当用户删除新版项目体验中的项目时，API 将不再返回该项目及其文件，并且其会话也会随之一并删除。请参阅[保留与删除](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retention-and-deletion)。用户删除的经典项目仍会被列出，并设置 `deleted_at`。
* **删除请求：** 请参阅[删除新版项目体验中的项目或文件](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience)。

## 删除内容

<Warning>
  每次成功的删除都是永久性的。没有恢复窗口。删除并不总是会移除所有相关内容。请参阅[删除后保留的内容](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#content-that-remains-after-a-delete)。
</Warning>

Compliance API 为聊天、文件、项目文档和整个项目提供了删除端点。使用删除聊天端点删除的聊天无法恢复，并且此后不再出现在列表响应中。

* [删除聊天](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/delete)：同时删除该聊天的消息以及附加到这些消息的所有文件。
* [删除文件](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/files/delete)：可处理聊天文件和项目文件。
* [删除项目文档](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/documents/delete)：按 ID 删除单个项目文档。
* [删除项目](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/delete)：对于经典项目，请参阅[删除项目前先分离聊天](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#detach-chats-before-deleting-a-project)。对于新版项目体验中的项目，请参阅[删除新版项目体验中的项目或文件](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience)。

对于统一 Claude 体验中的聊天，[删除聊天](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/delete)还会删除为该聊天启动的云端会话。它不会删除由这些会话启动的会话。

这四个端点都需要 `delete:compliance_user_data` 作用域，该作用域在创建 Compliance Access Key 时与读取作用域分开授予。

以下请求删除一个聊天。相同的模式适用于其他删除端点；只有 URL 不同。

```bash cURL
# 警告：此操作将永久删除该聊天及其所有消息，
# 以及所有附加文件。删除后无法撤销。此操作
# 需要 `delete:compliance_user_data` 权限范围，该范围在创建 Compliance Access Key 时
# 与 `read:compliance_user_data` 分开授予。
# 运行此操作前，请确保您已获得明确授权。

curl --fail-with-body -sS -X DELETE \
  "https://api.anthropic.com/v1/compliance/apps/chats/claude_chat_01H5CWunD7RpVJ5bHa8RCkja" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

```json Response
{
  "id": "claude_chat_01H5CWunD7RpVJ5bHa8RCkja",
  "type": "claude_chat_deleted"
}
```

每次成功的删除都会返回一个包含 `id` 和 `type` 判别字段的小型确认信封。聊天端点返回 `claude_chat_deleted`；在将删除视为已确认之前，请检查 `type` 字段。其他端点返回的确切 `type` 值请参阅各删除端点 [API 参考](https://platform.claude.com/docs/zh-CN/api/compliance/apps)页面上的响应模式。

### 删除后保留的内容

某些内容在删除后可能会保留：

* **Claude 提供给用户的文件：** 在统一 Claude 体验中，Claude 提供给用户的几乎所有文件都会随聊天一并删除，除非您组织中的其他聊天或项目使用了这些文件。Claude 在 2026 年 10 月 8 日之前提供的文件可能会保留，无论聊天以何种方式被删除。
* **代码 artifacts：** 删除聊天不会删除 Claude 在其中创建的代码 artifacts。请使用[删除代码 artifact](https://platform.claude.com/docs/zh-CN/api/compliance/apps/code/artifacts/delete) 删除它们。
* **云端的文件副本：** [删除文件](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/files/delete)不会删除聊天的云端会话中该文件的副本。删除聊天会删除为该聊天启动的会话，但不会删除由这些会话启动的会话。
* **用于代码执行的文件副本：** 对于上传到已开启代码执行的聊天中的文件，[删除文件](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/files/delete)不会删除该聊天为运行代码而保留的副本。若要删除该副本，请删除使用该文件的每个聊天。
* **计划任务：** [删除项目](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/delete)不会删除经典项目中的 Cowork 计划任务，并且没有任何 Compliance API 端点可以删除它们。拥有任务的用户可以在 claude.ai 中删除它。
* **新版项目体验中的项目：** 删除此类项目或其文件后，可能会保留部分内容。请参阅[删除可能保留的内容](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#content-the-delete-can-leave)。

聊天被删除后，没有任何端点会按聊天列出剩余的文件。若要删除 Claude 提供给用户的文件：

1. 在删除聊天之前，调用[获取聊天消息](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/messages/list)，并收集 `generated_files` 中以及助手消息的 `files` 中的每个 `claude_file_` ID。聊天被删除后，该端点不会再返回这些 ID，而且它可能不会列出所有保留的文件。
2. 在删除聊天之前或之后，将每个 ID 传给[删除文件](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/files/delete)。即使有其他聊天或项目使用该文件，它也会删除该文件。对于已被删除的文件，它会返回 404。

### 删除项目前先分离聊天

当仍有任何聊天附加到经典项目时，该项目无法删除。API 会返回 409 及以下正文：

```json
{
  "error": {
    "type": "invalid_request_error",
    "message": "The \"claude_proj_01KGp4eZNug9ri4kE35RSppq\" project cannot be deleted as it has chats attached to it. Delete or detach all chats, and try deleting the project again."
  }
}
```

若要解决此问题，请使用 `GET /v1/compliance/apps/chats?user_ids[]={user_id}&project_ids[]={project_id}` 列出该项目的聊天（`project_ids[]` 筛选器需要至少一个 `user_ids[]` 值；通过[列出组织用户](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data#list-organization-users)枚举 ID），使用 `DELETE /v1/compliance/apps/chats/{claude_chat_id}` 删除每一个聊天（或在 claude.ai 中将其移出项目），然后重试项目删除。

### 删除新版项目体验中的项目或文件

以下端点用于删除新版项目体验中的项目或其某个附件：

* [删除项目](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/delete)会删除项目，连同其远程会话、附件以及 Claude 为其保留的记忆。正在运行的会话会停止。
* [删除文件](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/files/delete)会根据文件的当前 ID 删除项目的某个附件。如果您必须保留该文件，请先将其导出。

任一调用成功后，Compliance API 将不再返回其删除的内容。存储的内容随后会被擦除。有关可能保留的内容，请参阅[删除可能保留的内容](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#content-the-delete-can-leave)。

若要删除项目：

<Steps>
  <Step title="导出您必须保留的内容">
    从以下来源导出：

    * [项目会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#list-a-projects-sessions)。会话列表可能会遗漏部分较旧的会话，而删除操作仍可能移除它们。
    * [项目附件](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#retrieve-projects-and-attachments)。
    * 项目所有者的聊天。若要找到这些聊天，请调用[列出聊天](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/list)，在 `user_ids[]` 中传入所有者的 ID，且不传入 `project_ids[]`。请参阅[删除可能影响的聊天](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#chats-the-delete-can-affect)。
  </Step>

  <Step title="删除项目">
    调用删除项目。如果调用失败，请参阅与其响应对应的章节：

    * **403：** [删除被组织设置拒绝](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#delete-refused-by-organization-settings)
    * **409：** [阻止删除的会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#sessions-that-block-the-delete)
    * **超时、429 或 5xx：** [部分删除与重试](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#partial-deletes-and-retries)
  </Step>

  <Step title="确认删除">
    删除返回 200 表示项目已不存在。如果您最后一次删除调用未返回 200，请调用[获取项目详情](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/retrieve)。请使用具有读取作用域且涵盖该项目所属组织的密钥。

    | 获取项目详情返回 | 含义 |
    | ----- | ----- |
    | 该项目 | 项目尚未被删除。 |
    | 404（如果[列出项目](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/list)等读取操作在删除前刚刚返回过该项目） | 项目通常已不存在。 |
    | 403 或任何其他 404 | 该响应无法表明项目是否已不存在。 |
  </Step>
</Steps>

#### 删除可能影响的聊天

删除项目可能会影响两类聊天。这些聊天可能位于任何项目中，也可能不属于任何项目，且删除响应不会列出它们。

* **已升级的经典项目中的聊天：** 这些聊天可能会在云端会话中继续进行。[升级经典项目](https://code.claude.com/docs/zh-CN/claude-projects#members-keep-classic-projects)会将所有者在其中的大部分会话移至新项目。删除项目可能会删除其中部分会话。

  会话已被删除的聊天会保留，[获取聊天消息](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/messages/list)仍会返回其消息。但该聊天可能无法再接收新消息，并可能丢失[仅由其会话保存的内容](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#what-chat-messages-do-not-return)。若要删除此类聊天，请使用[删除聊天](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/delete)。

* **从 Cowork 会话中打开的聊天：** 如果项目所有者从删除操作移除的某个 Cowork 会话中打开了聊天，该聊天可能无法再接收消息。请不要依赖此类聊天在调用后仍然保留。

#### 删除可能保留的内容

删除项目可能会保留以下内容：

* **远程会话：** 项目的部分远程会话可能会保留。
* **升级之前的会话：** [从经典项目升级](https://code.claude.com/docs/zh-CN/claude-projects#members-keep-classic-projects)之前的会话可能会保留。在删除之前，API 会将这些会话列在新项目下。
* **计划任务：** 删除操作会结束项目的部分计划任务，而其他计划任务可能会继续运行。拥有任务的用户可以在 claude.ai 中删除它。
* **已发布的 artifacts 和本地文件：** 这些会话发布的 artifacts 会保留。这些会话留在用户计算机或自托管运行器上的文件也会保留。
* **上传：** 当用户将文件附加到项目中的消息时，项目会保存其自己的副本。删除项目或该副本后，用户上传的文件可能仍会保留。
* **聊天：** 部分聊天可能会保留。请参阅[删除可能影响的聊天](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#chats-the-delete-can-affect)。

#### 部分删除与重试

删除包含大量会话的项目可能需要多次调用。429 或不带错误代码的 503 可能会在部分会话已被删除之后出现。这些会话会保持已删除状态。

在调用未返回 200 后，请按第一个匹配的行处理：

| 结果 | 处理方式 |
| ----- | ----- |
| `x-should-retry: false` 标头 | 不要重复调用。 |
| 超时或 5xx 响应 | 使用退避策略重复调用。 |
| 429 | 至少等待 `retry-after` 秒，然后重复调用。如果 429 再次出现，请进行退避。 |

#### 阻止删除的会话

当项目包含会阻止删除的会话时，删除项目会返回 409 Conflict 且不会删除任何内容。例如，连接到所有者计算机的线程的会话。拥有超过 5,000 个会话的项目也可能会以这种方式被拒绝。请参阅[项目包含此 API 无法删除的会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#project-has-sessions-this-api-cannot-delete)。

## 后续步骤

<CardGroup cols={2}>
  <Card title="API 参考" href="https://platform.claude.com/docs/zh-CN/api/compliance/apps">
    每个聊天、文件、项目和 artifact 端点的完整请求和响应模式。
  </Card>

  <Card title="检索会话记录" href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions">
    列出您的用户在 Claude 应用和智能体（例如 Cowork 和 Claude Code）中运行的会话，并检索其记录。
  </Card>

  <Card title="列出组织、用户、角色、群组和设置" href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data">
    枚举与本页面上的聊天和项目相关联的人员和团队。
  </Card>
</CardGroup>
