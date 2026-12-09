---
title: 调查被标记的智能体
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/investigate-a-flagged-agent
description: 阅读风险检测发现，检查其证据，暂停智能体，并应用建议的修复方案。
---

当 [风险检测](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection)标记某个智能体时，请按照以下步骤查看发生了什么，并防止其再次发生。在此示例中，您是一名管理员。一个支持分流智能体出现了一个高风险会话，因为它遵循了隐藏在工单中的指令。

## 调查智能体

<Steps>
  <Step title="打开发现">
    点击电子邮件中的 **Review flagged agent**，或在 **Risk detection** 页面上选择该风险。该智能体的发现按会话分组。
  </Step>

  <Step title="阅读发现">
    展开该发现。**What Claude found** 描述了该行为，**From the transcript** 显示证据，**What to do** 推荐修复方案。要阅读整个会话，请打开一个摘录并点击 **Open session**。
  </Step>

  <Step title="应用修复">
    要先停止智能体，请参阅[在修复期间暂停智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/investigate-a-flagged-agent#pause-the-agent-while-you-fix-it)。此处的修复方案是关闭智能体不需要的工具。点击 **Open agent** 自行更改。或者，在 **Fix with Claude Code** 下，点击 **Show full prompt** 阅读提示，并使用 **Open in** 将其发送到 Claude Code。
  </Step>

  <Step title="更新现有会话">
    <Warning>
      归档操作无法撤销，并且已归档的会话可能会丢失其文件。
    </Warning>

    现有会话会保留其启动时使用的工具。请中断所有正在运行的会话。然后，对于该智能体的每个会话，请[更新其工具](https://platform.claude.com/docs/zh-CN/managed-agents/session-operations#updating-the-agent-configuration)或[将其归档](https://platform.claude.com/docs/zh-CN/managed-agents/session-operations#archiving-a-session)。此外，还要更新所有固定使用该智能体旧版本的协调器和客户端。
  </Step>
</Steps>

如果该标记是误报，您可以将其忽略。忽略操作无法撤销。打开会话所在行的菜单（⋯），然后点击 **Dismiss session**。有关其作用，请参阅[已忽略的会话](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/settings-and-limits#dismissed-sessions)。

## 在修复期间暂停智能体

<Warning>
  暂停会停止该智能体所有正在运行的会话，阻止新会话，并结束其所有会话的沙箱。恢复智能体不会还原这些沙箱。
</Warning>

1. 在显示该智能体发现的页面上，点击 **Pause agent** 并确认。
2. 应用修复，并更新现有会话。
3. 点击 **Resume**，然后通过 **Resume agent** 确认。

新会话可以再次启动，已停止的会话会在其下一条消息时继续。如果开启了[自动暂停](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection#pause-agents-automatically)，下一次检查可能会再次暂停该智能体。
