---
title: Security posture 页面上被拒绝的保存
url: https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/refused-saves
description: 了解 Security posture 页面为何拒绝保存声明，以及针对每条消息应首先采取的操作。
---

您在 claude.ai 的 Security posture 页面上看到一条关于声明备注的消息。以下各节列出了每条消息，并说明页面拒绝保存的原因以及首先应做什么。

## 查找您的消息

这些消息看起来很相似。claude.ai 显示的内容在措辞或语言上可能与表格中及表格之后引用的内容有所不同。您可以根据这些消息的内容以及它们出现的时机来区分它们。

| 消息内容 | 何时看到 | 首先应做什么 |
| ----- | ----- | ----- |
| "此控制项的声明有一条此页面不再向您的组织显示的备注"（请参阅[如果您的组织无法看到该备注](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/refused-saves#if-your-organization-cannot-see-the-comment)） | 仅在您点击对话框中的 **Attest** 之后。在此之前，声明上不会显示任何内容。 | 联系您的 Anthropic 客户团队。不要再次尝试保存，也不要让其他成员尝试。不要先撤销该声明。 |
| "此声明可能有一条无法加载的备注。"（请参阅[如果无法加载备注](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/refused-saves#if-a-comment-could-not-be-loaded)） | 在声明上和对话框中，此时您无法点击 **Attest**。 | 重新加载页面并重试。不要撤销该声明。 |

在您等待答复期间，声明的结束日期仍会到来（请参阅[保存被拒绝之后](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/refused-saves#after-a-refused-save)）。如果结束日期到来，声明即告终止，而 Anthropic 会继续存储该声明及其备注。

对于自动控制项或仅供参考控制项上的已接受风险，这些消息使用其他措辞。它们用 "已接受风险" 代替 "声明"，用 "理由" 代替 "备注"。

页面也可能因其他原因并以其他消息拒绝保存。这些章节不涉及这些情况。

有关声明、备注和结束日期，请参阅 [Compliance API 中的 Security posture](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/overview)。

## 保存被拒绝之后

页面有意拒绝这些保存，因为保存可能会删除对您隐藏的备注。无论您选择其他值还是使用相同的值续期，拒绝都是一样的。

以下内容适用于上述每条消息：

* 被拒绝的保存会使该声明保持原样。
* [活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)不会为被拒绝的保存记录任何活动。
* 如果该声明有结束日期，被拒绝的续期不会变更该日期，因此该声明会在该日期到达时终止。请参阅[什么会终止声明](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/overview#what-ends-an-attestation)。
* 结束日期的到来不会终止拒绝。

## 如果您的组织无法看到该备注

联系您的 Anthropic 客户团队。消息本身要求您在撤销声明之前这样做。

某些组织由于数据处理设置（例如客户管理的加密密钥（CMEK）或零数据保留（ZDR））而无法随声明保存备注。在这些设置生效之前保存的备注会继续随其声明一起存储。请参阅[有人进行声明时 Anthropic 存储的内容](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/overview#what-anthropic-stores-when-someone-attests)。

不要再次尝试保存，也不要让其他成员尝试：

* 页面可能会再次拒绝保存。重新加载不会终止拒绝，并且拒绝可能适用于每个可以进行声明的成员，包括 Owner。
* 在某些情况下，页面不会拒绝保存。此时，再次保存该声明可能会在不先显示该备注的情况下将其删除。

您组织中的任何人都无法在页面上、从页面下载的报告中或通过 Compliance API 读取该备注。

<Warning>
  撤销会删除被隐藏的备注，并终止仍在生效的声明。删除后无法恢复。
</Warning>

撤销声明会以上述代价终止拒绝。请参阅[撤销声明之前](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/refused-saves#before-you-clear-an-attestation)。

## 如果无法加载备注

重新加载页面并重试。

<Warning>
  不要撤销该声明。撤销可能无法消除该消息，该消息随后可能仍会留在每条声明上。撤销还会删除该声明上的任何备注，且删除后无法恢复。
</Warning>

无论声明是否有备注，该消息都会出现在每条声明上，并且它与您的角色无关。Owner 也可能会收到该消息。

该消息有多种原因：

* 页面无法为您加载备注。重新加载可能会消除该消息。其他成员加载页面时可能不会出现该消息。
* 页面无法加载某条已存储的备注。页面会一起加载您组织的所有备注，因此每个成员都会收到该消息。重新加载可能无法消除它。页面不会指明是哪条备注。

如果重新加载后消息仍然存在，上述警告仍然适用。联系您的 Anthropic 客户团队。为帮助区分原因，请询问另一位可以进行声明的成员是否也收到该消息。

有关撤销的其他代价，请参阅[撤销声明之前](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/refused-saves#before-you-clear-an-attestation)。

## 撤销声明之前

<Warning>
  撤销声明会删除其备注，包括您无法看到的备注。此操作无法撤消。
</Warning>

撤销还会终止仍在生效的声明。之后，页面并不总是提供再次对该控制项进行声明的方式。

可以在页面上进行声明的成员可以撤销声明。有关角色，请参阅 [Security posture 页面的角色](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/roles#how-it-works)中的表格。

在控制项的详细信息中，**Clear attestation** 位于声明所在行末尾的操作菜单中。某些声明使用带有垃圾桶图标的按钮代替菜单。自动控制项或仅供参考控制项上已终止的声明就是其中之一。

页面会要求您确认。除此列表之后所述的情况外，确认内容取决于您收到的消息：

* 如果您的组织无法看到该备注，确认内容不会提及该备注。
* 如果无法加载备注，确认内容会添加 "撤销还会删除任何无法加载的备注。" 对于自动控制项或仅供参考控制项上的已接受风险，该句会使用 "理由" 代替 "备注"。

有一种情况有所不同。该声明的值为“已接受风险”或“未通过”，并且位于自动控制项上。声明上的一条说明指出，由于该控制项的自动检查通过，该声明并非生效中。在这种情况下，确认内容不取决于您收到的消息。它会说明随该声明保存的任何备注都将被删除，并且撤销后无法恢复。它不会添加关于无法加载的备注的那句话。对于已接受风险，它会使用 "理由" 代替 "备注"。

活动源会记录此次撤销。该活动不会指明此次撤销删除了备注。
