---
title: 风险检测定价
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/pricing
description: 了解风险检测的计费方式、检查会审查哪些会话，以及如何控制支出。
---

本页列出了[风险检测](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection)的计费方式以及限制其支出的因素。

## 费率

每次审查都会通过您服务器的 [推理提供商](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/inference-provider)调用 Claude Haiku 5.5，该提供商会就这些调用向您计费。有关该模型在 Claude API 上的费率，请参阅[模型定价](https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing)。

## 用量如何计算

首次检查会审查[过去 28 天的会话](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/settings-and-limits#what-a-check-covers)。之后，每日检查会审查自上次检查以来新增和发生变更的会话。

管理员可以在 **Risk detection** 页面上查看最近一次完成的检查的成本。

## 控制支出

* **智能体：** 管理员可以[选择更少的智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/setup#turn-on-risk-detection) 进行审查。
* **每日限额：** 当按[标价](https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing)计算的支出达到每日 2,000 美元的限额时，检查将停止。
