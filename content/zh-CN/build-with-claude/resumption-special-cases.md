---
title: Resumable Messages 与其他功能
url: https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases
description: 查阅当请求启用 Resumable Messages 时适用于 SDK、工具、消息线程、Message Batches 和其他功能的规则。
featureMetadata:
  status: beta
  betaHeader: resumption-2026-10-08
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-opus-4-8
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock:
      availability: beta
      note: 在 AWS GovCloud 中不可用。
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: 仅可通过 InvokeModel 使用（不支持 Converse）。在 AWS GovCloud 中不可用。
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

这些规则适用于启用 [Resumable Messages](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption) 的请求。对于相同的停止情况，它们取代其他功能页面上的步骤。

Resumable Messages 目前处于 beta 阶段。这是一项 beta 功能，根据您与 Anthropic 之间的协议（例如[商业服务条款](https://www.anthropic.com/legal/commercial-terms)）以及[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)中的 Beta Services 部分提供。

## SDK 辅助工具

SDK 在其 beta Messages 方法中接受 `resumption`。当您使用 SDK [恢复轮次](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption#resume-a-turn)时，以下规则适用：

* 如果没有自动恢复，[工具运行器](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/tool-runner)会在达到 `max_tokens` 或服务器超时时停止。
* 要在[线程辅助工具](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#sdk-helper-handles)上恢复，请再次启动该线程的工具运行器，或发送不含消息的请求。
* 对于启用 Resumable Messages 的请求，[回退中间件](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback)会返回错误。请在可用的情况下使用[服务器端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback)。

当客户端具有[自动恢复](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption#resume-automatically)的 [SDK 中间件](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/middleware)时，以下规则适用：

* 工具运行器和线程辅助工具会为您恢复轮次。
* 当轮次达到您的限制或没有令牌时，您将按原样获得该轮次。不完整的块位于 [`incomplete_content`](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-responses#response-fields) 中，且 `content` 可能为空。
* 如果恢复请求失败，调用会返回其错误且不返回令牌，因此请重新开始该轮次。
* `usage` 是该轮次的总量。如果有多个模型为该轮次提供服务，`usage` 涵盖最后一个模型，而 `usage.iterations` 涵盖所有模型。
* 自动恢复不适用于令牌计数、Message Batches API，或您设置了 `thread` (csharp, go: `Thread`) 但未使用线程辅助工具的请求。
* 自动恢复无法与回退中间件一起使用。
* 只有轮次的第一个请求可以[在服务器上回退](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals#server-side-fallback)。

## 客户端工具

轮次可能会在工具调用内部暂停。不要解析或运行不完整的调用。

1. 在轮次暂停期间，将每个完整的 `tool_use` 块与其他完整的块一起发回，不附带 `tool_result`。
2. 当 `stop_reason` 为 `tool_use` 时，运行该轮次每个响应中的调用，[被跳过的调用](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals#fallback-blocks)除外。最后一个响应中可能没有 `tool_use` 块。
3. 在新的 `user` 消息中，为您运行的每个调用发送一个 `tool_result`。保持 `resumption` 处于启用状态，并且不要包含令牌。

## 服务器工具

[`pause_turn` 响应](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/server-tools#the-server-side-loop-and-pause-turn)包含 `stop_details.resumption`，且没有不完整的块。[使用其令牌恢复它](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption#resume-a-turn)，API 会运行每个没有结果的服务器工具调用，[被跳过的调用](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals#fallback-blocks)除外。如果没有令牌，请参阅[响应没有令牌](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting#the-response-has-no-token)。

如果该轮次的某个响应返回了 [`container` 对象](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/code-execution-tool#container-reuse)，请在每个恢复请求中发送最新的容器 ID。

## 消息线程

[消息线程](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads)会存储完整的块，而令牌由您保存。线程的服务器存储远早于令牌过期，因此也请保存对话和完整的块。如果某个轮次结束时没有完整的块，且您不恢复它，请在您的对话副本中保留其 `content` 为空的 `assistant` 消息。在线程的每个请求中发送 `message-threads-2026-08-12` 和 `resumption-2026-10-08` beta 标头。

要恢复，请从最新的暂停的响应发送继续请求，其中 `messages` 为空并附带令牌。省略 `system` 和 `tools`：

```json Resuming request on a thread
{
  "model": "claude-opus-5-6",
  "max_tokens": 32768,
  "messages": [],
  "thread": { "type": "continue", "previous_message_id": "msg_01XFDUDYJgAACzvnptvVoYEL" },
  "resumption": { "type": "enabled", "token": "Er0BCkYIBxgC..." }
}
```

线程上的响应可能不会获得令牌。如果没有令牌，请参阅[响应没有令牌](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting#the-response-has-no-token)。

### 线程错误

如果继续请求返回以 `thread_` 开头的 `error_code`，请按照[线程错误表](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#errors)处理，并补充以下内容：

* 要使用完整对话恢复（在新线程中或不使用 `thread`），请包含 `system`、`tools`、之前的轮次、完整的块、相同的令牌以及相同的 beta 标头。
* [可以更改的字段](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#fields-that-can-change)的限制在新线程中同样适用。
* 如果您收到较新的响应，请将其作为该轮次的下一个响应处理。如果它已暂停，则从此使用它的令牌。

对于 `resumption_` 代码、429 错误或 5xx 错误，请参阅 [Resumable Messages 故障排除](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting)。

## Message Batches

[Message Batches](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing) 中不提供 Resumable Messages。启用它的批处理请求会在不使用它的情况下运行，因此其响应没有恢复令牌。发送令牌的批处理请求会失败，并返回 `resumption_token_unusable`。

## 其他功能

| 功能 | 启用 Resumable Messages 时 |
| ----- | ----- |
| [思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking) | 不完整的 `thinking` 块没有签名。签名会在该块完成时到达。 |
| [强制工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/define-tools#forcing-tool-use) | `tool_choice` 作用于整个轮次，因此暂停的模型不会被强制再进行一次调用。 |
| [上下文编辑](https://platform.claude.com/docs/zh-CN/build-with-claude/context-editing) | 带有 `available` 令牌的请求会重复之前的编辑。它仅在服务器工具结果之后才会进行新的编辑。 |
| [服务器端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback) | 请参阅"启用 Resumable Messages 时的拒绝与回退"中的[服务器端回退规则](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals#server-side-fallback)。 |
| [令牌计数](https://platform.claude.com/docs/zh-CN/build-with-claude/token-counting) | 该端点接受 `resumption`。计数包括不完整的块，且令牌仍可使用。 |

## 有关 Resumable Messages 的更多信息

<CardGroup cols={3}>
  <Card title="Resumable Messages" icon="book" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption">
    决定是否使用 Resumable Messages，并恢复轮次。
  </Card>

  <Card title="Resumable Messages 定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-pricing">
    了解轮次中的请求如何计费。
  </Card>

  <Card title="Resumable Messages 故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting">
    在没有令牌的情况下继续轮次，或修复失败的请求。
  </Card>
</CardGroup>

## 更多参考

<CardGroup cols={3}>
  <Card title="Resumable Messages 请求和限制" icon="settings" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests">
    可以更改的字段、令牌有效期和大小，以及没有令牌的停止。
  </Card>

  <Card title="Resumable Messages 响应和流" icon="code" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-responses">
    响应字段、停止原因和流事件。
  </Card>

  <Card title="启用 Resumable Messages 时的拒绝与回退" icon="shield" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals">
    另一个模型如何接管被拒绝的轮次。
  </Card>
</CardGroup>
