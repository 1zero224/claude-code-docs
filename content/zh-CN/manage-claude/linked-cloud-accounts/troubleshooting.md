---
title: 已关联云账户故障排除
url: https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts/troubleshooting
description: 修复在 Verification Portal 中无法验证或关联的 AWS 账户、Google Cloud 项目或 Azure 订阅。
---

查找您在[关联云账户](https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts/setup)时在 Verification Portal 中或在您的云中看到的内容。

## 关联时门户显示“Couldn’t verify access”（无法验证访问权限）

请等待一分钟，然后点击 **Try again**（重试）。您的云可能需要这么长时间才能应用设置。

如果验证仍然失败，请逐一排查门户在该消息下方列出的可能原因。要再次查看设置，请点击 **Back to instructions**（返回说明）。如果门户列出的原因都不符合，请检查以下内容：

* **AWS：** 询问您的 AWS 管理员，是否有"resource control policy"（资源控制策略）阻止您的 AWS 组织之外的主体代入角色。
* **Microsoft Azure：** 如果有人以其他方式（例如在 Azure 门户中）为 Anthropic 的应用授予了 Reader 角色，请删除该角色分配。然后，请订阅所有者再次运行 Verification Portal 两条命令中的第二条。

## 状态不是 Linked（已关联）

从 **Linked accounts**（已关联账户）页面打开该账户，并根据其状态进行操作：

| 状态 | 操作 |
| ----- | ----- |
| **Waiting for verification**（等待验证） | 点击 **Continue verification**（继续验证）。该账户尚未关联。 |
| **Verification failed**（验证失败） | 点击 **Retry verification**（重试验证）。该账户尚未关联。 |
| **In progress**（进行中） | 请等待。该账户已关联，Anthropic 仍在与其共享您现有的用户配置文件。 |
| **Taking longer than expected**（耗时超出预期） | 该账户已关联，但与其共享您现有用户配置文件的过程已停滞。如果该状态持续存在，请联系您的客户团队或 [Anthropic 支持](https://support.claude.com/en/articles/9015913-how-to-get-support)。 |

在验证成功之前，此次尝试仅保存在您的浏览器中，因此其他管理员看到的该账户为未关联状态。

## Google Cloud 命令显示“do not belong to a permitted customer”

请您的 Google Cloud 组织管理员允许此项目向 Anthropic 的验证器服务账户授予角色，该服务账户的名称会在命令中给出。然后，再次运行该命令。如果您的策略只能允许整个组织，请向您的 Anthropic 客户团队索取需要允许的 ID。

“Domain-restricted sharing policy”（网域限制共享策略）仅允许向您组织的成员授予 IAM 权限，对该策略的更改最多可能需要 15 分钟才能生效。该错误也可能显示为“not in permitted organization”。

## 门户显示“This account is already linked somewhere else”（此账户已在其他位置关联）

检查是否有您的其他组织持有该关联。要转移该账户，请联系您的客户团队或 [Anthropic 支持](https://support.claude.com/en/articles/9015913-how-to-get-support)。一个账户同一时间只能在一个位置关联，因此重试并无帮助。

## 门户验证了 Azure 订阅但未关联该订阅

请保持 Azure 中的设置不变，因为访问权限已通过验证。如果您自己的客户通过您的产品使用 Claude，请不要再次关联。请联系您的客户团队，并参阅[如果您使用 Microsoft Foundry](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#microsoft-foundry)，了解需要向他们发送哪些信息。否则，请根据消息进行操作：

| 消息 | 操作 |
| ----- | ----- |
| “No Claude usage found in Microsoft Foundry for this subscription”（在 Microsoft Foundry 中未找到此订阅的 Claude 使用情况） | 确认您在此订阅中使用了 Claude。如果此处未部署任何 Claude 模型，请部署一个并再次关联。否则，请联系您的客户团队。 |
| “Claude usage in this subscription is already linked somewhere else”（此订阅中的 Claude 使用情况已在其他位置关联） | 再关联一次该订阅。如果您收到相同的消息，请联系您的客户团队。 |
| “This subscription couldn’t be linked”（无法关联此订阅） | 联系您的客户团队，并向他们提供订阅 ID。 |

## 门户显示“Account limit reached”（已达到账户上限）

请联系您的客户团队或 [Anthropic 支持](https://support.claude.com/en/articles/9015913-how-to-get-support)以关联更多账户。您的组织在您所选的云上已关联了可关联的最大数量的账户。

## 门户显示“Admin access needed”（需要管理员访问权限）

确认您已登录到要从中进行关联的组织。如果没有，请[在正确的组织中打开门户](https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts/setup#open-the-portal)。如果已登录，并且您拥有[可以关联账户的角色](https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts/setup#before-you-begin)，请点击 **Try again**。否则，请让拥有该角色的人员关联该账户。

## 门户显示“You have view-only access here”（您在此处仅有查看权限）

请让一位在门户中与您的组织相关联的每个组织中都担任管理员的人员来关联该账户，或联系 [Anthropic 支持](https://support.claude.com/en/articles/9015913-how-to-get-support)。该页面不会为您显示 **Link account**（关联账户）按钮。请不要为了获得该按钮而切换到其他组织，因为之后您无法转移该关联。

## 刷新时显示“Couldn’t verify access”（无法验证访问权限）

当您[刷新已关联的账户](https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts#refresh-a-linked-account)并收到此消息时，请重新授予访问权限：

1. 在 **Linked accounts** 页面上，点击 **Link account** 并输入同一个账户。对于 Google Cloud 项目，请输入项目 ID，而不是页面上列出的编号。
2. 运行门户显示的设置，点击 **I’ve granted access**（我已授予访问权限），然后点击 **Verify**（验证）。

访问权限可能已被移除、以门户不再接受的方式设置，或者从未设置。在此期间，该账户保持关联状态。如果您点击 **下一步** 时门户显示“Account limit reached”（已达到账户上限），请联系 [Anthropic 支持](https://support.claude.com/en/articles/9015913-how-to-get-support)，并说明该账户已关联。

## 刷新未能关联 Claude Platform 组织

请根据消息进行操作：

| 消息 | 操作 |
| ----- | ----- |
| “No Claude Platform organization was found for this account”（未找到此账户的 Claude Platform 组织） | 如果您最近创建了该组织，请在几分钟后再次点击 **Refresh**（刷新）。 |
| “The Claude Platform organization on this account is already managed under another Verification Portal profile”（此账户上的 Claude Platform 组织已由另一个 Verification Portal 配置文件管理） | 以该组织管理员的身份登录，或联系 [Anthropic 支持](https://support.claude.com/en/articles/9015913-how-to-get-support)。 |

## 获取更多帮助

请联系您的 Anthropic 客户团队或 [Anthropic 支持](https://support.claude.com/en/articles/9015913-how-to-get-support)。请提供您组织的名称、账户的 ID 以及您收到的确切消息。

## 有关已关联云账户的更多信息

<CardGroup cols={2}>
  <Card title="已关联的云账户" icon="link" href="https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts">
    决定是否关联，并开启计划访问权限
  </Card>

  <Card title="关联云账户" icon="settings" href="https://platform.claude.com/docs/zh-CN/manage-claude/linked-cloud-accounts/setup">
    指定账户、授予验证访问权限并进行验证
  </Card>
</CardGroup>
