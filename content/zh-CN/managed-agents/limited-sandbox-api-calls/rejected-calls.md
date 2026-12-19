---
title: 从受限沙箱发起时会失败的 Claude API 调用
url: https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/rejected-calls
description: 从受限云沙箱发起时会失败的 Claude API 调用、它们的错误、这些错误的生效时间，以及不受影响的相关调用。
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

下表中的调用从 `limited` 云沙箱发起时会失败。这些表格并未列出 API 拒绝的所有调用。[Claude API 限制的工作原理](https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls#how-the-claude-api-restrictions-work)定义了会话所属组织和其他组织。

## 错误的生效时间

在 2026 年 12 月 14 日之前，只有标记为"已失败"的错误生效。其他错误将从该日期起分阶段应用于沙箱，因此即使某个列出的调用目前仍然可用，也请将其迁移。

## 使用任何组织的密钥都会失败的调用

如果某个单元格列出了两个错误，则该调用可能返回其中任意一个。

| 调用的作用 | 使用会话所属组织的密钥时的错误 | 使用其他组织的密钥时的错误 |
| ----- | ----- | ----- |
| 兑换[回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit)（部分 Messages API 请求） | 400 | 400 或 403 |
| 创建或更新智能体、会话、环境或[部署](https://platform.claude.com/docs/zh-CN/managed-agents/scheduled-deployments) | 400 | 400 或 403 |
| 发送会话事件，或运行或取消暂停部署 | 400 | 400 或 403 |
| 向会话[添加文件](https://platform.claude.com/docs/zh-CN/managed-agents/files#managing-files-on-a-running-session)或[轮换仓库的令牌](https://platform.claude.com/docs/zh-CN/managed-agents/github#managing-repositories-on-a-running-session) | 400 | 400 或 403 |
| 创建或更新 `mcp_oauth` [vault 凭据](https://platform.claude.com/docs/zh-CN/managed-agents/vaults)并包含 `refresh` (csharp, go: `Refresh`) 块 | 403（已失败） | 403（已失败） |
| 创建 `mcp_oauth` 或 `static_bearer` vault 凭据或更新其 `auth` (csharp, go: `Auth`)，且不包含 `refresh` (csharp, go: `Refresh`) 块 | 403（于稍后日期开始） | 403 |
| 创建 `environment_variable` vault 凭据或更新其 `auth` (csharp, go: `Auth`) | 403（于稍后日期开始） | 403 |
| 创建或更新 vault，或以任何其他方式创建或更新 vault 凭据，例如仅更改其 `display_name` (java, php: `displayName`; csharp, go: `DisplayName`) 或 `metadata` (csharp, go: `Metadata`) | 403（于稍后日期开始） | 403 |
| [验证 `mcp_oauth` vault 凭据](https://platform.claude.com/docs/zh-CN/managed-agents/vaults#diagnose-an-o-auth-refresh-failure) | 400（已失败） | 400 或 403（已失败） |
| 创建、更新或删除[记忆存储](https://platform.claude.com/docs/zh-CN/managed-agents/memory)或记忆、归档记忆存储，或脱敏记忆版本 | 403（已失败） | 403（已失败） |

## 使用其他组织的密钥时会失败的调用

当密钥属于其他组织时，这些调用也会失败。"其他"指前面各行未列出的调用。

| 从沙箱发起的调用 | 错误 |
| ----- | ----- |
| 文件上传和下载请求 | 404 |
| 其他 Files API 请求，以及 Messages API、Message Batches API、Models API 和类似请求 | 403 |
| 针对智能体、会话、环境或部署的其他请求，包括读取 | 403 |
| 读取或归档 vault 或 vault 凭据的请求 | 403 |
| 读取记忆存储、记忆或记忆版本的请求 | 403 |
| [触发 Claude Code 例程](https://platform.claude.com/docs/zh-CN/api/claude-code/routines-fire)的请求（例程的令牌视为密钥） | 403 |

## 不受这些错误影响的调用

使用会话所属组织的密钥时，不受表中错误影响的调用包括：

* 读取或归档智能体、会话、环境或部署的请求
* 删除会话或环境的请求
* 读取或删除会话资源的请求
* 读取、归档或删除 vault 或 vault 凭据的请求

<Warning>
  请勿从沙箱中归档或删除 vault 或 vault 凭据来替换它。执行该调用后，该凭据（或 vault 中的每个凭据）将无法再使用，而创建替换项[使用任何密钥都可能失败](https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/rejected-calls#calls-that-fail-with-a-key-from-any-organization)。请从您自己的机器、CI 或服务器发起这两个调用。
</Warning>

表中有关记忆存储的行仅适用于 Claude API 调用。在每个存储的访问模式允许的范围内，智能体仍可读写挂载在 `/mnt/memory/` 下的记忆存储中的文件。有关挂载的工作原理，请参阅[智能体如何访问记忆](https://platform.claude.com/docs/zh-CN/managed-agents/memory#how-the-agent-accesses-memory)。

## API 密钥以外的凭据

表中调用的结果取决于凭据的类型：

* **Claude API 访问令牌：** 这些令牌在与 API 密钥相同的情况下失败。
* **自托管 worker 凭据：** 在 `limited` 云沙箱内运行的[自托管 worker](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-workers) 会将其工具结果作为会话事件发送。这些调用的失败情况如[使用任何组织的密钥都会失败的调用](https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/rejected-calls#calls-that-fail-with-a-key-from-any-organization)中的会话事件行所示。
* **来自其他组织的其他 Claude 凭据：** 这些凭据在表中的每个调用上也都会失败。

## 有关 Claude API 限制的更多信息

<CardGroup cols={3}>
  <Card title="受限沙箱中的 Claude API 限制" icon="shield" href="https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls">
    检查这些限制是否影响您的沙箱代码
  </Card>

  <Card title="将 Claude API 调用移出受限沙箱" icon="arrow-right" href="https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/migration">
    在您的沙箱代码中找到这些调用并将其迁移
  </Card>

  <Card title="排查从受限沙箱发起的 Claude API 调用问题" icon="wrench" href="https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/troubleshooting">
    将错误与其原因和修复方法对应起来
  </Card>
</CardGroup>
