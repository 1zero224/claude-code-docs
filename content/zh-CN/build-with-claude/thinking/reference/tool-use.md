---
title: 思考与工具使用
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/tool-use
description: 思考在工具循环中的工作方式，包括需要发回的块、轮次中的更改、工具选择，以及思考出现的位置。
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

## 一个助手轮次

无论需要多少个请求，一个工具循环都是一个助手轮次。当 Claude 给出完整响应时，该轮次结束。包含工具结果的用户消息会延续该轮次。

```text One turn in two requests wrap
User:      What's the weather in Paris?
Assistant: [thinking] [tool_use: get_weather]
User:      [tool_result: 20°C, sunny]
Assistant: [thinking] [text: It's 20°C and sunny in Paris.]
```

任一 `thinking` 块都可能缺失，因为 Claude 会针对每个请求重新判断是否需要思考。

## 需要发回的块

当您返回工具结果时，请完整发送助手消息，并按原始顺序保留每个 `thinking` 和 `redacted_thinking` 块。Claude 会继续同一个响应，因此它需要导致该调用的推理过程。

```json Request
{
  "messages": [
    { "role": "user", "content": "What's the weather in Paris?" },
    {
      "role": "assistant",
      "content": [
        {
          "type": "thinking",
          "thinking": "",
          "signature": "EqMBCkYICxIM..."
        },
        {
          "type": "tool_use",
          "id": "toolu_01CswdEQBMshySk6Y9DFKrfq",
          "name": "get_weather",
          "input": { "location": "Paris" }
        }
      ]
    },
    {
      "role": "user",
      "content": [
        {
          "type": "tool_result",
          "tool_use_id": "toolu_01CswdEQBMshySk6Y9DFKrfq",
          "content": "20°C, sunny"
        }
      ]
    }
  ]
}
```

| 您的代码执行的操作 | 结果 |
| ----- | ----- |
| 原样发送消息 | Claude 从其推理处继续。 |
| 编辑、重新排序或删除一段连续块中的部分块 | 400 错误 |
| 删除所有思考块 | Claude 会丢失该推理，即使没有出现错误。 |
| 保留 `thinking` 但删除 `redacted_thinking` | 该轮次不完整，可能返回 400 错误。 |

思考块页面中的[发送回思考块](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#send-thinking-blocks-back)介绍了其他轮次的规则。如需可运行的代码，请参阅[构建跨工具调用进行思考的智能体](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/think-with-tools-across-turns)。[工具运行器](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/tool-runner)会为您发回这些块。

## 轮次中的更改

一个轮次使用一种思考设置运行。请先完成该轮次，然后再为下一个轮次更改 `thinking`。

如果该设置在工具调用与其结果之间发生更改，API 不会返回错误。它会在关闭思考的情况下处理该请求，并可能移除会导致该轮次无效的思考块。要确认 Claude 是否进行了思考，请查看响应中是否有 `thinking` 块。更改还会导致缓存的消息未命中。

## 工具选择

| `tool_choice` | 自适应思考 | 扩展思考（已弃用） |
| ----- | ----- | ----- |
| `auto`、`none` | 可用 | 可用 |
| `any`、`tool` | 可用，但不支持强制工具使用的模型除外。响应以调用开始，且没有思考块。 | 400 错误 |

[不支持强制工具使用的模型](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/define-tools#forcing-tool-use)会在每个请求上拒绝它。要让 Claude 在调用前进行思考，请使用 `auto`，并在提示中说明何时调用该工具。要保证输入或答案的结构，请使用[严格工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/strict-tool-use)或[结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs)。

## 思考出现的位置

| 思考类型 | 第一次调用之前 | 工具结果之后 |
| ----- | ----- | ----- |
| 自适应 | 当请求需要时 | 当结果需要时，适用于所有支持自适应思考的模型 |
| 扩展（已弃用） | 始终 | 仅在使用 beta 时。请参阅扩展思考参考中的[按模型划分的交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/reference#interleaving-by-model)。 |
| `"between_tools"` | 无推理 | 无推理。返回的进度更新包含文本。 |
| `"disabled"` | 无 | 无 |

* [交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/interleaved)会改变思考块出现的位置。无论是否使用它，Claude 都可以链式调用工具。

* 交错思考涵盖客户端工具和[服务器工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/server-tools)。使用服务器工具时，一个响应可以在其调用之间包含思考块。

* 在以下模型上，工具调用之间的推理始终出现在思考块中：

  * Claude Fable 5.2、Claude Fable 5.1 和 Claude Fable 5
  * Claude Mythos 5.2、Claude Mythos 5.1、Claude Mythos 5 和 Claude Mythos Preview
  * Claude Opus 5.6、Claude Opus 5.5、Claude Opus 5、Claude Opus 4.8 和 Claude Opus 4.7
  * Claude Sonnet 5.6 和 Claude Sonnet 5.5

* Claude 在调用前的说明是一个 `text` 块，或者在某些模型上，是 `thinking` 块中的[进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates/reference)。

* 用户输入后的第一个请求通常包含大部分推理。仅处理工具结果的请求可能在任何 effort 级别下跳过思考，包括 `xhigh` 和 `max`。

## 循环中的限制和成本

* `max_tokens` 适用于每个请求，因此它不会限制整个轮次。[任务预算](https://platform.claude.com/docs/zh-CN/build-with-claude/task-budgets)为 Claude 提供该轮次的目标。
* 在所有模型上，该轮次中较早请求的思考都会保留在上下文中，并按输入计费。
* 思考块会与其后的工具结果一起缓存。思考上下文与缓存页面中的[提示缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/context-and-caching#prompt-caching)介绍了相关规则。

## 更多关于思考的内容

<CardGroup cols={2}>
  <Card title="思考" icon="brain" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking">
    让 Claude 在回答之前对问题进行推理，并选择您能看到多少推理内容。
  </Card>

  <Card title="定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/pricing">
    思考令牌如何计费、响应在何处报告它们，以及如何限制思考的成本。
  </Card>

  <Card title="故障排查" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting">
    修复空的或缺失的思考块、被截断的答案、丢失的缓存命中，以及与思考块相关的错误。
  </Card>

  <Card title="常见问题" icon="help" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/faq">
    关于思考显示什么、成本多少以及需要存储和发回什么的简短解答。
  </Card>
</CardGroup>

## 更多参考

<CardGroup cols={2}>
  <Card title="思考配置" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration">
    `thinking` 字段、每个模型对每个值的处理方式、显示默认值，以及使用思考时适用的限制。
  </Card>

  <Card title="思考块" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks">
    响应中的思考块和已隐去的思考块、它们的摘要和签名、它们如何流式传输，以及如何将它们发回。
  </Card>

  <Card title="思考上下文与缓存" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/context-and-caching">
    每个模型保留哪些较早的思考块、思考如何计入上下文窗口，以及什么会使提示缓存失效。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="流式传输思考摘要" icon="lightbulb" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/streaming-thinking-summaries">
    在 Claude 的思考摘要到达时显示它，然后显示答案。
  </Card>

  <Card title="构建跨工具调用进行思考的智能体" icon="graduation-cap" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/think-with-tools-across-turns">
    构建一个小型库存智能体，它在工具调用之间进行推理，并将其推理从一个轮次保留到下一个轮次。
  </Card>
</CardGroup>
