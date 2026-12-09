---
title: Security posture 页面的角色
url: https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/roles
description: 了解每个角色允许成员在 Security posture 页面上执行哪些操作，以及谁可以读取、更改和删除其中的备注。
---

您可能希望让组织中的某个成员在 claude.ai 的 Security posture 页面上进行声明，而不将该成员设为 Owner。自定义角色可以做到这一点。

成员的角色决定该成员能否查看该页面、在该页面上进行声明，或者关闭和开启该页面。成员的角色不会改变页面向该成员显示哪些备注。有关控制项、声明、备注和结束日期，请参阅 [Compliance API 中的 Security posture](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/overview)。

使用[工作原理](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/roles#how-it-works)中的表格为成员选择角色。只有当 Security posture 对您的组织可用时，角色才能授予对该页面的访问权限。请参阅 [Security posture 可用性](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/overview#availability)。

该页面位于 [claude.ai > 组织设置 > Security posture](https://claude.ai/admin-settings/security-center)。侧边栏项目为 **Security posture**，其打开的页面标题为 **Security Center**。

## 工作原理

您可以让成员在页面上进行声明，而不允许该成员关闭页面。成员在页面上可以执行的操作取决于该成员的访问权限来自何处。

您可以在 [claude.ai > 组织设置 > Roles](https://claude.ai/admin-settings/roles) 中设置自定义角色，并在那里将其分配给组。如果那里的自定义角色在其 **Admin permissions** 选项卡上有 **Security posture** 行，则该行可以为自定义角色授予对该页面的访问权限。自定义角色仅向在 Members 页面上角色类型为 **Custom** 的成员授予对该页面的访问权限。对于具有其他角色类型（例如 **User** 或 **Admin**）的成员，自定义角色不会授予对该页面的任何访问权限。

**Security posture** 行在采用 [HIPAA 就绪的 Enterprise 计划](https://support.claude.com/en/articles/13296973-hipaa-ready-enterprise-plans)的组织中不可用。

以下名称来自 **Admin permissions** 选项卡：

* **Owner access** 是该选项卡上的一行。
* **Can view** 和 **Can manage** 是该选项卡 **Security posture** 行中的设置。

对于成员访问权限的每种来源，下表显示了该成员在页面上可以执行的操作。最后四列显示该成员能否查看页面、在页面上进行声明、撤销声明，以及关闭和开启页面。如果有多行适用于某个成员，则以其中的第一行为准。

| 访问权限来自 | 查看 | 声明 | 撤销 | 关闭和开启 |
| ----- | ----- | ----- | ----- | ----- |
| **Owner**、**Primary owner**，或具有 **Owner access** 的自定义角色 | 是 | 是 | 是 | 是 |
| **Can manage** | 是 | 是 | 是 | 否 |
| **Can view** | 是 | 否 | 否 | 否 |

无论成员的访问权限来自何处，该成员都必须在您的组织中拥有该角色，而不是在您组织的[父组织](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api#how-the-compliance-api-works)中。

如果成员的角色不授予上述任何访问权限，则该成员无法查看该页面。

如果自定义角色没有 **Security posture** 行，则只有以下角色会授予对该页面的访问权限：**Owner**、**Primary owner**，以及具有 **Owner access** 的自定义角色。

当 Compliance API 响应调用时，它不会检查任何成员对该页面的访问权限。请参阅 [Compliance API 中的 Security posture](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/overview)。

## 关闭和开启页面

<Warning>
  关闭页面后，Compliance API 的 Security posture 端点会对您的组织返回 404，直到页面重新开启为止。请参阅 [Security posture 可用性](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/overview#availability)。
</Warning>

**Turn off Security Center** 位于页面标题行末尾的操作菜单中。

页面关闭期间，每个可以查看该页面的成员都不会得到任何结果，并会看到 **Security Center is off**。其余情况取决于成员：

* 可以关闭和开启页面的成员还会看到 **Turn on** 按钮。
* 仅通过 **Security posture** 行获得页面访问权限的成员不会看到 **Turn on** 按钮。一条通知会告诉该成员请组织所有者开启页面。

尽管通知中提到的是组织所有者，但 Primary owner 以及自定义角色具有 **Owner access** 的成员也都可以开启页面。

## 谁可以读取、更改和删除备注

具有 **Can view** 或 **Can manage** 的成员可以看到页面向 Owner 显示的每条备注，包括：

* 其他成员保存的备注
* 在该成员获得页面访问权限之前保存的任何备注
* 页面称为 “reasons” 的内容：针对自动控制项或仅供参考控制项的已接受风险的备注

当您向成员授予 **Can view** 或 **Can manage** 时，即授予该成员访问所有这些备注的权限。

具有 **Can manage** 的成员还可以替换和删除备注，包括其他成员保存的备注。请参阅[有人进行声明时 Anthropic 存储的内容](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/overview#what-anthropic-stores-when-someone-attests)。

<Warning>
  无论由谁撤销声明，撤销都会删除该声明的备注。删除后无法恢复。有关撤销声明的其他代价，请参阅[撤销声明之前](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/refused-saves#before-you-clear-an-attestation)。
</Warning>

页面可能会因为声明的备注而拒绝保存该声明。角色不会影响这些拒绝，因此它们同样适用于 Owner。请参阅 [Security posture 页面上被拒绝的保存](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/refused-saves)。
