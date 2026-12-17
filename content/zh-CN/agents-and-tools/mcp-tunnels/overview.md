---
title: MCP 隧道
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/overview
description: 在 Claude Platform 或 Claude Enterprise 中使用您私有网络内的 MCP 服务器。
---

如果您希望 Claude 搜索内部知识库，但该知识库的 [Model Context Protocol (MCP)](https://modelcontextprotocol.io) 服务器是私有的，该怎么办？MCP 隧道为 Claude 提供了一条通往该服务器的路径。隧道的连接从您的网络内部发起，因此您的防火墙不需要入站规则。

## 何时使用 MCP 隧道

在以下情况下使用 MCP 隧道：

* 您需要 Claude 使用一个无法拥有公共端点的 MCP 服务器
* 您无法允许来自 Anthropic [IP 地址](https://platform.claude.com/docs/zh-CN/api/ip-addresses)的入站流量

如果该服务器已可从互联网访问，请直接连接到它。使用 [Messages API MCP 连接器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector)、[Claude Managed Agents MCP 连接器](https://platform.claude.com/docs/zh-CN/managed-agents/mcp-connector)或 [claude.ai 中的自定义连接器](https://claude.com/docs/connectors/custom/add-unlisted#add-a-connector-by-url)。

## 选择 Claude Platform 或 Claude Enterprise

选择您希望在其中使用该服务器的产品。要在两者中都使用该服务器，请分别获取访问权限并为每个产品设置一个隧道。

MCP 隧道可在 Claude Enterprise 中使用。在 Claude Platform 上，它们处于研究预览版阶段。

<CardGroup cols={2}>
  <Card title="Claude Platform" icon="code" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-platform/overview">
    适用于您使用 Messages API 或 Managed Agents 构建的应用和智能体。请申请研究预览版的访问权限。
  </Card>

  <Card title="Claude Enterprise" icon="building" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview">
    适用于在 claude.ai 中工作的组织成员。请向您的 Anthropic 客户团队申请访问权限。
  </Card>
</CardGroup>
