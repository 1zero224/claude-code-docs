---
title: Compliance API
url: https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api
description: 以编程方式访问您组织的 Claude 活动、聊天、文件、项目、Claude 应用中的会话以及用户，用于合规、审计和治理。
---

“Compliance API”（合规 API）让 Claude Enterprise 和 Claude Console 客户能够以编程方式访问其组织的 “Activity Feed”（活动源）。对于 Claude Enterprise 组织，它还涵盖：所有关联组织中的用户、角色和群组目录；每个组织当前生效的设置；claude.ai 组织中的底层聊天、文件和项目；以及 Cowork、Claude Code、Claude Science、Claude for Microsoft 365、适用于 Google Docs、Google Sheets 和 Google Slides 的 Claude 加载项、Claude in Chrome、Claude Tag 以及新版项目体验中的会话。安全、法务和合规团队使用它来审计活动、检索或删除内容，并将事件输送到下游工具中。

<Note>
  有两种密钥类型可以解锁 Compliance API。**Compliance Access Key**（合规访问密钥，在 claude.ai 中创建）可以访问所有端点（Safety Cases API 的部分功能除外），而 **Admin API key**（Admin API 密钥，在 Claude Console 中创建）可以访问活动源。在您的组织可以使用 [Safety Cases API](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access) 期间创建的 Admin API 密钥也可以访问该 API。有关完整的密钥类型比较，请参阅[您需要哪种密钥？](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#which-key-do-you-need)。
</Note>

以下调用返回您组织中最近的活动事件。任何具有 `read:compliance_activities` 作用域的密钥都可以发起此调用。要创建密钥并授予其该作用域，请参阅[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access)。

```bash cURL
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/activities?limit=1" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

成功的响应会返回一个 JSON 对象，其中包含 `data`（一个 `Activity` 记录数组）、`has_more`、`first_id` 和 `last_id`：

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

***

## Compliance API 的工作原理

所有端点都位于 `/v1/compliance/*` 之下，并且每个请求都需要携带 `anthropic-version` 标头（[API 版本](https://platform.claude.com/docs/zh-CN/api/versioning)）。发送请求的方式取决于您的组织：

* **拥有 Compliance Access Key 或 Admin API 密钥的组织：** 请将请求发送到 `https://api.anthropic.com`，并在 `x-api-key` 标头中传递密钥。要配置密钥，请参阅[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access)。
* **Claude Models on Google Cloud (Anthropic managed) 组织：** 您不会创建这些密钥。要读取活动源或调用 [Safety Cases API](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api?cloud=gcp#get-access)，请使用平台的凭据以及不含工作区的基础 URL。请参阅[在 Claude Models on Google Cloud (Anthropic managed) 上发出请求](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests)。
* **Claude Platform on AWS 组织：** 您不会创建这些密钥。要读取活动源或调用 [Safety Cases API](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api?cloud=aws#get-access)，请使用平台的基础 URL 和凭据。请参阅[在 Claude Platform on AWS 上发出请求](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#making-requests)。

密钥的类型和作用域决定了它可以访问的内容：

* 活动源（`GET /v1/compliance/activities`）可供任何携带 `read:compliance_activities` 作用域的密钥使用。有关筛选器、分页和完整的 `Activity` 对象，请参阅[查询活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)。
* 其余端点需要携带相关作用域的 Compliance Access Key。例外情况是 [Safety Cases API](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access)。在您的组织可以使用该 API 期间创建的 Console Admin API 密钥也可以访问它。

一个 Claude Enterprise 租户拥有一个父组织（集中管理身份的顶层容器），以及两类关联组织：claude.ai 组织，用户在其中聊天和存储内容；以及 Claude Console 组织，用户在其中管理 Claude API 工作负载。对于覆盖父组织的密钥，目录端点（组织、用户、角色和群组）会返回来自任一类型的所有关联组织的数据。内容端点（聊天、文件、项目、项目附件和会话）仅提供 Claude Enterprise 数据：

| 内容端点 | 返回内容 |
| ----- | ----- |
| 聊天、文件和项目端点 | claude.ai 的聊天、文件和项目。 |
| 本地会话端点 | 用户在其计算机上运行的会话（本地会话）的记录，这些记录是在用户使用其 Claude Enterprise 账户登录期间捕获的，涵盖 Cowork、Claude Code、Claude Science、Claude for Microsoft 365、适用于 Google Docs、Google Sheets 和 Google Slides 的 Claude 加载项以及 Claude in Chrome 中的会话。 |
| 远程会话端点 | 远程会话的记录：在 claude.ai 网页版或移动版上启动的 Cowork 会话，以及在 Slack 中启动的 Claude Tag 会话。远程会话在云端的 Anthropic 托管环境中运行。Claude Tag 会话也可以在自托管的运行器池上运行。[新版项目体验](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data#the-new-projects-experience)中的会话也属于远程会话，无论其在何处运行。 |

独立的 Claude Console 组织（没有父组织的组织）不属于 Claude Enterprise 租户；它使用 Admin API 密钥。

所有 `/v1/compliance/*` 端点共享每个父组织每分钟 600 个请求的 “rate limit”（速率限制）（对于独立的 Claude Console 组织，则按每个组织计算）。本地会话端点仅计入该共享限制，而远程会话端点在此之上还有第二个请求配额。有关响应标头和重试约定，请参阅 [429 Too Many Requests](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#429-too-many-requests)。

***

## 版本控制

您必须在每个请求中发送 `anthropic-version` 标头。请将其设置为可用版本，例如 `2026-10-21`；有关版本列表，请参阅 [API 版本](https://platform.claude.com/docs/zh-CN/api/versioning)。

如果 `anthropic-version` 值为空或不是可用版本，则每个端点都会返回 [400 `invalid_request_error`](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#missing-or-invalid-version-header)。如果请求省略了该标头，某些端点会返回 400 `invalid_request_error`，而其余端点会按版本 `2023-06-01` 处理该请求。请始终发送该标头，以便同一代码可以在每个端点上正常运行。

***

## Compliance API 与相关功能的比较

有几个相邻功能与 Compliance API 存在重叠；以下是如何选择。

### 导出审计日志

审计日志导出是 claude.ai 中**组织设置**下的[数据与隐私](https://claude.ai/admin-settings/data-privacy-controls)页面上的一项独立功能。它允许所有者和主要所有者下载组织事件的 CSV 文件。它比 Compliance API 的范围窄得多：回溯窗口有上限、仅支持 CSV 下载，并且无法访问聊天、文件或项目内容。对于持续的编程使用，请统一采用 Compliance API。

### 分析 API

Anthropic 提供两个分析 API：Claude Enterprise Analytics API 和 [Claude Code 分析 API](https://platform.claude.com/docs/zh-CN/manage-claude/claude-code-analytics-api)。两者都为 IT、FinOps 和平台团队返回汇总的使用量和成本数据，而 Compliance API 则为安全、法务和合规团队返回逐事件记录。这两个 API 系列回答不同的问题，使用不同的密钥，并且分别配置。

### OpenTelemetry 日志记录

[Cowork 的 OpenTelemetry 日志记录](https://support.claude.com/en/articles/14477985-monitor-claude-cowork-activity-with-opentelemetry)和 [Claude Code 监控](https://code.claude.com/docs/zh-CN/monitoring-usage)会在活动发生时，将逐事件遥测数据（包括令牌、成本和主机元数据）流式传输到您运行的收集器，而 Compliance API 则按需从 Anthropic 返回已保留的逐会话记录，并且可与您现有的 Compliance Access Key 配合使用。OpenTelemetry 日志记录也可以捕获提示和响应，但 Anthropic 建议使用 Compliance API 来检索 Cowork 和 Claude Code 会话的内容。有关比较本地会话、远程会话和 OpenTelemetry 日志记录的表格，请参阅[检索会话记录](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions)的简介部分。

### 推理钩子

[推理钩子](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks)以内联方式运行：您组织的 AI 安全服务器会在推理之前接收每个受管控的提示，并可以实时拒绝它，而 Compliance API 则在事后检索记录并返回更丰富的数据，例如组织设置和完整的非文本文件。

***

## 本节内容

<CardGroup>
  <Card href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access" title="设置 Compliance API">
    为您的组织启用 Compliance API，然后创建 Compliance Access Key（具有限定范围的权限）或 Admin API 密钥，并了解应使用哪一种。
  </Card>

  <Card href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed" title="查询活动源">
    检索、筛选和分页共享的活动源。两种密钥类型均支持。
  </Card>

  <Card href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data" title="检索和删除聊天、文件和项目">
    读取聊天内容、文件和项目附件；按需删除聊天、文件和项目。需要 Compliance Access Key。
  </Card>

  <Card href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions" title="检索会话记录">
    列出您的用户在 Claude 应用和代理（例如 Cowork 和 Claude Code）中运行的会话，并检索其记录。需要 Compliance Access Key。
  </Card>

  <Card href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data" title="列出组织、用户、角色、群组和设置">
    枚举关联组织、成员、角色和目录群组，并读取每个组织的生效设置。
  </Card>

  <Card href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-integration-patterns" title="设计您的合规集成">
    选择源消费模式，规划 “security information and event management”（安全信息和事件管理），即 SIEM 关联，并确定您的保留策略。
  </Card>

  <Card href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/overview" title="Compliance API 中的 Security posture">
    将 Security posture 页面上的变更导入您的 SIEM 及其他安全工具。
  </Card>

  <Card href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors" title="处理 Compliance API 错误">
    Compliance API 常见的 400、401、403、404、409、429 和 5xx 响应，以及每种响应的原因和修复方法。
  </Card>

  <Card href="https://platform.claude.com/docs/zh-CN/api/compliance" title="API 参考">
    每个 Compliance API 调用的端点路径、参数和响应架构。
  </Card>

  <Card href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-faq" title="Compliance API 常见问题">
    关于密钥、范围、可用性和集成的常见问题解答。
  </Card>
</CardGroup>
