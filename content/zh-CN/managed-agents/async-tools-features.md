---
title: 异步工具与其他会话功能
url: https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features
description: 检查某项 Claude Managed Agents 功能是否适用于异步工具，以及适用时遵循哪些规则。
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

本页列出了其他 Claude Managed Agents 功能如何与[异步工具](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools)配合使用。有关"打开"、"停止"和"等待您处理"的含义，请参阅[异步工具术语](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools#terms)。

## 功能支持

下表显示了每项功能在使用异步工具的会话中如何运作：

| 功能 | 使用异步工具时 |
| ----- | ----- |
| [权限策略](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies) | 支持。请参阅[审批会暂缓什么](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-safety#approvals-hold-one-call)。 |
| [会话预算](https://platform.claude.com/docs/zh-CN/managed-agents/budgets) | 支持。请参阅[达到上限时的规则](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#session-budgets)。 |
| [子智能体和顾问](https://platform.claude.com/docs/zh-CN/managed-agents/multiagent-orchestration) | 支持。请参阅[其他线程的规则](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#subagents-workflow-runs-and-advisors)。 |
| [工作流运行](https://platform.claude.com/docs/zh-CN/managed-agents/workflow-runs) | 支持。请参阅[其他线程的规则](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#subagents-workflow-runs-and-advisors)。 |
| [定义结果](https://platform.claude.com/docs/zh-CN/managed-agents/define-outcomes) | 支持。请参阅[评估何时开始](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#outcomes)。 |
| [MCP 服务器](https://platform.claude.com/docs/zh-CN/managed-agents/mcp-connector) | 支持。请参阅[调用的时间限制](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#how-scripts-run)。 |
| [自托管沙箱](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes) | 支持。请先[更新您的 worker](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-run#update-an-existing-client)。 |
| [会话 webhook](https://platform.claude.com/docs/zh-CN/managed-agents/webhooks) | 支持，但[某个调用可能没有 webhook](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-run#answer-tool-calls-as-they-arrive)。 |
| [网页抓取](https://platform.claude.com/docs/zh-CN/managed-agents/secure-deployment#restrict-web-search-and-web-fetch) | 支持。请参阅[结果中 URL 的规则](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#web-fetch)。 |
| [计划部署](https://platform.claude.com/docs/zh-CN/managed-agents/scheduled-deployments) | 支持。请参阅[使用异步工具运行会话](https://platform.claude.com/docs/zh-CN/managed-agents/scheduled-deployments#run-sessions-with-async-tools)。 |
| [OpenTelemetry span](https://platform.claude.com/docs/zh-CN/api/opentelemetry/spans) | 支持。请参阅[会出现哪些 span](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#open-telemetry)。 |

## 会话预算

当会话达到其[会话预算](https://platform.claude.com/docs/zh-CN/managed-agents/budgets)的上限时，适用以下规则：

* 新调用不会运行。脚本发起的第一个此类调用会收到错误。
* 打开的脚本及其处于打开状态的调用可以继续，并在结束前持续增加标价成本。您在达到上限时允许的调用仍会运行。
* 如果脚本在收到该错误后又发起了另一个调用，服务器会在该脚本处于打开状态的调用都获得结果后结束该脚本。
* 如果服务器因智能体有大量未读输出而暂停了脚本，则一旦该线程没有任何调用在运行或等待您处理，服务器就会结束这些脚本。
* 要保留此类脚本，请在该线程任何处于打开状态的调用获得结果之前提高或移除预算。对于等待您处理的调用，这意味着要在您回答它之前进行。
* 如果线程上运行的调用只有 [MCP Tasks](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#mcp-tasks)，服务器会取消它们并结束它们的脚本。它会关闭这些脚本处于打开状态的调用，即使是等待您处理的调用也是如此。

## 子智能体、工作流运行和顾问

当会话有多个线程时，适用以下规则：

* 子智能体中等待您处理的调用会立即到达主线程的事件流。服务器为该调用写入的结果会出现在子智能体的事件流上。如果服务器关闭该调用或您拒绝该调用，错误结果的副本也会出现在主线程的事件流上。该副本可能先于调用事件到达，因此不要启动已有结果的调用。如果子智能体的线程已归档，其调用可能不会获得副本。
* 子智能体可能会读取脚本的输出，然后在不回复主线程的情况下等待。服务器可能会提醒它一次，让它回复，这会增加一次模型请求。
* 子智能体对主线程的最终回复会等到子智能体的轮次结束，但子智能体可以更早发送消息。
* 工作流[运行的线程](https://platform.claude.com/docs/zh-CN/managed-agents/workflow-runs#a-runs-threads)遵循子智能体线程的规则，另有两条自己的规则。[预算以外的停止](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-a-turn-stops-while-scripts-are-open)会使该线程失败、结束其脚本并关闭其处于打开状态的调用，即使是等待您处理的调用也是如此。当服务器接受该线程的结果时，也会结束该线程的脚本并关闭它们的调用。一旦服务器归档了该线程，您为此类调用发送的结果可能会返回 400。请参阅[运行处于打开状态时](https://platform.claude.com/docs/zh-CN/managed-agents/workflow-runs#while-a-run-is-open)。
* 线程在咨询[顾问模型](https://platform.claude.com/docs/zh-CN/managed-agents/multiagent-orchestration#give-the-session-an-advisor)期间保持 `running`，并且消息可能会一直等到顾问给出建议。
* 异步工具不适用于顾问的线程或结果评估的线程。

## 结果

“Outcome”（结果）评估会等到[轮次结束](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#when-the-session-goes-idle)，您在会话处于 `running` 时发送的 `user.define_outcome` 也是如此。在 `requires_action` 时，该事件会收到 400 错误。

## MCP Tasks

MCP 服务器可以将调用作为 **MCP Task** 运行，MCP Task 的持续时间可以超过 [MCP 工具的常规时间限制](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#how-scripts-run)。在此期间，智能体可以做其他工作，并且脚本会在 MCP Task 结束时获得结果。

会话必须启用异步工具，并且 MCP 服务器必须支持 [MCP Tasks 扩展](https://modelcontextprotocol.io/extensions/tasks/overview)和协议版本 `2026-07-28`。由 MCP 服务器决定哪些调用成为 MCP Task。要连接 MCP 服务器，请参阅 [MCP 连接器](https://platform.claude.com/docs/zh-CN/managed-agents/mcp-connector)和[使用 vault 进行身份验证](https://platform.claude.com/docs/zh-CN/managed-agents/vaults)。

* **事件：** MCP Task 的事件与任何其他 MCP 工具调用相同。其 `agent.mcp_tool_result` 事件在调用结束时到来。
* **状态：** MCP Task 运行期间线程保持 `running`，因此会累计运行时间。有关达到会话预算时会发生什么，请参阅[会话预算](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#session-budgets)。
* **进度：** 智能体无法看到正在运行的 MCP Task 的进度，即使 MCP 服务器报告了进度也是如此。
* **时间限制：** 成为 MCP Task 的调用最多可以保持打开状态 24 小时。
* **重新身份验证：** 如果会话在 MCP Task 结束之前需要重新身份验证，会话会报告错误并进入空闲状态，并且脚本不会获得结果。在 [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#claude-managed-agents) 上，这会在最后一个用户事件之后 6 小时发生，因此请在此之前发送一条 `user.message`。该消息不会为子智能体的线程重新进行身份验证，因此请在主线程上运行长时间的 MCP Task。在第一方 Claude Managed Agents 上，这可能在会话存在数天后发生，因此请在新会话中启动长时间的 MCP Task。

Anthropic 的服务器会检查 MCP Task 的状态，直到 MCP Task 结束。在诸如以下的情况下，Anthropic 的服务器会改为[以错误结果关闭该调用](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-the-server-closes-a-call)。该工作仍可能在 MCP 服务器上完成。

下表显示了 MCP 服务器是否会收到取消 MCP Task 的请求：

| 情况 | 取消请求 |
| ----- | ----- |
| Anthropic 的服务器结束脚本，例如在中断时 | 是 |
| MCP Task 请求输入，而会话无法提供 | 是 |
| 调用达到其时间限制 | 否 |
| MCP 服务器拒绝状态检查，或状态检查持续失败 | 否 |

## 网页抓取

自定义工具结果中的 URL 可能不会被视为[在会话中出现过的 URL](https://platform.claude.com/docs/zh-CN/managed-agents/secure-deployment#restrict-web-search-and-web-fetch)。如果智能体必须获取该 URL，请确认它是您预期的 URL，然后在 `user.message` 中发送它。

## OpenTelemetry

脚本没有 [OpenTelemetry span](https://platform.claude.com/docs/zh-CN/api/opentelemetry/spans)，没有事件的调用也没有。由 API 运行的调用，其 span 是该调用运行所在轮次 span 的子级，并且可能与模型请求重叠。一个轮次 span 覆盖一段 `running` 时期，因此在 `requires_action` 时进入空闲状态的轮次拥有多个轮次 span。
