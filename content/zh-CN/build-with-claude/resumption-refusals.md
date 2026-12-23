---
title: 启用 Resumable Messages 时的拒绝与回退
url: https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals
description: 查阅当请求启用了 Resumable Messages 时，另一个模型如何接管被拒绝的轮次。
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

假设 Claude 写了一份长报告的一半，然后拒绝继续。

当 Claude 拒绝启用 [Resumable Messages](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption) 的请求时，另一个模型或许能够接管该轮次。“Resumption token”（恢复令牌）取代了 [回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit) 令牌，并提供相同的抵扣。

在出现 `refusal` 停止或请求使用服务器端回退时，请遵循本页。如果本页与 [拒绝与回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback) 存在差异，请以本页为准。

Resumable Messages 目前处于 beta 阶段。这是一项 beta 功能，根据您与 Anthropic 之间的协议（例如[商业服务条款](https://www.anthropic.com/legal/commercial-terms)）以及[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)中的 Beta Services 部分提供。

## 在另一个模型上重试

不要运行被拒绝响应中的工具调用。`stop_details.resumption` 说明另一个模型是否可以接管该轮次：

```json stop_details of a refusal
{
  "type": "refusal",
  "category": "cyber",
  "explanation": "This request was declined because it could enable cyber harm.",
  "resumption": { "type": "available_on_other_model", "token": "Er0BCkYIBxgC..." }
}
```

如果类型为 `available_on_other_model`，请在 5 分钟内再次发送请求，并进行以下更改：

1. 将 `resumption.token` 设置为该令牌。
2. 将 `model` 设置为[回退抵扣重试所允许的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models)，并省略 `fallbacks`。
3. 选择 `messages` 包含的内容：

| `messages` | 另一个模型的行为 |
| ----- | ----- |
| 以该轮次的所有完整的块结尾，包括被拒绝响应中的块 | 接管该轮次。响应以一个 `fallback` 块开头。将响应的 `content` 添加到同一条 `assistant` 消息中，并遵循[回退块](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals#fallback-blocks)。 |
| 不包含这些块，或没有任何块完成 | 重新开始，服务器工具可能会再次运行。丢弃这些块，并像该轮次的第一个请求那样发送 `container`。 |

以下规则适用于这两种选择：

* 另一个模型永远不会看到不完整的块，因此请将其从您的显示中移除。
* 除了 `resumption` 之外，请求还可以更改回退抵扣重试可以更改的字段。[必须匹配的字段](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption#fields-that-must-match)中的"可以更改"和"可以删除，不能添加"行列出了这些字段。
* 在"message thread"（消息线程）上，请在新的"create request"（创建请求）中或不带 `thread` 发送完整对话。

有关令牌的限制和错误，请参阅[令牌有效期、范围和大小](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#token-lifetime-scope-and-size)、[Message Batches](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases#message-batches) 和 [Resumable Messages 错误](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting#errors)。

如果类型为 `unavailable`，请[在没有令牌的情况下继续](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting#the-response-has-no-token)。如果您在另一个模型上重新开始，则不会获得回退抵扣。

当 Claude 拒绝一个[恢复轮次](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption#resume-a-turn)的请求，且该轮次在 `max_tokens` 或[服务器超时](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#server-timeout)处暂停时，类型始终为 `unavailable`。在这种情况下，请重新开始该轮次。

## 服务器端回退

当请求使用[服务器端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback)并启用 Resumable Messages 时，适用以下规则：

* 发出拒绝的模型的完整的块保留在 `content` 中。不完整的块则不会保留，因此请将其从您的显示中移除。
* 在流中，省略任何以 `incomplete: true` 关闭的块。`fallback` 块随后将占用该块的 `index`。
* 工具调用中的拒绝可以回退。
* 要恢复暂停的轮次，请保持 `model` 和 `fallbacks` 不变。暂停的模型会继续该轮次，即使它是回退模型。
* 恢复请求不会回退。如果 Claude 拒绝它，请重新开始该轮次。如果该轮次在 `pause_turn` 处暂停，您或许可以改为[在另一个模型上重试](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals#retry-on-another-model)。
* 消息线程不会存储来自回退模型的响应。如果该响应暂停，请使用其令牌和完整对话进行恢复，具体见[线程错误](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases#thread-errors)。当轮次结束时，请遵循[在线程中使用回退](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#fallbacks)。

回退后，请遵循[回退块](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals#fallback-blocks)。

## 回退块

只有当工具结果位于被拒绝输出中的文本之后时，另一个模型才会看到该文本。对于其他文本，它会在 `fallback` 块之后重新开始编写。请从您的显示中移除较早的副本，但不要从 `messages` 中移除。

按照接收时的原样发回每个完整的块，并在后续请求中保留 `resumption-2026-10-08` beta 标头。API 会跳过同一条 `assistant` 消息中位于 `fallback` 块之前且没有结果的每个工具调用。不要运行被跳过的调用。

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

  <Card title="Resumable Messages 与其他功能" icon="link" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases">
    适用于 SDK、工具、消息线程和 Message Batches API 的规则。
  </Card>
</CardGroup>
