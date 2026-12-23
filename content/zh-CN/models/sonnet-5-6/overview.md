---
title: Claude Sonnet 5.6
url: https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/overview
description: Claude Sonnet 5.6 概览：适用场景、各平台上的模型 ID、上下文窗口、输出限制、定价、可用性，以及使用它进行构建的指南和资源。
---

**Latest.** Released December 21, 2026.

The best combination of speed and intelligence

Model ID: `claude-sonnet-5-6`

Context window: 1M tokens · Max output: 128K tokens · Input pricing: $2 / MTok · Output pricing: $10 / MTok

[Announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) · [What’s new](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6) · [Migration guide](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide)

让 Claude 帮助您使用 Claude Sonnet 5.6 进行构建

迁移现有项目:

```text
/claude-api migrate 将此项目迁移到 claude-sonnet-5-6
```

检查会出现哪些问题:

```text
/claude-api 列出迁移到 claude-sonnet-5-6 时会出现的问题。不要编辑代码。
```

更新提示:

```text
/claude-api 为 claude-sonnet-5-6 更新此项目的提示。仅修复我确认的行为。
```

从头开始:

```text
/claude-api 构建一个使用 claude-sonnet-5-6 的小型应用
```

## 关于 Claude Sonnet 5.6

Claude Sonnet 5.6 专为范围明确的编码、智能体和企业工作负载而构建。典型用途包括错误修复、针对性代码生成、数据分析、内容创作、视觉理解以及 “agentic tool use”（智能体式工具使用）。“Adaptive thinking”（自适应思考）始终处于开启状态，您可以通过 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)（努力程度）控制其[思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)深度。

## 指南

<CardGroup cols={3}>
  <Card title="新功能" icon="sparkle" href="https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6">
    了解 Claude Sonnet 5.6 的功能和破坏性变更。
  </Card>

  <Card title="提示" icon="lightbulb" href="https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6">
    从 Claude Sonnet 5.6 获得最佳结果。
  </Card>

  <Card title="迁移" icon="arrows-left-right" href="https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide">
    将您的代码从早期模型迁移到 Claude Sonnet 5.6。
  </Card>
</CardGroup>

## 规格

### Model IDs

| Platform | Model ID |
| :---- | :---- |
| Claude API | `claude-sonnet-5-6` |
| [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy) | `global.anthropic.claude-sonnet-5-6` |
| [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed) | `claude-sonnet-5-6` |
| [Microsoft Foundry](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry) | `claude-sonnet-5-6` |
| [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws) | `claude-sonnet-5-6` |
| [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed) | `claude-sonnet-5-6` |

### Pricing

| Feature | Value |
| :---- | :---- |
| Input | $2 / MTok |
| Output | $10 / MTok |
| [5m cache write](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching) | $2.50 / MTok |
| [1h cache write](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching) | $4 / MTok |
| [Cache read](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching) | $0.10 / MTok |
| [Batch API](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing) | 50% discount on input and output |

[Full price list](https://platform.claude.com/docs/zh-CN/about-claude/pricing)

### Capabilities

| Feature | Value |
| :---- | :---- |
| [Context window](https://platform.claude.com/docs/zh-CN/build-with-claude/context-windows) | 1M tokens |
| Max output | 128K tokens |
| [Thinking](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking) | Adaptive (always on) |
| [Default effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) | `medium` |
| Comparative latency | Fast |
| Input → output | Text and images → text |
| Reliable knowledge cutoff | Oct 2026 |
| Training data cutoff | Oct 2026 |

### Availability

| Feature | Value |
| :---- | :---- |
| [Status](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations) | Active (latest) |
| Released | December 21, 2026 |
| Retirement | Not sooner than December 21, 2027 |
| Platforms | Claude API, [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry), [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws), [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed) |

## 比较模型

| Model | Context | Max output | Price / MTok | Latency | Thinking | Default effort | Knowledge cutoff |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview) | 1M | 128K | $8 / $40 | Moderate | Adaptive (always on) | `high` | Jun 2026 |
| [Claude Opus 5.6](https://platform.claude.com/docs/zh-CN/models/opus-5-6/overview) | 1M | 128K | $4 / $20 | Moderate | Adaptive (always on) | `medium` | Oct 2026 |
| **Claude Sonnet 5.6** (this model) | 1M | 128K | $2 / $10 | Fast | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview) | 1M | 128K | From $0.10 / $0.50 | Fastest | Adaptive | `medium` | Jun 2026 |

* **Context:** 1M tokens is roughly 555k words or 2.5M Unicode characters on the current tokenizer (introduced with Claude Opus 4.7); models before it fit about 750k words in 1M tokens. 200k tokens is roughly 150k words.
* **Max output:** Synchronous Messages API limit. On the Message Batches API, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, and Claude Sonnet 4.6 support up to 300k output tokens with the output-300k-2026-03-24 beta header.
* **Price / MTok:** Input / output, base price per million tokens. Batch API requests are 50% off; prompt caching reads cost 10% of the base input price (2.5% on Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, and Claude Mythos 5.1, 5% on Claude Opus 5.6, Claude Opus 5.5, Claude Sonnet 5.6, and Claude Sonnet 5.5). See Pricing for the full list.
* **Latency:** Comparative latency, relative to the current lineup, as published in the models overview. Actual latency depends on prompt length, output length, and thinking effort.
* **Thinking:** Adaptive thinking lets the model decide how much to think, steered by effort. Extended thinking is the manual budget\_tokens mode on earlier models.
* **Default effort:** The effort parameter’s default on the Claude API. Models without a value don’t support the parameter.
* **Knowledge cutoff:** Reliable knowledge cutoff: the date through which the model’s knowledge is most extensive and reliable.

## 参考

<CardGroup cols={3}>
  <Card title="请求要求" icon="check" href="https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#request-requirements">
    可能返回 400 错误的设置，例如强制工具使用、预填充和采样参数。
  </Card>

  <Card title="保留思考" icon="brain" href="https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking">
    为什么在回传思考块时编辑早期轮次可能会返回 400 错误。
  </Card>

  <Card title="系统提示" icon="text" href="https://platform.claude.com/docs/zh-CN/release-notes/system-prompts/claude-sonnet-5-6">
    Claude Sonnet 5.6 在 claude.ai 和 Claude 应用中使用的系统提示。
  </Card>

  <Card title="选择合适的模型" icon="compass" href="https://platform.claude.com/docs/zh-CN/about-claude/models/choosing-a-model">
    如何权衡能力、速度和成本。
  </Card>

  <Card title="模型 ID 和版本控制" icon="fingerprint" href="https://platform.claude.com/docs/zh-CN/about-claude/models/model-ids-and-versions">
    模型 ID、别名和固定快照的工作原理。
  </Card>

  <Card title="Models API" icon="code" href="https://platform.claude.com/docs/zh-CN/api/models/list">
    如何通过代码查询模型的限制和功能。
  </Card>
</CardGroup>

## 其他资源

<CardGroup cols={3}>
  <Card title="系统卡" icon="file" href="https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card">
    Claude Sonnet 5.6 的安全评估和部署决策。
  </Card>

  <Card title="发布公告" icon="rocket" href="https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6">
    anthropic.com 上的 Claude Sonnet 5.6 发布文章。
  </Card>
</CardGroup>
