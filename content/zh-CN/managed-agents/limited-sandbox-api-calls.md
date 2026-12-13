---
title: 受限沙箱中的 Claude API 限制
url: https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls
description: 检查 Claude API 是否会拒绝来自您的受限云沙箱的调用、错误是什么样子，以及如何处理这些错误。
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

假设您的智能体在具有 `limited` 网络的云沙箱中运行一个脚本，该脚本使用来自您公司第二个 Claude 组织的密钥调用 Messages API。尽管密钥有效且 `api.anthropic.com` 是允许的主机，该调用仍会失败并返回 403 错误。

Claude API 会拒绝部分来自具有 [`limited` 网络](https://platform.claude.com/docs/zh-CN/managed-agents/environments#networking)的云沙箱的调用。要让这些调用继续正常工作，请将它们移出沙箱。在 2026 年 12 月 14 日之前，API 会接受其中许多调用（包括示例中的调用），因此请在该日期之前完成迁移。

## Claude API 限制何时会影响您

如果 `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) 允许沙箱中的代码访问 `api.anthropic.com`，并且该代码调用了 Claude API，则 Claude API 限制适用。例如，在以下情况下这些限制会产生影响：

* 在沙箱代码中使用来自另一个 Claude 组织的密钥或令牌
* 从沙箱代码创建或更新智能体、会话、环境或部署
* 通过沙箱代码中的 API 调用保存 vault 凭据或更改记忆存储
* 从沙箱代码兑换回退抵扣
* 在沙箱内运行自托管 worker

## Claude API 限制的工作原理

调用是否失败取决于它执行的操作以及哪个 Claude 组织拥有其 API 密钥：

* **会话所属组织：** 运行该会话的组织，包括其所有工作区。
* **其他组织：** 任何其他 Claude 组织，包括您公司拥有的第二个组织。

有些调用无论使用哪个组织的密钥都会失败。另一些调用则在密钥属于其他组织时失败：

| 来自沙箱的示例调用 | 来自会话所属组织的密钥 | 来自其他组织的密钥 |
| ----- | ----- | ----- |
| 删除记忆存储 | 失败 | 失败 |
| 读取会话 | 不受影响 | 失败 |

有关调用列表、其错误以及错误何时适用，请参阅[从受限沙箱发起时会失败的 Claude API 调用](https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/rejected-calls)。

## 您会看到什么

列出的调用会返回 400、403 或 404 错误。开头示例中的 Messages API 调用会返回 403 错误，消息如下：

```text wrap
Access restricted by network policy. Contact IT Administrator.
```

要将其他消息与对应的调用和修复方法匹配，请参阅[排查从受限沙箱发起的 Claude API 调用问题](https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/troubleshooting)。

## 应该怎么做

<Warning>
  请勿将其他组织的密钥替换为来自会话所属组织的 API 密钥或访问令牌。原因请参阅[查找并移出调用](https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/migration#find-and-move-the-calls)的第 4 步。
</Warning>

找出受这些限制影响的调用，并将它们移出沙箱。[将 Claude API 调用移出受限沙箱](https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/migration)提供了具体步骤以及每类调用的替代方案。

## 注意事项

* **当前可用的调用可能仍需迁移：** 某些错误会分阶段在沙箱中生效，详见[错误的生效时间](https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/rejected-calls#when-the-errors-apply)。
* **其他凭据也可能失败：** Claude API 访问令牌和其他 Claude 凭据在列出的调用上也可能失败。有关每种凭据，请参阅[API 密钥以外的凭据](https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/rejected-calls#credentials-other-than-api-keys)。
* **已挂载的记忆存储可继续使用：** 记忆存储限制仅适用于 Claude API 调用。有关智能体仍然可以执行的操作，请参阅[不受这些错误影响的调用](https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/rejected-calls#calls-that-these-errors-do-not-affect)。

## 有关 Claude API 限制的更多信息

<CardGroup cols={3}>
  <Card title="将 Claude API 调用移出受限沙箱" icon="arrow-right" href="https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/migration">
    在沙箱代码中找到这些调用并迁移它们
  </Card>

  <Card title="排查从受限沙箱发起的 Claude API 调用问题" icon="wrench" href="https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/troubleshooting">
    将错误与其原因和修复方法对应起来
  </Card>

  <Card title="从受限沙箱发起时会失败的 Claude API 调用" icon="list" href="https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/rejected-calls">
    查询会失败的调用、其错误以及错误何时适用
  </Card>
</CardGroup>
