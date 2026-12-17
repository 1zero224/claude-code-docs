---
title: 自托管 Claude Managed Agents 的计划部署
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/scheduled-deployments
description: 检查定时运行是否在您的服务器上启动，查看它们使用谁的访问权限，并停止离职人员的运行。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

“Scheduled deployment”（计划部署）会在设定的时间运行智能体，因此重复性工作无需任何人启动即可进行。对于每次运行，您的自托管 Claude Managed Agents 服务器都会启动一个新会话。

## 何时使用计划部署

在以下情况下使用计划部署：

* 有重复性的工作，例如每晚生成的报告
* 希望智能体按计划运行，而无需维护您自己的调度器

如果您自己的授权服务取代了内置角色，则计划部署不可用，现有的计划部署会在没有任何告警的情况下停止运行。请改用 cron 等调度器来[启动每个会话](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#start-a-session)。

## 创建计划部署

<Warning>
  您的服务器不会归档已完成运行的会话。在 Kubernetes 上，除非您更改 `sandbox.workspace.size`，否则每个会话都会保留一个 10 GiB 的卷。按 10 GiB 计算，每小时运行一次的计划每天会增加 240 GiB，直到您[释放会话的卷](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#free-a-sessions-volume)。
</Warning>

[将您的客户端指向您的服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#point-your-client-at-your-server)，然后像在托管服务上一样[创建计划部署](https://platform.claude.com/docs/zh-CN/managed-agents/scheduled-deployments#create-a-scheduled-deployment)。您的服务器仅接受用户消息作为初始事件，仅接受记忆存储作为资源。因此，计划部署无法使用代码仓库或上传的文件。

您创建计划部署时所用的凭据决定了其运行可以访问的内容：

* **个人登录：**&#x8FD0;行以该人员的身份执行，并具有 `user` 角色的默认访问权限，即使该人员是管理员也是如此。如果运行需要其他人的子智能体、技能或记忆存储，您的服务器会保存该计划部署，但会拒绝每次运行。
* **服务器 API 密钥：**&#x8FD0;行具有管理员的访问权限，并且在您更换密钥后仍会继续。

只有创建者可以更新计划部署、取消暂停或手动运行它。管理员可以读取、暂停或归档任何人的计划部署。

## 检查运行是否启动

当计划使用的某些内容（例如 vault）被归档或缺失时，您的服务器会拒绝该运行并暂停该计划。使用服务器 API 密钥[列出出错的运行](https://platform.claude.com/docs/zh-CN/managed-agents/scheduled-deployments#deployment-runs)。根据每个错误来[修复停止启动会话的计划部署](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#scheduled-runs-fail)。

要在定时运行未启动任何会话时收到告警，请先[将服务器的指标发送到 Prometheus](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-data-and-access#where-the-log-traces-and-metrics-go)。然后，从您版本归档中的 `monitoring/prometheus-alerts.yaml` 加载 `CMAScheduledRunsMissed` 规则。告警触发时，在服务器日志中查找 `deployment_id` 以找到对应的计划部署。

只要会话启动，运行即视为成功，即使之后模型调用失败也是如此。要确认智能体已完成工作，请查看会话历史记录。

## 停止离职人员的运行

当某人离职或失去其角色时，其计划部署会继续以其名义启动会话。要永久停止这些运行，请以管理员身份按以下步骤操作：

1. 在您的身份提供商中查找该人员的 subject。除非您[将 `subject_claim` 设置为其他值](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#issuer-entries)，否则它就是其 `sub` 声明。
2. 在 `created_by_ids[]` 查询参数中使用经过百分号编码的 subject 来[列出计划部署](https://platform.claude.com/docs/zh-CN/api/beta/deployments)。同时发送 `managed-agents-2026-04-01` 和 `self-hosted-2026-12-01` 两个 beta，否则您的服务器会列出所有人的计划部署。
3. 检查每个结果是否都将该人员列为创建者。
4. [归档该人员创建的每个计划部署](https://platform.claude.com/docs/zh-CN/managed-agents/scheduled-deployments#managing-deployment-lifecycle)。

如果该人员还拥有服务器 API 密钥，请检查使用该密钥创建的计划部署。要列出它们，请使用 `server` 作为 subject。

## 延迟和跳过的运行

在以下情况下，运行可能会延迟启动或根本不启动：

| 情况 | 结果 |
| ----- | ----- |
| 所有服务器都繁忙 | 运行最多等待 30 分钟，以便优先处理人员的消息，然后再启动。在此期间多次到期的计划只运行一次。 |
| 运行遇到临时错误，例如速率限制 | 您的服务器每 2 分钟重试一次，最长持续一小时。运行频率高于每小时一次的计划不会重试。 |
| 所有服务器都宕机 | 故障恢复后，只有最近一次错过的运行会启动，且仅当其延迟不到一小时时才会启动。 |

要查找被跳过的运行，请在服务器日志中搜索 `skipped a deployment's scheduled runs`。如果繁忙的服务器经常延迟运行，请增加服务器或提高 `scheduler.max_concurrent_turns`。

## 注意事项

* **运行可能会停下来等待人员：**&#x7B49;待审批可能会占用一个 worker 一小时。请为智能体提供无需审批的工具，并在运行的第一条消息中说明没有人会回答问题。
* **恢复备份可能会重新启动计划：**&#x6062;复会撤销之后的暂停和归档操作，因此请在启动服务器之前[暂停已恢复的计划](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/restore-a-backup#schedules-and-workflows)。

## 后续步骤

<CardGroup cols={2}>
  <Card title="计划部署" icon="arrows-clockwise" href="https://platform.claude.com/docs/zh-CN/managed-agents/scheduled-deployments">
    编写计划，为每次运行设置预算，并手动启动运行。
  </Card>
</CardGroup>
