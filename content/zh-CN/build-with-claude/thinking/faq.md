---
title: 思考常见问题
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/faq
description: 简要解答思考会显示什么、需要多少成本，以及需要存储和回传哪些内容。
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

## thinking 块中的文本是 Claude 实际的思考内容吗？

不是，它是一份摘要。摘要由另一个模型根据 Claude 的完整思考内容撰写，并保留了关键思路。没有任何 `display` 值会返回原始思考内容。在极少数需要原始思考内容的情况下，请[联系 Anthropic 销售团队](mailto:sales@anthropic.com)。

## 隐藏思考内容会让响应更便宜或更快吗？

在流式传输中会更快，但不会更便宜。无论使用哪个 `display` 值，您都需要为完整的思考内容付费。使用 `"omitted"` 时，API 不会在流式传输的答案之前发送思考文本，因此答案可以更早开始输出。

## Claude 会在每个请求中都进行思考吗？

不会。使用[自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive)时，Claude 会针对每个请求决定是否进行思考。同一对话中可能有些轮次进行了思考，有些则没有。在 `high` 及更高的 effort 级别下，Claude Fable 5.2 几乎在每次回复前都会进行思考。

## 思考会让每个答案都更好吗？

不会。当答案依赖于多个步骤时，思考的帮助最大，例如数学、编程、分析和智能体工作。对于查询或简短标签，思考的收益很小，Claude 对这类任务也只会进行少量思考。思考不会为 Claude 增加它本身不具备的事实知识。

## 我还需要要求 Claude 逐步思考吗？

不需要。一开始不要加这条指令，因为思考已经完成了这项工作。如果答案不够深入，请先提高 [effort（努力程度）](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)。然后，[通过提示引导思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive#steer-thinking-from-the-prompt)。

## 我必须存储 thinking 块并将其回传吗？

在工具循环中是必须的。在其他轮次中，建议这样做，因为会保留早期块的模型会利用这些推理内容。有关规则，请参阅"思考块"中的[发送回思考块](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#send-thinking-blocks-back)。

## 我可以将 thinking 块发送到另一个模型或平台吗？

可以，请原样发送。API 会丢弃模型无法读取的块，并且不会对其计费。[切换模型再切换回来](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking#switching-models)说明了哪些切换会保留推理内容。

## 思考与 effort 有何不同？

思考是 Claude 在回答之前所做的工作。[Effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 设置 Claude 在整个响应上花费的令牌数量，其中包括思考的频率和深度。`adaptive` 是一种思考类型，而不是 effort 级别。

## 更多关于思考的内容

<CardGroup cols={2}>
  <Card title="思考" icon="brain" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking">
    让 Claude 在回答之前对问题进行推理，并选择您能看到多少推理内容。
  </Card>

  <Card title="定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/pricing">
    思考令牌如何计费、响应在何处报告它们，以及如何限制思考的成本。
  </Card>

  <Card title="故障排查" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting">
    修复空的或缺失的 thinking 块、被截断的答案、丢失的缓存命中，以及与 thinking 块相关的错误。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="思考配置" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration">
    `thinking` 字段、每个模型对每个值的处理方式、显示默认值，以及使用思考时适用的限制。
  </Card>

  <Card title="思考块" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks">
    响应中的 thinking 块和 redacted thinking 块、它们的摘要和签名、它们如何流式传输，以及如何将它们回传。
  </Card>

  <Card title="思考与工具使用" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/tool-use">
    思考在工具循环中如何工作，包括需要回传的块、轮次中的变更、工具选择，以及思考出现的位置。
  </Card>

  <Card title="思考上下文与缓存" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/context-and-caching">
    每个模型会保留哪些早期 thinking 块、思考如何计入上下文窗口，以及哪些情况会使提示缓存失效。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="流式传输思考摘要" icon="lightbulb" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/streaming-thinking-summaries">
    在 Claude 的思考摘要到达时进行显示，然后显示答案。
  </Card>

  <Card title="构建跨工具调用进行思考的智能体" icon="graduation-cap" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/think-with-tools-across-turns">
    构建一个小型库存智能体，它在工具调用之间进行推理，并将推理内容从一个轮次保留到下一个轮次。
  </Card>
</CardGroup>
