---
title: 使用异步工具的会话中的错误
url: https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-errors
description: 查找在使用异步工具的会话中可能遇到的错误的修复方法和原因。
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

本页列出了 API 针对使用[异步工具](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools)的会话返回或报告的错误。有关"打开"、"停止"和"等待您处理"的含义，请参阅[异步工具术语](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools#terms)。

## 创建会话时

以下每个错误的状态均为 400。前两个错误的错误代码为 `async_tools_unsupported`，其标题引用了消息的一部分。

### `does not support async tools`

选择一个[支持异步工具](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools#availability-feature-support)的模型，或省略 `async_tools` (java, php: `asyncTools`; csharp, go: `AsyncTools`)。

**原因：** 消息中指明的模型不支持异步工具。API 会检查应用任何[配置覆盖](https://platform.claude.com/docs/zh-CN/managed-agents/sessions#override-agent-configuration-for-a-session)之后的智能体模型。它还会检查该智能体列出的每个[预定义智能体](https://platform.claude.com/docs/zh-CN/managed-agents/multiagent-orchestration#predefined-and-inline-agents)的模型，即使会话从未启动该预定义智能体也是如此。它不会检查顾问的模型。

### `is not available for this session`

省略 `async_tools` (java, php: `asyncTools`; csharp, go: `AsyncTools`)，或联系支持团队。

**原因：** Anthropic 未向调用方或未为该会话的配置提供异步工具，或者已停止提供异步工具。如果 Anthropic 停止为新会话提供异步工具，现有会话仍会保留它们。

### 请求将该字段设置为 `null`

要创建不使用异步工具的会话，请省略该字段或将其设置为 `{"type": "disabled"}`。此时响应中包含 `{"type": "disabled"}`。

**原因：** API 不接受 `"async_tools": null`。

## 发送消息时

API 可能会在诸如以下的情况下拒绝 `user.message` 事件：

| 原因 | 状态 | 修复方法 |
| ----- | ----- | ----- |
| 会话处于 `requires_action` 时，请求中还包含 `user.interrupt` 或 `user.define_outcome` 事件。 | 400 | 在单独的请求中发送中断。在定义结果之前先回答调用。 |
| 会话已达到预算。 | 400 | [提高或移除预算](https://platform.claude.com/docs/zh-CN/managed-agents/budgets#resume-a-session-at-its-budget)。 |
| 请求使用的是 Anthropic 颁发给智能体环境或限定于单个会话的凭据。 | 403 或 400 | 请改为从您的应用程序发送该消息。 |
| 工作区不允许会话的[推理地理位置](https://platform.claude.com/docs/zh-CN/manage-claude/data-residency)。对调用的回答也可能收到此错误。 | 400 | 重新允许该地理位置。您仍然可以中断智能体。 |

## 会话运行期间

这些错误以事件形式出现在会话的事件流上。

### 在 `session.error` 事件之后会话保持 `running`

在脚本处于打开状态时，这是预期行为。要结束它们，请[中断智能体](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-manage#interrupt-the-agent)。

**原因：** 许多错误会[使智能体停止，但让其脚本保持打开状态](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-a-turn-stops-while-scripts-are-open)。

### `model_request_failed_error`

其他失败的模型请求也具有此类型。使用异步工具时，还要检查以下原因：

* **Messages API 拒绝为线程的模型或您的组织提供异步工具：** 中断智能体以结束其打开的脚本。然后，创建一个不使用异步工具的新会话；如果原因在于模型，则使用受支持的模型创建新会话。
* **工作区不允许会话的推理地理位置：** 重新允许该地理位置，然后发送一条消息。该错误的消息不会指明地理位置。

有关这些错误对打开的脚本的影响，请参阅[如果错误导致脚本结束](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-an-error-ends-the-scripts)。

### 某个调用有一个并非由您发送的错误结果

如果该调用的工作不得继续，请在您自己的代码中停止它。

**原因：** 服务器[关闭了该调用](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-the-server-closes-a-call)，例如在中断时。被拒绝的调用也会获得错误结果，失败的内置调用或 MCP 调用也是如此。

## 后续步骤

<CardGroup cols={2}>
  <Card title="Claude API 错误" icon="info" href="https://platform.claude.com/docs/zh-CN/api/errors">
    查找并非异步工具特有的错误。
  </Card>
</CardGroup>
