---
title: 异步工具
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools
description: 在 Messages API 上立即应答耗时较长的工具调用，让 Claude 继续工作，并在工具结果就绪时再发送。
featureMetadata:
  status: stable
  zdr:
    eligibility: eligible
    note: Excludes [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). 不使用消息线程时，异步工具本身不会新增任何存储。在消息线程（不具备 ZDR 资格）上，线程自身的保留规则适用于整个对话，包括正在运行的调用。
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-opus-4-8
  supportedPlatforms:
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime):
      availability: stable
      note: Through InvokeModel only (not Converse). Not available in AWS GovCloud.
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

您的编码代理启动了一次耗时较长的测试运行，片刻之后，用户问了一个简单的问题。在测试完成之前，Claude 无法回答或做其他工作，因此用户只能盯着加载图标等上好几分钟。

借助 Messages API 上的 async tools（异步工具），您的应用程序可以立即应答耗时较长的调用，而 Claude 会继续工作。您在工具结果就绪时再发送它。在工具运行期间，Claude 可以调用您的其他工具、告诉用户当前进展，并回答用户的下一条消息。请参阅[向用户显示 Claude 的文本](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/manage-async-tool-calls#show-claudes-text-to-the-user)。

异步工具适用于需要数分钟的[自定义工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/define-tools)，例如测试运行、构建或在其他系统上运行的作业。如果不使用异步工具，在慢速工具返回之前，Claude 无法获得任何结果，即使是它同时调用的较快工具的结果也无法获得。对于几秒内就能返回的工具，普通结果更简单，因为稍后发送结果通常会额外花费一次请求和一次响应。

如需让 Anthropic 为您运行工具循环，请参阅 [Claude Managed Agents 中的异步工具](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools)。

在开始构建之前，请阅读[安全处理异步工具输出](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/handle-async-tool-output-safely)。如果某个工具会执行有风险的步骤（例如部署或支付），这一点尤为重要。

## 异步工具的工作原理

普通工具调用只获得一个结果，在该结果到达之前对话会停止。异步调用会获得多个结果，因此在工具运行期间对话可以继续进行。

![Claude 调用一个慢速工具，您的应用报告该工具正在运行，对话继续进行，直到结果到达。](https://platform.claude.com/docs/images/async-tool-call.svg)

A sequence between a slow tool, your app, and Claude, in this order. Claude calls the slow tool with a tool\_use block. Your app starts the work, which runs for minutes, and sends Claude a tool\_result block that says the call is still running. The conversation goes on: Claude can make other calls and reply to the user, and then it waits or ends its turn. When the tool returns its output, your app sends the outcome in another tool\_result block, and Claude answers.

当 Claude 在结果到达之前没有其他事情可做或可说时，它会调用[等待工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#declare-the-wait-tool)，该工具由您的应用程序声明并应答。Claude 也可以结束其轮次，例如为了回答用户。无论哪种方式，慢速工具的调用都会保持运行状态，直到其结果在之后的某条消息中到达。

在等待期间，API 不保持任何连接，不计算任何超时，也不报告哪些调用正在运行。它只从对话中读取调用的状态。由您的应用程序运行工作、跟踪运行中的调用、执行等待，并在每个结果就绪时发送它。

### 术语

结果在两方面有所不同：何时发送它们，以及它们是否结束调用。有关异步工具的页面使用以下术语：

* 调用的**首个结果**是紧跟在该调用之后的 `user` 消息中的结果。**后续结果**是同一调用的任何更晚的结果。
* **运行中结果**是 `status: "running"` 的 `tool_result` 块，它使调用保持打开状态。**最终结果**是任何其他 `tool_result` 块，它会结束调用。
* **异步调用**是首个结果为运行中结果的调用。在其最终结果进入 `messages` 之前，它一直处于**运行中**状态。
* **进度更新**是作为运行中结果的后续结果。

## 选择您的路径

* [使工具调用异步化](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async)：您已有工具循环，并希望某个慢速工具的调用以异步方式运行。
* [构建异步工具循环](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-loop)：您希望通过构建一个完整的程序来学习。
* [安全处理异步工具输出](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/handle-async-tool-output-safely)：您的工具会返回来自您无法控制的来源的文本，或者会执行有风险的步骤。
* [管理异步工具调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/manage-async-tool-calls)：您的循环已能正常工作，您希望发送进度更新、向用户显示 Claude 的文本，或提前结束调用。
* [异步工具与其他功能](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features)：您使用了其他功能（例如提示缓存、压缩或消息线程），并希望了解它如何与异步工具配合使用。
* [异步工具错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-errors)：使用异步工具的请求返回了 400 错误。

## 可用性

异步工具在部分模型上可用，并具备零数据保留资格。

### API 支持

#### [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages)

* 可用性：可用
* 用法：使用 `status` 为 `"running"` 的 `tool_result` 块回复工具调用，并在 `tools` 中声明等待工具。

| 状态 | 云平台 | 模型 |
| ----- | ----- | ----- |
| 可用 | Claude API, [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed), [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed), [Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry) | [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/zh-CN/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/zh-CN/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/zh-CN/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/zh-CN/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/zh-CN/models/mythos-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/zh-CN/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/zh-CN/models/opus-4-8/overview) |
| 可用 | [Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock) | [Claude Fable 5.1](https://platform.claude.com/docs/zh-CN/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/zh-CN/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/zh-CN/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/zh-CN/models/mythos-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/zh-CN/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/zh-CN/models/opus-4-8/overview) |
| 可用 | [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws) | [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/zh-CN/models/fable-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/zh-CN/models/fable-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/zh-CN/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/zh-CN/models/opus-4-8/overview) |
| 可用 | [Microsoft Foundry (hosted on Azure)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry) | [Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/zh-CN/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/zh-CN/models/opus-4-8/overview) |
| 可用<sup>1</sup> | [Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy) | [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/zh-CN/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/zh-CN/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/zh-CN/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/zh-CN/models/fable-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/zh-CN/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/zh-CN/models/opus-4-8/overview) |

1. Through InvokeModel only (not Converse). Not available in AWS GovCloud.

在 Claude API 上，如需在发送请求之前通过代码检查某个模型，请从 Models API 读取其 `capabilities.async_tools.supported` 值。[使用 Models API](https://platform.claude.com/docs/zh-CN/models/overview#using-the-models-api) 介绍了该字段。

### 数据处理

[数据处理概览](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#feature-eligibility)

| 项目 | 零数据保留 | HIPAA |
| ----- | ----- | ----- |
| 状态 | 具备资格（不包括 [涵盖的模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)） | 不具备资格 |
| 详细信息 | 不使用消息线程时，异步工具本身不会新增任何存储。在消息线程（不具备 ZDR 资格）上，线程自身的保留规则适用于整个对话，包括正在运行的调用。 | — |

适用的端点：

* `/v1/messages` 使用等待工具或 `status: "running"` 工具结果
