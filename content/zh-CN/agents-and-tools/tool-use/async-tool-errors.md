---
title: 异步工具错误
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-errors
description: 查找使用异步工具的 Messages API 请求可能返回的 400 错误的修复方法和原因。
---

本页列出了 Messages API 针对使用[异步工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools)的请求所返回的错误。

有关 Claude Managed Agents 会话，请参阅[使用异步工具的会话中的错误](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-errors)。

## 这些错误的共同点

在查找错误时，请记住以下几点：

* 本页中每个有标题的错误都是 400 `invalid_request_error`。API 会在调用 Claude 之前返回该错误。
* 每个标题都引用了错误消息的一部分。
* 大多数消息以导致错误的块或字段的路径开头。在此示例中，它是第三条消息的第一个块：

```text wrap
messages.2.content.0: a `tool_result` can set `status: "running"`, or follow an earlier result of the same call, only when the call's tool is a custom tool that the request defines.
```

在 [消息线程](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads)上，发送结果的请求还可能收到 404 错误 `thread_not_found`。请参阅[消息线程上的异步工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#async-tools-on-a-message-thread)。

[批处理](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing)不支持异步工具。在批处理中，带有等待工具或 `tool_result` 块的 `status` 字段的请求会以 `errored` 结果结束，而不是返回 400 错误。请在批处理之外发送此类请求。

### 术语

有关本页使用的术语，请参阅异步工具中的[术语](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools#terms)。如果请求包含等待工具、运行中结果或后续结果，则该请求使用了异步工具。

### 将异步调用转换为普通调用

本页上的一些修复方法要求您将对话中的异步调用转换为普通调用，每个调用只有一个最终结果。如果某个修复方法指明了一个调用，则仅对该调用执行这些步骤。在 [消息线程](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads)上，请编辑您自己的副本，并在新的创建请求中[重放对话](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#recover)。

以下编辑会使从第一条被编辑的消息开始的提示缓存失效。如果您移除等待工具，它们会使从头开始的提示缓存失效。如果响应中包含 thinking 块，这些编辑还可能导致前缀检查失败：请参阅异步工具与其他功能中的[保留的思考](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#preserved-thinking)。

若要将这些调用转换为普通调用，请按以下步骤操作：

1. 结束每个运行中的调用。等待其最终结果，或[自行结束该调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/manage-async-tool-calls#end-a-call-early)。
2. 在 `messages` 中，将每个异步调用的首个结果替换为一个最终结果，其中包含 Claude 应保留的输出。省略表示调用正在运行的文本。
3. 从 `messages` 中移除该调用的后续结果，并删除因此变为空的任何 `user` 消息。如果此时 `messages` 以 Claude 的响应结尾，请在其后添加一条 `user` 消息。
4. 如果修复方法有此要求，请从 `tools` 中移除等待工具。在这种情况下，还要移除引用它的任何 `tool_addition` 或 `tool_removal` 块。之前的等待调用及其结果可以保留在 `messages` 中。

## 工具、模型和参数

### `a request with a running or late result needs an entry for the wait tool`

将等待工具添加到 `tools`：请参阅[声明等待工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#declare-the-wait-tool)。如果 `tools` 中有一个名为 `wait` 的自定义工具，请先重命名该工具及其在 `messages` 中的早期调用。它不算作等待工具。在消息线程上，继续请求无法发送 `tools`，因此请在声明了等待工具的新创建请求中[重放对话](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#recover)。

**原因：** `messages` 包含运行中结果或后续结果，而 `tools` 中没有等待工具的条目。

### `must leave the wait tool available after its last message`

修复方法取决于是哪种[对话中途的工具变更](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages#mid-conversation-tool-changes)移除了等待工具。

如果 `tool_removal` 块撤回了等待工具，请按照本节的示例，使用 `tool_addition` 块重新添加该工具。在消息线程上，请在发送结果的继续请求中发送该块。

如果 `tool_addition` 块定义了一个名为 `wait` 的自定义工具，替换了等待工具，则此修复方法会编辑一条 `system` 消息。如果您已经发送了该消息，该编辑会使从该点开始的[提示缓存失效](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages#combining-with-prompt-caching)。它还可能导致后续 thinking 块的[前缀检查](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks)失败。请按以下步骤操作：

1. 在定义该自定义工具的每个块中为其指定另一个名称，并重命名其在 `messages` 中的早期调用。如果 Claude 从未调用过该工具，您可以改为移除该块。错误消息会指明该修复方法。在您重命名该工具或移除该块之前，后续对 `wait` 的引用不会恢复等待工具。
2. 如果某个 `tool_removal` 块也撤回了等待工具，也请将其重新添加。
3. 在消息线程上，在新的创建请求中[重放对话](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#recover)。

要重新添加等待工具，请将该块放入 `messages` 末尾、最后一条 `user` 消息之后的一条 `system` 消息中：

```json
{
  "role": "system",
  "content": [
    {
      "type": "tool_addition",
      "tool": { "type": "tool_reference", "name": "wait" }
    }
  ]
}
```

该引用指向 `tools` 中等待工具的条目，因此请保留该条目：`tool_addition` 块无法定义等待工具。在没有线程的情况下，在后续请求中也要将此消息保留在 `messages` 中。[对话中途系统消息的限制](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages#limitations)列出了 `system` 消息可以放置的位置。

**原因：** 只要 `messages` 包含运行中结果或后续结果，等待工具就必须在最后一条消息之后保持可用。即使在每个调用都已结束之后，这一点也同样适用。

### `Tool names must be unique`

为每个自定义工具指定唯一的名称。等待工具的名称始终是 `wait`，因此请重命名具有该名称的自定义工具。如果您重命名了某个工具，也请重命名其在 `messages` 中的早期调用。

**原因：** `tools` 中有两个工具同名，例如等待工具和一个名为 `wait` 的自定义工具。

### `does not support async tools`

使用[支持异步工具的模型](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools#availability-feature-support)。

若要保留该模型，请[将异步调用转换为普通调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-errors#turn-async-calls-into-ordinary-calls)，并从 `tools` 中移除等待工具。

**原因：** 该请求使用了异步工具，而其模型不支持异步工具。

### `not available for HIPAA-configured organizations`

[将异步调用转换为普通调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-errors#turn-async-calls-into-ordinary-calls)，并从 `tools` 中移除等待工具。

**原因：** 该请求使用了异步工具，而其组织启用了 HIPAA 就绪功能。此类组织无法使用异步工具。

### `uses async tools, which that model does not support`

对于 [`fallbacks` 列表](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback#name-your-own-fallback-models)中每个不支持异步工具的模型，将其移除或替换为[支持异步工具的模型](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools#availability-feature-support)。如果没有剩余的模型，请省略 `fallbacks`。

**原因：** 该请求使用了异步工具，而其某个回退模型不支持异步工具。

### `cannot be used as an advisor in a request that uses async tools`

将 [advisor 工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/advisor-tool)的 `model` 设置为[支持异步工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools#availability-feature-support)的 advisor 模型，或从 `tools` 中移除 advisor 工具。如果 `messages` 中有 thinking 块，任一更改都可能导致[前缀检查](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks)失败。移除该工具还有其自身的条件。请先阅读 advisor 工具页面上的[多轮对话](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/advisor-tool#multi-turn-conversations)。

**原因：** 该请求使用了异步工具，而 advisor 工具的 `model` 不支持异步工具。

### `` `compaction` cannot be used with a running or late `tool_result` ``

省略 `compaction` 参数。您仍然可以如何缩短对话，取决于 `messages` 中是否包含由[按需压缩](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-on-demand)返回的 `compaction` 块：

* **`messages` 不包含此类块：** 使用[在令牌阈值处进行压缩](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-threshold)。它是一种 `context_management` 编辑，并且可与异步工具配合使用。
* **`messages` 包含此类块：** API 会拒绝此类请求中的按令牌阈值压缩。若要再次使用 `compaction` 参数，请[将异步调用转换为普通调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-errors#turn-async-calls-into-ordinary-calls)。

**原因：** 该请求设置了属于按需压缩的 `compaction` 参数，而 `messages` 包含运行中结果或后续结果。即使在每个调用都已结束之后，这一点也同样适用。

## 结果

### `only when the call's tool is a custom tool that the request defines`

修复方法取决于该调用的工具：

* **该工具不是自定义工具，例如等待工具或 bash 工具：** 在 `messages` 中，将该调用的结果替换为一个最终结果。与任何工具调用一样，请在工具完成后发送该结果。此类工具的调用[不能是异步的](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#which-calls-can-be-async)。
* **您从请求中移除了该自定义工具的定义：** 将定义放回去。即使在调用结束后，也请在之后的每个请求中保留它。运行中结果也需要该定义，因此仅删除后续结果没有帮助。

该路径指向该调用的运行中结果。即使在不发送新结果的请求中，它也可能是一个旧结果。

**原因：** 只要运行中结果仍在 `messages` 中，具有该结果的调用就需要其工具被定义为自定义工具。

若要阻止 Claude 调用某个自定义工具，请参阅异步工具与其他功能中的[如何撤回工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#mid-conversation-tool-changes)。

### ``a `tool_result` for a call made by a program``

发送最终结果来替代运行中结果。此调用是由 Claude 编写的代码发起的（[编程式工具调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/programmatic-tool-calling)）。该代码会等待结果约 4 分钟：请参阅该页面上的[工具调用期间的容器过期](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/programmatic-tool-calling#container-expiration-during-tool-call)。应发送什么取决于工作：

* **工作在该时间内结束：** 在工作完成时发送一个最终结果。
* **工作耗时更长：** 在该时间内发送一个最终结果，并在其中说明工作仍在继续。Claude 可以从后续的工具调用中获取输出，例如调用一个报告工作状态的工具。

**原因：** 该调用的结果带有 `status: "running"`。由代码发起的调用[不能是异步的](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#which-calls-can-be-async)。

若要在使用较慢的工具时避免此错误，请将该工具的 [`allowed_callers` 字段](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/programmatic-tool-calling#the-allowed-callers-field)设置为 `["direct"]`，或省略该字段。这样 Claude 会直接调用该工具，而直接调用可以是异步的。

### ``a `tool_result` that holds a `tool_reference` block``

修复方法取决于哪个结果包含 [`tool_reference` 块](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/tool-search-tool#custom-tool-search-implementation)：

* **调用的首个结果：** 在工具完成后，发送一个最终结果来替代它。其中只放入 `tool_reference` 块。如果旁边还有其他内容，请求会返回 [`cannot be mixed with other content`](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-errors#cannot-be-mixed-with-other-content) 错误。
* **进度更新：** 移除 `tool_reference` 块。如果该结果没有其他内容，也请移除该结果。如果这导致 `user` 消息变为空，请不要发送该请求。在调用的下一个结果准备就绪时再发送。
* **结束调用的后续结果：** 移除 `tool_reference` 块。如果这导致该结果没有 `content`，请在其 `content` 中添加简短文本，说明调用是如何结束的。

在后两种情况下，Claude 可能需要这些块。如果是这样，请改为[将该调用转换为普通调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-errors#turn-async-calls-into-ordinary-calls)，并在其唯一的最终结果中只放入这些块。其他调用可以保持异步，等待工具也保留在 `tools` 中。

Claude 不会收到您移除的内容。[`was sent after the call ended`](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-errors#was-sent-after-the-call-ended) 说明了 Claude 仍可如何获取该输出。

**原因：** 运行中结果或后续结果的 `content` 中包含 `tool_reference` 块。即使它是唯一的块，这一点也同样适用。返回 `tool_reference` 块的调用只接受一个结果。

### `cannot be mixed with other content`

从结果的 `content` 中移除其他块，使其只包含 [`tool_reference` 块](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/tool-search-tool#custom-tool-search-implementation)。

[`was sent after the call ended`](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-errors#was-sent-after-the-call-ended) 说明了 Claude 仍可如何获取您移除的输出。

**原因：** 工具结果不能在 `tool_reference` 块旁边包含文本、图像或文档。对于运行中结果或后续结果，请求会改为返回 [``a `tool_result` that holds a `tool_reference` block``](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-errors#a-tool-result-that-holds-a-tool-reference-block) 错误。

若要避免此错误，请在工具完成后，用一个最终结果回复对可能返回 `tool_reference` 块的工具的每次调用。不要在该结果中放入其他块。

### `` `status` and `is_error` cannot be sent together ``

保留 `status`，并从块中移除 `is_error`。对于失败的结果，请将 `status` 设置为 `"failed"`。[`status` 的取值](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#the-values-of-status)说明了每个值的含义。

如果某个 SDK 辅助函数会为您设置 `is_error`，请不使用该辅助函数，自行构建 `tool_result` 块。

**原因：** 一个块同时包含这两个字段。`is_error: false` 也算在内。

### ``content cannot be empty if `is_error` is true``

在 `content` 中说明失败的内容。

**原因：** 带有 `status: "failed"` 或 `is_error: true` 的结果没有 `content`，或其 `content` 为空。

### ``all content must be type `text` if `is_error` is true``

在结果的 `content` 中只发送文本。

**原因：** 带有 `status: "failed"` 或 `is_error: true` 的结果在 `content` 中包含其他类型的块，例如图像。

### `Input should be 'running', 'completed' or 'failed'`

将 `status` 设置为这三个值之一。[`status` 的取值](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#the-values-of-status)说明了每个值的含义。

**原因：** 该块的 `status` 为其他值。

### `` `tool_use` ids were found without `tool_result` blocks immediately after ``

在紧跟 Claude 响应的消息中，先回复该响应的每个调用，再放入任何其他内容。等待调用也需要回复。请参阅[应答等待调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#answer-a-wait-call)。

**原因：** Claude 某个响应中的调用在紧随其后的消息中没有结果，或其结果之前有其他内容。它可能是最后一个响应中的等待调用。

## 后续结果

[结果下的错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-errors#results)大多也适用于后续结果。

### `each tool_use must have a single result`

在 `messages` 中找到同一调用的两个结果，它们之间没有 Claude 的响应。修复方法取决于两者中较早的那个：

* **它是该调用的首个运行中结果：** 如果较新的结果是最终结果，请只用较新的结果替换这两个结果。如果较新的结果也是运行中结果，请改为将其移除，并在 Claude 的下一个响应之后发送其输出。
* **它是进度更新：** 用一个块替换这两个结果，该块包含两者的输出以及较新结果的 `status`。
* **它是最终结果：** 删除较新的结果。调用在其最终结果之后不再接受任何结果。

管理异步工具调用中的[在您省略某个响应之后](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/manage-async-tool-calls#after-a-response-that-you-leave-out)提供了更多详细信息。

**原因：** 同一调用的两个结果之间没有 Claude 的响应。连续两次进度更新可能导致此问题。您因响应为空或被 `max_tokens` 截断而省略的响应也可能导致此问题。

### `was sent after the call ended`

删除在该调用的最终结果之后出现的结果。

Claude 不会收到被删除的输出。如果 Claude 仍然需要它，请从后续的工具调用中返回它，例如调用一个报告工作状态的工具。

**原因：** 该调用先有一个运行中结果，然后有一个最终结果，而此结果出现在最终结果之后。调用在其最终结果之后不再接受任何结果。

### ``unexpected `tool_use_id` found in `tool_result` blocks``

在请求的 `messages` 中搜索 `id` 与该结果的 `tool_use_id` 相同的 `tool_use` 块：

* **找到了：** 该调用的首个结果是最终结果，因此该调用从来不是异步的，而这是它的第二个结果。没有 `status` 的结果是最终结果，即使其 `content` 表示工作才刚刚开始。删除该后续结果。若要为一个调用发送多个结果，请先用运行中结果回复该调用。
* **因 `tool_use_id` 错误而未找到：** 更正它。
* **因消息线程包含该调用而未找到：** 在继续请求的第一条消息中，将后续结果放在任何文本之前。
* **因包含该调用的消息已丢失而未找到：** 从您自己的副本中将它们放回。它们必须包含该调用及其结果。如果没有副本，请删除该调用的所有结果。例如，当您裁剪历史记录或删除 `compaction` 块之前的消息时，消息就会丢失。[发送后续结果](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#send-a-late-result)说明了需要保留的内容。

[`was sent after the call ended`](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-errors#was-sent-after-the-call-ended) 说明了 Claude 仍可如何获取您删除的结果的输出。

**原因：** 该结果不是某个调用的首个结果，并且 `messages` 中没有任何异步调用具有其 `tool_use_id`。

### `` `tool_result` blocks must come before other content ``

修复方法取决于其他内容所在的位置：

* **与后续结果位于同一条 `user` 消息中：** 将该消息的 `tool_result` 块移到其他内容之前。
* **位于紧挨在后续结果之前的单独 `user` 消息中：** 将其移到结果之后，或将其删除。

**原因：** 其他内容（例如文本或图像）出现在后续结果之前。API 会合并连续的 `user` 消息，因此前一条消息中的内容也算在内。

## 后续步骤

<CardGroup cols={2}>
  <Card title="Claude API 错误" icon="info" href="https://platform.claude.com/docs/zh-CN/api/errors">
    查找本页未列出的错误，并了解哪些错误可以重试。
  </Card>
</CardGroup>
