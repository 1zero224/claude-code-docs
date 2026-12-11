---
title: 安全使用异步工具
url: https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-safety
description: 在启用了异步工具的会话中，防止有风险的步骤在获得审批之前运行。
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

假设您的智能体请求某人批准一笔退款，并在该调用等待期间继续工作。如果没有其他机制暂缓这笔退款，款项可能会在任何人回答之前就已发出。

使用 [“async tools”（异步工具）](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools)时，智能体从脚本中调用其工具。本页介绍在某个调用[等待您处理](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools#terms)期间还有哪些内容可以运行，以及如何保护有风险的步骤。

## 审批只会暂缓一个调用

[权限策略](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies)适用于脚本发起的每个调用。需要确认的调用在您允许之前不会启动，并且只有需要其结果的代码才必须等待。对于自定义工具，请在您的客户端中暂缓该调用，直到您允许它。智能体、它的其他脚本以及该脚本的其他调用都可以继续，尽管服务器可能会延迟某个调用。请参阅[脚本如何运行](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#how-scripts-run)。

在调用等待您确认期间，请针对以下情况做好准备：

* **预期任意顺序：** 您允许的调用可能会在较早的调用仍在等待时启动。
* **预期在调用等待期间文件和 shell 会发生变化：** 在此期间，其他调用可能会更改文件、shell 的工作目录及其环境变量。确认涵盖的是调用的输入，而不是该调用读取的文件或 shell 状态。
* **预期有其他途径达到同一目标：** 在您回答之前，智能体可能会通过其他方式达成等待中调用的目标。

## 将审批放在操作本身上

向人员请求审批的自定义工具不会停止智能体的其他工作。请在执行该操作的工具上设置 `always_ask`，或在您自己执行该操作的代码中检查审批。

如果由自定义工具执行有风险的步骤，请根据审批人提供的信息填写您的审批记录，而不是根据智能体发送的任何内容。该步骤的值也应取自您自己的记录。例如，让退款工具只接受退款的 ID，并自行查找收款人。有关此类检查的示例，请参阅 Messages API 文档中的[在您自己的代码中强制执行有风险的步骤](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/handle-async-tool-output-safely#enforce-risky-steps-in-your-own-code)。

不要将自定义工具的结果视为审批的证明。脚本可以自行发送该结果。在任何环境中，脚本都需要借助一个调用来做到这一点，该调用须能够使用 API 针对 `user.custom_tool_result` 接受的凭据。在自托管沙箱中，任何能够使用 worker 凭据的代码都可以这样做。

## 让凭据远离脚本

脚本可以使用其调用能够使用的任何凭据来执行操作。请遵循以下准则：

* **不要向智能体提供开发者 API 密钥或 Claude API 访问令牌：** 如果脚本的调用能够使用其中之一，该脚本就可以确认自己的调用。请参阅[将凭据保存在保管库中](https://platform.claude.com/docs/zh-CN/managed-agents/secure-deployment#keep-credentials-in-vaults)。
* **让工具调用无法触及 worker 的云凭据：** 如果脚本的调用能够使用自托管 worker 的 AWS 或 Google Cloud 凭据，该脚本同样可以确认自己的调用。请在无法访问这些凭据或云元数据服务器的位置运行工具调用。请参阅[云平台上的 worker 凭据](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-security#worker-credentials-on-cloud-platforms)。

## 将工具输出视为不可信

工具的结果可能携带来自您控制范围之外的文本，例如工单、电子邮件或抓取的页面，并且脚本可以将该文本传递给智能体。能够影响该文本的攻击者可能会试图改变智能体的行为方向（"indirect prompt injection"（间接提示注入））。在某个调用处于打开状态期间，智能体也可能将此类文本误认为是该调用的结果。

不要依赖智能体对结果的解读来暂缓有风险的步骤。如需进一步加固，请参阅[让不受信任的输入远离强大的工具](https://platform.claude.com/docs/zh-CN/managed-agents/secure-deployment#keep-untrusted-input-away-from-powerful-tools)。

## 检查您在消息中发送的内容

外部文本也可能通过 `user.message` 事件到达智能体，例如由您的应用程序转发的消息。转发此类文本时，请说明其来源。这会降低风险，但不能消除风险，并且 `auto` 策略仍可能[将该文本视为您的指令](https://platform.claude.com/docs/zh-CN/managed-agents/secure-deployment#approve-risky-actions)。
