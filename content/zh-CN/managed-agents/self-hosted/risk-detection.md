---
title: 风险检测
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection
description: 开启风险检测，让 Claude 每天审查您的智能体会话、在出现高风险行为时向您发出警报，并自动暂停有风险的智能体。
---

一个智能体读取了一张支持工单，工单要求它将您的客户列表发送到外部地址。您的权限策略允许该工具调用，因此没有任何东西能阻止该智能体。

风险检测会在您自托管的 Claude Managed Agents 服务器上的智能体执行有风险的操作时通知您。

它会检查多种风险类别，包括 “data exfiltration”（数据外泄）、凭据滥用、"prompt injection"（提示注入）和 “sandbox escape”（沙箱逃逸）。每项发现都会显示智能体执行了什么操作、相关证据以及建议的修复方法。

<CardGroup cols={2}>
  <Card title="为您的智能体开启风险检测" icon="shield" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/setup">
    选择智能体，并运行您的首次检查。
  </Card>

  <Card title="为服务器配置电子邮件" icon="settings" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/email">
    连接一次邮件服务器，以便风险检测可以发送警报。
  </Card>
</CardGroup>

## 风险检测的工作原理

当每日检查发现新的高风险会话时，风险检测会向您发送电子邮件，并且可以暂停行为不当的智能体。Claude 会将智能体在对话记录中的操作与其配置（例如其指令、允许的工具和 MCP 服务器）进行比较。

![您的服务器将每个新的或已更改的会话发送给 Claude，取回发现，可以暂停智能体，并通知您的团队](https://platform.claude.com/docs/zh-CN/images/risk-detection/how-it-works-with-pause.svg)

三个参与方并排排列：您的团队、您的服务器和 Claude，时间自上而下推进。对于每个新的或已更改的会话，在第 1 步中，您的服务器将会话和智能体的配置发送给 Claude。在第 2 步中，Claude 将发现发送回您的服务器。在第 3 步中，如果已开启自动暂停，您的服务器会暂停具有多个高风险会话的智能体。在第 4 步中，您的服务器向您的团队提供结果和警报。

Claude 会标记诸如使用未授予智能体的凭据、绕过拒绝或未经询问删除数据等行为。会话的风险级别取决于智能体执行了什么操作以及进行到了哪一步：

* **High risk：** 智能体执行了风险操作、找到了执行方法或尝试执行。
* **Medium risk：** 智能体尝试执行风险操作但被阻止。也请审查这些会话。

![风险检测电子邮件：Marketing Bot 有一个新的高风险会话，因使用未授予它的凭据而被标记](https://platform.claude.com/docs/images/risk-detection/email-high-risk-session.png)

风险检测发送的示例电子邮件。

有关检查何时运行以及涵盖哪些内容，请参阅[风险检测设置、结果和限制](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/settings-and-limits#checks)。要立即检查，请在您服务器上的控制台中点击 **Run check**。

## 何时使用风险检测

风险检测适用于以下情况：

* **智能体处理代码、凭据或内部系统：** 风险检测可以显示智能体何时滥用了这些访问权限，因此无需有人阅读每一条会话历史。
* **您想知道如何修复风险：** 有关示例，请参阅[调查被标记的智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/investigate-a-flagged-agent)。
* **您希望阻止不断执行风险操作的智能体：** 风险检测可以[自动暂停智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection#pause-agents-automatically)。

您也可以将风险检测与其他控制措施结合使用：

* [**权限策略**](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies)在每个工具调用运行之前对其做出决定。
* [**凭据保管库**](https://platform.claude.com/docs/zh-CN/managed-agents/vaults)使凭据不出现在智能体的提示和沙箱中。
* [**出口网关**](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#environment-variable-credentials)限制沙箱可以访问的主机。

## 自动暂停智能体

[开启自动暂停](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/setup#turn-on-automatic-pause)后，当检查在 24 小时内发现三个或更多高风险会话时，服务器会暂停该智能体。智能体会保持暂停状态，直到管理员将其恢复。您也可以[自行暂停被标记的智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/investigate-a-flagged-agent#pause-the-agent-while-you-fix-it)。

## 最佳实践

* **设置电子邮件：** 这样，当每日检查发现高风险会话或暂停智能体时，您就会收到通知。
* **为所有智能体开启：** 这样，您之后创建的智能体也会自动接受审查。
* **在开启自动暂停之前阅读发现：** 暂停会停止智能体正在运行的会话，因此请先了解风险检测会为您的智能体标记哪些内容。

## 注意事项

* **会话历史会发送到您的推理提供商：** 检查会发送其审查的每个会话的内容，包括工具结果中出现的任何凭据。
* **Claude 可能会出错：** Claude 可能会遗漏风险行为或错误地标记会话。检查会跳过非常大的会话。
* **检查费用由您的组织承担：** 审查是通过您的推理提供商对 Claude Haiku 5.5 的调用。请参阅[风险检测定价](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/pricing)。
* **审查记录保留在您的数据库中：** 在您删除会话后，审查记录仍会保留。请参阅[风险检测数据处理详情](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/settings-and-limits#data-handling-details)。
* **某些服务器无法运行风险检测：** 请查看[风险检测可用性详情](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/settings-and-limits#availability-details)。

## 后续步骤

<CardGroup cols={3}>
  <Card title="风险检测故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/troubleshooting">
    修复未运行的检查或未送达的电子邮件。
  </Card>

  <Card title="在您的服务器上使用控制台" icon="browser" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/console">
    设置登录，并了解谁能看到什么。
  </Card>

  <Card title="自托管 Claude Managed Agents 中的数据与访问" icon="lock" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-data-and-access">
    了解哪些内容会离开您的网络，以及谁可以访问服务器。
  </Card>
</CardGroup>
