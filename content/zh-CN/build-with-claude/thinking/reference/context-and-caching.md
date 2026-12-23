---
title: 思考上下文与缓存
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/context-and-caching
description: 每个模型会保留哪些较早的思考块、思考如何计入上下文窗口，以及哪些操作会使提示缓存失效。
featureMetadata:
  status: stable
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-mythos-preview
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-haiku-4-5-20251001
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

## 各模型保留的块

当您将思考块发回时，由模型决定哪些块保留在上下文中。您无需自行移除任何块。

| 默认行为 | 模型 |
| ----- | ----- |
| 保留所有较早轮次的思考 | Claude Fable 5.2、Claude Mythos 5.2、Claude Opus 5.6、Claude Sonnet 5.6、Claude Opus 5.5、Claude Sonnet 5.5、Claude Haiku 5.5、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Mythos 5、Claude Mythos Preview、Claude Opus 5、Claude Sonnet 5、Claude Opus 4.8、Claude Opus 4.7、Claude Opus 4.6、Claude Sonnet 4.6、Claude Opus 4.5 |
| 仅保留进行中的轮次 | Claude Haiku 4.5，以及在仍提供这些模型的平台上的 Claude Sonnet 4.5、Claude Opus 4.1、Claude Opus 4 和 Claude Sonnet 4 |

* 要在任一方向上更改默认行为，请使用[思考块清除](https://platform.claude.com/docs/zh-CN/build-with-claude/context-editing#thinking-block-clearing)。清除也涵盖进度更新。
* 保留块可以在整个对话中实现缓存命中，并且不会对模型性能产生负面影响。但它会占用更多的 “context window”（上下文窗口）。
* 仅保留进行中轮次的模型，会在您发送一条不是工具结果的用户消息后剥离较早的块。
* 关闭思考时，较早轮次的块仍可能保留在上下文中，并作为输入计费。
* 在切换模型或编辑历史记录之后，块也可能被丢弃。[保留思考](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking)中说明了这些规则。

## 上下文窗口

| 思考来源 | 计入 `max_tokens` | 占用上下文窗口 | 计费方式 |
| ----- | ----- | ----- | ----- |
| 当前请求 | 是 | 是 | 输出 |
| 进行中轮次的较早请求 | 否 | 是 | 输入 |
| 较早轮次，在保留它们的模型上 | 否 | 是 | 输入 |
| 较早轮次，在剥离它们的模型上 | 否 | 否 | 不计费 |

保留的块按完整思考的长度计算，即使其 `thinking` 文本为空。例如，在 Claude Opus 5.5 上的第一个请求有 64 个输入令牌和 505 个输出令牌，其中 163 个是隐藏的思考。后续请求有 583 个输入令牌。

如果输入加上 `max_tokens` 大于窗口，API 仍会接受该请求。生成达到限制时会停止，`stop_reason` 为 `model_context_window_exceeded`。[上下文窗口溢出行为](https://platform.claude.com/docs/zh-CN/build-with-claude/context-windows#context-window-overflow-behavior)列出了每种溢出情况，而[令牌计数](https://platform.claude.com/docs/zh-CN/build-with-claude/token-counting)可以在您发送对话之前对其进行测量。

## 提示缓存

思考设置和 effort 级别是提示的一部分，因此更改它们会改变缓存的内容。

| 请求之间的更改 | 工具和系统提示 | 消息 |
| ----- | ----- | ----- |
| 无更改，或将某个值设为其默认值 | 保留 | 保留 |
| `display` | 保留 | 保留 |
| `thinking.type` 或 `budget_tokens` | 可能未命中，取决于模型 | 未命中 |
| 顶层 effort，在 Claude Opus 5、Claude Sonnet 5、Claude Fable 5、Claude Mythos 5 及更早的模型上 | 可能未命中 | 可能未命中 |
| 顶层 effort，在其他模型上 | 保留 | 可能未命中 |
| [按消息设置 effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort-per-message)，追加 | 保留 | 保留 |
| 添加到最新用户消息中的指导 | 保留 | 保留 |
| 被丢弃或清除的思考块 | 保留 | 从该块起未命中 |

请按以下假设进行规划：对思考类型、预算或顶层 effort 的任何更改都会使整个缓存失效。

### 思考块如何被缓存

* 思考块不能带有 `cache_control`。它作为后续断点之前内容的一部分被缓存。
* 在工具循环中，当您发送包含工具结果的请求时，历史记录会被缓存，其中包括其思考块。
* 缓存的思考块在被读取时计为输入令牌，即使您不会再次看到它们。
* 交错思考会将块放在工具调用之间，因此剥离或丢弃可能会使更多缓存失效。
* 思考较长的任务可能会超过 5 分钟的缓存时长。[1 小时缓存时长](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching#1-hour-cache-duration)可以在这些任务中保持命中。

### 在剥离较早思考的模型上

一条不是工具结果的用户消息会移除所有较早的思考块，因此缓存会从其中第一个块开始未命中。假设您发送以下请求。

```text As sent wrap
User:      What's the weather in Paris?
Assistant: [thinking 1] [tool_use]
User:      [tool_result, cache breakpoint]
Assistant: [thinking 2] [text]
User:      [text, cache breakpoint]
```

API 会将其当作这些块从未存在过来处理。

```text As processed wrap
User:      What's the weather in Paris?
Assistant: [tool_use]
User:      [tool_result, cache breakpoint]
Assistant: [text]
User:      [text, cache breakpoint]
```

## 更多关于思考的内容

<CardGroup cols={2}>
  <Card title="思考" icon="brain" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking">
    让 Claude 在回答之前对问题进行推理，并选择您能看到多少推理内容。
  </Card>

  <Card title="定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/pricing">
    思考令牌如何计费、响应在何处报告它们，以及如何限制思考的成本。
  </Card>

  <Card title="故障排查" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting">
    修复空的或缺失的思考块、被截断的回答、丢失的缓存命中，以及与思考块相关的错误。
  </Card>

  <Card title="常见问题" icon="help" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/faq">
    关于思考显示什么、成本多少以及需要存储和发回什么的简短解答。
  </Card>
</CardGroup>

## 更多参考

<CardGroup cols={2}>
  <Card title="思考配置" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration">
    `thinking` 字段、每个模型对每个值的处理方式、显示默认值，以及启用思考时适用的限制。
  </Card>

  <Card title="思考块" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks">
    响应中的思考块和已隐去的思考块、它们的摘要和签名、它们如何流式传输，以及如何将它们发回。
  </Card>

  <Card title="思考与工具使用" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/tool-use">
    思考在工具循环中如何工作，包括需要发回的块、轮次中的更改、工具选择，以及思考出现的位置。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="流式传输思考摘要" icon="lightbulb" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/streaming-thinking-summaries">
    在 Claude 的思考摘要到达时将其显示出来，然后显示答案。
  </Card>

  <Card title="构建跨工具调用进行思考的智能体" icon="graduation-cap" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/think-with-tools-across-turns">
    构建一个小型库存智能体，它在工具调用之间进行推理，并将其推理从一个轮次保留到下一个轮次。
  </Card>
</CardGroup>
