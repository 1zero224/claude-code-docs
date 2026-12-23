---
title: 拒绝响应
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/responses
description: 拒绝的字段、拒绝的到达时机，以及拒绝在批处理、消息线程、压缩和 Managed Agents 中的表现形式。
featureMetadata:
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
    - claude-haiku-5-5
  supportedPlatforms:
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

## 停止详情

拒绝（refusal）是一个带有 `stop_reason: "refusal"` 的 200 响应。

(See `refusal_stop_details.category` on `messages` in [the API reference](https://platform.claude.com/docs/zh-CN/api/messages#refusal_stop_details.category).)

(See `refusal_stop_details.explanation` on `messages` in [the API reference](https://platform.claude.com/docs/zh-CN/api/messages#refusal_stop_details.explanation).)

(See `beta_refusal_stop_details.recommended_model` on `beta/messages` in [the API reference](https://platform.claude.com/docs/zh-CN/api/beta/messages#beta_refusal_stop_details.recommended_model).)

* 要检测拒绝，请检查 `stop_reason`，而不是 `content`、`category` 或 `explanation`。
* 当拒绝未对应任何命名类别时，`category` 和 `explanation` 均为 `null`。这是最终值，而不是占位值。
* `explanation` 用于展示。请勿解析它。
* `category` 供您的代码使用。请接受您无法识别的值。[拒绝类别](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories)说明了如何处理每种类别。
* 对于其他所有停止原因，`stop_details` 均为 `null`。
* 启用某个[回退抵扣 beta](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption#betas) 时，会出现 `fallback_credit_token` 和 `fallback_has_prefill_claim`。
* `recommended_model` 仅出现在设置了 `fallbacks` 的请求中。它只是一个提示，该请求对于该模型可能并不有效。

启用 [Resumable Messages](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption) 后，每个响应都有 `stop_details`，其 `type` 与 `stop_reason` 相同。[Resumable Messages 响应和流](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-responses#stop-reasons)列出了这些字段。

## 拒绝何时到达

| 到达时机 | `content` | 如何处理 |
| ----- | ----- | ----- |
| 在任何输出之前 | 空 | 无需保留任何内容 |
| 输出过程中 | 拒绝之前生成的内容块 | 丢弃它们。它们是不完整的 |

* 不要运行被拒绝响应中的工具调用。拒绝可能出现在一个完整的 `tool_use` 块之后，此时它会取代 `stop_reason: "tool_use"`。
* 在流式传输中，`stop_reason` 和 `stop_details` 会在 `message_delta` 事件的 `delta` 中到达。
* 在这两种情况下，被拒绝的请求都会计入速率限制。[拒绝与回退定价](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/pricing)说明了哪些会被计费。

## 拒绝的类型

| 类型 | 响应 | 是否触发回退 |
| ----- | ----- | ----- |
| 安全分类器拒绝 | 200，带有 `stop_reason: "refusal"` | 是 |
| Claude 用自己的话拒绝 | 200，带有普通文本 | 否 |
| 输入或版权验证拒绝该请求 | 400 错误 | 否 |
| 速率限制、过载或服务器错误 | 429、529 或 500 错误 | 否 |

## 拒绝之后继续

将相同的请求发送到同一模型通常会再次返回拒绝。向仍包含被拒绝轮次的对话中添加新轮次也是如此。请执行以下操作之一：

* 移除被拒绝的轮次、改写它，或清除历史记录。
* 将请求发送到某个[回退模型](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models)，并让对话继续在给出回答的模型上进行。

`reasoning_extraction` 拒绝只能采用第一种方式。请为每个请求设定重试预算，因为一个用户轮次可能产生多个拒绝，例如来自一个代理及其子代理。

## 批处理请求

* 被拒绝的请求具有 `result.type: "succeeded"`，其消息带有 `stop_reason: "refusal"` 和相同的 `stop_details` 对象。
* 批处理不接受 `fallbacks`。使用 `server-side-fallback` beta 时，创建批处理会失败并返回一个指明该请求的 400 错误。不使用时，该请求会以错误结果返回。

[回退抵扣兑换](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption#when-a-refusal-has-a-token)介绍了抵扣令牌，[重试被拒绝的批处理请求](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/retrying-refused-batch-requests)展示了如何重试。

## 消息线程

拒绝之后请开启另一个线程。SDK 的线程辅助工具会为您完成这一操作。[消息线程](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#after-a-refusal)介绍了相关规则、被拒绝摘要的例外情况，以及线程中的服务器端回退。

## 压缩

安全防护措施适用于生成摘要的调用。当它们拒绝该调用时，`stop_reason` 为 `refusal` 且没有摘要，因此请保留原始消息。使用[阈值压缩](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-threshold)时，响应中会有一个 `content` 为 `null` 的 `compaction` 块。被拒绝的摘要不会运行任何回退。

## 结构化输出

拒绝优先于模式（schema），因此输出可能与模式不匹配。请在解析之前检查 `stop_reason`。要求提供 Claude 推理过程的模式字段可能会导致因[推理提取](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction)而被拒绝。

## Managed Agents

拒绝会结束当前轮次，会话进入空闲状态。[`session.status_idle` 事件](https://platform.claude.com/docs/zh-CN/api/beta/sessions/events/stream)会报告这一情况。

(See `beta_managed_agents_session_refusal` on `beta/sessions/events` in [the API reference](https://platform.claude.com/docs/zh-CN/api/beta/sessions/events#beta_managed_agents_session_refusal).)

(See `beta_managed_agents_session_refusal_stop_details` on `beta/sessions/events` in [the API reference](https://platform.claude.com/docs/zh-CN/api/beta/sessions/events#beta_managed_agents_session_refusal_stop_details).)

* 当 `stop_reason.type` 或 `stop_details.type` 为 `refusal` 时，将该轮次视为被拒绝。其中任意一个都可能是唯一的标志。
* 在每个未被拒绝的轮次中，`stop_details` 均为 `null`。
* 在自托管的 Managed Agents 上，您的服务器可以为您请求回退模型，如[模型回退](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/inference-provider/feature-support#model-fallback)所述。
* 使用异步工具时，后续的空闲事件可能会重复某个拒绝。[异步工具的脚本和线程规则](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules)介绍了这些规则。

## 更多关于拒绝与回退的内容

<CardGroup cols={2}>
  <Card title="拒绝与回退" icon="shield" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback">
    被拒绝的请求是什么样子，以及如何从另一个模型获得回答。
  </Card>

  <Card title="拒绝与回退定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/pricing">
    哪些拒绝会被计费，以及在另一个模型上重试会增加哪些费用。
  </Card>

  <Card title="拒绝与回退故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/troubleshooting">
    针对空响应、重复拒绝以及未经任何回退重试的拒绝的修复方法。
  </Card>
</CardGroup>

## 更多参考

<CardGroup cols={2}>
  <Card title="拒绝类别" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories">
    拒绝类别的每个值涵盖什么内容、哪些模型会返回它，以及如何处理它。
  </Card>

  <Card title="回退模型" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models">
    哪些模型可以接管被拒绝的请求，以及接管时需要在请求中更改什么。
  </Card>

  <Card title="快速模式下的回退" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fast-mode">
    回退尝试以何种速度运行，以及每种回退方式需要设置什么。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="在另一个模型上重试被拒绝的请求" icon="arrows-clockwise" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model">
    在您自己的代码中检测拒绝，将请求发送到第二个模型，并让对话在该模型上继续。
  </Card>
</CardGroup>
