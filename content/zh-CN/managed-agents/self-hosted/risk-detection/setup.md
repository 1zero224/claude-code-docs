---
title: 为您的智能体开启风险检测
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/setup
description: 选择风险检测要审查的智能体，运行您的第一次检查，查看结果，并开启自动暂停。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

在您服务器上的控制台中开启 [风险检测](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection)，并选择它要审查的智能体。要接收电子邮件警报，请先在服务器上[设置电子邮件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/email)。

## 开始之前

* **包含风险检测功能的自托管 Claude Managed Agents 版本：**&#x8981;迁移到此类版本，请[升级您的服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade)。
* **`admin` 角色：**&#x8981;设置登录，请参阅[在您的服务器上使用控制台](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/console)。
* **您的推理提供商处可用的 Claude Haiku 5.5：**&#x670D;务器的推理凭据必须能够调用 `claude-haiku-5-5`。有关每个提供商的要求，请参阅[风险检测可用性详情](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/settings-and-limits#availability-details)。

## 开启风险检测

<Steps>
  <Step title="打开 Risk detection">
    在控制台中，选择 **Risk detection**，然后点击 **Turn on risk detection**。
  </Step>

  <Step title="选择智能体">
    取消勾选您想要排除的任何智能体。
  </Step>

  <Step title="开始第一次检查">
    点击 **Turn on for all agents**。
  </Step>
</Steps>

<Warning>
  第一次检查会立即开始。它会将近期会话的内容发送到您的推理提供商，相关调用费用由您承担。
</Warning>

有关检查的费用，请参阅[风险检测定价](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/pricing)。

要更改审查哪些智能体，请点击 **More actions**（⋯），然后点击 **Select agents**。

## 查看结果

在检查结束之前，**Risk detection** 页面会显示 **Check running**，这可能需要几分钟。之后，页面会为每个风险和智能体显示一行，高风险排在最前面。选择一个风险，然后选择一个会话，即可查看发现、证据和建议的修复方法，如[调查被标记的智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/investigate-a-flagged-agent)中所述。

如果页面显示错误，请参阅[风险检测故障排除](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/troubleshooting)。

## 开启自动暂停

有关哪些智能体会被暂停，请参阅[自动暂停智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection#pause-agents-automatically)。

<Warning>
  暂停会停止该智能体所有正在运行的会话，阻止新会话，并结束其所有会话的沙箱。恢复智能体不会还原这些沙箱。
</Warning>

在 **Risk detection** 页面上，点击 **More actions**，开启 **Auto-pause**，然后确认。要恢复某个智能体，管理员需在其页面上点击 **Resume**。下一次检查可能会再次将其暂停。

## 关闭风险检测

要停止检查，请点击 **More actions**，然后点击 **Turn off risk detection**。

要同时在服务器上关闭该功能，请先恢复您想要再次运行的所有已暂停智能体。之后控制台将无法恢复它们。然后，在[设置文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#where-settings-go)中的 `risk_detection` 下设置 `serve: false`，并[应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。在 Docker Compose 上，`.env` 中的 `CMA_RISK_DETECTION__SERVE` 行会覆盖该文件。请删除该行，并按照 [Docker Compose 重启步骤](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/email#set-up-email)操作。
