---
title: 自托管 Claude Managed Agents 的 Git 仓库
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/git-repositories
description: 选择您的智能体可以从哪些 Git 主机克隆，以及可以推送到哪些分支。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

会话启动时可以在其沙箱中克隆您的 Git 仓库，以便智能体读取您的代码并推送更改。您的自托管 Claude Managed Agents 服务器会中继 Git 流量，并在传输过程中添加您的访问令牌，因此令牌永远不会进入沙箱。会话只能使用您允许的 Git 主机。

## 何时使用 Git 仓库

在以下情况下使用 Git 仓库：

* 希望智能体审查您的代码或回答有关代码的问题
* 希望智能体的更改位于您的团队可以审查的分支上

对于不在仓库中的文件，请改为[在会话中移入和移出数据](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/sandbox-files#move-data)。

## 允许 Git 主机

<Warning>
  智能体可以强制推送（force push）到您允许的任何分支，这可能会抹除该分支的历史记录。只有您的 Git 主机可以阻止强制推送，因此请在那里保护重要分支。
</Warning>

要让智能体从 GitHub 或其他 Git 主机克隆并推送到这些主机，请按照以下步骤操作：

1. 在您的[设置文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#where-settings-go)中，列出主机以及智能体可以推送到的分支：

   ```yaml
   git:
     allowed_hostnames:
       - github.com
     allowed_push_refs:
       - refs/heads/agent/
   ```

   以 `/` 结尾的条目涵盖其下的所有分支，因此此示例允许 `agent/fix-tests`，但不允许 `main`。如需只读访问，请省略 `allowed_push_refs`。

2. 如果主机名解析为私有地址，并且您控制其 DNS 记录，还需将其添加到 `git.private_hostnames` 中（不带端口）。如果 DNS 记录由其他人控制，请在步骤 1 和仓库 URL 中使用主机的 IP 地址。

3. 如果主机使用私有证书颁发机构，请[信任该颁发机构](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/mcp-servers#private-certificate-authority)。

4. [应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。

## 将仓库附加到会话

<Warning>
  任何可以向仓库提交的人都可以通过其 `.claude/skills` 目录中的技能来指示智能体。在附加仓库之前，请检查谁拥有提交权限。
</Warning>

创建会话时，添加一个 `github_repository` 资源，并提供仓库的 HTTPS URL 和访问令牌。任何 Git 主机都使用此资源类型。[访问 GitHub](https://platform.claude.com/docs/zh-CN/managed-agents/github) 中的请求（包括令牌轮换）在您的服务器上同样适用。

在您的提示中，告诉智能体要推送到哪个分支。您的服务器只有在拒绝一次推送后，才会向智能体告知允许的分支。

您的服务器不会刷新会话的克隆，因此请告诉智能体获取较新的提交。

## 确认推送

在将智能体的工作视为已保存之前，请在您的 Git 主机上检查该分支。对于被主机拒绝的推送，您服务器的 `git push ref` 日志行也可能显示 `outcome` 为 `ok`。

## 注意事项

* **智能体始终可以读取仓库的技能：** 将 `git.repository_skills` 设置为 `false` 只会阻止您的服务器将智能体引导至这些技能。
* **您的服务器直接连接到 Git 主机：** Git 流量不使用 `HTTPS_PROXY`，因此您的网络必须允许该连接。
* **部分 Git 功能不可用：** 智能体无法使用 SSH 或 Git LFS、推送标签或删除分支。请对照 [Git 设置和限制](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#git-repositories)检查您的仓库。

## 后续步骤

<CardGroup cols={2}>
  <Card title="访问 GitHub" icon="github-logo" href="https://platform.claude.com/docs/zh-CN/managed-agents/github">
    从您的客户端附加仓库并轮换令牌。
  </Card>

  <Card title="自托管 Claude Managed Agents 故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#repository-missing">
    了解沙箱中缺少某个仓库的原因。
  </Card>
</CardGroup>
