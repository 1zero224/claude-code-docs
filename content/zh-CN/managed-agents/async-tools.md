---
title: Claude Managed Agents 中的异步工具
url: https://platform.claude.com/docs/zh-CN/managed-agents/async-tools
description: 让智能体在其工具调用运行期间继续工作并响应您的消息。
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
  zdr:
    eligibility: not-eligible
    note: 不具备 ZDR 资格，但 Legacy ZDR 下的自托管 Managed Agents 除外。会话是有状态的资源；对话记录会一直保留，直到您将其删除。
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
    Claude API: beta
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
---

假设您的智能体启动了一个需要数分钟的部署，而您希望它在此期间起草发布说明。默认情况下，在部署结束之前，智能体无法回答您或做任何其他事情。

使用 “async tools”（异步工具）后，智能体可以在其工具调用运行期间继续工作并响应您的消息。您需要在创建会话时为该会话启用异步工具。如果您的智能体的工具调用都很短，不使用异步工具的会话会更简单。如果您运行自己的工具循环，请改为参阅 [Messages API 上的异步工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools)。

您的客户端必须在每个等待您处理的工具调用的事件到达时回答该调用。您可能需要[更新现有客户端](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-run#update-an-existing-client)。在开始构建之前，请阅读[安全使用异步工具](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-safety)。如果某个工具会执行有风险的步骤（例如部署或付款），这一点尤为重要。

## 异步工具的工作原理

普通的工具调用会阻塞智能体，直到结果到达。使用异步工具时，改为由脚本等待结果，因此在工具运行期间对话可以继续进行。

![智能体启动一个调用慢速工具的脚本，并持续回答您的应用程序，直到该脚本给出输出。](https://platform.claude.com/docs/zh-CN/images/async-tools-session.svg)

一张时序图。您的应用程序向智能体交付一项任务。智能体启动一个脚本，该脚本调用一个运行数分钟的慢速工具。与此同时，对话继续进行：您的应用程序发送另一条消息，智能体进行回复。随后，工具将其结果返回给脚本，脚本将其输出交给智能体，智能体回答您的应用程序。

在启用了异步工具的会话中，智能体无法直接调用其内置工具、MCP 工具和自定义工具。它会编写调用这些工具的简短 **“scripts”（脚本）**，由 Anthropic 的服务器运行这些脚本。工具的结果会返回给发起调用的脚本，智能体则读取脚本的输出。对这三类工具的调用都可以在智能体继续工作期间运行。

智能体会一直等待，直到某个脚本产生输出、某个脚本结束，或者有消息到达。之后，它可以进行响应、启动更多脚本或再次等待。每个调用都保留其[时间限制](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#how-scripts-run)，作为 [MCP Tasks](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#mcp-tasks) 运行的调用除外。

运行的调用发出的事件类型与任何其他会话中相同，并且没有任何事件会显示脚本或其输出。事件的顺序会发生变化，因为来自智能体其他工作的事件可能出现在调用与其结果之间。

### 术语

异步工具相关页面使用以下术语来描述工作的状态：

* 当某个调用需要来自您的应用程序（或在[自托管沙箱](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes)中来自您的 worker）的确认或结果时，该调用处于**等待您处理**的状态。
* 调用在获得结果之前处于**打开**状态。
* 脚本会一直处于**打开**状态，直到服务器将其结束，或者其代码已完成且它的调用都不再处于打开状态。
* **停止**会使智能体停下，并且通常会让其脚本保持打开状态。预算、模型拒绝以及许多错误都会导致停止。

## 选择您的路径

* [运行使用异步工具的会话](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-run)：您想在新客户端或现有客户端中启用异步工具并回答工具调用。
* [为异步工具构建客户端](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-tutorial)：您想通过构建一个完整的程序来学习。
* [安全使用异步工具](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-safety)：您的智能体会执行有风险的步骤，或者您依赖审批。
* [管理使用异步工具的会话](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-manage)：您的客户端已能正常工作，您想在调用运行期间发送消息、提前结束工作或重新连接。
* [异步工具与其他会话功能](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features)：您使用了其他功能，例如子智能体、"outcomes"（结果）或计划部署。
* [异步工具的脚本和线程规则](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules)：您需要某条确切的规则，例如调用的时间限制、线程何时进入空闲状态，或智能体停止时脚本会发生什么。
* [使用异步工具的会话中的错误](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-errors)：某个请求失败，或会话报告了错误。

## 可用性

Claude Managed Agents 中的异步工具在部分模型上处于 beta 阶段。

### API 支持

#### [Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)

* 可用性：可用
* 用法：在创建会话时将 `async_tools` 设置为 `{"type": "enabled"}`。

| 状态 | 云平台 | 模型 |
| ----- | ----- | ----- |
| Beta | Claude API, [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed) | [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview), [Claude Mythos 5.2](https://platform.claude.com/docs/zh-CN/models/mythos-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/zh-CN/models/fable-5-1/overview), [Claude Mythos 5.1](https://platform.claude.com/docs/zh-CN/models/mythos-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/zh-CN/models/fable-5/overview), [Claude Mythos 5](https://platform.claude.com/docs/zh-CN/models/mythos-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/zh-CN/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/zh-CN/models/opus-4-8/overview) |
| Beta | [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws) | [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview), [Claude Fable 5.1](https://platform.claude.com/docs/zh-CN/models/fable-5-1/overview), [Claude Fable 5](https://platform.claude.com/docs/zh-CN/models/fable-5/overview), [Claude Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview), [Claude Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview), [Claude Sonnet 5](https://platform.claude.com/docs/zh-CN/models/sonnet-5/overview), [Claude Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview), [Claude Opus 4.8](https://platform.claude.com/docs/zh-CN/models/opus-4-8/overview) |

### 所需的 beta 请求头

[Beta 请求头概览](https://platform.claude.com/docs/zh-CN/api/beta-headers)

Beta 请求头让您可以在实验性功能和新模型能力成为标准 API 的一部分之前访问它们。

* `managed-agents-2026-04-01`

### 数据处理

[数据处理概览](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#feature-eligibility)

| 项目 | 零数据保留 | HIPAA |
| ----- | ----- | ----- |
| 状态 | 不具备资格 | 不具备资格 |
| 详细信息 | 不具备 ZDR 资格，但 Legacy ZDR 下的自托管 Managed Agents 除外。会话是有状态的资源；对话记录会一直保留，直到您将其删除。 [了解更多](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-data-and-access#how-long-data-is-kept) | 不具备 HIPAA 资格。适用于所有 Managed Agents 子功能。 |

适用的端点：

* `/v1/agents`
* `/v1/sessions`
* `/v1/environments`
