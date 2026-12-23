---
title: 思考定价
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/pricing
description: 思考令牌如何计费、响应在何处报告它们，以及如何限制思考的成本。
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

## 费率

思考没有单独的价格。Claude 用于思考的令牌按输出令牌计费，无论响应是否显示它们。保留在上下文中的早期轮次的思考块按输入令牌计费。编写思考摘要不收费。

有关每个模型的令牌价格，请参阅[定价](https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing)。

## 用量的计算方式

`usage.output_tokens` 是响应的计费数值。它包含完整的思考，因此与您能看到的文本不一致。`usage.output_tokens_details.thinking_tokens` 是该总数中用于思考的部分。

```json Response
{
  "usage": {
    "input_tokens": 64,
    "output_tokens": 505,
    "output_tokens_details": {
      "thinking_tokens": 163
    }
  }
}
```

* **显示：** 每个 `display` 值的账单都相同。隐藏文本不会降低费用。
* **早期轮次：** 保留在上下文中的思考块按完整思考的长度计为输入，而不是按其摘要的长度。"思考上下文与缓存"中的[各模型保留的块](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/context-and-caching#blocks-kept-by-model)列出了哪些模型会保留它们。
* **被丢弃的块：** API 剥离或丢弃的块不计费。
* **系统提示：** 在思考处于活动状态时，API 会添加一个支持思考的系统提示。
* **流式传输：** `output_tokens_details` 仅在最终的 `message_delta` 事件中到达。
* **其他模型调用：** 这两个计数都不包括压缩摘要、Advisor 调用以及回退之前的尝试。这些是 `usage.iterations` 中的条目，它们没有自己的思考计数。请参阅[统计压缩用量](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-on-demand#understanding-usage)、[Advisor 工具的用量和计费](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/advisor-tool#usage-and-billing)以及[服务器端回退定价](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/pricing)。
* **进度更新：** [进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates)按其完整长度计入 `output_tokens`，且不属于 `thinking_tokens`。

## 计算示例

假设 Claude Opus 5.5 收到一个 2,000 令牌的提示，思考了 3,000 个令牌，并写出了一个 500 令牌的回答。其美元费率为每百万输入令牌 $4，每百万输出令牌 $20。

| 部分 | 令牌数 | 计费类型 | 成本（美元） |
| ----- | ----- | ----- | ----- |
| 提示 | 2,000 | 输入 | $0.008 |
| 思考 | 3,000 | 输出 | $0.06 |
| 回答 | 500 | 输出 | $0.01 |

思考是这笔账单中最大的部分。在下一轮中，这 3,000 个令牌会与提示和回答一起作为输入再次计入。

## 控制支出

* **降低 effort：** 在较低的 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 级别下，Claude 思考的频率更低、时间更短。困难任务可能会降低质量，因此请在您自己的提示上比较各个级别。
* **缓存对话：** [提示缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching)按缓存读取费率对早期轮次（包括思考）计费。请保持思考设置不变，以便缓存持续命中。
* **清除早期思考：** [思考块清除](https://platform.claude.com/docs/zh-CN/build-with-claude/context-editing#thinking-block-clearing)会移除早期轮次中的块。Claude 会失去这些推理，并且缓存会从第一个被清除的块开始未命中。
* **为每个请求设置上限：** `max_tokens` 是思考和文本合计的硬性限制。限制过低会截断回答，并且工具循环中的每个请求都有自己的限制。
* **为整个任务控制节奏：** [任务预算](https://platform.claude.com/docs/zh-CN/build-with-claude/task-budgets)告诉 Claude 一个智能体循环有多少令牌。它是一个目标，而不是上限。

## 更多关于思考的内容

<CardGroup cols={2}>
  <Card title="思考" icon="brain" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking">
    让 Claude 在回答之前对问题进行推理，并选择您能看到多少推理内容。
  </Card>

  <Card title="故障排查" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting">
    修复空的或缺失的思考块、被截断的回答、丢失的缓存命中，以及与思考块相关的错误。
  </Card>

  <Card title="常见问题" icon="help" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/faq">
    关于思考显示什么、成本多少以及需要存储和回传什么的简短解答。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="思考配置" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration">
    `thinking` 字段、每个模型对每个值的处理方式、显示默认值，以及使用思考时适用的限制。
  </Card>

  <Card title="思考块" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks">
    响应中的思考块和已隐去的思考块、它们的摘要和签名、它们如何流式传输，以及如何将它们回传。
  </Card>

  <Card title="思考与工具使用" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/tool-use">
    思考在工具循环中如何工作，包括需要回传的块、轮次中的更改、工具选择以及思考出现的位置。
  </Card>

  <Card title="思考上下文与缓存" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/context-and-caching">
    每个模型保留哪些早期思考块、思考如何计入上下文窗口，以及哪些情况会使提示缓存失效。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="流式传输思考摘要" icon="lightbulb" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/streaming-thinking-summaries">
    在 Claude 的思考摘要到达时显示它，然后显示回答。
  </Card>

  <Card title="构建跨工具调用进行思考的智能体" icon="graduation-cap" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/think-with-tools-across-turns">
    构建一个小型库存智能体，它在工具调用之间进行推理，并将推理从一轮保留到下一轮。
  </Card>
</CardGroup>
