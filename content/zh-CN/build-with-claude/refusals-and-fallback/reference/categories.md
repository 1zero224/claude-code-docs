---
title: 拒绝类别
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories
description: 拒绝类别的每个值涵盖哪些内容、哪些模型会返回它，以及如何处理。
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

## 值

(See `refusal_stop_details.category` on `messages` in [the API reference](https://platform.claude.com/docs/zh-CN/api/messages#refusal_stop_details.category).)

相同的值也会出现在 `fallback` 块的 `trigger.category` 中，以及 Managed Agents 空闲事件的 `stop_details.category` 中。未来可能会添加更多值。

## 按类别处理

| 类别 | 对于良性请求 |
| ----- | ----- |
| `cyber`、`cryptanalysis`、`bio`、`frontier_llm` | 在回退模型上重试 |
| `reasoning_extraction` | 修改提示。不推荐任何回退模型 |
| `null` | 在回退模型上重试并显示您自己的消息 |

回退模型有其自身的安全防护机制，也可能拒绝请求。使用 `fallbacks: "default"` 时，没有推荐模型的类别会保持拒绝状态，如[默认路由](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/requests#default-routing)中所述。在 Claude Opus 5.6 和 Claude Sonnet 5.6 上，即使您指定了回退模型，服务器端回退也绝不会重试 `general_harms` 或 `reasoning_extraction` 拒绝。[拒绝与回退定价](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/pricing#rates)列出了哪些类别会被计费。

## 各模型的类别

每个模型都有其自身的安全防护机制。请处理每一个值，包括您尚未从您的模型中见到的值。

| 模型 | 类别 |
| ----- | ----- |
| Claude Fable 5.2 | 全部六个 |
| Claude Opus 5.6 | `cyber`、`cryptanalysis`、`bio`、`frontier_llm` 和 `reasoning_extraction` 等 |
| Claude Opus 5.5 | `cyber`、`cryptanalysis`、`bio` 和 `reasoning_extraction` 等 |
| Claude Opus 5 | 少于 Claude Opus 5.5 |
| Claude Sonnet 5.6 | 全部六个 |
| Claude Sonnet 5.5、Claude Haiku 5.5 | 除 `cryptanalysis` 外的全部 |

Claude Opus 5.6 可能会拒绝一些 Claude Opus 5.5 会回答的生物学请求，并且会拒绝更多关于 LLM 开发特定方面（例如预训练研究）的请求。为 Claude Opus 5.6 编写提示中的[处理安全防护拒绝](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#safeguard-refusals)列出了这些领域。

Claude Sonnet 5.6 可能比 Claude Sonnet 5.5 拒绝更多生物学请求。

## 安全和生命科学工作

允许在源代码中查找漏洞，但不允许高风险的两用（dual-use）网络安全工作。您仍然可以提出日常健康和教育类问题，但在 Claude Opus 5.6 上，安全防护机制可能会标记无害的问题。如果拒绝阻碍了您组织的合法工作，请申请该类别对应的计划。

| 类别 | 计划 |
| ----- | ----- |
| `cyber` | [Cyber Verification Program](https://support.claude.com/en/articles/14604842) |
| `bio` | [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program) |

Life Sciences Verification Program 在[云平台](https://platform.claude.com/docs/zh-CN/api/overview#claude-api-vs-cloud-platforms)上不可用。

## 密码学研究

在 Claude Fable 5.2、Claude Mythos 5.2 和 Claude Opus 5.5 上，针对破解广泛使用的密码学的研究所产生的拒绝可能带有 `cryptanalysis` 类别。良性的数学和网络安全工作也可能触发它。该安全防护机制并非旨在拒绝在软件中使用密码学。Cyber Verification Program 不会解除这些拒绝。

Claude Opus 5.6 和 Claude Sonnet 5.6 也可能拒绝针对破解广泛使用的密码学的研究。Cyber Verification Program 不会解除这些拒绝。

## 数学研究拒绝

Claude Opus 5.6 和 Claude Sonnet 5.6 可能会拒绝密码学、数学和理论计算机科学领域中可能间接帮助破解已部署密码学的研究。这包括一些看似与密码学无关的良性研究。具体情况取决于领域：

* **经常被拒绝：**&#x5BC6;码学、数论、复杂性理论和量子算法方面的研究
* **有时被拒绝：**&#x4EE3;数几何和组合数学等领域的研究，以及可能其他现代密码学所依赖的领域
* **应照常工作：**&#x6570;学课程作业、应用数学和常规密码学工程

数学研究拒绝带有 `cryptanalysis` 类别。您可以[在另一个模型上重试它们](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback#picking-a-fallback-approach)。Claude Opus 5.5 和 Claude Sonnet 5.5 对此类研究的拒绝较少。使用 [`fallbacks: "default"`](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/requests#default-routing) 时，该类别会从 Claude Opus 5.6 路由到 Claude Opus 5.5，从 Claude Sonnet 5.6 路由到 Claude Sonnet 5.5。

## 推理提取

`reasoning_extraction` 拒绝通常来自要求 Claude 将其思考或推理逐字或以固定格式放入输出中的提示：

* Claude 在回答之前填写的 `<thinking>`、`<reasoning>` 或草稿区部分
* JSON 输出或工具输入中的 `reasoning`、`thinking` 或 `trace` 字段
* Claude 的私人笔记，或其推理的运行日志
* 要求逐字或完整提供的推理

这些措辞可能出现在系统提示、Skill 或工具描述中。较早的助手轮次以及在标签中展示推理的示例也可能触发它。

| 要获取 | 请要求 |
| ----- | ----- |
| Claude 给出某个答案的原因 | 简短的解释或结果背后的证据 |
| Claude 做了什么 | 其所执行操作的摘要 |
| 推理的视图 | 使用 `thinking: {"type": "adaptive", "display": "summarized"}` 的自适应思考，然后读取 [思考块](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks) |

以下模型可能会返回该类别：

* Claude Fable 5.2、Claude Fable 5.1 和 Claude Fable 5
* Claude Mythos 5.2、Claude Mythos 5.1 和 Claude Mythos 5
* Claude Opus 5.6、Claude Opus 5.5 和 Claude Opus 5
* Claude Sonnet 5.6 和 Claude Sonnet 5.5
* Claude Haiku 5.5

如果改写后的请求仍被拒绝，请[联系支持团队](https://support.claude.com/en/articles/9015913-how-to-get-support)并附上[请求 ID](https://platform.claude.com/docs/zh-CN/api/errors#request-id)。

## 更多关于拒绝与回退的内容

<CardGroup cols={2}>
  <Card title="拒绝与回退" icon="shield" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback">
    被拒绝的请求是什么样子，以及如何从另一个模型获取答案。
  </Card>

  <Card title="拒绝与回退定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/pricing">
    哪些拒绝会被计费，以及在另一个模型上重试会增加什么费用。
  </Card>

  <Card title="拒绝与回退故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/troubleshooting">
    针对空响应、重复拒绝以及未经任何回退重试的拒绝的修复方法。
  </Card>
</CardGroup>

## 更多参考

<CardGroup cols={2}>
  <Card title="拒绝响应" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/responses">
    拒绝的字段、何时到达，以及它在批处理、线程、压缩和 Managed Agents 中如何显示。
  </Card>

  <Card title="回退模型" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models">
    哪些模型可以接管被拒绝的请求，以及接管时需要在请求中更改什么。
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
