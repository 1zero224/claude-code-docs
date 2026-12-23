---
title: Claude Tag 只读模式规则
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode-rules
description: 只读模式开启时，claude.ai 和 Slack 会拒绝的手动更改，以及允许的手动更改。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

这些规则适用于在 [Claude Tag 只读模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode)开启时，用户在 claude.ai 和 Slack 中所做的更改。被拒绝的更改即使由组织所有者发起也会被拒绝。

被允许的更改可以替换您通过 API 设置的内容，因为以较晚的更改为准。当该模式关闭时，用户可以替换任何设置或 Bundle 附加。

## 设置更改

[Claude Tag 设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#settings)的规则涵盖频道、群组私信、工作区以及 Slack 默认值（claude.ai 中 Claude Tag 的 **Slack** 页面）。

| 设置 | 更改结果 |
| ----- | ----- |
| Claude 是否开启（`enabled`） | 拒绝 |
| [访客策略](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#guest-policy)（`guest_policy`） | 拒绝 |
| `instructions` 或 `model` | 拒绝，除非是在 Slack 中针对[群组私信](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#group-direct-messages)进行的更改 |
| 环境（`environment_id`） | 拒绝，但开始或停止使用[自托管运行器池](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#accepted-values)除外 |
| [回复模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#reply-mode)（`reply_mode`） | 允许 |
| API 不管理的 Claude Tag 设置 | 允许组织所有者以及可以在频道上保存该设置的其他用户更改 |

## 频道更改

| 更改 | 结果 |
| ----- | ----- |
| 在 claude.ai 的管理设置中对频道进行初始设置 | 拒绝 |
| 从 Claude Tag 中移除频道 | 拒绝，除非该频道有[阻止 API 将其移除的设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#cannot-remove) |
| 在 Slack 中删除频道（这也会将其从 Claude Tag 中移除） | 允许 |

### 仍会对频道进行初始设置的操作

以下被允许的操作可能会附带[对频道进行初始设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#set-up-and-ownership)，使其出现在 API 的频道列表中：

* 首次在频道中使用 Claude
* 在频道上保存被允许的设置
* 在 Slack 中将 Claude 添加到频道，除非 Claude 在该频道中处于关闭状态

即使 Claude 处于关闭状态，添加 Claude 也可能对一个 Slack Connect 频道（与另一个组织共享的频道）进行初始设置。如果 Claude 无法确认是您组织的正式成员添加了它，就会发生这种情况。随后该频道会存储访客策略 `restrict`。

## 工作区更改

这些规则涵盖 Slack 工作区和 [Enterprise Grid](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#enterprise-grid)。

| 更改 | 结果 |
| ----- | ----- |
| 与工作区或 Grid 建立新连接 | 允许组织所有者执行 |
| 手动添加已连接 Grid 中的工作区 | 拒绝 |
| 首次在 Grid 工作区中使用 Claude（这会自动对该工作区进行初始设置） | 允许 |
| 在 claude.ai 中断开工作区或 Grid 的连接 | 拒绝 |
| 卸载 Claude 的 Slack 应用（这可能会断开工作区连接并[删除工作区的数据](https://claude.com/docs/claude-tag/concepts/data-lifecycle#actions-in-slack)） | 允许 |

## Bundle 更改

只读模式不会完全锁定 [Claude Tag Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles) 所提供的访问权限。本节中每项被允许的更改都可能影响 Claude 在频道中可以使用的内容。

### Bundle 包含的内容

在 claude.ai 中，用户可以更改 Bundle 包含的内容，包括其指令、仓库、插件、凭据和域名。

| 更改 | 结果 |
| ----- | ----- |
| 创建 Bundle 或更改其包含的内容 | 允许组织所有者或 [Claude Tag 管理员](https://claude.com/docs/claude-tag/concepts/glossary#claude-tag-admin)执行。[其他一些用户可以进行有限的更改](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#who-can-change)。 |
| 更改[频道自有 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-tag-managed) 包含的内容 | 也允许可以编辑该频道的用户执行 |
| 将 Bundle 转换为[值班 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#on-call-bundle)或将其转回普通 Bundle | 拒绝 |

### Bundle 的附加位置

用户可以附加、分离和删除值班 Bundle 以及频道自有 Bundle，无论它们附加在何处。以下规则适用于所有其他 Bundle：

| 更改 | 结果 |
| ----- | ----- |
| 在频道、群组私信或工作区上附加或分离 Bundle | 拒绝 |
| 在 Bundle 附加到频道、群组私信或工作区时将其删除 | 拒绝 |
| 在其他任何位置（例如 Slack 默认值）附加或分离 Bundle | 允许 |

只读模式不涵盖[频道规则](https://claude.com/docs/claude-tag/admins/attach-to-scope#attach-a-bundle-to-channels-by-name)，频道规则会一次性在多个频道中应用一个 Bundle。通过设置频道规则，用户仍然可以在某个频道中授予 Claude 某个 Bundle 的访问权限。

## API 也无法进行的更改

一些被拒绝的更改无论该模式开启还是关闭，都无法通过 API 进行。要进行此类更改，组织所有者必须先[关闭只读模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode#turn-on)。示例包括：

* 对 Slack 默认值进行被拒绝的设置更改
* 断开工作区或 Grid 的连接
* 将 Bundle 附加到群组私信
