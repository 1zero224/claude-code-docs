---
title: 扩展思考故障排除
url: https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/troubleshooting
description: 修复有关 budget_tokens 和 "enabled" 的错误，以及工具调用之间缺少思考的问题。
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

## Claude 在工具结果之后不进行思考

发送 `interleaved-thinking-2025-05-14` beta。扩展思考参考中的[按模型划分的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)列出了支持该功能的模型。如果不使用该 beta，Claude 只会在轮次开始时思考一次。Claude Opus 4.6 会忽略该 beta，因此在该模型上请使用[自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive)。

## 响应中没有思考块，且没有出现错误

完整地回传助手轮次，并以其思考块开头。当进行中的轮次不以思考块开头时，API 会在关闭思考的情况下处理该请求。当代码在工具循环中丢弃了该块，或请求以预填充（prefill）结尾时，就会发生这种情况。

## 更改 effort 不会改变思考

请更改 `budget_tokens`。使用扩展思考时，预算决定思考的深度。在 Claude Opus 4.5 上，effort 会影响整个响应，并与预算协同工作。

## 缓存命中降为零

在整个对话中保持 `budget_tokens` 不变。该值是缓存提示的一部分，因此更改它会导致缓存的消息未命中。

## 错误

这些错误均为 400 `invalid_request_error` 响应。

### 不支持扩展思考

```text wrap
"thinking.type.enabled" is not supported for this model. Use "thinking.type.adaptive" and "output_config.effort" to control thinking behavior.
```

该模型不支持扩展思考。请按照[扩展思考迁移](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/migration)进行操作。

### 预算不小于 `max_tokens`

```text wrap
`max_tokens` must be greater than `thinking.budget_tokens`. Please consult our documentation at https://platform.claude.com/docs/en/build-with-claude/extended-thinking#max-tokens-and-context-window-size-with-extended-thinking
```

预算等于或大于 `max_tokens`，且交错思考未生效。请提高 `max_tokens` 或降低预算。

### 预算低于最小值

```text wrap
thinking.enabled.budget_tokens: Input should be greater than or equal to 1024
```

预算低于最小值。请将 `budget_tokens` 设置为 1,024 或更高。

### 预算大于上下文窗口

```text wrap
`thinking.budget_tokens` should not exceed maximum possible tokens in the context window.
```

使用交错思考 beta 时，预算大于模型的 “context window”（上下文窗口）。请将预算降低到上下文窗口大小或更小。

### 强制工具使用

```text wrap
Thinking may not be enabled when tool_choice forces tool use.
```

`tool_choice` 为 `any` 或指定的工具。请将 `tool_choice` 设置为 `auto` 或 `none`。

## 关于扩展思考的更多内容

<CardGroup cols={2}>
  <Card title="扩展思考" icon="clock" href="https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking">
    适用于早期模型的已弃用设置。在无法使用自适应思考的情况下，通过 `budget_tokens` 设置固定的思考预算。
  </Card>

  <Card title="迁移" icon="arrow-right" href="https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/migration">
    将设置了 `budget_tokens` 的请求迁移到自适应思考和 effort。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="扩展思考参考" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference">
    扩展思考的预算规则、模型支持、交错思考、轮次结构和缓存。
  </Card>
</CardGroup>
