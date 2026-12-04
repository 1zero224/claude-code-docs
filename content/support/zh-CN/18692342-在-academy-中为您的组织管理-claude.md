# 在 Academy 中为您的组织管理 Claude

Claude in Academy 是一项组织设置，用于控制您的用户在 **[Claude Academy](https://academy.claude.com)** 中学习时是否可以使用 Claude。本文介绍了该设置的控制内容、所有者和主要所有者如何打开或关闭该设置，以及如何处理使用情况和数据。

Claude in Academy 适用于 Team 和 Enterprise 计划。从 2026 年 12 月 10 日开始，对于尚未选择设置的组织，即使今天显示为关闭，该功能也会默认打开。如果所有者或主要所有者已经打开或关闭了该功能，该选择将保持不变。它不适用于具有 HIPAA 就绪配置的组织或通过自己的云提供商运行 Claude 的组织。使用客户管理的加密密钥 (CMEK) 的组织和具有 FERPA 保护的 K-12 组织将保持关闭状态，直到所有者或主要所有者打开该功能。

## 该设置的控制内容

当 Claude in Academy 打开时，您组织中具有符合条件的席位的用户在登录 Claude Academy 时可以使用这些功能：

- **询问 Claude：**提出关于您正在学习的内容的问题。Claude 根据 Academy 课程进行回答，并提供课程、教程和用例的链接。

- **与 Claude 聊天：**获取关于接下来学习什么的建议。

- **可视化：**将课程中的段落转换为图表。

- **测试我：**测试您对课程中段落的理解。

- **知识检查：**与 Claude 聊天并获取关于您理解程度的反馈。

当设置关闭时，您的用户无法使用这些功能。他们仍然可以登录、参加课程并获得完成徽章。

当某人使用个人 Claude 账户登录 Claude Academy 时，该设置不适用。

## 打开或关闭 Claude in Academy

所有者和主要所有者可以随时更改此设置。要打开或关闭它：

1. 导航到 **[组织设置 > 产品 > Claude Academy](https://claude.ai/admin-settings/claude-academy)**。

2. 找到 **Claude in Academy**。

3. 点击切换开关。

4. 要保持关闭状态，请在 2026 年 12 月 10 日之前点击 “保持禁用”。要更快地打开它，请点击 “立即启用”。

Compliance API 记录对此设置的更改。详细了解 **[访问 Compliance API](https://support.claude.com/en/articles/13015708-access-the-compliance-api)**。

**注意：**如果您的组织具有 HIPAA 就绪配置，切换开关将被锁定并显示 “您组织的政策不允许更改此设置”。您的用户仍然可以登录 Claude Academy 并查看课程。详细了解 **[HIPAA 就绪 Enterprise 计划](https://support.claude.com/en/articles/13296973-hipaa-ready-enterprise-plans)**。

## 在 Claude Academy 中使用 Claude

### 如果您使用的是 Team 或 Enterprise 计划

所有者打开该设置后，使用该组织中的账户登录 Claude Academy。

要提出问题：

1. 点击 “询问 Claude”，或在 Mac 上按 ⌘K，在 Windows 上按 Ctrl+K。

2. 输入您的问题。

3. 按 “Enter”。

要获取关于段落的帮助：

1. 选择课程中的文本。

2. 在出现的工具栏中点击 “可视化”、“测试我” 或 “询问 Claude”。

Claude 在回答时可能会考虑您所在的页面和您的课程进度。

如果您看到 “Claude in Academy 对您的组织已关闭”，请要求您组织的所有者打开它。如果您在多个组织中使用 Claude，请检查您是否登录到正确的组织。

### 如果您使用的是个人计划

在 Free、Pro 和 Max 计划上，您可以在 Claude Academy 中使用 Claude，无需管理员打开它。使用您的 Claude 账户登录。您的问题将计入您计划的使用量。

## 使用情况和成本

Claude in Academy 没有单独的费用，也不会增加或消耗席位。在 Claude Academy 中提出的问题计入该用户的正常 Claude 使用量，与聊天消息相同。在基于使用量的 Enterprise 计划上，问题按使用量计费，与聊天相同。

在 Team 和基于席位的 Enterprise 计划上，如果您的组织已打开使用额度，您现有的每月支出限制将适用。详细了解 **[为 Team 和基于席位的 Enterprise 计划管理使用额度](https://support.claude.com/en/articles/12005970-manage-usage-credits-for-team-and-seat-based-enterprise-plans)**。

## 数据和隐私

### 问题和答案会发生什么

问题和答案不会保存到 Claude Academy 或 Claude 中的聊天历史记录中，不会添加到记忆中，也不会用于训练模型。出于安全考虑，它们会保留有限的时间。

### 管理员可以看到什么

Claude Academy 中的组织报告（包括 CSV 下载）不会显示您的用户询问 Claude 的内容。它们显示：

- 每个用户注册的课程及其状态

- 用户的电子邮件地址或 Claude 账户 ID

- 他们注册、完成和获得徽章的日期