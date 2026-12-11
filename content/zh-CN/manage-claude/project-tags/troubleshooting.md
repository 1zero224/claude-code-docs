---
title: 项目标签故障排除
url: https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/troubleshooting
description: 修复 Admin API 针对项目标签返回的错误，并了解报告为何在意外的值下显示用量。
featureMetadata:
  status: beta
  betaHeader: ce-project-tags-2026-10-09
---

本页列出了 Admin API 针对[项目标签](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags)返回的错误，以及您可能在报告中看到的意外结果。

## 每个请求都返回 `404` 错误

使用相同的 Admin API 密钥和标头[列出您的标签键](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags#list-your-tag-keys)。如果该请求返回 `404` 错误，则表示这些端点对该请求不可用。请检查以下原因：

* **缺少 beta 标头：** 每个请求都要发送它。请参阅[开始之前](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags#before-you-begin)。
* **Admin API 密钥属于父组织：** 请使用持有这些项目的组织的密钥。
* **您的组织没有访问权限：** 请参阅[项目标签可用性](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags#availability)。

## 针对单个项目或标签键的请求返回 `404` 错误

请检查 ID，因为 API 找不到该标签键或项目。请参阅[哪些项目可以添加标签](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags#which-projects-can-have-tags)。

对于刚刚创建的项目，请求可能会在短时间内返回 `404` 错误，因此请重新发送。SDK 不会重试该请求。对于项目的其他任何 `404` 错误，请勿重试。

## 请求返回带有错误代码的 `400` 或 `403` 错误

错误采用[标准错误结构](https://platform.claude.com/docs/zh-CN/api/errors#error-shapes)。许多 `400` 和 `403` 错误会在 `error.details.error_code` 中说明出错原因：

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "tags: every key must name a tag key defined in claude.ai's settings",
    "details": {
      "error_code": "unknown_tag_key"
    }
  },
  "request_id": "req_018EeWyXxfu5pfWkrYcMdjWG"
}
```

以下是您最可能遇到的 `error_code` 值：

| `error_code` | 状态 | 含义及处理方法 |
| ----- | ----- | ----- |
| `unknown_tag_key` | `400` | `tags` 中的某个名称不是您组织的标签键之一。请[列出您的标签键](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags#list-your-tag-keys)，并精确匹配 `key`。 |
| `invalid_tag_value` | `400` | 某个值违反了[值的规则](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/rules-and-limits#rules-for-tag-key-names-and-values)之一。请发送符合这些规则的值。 |
| `tag_value_not_on_list` | `400` | 该标签键只接受其列表中的值，而此值在列表中未处于活动状态。请添加该值；如果它已归档，请让所有者恢复它。 |
| `tag_value_archived` | `400` | 该标签键接受任意值，但此值在其保留的列表中已归档。请使用其他值。 |
| `tag_key_archived` | `400` | 该标签键已归档。请参阅[如果标签键或值已归档](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/rules-and-limits#if-a-tag-key-or-a-value-is-archived)。 |
| `tag_key_not_list` | `400` | 该标签键接受任意值，因此您无法列出其值或向其添加值。请直接在项目上设置该值，而无需添加它。 |
| `too_many_listed_tag_values` | `400` | 该列表已达到[活动值的限制](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/rules-and-limits#limits)。所有者可以在 claude.ai 中归档值。 |
| `ip_not_in_allowed_range` | `403` | 请求来自您组织的 [IP 允许列表](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist#claude-enterprise)之外。请从允许的地址发送请求。 |

这些错误不会说明是哪个标签导致的。要找出原因，请一次发送一个标签。API 接受的每个请求都会生效，因此项目最终可能只有部分标签。

## 请求返回不带错误代码的 `400` 或 `403` 错误

大多数其他错误（包括 `404` 错误）都没有 `details` 对象。对于 `400` 或 `403` 错误，请检查以下原因：

* **`400`：** 请求体或查询参数格式错误，或者请求超出了单个请求中的标签键或项目上标签的[数量限制](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/rules-and-limits#limits)。缺少端点所需前缀的 ID（例如经典项目 URL 中的 ID）也会返回 `400` 错误。
* **`403`：** Admin API 密钥缺少请求所需的作用域。

## 请求返回 `429` 或 `503` 错误

请按以下方式重试这些错误：

* **`429` 错误：** 等待 `retry-after` 标头中指定的秒数，然后重新发送请求。
* **`503` 错误：** 重新发送请求。`POST` 请求返回 `503` 错误后，更改可能已经生效，重复发送会得到相同的结果。

## 报告显示之前的值或没有值

如果您最近更改了项目标签，请稍后再查看报告。请参阅[报告何时显示项目标签](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/rules-and-limits#when-reports-show-a-tag)。否则，请检查以下原因：

* **用量产生于设置标签之前：** 请参阅[设置项目的标签](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags#set-a-projects-tags)。
* **用量不属于任何项目：** 请参阅[项目标签注意事项](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags#considerations)。
* **项目已升级：** 请参阅[升级后的项目](https://platform.claude.com/docs/zh-CN/manage-claude/project-tags/project-ids#upgraded-projects)。
