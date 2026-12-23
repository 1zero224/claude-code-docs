---
title: 选择合适的模型
url: https://platform.claude.com/docs/zh-CN/about-claude/models/choosing-a-model
description: 选择 Claude 模型意味着在能力、速度和成本之间取得平衡。本指南涵盖了需要考虑的问题、两种选择起始模型的方法，以及如何测试您的选择。
---

## 确定关键标准

在选择 Claude 模型之前，请权衡以下因素：

* **能力：** 您的应用程序需要哪些功能和能力？
* **速度：** 在您的应用程序中，模型需要多快做出响应？[快速模式](https://platform.claude.com/docs/zh-CN/build-with-claude/fast-mode)在[支持的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/fast-mode#supported-models)上以溢价定价提供最高 2.5 倍的输出速度。
* **成本：** 您在开发和生产使用方面的预算是多少？

[多个 Claude 模型](https://platform.claude.com/docs/zh-CN/build-with-claude/effort#feature-availability)支持 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 参数，可以用智能换取速度和成本。调整 effort 通常比切换模型更有效。请从您所用模型的[推荐 effort 级别](https://platform.claude.com/docs/zh-CN/build-with-claude/effort#recommended-effort-levels)开始，然后根据您的评估结果进行调整。

***

## 选择最佳的起始模型

您可以使用两种通用方法来开始测试哪个 Claude 模型最适合您的需求。

### 选项 1：效率优先

对于许多应用来说，从更快、更具成本效益的模型（例如 Claude Haiku 5.5）开始可能是最佳方法：

1. 使用 Claude Haiku 5.5 开始实施。
2. 全面测试您的用例。
3. 评估性能是否满足您的要求。
4. 仅在特定能力存在差距时才进行升级。

这种方法可以实现快速迭代并降低开发成本，并且对于许多常见应用来说通常已经足够。这种方法最适合：

* 初始原型设计和开发
* 对延迟有严格要求的应用程序
* 对成本敏感的实现
* 大批量、简单直接的任务

### 选项 2：能力优先

对于智能最为重要的复杂任务，请从能力强大的模型开始，然后再针对效率进行优化：

1. 使用 Claude Opus 5.6 进行实现。
2. 按照 [为 Claude Opus 5.6 编写提示](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6) 中的指导优化您的提示。
3. 评估性能是否满足您的要求。
4. 随着您优化工作流程，尝试更低的 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 级别或更高效的模型。
5. 如果在 `xhigh` 或 `max` effort 下，您的评估结果在高要求推理或长周期智能体工作方面仍然不足，请改用 [Claude Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview)。

这种方法最适合：

* 复杂推理任务
* 科学或数学应用
* 需要细致理解的任务
* 准确性比成本考虑更重要的应用程序
* 高级编码和高自主性智能体工作

以下模型适合这种方法：

* **Claude Opus 5.6**（`claude-opus-5-6`）专为长时间运行的智能体编码和知识工作而构建。
* **Claude Fable 5.2**（`claude-fable-5-2`）是 Anthropic 面向所有客户开放的能力最强的模型。它专为高要求推理和长周期智能体工作而构建。
* **Claude Mythos 5.2**（`claude-mythos-5-2`）具有与 Claude Fable 5.2 相同的能力。它仅面向通过 Anthropic 验证计划（例如 [Cyber Verification Program](https://support.claude.com/en/articles/14604842)）验证的组织提供。

这三个模型都始终启用 [“adaptive thinking”（自适应思考）](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)。有关它们的上下文窗口、输出限制和价格，请参阅[所有模型](https://platform.claude.com/docs/zh-CN/models/overview#all-models)表。

在将现有代码迁移到这些模型之一之前，请查看[迁移指南](https://platform.claude.com/docs/zh-CN/about-claude/models/migration-guide)了解其破坏性变更。如果您的组织有 “zero data retention”（零数据保留），即 ZDR 安排，请在使用该模型之前查看其[数据保留要求](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)。

## 模型选择矩阵

大多数工作负载从 Claude Opus 5.6 开始。

| 当您需要…… | 建议从以下模型开始…… | 示例用例 |
| ----- | ----- | ----- |
| 最高可用能力 | Claude Fable 5.2 | 运行数小时的智能体会话、多步骤深度研究、贯穿至完成文档、电子表格或演示文稿的分析 |
| 复杂的智能体编码和企业工作 | Claude Opus 5.6 | 持续数小时的自主编码智能体、大规模重构、复杂系统工程、视觉密集型工作流程、计算机使用 |
| 适用于范围明确的编码、智能体和企业工作负载的速度与能力 | Claude Sonnet 5.6 | 错误修复、针对性代码生成、数据分析、内容创作、视觉理解、智能体工具使用 |
| 最低的延迟和价格 | Claude Haiku 5.5 | 实时应用、大批量智能处理、需要强大推理能力的成本敏感型部署、子智能体任务 |

***

## 决定是否升级或更换模型

要决定是否升级或更换模型：

1. 针对您的用例[创建基准测试](https://platform.claude.com/docs/zh-CN/test-and-evaluate/develop-tests)。拥有一个良好的评估集是整个过程中最重要的一步。

2. 使用您的实际提示和数据进行测试。

3. 比较各模型在以下方面的性能：

   * 响应的准确性
   * 响应质量
   * 边缘情况的处理

4. 权衡性能与成本之间的取舍。

## 组合模型

多模型策略将低成本模型与前沿模型配对，使大多数令牌按较低费率计费。两种常见模式是：执行者将困难决策上报给顾问，以及编排者将批量工作委派给低成本的工作者。有关这两种策略、实测示例和实现选项，请参阅[针对成本和智能进行优化](https://platform.claude.com/docs/zh-CN/about-claude/models/optimizing-for-cost-and-intelligence)。

## 后续步骤

<CardGroup cols={2}>
  <Card title="模型比较图表" icon="settings" href="https://platform.claude.com/docs/zh-CN/models/overview">
    查看最新 Claude 模型的详细规格和定价
  </Card>

  <Card title="Claude Fable 5.2 的新功能" icon="sparkle" href="https://platform.claude.com/docs/zh-CN/models/fable-5-2/whats-new-fable-5-2">
    最新的 Fable 模型：破坏性变更、功能支持和定价
  </Card>

  <Card title="Claude Opus 5.6 的新功能" icon="sparkle" href="https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6">
    最新的 Opus 模型：破坏性变更、行为差异和功能支持
  </Card>

  <Card title="Claude Sonnet 5.6 的新功能" icon="sparkle" href="https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6">
    最新的 Sonnet 模型：破坏性变更、行为差异和功能支持
  </Card>

  <Card title="Claude Haiku 5.5 的新功能" icon="sparkle" href="https://platform.claude.com/docs/zh-CN/models/haiku-5-5/whats-new-haiku-5-5">
    最新的 Haiku 模型：破坏性变更、新功能和行为差异
  </Card>

  <Card title="开始构建" icon="code" href="https://platform.claude.com/docs/zh-CN/get-started">
    开始您的第一次 API 调用
  </Card>
</CardGroup>
