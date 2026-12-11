---
title: 异步工具的脚本和线程规则
url: https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules
description: 查阅在启用异步工具的会话中，脚本、shell 命令、线程状态、已关闭的调用和停止如何运作。
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

本页列出了在启用 “async tools”（[异步工具](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools)）的会话中，脚本、其调用以及线程的规则。有关"打开"、"停止"和"等待您处理"的含义，请参阅[异步工具术语](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools#terms)。

## 脚本如何运行

以下规则适用于脚本及其调用：

* 脚本只能通过调用访问文件、网络和凭据。
* 如果智能体在脚本之外调用其某个工具，该调用不会运行且没有事件，智能体会收到错误。当智能体或脚本调用会话中不存在的工具（例如您已移除的工具）时，情况也是如此。对 [API 无法使用的 MCP 服务器](https://platform.claude.com/docs/zh-CN/managed-agents/mcp-connector#handle-connection-and-authentication-failures)中工具的调用也会失败，但它可能有事件。
* 在每个仅启动脚本或不使用任何工具的响应之后，智能体都会等待。当某个脚本产生输出、某个脚本结束，或者有消息到达时，等待结束。当某个调用成为 [MCP Task](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#mcp-tasks) 时，等待也可能结束。
* 消息可能来自您，也可能来自会话内部。来自内部的消息是子智能体的回复、主线程的后续消息，或工作流运行结束的通知。
* 如果启动脚本的响应被截断或脚本启动失败，智能体会立即继续。
* 异步工具不会更改任何限制的值，但成为 [MCP Task](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#mcp-tasks) 的调用的时间限制除外。脚本输出及其调用结果的限制按脚本的整个生命周期计算。
* 调用保留其时间限制：`bash` 约为 5 分钟，MCP 工具约为 4 分钟（如果 MCP 服务器持续流式传输其响应，则约为 5 分钟）。在最新版本的 SDK 中，由 [`EnvironmentWorker`](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-reference#environment-worker) 或会话工具运行器运行的其他工具的限制为 325 秒。由您的代码在不借助这两种辅助工具的情况下回答的自定义工具调用没有自己的时间限制。
* 当其他调用正在运行或等待您处理时，服务器可能会延迟某个调用。在智能体响应、列出线程的脚本或结束其中某个脚本期间，服务器也可能延迟调用。
* 当智能体有大量未读输出时，服务器可能会暂停脚本。
* 服务器会限制线程中打开的脚本共同使用的内存。每个脚本、其数据及其处于打开状态的调用都计入该限制。当其他线程或会话使用大量内存时，该限制可能会更低。超出限制时，服务器会结束一个或多个脚本并[关闭它们处于打开状态的调用](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-the-server-closes-a-call)，智能体会收到错误。被结束的脚本可能并不是超出限制的那个脚本。
* 当您组织的会话达到速率限制时，服务器会稍后重试脚本的调用。在此之前，线程不会做任何其他事情。

## Shell 命令

调用可以同时运行，即使它们更改同一文件也是如此。API 不保证任意两个调用会重叠。

在[云环境](https://platform.claude.com/docs/zh-CN/managed-agents/cloud-sandboxes-reference)中，线程的所有脚本共享该线程的 shell：

* **顺序：** 服务器可能会延迟某个 `bash` 调用，直到线程中正在运行的 `bash` 调用结束，即使正在运行的那个调用是由另一个脚本发起的。等待您确认的调用不会占用 shell，因此后续调用可以先运行。
* **共享状态：** 工作目录和环境变量可能会从一个调用延续到下一个调用，甚至跨脚本延续。shell 随时可能重启，因此不要依赖它们。
* **后台进程：** 调用留在后台的进程不会使线程保持 `running`，并且它可能在调用超时或中断后仍继续存在。当沙箱数分钟没有收到调用时，该进程可能会停止，即使有脚本处于打开状态也是如此。
* **智能体结束的脚本：** 服务器还会结束该脚本正在运行的命令以及该命令启动的后台进程。该命令无法执行清理，因此可能会留下锁或部分写入的文件。当服务器在达到[内存限制](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#how-scripts-run)时结束脚本，也会发生同样的情况。

在[自托管沙箱](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes)中，多个 `bash` 调用可以同时处于打开状态，并且由 worker 决定哪个 shell 运行每个调用。

## 会话何时进入空闲状态

异步工具不会新增状态、停止原因或事件类型。它们改变的是线程状态发生变化的时机。只有当没有线程处于 `running` 时，会话才会进入空闲状态。

| 线程状态 | 何时 |
| ----- | ----- |
| 保持 `running` | 智能体正在响应、脚本正在计算，或服务器正在运行调用。即使另一个调用正在等待您处理，也是如此。 |
| 以 `requires_action` 进入空闲状态 | 某个调用正在等待您处理，并且没有回答的话其他任何内容都无法继续。`stop_reason.event_ids` 数组列出了此时正在等待您处理的每个调用。 |
| 从 `requires_action` 变为 `running` | 您回答了最后一个等待您处理的调用。其他输入可能会更早导致这种变化。 |
| 以 `end_turn` 进入空闲状态 | 智能体在没有打开的脚本且没有剩余可读内容的情况下等待，或者您中断了它。 |
| 在停止（例如预算）后进入空闲状态 | 请参阅[停止后线程如何进入空闲状态](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#how-a-thread-goes-idle-after-a-stop)。 |

即使其他调用仍在等待您处理，一个回答也可能使线程从 `requires_action` 变为 `running`。被接受的消息、来自会话内部的消息，或[移除等待中调用所对应工具](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-the-server-closes-a-call)的更新也可以导致这种变化。线程可能在智能体没有任何响应的情况下再次进入空闲状态。

一个轮次可以跨越多条消息。除非某次停止结束了轮次，否则轮次会持续到没有打开的脚本为止。在轮次结束之前，智能体读取的消息会延续该轮次，因此轮次的限制会跨消息持续计数。

## 如果服务器关闭调用

服务器通过写入一个 `is_error` (java, php: `isError`; csharp, go: `IsError`) 设置为 `true` 的结果来关闭调用。结果事件的类型取决于调用：

| 调用 | 结果事件 |
| ----- | ----- |
| 对智能体某个自定义工具的调用 | `user.custom_tool_result` |
| MCP 工具调用 | `agent.mcp_tool_result` |
| 内置工具调用 | `agent.tool_result` |

服务器在结束脚本时会关闭该脚本处于打开状态的调用，即使是等待您处理的调用也是如此。服务器会在诸如以下的情况下结束脚本：

* 您中断了智能体。
* 智能体结束了该脚本。
* 服务器无法恢复该脚本。
* 线程中打开的脚本超出了其[内存限制](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#how-scripts-run)。
* 会话已达到预算，并且某条[达到上限时的规则](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#session-budgets)结束了该脚本。
* [错误导致脚本结束](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-an-error-ends-the-scripts)，或预算以外的停止[导致工作流运行的线程失败](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#subagents-workflow-runs-and-advisors)。

在主线程上，您可以[更新智能体的工具](https://platform.claude.com/docs/zh-CN/managed-agents/session-operations#updating-the-agent-configuration)并移除等待您处理的调用所对应的工具。服务器随后会关闭该调用，其脚本会收到错误并继续运行，因此会话可能在您没有发送任何事件的情况下进入 `running`。关闭可能会等到线程下次运行时才发生，例如在您的下一条 `user.message` 之后。在此期间，确认不会允许该调用。

对已关闭调用的回答对该调用没有影响。线程仍可能进入 `running`，然后再次进入空闲状态。

在自托管沙箱中，worker 仍可能运行服务器已关闭的调用，例如在它下次认领该会话时。不要依赖已关闭的调用来阻止那里的操作。

## 如果轮次在脚本打开期间停止

在大多数停止之后，智能体的脚本会保持打开状态。这些脚本会继续运行且没有时间限制，并且在其工作期间线程保持 `running`，因此会累计运行时间。要结束它们，请[中断智能体](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-manage#interrupt-the-agent)。达到预算时，服务器会[自行结束某些脚本](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#session-budgets)。

下表显示了每种停止在主线程上的作用。`exhausted` 错误是指 `retry_status` (java, php: `retryStatus`; csharp, go: `RetryStatus`) 类型为 `exhausted` 的 `session.error` 事件。[其中一些错误会结束脚本](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-an-error-ends-the-scripts)，它们不属于停止。

| 停止 | 新调用 | 您的下一条消息 |
| ----- | ----- | ----- |
| 预算 | 失败 | 收到 400 错误 |
| 模型拒绝 | 失败 | 让脚本保持打开 |
| `billing_error` | 可以运行 | 让脚本保持打开 |
| 工具使用限制或压缩限制 | 可以运行 | 让脚本保持打开 |
| 来自模型请求的其他 `exhausted` 错误 | 可以运行 | 让脚本保持打开 |
| 来自模型请求之外的其他 `exhausted` 错误 | 可以运行 | 结束脚本 |

停止之后，还适用以下规则：

* **工具使用限制和压缩限制：** 它们的错误是 `tool_use_limit_reached_error` 和 `compaction_limit_reached_error`。
* **失败的新调用：** 它们没有事件。发生模型拒绝后，它们会一直失败，直到智能体给出非拒绝的响应。
* **`billing_error` 之后的新调用：** `auto` [权限策略](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies)可能会因该错误而拒绝调用。
* **让脚本保持打开的消息：** 智能体可以在脚本结束之前读取它。
* **达到预算时的消息：** 恰好在达到上限之前被 API 接受的消息，至少会等待到您提高或移除预算为止。
* **工作区不允许会话的 “inference geography”（推理地理位置）期间的消息：** API 会[拒绝该消息](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-errors#while-you-send-a-message)。
* **结束脚本的消息：** 只有在线程进入空闲状态之前到达时，它才会结束脚本。如果某个脚本只在等待您处理，它会保持打开状态。此规则不适用于[线程重新开始运行时](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-an-error-comes-as-a-thread-starts-to-run-again)出现的错误。
* **子智能体的线程：** 在除预算以外的任何停止之后，发送到该线程的下一条消息都会结束脚本。结束脚本的消息所适用的条件在这里同样适用。
* **工作流运行的线程：** 请参阅[工作流运行线程的规则](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#subagents-workflow-runs-and-advisors)。

### 停止后线程如何进入空闲状态

如果没有消息到来，一旦每个脚本都已结束或需要获得回答，线程就会进入空闲状态。一个例外是[线程重新开始运行时](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-an-error-comes-as-a-thread-starts-to-run-again)出现的错误。

如果没有打开的脚本，空闲事件会带有该停止自身的原因，例如 `budget_reached` 或 `retries_exhausted`。发生模型拒绝后，空闲事件可能带有 `end_turn`，此时只有当该拒绝给出了类别或解释时，`stop_details` (java, php: `stopDetails`; csharp, go: `StopDetails`) 才会报告该拒绝。如果有调用在等待您处理，则空闲事件会改为带有 `requires_action`：

* **达到预算时：** 您回答之后，脚本会继续，或者[服务器会结束它](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#session-budgets)。一旦没有打开的脚本，随后就会出现 `budget_reached`。
* **在任何其他停止时：** 之后的空闲事件都不会带有该停止自身的原因，并且子智能体的线程不会终止。智能体可以在您回答或发送消息后继续。

在预算以外的停止之后，服务器仍可能因为智能体有大量未读输出而暂停脚本。此时，除非有调用在等待您处理，否则主线程会保持 `running`，直到您发送消息或中断。如果您在几个小时内两者都没有发送，服务器会发送 `session.error` 事件，线程会以 `retries_exhausted` 进入空闲状态。在子智能体的线程上，服务器会改为结束被暂停的脚本。在[消息会结束脚本](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-a-turn-stops-while-scripts-are-open)的那种停止之后，服务器在主线程上也会这样做。有关达到预算时被暂停的脚本，请参阅[使用异步工具时的会话预算](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#session-budgets)。

只有空闲事件会报告模型拒绝，因此在脚本工作期间，没有任何内容会报告它。如果智能体先读取了一条消息，则不会有事件报告该拒绝。

发生模型拒绝后，`requires_action` 空闲事件会在 `stop_details` (java, php: `stopDetails`; csharp, go: `StopDetails`) 中报告该拒绝，即使该拒绝未给出类别或解释。之后的空闲事件可能会重复报告它，直到下一次模型请求为止，因此不要将每一次都计为新的拒绝。

### 如果在线程重新开始运行时出现错误

在主线程上，[消息会结束脚本](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-a-turn-stops-while-scripts-are-open)的情况只出现在一种停止中，即停止表中的最后一种。这种停止也可能在服务器重新开始运行任何线程时出现。这可能恰好发生在您回答或发送消息之后。此时线程会以以下方式之一进入空闲状态：

* **处于 `requires_action` 且仍有调用在等待您处理时：** 空闲事件再次带有 `requires_action`，并且脚本保持打开状态。您发送的消息或回答会保持未读状态，直到线程获得下一个输入。
* **在您回答了最后一个等待您处理的调用之后，或者在服务器恢复其在 `running` 线程上的工作之后：** 空闲事件带有 `retries_exhausted`，即使有脚本处于打开状态。服务器会在线程下次运行时结束所有这些脚本，包括等待您处理的脚本。

## 如果错误导致脚本结束

有些错误不属于停止。在诸如以下的错误中，服务器会结束线程的脚本并关闭它们的调用：

* 因 Anthropic 的安全检查而结束轮次的 `session.error` 事件
* 因线程不被允许运行或不被允许使用其模型而发生的 `exhausted` 错误
* 在子智能体的线程上，因 Messages API 无法接受图像、文档、URL 或文件而发生的 `exhausted` 错误

在主线程上，与图像、文档、URL 或文件相关的错误属于停止。错误页面列出的 [`model_request_failed_error` 的两种原因](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-errors#while-the-session-runs)也属于停止，因为每种都是来自模型请求的 `exhausted` 错误。
