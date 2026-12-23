---
title: 各推理提供商的功能支持
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/inference-provider/feature-support
description: 查看在自托管 Claude Managed Agents 中，哪些推理提供商支持 Web 工具、推理区域、模型回退和快速模式。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

自托管 Claude Managed Agents 的某些功能取决于响应您服务器模型调用的[推理提供商](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/inference-provider)。在选择或切换提供商之前，请先检查这些功能，因为缺少某项功能并不总是会导致错误。

本页按提供商的 `inference.provider` 值来命名它们：`anthropic`（Claude API）、`bedrock`、`vertex`、`foundry` 或 `gateway`（您自己的模型网关，它还有一个 [`format` 设置](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#model-gateway)）。支持情况还可能因模型和区域而异，因此也请查阅您的提供商的文档。

## Web 工具

在您[开启 Web 工具](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/web-tools#turn-on-web-tools)之后，每个工具可在以下提供商中使用：

| 工具 | 支持的提供商 |
| ----- | ----- |
| `web_search` | `anthropic`、`vertex`、`foundry`，以及使用 `anthropic-messages` 格式的 `gateway` |
| `web_fetch` | `anthropic`、`foundry`，以及使用 `anthropic-messages` 格式的 `gateway` |

使用任何其他提供商或格式时，智能体将在没有该工具的情况下运行。您不会收到错误，且智能体的定义中仍会列出该工具。要为这些智能体提供 Web 访问能力，请使用[自定义工具](https://platform.claude.com/docs/zh-CN/managed-agents/tools#custom-tools)或 [MCP 服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/mcp-servers)。

## 推理区域

使用 `anthropic` 时，智能体可以通过设置 `inference_geo` (java, php: `inferenceGeo`; csharp, go: `InferenceGeo`) 来[固定推理运行的区域](https://platform.claude.com/docs/zh-CN/managed-agents/agent-setup#pin-the-inference-geo)。使用任何其他提供商时，您的服务器会拒绝设置了该字段的请求。

<Warning>
  在从 `anthropic` 切换之前，请检查新的提供商是否在您的智能体所固定的区域中运行。现有智能体会继续运行并仍显示其区域，但您的服务器会在不发出警告的情况下忽略该区域。
</Warning>

## 模型回退

使用 `anthropic` 时，当安全分类器拒绝某个请求时，可以由另一个 Claude 模型来响应该请求。默认情况下，您的服务器会请求这种[服务器端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback)，但固定了区域的智能体除外。回退模型由 Anthropic 选择，其能力可能不如智能体自身的模型。

没有任何事件会报告回退。如果最新回复是由回退模型编写的，检索会话时将显示该模型的 ID，而不是智能体自身模型的 ID。

要仅允许您的智能体所指定的模型，请将 `inference.model_fallback` 设置为 `false` 并[应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。这样，被拒绝的请求将以拒绝结束该轮次，与其他所有提供商的行为相同。在切换提供商之前请移除该设置，因为只有 `anthropic` 接受它。

## 快速模式

智能体通过将 `speed` (csharp, go: `Speed`) 设置为 `"fast"` 来请求[快速模式](https://platform.claude.com/docs/zh-CN/build-with-claude/fast-mode)。除非以下两个条件都成立，否则请不要设置该字段：

* **您的服务器接受该模型的快速模式：** 否则，保存智能体时会失败并返回 `fast speed not supported for model`。如果您的服务器不再接受快速模式（例如在切换提供商之后），现有智能体将以标准速度运行，且不会报错。
* **您的提供商以快速模式提供该模型：** 否则，您可以保存智能体，但其轮次可能会失败。

### 接受快速模式的模型

使用 `anthropic` 或采用 `anthropic-messages` 格式的模型网关时，您的服务器默认接受以下模型的快速模式：

* Claude Fable 5.2
* Claude Opus 5.5
* Claude Opus 5

Claude Opus 4.6 也接受该设置，但会[以标准速度运行](https://platform.claude.com/docs/zh-CN/build-with-claude/fast-mode#checking-which-speed-was-used)。与 Claude API 一样，您的服务器会拒绝 Claude Opus 4.8 的该设置。

使用 `bedrock` 或采用任何其他格式的模型网关时，快速模式默认关闭。如果您的提供商为某个模型提供快速模式，请在该[模型的条目](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#model-entries)中将 `fast_supported` 设置为 `true`。`vertex` 不支持快速模式。

### Microsoft Foundry 上的快速模式

使用 `foundry` 时，快速模式是一个单独的模型。对该模型的每个请求都以快速模式运行，且费用高于标准价格。请勿在标准的 `claude-opus-5-5` 模型上设置 `fast_supported`，否则请求快速模式的智能体的每个轮次都会失败。

要以快速模式运行 Claude Opus 5.5，请按照以下步骤操作：

1. 在 Microsoft Foundry 中，部署 `claude-opus-5-5-fast` 模型，并以该名称作为部署名称。

2. 将该模型的 ID 添加到您的[设置文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#where-settings-go)中，并[应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)：

   ```yaml
   models:
     settings:
       claude-opus-5-5-fast: {}
   ```

3. 将每个智能体的模型设置为 `claude-opus-5-5-fast`，并省略 `speed` (csharp, go: `Speed`)。

## 其他功能

自定义工具、MCP 工具以及由您的 worker 运行的工具在所有提供商中均可用。

[异步工具](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools)可在 `anthropic`、`bedrock`、`vertex` 和 `foundry` 中使用。使用 `gateway` 或在 AWS GovCloud 中时，请在创建会话时省略 `async_tools` (java, php: `asyncTools`; csharp, go: `AsyncTools`)。

如果您计划使用风险检测，请对照[风险检测可用性详情](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/settings-and-limits#availability-details)检查您的提供商。

## 后续步骤

<CardGroup cols={2}>
  <Card title="推理提供商" icon="cloud" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/inference-provider">
    将您的服务器连接到云提供商或模型网关。
  </Card>
</CardGroup>
