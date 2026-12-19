---
title: 使服务成为 non-promptable 的防护措施
url: https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/guardrails
description: 限制指令或输出并确保这些限制持续有效的防护措施，从而使服务保持 non-promptable。
---

要被视为 non-promptable（定义见 [Promptable 与 non-promptable 服务](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings)），服务需要具备由您的产品强制执行的限制。系统提示会有所帮助，但仅靠提示是不够的。您的产品还必须限制终端客户可以发送的内容、可以看到的内容，或同时限制两者。

## 限制输出的防护措施

* **返回您自己的数据，而非自由文本：** 使用[结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs)让 Claude 返回由您的代码查找的值，例如产品 ID。schema 中的开放式文本字段不算限制。如果您使用客户管理密钥，请查看[它会关闭或更改哪些功能](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-coverage-claude-platform#turned-off-or-changed)，因为对于某些模型，这包括结构化输出。
* **使用您控制的来源：** 如果产品以句子形式回复，请让 Claude 仅根据您自己的内容作答。在显示每条回复之前，使用[引用](https://platform.claude.com/docs/zh-CN/build-with-claude/citations)将其与您的内容进行核对。您无法在一个请求中同时使用引用和结构化输出。

## 限制指令的防护措施

* **由您亲自编写每条指令：** 不要让终端客户更改系统提示、选择 Claude 的工具或添加"自定义指令"，即使作为可选项也不行。
* **防范隐藏指令：** 文件、转录文本和网页都可能携带隐藏指令。请遵循关于[间接提示注入](https://platform.claude.com/docs/zh-CN/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks#indirect-prompt-injection)的指导，并且只连接任务所需的工具和数据。

## 确保限制持续有效的防护措施

* **筛查请求和回复：** 使用轻量级模型检查终端客户发送的内容以及 Claude 返回的内容。拒绝任何超出任务范围的内容。[缓解越狱和提示注入](https://platform.claude.com/docs/zh-CN/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks)介绍了如何检查终端客户发送的内容。
* **检查绕过途径：** 寻找能够跳过限制访问 Claude 的其他途径。例如，如果您的 Web 应用有限制而您的 API 没有，那么该服务可能仍然属于 promptable。
* **测试限制：** 在发布前，以及在模型、提示或某项功能发生变化时，尝试突破限制。记录测试结果。
* **监控限制：** 留意超出限制的回复。对反复试图绕过限制的人进行限流或封禁。
* **修复限制中的漏洞：** 如果您无法及时修复漏洞，请将该服务视为 promptable。[Promptable 与 non-promptable 服务的要求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/requirements)列出了 promptable 服务的要求。

## 更多参考

<CardGroup cols={2}>
  <Card title="Promptable 与 non-promptable 服务的示例" icon="table" href="https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/examples">
    每种类型的典型服务。
  </Card>
</CardGroup>

## 相关主题

<CardGroup cols={2}>
  <Card title="Promptable 与 non-promptable 服务的要求" icon="list" href="https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/requirements">
    每种分类的要求。
  </Card>

  <Card title="客户支持智能体" icon="robot" href="https://platform.claude.com/docs/zh-CN/about-claude/use-case-guides/customer-support-chat">
    构建一个始终围绕主题的支持助手。
  </Card>
</CardGroup>
