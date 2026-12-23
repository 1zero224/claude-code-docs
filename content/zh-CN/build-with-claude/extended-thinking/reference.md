---
title: 扩展思考参考
url: https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference
description: 扩展思考的预算规则、模型支持、交错思考、轮次结构和缓存。
featureMetadata:
  supportedModels:
    - claude-mythos-preview
    - claude-haiku-4-5-20251001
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

“Extended thinking”（扩展思考）已弃用。其思考块、显示、“streaming”（流式传输）和计费遵循与自适应思考相同的规则，详见[思考块](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks)。

## 请求字段

(See `thinking_config_enabled` on `messages` in [the API reference](https://platform.claude.com/docs/zh-CN/api/messages#thinking_config_enabled).)

## 预算限制

| 限制 | 值 | 达到限制时 |
| ----- | ----- | ----- |
| 最小 `budget_tokens` | 1,024 个令牌 | 更小的值会返回 400 错误。 |
| 最大值 | 小于 `max_tokens` | 等于或更大的值会返回 400 错误。 |
| 启用交错思考时的最大值 | 模型的"context window"（上下文窗口） | 更大的值会返回 400 错误。 |
| 实际使用的预算 | 您设置的值 | 不强制执行。实际使用量可能低于或超过该值，`max_tokens` 才是硬性限制。 |

启用交错思考时，预算涵盖一个助手轮次中的所有思考块，因此它可以大于 `max_tokens`。

## 模型

| 模型 | 扩展思考 | 自适应思考 | Effort |
| ----- | ----- | ----- | ----- |
| Claude Mythos Preview | 是 | 是 | 是 |
| Claude Opus 4.6 | 是，已弃用 | 是 | 是 |
| Claude Sonnet 4.6 | 是，已弃用 | 是 | 是 |
| Claude Opus 4.5 | 是 | 否 | 是，与预算一起使用 |
| Claude Haiku 4.5 | 是 | 否 | 否 |

思考配置中[各模型支持的思考类型](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#thinking-types-by-model)里的所有其他模型对 `"enabled"` 都会返回 400 错误。在仍提供 Claude Sonnet 4.5、Claude Opus 4.1、Claude Opus 4 和 Claude Sonnet 4 的平台上，这些模型仅支持扩展思考。[模型弃用](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations)中列出了它们的状态。

## 按模型划分的交错思考

使用扩展思考时，Claude 仅在启用 `interleaved-thinking-2025-05-14` beta 时才会在工具调用之间进行思考。

| 模型 | 启用该 beta 时 |
| ----- | ----- |
| Claude Opus 4.5、Claude Haiku 4.5 | 交错思考 |
| Claude Sonnet 4.5、Claude Opus 4.1、Claude Opus 4、Claude Sonnet 4 | 交错思考 |
| Claude Sonnet 4.6 | 交错思考。此用法已弃用，请使用自适应思考。 |
| Claude Opus 4.6 | 无效果。只有自适应思考会交错思考。 |
| 拒绝 `"enabled"` 的模型 | 无效果。自适应思考无需 beta 即可交错思考。 |

Claude API、Amazon Bedrock（`bedrock-mantle`）、Claude Platform on AWS、Claude Models on Google Cloud (Anthropic managed) 和 Claude Models on Google Cloud (Google managed) 在任何模型上都接受该 beta，并在其无效果时忽略它。在 Amazon Bedrock（`bedrock-runtime`）上，请在请求体的 `anthropic_beta` 数组中发送它。

## 轮次结构

* Claude 会在每个您未预填充的助手轮次开始时进行思考。
* 请求的最后一个助手轮次必须以思考块开头。否则，API 会在关闭思考的情况下处理该请求。
* [思考与工具使用](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/tool-use)中的规则同样适用。

## 其他请求字段

| 字段 | 使用扩展思考时 |
| ----- | ----- |
| `tool_choice` | 仅支持 `auto` 和 `none` |
| `max_tokens: 0` | 返回 400 错误，因此无法进行[缓存预热](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching#pre-warming-the-cache) |
| `temperature`、`top_p`、`top_k` | 启用思考时受到限制。请参阅思考配置中的[采样参数](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#sampling-parameters)。 |
| 预填充的响应 | 在接受预填充的模型上，以关闭思考的方式处理 |

## 提示缓存

更改 `budget_tokens` 会导致缓存的消息未命中，也可能导致缓存的工具和系统提示未命中。以下计数来自 Claude Sonnet 4.6 上的一段对话，断点设置在第一条消息中：

| 请求 | 预算 | 写入缓存 | 从缓存读取 |
| ----- | ----- | ----- | ----- |
| 1 | 4,000 | 1,370 | 0 |
| 2 | 4,000 | 0 | 1,370 |
| 3 | 8,000 | 1,370 | 0 |

## 有关扩展思考的更多内容

<CardGroup cols={2}>
  <Card title="扩展思考" icon="clock" href="https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking">
    适用于早期模型的已弃用设置。在无法使用自适应思考的情况下，使用 `budget_tokens` 设置固定的思考预算。
  </Card>

  <Card title="迁移" icon="arrow-right" href="https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/migration">
    将设置了 `budget_tokens` 的请求迁移到自适应思考和 effort。
  </Card>

  <Card title="故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/troubleshooting">
    修复有关 `budget_tokens` 和 `"enabled"` 的错误，以及工具调用之间缺少思考的问题。
  </Card>
</CardGroup>
