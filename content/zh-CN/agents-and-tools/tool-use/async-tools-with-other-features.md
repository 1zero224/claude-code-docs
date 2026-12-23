---
title: 异步工具与其他功能
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features
description: 检查某个 Messages API 功能是否适用于异步工具，以及适用时需要遵循哪些规则。
---

本页列出其他 Messages API 功能如何与[异步工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools)一起使用。

## 功能支持

有关本页使用的术语，请参阅"异步工具"中的[术语](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools#terms)。

下表显示了哪些其他功能可以与异步工具一起使用以及如何使用：

| 功能 | 与异步工具一起使用 |
| ----- | ----- |
| [提示缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching) | 支持：请参阅[哪些因素会影响缓存](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#prompt-caching)。 |
| [保留的思考](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking) | 支持：请参阅[哪些编辑会导致前缀检查失败](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#preserved-thinking)。 |
| [强制工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/define-tools#forcing-tool-use) | 在模型和思考设置允许强制工具使用的情况下支持。强制选择[可以选中等待工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#declare-the-wait-tool)。 |
| [结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs) | 支持：请参阅[如何判断工作已完成](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#structured-outputs)。 |
| [令牌计数](https://platform.claude.com/docs/zh-CN/build-with-claude/token-counting) | 支持，规则与 Messages 请求相同。计数包括等待工具、API 添加到结果中的文本，以及 Claude 在压缩摘要之后仍会接收的任何调用。 |
| [上下文编辑](https://platform.claude.com/docs/zh-CN/build-with-claude/context-editing) | 支持。即使调用已结束，`clear_tool_uses_20250919` 也会保留每个异步调用及其所有结果。这会[影响缓存](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#prompt-caching)。 |
| [按需压缩](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-on-demand) | 不可用。如果 `messages` 中包含运行中结果或后续结果，设置了 `compaction` 的请求会返回 400 错误。即使所有调用都已结束，这一点依然适用。 |
| [在令牌阈值处进行压缩](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-threshold) | 支持。`compact_20260112` 编辑不是 `compaction` 参数。请参阅[要保留哪些消息](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#compaction-at-a-token-threshold)。 |
| [消息线程](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads) | 有限支持：请参阅[消息线程上的异步工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#async-tools-on-a-message-thread)。 |
| [对话中途的工具变更](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages#mid-conversation-tool-changes) | 支持：请参阅[对您添加或撤回的工具适用哪些规则](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#mid-conversation-tool-changes)。 |
| [服务器端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback) | 有限支持：请参阅[回退模型](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#fallback-models)。 |
| [服务器工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/server-tools)、[MCP 连接器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector)和[编程式工具调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/programmatic-tool-calling) | 有限支持。它们的调用[不能是异步的](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#which-calls-can-be-async)。关于在它们旁边发送什么，请参阅[请求中包含服务器工具时](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#with-server-tools-in-the-request)。 |
| [Advisor 工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/advisor-tool) | 支持。如果请求包含等待工具、运行中结果或后续结果，顾问的 `model` 必须[支持异步工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools#availability-feature-support)。否则，请求会返回 400 错误。 |
| [推理钩子](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks) | 仅适用于 Claude Enterprise 组织：请参阅[当前限制](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks#current-limitations)。关于 AI 安全服务器会接收什么，请参阅[记录包含的内容](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#what-the-transcript-contains)。 |
| [批处理](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing) | 不可用。在批处理中，包含等待工具或 `status` 的请求会以 `errored` 结果结束。 |
| [工具运行器（SDK）](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/tool-runner) | 不可用。请按照[构建异步工具循环](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-loop)中的方式直接调用 Messages API。 |

## 提示缓存

后续结果位于 `messages` 的末尾，因此通常不会改变已缓存的任何内容。以下因素会影响缓存：

* **空响应或缺失的响应。** 在空响应或[您省略的响应](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/manage-async-tool-calls#after-a-response-that-you-leave-out)之后，后续结果可能会使从上一个结果开始的缓存失效。
* **以 `compaction` 块结尾的响应。** 紧跟在此类响应之后的后续结果可能会使从该块之前该调用的最新结果开始的缓存失效。
* **添加等待工具。** 它会改变 `tools`，从而使缓存失效。请在第一个请求中声明它。
* **工具结果清除。** 异步调用的结果可能使提示保持在 `input_tokens` 触发阈值（默认值）之上。随后每个新的普通结果都可能导致 `clear_tool_uses_20250919` 清除一个较旧的结果，从而每次都使缓存失效。请设置 `clear_at_least` 以更大批量地进行清除。
* **长时间等待。** 超过缓存生命周期的等待会丢失缓存。

要在长时间等待期间保留缓存，请在缓存过期之前使用 `max_tokens: 0` 再次发送上一个请求。上一个请求是 Claude 以等待调用作为应答的那个请求。[预热缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching#pre-warming-the-cache)列出了无法使用 `max_tokens: 0` 的请求。

## 保留的思考

运行中结果和后续结果是位于对话末尾的新内容，因此它们能通过 [prefix check（前缀检查）](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks)。某些编辑可能导致检查失败，例如：

* 添加或编辑等待工具条目
* 编辑位于带有 thinking 块的响应之前的结果
* 在 [compaction summary（压缩摘要）](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-threshold)之后，删除或编辑在该时刻仍在运行的调用，或删除或编辑该调用在摘要之前的最新结果

[前缀检查失败的结果](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#outcomes)取决于模型。

## 结构化输出

使用[结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs)时，Claude 可以在调用运行期间结束其轮次，因此 JSON 响应并不总是最终答案。请在您的 schema 中添加一个说明工作是否已完成的字段，或者在将响应视为最终答案之前检查您自己运行中的调用。

## 在令牌阈值处压缩

通常，您可以删除位于 `compaction` 块之前的消息。使用异步工具时，如果某个调用在该块处仍在运行，请保留这些消息，以便该调用仍能接受结果。即使调用结束后也要保留它们。"在令牌阈值处压缩"中的[当异步工具调用仍在运行时](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-threshold#when-an-async-tool-call-is-still-running)列出了相关规则，包括何时可以再次删除这些消息。

## 消息线程上的异步工具

Message thread（消息线程）的生命周期很短（请参阅[线程的持续时间](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#lifetime)），因此运行数分钟的调用可能比线程存在得更久，此时发送该调用后续结果的请求会返回 404 错误。如果您的大多数后续结果都会遇到这种情况，请在不使用 `thread` 的情况下发送对话。

线程以创建请求开始，之后的每个请求都是继续请求。请遵循以下规则：

* **在创建请求中声明等待工具。** 继续请求不能发送 `tools`。如果您没有声明它，请在一个声明了它的新创建请求中重放对话。这会更改 `tools`，因此在某些模型上您需要[省略 `thinking` 块](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#what-to-send)。
* **将后续结果放在最前面。** 像发送其他新消息一样，在继续请求中发送运行中结果或后续结果。后续结果应放在请求的第一条消息中。在该消息中，它应位于任何文本之前。如果放在 `messages` 中的其他位置，可能会导致 404 错误或 [`unexpected tool_use_id` 错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-errors#unexpected-tool-use-id-found-in-tool-result-blocks)。
* **为 404 错误做好准备。** 发送结果的继续请求可能返回代码为 `thread_not_found` 的 404 错误。每次发送后续结果时都要为此做好准备。即使在您刚刚使用过的线程上也可能发生这种情况。有些线程根本不接受后续结果，而只有这个错误会告诉您这一点。
* **通过重放来恢复。** 从您自己的副本出发，在包含该结果的新创建请求中[重放对话](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#recover)。创建请求会接受不带 `thread` 的请求所接受的所有结果。新线程也可能过期，并且在某些线程上，每个带有更晚结果的请求都会再次返回该错误。

对于以下结果，预计会出现该错误：

* 针对由 `tool_addition` 块定义的工具的运行中结果或后续结果
* 在以 `compaction` 块开始的线程上的后续结果
* 在带有[未完成的服务器工具调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#with-server-tools-in-the-request)、MCP 连接器调用或 Claude 代码运行的响应之后的运行中结果或后续结果
* 在 `tools` 包含服务器工具的线程上，位于结束轮次的响应之后的后续结果

如果某个调用在 `compaction` 块处仍在运行，请在不使用 `thread` 的情况下发送对话：请参阅"在令牌阈值处压缩"中的[在消息线程上](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-threshold#on-a-message-thread)。

## 对话中途的工具变更

使用[对话中途的工具变更](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages#mid-conversation-tool-changes)时，由 `tool_addition` 块定义的自定义工具可以有异步调用。在 `tool_removal` 块撤回其工具之后，调用仍接受后续结果。

在包含运行中结果或后续结果的请求中，等待工具必须在最后一条消息之后可用。否则，请求会返回 [400 错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-errors#must-leave-the-wait-tool-available-after-its-last-message)。

要阻止 Claude 调用某个自定义工具，请保留其定义，并使用 `tool_removal` 块撤回该工具。[对话中途的工具变更](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages#mid-conversation-tool-changes)目前处于 beta 阶段。在不支持该功能的模型上，请用一个说明该工具已不再可用的 `failed` 结果来应答对该工具的后续调用。

## 回退模型

以下规则适用于带有等待工具、运行中结果或后续结果的请求：

* 您在 `fallbacks` 中列出的每个模型都必须[支持异步工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools#availability-feature-support)，否则请求将返回 400 错误。
* 使用 `fallbacks: "default"` 时，API 会跳过不支持异步工具的回退模型。如果这样一来该拒绝类别没有可用的回退模型，则拒绝保持不变。
* 您[在客户端回退到](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback)的模型也必须支持异步工具。

## 请求中包含服务器工具时

响应中可能有一个没有结果的 `server_tool_use` 或 `mcp_tool_use` 块：响应中后续没有任何块将其 `id` 作为 `tool_use_id`。API 会在您发送下一个请求时运行该调用。您发送的内容取决于响应的 `stop_reason`：

* **`pause_turn`：** 将响应发回，且其后不附带 `user` 消息（请参阅"停止原因和回退"中的 [`pause_turn`](https://platform.claude.com/docs/zh-CN/build-with-claude/handling-stop-reasons#pause-turn)）。在下一个未暂停的响应之后发送后续结果。API 会接受随暂停响应一起发送的后续结果，但 Claude 可能会将其视为另一个工具输出中的文本，告知用户并等待。
* **`tool_use`：** 照常在一条 `user` 消息中应答响应的 `tool_use` 块。首个结果可以是运行中结果，之前调用的后续结果也可以放在同一条消息中。不要[挂起等待调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#answer-a-wait-call)。
* **其他值，例如 `max_tokens`：** 将该响应从 `messages` 中省略。请参阅[在您省略某个响应之后](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/manage-async-tool-calls#after-a-response-that-you-leave-out)。

使用编程式工具调用时，如果 `tool_use` 块的 [`caller` 字段](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/programmatic-tool-calling#the-caller-field-in-responses)指明代码执行，则该调用是由 Claude 的代码发起的。它不能是异步的，因此请用最终结果应答它。另一个调用的后续结果可以放在同一条消息中。

当服务器工具调用、MCP 连接器调用或 Claude 代码运行尚未完成时，`user` 消息只能包含 `tool_result` 块。请保留用户的文本，直到某个响应中不再有未完成的此类调用。请参阅"停止原因和回退"中的[当服务器工具仍在等待时](https://platform.claude.com/docs/zh-CN/build-with-claude/handling-stop-reasons#when-a-server-tool-is-still-waiting)。
