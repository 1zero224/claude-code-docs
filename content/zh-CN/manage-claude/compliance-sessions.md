---
title: 检索会话对话记录
url: https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions
description: 通过 Compliance API 列出您的用户在 Claude 应用和智能体（例如 Claude Cowork 和 Claude Code）中运行的会话，并检索其对话记录。
---

<Note>
  本页上的端点仅适用于 Claude Enterprise 组织，且对部分产品的覆盖处于 beta 阶段。请参阅[端点系列和覆盖范围](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#endpoint-families-and-coverage)。
</Note>

<Check>
  **所需范围：** Compliance Access Key 上的 `read:compliance_user_data`。[聊天、文件和项目端点](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data)使用相同的密钥和范围，因此您无需新的密钥、范围、设置或客户端更新。请参阅[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access)。

  **前提条件：** 在整个组织范围内列出会话无需任何前提条件。要将远程会话列表（云端会话）筛选到特定用户，您需要从[列出组织用户](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data#list-organization-users)获取用户 ID；本地会话列表没有用户筛选器。
</Check>

本页面上的端点向合规审查人员公开您的 Claude Enterprise 组织中的会话"transcript"（对话记录）。这些对话记录涵盖您的用户在 Claude 应用和智能体（Cowork、Claude Code、Claude Science、Claude for Microsoft 365、适用于 Google Docs、Google Sheets 和 Google Slides 的 Claude 加载项、Claude in Chrome、Claude Tag 以及新版项目体验）中运行的会话。每个会话是与 Claude 的一次对话；其对话记录是该对话中用户提示、助手响应以及工具调用和结果的序列。这些端点支持"electronic discovery"（电子取证），即 eDiscovery 导出，以及"data loss prevention"（数据防泄漏），即 DLP 策略执行。

## 端点系列和覆盖范围

Compliance API 将会话分为两个端点系列：

* **本地会话端点**返回在用户机器上运行的会话。
* **远程会话端点**返回在 Anthropic 托管环境中于云端运行的会话。它们还返回在自托管的运行器池上运行的 Claude Tag 会话，以及新版项目体验中的会话（无论其在何处运行）。

两个系列都是只读的。两者都不对 Admin API 密钥（`sk-ant-admin01-...`）开放：使用 Admin API 密钥进行身份验证的调用会返回 [403 Forbidden](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#403-forbidden)。

下表将每个产品及其运行位置映射到返回其会话的端点系列，以及在响应中标识这些会话的 `product_surface` 值。

| 产品及其运行位置 | 端点系列 | `product_surface` |
| ----- | ----- | ----- |
| Claude Desktop 中的 Cowork，在用户机器上运行 | 本地会话端点（`/v1/compliance/apps/sessions/local`） | `cowork` |
| 终端、Claude Desktop 或 IDE 扩展中的 Claude Code，在用户机器上运行 | 本地会话端点 | `claude_code` |
| Claude Science 桌面应用，在用户机器上运行 | 本地会话端点 | `claude_science` |
| Claude for Microsoft 365（适用于 Excel、PowerPoint、Word 和 Outlook 的 Claude 加载项），在 Microsoft 365 桌面或 Web 应用中运行 | 本地会话端点 | `office_agents/excel`、`office_agents/powerpoint`、`office_agents/word` 或 `office_agents/outlook` |
| 适用于 Google Docs、Google Sheets 和 Google Slides 的 Claude 加载项，在这些 Google 应用中运行 | 本地会话端点 | `office_agents/google_docs`、`office_agents/google_sheets` 或 `office_agents/google_slides` |
| Claude in Chrome（浏览器扩展的内置聊天），在用户机器上运行 | 本地会话端点 | `claude_in_chrome` |
| 在 Anthropic 托管环境中于云端运行的 Cowork 会话，包括在 claude.ai 网页版或移动端启动的会话以及 Cowork 计划任务的云端运行 | 远程会话端点（`/v1/compliance/apps/sessions/remote`） | `cowork_remote` |
| 在 Slack 中启动的 [Claude Tag](https://claude.com/docs/claude-tag/overview) 会话，在 Anthropic 托管环境中于云端运行，或在自托管的运行器池上运行 | 远程会话端点 | `claude_tag` |
| [新版项目体验](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#the-new-projects-experience)中的会话（项目的对话及其线程） | 远程会话端点 | `claude_projects` |

对 Cowork 会话（本地和远程）、Claude Code 会话和 Claude for Microsoft 365 会话的覆盖为稳定版本。对表中所有其他产品的覆盖处于 beta 阶段。

单独的 `office_agents` 并不能说明会话来自哪个应用，它可能来自 Claude for Microsoft 365 或 Google 加载项。请参阅[用户机器上的会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-local-sessions)下的 `product_surface` 说明。

本地会话的捕获取决于您的组织是否启用了 Compliance API，并在用户使用其 Claude Enterprise 账户登录时生效。会话端点不返回以下内容：

* 使用 Claude Console 开发者 API 密钥进行身份验证的 Claude Code 会话，或通过第三方云平台（例如 Amazon Bedrock、Claude Models on Google Cloud (Google managed) 或 Microsoft Foundry）运行的 Claude Code 会话。
* [Claude Code 云端会话](https://code.claude.com/docs/zh-CN/claude-code-on-the-web)（包括 [Claude Code 云端定时任务](https://code.claude.com/docs/zh-CN/routines)），这些会话在云基础设施上运行，而不是在用户机器上运行。尽管两者都在云端运行，但这些云端会话并不是远程会话，除非它们属于[新版项目体验](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#the-new-projects-experience)中的项目。远程会话端点仅返回来自 Cowork、Claude Tag、[Claude Duet](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#claude-duet-sessions) 以及新版项目体验的会话。
* 在启用了 [HIPAA 就绪](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#hipaa-readiness)的组织中，来自 Cowork 和 Claude Code 以外产品的本地会话。在这些组织中，本地会话端点仅返回 Cowork 和 Claude Code 会话，且捕获的会话内容存储 30 天。
* 适用["zero data retention"（零数据保留），即 ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope) 的本地会话。这些会话会从列表结果中排除，检索端点和消息端点会对其返回 404。

Anthropic 建议使用 Compliance API 检索会话内容。下表将[本地会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-local-sessions)和[远程会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-remote-sessions)与适用于 Cowork 和 Claude Code 的基于 OpenTelemetry 的替代方案（[Cowork 的 OpenTelemetry 日志记录](https://support.claude.com/en/articles/14477985-monitor-claude-cowork-activity-with-opentelemetry)和 [Claude Code 监控](https://code.claude.com/docs/zh-CN/monitoring-usage)）进行了比较。

|  | 本地会话（在用户机器上） | 远程会话（在云端） | OpenTelemetry 日志记录 |
| ----- | ----- | ----- | ----- |
| 交付方式 | 拉取：通过 HTTPS 查询和导出 | 拉取：通过 HTTPS 查询和导出 | 推送：以流式传输方式发送到您的 OTLP 收集器 |
| 设置 | 使用您现有的 Compliance Access Key 即可 | 使用您现有的 Compliance Access Key 即可 | 管理员配置 OTLP 端点和内容捕获设置 |
| 基础设施 | 由 Anthropic 托管 | 由 Anthropic 托管 | 由您运行收集器和存储 |
| ID 前缀 | `clls_` | `cse_` | 不适用 |
| `product_surface` 值 | `cowork`、`claude_code`、`claude_science`、`claude_in_chrome`，以及以 `office_agents` 开头的值 | `cowork_remote`、`claude_tag`、`claude_projects` | 不适用 |
| 保留期 | 默认 6 年，或在设置了有限的自定义对话保留期时采用您组织的该保留期；在启用了 HIPAA 就绪的组织中为 30 天；由 Anthropic 保存 | 无默认期限；请参阅[保留与删除](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retention-and-deletion)；由 Anthropic 保存 | 您的基础设施，您的策略 |
| 用户提示和助手响应 | 是 | 是 | 是，取决于内容捕获设置 |
| 工具输入 | 默认每个输入截断为 10,000 字节；可按请求提高至约 1 MiB | 默认每个输入截断为 10,000 字节；可按请求提高至约 1 MiB | 截断的摘要 |
| 工具结果内容 | 默认每个文本条目截断为 10,000 字节；可按请求提高至约 1 MiB | 默认每个文本条目截断为 10,000 字节；可按请求提高至约 1 MiB | 大小和成功状态等元数据；Claude Code 还可以通过一个可选的、有大小上限的设置捕获内容 |
| 文件内容 | 是，通过对话记录中的工具调用（仅文本；其他内容显示为占位符） | 是，通过对话记录中的工具调用（仅文本；其他内容被省略） | 文件路径；Claude Code 还可以通过一个可选的、有大小上限的设置捕获内容 |
| 主机和设备元数据（终端类型、工作区路径） | 否 | 否 | 是 |
| 令牌使用量和成本 | 否；可通过 [Claude Enterprise Analytics API](https://platform.claude.com/docs/zh-CN/manage-claude/analytics-api#get-access-to-the-claude-enterprise-analytics-api) 获取 | 否；可通过 [Claude Enterprise Analytics API](https://platform.claude.com/docs/zh-CN/manage-claude/analytics-api#get-access-to-the-claude-enterprise-analytics-api) 获取 | 是 |

## 用户机器上的会话（本地会话）

本地会话在用户使用其 Claude Enterprise 账户登录时在其计算机上运行，涵盖以下产品：

* Claude Desktop 中的 Cowork
* Claude Code（在终端、Claude Desktop 或 IDE 扩展中）
* Claude Science 桌面应用
* Claude for Microsoft 365（在 Excel、PowerPoint、Word 和 Outlook 中）
* 适用于 Google Docs、Google Sheets 和 Google Slides 的 Claude 加载项
* Claude in Chrome 浏览器扩展

Compliance API 通过三个端点公开本地会话：`GET /v1/compliance/apps/sessions/local` 列出会话元数据，`GET /v1/compliance/apps/sessions/local/{session_id}` 检索单个会话的元数据，`GET /v1/compliance/apps/sessions/local/{session_id}/messages` 返回单个会话的对话记录。这三个端点都需要 `read:compliance_user_data` 范围，并且仅计入共享的 Compliance API “rate limit”（速率限制）；它们不受适用于远程会话端点的第二个请求配额的约束。请参阅 [429 Too Many Requests](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#429-too-many-requests)。如果您的父组织无法使用本地会话，这三个端点都会返回 404，并附带消息 `Local sessions are not available.`（请参阅[未找到本地会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#local-session-not-found)）；当会话列表或捕获的内容暂时不可用时，它们会返回 503（请参阅[本地会话暂时不可用](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#local-sessions-temporarily-unavailable)）。

对于本地会话，Anthropic 会在每个对话的请求到达 Claude API 时在服务器端进行记录；设备上不会安装任何内容，除客户端已发送到 Claude API 的请求之外，也不会收集任何其他内容。本地会话记录显示的是要求 Claude 做什么以及 Claude 返回了什么，而不是设备上发生了什么。文件和网络活动仅能通过记录中的工具调用和工具结果看到，因此从未到达 API 的活动（例如会话从未发送的本地文件）不会被捕获。

在使用[客户管理的加密密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek)的组织中，本地会话对话记录使用您的客户管理密钥加密，并照常返回。当该密钥无法使用时（例如，因为您禁用或撤销了它，或者因为无法访问它），消息端点会针对受影响的页面返回 [503 Service Unavailable](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#local-sessions-temporarily-unavailable)，而不是对话记录内容。这些消息永远不会被报告为 `not_captured`（请参阅[检索本地会话对话记录](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-a-local-session-transcript)）。列出会话和检索会话元数据不受影响。

列表端点会为您的密钥可以读取的每个关联组织返回会话元数据，不包含对话记录内容。与远程会话列表不同，它没有组织或用户筛选器：请使用 `created_at.gte`、`created_at.gt`、`created_at.lt` 和 `created_at.lte` 在时间上限定结果。每个参数都接受带有必需 UTC 偏移量的 RFC 3339 时间戳。当您同时提供下限和上限时，上限必须晚于下限（如果您将 `created_at.gte` 与 `created_at.lte` 一起使用，则可以等于下限），否则请求会返回 [400 Bad Request](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#400-bad-request)。另一个时间筛选器 `updated_at.gte` 按最后活动时间而非首次活动时间进行限定：它返回最后一次推理调用时间等于或晚于给定时间的会话，并且可以与 `created_at` 筛选器组合使用，而不会改变排序或分页。您可以使用它来轮询自上一轮以来处于活动状态的会话，如本节后面所述。新会话和消息会在短暂的处理延迟（通常在几分钟内）后出现在结果中；会话在启动后立即缺失并不一定意味着未被捕获。以下请求列出自给定日期以来创建的会话。

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/apps/sessions/local" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21" \
  --data-urlencode "created_at.gte=2026-07-01T00:00:00Z" \
  --data-urlencode "limit=100"
```

```json Response
{
  "data": [
    {
      "type": "compliance_local_session",
      "id": "clls_01HxKpLmNoPqRsTuVwXyZaBc",
      "organization_uuid": "9a1e0000-0000-0000-0000-000000000000",
      "workspace_id": "wrkspc_01SvYKoWVRVHoEbwESNvzYdR",
      "user": {
        "id": "user_01GpKpLmNoPqRsTuVwXyZaBc",
        "email_address": "engineer@example.com"
      },
      "product_surface": "cowork",
      "created_at": "2026-07-09T14:02:11Z",
      "updated_at": "2026-07-09T14:02:38Z",
      "tags": {
        "cost_code": "CC-4410"
      }
    },
    {
      "type": "compliance_local_session",
      "id": "clls_01HyLqMnOpQrStUvWxYzAbCd",
      "organization_uuid": "9a1e0000-0000-0000-0000-000000000000",
      "workspace_id": null,
      "user": {
        "id": "user_01HqRsTuVwXyZaBcDeFgHiJk",
        "email_address": null
      },
      "product_surface": "claude_code",
      "created_at": "2026-07-08T09:15:43Z",
      "updated_at": "2026-07-08T09:52:10Z",
      "tags": {}
    }
  ],
  "next_page": "page_AAEfQx7mPdLkq9Rt2VwHbZk"
}
```

结果按 `created_at` 以时间倒序排列（最新的在前），相同值时按固定的服务器端顺序排列，每个响应最多返回 `limit` 条结果（默认 100，最大 500）。该端点仅支持使用 `page` 和 `next_page` 令牌向前分页（请参阅[对结果进行分页](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed#paginate-results)）：在下一个请求中将响应的 `next_page` 值作为 `page` 查询参数传回，并在 `next_page` 为 `null` 时停止。响应中没有 `has_more` 字段。请在开始遍历列表后的 24 小时内完成遍历；较旧的列表游标仍会被接受，但会根据当前的保留期边界重新评估，因此最早保留活动即将超出保留期的会话可能会被跳过。

在每个会话对象中，`user.id` 始终有值，且在账户删除后仍会保留。当用户的账户已被删除或用户不再是您的密钥可读取的组织的成员时，`user.email_address` 为 `null`。当会话未关联到工作区时，`workspace_id` 为 `null`。一个本地会话对应一个客户端会话 ID：在客户端中打开新对话或清除其上下文会开始一条新的会话记录。对于 Claude Science，列表中还可能包含该应用自身后台工作的单独会话，例如为对话命名。在较新的应用版本中，此类工作包括审阅者和委派轨道。在较旧的应用版本中，部分此类工作会作为额外消息出现在对话本身的记录中。跨越某些应用更新而延续的 Claude Science 对话会显示为两个会话。这些行为均属预期。请将 `id` 值视为不透明字符串；其格式可能会在不另行通知的情况下更改。

对于 Claude for Microsoft 365 以及适用于 Google Docs、Google Sheets 和 Google Slides 的 Claude 加载项，在加载项中删除对话仅发生在客户端，因此不会反映在 API 中：本地会话没有 `deleted_at` 字段，会话会一直保留在列表中，直到因保留期到期而被移除。

本地会话带有 `updated_at`，但没有 `status`：本地会话没有服务器端生命周期状态，其可见性由保留期决定。本地会话被捕获为客户端在会话期间发出的一系列 Claude API 调用（推理调用），保留期分别应用于每个捕获的调用。`created_at` 是会话中最早保留的调用的时间戳，`updated_at` 是其最后一次调用的时间戳，两者均为 UTC。随着较早的调用超过保留期，`created_at` 会相应推后；一旦会话中的每个调用都已过期，该会话将不再被返回；`updated_at` 跟踪最近的调用，在此之前不受影响。由于 `created_at` 在不同运行之间可能会变化，因此当您随时间重新遍历列表时，请按 `id` 去重。为了在会话新增消息时保持对话记录最新，请使用 `updated_at.gte` 筛选器进行轮询，并使连续的时间窗口相互重叠。在列表端点上，`updated_at` 是一个下限：对于在页面边界或 `created_at` 窗口上限处仍处于活动状态的会话，它可能会暂时落后于会话真实的最后活动时间，并且新调用只有在前面提到的短暂处理延迟之后才能被查询到。由于存在这种滞后，请将每次运行的 `updated_at.gte` 设置为比上一次运行的开始时间早几分钟，而不是恰好设置为上一次运行的时间。如果将边界恰好设置为上一次的时间，那么最后一次调用在那一刻仍在建立索引的会话会被静默且永久地遗漏，因为一旦边界越过该调用，之后的任何运行都不会再返回它。请按 `id` 对返回的会话去重，重新获取其对话记录，并按 `id` 对消息去重。检索会话或其消息始终反映确切的最新保留调用，因此对较早的时间窗口定期进行对账，是比扩大重叠范围更彻底的替代方案。

该列表仅包含至少有一个已捕获调用的会话。在针对您组织的捕获开始之前就已结束的会话不会被列出。对于当时已在运行的会话，`created_at` 是其第一个被捕获调用的时间。已列出会话中的某些消息仍可能被标记为不可用，例如因为 Anthropic 的数据处理策略隐去了其内容（请参阅[检索本地会话对话记录](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-a-local-session-transcript)）。

捕获的本地会话内容默认自捕获之日起存储 6 年。组织可以在 claude.ai 中**组织设置**下的[数据与隐私](https://claude.ai/admin-settings/data-privacy-controls)页面上设置有限的自定义对话保留期。如果运行该会话的组织设置了此保留期，则改为适用该保留期，无论它比默认值短还是长。只有为聊天或所有数据设置的保留期才适用；为项目或 Artifacts 设置的保留期不影响本地会话。对该保留期的更改会以两种方式生效。一旦设置更改，端点就会停止返回早于组织当前保留期的活动。然而，每条捕获的消息按照其被捕获时生效的保留期进行存储。因此，之后延长保留期并不会恢复已经过期的内容。在启用了 [HIPAA 就绪](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#hipaa-readiness)的组织中，捕获的本地会话内容自捕获之日起存储 30 天。如果组织的自定义对话保留期更短，则改为适用该保留期。在这些组织中，6 年的默认值不适用。

要直接获取单个会话的元数据，请将其 ID 传给 `GET /v1/compliance/apps/sessions/local/{session_id}`。响应与列表端点返回的会话对象相同，没有外层封装，也不包含记录内容。格式错误的会话 ID 会返回 [400 Bad Request](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#400-bad-request)。单一的 [404 Not Found](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#404-not-found) 涵盖以下四种情况，响应不会对其加以区分：

* 该会话不在您的密钥可读取的组织中（包括其他父组织下的会话）。
* 该会话不存在。
* 该会话启用了零数据保留。
* 该会话中的每个调用都已超出保留期。

`product_surface`（字符串或 `null`）告诉您会话来自哪个产品。如果未记录产品，则为 `null`。否则，它是以下值之一：

* `cowork`：用户机器上 Claude Desktop 中的 Cowork
* `claude_code`：Claude Code
* `claude_science`：Claude Science
* `claude_in_chrome`：Claude in Chrome 浏览器扩展中的内置聊天
* `office_agents/excel`、`office_agents/powerpoint`、`office_agents/word` 或 `office_agents/outlook`：Excel、PowerPoint、Word 或 Outlook 中的 Claude for Microsoft 365
* `office_agents/google_docs`、`office_agents/google_sheets` 或 `office_agents/google_slides`：适用于 Google Docs、Google Sheets 或 Google Slides 的 Claude 加载项
* `office_agents`：Claude for Microsoft 365 或某个 Google 加载项，且未记录具体应用

如果会话单独显示 `office_agents`，则响应中没有其他信息能告诉您它来自这些产品中的哪一个。请不要假定它是 Claude for Microsoft 365。

该值来自会话的最近一次活动，因此可能会随时间变化。API 从 2026 年 10 月 5 日开始记录 Google 相关的值。最近一次活动发生在该日期或之前的 Google 加载项会话可能显示为 `office_agents`。如果用户再次在该会话中工作，它会切换为相应的 Google 值。

<Note>
  **构建向前兼容的处理程序。** 请透传无法识别的 `product_surface` 值，并忽略处理程序未预期的字段，以便在新的产品界面发布时您的集成仍能正常工作。
</Note>

### 本地会话上的标签

用户可以在不属于 claude.ai 项目的本地 Claude Code 或 Cowork 会话上设置标签，例如成本代码。标签功能目前面向[符合条件的 Claude Enterprise 组织](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags)提供。

所有三个本地会话端点都会在 `tags` 对象中返回会话的标签。该对象的格式与[聊天的 `tags` 对象](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#tags-on-a-chat)相同。如果 API 无法读取某个会话的标签，整个请求会返回 503 错误。请按照[本地会话暂时不可用](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#local-sessions-temporarily-unavailable)中的说明，使用退避策略重试。

`tags` 包含随会话最近一次保留的 Claude API 调用发送的标签，因此标签更改只会在会话的下一次调用之后出现。在以下等情况下，`tags` 为 `{}`：

* 最近一次调用没有标签，或是在 claude.ai 项目中发出的。
* 会话所属的组织不符合使用标签的条件。
* 会话所属的组织使用[客户管理的加密密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek)。

[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)不会记录本地会话上的标签更改。要使标签保持最新，请使用相互重叠的 `updated_at.gte` 时间窗口进行轮询，如[用户机器上的会话（本地会话）](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-local-sessions)中所述。

### 检索本地会话对话记录

消息端点返回会话的对话记录，该记录根据捕获的 Claude API 调用重建：包括用户提示、助手文本、工具调用以及工具结果的文本部分，除大小截断外，均按发送时的原样返回。该内容中的 URL、凭据或个人数据不会被屏蔽，因此请将对话记录视为敏感信息。对话记录会省略或替换以下内容：

* 思考块永远不会被包含。
* 请求的系统提示永远不会被返回。取而代之的是一条内容为 `[system prompt content not shown]` 的标记消息（通常每个会话出现一次；没有可用内容的会话不带此标记）。
* 工具定义和 MCP 服务器配置不属于对话记录的一部分。
* 图像、PDF 以及其他二进制或结构化块不会被返回。每个此类块都显示为一个内容为 `[<block type> content not shown]` 的 `text` 块（例如 `[image content not shown]`），并且 `truncated` 设置为 `true`。工具结果中的非文本项，例如[网页搜索](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/web-search-tool)结果或[代码执行工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/code-execution-tool)的输出，会被替换为一个 `[N non-text item(s) not shown]` 条目，并且该工具结果块的 `truncated` 为 `true`。对应的工具调用（其 `input` 中包含搜索查询或代码）仍会被返回。
* `text` 块上的引用元数据（例如基于网络搜索结果的回答上的来源引用）会被省略。文本本身会被返回，并且该块的 `truncated` 设置为 `true`。
* [保存在文件中的连接器文本](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#connector-text-in-files)不会随连接器调用一起返回。调用的 `input` 仅显示对该文件的引用，而已保存的结果仅显示文件路径和简短预览。

诸如 `CLAUDE.md` 之类的项目指令文件显示为普通的用户角色内容。当客户端将技能内容作为消息内容发送时，技能内容会出现在对话记录中，并且不会与其他用户文本区分开。有关覆盖范围摘要，请参阅 [Compliance API 常见问题](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-faq#data-coverage-and-retention)；有关将本地会话与远程会话和 OpenTelemetry 日志记录进行比较的表格，请参阅[端点系列和覆盖范围](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#endpoint-families-and-coverage)。

```bash cURL
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/apps/sessions/local/clls_01HxKpLmNoPqRsTuVwXyZaBc/messages" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

```json Response
{
  "session": {
    "type": "compliance_local_session",
    "id": "clls_01HxKpLmNoPqRsTuVwXyZaBc",
    "organization_uuid": "9a1e0000-0000-0000-0000-000000000000",
    "workspace_id": "wrkspc_01SvYKoWVRVHoEbwESNvzYdR",
    "user": {
      "id": "user_01GpKpLmNoPqRsTuVwXyZaBc",
      "email_address": null
    },
    "product_surface": "cowork",
    "created_at": "2026-07-09T14:02:11Z",
    "updated_at": "2026-07-09T14:02:38Z",
    "tags": {
      "cost_code": "CC-4410"
    }
  },
  "data": [
    {
      "type": "compliance_local_session_message",
      "id": "clsm_01J4KpLmNoPqRsTuVwXyZaBa",
      "role": "user",
      "model": null,
      "created_at": "2026-07-09T14:02:11Z",
      "provenance": {
        "type": "synthetic_marker"
      },
      "content": [
        {
          "type": "text",
          "text": "[system prompt content not shown]",
          "truncated": true
        }
      ]
    },
    {
      "type": "compliance_local_session_message",
      "id": "clsm_01J4KpLmNoPqRsTuVwXyZaBc",
      "role": "user",
      "model": null,
      "created_at": "2026-07-09T14:02:11Z",
      "provenance": null,
      "content": [
        {
          "type": "text",
          "text": "Fix the failing test in tests/auth_test.py",
          "truncated": false
        }
      ]
    },
    {
      "type": "compliance_local_session_message",
      "id": "clsm_01J4KpLmNoPqRsTuVwXyZaBd",
      "role": "assistant",
      "model": "claude-opus-5-6",
      "created_at": "2026-07-09T14:02:11Z",
      "provenance": null,
      "content": [
        {
          "type": "text",
          "text": "I'll read the test file first.",
          "truncated": false
        },
        {
          "type": "tool_use",
          "id": "toolu_01AbCdEfGhIjKlMnOpQrSt",
          "name": "Read",
          "input": "{\"file_path\":\"tests/auth_test.py\"}",
          "truncated": false
        }
      ]
    },
    {
      "type": "compliance_local_session_message",
      "id": "clsm_01J4KpLmNoPqRsTuVwXyZaBe",
      "role": "user",
      "model": null,
      "created_at": "2026-07-09T14:02:38Z",
      "provenance": null,
      "content": [
        {
          "type": "tool_result",
          "tool_use_id": "toolu_01AbCdEfGhIjKlMnOpQrSt",
          "name": "Read",
          "is_error": false,
          "content": [
            {
              "type": "text",
              "text": "def test_login_expiry():\n    ..."
            }
          ],
          "truncated": false
        }
      ]
    },
    {
      "type": "compliance_local_session_message",
      "id": "clsm_01J4KpLmNoPqRsTuVwXyZaBf",
      "role": "assistant",
      "model": "claude-opus-5-6",
      "created_at": "2026-07-09T14:02:38Z",
      "provenance": null,
      "content": [
        {
          "type": "text",
          "text": "The test was asserting on a stale expiry timestamp. I've updated it.",
          "truncated": false
        }
      ]
    }
  ],
  "next_page": null
}
```

响应在分页的 `data` 数组旁嵌入了一个 `session` 封装对象。此示例中的第一条记录是代替请求系统提示的标记；其 `provenance` 将在本节后面介绍。在此端点上，`user.email_address` 始终为 `null`：消息端点不解析电子邮件地址，因此此处的 `null` 并不表示用户的账户已被删除。要将会话归属到某个电子邮件地址，请将 `user.id` 与[列表端点](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-local-sessions)或检索端点（`GET /v1/compliance/apps/sessions/local/{session_id}`）的结果进行关联。

默认情况下，消息按从旧到新的顺序返回；传递 `order=desc` 可反转顺序。分页使用与列表端点相同的 `page`/`next_page` 方案，`limit` 默认为 100，最大为 1,000。当响应达到其大小限制时，页面可能会提前结束，因此消息数少于 `limit` 的页面并不意味着您已到达末尾；请继续分页，直到 `next_page` 为 `null`。页面游标绑定到签发时所对应的会话和排序顺序，并且一次遍历的游标会在其第一页之后 24 小时过期：过期的游标会返回 [400 Bad Request](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#400-bad-request)，提示您在不带 `page` 参数的情况下重新开始，重新开始的遍历会反映当前的保留边界。为其他会话或其他 `order` 签发的游标也会作为无效游标返回 400。

对于非常大的会话，消息端点可能会对某个页面返回 400，消息表明该页面太大而无法读取；请参阅[记录页面过大](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#transcript-page-too-large)。请勿重试该请求。如果该请求使用了 `order=desc`，请改为从第一页开始按从旧到新的顺序读取该会话，不带 `order` 也不带 `page`，并将客户端的请求超时设置为至少 5 分钟。如果按从旧到新顺序读取的页面返回相同的错误，请按照该错误指南条目中的说明操作。

对于非常大的会话，消息端点还可能返回一个 429，其 `error.details.error_code` 为 `transcript_read_server_busy`。这并不意味着您的组织超出了速率限制。与 400 不同，请重试该请求：等待 `retry-after` 标头中指定的秒数，然后原样再次发送相同的请求（如果原请求带有 `page` 值，则使用相同的值）。请参阅[服务器正忙于读取大型记录](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#server-busy-reading-large-transcripts)。

每条消息都带有一个 `role`（`user` 或 `assistant`）以及一个由 `text`、`tool_use` 和 `tool_result` 块组成的 `content` 数组。它还带有一个 `model`：对于从 Claude API 捕获的助手轮次，这是提供该轮次服务的模型。在用户消息以及任何设置了 `provenance` 的助手消息上，`model` 为 `null`，因为客户端声明的历史记录和合成标记并非由模型生成，而对于不可用的内容，提供服务的模型是未知的。`text` 块带有 `text` 和 `truncated`。`tool_use` 块带有 `id`、`name`、`input` 和 `truncated`，其中 `input` 是 JSON 编码的字符串而非对象。`tool_result` 块带有 `tool_use_id`、`name`、`is_error`、一个由 `text` 条目组成的 `content` 数组，以及 `truncated`。MCP 工具调用和结果，以及大多数服务器工具调用和结果，都会被规范化为相同的 `tool_use` 和 `tool_result` 结构；任何其他块类型都会显示为 `[<block type> content not shown]` 占位符。在轮次被保留期间，消息的 `id` 保持稳定。从同一推理调用重建的每条消息都带有该调用的时间戳，因此连续的消息常常具有相同的 `created_at` 值；请保留返回的顺序，而不要按时间戳重新排序。

每条消息还带有一个 `provenance` 字段，描述其内容是如何被捕获的。对于由 Claude API 捕获的已验证内容（这是常见情况），`provenance` 为 `null`。否则，它是一个对象，其 `type` 标记了例外情况：

* `content_unavailable` 表示内容无法返回。`content` 数组为空，`provenance.reason` 说明原因。`not_captured` 表示该轮次没有可用内容。它并不能证明没有存储任何记录：Anthropic 的数据处理策略对 Compliance API 隐去的内容也以相同原因报告，在其他方面已被捕获的会话中因此类原因而不可用的单个轮次也是如此。不可用的客户管理密钥是唯一的例外，它会改为返回 [503 Service Unavailable](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#local-sessions-temporarily-unavailable)。`client_aborted` 表示客户端在响应完成之前关闭了连接或取消了请求，因此该轮次的响应未被捕获；已流式传输到客户端的任何部分输出均不包含在内，且此原因仅适用于助手角色的轮次。`cmek_key_revoked` 保留用于以您组织的客户管理密钥加密、且该密钥不可用（例如已被撤销）时的内容。目前不会返回该原因，因为不可用的密钥会产生 503，但为了向前兼容，请对其进行处理。`retention_elapsed` 表示内容已超出保留期。`oversize` 表示单条消息超过了每条消息的大小上限；该消息仍会被返回，但 `content` 数组为空。
* `client_asserted` 标记由客户端作为对话历史提供、且无法与捕获的响应匹配的助手消息；其作者身份未经验证。
* `synthetic_marker` 标记由端点本身生成的记录，例如代替系统提示的标记。当客户端在会话中途重写或压缩其对话历史时（例如，在上下文压缩之后），对话记录会在该位置插入一条标记消息，并继续显示客户端发送的新内容。当您的组织设置了有限的保留期且该新内容包含助手消息时，对话记录会隐去新内容中直至并包括其最后一条助手消息的部分（由第二条标记说明这一点），并且仅显示该位置之后的用户消息，随后是会话的其余部分。

标记消息和客户端声明的消息以一个带方括号的说明性 `text` 块开头，并标记为 `truncated: true`，例如 `[system prompt content not shown]`。请将这些记录视为存在但不可用或未经验证，而不是缺失，并容忍无法识别的 `provenance` 类型和原因。

有两个参数限制每个工具块返回的字节数：`tool_use_input_max_bytes` 和 `tool_result_max_bytes`，默认值均为 10,000 字节。传入 `-1` 可使用服务器最大值（每个字符串约 1 MiB）；传入 `0` 会返回 [400 Bad Request](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#400-bad-request)，超过最大值的值会被限制为最大值。被任一上限截断的字符串会在字符边界处截断，并附加一个带内后缀（例如 `…[truncated; pass tool_result_max_bytes=-1 for the server max]`），其所在块带有 `"truncated": true`。因此，被截断的 `tool_use` `input` 不再是有效的 JSON，所以请仅从未被截断的块中解析工具输入（或提高上限后重新获取）。类型为 `text` 的块始终以相同的服务器最大值（约 1 MiB）为上限；没有参数可以提高该上限，达到该上限的 `text` 块也带有 `"truncated": true`。

Claude Science 通过其 `repl` 工具运行的代码来调用连接器（MCP 服务器），而不是作为单独命名的工具调用，因此 Claude Science 对话记录中没有以连接器命名的块。每个连接器调用都出现在 `repl` `tool_use` 块的 `input` 中的代码里（例如，一个 `host.mcp("<server>", "<tool>", ...)` 调用），而连接器输出仅在该代码将其打印出来时才会出现在对应的 `tool_result` 中。Cowork 和 Claude Code 会话则不同：它们以各自的 `mcp__<server>__<tool>` 名称调用每个连接器工具，该名称即为 `tool_use` 块的 `name`。要监控 Claude Science 会话中的连接器使用情况，请解析 `input` 字符串并匹配其中包含的代码，而不是匹配工具名称。对于这些会话，请传递 `tool_use_input_max_bytes=-1`，以便较长的代码输入以服务器最大值为上限返回，而不会在连接器调用出现之前就在 10,000 字节的默认值处被截断。

记录内容遵循[用户机器上的会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-local-sessions)中所述的保留期。当会话最早的调用已超出保留期时，记录以一个 `reason` 为 `retention_elapsed` 的 `content_unavailable` 占位符开头，随后是已保留的消息。当会话中的每个调用都已超出保留期时，消息端点返回 [404 Not Found](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#404-not-found)，这与您的密钥无法读取的组织中的会话、不存在的会话以及启用了零数据保留的会话的情况相同。格式错误的会话 ID 会返回 [400 Bad Request](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#400-bad-request)。

## 云端会话（远程会话）

在 claude.ai 网页版或移动端启动的 Cowork 会话以及在 Slack 中启动的 Claude Tag 会话在云端由 Anthropic 管理的环境中运行；Claude Tag 会话也可以在自托管的运行器池上运行。Compliance API 通过两个端点公开这些远程会话：`GET /v1/compliance/apps/sessions/remote` 列出会话元数据，`GET /v1/compliance/apps/sessions/remote/{session_id}/messages` 返回单个会话的对话记录。两者都需要 `read:compliance_user_data` 范围，并且都会计入共享的 Compliance API “rate limit”（速率限制），同时还会计入这些端点专用的第二个请求配额；请参阅 [429 Too Many Requests](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#429-too-many-requests)。

列表端点默认使用组织范围：省略 `organization_ids[]` 即可包含您的密钥可读取的所有 claude.ai 组织，或传入最多 500 个值以缩小范围。若要改为将列表限定到特定用户，请传入 1–10 个 `user_ids[]` 值。可从[列出组织用户](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data#list-organization-users)获取这些 ID。该筛选器匹配会话的所属用户，因此只要设置了 `user_ids[]`，由代理拥有的会话（包括由代理拥有的 Claude Tag 会话）就会被排除。使用 `created_at` 范围参数（`gte`、`gt`、`lt`、`lte`，采用 RFC 3339 格式）在时间上限定结果。不存在 `scheduled_task_id` 筛选器。若要改为按最新活动列出会话，请参阅[轮询有新活动的会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#poll-for-sessions-with-new-activity)。以下请求列出自给定日期以来创建的会话。

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/apps/sessions/remote" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21" \
  --data-urlencode "created_at.gte=2026-06-01T00:00:00Z" \
  --data-urlencode "limit=100"
```

```json Response
{
  "data": [
    {
      "id": "cse_01WpQrStUvXyZaBcDeFgHjK6",
      "organization_uuid": "91012d09-e48b-438e-a489-1bebfd8fa6f9",
      "user": {
        "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
        "email_address": "user@example.com"
      },
      "agent_id": null,
      "started_by_user": null,
      "status": "active",
      "created_at": "2026-07-01T17:04:05Z",
      "updated_at": "2026-07-01T18:00:41Z",
      "product_surface": "cowork_remote",
      "claude_project_id": "claude_proj_01KGp4eZNug9ri4kE35RSppq",
      "scheduled_task_id": null,
      "tags": {}
    },
    {
      "id": "cse_01TkNpRsUvWxYzAbCdEfGhJ4",
      "organization_uuid": "91012d09-e48b-438e-a489-1bebfd8fa6f9",
      "user": {
        "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
        "email_address": "user@example.com"
      },
      "agent_id": null,
      "started_by_user": null,
      "status": "archived",
      "created_at": "2026-06-28T09:15:22Z",
      "updated_at": "2026-06-28T09:47:10Z",
      "product_surface": "cowork_remote",
      "claude_project_id": null,
      "scheduled_task_id": "trig_01HnRsTuVwXyZaBcDeFgHjK7",
      "tags": {
        "cost_code": "CC-4410"
      }
    }
  ],
  "next_page": "page_AAEfMk93cXpYdGxrZXk"
}
```

默认情况下（`order_by=created_at`），结果按 `created_at` 以时间倒序排列（最新的在前）。每个响应最多包含 `limit` 条结果（默认 100，最大 500）。该端点使用 `page` 和 `next_page` 令牌进行分页（请参阅[对结果进行分页](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed#paginate-results)）：在下一个请求中将响应的 `next_page` 值作为 `page` 查询参数传回，并在 `next_page` 为 `null` 时停止。

会话由用户或代理所有，绝不会同时由两者所有。对于用户拥有的会话，`user` 包含所有者的 ID 和电子邮件地址（当该用户不再是您的密钥可读取的组织的成员时，`email_address` 为 `null`），且 `agent_id` 为 `null`。对于代理拥有的会话（例如，在 Slack 中通过提及启动的 Claude Tag 会话），`user` 为 `null`，`agent_id` 包含代理的 ID（前缀为 `cagt_`）。在这些会话中，`started_by_user` 在有记录时标识启动该会话的人员，因此在 Claude Tag 会话中它可能为 `null`。在用户拥有的会话中，`started_by_user` 为 `null`。

Cowork 计划任务在云端的每次运行都发生在一个所有者与该任务相同的会话中。当用户在 Cowork 中创建该任务时，这些会话由用户拥有：`user` 标识该用户，`agent_id` 和 `started_by_user` 为 `null`。指定该用户的 `user_ids[]` 筛选器会匹配这些会话。一次运行可以启动新会话，也可以继续现有会话。当一次运行继续现有会话时，该会话的 `created_at` 是会话开始的时间，而不是该次运行发生的时间。

`scheduled_task_id`（前缀为 `trig_`）是启动该会话的那次运行所属任务的 ID；该任务可能已不存在。当未记录任何任务时，它为 `null`，即使有任务启动了该会话或在其中运行也是如此。继续现有会话的运行不会更改该会话的 `scheduled_task_id`。没有任何会话字段包含任务的名称或计划。

`claude_project_id` 是会话所属的 [claude.ai 项目](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#retrieve-projects-and-attachments)的 ID（前缀为 `claude_proj_`；在新版项目体验中，前缀为 `chan_`），当会话不属于任何项目时为 `null`。对于在新版项目体验中的项目被删除后仍然保留的会话，它也可能为 `null`。请参阅[删除可能保留的内容](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#content-the-delete-can-leave)。

`status` 为 `pending`、`active`、`paused`、`archived` 或 `failed` 之一。会话在预配期间处于 `pending` 状态；`pending` 会话尚无对话记录，在预配完成之前，消息端点会对其返回 404。已删除的会话永远不会被返回。

`product_surface`（字符串或 `null`）标识创建该会话的产品。`claude_projects` 表示新版项目体验中的会话。请参阅[列出项目的会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#list-a-projects-sessions)。`cowork_remote` 表示云端的 Cowork 会话，包括在 claude.ai 网页版或移动端启动的会话以及 Cowork 计划任务的云端运行。`claude_tag` 表示在 Slack 中启动的 Claude Tag 会话。

若要检索统一 Claude 体验中的聊天（包括在云端运行的部分），请使用聊天端点（[获取聊天消息](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/messages/list)）。远程会话列表还会以 `cowork_remote` 的形式返回此类聊天在其中继续进行的会话，因此同时导出聊天和远程会话时，该部分工作的大部分内容会出现两次。两者都可能包含对方所没有的内容，因此请同时保留这两种记录。例如，远程会话中的用户消息不包含附加的文件或粘贴的长文本，并且通常不会表明它们存在。聊天会在 `files` 中列出它们。有关聊天不包含的内容，请参阅[聊天消息不返回的内容](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#what-chat-messages-do-not-return)。

<Note>
  **构建向前兼容的处理程序。** 对于无法识别的 `status` 和 `product_surface` 值，请直接透传，并忽略处理程序未预期的字段，以便在新的状态和产品界面发布后，您的集成仍能正常工作。
</Note>

### 远程会话上的标签

用户可以在自己拥有且不属于项目的会话上设置标签，例如成本代码。标签功能目前面向[符合条件的 Claude Enterprise 组织](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags)提供。

两个远程会话端点都会在 `tags` 对象中返回会话的标签。该对象的格式与[聊天的 `tags` 对象](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#tags-on-a-chat)相同。如果 API 无法读取某个会话的标签，整个请求会返回 503 错误。请按照 [500 Internal Server Error](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#500-internal-server-error) 中的说明，使用退避策略重试。

没有标签的会话为 `{}`。在以下等情况下，会话也可能为 `{}`：

* 会话属于某个项目。
* 会话使用[客户管理的加密密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek)存储。
* 会话所属的组织不符合使用标签的条件。

要获取单个会话的当前标签，请读取其[对话记录响应](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-a-remote-session-transcript)中的 `session.tags`。在该响应中，`claude_project_id` 始终为 `null`。如果 `tags` 为 `{}`，请使用列表端点查看该会话是否属于某个项目。

按 `updated_at` 轮询可能会遗漏标签更改。要跟踪标签更改，请读取[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)中的 `ccr_session_tags_updated` 活动。该活动有以下限制：

* 该活动列出已更改的标签键的 ID，但从不包含标签键的文本或值。要读取标签键的文本，请参阅[聊天上的标签](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#tags-on-a-chat)。
* 将会话移入或移出项目不会记录该活动。
* 当聊天在某个会话中继续进行时，该会话上的标签更改会改为记录 `claude_chat_tags_updated`。

### 列出项目的会话

在[新版项目体验](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#the-new-projects-experience)中，项目的对话及其每个线程作为一个或多个远程会话运行。在每个此类会话上，`product_surface` 为 `claude_projects`，`claude_project_id` 为该项目的 ID。`user` 标识项目的所有者，`agent_id` 为 `null`。在用户机器上运行的线程也可能作为本地会话返回，并且没有任何字段将两者关联起来。

远程会话列表会返回这些会话，但可能会省略其中一些：

* 无论是否使用项目筛选器，该列表都可能省略在 2026 年 11 月 13 日之前启动的会话。
* 如果不使用该筛选器，该列表还会省略在 Compliance API 为您的组织涵盖这些项目之前启动的会话。请使用该筛选器列出这些会话。
* 如果不使用该筛选器，该列表还会省略该项目的 Claude Code 计划任务中拥有自己会话的运行。

要仅列出特定项目的会话，请传入 1–10 个 `project_ids[]` 值。该筛选器仅接受新版项目体验中项目的 ID（`is_coordinated` 为 `true`），您可以从[列出项目](https://platform.claude.com/docs/zh-CN/api/compliance/apps/projects/list)获取这些 ID。请求必须恰好涵盖一个组织：如果您的密钥可以读取多个组织，请将项目的 `organization_uuid` 作为唯一的 `organization_ids[]` 值传入。您不能将该筛选器与 `user_ids[]` 组合使用。该筛选器接受合计最多包含 5,000 个会话的项目。违反上述任一规则的请求会返回 400。请参阅[无效的项目筛选器](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#invalid-project-filter)。以下请求列出一个项目的会话。

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/apps/sessions/remote" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21" \
  --data-urlencode "organization_ids[]=91012d09-e48b-438e-a489-1bebfd8fa6f9" \
  --data-urlencode "project_ids[]=chan_01Hq7ZkXw3Tn5vB8mRc2LdPy"
```

```json Response
{
  "data": [
    {
      "id": "cse_01RmTvWxYzAbCdEfGhJkMnP8",
      "organization_uuid": "91012d09-e48b-438e-a489-1bebfd8fa6f9",
      "user": {
        "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
        "email_address": "user@example.com"
      },
      "agent_id": null,
      "started_by_user": null,
      "status": "active",
      "created_at": "2026-12-01T16:20:11Z",
      "updated_at": "2026-12-01T16:42:57Z",
      "product_surface": "claude_projects",
      "claude_project_id": "chan_01Hq7ZkXw3Tn5vB8mRc2LdPy",
      "scheduled_task_id": null,
      "tags": {}
    }
  ],
  "next_page": null
}
```

该筛选器会返回在项目对话或线程中进行的计划任务运行。

如果该项目的计划任务中拥有自己会话的运行是在 2026 年 11 月 24 日或之后启动的，该筛选器也可以返回这些运行。它还会返回从经典项目移入该项目的大多数会话。这些会话保留其自身的 `product_surface`，例如 `cowork_remote`，对于 Claude Code 计划任务的运行则为 `null`。

除用户机器上的线程外，该筛选器不会返回由项目的某个会话为用户启动的会话。项目的 `chats_count` 也不会统计这些会话。

### 轮询有新活动的会话

要使导出保持最新，请先按默认顺序将每个会话列出一次。然后，使用 `order_by=updated_at` 和 `updated_at.gte`（或 `updated_at.gt`）进行"poll"（轮询），以列出自给定时间以来处于活动状态的会话，最早活动的排在前面。在此端点上，`updated_at` 是会话最新对话记录活动的时间。该列表可能包含最后活动时间略早于您传入时间的会话。以下请求列出自给定时间以来有活动的会话。

```bash cURL
curl --fail-with-body -sS -G \
  "https://api.anthropic.com/v1/compliance/apps/sessions/remote" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21" \
  --data-urlencode "order_by=updated_at" \
  --data-urlencode "updated_at.gte=2026-12-03T08:00:00Z" \
  --data-urlencode "limit=500"
```

每个条目的字段与默认顺序中的相同。每次运行时请执行以下操作：

* **从您上一次完成的运行开始时间之前约 2 小时开始。** 当一次运行到达 `null` 的 `next_page` 并且您已获取其对话记录时，该运行即完成。将按默认顺序进行的首次列出计为一次运行。记录每次运行的开始时间，并将下一次运行的 `updated_at.gte` 设置为上一次完成的运行开始时间之前约 2 小时。不要使用您收到的最新 `updated_at`：`updated_at` 可能滞后于活动，在较长的轮次中可能滞后 1 小时或更久，并且一个会话的时间可能在另一个会话较晚的时间之后才被存储。
* **跟随 `next_page` 直到其为 `null`，** 并在每一页上使用相同的参数。该列表会跟随新的活动，并在到达当前时间时结束。
* **按 `id` 去重。** 相互重叠的运行会多次返回同一会话；如果会话在某次运行期间处于活动状态，单次运行也可能如此。请保留最新的条目，即使会话的 `updated_at` 未发生变化也要重新获取其对话记录，并按 `id` 对其消息去重。

在第一页上，`updated_at.gte` 或 `updated_at.gt` 必须在最近 30 天之内。在间隔较长时间之后，请先按默认顺序将每个会话列出一次，然后再次进行轮询。

此外，请不时按默认顺序列出每个会话。在极少数情况下，会话的活动时间会延迟记录或根本未被记录，轮询会在没有任何错误的情况下遗漏该活动。获取会话的对话记录不依赖于该时间。状态变更和删除不会推进 `updated_at`，因此轮询也不会报告它们。

使用 `order_by=updated_at` 时，您唯一可以使用的其他筛选器是 `organization_ids[]`，并且 `updated_at.*` 筛选器仅在使用 `order_by=updated_at` 时有效。违反上述任一规则的请求会返回 400。请参阅[无效的远程会话排序或筛选器](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#invalid-remote-session-order-or-filter)。这些请求还有其自己的速率限制。请参阅 [429 Too Many Requests](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#429-too-many-requests)。

### 检索远程会话对话记录

消息端点返回会话的对话记录：用户提示、助手响应，以及工具调用和结果。不包含思考块和图像。有关覆盖范围摘要，请参阅 [Compliance API 常见问题](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-faq#data-coverage-and-retention)；有关远程会话与本地会话以及 Cowork 的 OpenTelemetry 日志记录的对比表，请参阅[端点系列和覆盖范围](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#endpoint-families-and-coverage)。

对话记录并不包含 Claude 收到的每条消息，并且并非每条 `user` 消息都来自人。请参阅[远程会话对话记录遗漏的内容](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#remote-transcript-gaps)。

```bash cURL
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/apps/sessions/remote/cse_01WpQrStUvXyZaBcDeFgHjK6/messages" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

```json Response
{
  "session": {
    "id": "cse_01WpQrStUvXyZaBcDeFgHjK6",
    "organization_uuid": "91012d09-e48b-438e-a489-1bebfd8fa6f9",
    "user": {
      "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
      "email_address": null
    },
    "agent_id": null,
    "started_by_user": null,
    "status": "active",
    "created_at": "2026-07-01T17:04:05Z",
    "updated_at": "2026-07-01T18:00:41Z",
    "product_surface": "cowork_remote",
    "claude_project_id": null,
    "scheduled_task_id": null,
    "tags": {}
  },
  "data": [
    {
      "id": "csev_01HjKmNpQrStUvWxYzAbCdE2",
      "role": "user",
      "created_at": "2026-07-01T17:04:05Z",
      "content": [
        {
          "type": "text",
          "text": "Summarize the customer feedback in the attached spreadsheet.",
          "truncated": false
        }
      ],
      "sent_by_user_id": null,
      "content_unavailable": false
    },
    {
      "id": "csev_01BcDeFgHjKmNpQrStUvWxY4",
      "role": "assistant",
      "created_at": "2026-07-01T17:04:06Z",
      "content": [
        {
          "type": "text",
          "text": "I'll start by reading the spreadsheet...",
          "truncated": false
        }
      ],
      "sent_by_user_id": null,
      "content_unavailable": false
    }
  ],
  "next_page": null
}
```

响应在分页的 `data` 数组旁嵌入了一个 `session` 封装对象。在此端点上，该封装对象中的 `user.email_address`、`started_by_user` 和 `claude_project_id` 始终设置为 `null`；请改为从列表端点获取这些值。该封装对象的 `scheduled_task_id` 与列表端点上的值相同。

消息默认按从旧到新的顺序返回；传入 `order=desc` 可反转顺序。分页使用与列表端点相同的 `page`/`next_page` 方案，`limit` 默认为 100，最大为 1,000。当响应达到其大小限制时，页面可能会提前结束，因此消息数少于 `limit` 的页面并不意味着您已到达末尾；请持续分页，直到 `next_page` 为 `null`。

每条消息都带有一个 `role`（`user` 或 `assistant`）以及一个由 `text`、`tool_use` 和 `tool_result` 块组成的 `content` 数组。消息的 `created_at` 值是提交时间戳：连续的消息可能共享同一时间戳或出现轻微的顺序颠倒，因此请保留返回的顺序，而不要按 `created_at` 重新排序。在代理拥有的会话中，当可以确定归属时，`sent_by_user_id` 会记录发送某条用户消息的用户；否则为 `null`，所有助手消息上也均为 `null`。当消息的内容完全无法返回时（例如超出大小限制），该消息会带有设置为 `true` 的 `content_unavailable`。

有两个参数限制每个工具块返回的字节数：`tool_use_input_max_bytes` 和 `tool_result_max_bytes`，默认值均为 10,000 字节。传入 `-1` 可使用服务器最大值（每个字符串约 1 MiB）；传入 `0` 会返回 [400 Bad Request](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#400-bad-request)。被任一上限截断的块带有 `"truncated": true`，且被截断的 `tool_use` 输入不再是有效的 JSON，因此请仅从未被截断的块中解析工具输入（或提高上限后重新获取）。

对于 `pending` 会话、不存在或已删除的会话，以及位于您的密钥无法读取的组织中的会话，消息端点会返回 [404 Not Found](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#404-not-found)。

### 保存在文件中的连接器文本

在某些组织中，Claude 可以通过文件传递连接器文本，而不是将其写入对话中。在这种情况下，`tool_result` 块通常会以额外的、包含该文本的 `text` 条目结尾，因此请同时扫描工具输入和工具结果。

* **发送到连接器的文本：** `tool_use` 块的 `input` 中包含 `sha256:<hash>:<path>`，用以代替较长的文本参数。结果会为每个此类引用在末尾附加一个条目：先是一行 `[Text from file sha256:<hash>:<path>]`，然后是文本。该条目可能缺失，例如当调用被拒绝或用户在调用运行期间停止 Claude 时。当文本在发送前被编辑，或会话在自托管的运行器池上运行时，该条目也可能缺失。文件上传和附件使用相同类型的引用，但不会产生条目。
* **保存到文件的连接器结果：** 结果包含文件路径和简短预览。其末尾附有一个或多个条目，每个条目先是一行 `[Text from file <path>]`，然后是保存的文本。这些条目可能缺失，例如当结果过长而无法在对话中显示时。

每个条目默认截断为 10,000 字节。要获取更多内容，请传入 `tool_result_max_bytes=-1`。对于[聊天消息](https://platform.claude.com/docs/zh-CN/api/compliance/apps/chats/messages/list)，默认值为 10,000 个字符，参数为 `tool_result_max_chars`。

工具可能返回看起来像条目的文本。要确认发送的文本，请取一个未被截断的条目，将其第一行之后的 UTF-8 文本的 SHA-256 哈希值与 `input` 中的哈希值进行比较。保存的文本没有可供核对的哈希值。

本地会话对话记录不包含这些条目。

### 远程会话对话记录遗漏的内容

在 Claude Tag 中，来自其他 Claude 会话的消息以及其他机器人的 Slack 帖子可能会在某人的轮次之外到达会话。其中大多数会作为带有 `delivery` 对象的 `user` 消息返回，该对象说明每条消息是如何到达的，并在有记录时说明由谁发送。

对话记录有以下限制：

* 在任何远程会话中，`user` 消息都可能包含[由 Anthropic 为 Claude 添加的文本](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#text-that-anthropic-adds)。对话记录会遗漏其中的部分文本。
* 并非每条 `user` 消息都来自人，即使它没有 `delivery` 对象也是如此。应用通过某人的 Slack 账户发布的帖子可能会显示为 `user` 消息。Claude 在该人自己的会话中给出的回答也可能如此。
* Claude 并不会收到每条 Slack 帖子，因此如果您需要每条帖子，请保留您的 Slack 历史记录。

### Anthropic 添加到用户消息中的文本

在任何远程会话中，Anthropic 的服务器都可能向 `user` 消息中添加供 Claude 使用的文本。对话记录会遗漏其中的部分文本，并且并不总是标记其余部分。在 Claude Tag 和[新版项目体验](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#the-new-projects-experience)中，部分添加的文本位于 `text` 块内的 XML 风格标签之间：

* **`<system-note>`** 包含给 Claude 的说明，例如如何处理该消息，或会话中发生了哪些变化。
* **`<session-context nonce="...">`** 包含会话的指令和上下文，例如项目的指令和记忆。它通常位于第一条 `user` 消息的开头，也可能构成整条消息。其结束标签会重复 `nonce` 属性。

对话记录可能会遗漏 Anthropic 添加的标签之间的部分或全部文本，并且没有任何字段标记这种遗漏。标签会保留，因此对话记录中可能会出现一对空标签，例如 `<system-note></system-note>`。

用户也可以在消息中输入这些标签，因此仅凭标签并不能证明文本由谁编写。一对空标签也不能证明有文本被遗漏。在扫描或审查对话记录时，请将标签之间的文本一并纳入。

## Claude Duet 会话

[远程会话端点](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-remote-sessions)会返回 Claude Duet 会话（处于 beta 阶段），其 `product_surface` 设置为 `claude_duet`。其对话记录会遗漏部分内容，包括以下内容：

* 语音通话中 Claude 一方的内容
* 记忆、内部工具，以及许多其他工具的输入和结果
* 求助热线和选举信息横幅
* 从其他产品移入的会话中 Claude 较早的轮次

Claude Duet 会话可能会在其 `updated_at` 不变的情况下新增消息，因此请定期重新获取其对话记录。

## 保留与删除

会话端点是只读的；无法通过这些端点删除本地和远程会话。本地会话对话记录默认保留 6 年；如果您的组织设置了有限的自定义对话保留期，则按该期限保留；在启用了 HIPAA 就绪的组织中保留 30 天，如[用户机器上的会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-local-sessions)中所述。

远程会话对话记录（例如云端的 Cowork）没有默认保留期。Claude 从聊天中启动的云端会话会随聊天一起删除，包括当您组织的自定义对话保留期删除该聊天时。

删除计划任务也会删除其各次运行所启动的会话。请参阅[计划任务的限制](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#limits-for-scheduled-tasks)。

当用户在[新版项目体验](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#the-new-projects-experience)中删除项目时，该项目的对话及其线程的会话会随之一起删除。

通过 Compliance API 删除此类项目也会删除其远程会话。请参阅[删除新版项目体验中的项目或文件](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience)。

Claude Tag 会话对话记录也没有默认保留期。在以下情况下，这些对话记录会被删除：

* 从 Claude Tag 中移除频道，但[移除频道后保留的内容](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/remove-a-channel#after-removal)除外。
* 在 Slack 中删除频道。
* 断开 Slack 工作区或 Enterprise Grid 的连接。
* 从工作区卸载 Slack 应用。

从 Enterprise Grid 中移除组织范围的安装不会删除它们。在移除频道或断开工作区连接之前，请导出您必须保留的任何 Claude Tag 对话记录。

会话一旦被删除，远程会话端点将不再返回该会话，且其对话记录无法通过 Compliance API 恢复。要了解会话保留与 Anthropic 其他保留安排的关系，请参阅 [API 与数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention)。

## 计划任务的限制

远程会话列表会返回 Cowork 计划任务的云端运行，包括用户在统一 Claude 体验中创建的任务。以下限制适用：

* **Claude Code 任务：** 该列表不会返回 [Claude Code 云端定时任务](https://code.claude.com/docs/zh-CN/routines)的大多数运行。它可以返回属于新版项目体验中某个项目的运行。请参阅[列出项目的会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#list-a-projects-sessions)。例如，用户通过在计划任务表单中添加代码仓库、GitHub 事件触发器或 API 触发器来创建 Claude Code 云端定时任务。
* **管理任务：** 没有任何 Compliance API 端点可以列出、检索或删除计划任务。
* **任务的更改：** [活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)不会记录用户何时创建、编辑或删除任务。
* **已删除的任务：** 当用户删除任务时，该任务各次运行所启动的会话会被删除，且无法通过 Compliance API 恢复。活动源不会记录这些删除操作。

用户可以随时删除任务，因此请定期导出您必须保留的对话记录。

## 后续步骤

<CardGroup cols={2}>
  <Card title="检索和删除聊天、文件和项目" href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data">
    使用同一个 Compliance Access Key 访问 claude.ai 聊天内容、文件附件和项目。
  </Card>

  <Card title="Compliance API 常见问题" href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-faq#data-coverage-and-retention">
    逐字段汇总会话对话记录所包含的内容，以及其他常见问题。
  </Card>

  <Card title="处理 Compliance API 错误" href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors">
    原样的错误负载及每种错误的修复方法。
  </Card>

  <Card title="API 参考" href="https://platform.claude.com/docs/zh-CN/api/compliance/apps">
    Compliance API 的端点路径、参数和响应架构。
  </Card>
</CardGroup>
