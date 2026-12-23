---
title: 拒绝与回退故障排除
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/troubleshooting
description: 针对空响应、重复拒绝以及未被任何回退重试的拒绝的修复方法。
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

## 响应为空，且未引发任何错误

在读取 `content` 之前，先检查 `stop_reason` 是否为 `refusal`。拒绝是一个 200 响应，在任何输出之前发生的拒绝会带有一个空的 `content` 数组。

## 一个无害的请求被拒绝了

在另一个模型上重试该请求，可以使用 [服务器端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback)、[客户端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback)，或者您自己的代码，如 [在另一个模型上重试被拒绝的请求](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model) 中所示。安全、生命科学、机器学习和数学领域中的无害工作可能会落入某个 [拒绝类别](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories)。如果这阻碍了您组织的工作，[安全和生命科学工作](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#security-and-life-sciences-work) 提供了可申请项目的链接。对于数学，请参阅 [数学研究拒绝](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#math-research-refusals)。

## 对话的后续每一轮都被拒绝

移除被拒绝的那一轮，重新措辞，或者在回答了重试的模型上继续对话。仍然包含被拒绝轮次的对话会持续收到同一模型的拒绝。在消息线程中，请另开一个线程，如 [消息线程](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#after-a-refusal) 中所述。

## 请求因 `reasoning_extraction` 而被拒绝

移除要求 Claude 将其推理过程放入响应中的指令，改为读取[思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking) 摘要。检查系统提示、Skills、工具描述、输出 schema 和示例。[推理提取](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction) 列出了会导致此类别的措辞。

## `category` 和 `explanation` 为 `null`

根据 `stop_reason` 进行分支处理，并显示您自己的消息。无法映射到任何已命名类别的拒绝在这两个字段中都为 `null`，重试也不会改变这一点。

## 已设置回退，但仍然返回了拒绝

在响应中找出原因，然后在类别允许的情况下自行在另一个模型上重试。可能的原因如下，按常见程度排列：

* **所有模型都拒绝了：** 响应是最后一个模型的拒绝，`model` 会标明该模型。
* **没有回退模型支持该类别：** 当服务器端回退设置为 `"default"` 时，某些类别没有推荐的模型。在 Claude Opus 5.6 和 Claude Sonnet 5.6 上，即使您指定了回退模型，服务器端回退也从不重试 `general_harms` 或 `reasoning_extraction` 拒绝。
* **回退模型无法运行：** 当回退模型受到速率限制或过载时，`stop_details.recommended_model` 会标明该模型。[不运行回退的情况](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses#when-no-fallback-runs) 列出了其他情况。
* **请求跳过了回退：** 重试处理程序、后台 worker 或子代理在没有回退的情况下发送了该请求。客户端中间件仅处理对 beta Messages 方法的调用。

## 批处理结果未显示错误，但部分结果没有答案

检查每个成功结果上的 `stop_reason`。被拒绝的批处理请求的结果类型为 `succeeded`。[重试被拒绝的批处理请求](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/retrying-refused-batch-requests) 展示了如何收集并重新发送这些请求。

## 调试技巧

* **记录类别：** 为每次拒绝记录 `stop_details.category` (java, php: `stopDetails.category`; csharp, go: `StopDetails.Category`) 和 `model`，以了解哪些提示和模型会产生拒绝。
* **读取追踪：** 使用 [API 追踪](https://platform.claude.com/docs/zh-CN/manage-claude/opentelemetry/api) 时，请求的 span 中包含拒绝类别以及处理该请求的模型。
* **寻求帮助：** 如果重新措辞的请求仍被拒绝，请 [联系支持团队](https://support.claude.com/en/articles/9015913-how-to-get-support) 并附上 [请求 ID](https://platform.claude.com/docs/zh-CN/api/errors#request-id)。

## 更多关于拒绝与回退的内容

<CardGroup cols={2}>
  <Card title="拒绝与回退" icon="shield" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback">
    被拒绝的请求是什么样子，以及如何从另一个模型获得答案。
  </Card>

  <Card title="拒绝与回退定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/pricing">
    哪些拒绝会被计费，以及在另一个模型上重试会增加哪些费用。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="拒绝响应" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/responses">
    拒绝的字段、拒绝何时出现，以及它在批处理、线程、压缩和 Managed Agents 中的呈现方式。
  </Card>

  <Card title="拒绝类别" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories">
    拒绝类别的每个值涵盖的内容、哪些模型会返回它，以及如何处理它。
  </Card>

  <Card title="回退模型" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models">
    哪些模型可以接管被拒绝的请求，以及接管时需要在请求中更改什么。
  </Card>

  <Card title="快速模式下的回退" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fast-mode">
    回退尝试以何种速度运行，以及针对每种回退方式应设置什么。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="在另一个模型上重试被拒绝的请求" icon="arrows-clockwise" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model">
    在您自己的代码中检测拒绝，将请求发送到第二个模型，并在该模型上继续对话。
  </Card>
</CardGroup>
