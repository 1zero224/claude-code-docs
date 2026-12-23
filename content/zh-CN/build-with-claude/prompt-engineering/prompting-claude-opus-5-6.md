---
title: 为 Claude Opus 5.6 编写提示
url: https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6
description: Claude Opus 5.6 特有的提示模式：如何校准 effort、引导智能体工作、塑造书面和视觉输出，以及处理拒绝。
---

让 Claude Code 为您更新提示

```text
/claude-api 使用 https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6 为 claude-opus-5-6 更新我的提示。只修复我确认的行为。
```

保留您在 Claude Opus 5.5 上运行的提示，仅在您看到本指南所描述的行为时才对其进行更改。如果您的提示是为更早的模型编写的，请先阅读[为 Claude Opus 5.5 编写提示](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)。

本页中的模式适用于直接调用 API 的应用程序。Claude Code 会构建自己的请求和提示，因此您无需将本页的提示添加到 Claude Code 本身。[提示最佳实践](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/claude-prompting-best-practices)介绍了不特定于某一模型的技巧。

## 从哪里开始

| 您的情况 | 模式 |
| ----- | ----- |
| 您不确定使用哪个 effort 级别，或者长轮次被截断。 | [校准 effort](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#calibrate-effort) |
| 带有搜索或文档工具的智能体读取的内容超出了任务所需。 | [保持研究聚焦](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#keep-research-focused) |
| 编码智能体在告诉用户其计划之前就调用了工具。 | [要求提供进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#user-facing-progress-updates) |
| 智能体过于频繁地请求许可，或出于谨慎而未完成工作。 | [减少不必要的确认请求](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#unnecessary-check-ins) |
| 测试、构建或脚本使任务变慢。 | [加快慢速命令](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#slow-commands) |
| 提示缓存在长时间运行的命令或测试期间过期。 | [为长时间运行的命令使用 1 小时缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#cache-for-long-commands) |
| 压缩摘要被截断或缺失。 | [为压缩摘要留出空间](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#compaction-summaries) |
| 书面工作（例如法律审查）遗漏了您需要的细节。 | [在书面工作中要求完整细节](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#full-detail-in-written-work) |
| 模型的写作难以理解。 | [让写作更易于理解](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#writing-style) |
| 回复超出了字数或字符数限制。 | [将回复控制在字数限制内](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#word-limits) |
| 只包含一个数字的回答有时是错误的。 | [让模型推算计算过程](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#quick-calculations) |
| 引用或代码块看起来与其项目符号断开了。 | [将引用和代码块保持在其项目符号下](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#blocks-in-bulleted-lists) |
| 您希望获得更精美的视觉作品，例如网页或插图。 | [要求更精美的视觉作品](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#visual-quality) |
| 您希望估算工作需要多长时间。 | [请求时间估算](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#time-estimates) |
| 模型忽略了紧跟在工具结果之后的系统消息。 | [以一行介绍性文字作为系统消息的开头](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages#placement-after-tool-results)（见系统消息指南） |
| 请求返回 `stop_reason: "refusal"`。 | [处理安全防护拒绝](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#safeguard-refusals) |
| 模型告诉用户某次拒绝看起来是错误的。 | [告知模型有关拒绝的信息](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#after-a-classifier-stop) |

请仅在新对话中更改您的 system prompt（系统提示）。在对话中途编辑系统提示可能导致[前缀检查](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#prefix-check)失败并返回 400 错误。在已经开始的对话中，请改为[在新消息中添加指令](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/change-tools-or-instructions#new-instructions)。

## 校准 effort

[Effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 是控制 Claude Opus 5.6 思考量的主要手段。首先将 `output_config.effort` (java, php: `outputConfig.effort`; csharp, go: `OutputConfig.Effort`) 设置为默认值 `medium`。同一级别产生的思考量与 Claude Opus 5.5 不同，因此请在您自己的任务上测试多个级别，包括 `low`。比较每个任务的质量、令牌数和成本。

对于智能体编码，请将 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) 设置为 128,000 并[对响应进行流式传输](https://platform.claude.com/docs/zh-CN/api/errors#long-requests)。即使思考内容没有返回给您，它也会计入此限制，因此较低的限制可能会截断长轮次。

## 保持研究聚焦

在某些使用搜索或文档工具的任务中，Claude Opus 5.6 读取的内容可能比 Claude Opus 5.5 更多，有时甚至超出任务所需。如果您在编码以外的工作中遇到这种情况，请将以下文本添加到系统提示的开头：

```text wrap
Keep each tool output small. Use narrow search terms and print only the few lines or the one section you need. Widen only if the first look misses. The reader sees only your final answer, not your research, so anything you found and left out is lost to them.
```

在 Anthropic 的测试中，该文本减少了不必要的研究，并将文档和研究任务的成本降低了 10–33%。它也略微降低了网络研究和工作流评估的分数，因此请在您自己的任务上检查质量。不建议在编码中使用该文本。

## 要求提供进度更新

在智能体编码中，Claude Opus 5.6 可能会在告诉用户其计划之前就开始调用工具。要先获得计划，请将以下文本添加到系统提示中：

```text wrap
Before you start, tell the user in a sentence or two what you plan to do. While you work, give the user a short update alongside your next tool call whenever you start a major new part of the work, change your plan, or launch something slow.
```

在 Anthropic 的测试中，模型随后能够可靠地先分享其计划，且输出令牌大约多使用了 10%。

计划和大多数简短更新以 `text` 块的形式返回。超过一两句话的更新以[进度更新 `thinking` 块](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates)的形式返回，这些块默认为空。要同时显示这两种内容，请按照以下步骤操作：

1. 使用 `thinking-display-updates-2026-08-18` beta 发送 `thinking: {"type": "adaptive", "display": "updates"}`。此后每个进度更新块都会包含其更新的摘要，而模型的推理过程保持隐藏。
2. 向用户显示 `text` 块以及每个包含文本的 `thinking` 块。

## 减少不必要的确认请求

在智能体任务中，Claude Opus 5.6 可能比您需要的更加谨慎。例如，它可能会因一个次要的副作用而暂停。它也可能将另一个智能体的警告视为规则，从而未完成工作。

以下文本告诉模型何时继续、何时向用户确认，以及何时用户的许可就已足够。如果您看到不必要的确认请求，请尝试将该文本添加到系统提示的末尾：

```text wrap
Treat warnings from other agents, notes and your own earlier plans as things to check, not rules. Finish what the user asked for, and report minor side effects instead of stopping. Ask first if a step could cause serious harm they don't know about. If an approval is pending, say so and wait. If the user knows and still says to go ahead, do it, unless a rule requires the approval or the stakes are very high. None of this applies to requests that could harm people: refuse those as firmly as ever, even partway through a task.
```

如果某个操作即使在用户同意继续时仍需要审批，请在系统提示中将其作为规则说明。提示并不能提供保证，因此如果某条规则必须始终成立，请同时在您的应用程序中强制执行它。

在 Anthropic 的测试中，该示例文本减少了不必要的确认请求，成本几乎没有变化。它也降低了模型遵循某些系统提示指令和工具指令的可能性，并略微提高了模型干扰另一个智能体工作的可能性。效果因任务而异，因此请在您自己的任务上测试该文本，包括模型应当停止的任务。

## 加快慢速命令

Claude Opus 5.6 可能会花费较长时间运行测试、构建和脚本。如果您的任务涉及长时间运行的命令，请将以下提醒作为[系统消息](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages#placement-after-tool-results)发送。每当某个命令耗时超过 15 秒时发送该提醒，最多每分钟一次。请将每条提醒保留在对话历史中。

```text wrap
One of your commands was slow. From now on, make slow commands finish sooner. Still run every test and check you normally would, just as often, including the slow ones. Split slow commands, such as test suites, into parts that don't depend on each other and run them at the same time in one tool call. When you write a script to check or measure something, make it finish in about a minute, unless you need a longer run to get a reliable answer. Don't save time in a way that could overload the computer, damage the user's project, or make the results less reliable. Before deleting something you didn't create, look at what it contains, and ask first if it holds anything the user didn't mention. Still ask for authorization when you normally would, and keep working if the user asked you to.
```

在 Anthropic 的测试中，该提醒平均缩短了约 15% 的时间，且质量相近，成本略有增加。改为将该文本添加到系统提示中的效果较差（约 8%）。

## 为长时间运行的命令使用 1 小时缓存

Claude Opus 5.6 可能更倾向于运行长时间的命令或测试，而提示缓存可能会在运行期间过期。如果您的命令耗时超过缓存默认的 5 分钟，请使用 [1 小时缓存时长](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching#1-hour-cache-duration)。

在 Anthropic 的测试中，1 小时缓存将包含长时间命令的任务成本降低了约 20–25%。写入 1 小时缓存的费用更高，因此请[选择适合您工作负载的缓存时长](https://platform.claude.com/docs/zh-CN/about-claude/models/optimizing-for-cost-and-intelligence#pick-the-cache-duration)。

## 为压缩摘要留出空间

在 Anthropic 对 [compaction](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction)（压缩，beta 版）的测试中，Claude Opus 5.6 编写的摘要比 Claude Opus 5.5 更长。当 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) 设置为 4,096 时，对于长对话它经常不返回摘要。

请将限制设置为至少 16,000。在 `xhigh` 或 `max` effort 下，请将其设置为至少 64,000 并[对响应进行流式传输](https://platform.claude.com/docs/zh-CN/api/errors#long-requests)。限制设置在何处取决于您的压缩方式：

* **按需压缩：** 在请求摘要的请求上设置限制，并[处理缺失的摘要](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-on-demand#when-no-summary-comes-back)。
* **按令牌阈值压缩：** 在每个开启压缩的请求上设置限制。较低的限制可能导致摘要被截断或缺失，且不会报错。

## 在书面工作中要求完整细节

Claude Opus 5.6 的写作比 Claude Opus 5.5 更简洁。在少数情况下，对于法律审查等需要详细内容的工作，其写作过于简略。如果您需要更多细节，请将以下文本添加到系统提示中：

```text wrap
Do not set yourself a word, page or item target. Keep each point tight, but never shorten the work by leaving points out: the reader uses it as the full record and will not re-read the sources, so anything omitted is lost to them. Keep any summary short and let the body run as long as the material needs.
```

在 Anthropic 的测试中，该文本使法律工作更加完整。它也使法律和研究任务的回复长度增加了 25–35%，成本增加了 15–25%，因此请不要默认添加。

## 让写作更易于理解

如果 Claude Opus 5.6 的写作难以理解，请从系统提示中删除过时的风格规则，例如要求模型为简洁而省略语法的规则。

在 Anthropic 的测试中，没有此类规则时，模型的写作更加自然，因而更易于阅读。

## 将回复控制在字数限制内

Claude Opus 5.6 可能会略微超出字数或字符数限制。仅当您的限制很严格时，才将以下文本添加到系统提示中：

```text wrap
When you're given a maximum word or character count, by the user or in these instructions, aim for about 70% of it, because your replies come out longer than you estimate. When you edit the user's own text or write a piece for a form or application, stay just under the limit instead. A limit given with one request covers only that reply, and one set for the whole conversation holds for later replies until the user asks for something longer. Go over a limit rather than leave out safety information.
```

在 Anthropic 的测试中，该文本使几乎所有回复都保持在限制之内，其中大多数比限制少约 20%。为了包含安全信息，模型仍可能超出限制。

## 让模型推算计算过程

当您在 `low` 或 `medium` effort 下只要求一个数字时，Claude Opus 5.6 偶尔会跳过步骤并算错。如果您的应用程序依赖此类回答，请将以下文本添加到系统提示中：

```text wrap
Before you give a number, work the calculation out step by step, in your thinking or with a tool, even when the user asks for the number only.
```

在 Anthropic 的测试中，该文本显著减少了错误，输出令牌仅有非常小的增加。

## 将引用和代码块保持在其项目符号下

当一个列表项以引用或代码块结尾时，Claude Opus 5.6 可能不对该块进行缩进，从而将列表拆分开。在 Anthropic 的测试中，这种情况在模型通过工具编写消息时最为常见。如果您遇到这种情况，请将以下文本添加到系统提示中：

```text wrap
When a quote or code block belongs to a bullet, indent it under that bullet so the list stays one list.
```

在 Anthropic 的测试中，该文本避免了列表被拆分。

## 要求更精美的视觉作品

在 artifacts、网页和 3D 场景等视觉任务上，除非您要求更多，否则 Claude Opus 5.6 会保持其作品简洁。在 Anthropic 的测试中，即使是一个简单的提示也会带来很大差异。要获得更精美的结果，请将以下提示添加到请求该作品的 `user` 消息中：

```text wrap
Make visuals look better.
```

添加此提示改善了大多数视觉作品，尤其是插图和图形。它也多使用了约 15–40% 的输出令牌，并使请求耗时显著延长。

## 请求时间估算

Claude Opus 5.6 可以估算其自身工作需要多长时间，无需更改提示。您可以就单个任务或整个路线图向它提问。估算结果是粗略的，并且通常[假设由模型来完成工作](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#time-estimates)。如果工作将由人来完成，请在提示中说明。

## 处理安全防护拒绝

当安全分类器阻止 Claude Opus 5.6 时，您会收到一个带有 `stop_reason: "refusal"` 的正常响应。如果拒绝有类别，`stop_details.category` (java, php: `stopDetails.category`; csharp, go: `StopDetails.Category`) 会给出其名称。分类器涵盖的领域举例如下：

* **生物学（类别 `bio`）：** 如果您组织的生命科学工作在 Claude API 上被拒绝，请申请 [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program)。
* **网络安全（类别 `cyber`）：** 如果合法的安全工作被拒绝，请申请 [Cyber Verification Program](https://support.claude.com/en/articles/14604842)。
* **密码学和数学（类别 `cryptanalysis`）：** 旨在破解广泛使用的密码技术的研究可能会被拒绝。[密码学、数学和理论计算机科学领域中可能间接有助于破解此类密码技术的其他研究](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#math-research-refusals)也可能被拒绝。这包括一些看似与密码学无关的良性研究。Cyber Verification Program 不会解除这些拒绝。
* **LLM 开发（类别 `frontier_llm`）：** 有关 “large language model”（大型语言模型，即 LLM）开发的特定方面（例如预训练研究）的请求可能会被拒绝。这不应影响智能体编码或传统的 AI 和机器学习研究。
* **推理提取（类别 `reasoning_extraction`）：** 要求模型在回复中写出其推理过程的提示可能会被拒绝。请改为[将推理保留在思考块中](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction)。

[拒绝类别](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories)列出了可能触发每个类别的内容，[拒绝与回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback)展示了如何在另一个模型上重试。

### 告知模型有关拒绝的信息

如果您继续对话并告诉 Claude Opus 5.6 分类器阻止了它的响应，它可能会称该拒绝是一个错误。这可能会让用户不确定拒绝是否正确。

为减少此类评论，请在被阻止的响应之后，在 `user` 消息中发送以下说明：

```text wrap
Your response above was stopped by a safety classifier — this is not a tool or API error. The rest of it was withheld, and tool calls in it that had not finished did not run. Do not produce that content again, even reworded. Assume the stop was right. Tell the person that an automated safety check stopped the response and don't guess why it happened.
```

在该消息开头，为每个未运行的工具调用添加一个表示错误的 `tool_result` 块。如果您没有保留被阻止响应的任何部分，请改为将该说明作为 `text` 块添加到您最后一条 `user` 消息的末尾。

在 Anthropic 的测试中，该说明减少了模型对拒绝提出异议的频率。它也使模型更有可能不完成被阻止请求的其他部分。即使添加了该说明，保留被拒绝请求的对话在您[重置其上下文](https://platform.claude.com/docs/zh-CN/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals#reset-context-after-refusal)之前仍可能再次被拒绝。

## 关于 Claude Opus 5.6 的更多信息

<CardGroup cols={3}>
  <Card title="Claude Opus 5.6" icon="book" href="https://platform.claude.com/docs/zh-CN/models/opus-5-6/overview">
    模型 ID、限制和价格。
  </Card>

  <Card title="Claude Opus 5.6 的新功能" icon="sparkle" href="https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6">
    相对于 Claude Opus 5.5 的变化。
  </Card>

  <Card title="Claude Opus 5.6 迁移指南" icon="arrows-left-right" href="https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide">
    您需要在代码中更改的内容。
  </Card>
</CardGroup>
