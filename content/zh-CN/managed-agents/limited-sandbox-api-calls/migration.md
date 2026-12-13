---
title: 将 Claude API 调用移出受限沙箱
url: https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/migration
description: 找到受限云沙箱中的密钥和 Claude API 调用，将这些调用移出，并移除其他组织的密钥。
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

## 谁需要迁移

如果您的 `limited` 云沙箱中的代码调用了 Claude API，请按照以下步骤操作，因为 Claude API 会拒绝其中的部分调用。在 2026 年 12 月 14 日之前，它仍接受许多[从受限沙箱发起时会失败的 Claude API 调用](https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/rejected-calls)，因此请在该日期之前将这些调用移出。

执行这些步骤时，请将 Claude API 访问令牌和其他 Claude 凭据也包括在内。[API 密钥以外的凭据](https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/rejected-calls#credentials-other-than-api-keys)在所列调用上同样可能失败。

## 查找并移出调用

<Steps>
  <Step title="查找密钥及使用这些密钥的代码">
    搜索您的会话所使用的文件、代码仓库、智能体提示和部署：

    | 凭据 | 搜索内容 |
    | ----- | ----- |
    | API 密钥和 Claude Code 例程令牌 | `ANTHROPIC_API_KEY`、`sk-ant-`、`claude_code/routines` |
    | Claude API 访问令牌 | `ANTHROPIC_AUTH_TOKEN`、`ANTHROPIC_PROFILE`、`fdrl_` |
    | 自托管 worker 凭据 | `ANTHROPIC_ENVIRONMENT_KEY`、`ANTHROPIC_WORK_SECRET` |

    有关 SDK 从何处读取访问令牌，请参阅[凭据优先级](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#credential-precedence)。

    此外，请检查您的 [vault 凭据](https://platform.claude.com/docs/zh-CN/managed-agents/vaults)中是否有来自任何 Claude 组织的 API 密钥。然后，找到在沙箱中使用每个密钥调用 Claude API 的代码。
  </Step>

  <Step title="检查每个密钥归哪个组织所有">
    <Warning>
      不要测试您的代码发送到 `/v1/claude_code/routines/` URL 的令牌。它是 Claude Code 例程令牌，有效的请求会启动一次运行。
    </Warning>

    找到拥有每个密钥的组织的 ID：

    * **例程令牌：** 它属于拥有该例程的 claude.ai 组织。切换到该组织，并在 [claude.ai > Settings > Account](https://claude.ai/settings/account) 中找到 **Organization ID**，或询问该例程的所有者。
    * **任何其他密钥：** 从沙箱外部调用 Claude API，并读取 `anthropic-organization-id` [响应标头](https://platform.claude.com/docs/zh-CN/api/overview#response-headers)。

    在 Claude Console 中，于[组织设置](https://platform.claude.com/settings/organization)中找到会话所属组织（即运行该会话的组织）的 **Organization ID**。如果两个值不同，则该密钥归其他组织所有。
  </Step>

  <Step title="列出需要移出的调用">
    请将来自沙箱的以下调用包括在内，即使它们目前仍可正常工作：

    * 每个使用其他组织密钥的调用
    * [使用任何组织的密钥都会失败的调用](https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/rejected-calls#calls-that-fail-with-a-key-from-any-organization)中的每个调用
  </Step>

  <Step title="将调用移出沙箱">
    <Warning>
      不要用会话所属组织的 API 密钥或访问令牌来替换其他组织的密钥。智能体的工具设置、审批和预算不适用于沙箱代码使用此类凭据发起的调用。
    </Warning>

    如何替换调用取决于其用途：

    * **智能体在会话期间需要其结果的调用：** 通过一个范围狭窄的[自定义工具](https://platform.claude.com/docs/zh-CN/managed-agents/tools#custom-tools)发起这些调用，该工具由您的应用程序运行并检查其输入。有关此类工具的更多信息，请参阅安全指南中的[让不受信任的输入远离强大的工具](https://platform.claude.com/docs/zh-CN/managed-agents/secure-deployment#keep-untrusted-input-away-from-powerful-tools)部分。
    * **在智能体之间传递工作的调用：** 如果这些智能体可以在会话所属组织中运行，并能安全地共享一个沙箱、其文件及其 vault 凭据，您可以改用[多智能体编排](https://platform.claude.com/docs/zh-CN/managed-agents/multiagent-orchestration#how-it-works)。否则，请使用此列表中的其他选项。
    * **来自自托管 worker 的调用：** 在您自己的基础设施上运行[自托管 worker](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-workers)。
    * **所有其他调用，包括保存 vault 凭据的调用：** 从您自己的机器、CI 或服务器发起这些调用。不要在沙箱中通过归档或删除 vault 或 vault 凭据来替换它。如果该调用成功，旧的 vault 凭据将无法再次使用，即使保存其替换凭据的调用失败也是如此。
  </Step>

  <Step title="移除其他组织的密钥">
    从您在步骤 1 中检查过的位置，移除每个归其他组织所有的 API 密钥。
  </Step>

  <Step title="检查结果">
    重复步骤 1 中的搜索。确认没有沙箱代码发起您列表中的调用，并且不再残留任何其他组织的 API 密钥。
  </Step>
</Steps>

## 移除会话所属组织的密钥

上述步骤会保留会话所属组织的密钥。请将其作为一项单独的工作，把这些密钥剩余的调用移出，并同样移除这些密钥，即使它们位于 vault 中。有关原因，请参阅安全指南中的[将凭据保存在保管库中](https://platform.claude.com/docs/zh-CN/managed-agents/secure-deployment#keep-credentials-in-vaults)部分。

## 有关 Claude API 限制的更多信息

<CardGroup cols={3}>
  <Card title="受限沙箱中的 Claude API 限制" icon="shield" href="https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls">
    检查这些限制是否会影响您的沙箱代码
  </Card>

  <Card title="排查从受限沙箱发起的 Claude API 调用问题" icon="wrench" href="https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/troubleshooting">
    将错误与其原因和修复方法对应起来
  </Card>

  <Card title="从受限沙箱发起时会失败的 Claude API 调用" icon="list" href="https://platform.claude.com/docs/zh-CN/managed-agents/limited-sandbox-api-calls/rejected-calls">
    查找会失败的调用、其错误以及这些错误何时适用
  </Card>
</CardGroup>
