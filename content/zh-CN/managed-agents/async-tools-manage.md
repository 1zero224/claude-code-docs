---
title: 管理使用异步工具的会话
url: https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-manage
description: 在会话的工具调用运行期间发送消息、获取报告、提前结束工作或重新连接。
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

假设一次部署已经运行了 10 分钟，您的用户询问它进行到了哪一步，然后将其取消。

本页介绍在使用[异步工具](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools)的会话中，当智能体的[脚本和工具调用处于打开状态](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools#terms)时会遇到的任务。

## 开始之前

您需要一个会话，以及一个回答其工具调用的客户端，如[运行使用异步工具的会话](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-run)中所述。

## 在调用打开期间发送消息

发送 `user.message` 事件，无需等待会话进入空闲状态。智能体可能会在其脚本结束之前读取该消息并进行响应，也可能稍后再读取该消息。它的回复可能要等到某个脚本产生输出时才会到来。如果智能体在同一响应中启动了脚本或等待，您可能永远不会以 `agent.message` 事件的形式收到该回复。请参阅[从智能体获取报告](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-manage#get-a-report-from-the-agent)。

消息不会允许或拒绝调用。它不会关闭调用或结束脚本，某些停止之后的情况除外。请参阅[每种停止对脚本的作用](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-a-turn-stops-while-scripts-are-open)。

API 在 `requires_action` 时接受 `user.message`。但它仍会[在少数情况下拒绝消息](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-errors#while-you-send-a-message)。

您随调用结果一起发送的 [`system.message`](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#send-system-messages) 可能会在智能体读取脚本输出之前生效。

## 从智能体获取报告

智能体在包含脚本或等待的同一响应中编写的文本可能没有 `agent.message` 事件。为了让智能体在脚本打开期间更有可能给出报告，请发送一条请求报告的消息。

自定义工具在运行期间无法发送进度，因为一个调用只有一个结果。要向智能体提供更新，请发送一条消息。主线程会读取该消息，即使发起调用的是子智能体也是如此。

## 提前结束自定义工具调用

为您的代码所回答的每个调用设置您自己的[时间限制](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#how-scripts-run)。在您结束某个调用后，智能体可能会再次调用该工具，因此请确保重复调用是安全的。要在达到该限制时或应用户请求结束调用，请按照以下步骤操作：

1. 在您自己的代码中停止该工作。
2. 发送一个 `is_error` (java, php: `isError`; csharp, go: `IsError`) 设置为 `true` 的 [`user.custom_tool_result` 事件](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#return-a-custom-tool-result)。在其文本中，说明您已停止该调用，以及您是否知道其结果。

发起该调用的脚本会收到该错误，智能体的其他脚本则继续运行。如果该调用仍在等待您的确认，请拒绝它，而不是发送结果。

## 中断智能体

[`user.interrupt` 事件](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#interrupt-the-agent)会结束其所涉及线程的每个打开的脚本，并关闭它们处于打开状态的调用。要了解中断会涉及哪些线程，请参阅[中断会话线程](https://platform.claude.com/docs/zh-CN/managed-agents/session-threads#interrupt-a-session-thread)。

## 请求智能体结束一个脚本

若只想结束主线程的部分工作，请发送一条请求智能体结束该工作的 `user.message`。智能体可以列出线程中处于打开状态的脚本并结束其中之一。服务器随后会[关闭该脚本处于打开状态的调用](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-the-server-closes-a-call)。智能体可能不会这样做，因此如果脚本必须结束，请[中断智能体](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-manage#interrupt-the-agent)。

## 重新连接到会话

按照[重新连接而不遗漏事件](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#reconnect-without-missing-events)进行操作，但不要跳过历史记录中的调用。调用可能在线程处于 `running` 时等待您处理，因此最新的空闲事件可能不会列出它。

要找到并回答仍在等待您处理的调用，请按照以下步骤操作：

1. [列出线程](https://platform.claude.com/docs/zh-CN/managed-agents/session-threads#list-threads)，然后从头[列出每个线程的事件](https://platform.claude.com/docs/zh-CN/managed-agents/session-threads#session-thread-events)。某个事件可能晚于其后的事件才变得可读，因此不要从您读取的最后一个事件处继续。
2. 收集自定义工具调用以及 `evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`) 为 `ask` 的调用。每个调用只保留一个条目，因为主线程也会列出其子智能体的调用。
3. 丢弃在发起它的线程上已有结果的每个调用。同时丢弃在该线程上已有确认的每个内置或 MCP 调用。
4. 丢弃由 `terminated` 线程发起的每个调用，因为该线程不再接受任何输入。
5. 如果某个空闲线程最新的 `session.thread_status_idle` 事件带有 `retries_exhausted`，则丢弃该线程发起的每个调用。通过 `session_thread_id` (java: `sessionThreadId`; php: `sessionThreadID`; csharp, go: `SessionThreadID`) 将事件与线程进行匹配。服务器会[在该线程下次运行时关闭这些调用](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-an-error-comes-as-a-thread-starts-to-run-again)。
6. 将剩余的调用与您自己的[已启动调用的记录](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-run#handle-failures)进行核对，不要再次启动已记录的调用。获得结果后发送其结果。如果工作丢失，请发送一个说明结果未知的错误结果。
7. 回答剩下的调用。您已允许的自定义工具调用仍会显示 `ask`，因此请运行它并[返回自定义工具结果](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#return-a-custom-tool-result)，无需再次确认。
