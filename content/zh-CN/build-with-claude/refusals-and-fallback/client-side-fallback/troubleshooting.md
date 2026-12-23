---
title: 客户端回退故障排除
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback/troubleshooting
description: 针对中间件未重试的拒绝以及重试时出现错误的修复方法。
featureMetadata:
  status: beta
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
    Claude API: beta
    Amazon Bedrock: beta
    Amazon Bedrock (bedrock-runtime): beta
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

## 中间件从不重试

请调用 beta Messages 方法，例如 `client.beta.messages.create`。beta 命名空间之外的调用会原样通过，不受影响。空的回退列表也会关闭中间件。

## 流以拒绝结束，但仍有剩余的回退模型

请在不使用 streaming（流式传输）的情况下重试请求，或者自行处理该拒绝。在流中，中间件需要一个抵扣令牌才能继续，而某些拒绝不包含该令牌。[客户端回退参考](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback/reference#streaming)列出了每个 SDK 的相关情况。

## 每一轮都再次发送到第一个模型

请在对话的每个请求中传入同一个状态对象。如果没有它，就不会记录是哪个模型做出了响应。

## SDK 提示中间件不支持 `fallbacks`

请从请求中移除 `fallbacks`，或者从没有中间件的客户端发送该请求。两者的作用相同，因此 SDK 会在发送请求之前引发错误。

## 重试失败并返回 400 错误

在回退条目中，为错误中指出的字段指定另一个值，或者设为 `null` 以将其移除。重试会发送您的原始设置，而回退模型可能不接受这些设置。`speed: "fast"` 是常见原因，[快速模式下的回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fast-mode#client-side-fallback)提供了修复方法。对于 `thread_fingerprint_mismatch`，请按照客户端回退参考中的[消息线程](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback/reference#message-threads)进行操作。

## 条目的设置在流中被忽略

请在请求上设置该值，或者为该请求关闭流式传输。TypeScript、C#、Java 和 Ruby SDK 在流中只会应用条目中的 `model` 和 `speed`。

## SDK 提示状态的索引越界

请为每个客户端使用单独的状态。该状态曾与一个列表更长的中间件共享。

## 调试技巧

* **查看响应：** `model` 和 `fallback` 块显示了运行过哪些模型。
* **查看用量：** 要[检查抵扣是否已生效](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit#check-that-the-credit-applied)，请读取非流式响应中的 `usage.fallback_credit`。
* **记录每次尝试：** 在此中间件之后注册的 [SDK 中间件](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/middleware)可以看到每个请求。

## 更多客户端回退内容

<CardGroup cols={2}>
  <Card title="客户端回退" icon="code" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback">
    让 SDK 在您列出的模型上重试被拒绝的请求。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="客户端回退参考" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback/reference">
    每个 SDK 中该中间件的名称和选项、其重试规则，以及它在不同语言之间的差异。
  </Card>
</CardGroup>
