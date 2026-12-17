---
title: 自托管 Claude Managed Agents 的 Web 工具
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/web-tools
description: 为您的智能体开启网络搜索和网页抓取，并限制它们可以读取的网站。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

`web_search` 和 `web_fetch` 工具让智能体能够通过您的推理提供商搜索网络并读取网页。在自托管的 Claude Managed Agents 服务器上，这两个工具默认处于关闭状态。

## 何时使用 Web 工具

在以下情况下使用 Web 工具：

* 希望智能体研究某个主题或阅读最新文档
* 希望从托管服务迁移过来的智能体保留其网络访问能力

如果搜索查询和 URL 必须处于您的控制之下，请改为通过您自己的 [MCP 服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/mcp-servers)为智能体提供网络访问。

## 开启 Web 工具

<Warning>
  搜索查询和抓取的 URL 可能会将会话中的文本传递给您的推理提供商所使用的搜索服务，以及智能体读取的网站。
</Warning>

要让您的智能体可以使用 Web 工具，请按照以下步骤操作：

1. 确认您的[推理提供商支持您所需的 Web 工具](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/inference-provider/feature-support#web-tools)。

2. 如果您使用模型网关，请让其所有者确认它会将这两个工具定义原样转发给运行它们的提供商。如果网关拒绝这些定义，使用默认工具集的智能体的每一轮都会失败。

3. 在您的[设置文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#where-settings-go)中开启这些工具：

   ```yaml
   web_tools:
     enabled: true
   ```

4. [应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。

之后，每个智能体自身的[网络搜索和网页抓取限制](https://platform.claude.com/docs/zh-CN/managed-agents/tools-web-restrictions)将决定它可以读取的内容，与托管服务上相同。

## 限制智能体可以读取的内容

要为服务器上的每个智能体设置限制，请添加以下[Web 工具设置](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#web-tools-and-skills)并[应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。添加其中任何一项也会开启 Web 工具。

| 设置 | 作用 |
| ----- | ----- |
| `web_tools.allowed_domains` | 将智能体限制在您列出的域名及其子域名内。 |
| `web_tools.blocked_domains` | 屏蔽您列出的域名。不能与允许的域名同时使用。 |
| `web_tools.max_content_tokens` | 限制模型从每个抓取页面中读取的令牌数量。 |

对于与这些限制冲突的智能体（例如列出了您不允许的域名的智能体），您的服务器会[拒绝保存](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#web-tools-refused)。如果现有智能体存在冲突，请在使用它启动会话之前先更新它。

## 注意事项

* **域名列表不会限制搜索查询：**&#x6BCF;个查询仍会发送到搜索服务。
* **Web 工具在您的沙箱之外运行：**&#x6BCF;次搜索和抓取都由您的推理提供商执行，因此沙箱的网络规则不适用于它们。
* **智能体只抓取来自特定来源的 URL：**&#x55;RL 必须来自用户消息、自定义工具结果、搜索结果或已抓取的页面。如果 URL 仅出现在系统提示、文件或 MCP 工具结果中，请在用户消息中发送它。
* **每次抓取都会增加一次模型请求：**&#x60A8;的推理提供商会为该请求向您计费。

## 后续步骤

<CardGroup cols={2}>
  <Card title="权限策略" icon="shield" href="https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies">
    要求智能体在搜索或抓取之前获得批准。
  </Card>
</CardGroup>
