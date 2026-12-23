---
title: Resumable Messages 响应和流
url: https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-responses
description: 查找暂停的响应的字段、最后一个响应的停止原因以及流事件。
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

启用 [Resumable Messages](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption) 的请求无论是否使用 “streaming”（流式传输），都可能暂停。

Resumable Messages 目前处于 beta 阶段。这是一项 beta 功能，根据您与 Anthropic 之间的协议（例如[商业服务条款](https://www.anthropic.com/legal/commercial-terms)）以及[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)中的 Beta Services 部分提供。

## 响应字段

| 字段 | 在 `max_tokens` 或 “server timeout”（服务器超时） 时包含的内容 |
| ----- | ----- |
| `content` | 完整的块。没有块完成时为空。 |
| `incomplete_content` | 一个列表，从头开始显示不完整的块，以一个类型为 `incomplete_` 加上该块类型的项表示，例如 `incomplete_text`。当响应在块之间停止时为空。 |
| `stop_details.resumption` | 可以恢复时为 `{"type": "available", "token": "..."}`。其他类型为 [`unavailable`](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#stops-with-no-token)，以及在拒绝时的 [`available_on_other_model`](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals#retry-on-another-model)。可能会添加新类型，因此请检查 `available`。 |

`incomplete_content` 仅供参考，恢复时可以忽略它。不要在 `messages` 中发回其中的项。

## 不完整块类型

`incomplete_content` 中的项具有以下类型之一，并且可能会添加新类型：

* `incomplete_text`
* `incomplete_thinking`
* `incomplete_connector_text`
* `incomplete_tool_use`
* `incomplete_server_tool_use`
* `incomplete_mcp_tool_use`

`redacted_thinking` 块没有这样的类型，因此当响应在此类块内部停止时，`incomplete_content` 为空。

## 停止原因

启用 Resumable Messages 后，每个响应都有 `stop_details`。当它没有 `available` 令牌时，请检查 `stop_reason`：

* **诸如 `end_turn` 之类的值：** 轮次结束。请按照[处理最后一个响应](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption#handle-the-last-response)操作。
* **`tool_use`：** 将此响应的 `content` 添加到该轮次的 `assistant` 消息中。然后，请按照[客户端工具](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases#client-tools)操作，因为较早的响应也可能包含工具调用。
* **`refusal`：** 不要运行该响应的工具调用。请按照[启用 Resumable Messages 时的拒绝与回退](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals)操作。
* **`schema_enforcement_failed`：** 在这种罕见情况下，丢弃该响应，并且不要运行其工具调用。请参阅[结构化输出故障排除](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed)。
* **`model_context_window_exceeded`：** 请参阅[响应没有令牌](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting#the-response-has-no-token)。
* **`max_tokens`、`server_timeout` 或 `pause_turn`：** `stop_details.resumption` 具有其他类型，例如 `unavailable`。请参阅[没有令牌的停止](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#stops-with-no-token)和[响应没有令牌](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting#the-response-has-no-token)。

## 流事件

两个事件字段会告诉您应保留哪些内容：

* **`content_block_stop` 上的 `incomplete`：** 当块不完整时为 `true`。请将该块排除在 `content` 之外。流不会填充 `incomplete_content`。
* **`content_block_delta` 上的 `replayed`：** 当暂停的响应已经返回过此输出时为 `true`。

SDK 的流式传输辅助工具会将不完整的块从 `content` 移至 `incomplete_content`。

暂停的流以以下事件结束。令牌位于 `message_delta` 中：

```sse Paused stream
event: content_block_delta
data: {"type": "content_block_delta", "index": 1, "replayed": false, "delta": {"type": "text_delta", "text": "An ind"}}

event: content_block_stop
data: {"type": "content_block_stop", "index": 1, "incomplete": true}

event: message_delta
data: {"type": "message_delta", "delta": {"stop_reason": "max_tokens", "stop_sequence": null, "stop_details": {"type": "max_tokens", "resumption": {"type": "available", "token": "Er0BCkYIBxgC..."}}}, "usage": {"output_tokens": 32768}}

event: message_stop
data: {"type": "message_stop"}
```

“Resuming request”（恢复请求）的流会从头再次发送不完整的块：

```sse Stream of the resuming request
event: content_block_start
data: {"type": "content_block_start", "index": 0, "content_block": {"type": "text", "text": ""}}

event: content_block_delta
data: {"type": "content_block_delta", "index": 0, "replayed": true, "delta": {"type": "text_delta", "text": "An ind"}}

event: content_block_delta
data: {"type": "content_block_delta", "index": 0, "replayed": false, "delta": {"type": "text_delta", "text": "ex speeds up"}}
```

每个响应都从 `index` 0 开始，因此请根据每个 delta 分别构建每个响应的块。在您的显示中，如果您已经显示过该输出，请跳过重放的 delta。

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

  <Card title="Resumable Messages 与其他功能" icon="link" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases">
    适用于 SDK、工具、消息线程和 Message Batches API 的规则。
  </Card>

  <Card title="启用 Resumable Messages 时的拒绝与回退" icon="shield" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals">
    另一个模型如何接管被拒绝的轮次。
  </Card>
</CardGroup>
