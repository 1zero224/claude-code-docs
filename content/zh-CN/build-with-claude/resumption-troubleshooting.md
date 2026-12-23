---
title: Resumable Messages 故障排除
url: https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting
description: 在没有恢复令牌的情况下继续轮次，并修复失败的恢复请求。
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

这些修复方法适用于启用 [Resumable Messages](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption) 的请求。对于相同的停止情况，它们取代其他功能页面上的步骤。

Resumable Messages 目前处于 beta 阶段。这是一项 beta 功能，根据您与 Anthropic 之间的协议（例如[商业服务条款](https://www.anthropic.com/legal/commercial-terms)）以及[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)中的 Beta Services 部分提供。

## 响应没有令牌

当轮次尚未完成且您没有可用的令牌时，可以重试、重新开始或让 Claude 继续。`end_turn` 或 `tool_use` 停止有其自己的步骤，请参阅[停止原因](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-responses#stop-reasons)。

如果 “context window”（上下文窗口）已满，请缩短对话并重新开始。

在 “message thread”（消息线程）上，除非您只添加一条 `user` 消息，否则请在新的 “create request”（创建请求）中发送完整对话。如果该请求返回 `thread_not_found`，也请这样做。

您可以执行以下操作之一：

* **重试：** 再次发送较早的 “resuming request”（恢复请求），附带其令牌和块，并丢弃之后的响应。此方法仅在该令牌过期之前有效。服务器工具可能会再次运行。
* **重新开始：** 发送不带令牌且不包含该轮次块的请求。从您的显示中移除该轮次的输出。
* **让 Claude 继续：** 在完整的块之后发送一条 `user` 消息。首先，请按照[为新消息准备轮次](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting#prepare-the-turn-for-a-new-message)操作。

有关常见原因，请参阅[没有令牌的停止](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#stops-with-no-token)。在云平台上，另请参阅[云平台](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#cloud-platforms)。

### 为新消息准备轮次

除非您按照最后一步所述复制其文本，否则 Claude 看不到不完整的块。发送请求之前，请先准备轮次：

1. 在 `user` 消息开头为每个 `tool_use` 块放置一个 `tool_result`，[被跳过的调用](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals#fallback-blocks)除外。在拒绝之后，发送错误结果，且不要运行这些调用。
2. 删除每个没有结果且未被跳过的 `server_tool_use` 或 `mcp_tool_use` 块。
3. 删除其后没有任何工具调用或 `fallback` 块的每个 `connector_text` 块。
4. 若要让 Claude 看到不完整的文本，请将其复制到 `assistant` 消息末尾的 `text` 块中。

## 恢复请求失败或始终未返回

API 会对其处理的每次重试计费，且重试可能会再次运行服务器工具。如果恢复请求因 429 错误、5xx 错误或流 `error` 事件而失败，请使用相同的令牌再次发送。这包括代码为 `resumption_token_check_unavailable` 的 529 错误。如果响应始终未到达，也请这样做。对于带有 `resumption_` 代码的 400 错误，请使用 [Resumable Messages 错误](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting#errors)中的修复方法。对于 `thread_` 代码，请按照[线程错误](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases#thread-errors)操作。

API 处理的每次重试都会生成新的输出。请从您的显示中移除失败流的新输出。

令牌仅在响应结束时到达，因此如果轮次的第一个请求的连接断开，您无法恢复该轮次。请改为按照流式传输消息中的[错误恢复](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming#error-recovery)操作。

## 消息线程上的请求返回 `thread_` 错误代码

请按照 Resumable Messages 与其他功能中的[线程错误](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases#thread-errors)操作。

## 您的显示中同一输出出现两次

在您的显示中，如果已经显示过该输出，请跳过带有 `replayed: true` 的 delta，但仍需根据每个 delta 构建块。[流事件](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-responses#stream-events)说明了输出重复的原因。

## 错误

如果 API 无法恢复轮次，它会返回错误，而不会重新开始该轮次。这些 400 `invalid_request_error` 响应在 `error.details.error_code` 中包含代码：

| 代码 | 原因 | 修复方法 |
| ----- | ----- | ----- |
| `resumption_request_changed` | 某个字段、beta 标头、用户配置文件或块与令牌允许的内容不同，或者 `max_tokens` 过低。[键顺序的更改](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#fields-that-can-change)可能会被视为差异。 | 更正后发送相同的令牌。 |
| `resumption_token_invalid` | 令牌格式错误，或者不是由 Anthropic 签发的。 | 原样发送令牌。 |
| `resumption_token_unusable` | 令牌已过期、请求超出[令牌的范围](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#token-lifetime-scope-and-size)，或者 API 无法使用该令牌。 | 如果请求超出范围，请从范围内再次发送。否则，请[在没有令牌的情况下继续](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting#the-response-has-no-token)。 |
| `resumption_token_required` | 请求没有令牌，且 `messages` 以服务器工具调用、服务器工具结果或不完整的 `thinking` 块结尾。或者，在消息线程上，来自暂停的响应的 “continue request”（继续请求）没有令牌且 `messages` 为空。 | 发送令牌。如果您没有令牌，请[在没有令牌的情况下继续](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting#the-response-has-no-token)。 |
| `resumption_token_required` | 请求带有[回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit)令牌，但没有恢复令牌。 | 回退抵扣令牌来自未启用 Resumable Messages 的请求。发送其重试时也不要带 `resumption`。 |

## 调试技巧

* **报告意外响应：** 将其[请求 ID](https://platform.claude.com/docs/zh-CN/api/errors#request-id) 发送给支持团队。

## 有关 Resumable Messages 的更多信息

<CardGroup cols={2}>
  <Card title="Resumable Messages" icon="book" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption">
    决定是否使用 Resumable Messages，并恢复轮次。
  </Card>

  <Card title="Resumable Messages 定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-pricing">
    了解轮次中的请求如何计费。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="Resumable Messages 请求和限制" icon="settings" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests">
    可以更改的字段、令牌有效期和大小，以及没有令牌的停止。
  </Card>

  <Card title="Resumable Messages 响应和流" icon="code" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-responses">
    响应字段、停止原因和流事件。
  </Card>

  <Card title="Resumable Messages 与其他功能" icon="link" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases">
    适用于 SDK、工具、消息线程和 Message Batches API 的规则。
  </Card>

  <Card title="启用 Resumable Messages 时的拒绝与回退" icon="shield" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals">
    另一个模型如何接管被拒绝的轮次。
  </Card>
</CardGroup>
