---
title: Claude Tag 设置值与继承
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values
description: 每个 Claude Tag 设置的取值、在 claude.ai 中的名称、更改规则、继承方式以及来源。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

## 设置

[Claude Tag API](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api) 有六项设置。每项设置在请求中都是可选的，而响应中始终包含全部六项。

(See `update.settings` on `beta/organization/claude_tag/slack_channels/update` in [the API reference](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_channels/update#update.settings).)

组织所有者可以在 claude.ai 的 **组织设置 > Claude Tag** 中，即 [Claude Tag 设置](https://claude.ai/admin-settings/claude-tag)，更改相同的设置。其中频道页面使用以下名称：

| 设置 | 在 claude.ai 中的名称 | 控制内容 |
| ----- | ----- | ----- |
| `enabled` (csharp, go: `Enabled`) | **Enable Claude Tag in this channel** | Claude 是否开启 |
| `instructions` (csharp, go: `Instructions`) | **Channel instructions** | Claude 在每个会话中都会读取的常设指导 |
| `model` (csharp, go: `Model`) | **Model** | 新会话和运行中会话的默认模型 |
| `environment_id` (java: `environmentId`; php: `environmentID`; csharp, go: `EnvironmentID`) | **Environment** | 会话运行的位置 |
| `guest_policy` (java, php: `guestPolicy`; csharp, go: `GuestPolicy`) | **How should Claude work in channels with guests** | 当频道中有 Slack 访客时 Claude 的行为 |
| `reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`) | **How Claude participates** | Claude 参与频道的方式 |

[Bundle 的指令](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#instructions)（claude.ai 中的 **Instructions**）独立于这些设置。

### 可接受的值

| 设置 | 接受的值 |
| ----- | ----- |
| `enabled` (csharp, go: `Enabled`) | 布尔值 |
| `instructions` (csharp, go: `Instructions`) | 去除首尾空白后最多 8,192 个字符的文本 |
| `model` (csharp, go: `Model`) | 您的组织可与 Claude Tag 一起使用的[模型 ID](https://platform.claude.com/docs/zh-CN/models/overview) 或模型系列（例如 `opus`），最多 128 个字符 |
| `environment_id` (java: `environmentId`; php: `environmentID`; csharp, go: `EnvironmentID`) | 活动环境（`env_`）或自托管 “runner pool”（运行器池）（`ccpool_`）的 ID |
| `guest_policy` (java, php: `guestPolicy`; csharp, go: `GuestPolicy`) | 一个[访客策略](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#guest-policy)对象 |
| `reply_mode` (java, php: `replyMode`; csharp, go: `ReplyMode`) | 一个[回复模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#reply-mode)对象 |

您的组织不拥有的环境或池会返回 `404`，已归档的环境会返回 `400`。[受限池](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#restricted-pools)适用单独的规则。

API 仅在您写入模型和环境时对其进行检查。如果其中任何一项之后发生变化，响应仍会继续返回已存储的值。

### 更改规则

[更新 Slack 频道](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_channels/update) 和 [更新 Slack 工作区](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_workspaces/update) 需要一个 `settings` (csharp, go: `Settings`) 对象，[设置 Slack 频道](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_channels/create) 也接受该对象。以下规则适用于它：

* **省略：** 该设置保持不变。
* **以 `null` 发送：** API 会清除该设置，因此频道或工作区会重新继承它。[回复模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#reply-mode)和[受限池](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#restricted-pools)有各自的规则。
* **空白指令：** API 会清除它们。
* **任何值被拒绝：** API 不会存储该请求中的任何设置。由该请求进行初始设置的频道仍保持已完成初始设置的状态。
* **请求运行期间发生了其他更改：** API 可能返回 [`409` 冲突错误](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#409)，这通常意味着它未存储任何设置。

有关修复方法，请参阅 Claude Tag API 故障排除中的[设置和频道错误](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#settings-errors)。

## 每项设置如何继承

设置存在于以下三个层级，从最近到最广：

* 频道
* 其所属工作区
* 您组织的 Slack 默认值，由组织所有者在 claude.ai 中更改（主要在 [**Slack** 页面](https://claude.ai/admin-settings/claude-tag/channels/slack)），而非通过 API

[代码频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#code-channels)或[跨 Enterprise Grid 共享的频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#grid-inheritance)可以多出一个层级。Claude Tag 文档将层级称为 [Claude Tag scope](https://claude.com/docs/claude-tag/admins/customize)。

每项设置独立继承。例如，在一个关闭了 Claude 的工作区中，某个频道可以开启 Claude，同时仍继承该工作区的模型。

| 设置 | 生效的值 | 如果没有层级设置它 |
| ----- | ----- | ----- |
| `enabled` | 最近层级的值 | `true` |
| `instructions` | 所有层级的文本，从最广的开始拼接，中间以空行分隔 | `null` |
| `model` | 最近层级的值 | `null`（产品的默认模型） |
| `environment_id` | 最近层级的值 | `null` |
| `guest_policy` | 最近层级的值 | `{"type": "restrict"}` |
| `reply_mode` | 仅频道自身的值 | `null`（参见[频道未存储回复模式时](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#no-reply-mode)） |

### 代码频道

代码频道是从另一个频道（即其父频道）启动的频道。当父频道是同一工作区中的公共频道时，它是代码频道和工作区之间的一个层级。它仅提供指令和环境。

### 跨 Enterprise Grid 共享的频道

同一个 Slack 频道可以在其 [Enterprise Grid](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#enterprise-grid) 的另一个工作区下进行初始设置。如果频道及其自身的工作区都未设置 `enabled` (csharp, go: `Enabled`)，则在该另一个工作区下为该频道存储的 `true` 会覆盖您的 Slack 默认值。其他设置都不会以这种方式继承。

包含继承值的读取会返回该 `true`。但在[跨工作区共享的频道](https://claude.com/docs/claude-tag/admins/restrict-access#channels-shared-across-workspaces-in-your-enterprise-grid)中，Claude 可能只遵循您的 Slack 默认值，而这一点在任何响应中都不会显示。

## 存储值与继承值

每个返回频道或工作区的 `GET` 请求都接受 `include_inherited` (java, php: `includeInherited`; csharp, go: `IncludeInherited`) 查询参数。其值决定 JSON 响应在 `settings` 中包含的内容：

| 值 | 响应包含 |
| ----- | ----- |
| `false`（默认） | 频道或工作区存储的内容，未存储的每项设置为 `null` |
| `true` | [继承后生效的值](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/audit#read-what-applies)，因此 `enabled` 和 `guest_policy` 永远不会是 `null` |

初始设置或更新的响应始终包含存储值。该参数可能导致以下错误：

* **`400`：** 其值不是布尔值，或者您在初始设置或更新请求中发送了它。
* **`503`：** 其值为 `true` 且 API 无法读取某个层级。请重新发送请求。

## 来源

频道或工作区对象始终包含 `sources` (csharp, go: `Sources`)，它指明每项设置的值来自哪个层级。[审计 Claude Tag 设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/audit#read-what-applies)展示了完整的响应。

对于除指令以外的每项设置，来源取决于读取方式：

| 读取 | 已设置的设置的来源 | 未设置的设置的来源 |
| ----- | ----- | ----- |
| 存储值 | 频道或工作区本身 | `null` |
| 生效值 | 设置它的层级 | `{"type": "default"}` |

### 来源类型

来源是一个对象，例如 `{"type": "slack_workspace", "slack_workspace_id": "slws_011CZkZnWa7xPc3uJfZe5LgT"}`。如果某个类型有 ID 字段，该字段永远不会是 `null`。

| `type` | 值来自 | ID 字段 |
| ----- | ----- | ----- |
| `slack_channel` | 频道 | `slack_channel_id` |
| `slack_workspace` | 工作区或[存储在其 Grid 上的设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#grid-settings) | `slack_workspace_id` |
| `slack_parent_channel` | [代码频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#code-channels)的父频道 | `slack_channel_id` |
| `slack_grid_channel` | [另一个 Grid 工作区下](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#grid-inheritance)的同一频道 | `slack`，包含 Slack 自身的 `workspace_id` 和 `channel_id` |
| `slack_default` | 您的 Slack 默认值 | 无 |
| `default` | 内置默认值 | 无 |

### 指令来源

指令的来源是一个列表，列出每个提供文本的层级，从最广的开始。如果没有层级提供文本，则列表为空。在读取存储值时，它只能指明频道或工作区本身。

该列表显示的是谁的文本排在前面，而不是某个层级的文本在哪里结束。要获取某个层级自身的文本，请读取其存储值。对于 Slack 默认值，请在 claude.ai 中查看。

## 访客策略

当频道中有 Slack 访客时，访客策略适用于频道中的所有人。

| 值 | 在 claude.ai 中的名称 | Claude 的行为 |
| ----- | ----- | ----- |
| `{"type": "allow"}` | **Full access** | 回答 |
| `{"type": "restrict"}` | **Restrict** | 不回答 |
| `{"type": "channel_only"}` | **Channel only** | 仅使用附加到频道本身的 Bundle 进行回答 |

以下规则适用：

* **在频道上更改：** 它可能会结束频道中正在运行的会话，即使是由 Set Up Slack Channel 进行的更改也是如此。会话在后台结束，响应不会等待它们结束。
* **在工作区上更改：** 它不会立即结束任何会话。在继承该策略的频道中，会话可能会在下次收到消息时结束。
* **可用性：** 如果 `channel_only` 对您的组织不可用，设置它的请求将返回 `400`。
* **共享频道：** 在通过 Slack Connect 或跨 Enterprise Grid 共享的频道中，即使没有访客，该策略的[访客限制](https://claude.com/docs/claude-tag/admins/restrict-access#restrict-guest-channels)也可能适用。

## 回复模式

回复模式是一个对象，例如 `{"type": "mention_only"}`。[控制 Claude Tag 何时响应](https://claude.com/docs/claude-tag/users/when-claude-responds)提供了每种模式的详细信息。

| `type` | 在 claude.ai 中的名称 | Claude 的行为 |
| ----- | ----- | ----- |
| `automatic` | **Respond automatically** | 阅读频道并在能提供帮助时回复，但可能会自行停止阅读安静或繁忙的频道 |
| `mention_only` | **Only when @-mentioned** | 当有人 @ 提及它时回复 |
| `always_awake` | **Always awake** | 行为与 `automatic` 相同，但不会自行停止阅读频道 |
| `thread` | **Start a thread session for every top-level message** | 在工作区成员发布的每条新顶级消息下的线程中启动会话 |

有两种模式存在例外：

* **`mention_only`：** 在 Claude 已参与的线程中，无需提及它也可以回复。在[代码频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#code-channels)中，它也会回复某人的消息，而无需提及。
* **`thread`：** 某些消息不会启动会话。

### 回复模式可用性

`always_awake` 模式可能在某个频道中不可用。

`thread` 模式可能对您的组织不可用，并且在以下频道中始终不可用：

* 尚未使用过 Claude 的频道，即使是由您的请求进行初始设置的频道
* 代码频道
* 与其他组织共享或跨工作区共享的频道

某些频道无法存储任何回复模式，其中可能包括[以 Grid ID 存储的频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#grid-channels)。它们会保留用户在 Slack 中选择的模式。

### 回复模式与其他设置的区别

回复模式在三个方面有所不同：

* **只有频道会存储它：** 在工作区的 JSON 中，它始终为 `null`。
* **您无法清除它：** 要恢复 Claude 的默认行为，请存储 `automatic`。
* **用户也可以更改它：** 用户在 Slack 或 claude.ai 中选择的模式会替换已存储的模式，即使在 [Claude Tag 只读模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode)下也是如此。

### 频道未存储回复模式时

未存储回复模式的频道在其 JSON 中为 `null`，在读取生效值时来源为 `default`。此时 Claude 的行为取决于用户的操作：

* **某人在 Slack 中选择了一个未被存储的模式，例如在频道完成初始设置之前：** 该模式仍然适用，之后的读取可能会返回该模式而不是 `null`。
* **在频道中首次使用 Claude 之前，某人将该频道关联到了[值班设置](https://claude.com/docs/claude-tag/admins/setup-oncall)：** 它可能以 `always_awake` 开始，并且该用户可以选择其他模式。
* **以上都不是：** Claude 使用 `automatic`。

### 回复模式请求的返回结果

| 您发送 | 目标 | 结果 |
| ----- | ----- | ----- |
| `null` | 工作区或未存储回复模式的频道 | 无变化 |
| `null` | 已存储回复模式的频道 | `400` |
| 非 `null` 的值 | 工作区或无法存储回复模式的频道 | `400` |
| 字符串，或没有 `type` 或 `type` 未知的对象 | 频道或工作区 | `400` |
| `always_awake` 或 `thread` | 该模式不可用的频道 | `400`，除非该频道已存储该模式 |

如果被拒绝的请求同时也对频道进行了初始设置，其 `error_code` 为 [`slack_channel_set_up_settings_refused`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#slack-channel-set-up-settings-refused)。否则，`400` 响应不包含 `error_code`。

## 受限运行器池

受限池是仅部分成员可以使用的自托管运行器池。组织所有者在 claude.ai 中将频道或工作区移入或移出受限池。

| 请求 | 结果 |
| ----- | ----- |
| 读取位于受限池上的层级 | 该池的 `ccpool_` ID，与其他池相同 |
| 将该 ID 重新发送到存储它的层级 | 环境无变化 |
| 将层级放到所有成员都可以使用的池上 | 允许 |
| 将层级放到受限池上 | `400`，附带 `runner_pool_restricted` |
| 更改或清除位于受限池上的层级的环境 | `400`，附带 `runner_pool_restricted` |

如果被拒绝的请求同时也对频道进行了初始设置，其 `error_code` 则为 `slack_channel_set_up_settings_refused`。
