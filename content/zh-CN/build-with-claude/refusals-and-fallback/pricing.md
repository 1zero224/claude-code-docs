---
title: 拒绝与回退定价
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/pricing
description: 哪些拒绝会计费，以及在另一个模型上重试会增加哪些费用。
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

## 费率

拒绝与回退本身不单独收费。计费的拒绝与任何其他请求的费用相同，按运行该请求的模型的[模型价格](https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing)计算。这些规则适用于所有平台。

| 拒绝 | 是否计费 |
| ----- | ----- |
| 在响应中途发生，任何类别 | 是：输入，以及拒绝之前的输出 |
| 在任何输出之前发生，类别为 `bio`、`frontier_llm` 或 `reasoning_extraction` | 是 |
| 在任何输出之前发生，类别为 `cyber`、`cryptanalysis` 或 `general_harms` | 否 |
| 在任何输出之前发生，类别为 `null` | 否 |

计费的类别可能会发生变化。[拒绝类别](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories)介绍了每个类别。

## 用量如何计算

无论是否计费，拒绝都会在 `usage` 中报告其令牌数，且没有任何字段说明适用哪种情况。请根据 `stop_details.category` 以及模型是否产生了输出来判断。

在另一个模型上重试是一笔单独的费用，按该模型的价格计算。它会叠加在拒绝的任何费用之上。提示缓存属于单个模型，因此重试会将对话写入回退模型的缓存。[回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit)会将已缓存的部分改按读取价格计费。[服务器端回退定价](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/pricing)展示了单个响应如何报告每次尝试。

## 计算示例

假设 Claude Opus 5.5 拒绝了一个包含 20,000 个未缓存输入令牌的请求，随后 Claude Opus 4.8 用 1,000 个令牌作出了回答。假设输入在两个模型上的令牌数相同。价格以美元计。

| 费用 | 在任何输出之前，不计费 | 在任何输出之前，计费 |
| ----- | ----- | ----- |
| 拒绝：20,000 个输入令牌，每百万 $4 | $0 | $0.08 |
| 重试：20,000 个输入令牌，每百万 $5 | $0.10 | $0.10 |
| 重试：1,000 个输出令牌，每百万 $25 | $0.025 | $0.025 |
| 合计 | $0.125 | $0.205 |

## 控制支出

* **继续使用回退模型：**&#x53D1;生回退后，将对话的后续轮次发送给作出回答的模型。这样可以省去一次很可能再次被拒绝的尝试，代价是在这些轮次中放弃第一个模型。
* **兑换回退抵扣：**&#x7F16;写重试时，发送拒绝中的令牌。服务器端和客户端回退会自动为您应用抵扣额度。
* **修改要求推理过程的提示：**`reasoning_extraction` 拒绝每次都会计费，而换用另一个模型并不能解决问题。[推理提取](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction)列出了可以改为请求的内容。

## 关于拒绝与回退的更多内容

<CardGroup cols={2}>
  <Card title="拒绝与回退" icon="shield" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback">
    被拒绝的请求是什么样子，以及如何从另一个模型获得回答。
  </Card>

  <Card title="拒绝与回退故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/troubleshooting">
    针对空响应、重复拒绝以及未经任何回退重试的拒绝的解决方法。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="拒绝响应" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/responses">
    拒绝的字段、拒绝何时出现，以及它在批处理、线程、压缩和 Managed Agents 中如何呈现。
  </Card>

  <Card title="拒绝类别" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories">
    拒绝类别的每个值涵盖什么内容、哪些模型会返回它，以及如何处理它。
  </Card>

  <Card title="回退模型" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models">
    哪些模型可以接管被拒绝的请求，以及接管时需要在请求中更改哪些内容。
  </Card>

  <Card title="快速模式下的回退" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fast-mode">
    回退尝试以何种速度运行，以及每种回退方式需要设置什么。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="在另一个模型上重试被拒绝的请求" icon="arrows-clockwise" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model">
    在您自己的代码中检测拒绝，将请求发送到第二个模型，并在该模型上继续对话。
  </Card>
</CardGroup>
