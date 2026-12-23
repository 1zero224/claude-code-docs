---
title: Claude Tag 只读模式
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode
description: 阻止在 claude.ai 和 Slack 中进行大多数手动更改，使您的流水线成为设置的主要来源。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

“Read-only mode”（只读模式）是一项组织设置，用于限制在 claude.ai 和 Slack 中对 Claude Tag 进行手动更改。它有助于让 Claude 保持按照您的 “pipeline”（流水线）所设置的方式运行：流水线即调用 [Claude Tag API](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api) 的脚本或 [Terraform 配置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform)。

## 何时使用只读模式

在以下情况下使用只读模式：

* 希望对 Claude 设置的更改都通过您的流水线进行
* 发现人员所做的更改撤销了您的流水线所设置的内容

## 只读模式的工作原理

假设您的流水线在某个频道中关闭了 Claude，随后有人在 claude.ai 中开启了 Claude。当只读模式关闭时，该人员的更改将一直有效，直到您的流水线再次设置该值。当该模式开启时，claude.ai 会拒绝该更改。

只读模式会使 claude.ai 和 Slack 拒绝人员（即使是组织所有者）进行以下类型的更改：

* 开启或关闭 Claude
* 更改其他[设置值](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#settings)，例如指令和模型
* 附加和分离 [Claude Tag Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles)，Bundle 让 Claude 能够访问仓库等内容
* 在 claude.ai 的管理设置中对频道进行初始设置或移除频道
* 在 claude.ai 中断开 Slack 工作区的连接

[Claude Tag 只读模式规则](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode-rules)列出了例外情况。例如，人员仍然可以编辑 Bundle 所包含的内容。

无论只读模式是开启还是关闭，每个 API 端点的响应方式都相同。

## 开启只读模式

请组织所有者在 claude.ai 中开启 **API / Terraform read-only mode**。该选项位于 [Claude Tag 的 **Slack** 页面的 **Advanced** 选项卡](https://claude.ai/admin-settings/claude-tag/channels/slack?scopeTab=advanced)中。尽管其标签如此命名，但该模式限制的是人员，而不是 API 或 Terraform。

没有任何端点可以读取或更改该模式，因此所有者也需要在那里检查该模式或将其关闭。

## 注意事项

只读模式有两个需要提前规划的限制：

* **人员仍然可以扩大 Claude 的访问权限：**&#x53EA;读模式允许某些 [Bundle 更改](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode-rules#bundle-changes)。为了捕获其中一部分更改，请让您的流水线将每个 Bundle 的仓库、插件、凭据和域名与其所设置的内容进行比较。
* **某些被拒绝的更改没有对应的端点：**&#x5BF9;于[API 也无法进行的更改](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode-rules#needs-mode-off)，例如断开工作区连接，所有者必须关闭只读模式。在所有者重新开启之前，它不会拒绝任何更改。

## 参考

<CardGroup cols={2}>
  <Card title="Claude Tag 只读模式规则" icon="lock" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode-rules">
    查看该模式拒绝和允许哪些手动更改
  </Card>

  <Card title="Claude Tag 设置值与继承" icon="sliders" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values">
    查看每项设置的值、限制和继承规则
  </Card>
</CardGroup>
