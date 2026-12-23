---
title: Claude Academy 注册记录字段和规则
url: https://platform.claude.com/docs/zh-CN/manage-claude/academy-enrollments/fields-and-rules
description: 注册记录的每个字段包含什么内容、Admin API 列出哪些注册记录、请求可以设置什么，以及如何修复错误。
---

本页列出了当您[使用 Admin API 读取 Claude Academy 注册记录](https://platform.claude.com/docs/zh-CN/manage-claude/academy-enrollments)时适用的字段、规则和错误。

## 注册记录字段

以下是成员尚未完成的课程中的一条注册记录：

```json Enrollment
{
  "type": "academy_enrollment",
  "id": "acen_01JABCDEFGHXYZ",
  "actor": {
    "type": "user_actor",
    "user_id": "user_01J3K4L5M6N7P8",
    "email_address": "sam@example.com"
  },
  "course_id": "acco_tk9do23ky8ac",
  "course_title": "Claude Code 101",
  "status": {
    "type": "in_progress"
  },
  "created_at": "2026-10-03T16:20:00Z",
  "updated_at": "2026-10-04T09:12:30.500000Z",
  "badge_issued_at": null
}
```

注册记录包含以下字段。时间均为 UTC 时间。

| 字段 | 描述 |
| ----- | ----- |
| `type` | `academy_enrollment` |
| `id` | 注册记录的 ID。每位成员在每门课程中最多有一条注册记录。 |
| `actor.type` | 对于成员，为 `user_actor`。Anthropic 可能会添加其他类型。 |
| `actor.user_id` | 仅适用于 `user_actor`：成员的用户 ID，[列出成员](https://platform.claude.com/docs/zh-CN/manage-claude/user-management#list-members)也会返回该 ID |
| `actor.email_address` | 仅适用于 `user_actor`：成员经过验证的电子邮件地址，如果没有则为 `null` |
| `course_id` | 课程的 ID |
| `course_title` | 课程的英文标题，如果该课程未向您的组织提供则为 `null` |
| `status.type` | 成员的进度。请参阅[注册记录状态](https://platform.claude.com/docs/zh-CN/manage-claude/academy-enrollments/fields-and-rules#statuses)。 |
| `status.completed_at` | 成员完成课程的时间，如果日期未知则为 `null`。只有 `completed` 状态才有此字段。 |
| `created_at` | 成员首次注册的时间。来自 Skilljar（以前的课程网站）的注册记录使用该网站上的日期。 |
| `updated_at` | Claude Academy 记录该注册记录的时间、其状态或徽章最后一次更改的时间，或成员[将其移至您的组织](https://platform.claude.com/docs/zh-CN/manage-claude/academy-enrollments/fields-and-rules#listed-enrollments)的时间，以最晚者为准 |
| `badge_issued_at` | 成员获得课程徽章的时间，如果成员没有该徽章则为 `null` |

注册记录不包含分数、测验尝试、花费的时间或课程各节课的学习进度。请勿使用 `updated_at` (csharp, go: `UpdatedAt`; java: `updatedAt()`; php: `updatedAt`) 来衡量活跃度，因为除非状态发生变化，否则它不会随着成员学习课程内容而改变。

## 注册记录状态

以下是各种状态。Anthropic 可能会添加其他状态，因此请将代码无法识别的状态视为未完成：

| `status.type` | 成员 |
| ----- | ----- |
| `enrolled` | 已注册，尚未在 Claude Academy 上开始任何一节课或参加任何测验 |
| `in_progress` | 已开始一节课或参加了测验 |
| `completed` | 已完成课程。此状态为最终状态。 |
| `withdrawn` | 已退出课程 |

## 请求参数

`GET /v1/organizations/academy/enrollments` 接受以下参数。所有参数均为可选。

| 参数 | 描述 |
| ----- | ----- |
| `order_by` | `created_at`（默认值）或 `updated_at` |
| `order` | `desc`（默认值）或 `asc` |
| `limit` | 每页包含的注册记录数量，范围为 1 到 1,000。默认值为 20。 |
| `page` | 上一个响应的 `next_page`。发送时请使用相同的过滤器和排序。在最后一页，`next_page` 为 `null`。 |
| `updated_at[gte]`、`updated_at[gt]` | 读取的起始时间。这些参数也可能返回最后更改时间略早于该时间的注册记录。 |
| `updated_at[lte]`、`updated_at[lt]` | 读取的截止时间 |

`updated_at` 过滤器需要 `order_by=updated_at` 以及带时区的时间，例如 `2026-10-08T18:04:10Z`。

## 列出的注册记录

Admin API 会列出当前成员计入您组织的注册记录。以下情况中最先发生的一项决定注册记录计入何处：

* **成员在 Claude Academy 上注册了课程：** 注册记录计入成员当时登录的组织或个人账户。
* **成员[从 Skilljar 迁移了课程](https://academy.claude.com/help/faq#skilljar-progress)：** 注册记录计入成员首次迁移课程时登录的组织或个人账户。如果其中任何课程计入您的组织，之后从 Skilljar 迁移过来的课程也可能计入您的组织。

成员[从个人账户移至您组织](https://academy.claude.com/help/faq#move-course-to-organization)的注册记录会计入您的组织。当成员删除其 Claude Academy 数据或其 Claude 账户时，注册记录将被删除。

## 错误

错误遵循 [Claude API 错误](https://platform.claude.com/docs/zh-CN/api/errors)中的格式。以下错误需要针对注册记录的特定解决方案：

| 错误 | 原因 | 解决方案 |
| ----- | ----- | ----- |
| 400 `this endpoint is not supported for this organization type` | 密钥所属的组织不是 Claude Enterprise 组织。 | 使用来自 Claude Enterprise 组织的密钥。 |
| 401 | 密钥不是 Enterprise Admin API 密钥，或已被停用或删除，或仅发送了密钥的一部分。 | 发送完整的有效 Enterprise Admin API 密钥。Console Admin API 密钥或开发者 API 密钥无效。 |
| 403 `Missing required scopes. Got: {scopes} Needed: {scopes}` | 密钥缺少 `read:academy` 作用域。 | [创建具有该作用域的密钥](https://platform.claude.com/docs/zh-CN/manage-claude/academy-enrollments#before-you-begin)。 |
| 404 | 密钥属于[父组织](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-admin-api-key-scopes#which-organizations-a-key-reaches)。 | 使用在 claude.ai 中、在您要获取其注册记录的组织内创建的密钥。 |
| 404 | 您的组织已启用 HIPAA 就绪。 | 无。该端点对您的组织不可用。 |
| 429 | 您的组织发送的请求过多。除了 [Admin API 的速率限制](https://platform.claude.com/docs/zh-CN/manage-claude/user-management#rate-limits)之外，此端点还有其自身的限制。 | 等待 `retry-after` 标头中指定的秒数后重试。一次只发送一个请求。 |

这两个 404 错误相同，因此请检查两种原因。
