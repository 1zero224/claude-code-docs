---
title: 管理异步工具调用
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/manage-async-tool-calls
description: 发送进度更新、向用户显示 Claude 的文本，以及提前结束异步工具调用。
---

一个构建已经运行了 10 分钟。用户询问进展如何，然后取消了它。

本页介绍在[异步工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools)调用运行期间会遇到的任务。关于本页使用的术语，请参阅异步工具中的[术语](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools#terms)。

## 开始之前

您需要一个能使工具调用成为异步调用的工具循环，如[使工具调用异步化](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async)所述。

## 发送进度更新

[后续结果](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#send-a-late-result)可以是运行中结果，这使您可以在工作继续进行时发送输出：

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_01",
  "content": "Job 12: 120 of 228 tests done so far. FAILED test_login",
  "status": "running"
}
```

在 `content` 中，说明工作仍在运行。除作业 ID 外，仅发送您尚未发送过的输出。每次更新都会花费一次请求和一次 Claude 的响应，因此请收集在请求之间到达的内容，并将其作为一个块发送。

如果某个运行中结果已经携带了最后的输出，请使用 `content` 简短的最终结果来结束调用，例如 `Job 12 has finished.`。API 接受没有 `content` 的 `completed` 结果，但 Claude 可能会调用 `wait` 以等待更多输出。

## 向用户显示 Claude 的文本

Claude 的文本并不总是以 `text` 块的形式到达您这里。在某些模型上，Claude 在工具调用（包括 `wait`）之前编写的文本可能会以 `thinking` 块的形式返回。在这些模型上，使用默认的 `thinking.display` 时，该块为空。有关模型和设置，请参阅思考页面上的[工具调用之间的进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#progress-updates)。在那里，进度更新是 Claude 自己的说明，而不是您发送的结果。

Claude 可以先报告某个调用的情况，然后为另一个调用使用 `wait`，因此该报告是工具调用之前的文本。如果您的应用程序必须显示此类报告，请为 Claude 提供一个向用户发送消息的工具：

* 在系统提示中，告诉 Claude 将其用于此类报告，而不是用于回复用户的消息。
* 与[等待工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#declare-the-wait-tool)一样，在第一个请求中在 `tools` 中声明它。

有关示例工具，请参阅 Prompting Claude Fable 5 中的[创建发送给用户的工具](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-fable-5#create-a-send-to-user-tool)。那里的示例工具并非该模型专用。对于 Claude Opus 5.5 和 Claude Sonnet 5.5，请参阅 [Prompting Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-5#user-facing-progress-updates) 或 [Prompting Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5#user-facing-progress-updates) 中的"面向用户的进度更新"。

该工具以及[应答等待调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#answer-a-wait-call)中推荐的文本可以提高您的应用程序获得 Claude 回复或报告的可能性。Claude 仍然可能先编写文本然后调用 `wait`。在 Claude Fable 5 上，推荐文本的帮助不如在其他模型上明显。

## 提前结束调用

您的应用程序可以在调用运行期间停止某个对话上的工作。例如，它可能在用户取消或进程关闭时停止。API 从不要求调用必须结束。但如果您稍后再次发送该对话，调用的最新结果仍然显示 `running`，Claude 可能会等待一个永远不会到达的结果。

除非您仍能发送该调用的真实结果，否则请结束该调用：

1. 编写一个 `failed` 结果。在其 `content` 开头写上用于标识该工作的信息，例如作业 ID。然后，添加您尚未发送的任何输出。最后以 `This tool call was stopped before it finished. Its outcome is unknown.` 结尾。
2. 将该结果添加到 `messages`。如果在 `messages` 中该调用的最后一个结果之后没有 Claude 的响应，请[替换最后一个结果](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/manage-async-tool-calls#after-a-response-that-you-leave-out)，而不是添加第二个结果。如果该结果是一个进度更新，请在新结果中保留其输出，否则该输出会丢失。
3. 如果 `messages` 中的最后一个响应包含没有结果的 `tool_use` 块（例如被挂起的等待调用），请在同一条消息中应答它。按照[应答等待调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#answer-a-wait-call)中的建议，用 `A result arrived.` 应答等待调用。

`failed` 结果只是告诉 Claude 调用已结束。它本身并不会停止工作，因此请在您自己的代码中停止工作。

如果您已停止该对话上的工作，则无需为此发送请求。该结果会在您下次发送对话时生效。要在对话继续进行时结束某个调用，请在您的下一个请求中发送该结果。如果最后一个响应包含没有结果的服务器工具调用或 MCP 连接器调用，请按照[请求中包含服务器工具时](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#with-server-tools-in-the-request)进行操作。

## 特殊情况

### 在您省略某个响应之后

您可能会将某个响应排除在 `messages` 之外。例如，[响应为空](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#if-the-response-is-empty)，或者 `max_tokens` 在工具调用中途将其截断。此时，您最后发送的 `user` 消息仍然是 `messages` 的末尾，因此新结果应放入同一条消息中。一条消息中每个调用只能包含一个结果。因此，如何处理某个调用的新结果取决于该消息中已包含该调用的什么内容：

| 消息中包含 | 新结果为 | 操作 |
| ----- | ----- | ----- |
| 该调用的任何内容都没有 | 运行中或最终 | 将新结果添加到消息中。 |
| 该调用的首个运行中结果 | 最终 | 仅用新结果替换该块。在新结果中保留用于标识该工作的信息，例如作业 ID。 |
| 该调用的首个运行中结果 | 运行中 | 保持该块不变，暂不发送新输出。 |
| 一个进度更新 | 运行中或最终 | 用一个包含两者输出且使用新结果 `status` 的块替换该块。否则，该更新的输出会丢失。 |

这两种块的处理方式不同，原因如下：

* **首个运行中结果：** 输出不应放入[首个运行中结果](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#answer-a-call-with-a-running-result)中。对于最终结果，API 接受一个包含两者文本的块。但在这个块中，说明工作仍在运行的文本可能导致 Claude 调用 `wait` 而不报告结果。
* **进度更新：** 诸如"到目前为止"之类的措辞可以保留在块中，因为 API 会告知 Claude 后续结果的 `status`。

如果消息中包含该调用的首个运行中结果，且新结果也是运行中结果，请继续等待，并在调用的最终结果中发送新输出。如需更早发送，请再次发送请求，并在 Claude 的响应之后将该输出作为后续结果发送。

保持消息中的其他块不变。即使旁边有新结果，等待调用的应答也要保留：它说明了那次等待是如何结束的。

例如，Claude 用空响应回应了作业 12 的首个运行中结果，然后该作业完成。最后一条消息变为：

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01",
      "content": "Job 12: 227 passed, 1 failed: test_login"
    }
  ]
}
```

在[消息线程](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#async-tools-on-a-message-thread)上，之后的请求无法更改之前的消息。请编辑您自己的副本，并在新线程中[重放对话](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#recover)。
