---
title: 关闭思考的故障排除
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/turn-off/troubleshooting
description: 修复关于 "disabled" 和 "between_tools" 的错误，以及关闭思考时的输出问题。
featureMetadata:
  status: stable
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
  supportedModels:
    - claude-opus-5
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
    Claude API:
      availability: stable
      note: Claude Sonnet 5.5 接受 `between_tools`，需在 `high` 或更低的 effort 级别下使用。Claude Haiku 5.5 和 Claude Opus 5 接受 `disabled`，需在 `high` 或更低的 effort 级别下使用。
    Amazon Bedrock:
      availability: stable
      note: Claude Sonnet 5.5 接受 `between_tools`，需在 `high` 或更低的 effort 级别下使用。Claude Haiku 5.5 和 Claude Opus 5 接受 `disabled`，需在 `high` 或更低的 effort 级别下使用。
    Amazon Bedrock (bedrock-runtime):
      availability: stable
      note: Claude Sonnet 5.5 接受 `between_tools`，需在 `high` 或更低的 effort 级别下使用。Claude Haiku 5.5 和 Claude Opus 5 接受 `disabled`，需在 `high` 或更低的 effort 级别下使用。
    Claude Platform on AWS:
      availability: stable
      note: Claude Sonnet 5.5 接受 `between_tools`，需在 `high` 或更低的 effort 级别下使用。Claude Haiku 5.5 和 Claude Opus 5 接受 `disabled`，需在 `high` 或更低的 effort 级别下使用。
    Claude Models on Google Cloud (Anthropic managed):
      availability: stable
      note: Claude Sonnet 5.5 接受 `between_tools`，需在 `high` 或更低的 effort 级别下使用。Claude Haiku 5.5 和 Claude Opus 5 接受 `disabled`，需在 `high` 或更低的 effort 级别下使用。
    Claude Models on Google Cloud (Google managed):
      availability: stable
      note: Claude Sonnet 5.5 接受 `between_tools`，需在 `high` 或更低的 effort 级别下使用。Claude Haiku 5.5 和 Claude Opus 5 接受 `disabled`，需在 `high` 或更低的 effort 级别下使用。
    Microsoft Foundry:
      availability: stable
      note: Claude Sonnet 5.5 接受 `between_tools`，需在 `high` 或更低的 effort 级别下使用。Claude Haiku 5.5 和 Claude Opus 5 接受 `disabled`，需在 `high` 或更低的 effort 级别下使用。
---

## 工具调用或 XML 标签出现在文本中

请以较低的 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)（努力程度）级别使用自适应思考。关闭思考时，Claude Opus 5 可能会将工具调用写入其文本中，或包含 `<thinking>` 及其他内部标签。文本中的工具调用永远不会执行，并且会保留在历史记录中，影响后续轮次。

如果必须保持思考关闭，请移除任何指示模型不要思考的指令，因为此类指令会使这些标签更可能出现。Claude Sonnet 5.5 上的 `"between_tools"` 也是如此。[Claude Opus 5 提示指南](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5#running-with-thinking-disabled) 和 [为 Claude Sonnet 5.5 编写提示](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5#running-without-up-front-thinking) 提供了更多修复方法。

## 输出为 JSON 时 Claude 跳过工具调用

对于将 JSON 输出与您自己的工具相结合的请求，请使用自适应思考。关闭思考时，Claude Haiku 5.5 可能会跳过它需要进行的调用。

## 仍然返回思考块

请将这些块与该轮次的其余内容一起原样发回。使用 `"between_tools"` 时，Claude 在工具调用之间写下的说明是[进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates)，它们以带有摘要文本的 `thinking` 块形式返回。

## 错误

在这些消息中，“thinking is disabled” 也涵盖 `"between_tools"`。“Enable thinking” 指的是自适应思考：省略 `thinking` 或发送 `{"type": "adaptive"}`。

这些错误均为 400 `invalid_request_error` 响应。

### 模型始终思考

```text wrap
"thinking.type.disabled" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
```

该模型始终思考。对于 `"between_tools"`，它会返回相同的消息，其中包含该名称。请省略 `thinking` 并降低 effort，或使用[可以关闭思考的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/turn-off#feature-availability)。

### 模型接受 `between_tools`

```text wrap
To turn thinking off on this model, send "thinking": {"type": "between_tools"} instead of {"type": "disabled"}. The model does not think before responding. The short updates it writes between tool calls come back as thinking blocks.
```

Claude Sonnet 5.5 接受 `"between_tools"` 来代替 `"disabled"`。请在 `high` 或更低的 effort 下发送 `{"type": "between_tools"}`。

### 不支持 `between_tools`

```text wrap
"thinking.type.between_tools" is not supported for this model.
```

只有 Claude Sonnet 5.5 接受 `"between_tools"`。请发送该模型接受的值。思考配置中的[各模型支持的思考类型](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#thinking-types-by-model)列出了这些值。

在 Claude Sonnet 5.6 上，该消息会继续，如[模型始终思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/turn-off/troubleshooting#model-always-thinks)中所示。如果您要迁移到该模型，请为以下变化做好规划：

* **思考始终开启：** 为了限制它可能增加的成本和延迟，请[从 `low` effort 开始](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking)。
* **较长的进度更新默认隐藏：** 长度超过一两句话的更新会以空的 `thinking` 块返回，除非您[设置 display 值以显示它们](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#show-thinking-text)。

### Effort 过高

```text wrap
output_config.effort '{level}' is not supported when thinking is disabled on this model. Use effort 'high' or below, or enable thinking.
```

该请求在 Claude Opus 5、Claude Sonnet 5.5 或 Claude Haiku 5.5 上关闭思考的同时使用了 `xhigh` 或 `max` effort。请将 effort 降低到 `high` 或使用自适应思考。

### 对话期间更改了 effort

```text wrap
messages.{i}: output_config.effort '{level}' differs from the '{current}' in effect before it; effort cannot change when thinking is disabled on this model. Use effort '{current}', or enable thinking.
```

[按消息设置 effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort-per-message) 更改在思考关闭时设置了另一个级别。请移除该更改或使用自适应思考。

### 多余字段

```text wrap
thinking.{type}.{field}: Extra inputs are not permitted
```

该请求在使用 `"disabled"` 或 `"between_tools"` 时发送了 `display`、`budget_tokens` 或 `block_binding`。请仅发送 `type`。

### Claude Mythos Preview 始终思考

```text wrap
"thinking.type.disabled" is not supported for this model. Thinking defaults to adaptive mode when not specified; use "thinking.type.enabled" with "budget_tokens" for extended thinking.
```

Claude Mythos Preview 始终思考。请省略 `thinking` 并降低 effort。

## 关于关闭思考的更多信息

<CardGroup cols={2}>
  <Card title="关闭思考" icon="sliders" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/turn-off">
    在允许的模型上获得无需预先思考的回答。
  </Card>
</CardGroup>
