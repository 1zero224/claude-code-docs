---
title: 风险检测故障排除
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/troubleshooting
description: 修复无法运行或无法完成的风险检测检查，以及未送达的电子邮件。
---

本页列出了当[风险检测](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection)无法正常工作时，您服务器上的控制台、电子邮件和服务器日志所显示的内容。

## 在进行任何更改之前

在重启服务器之前，请先搜索服务器日志。在 Docker Compose 上，运行 `docker compose logs migrate cma-server`。在 Kubernetes 上，运行 `kubectl -n cma-server logs -l anthropic.com/role=server --tail=-1 --prefix`。

仅在未设置任何 `ANTHROPIC_`、`CMA_`、`SSL_CERT_` 或代理变量的终端中运行 `docker compose up`。使用与启动该堆栈时相同的 `COMPOSE_FILE` 值或 `-f` 选项。

## 检查

### 控制台中没有风险检测

检查以下原因：

* **授权服务：**&#x5982;果您使用自己的授权服务，风险检测将处于关闭状态。
* **租户：**&#x5728;设置为多租户或拒绝无工作区调用的服务器上，风险检测处于关闭状态。启动日志中会包含 `risk_detection.serve stays off`。
* **版本：**[升级您的服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade)到包含风险检测的版本。
* **设置：**&#x5982;果 `risk_detection.serve` 为 `false`，请将其从设置文件中删除，然后[应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。在 Docker Compose 上，如果 `.env` 设置了 `CMA_RISK_DETECTION__SERVE`，请删除该行，然后按照 [Docker Compose 重启步骤](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/email#set-up-email)操作。
* **数据库表：**&#x5982;果启动日志中包含 `the database has not applied`，请重新运行迁移。在 Kubernetes 上，[应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)即会运行迁移。在 Docker Compose 上，运行 `docker compose up -d`，然后运行 `docker compose restart cma-server`。否则，运行 `cma-server migrate`，然后重启服务器。
* **数据库权限：**&#x5982;果启动日志中包含 `lacks privileges` 或 `could not be checked`，则服务器的数据库角色需要对新表拥有权限。在 Kubernetes 上，将 values 文件中的 `migrate.grantTo` 设置为该角色的名称，然后[应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。如果您自行运行 `cma-server migrate`，请将 `CMA_STORE__MIGRATE_GRANT_TO` 设置为服务器的角色，并以拥有这些表的角色运行该命令。然后重启服务器。
* **代理：**&#x786E;保每个代理都会传递 `/cma-server/console/features` 以及调用方的 `Authorization` 标头。

### 页面显示"Last check couldn’t start"

在服务器日志中查找原因。服务器的设置阻止了检查，例如因为 `inference.provider` 为 `gateway`。请参阅[可用性详情](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/settings-and-limits#availability-details)。如果之前有检查已完成，页面会改为显示 **Failed**。

### 页面显示"Failed"或"Last check didn’t finish"

点击 **Run check**，或等待下一次检查。如果再次失败，请在服务器日志中搜索 `call failed`，其中 `status` 是您的推理提供商返回的响应。检查服务器的推理凭据能否调用 `claude-haiku-5-5`，以及您是否满足[提供商的要求](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/settings-and-limits#availability-details)。

如果服务器在检查运行期间关闭，检查也会失败。如果 **Failed** 标签的工具提示说明服务器的设置阻止了检查，请在服务器日志中查找原因。

### 页面显示"Risk detection limit reached"

等到 UTC 时间凌晨 12:00，届时[每日支出限额](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/pricing#controlling-spend)会重置。然后点击 **Run check**，或等待每日检查。页面也可能显示 **Couldn’t check any sessions**。为了不超出限额，管理员可以选择更少的智能体。

### 检查一直无法完成

等待其清除。如果服务器在检查期间崩溃，该检查会阻止新的检查，并在其开始 20 小时后清除。关闭再开启风险检测并不能清除它。在此之前，服务器日志中可能会显示 `waits for an open run`。

### 部分会话未被审查

在服务器日志中搜索 `call failed`、`no usable reply`、`session not reviewed` 和 `session left out`。这些日志行会列出相应的会话。页面仅显示一个计数，例如 **Last checked 6 of 9 sessions**。如果差距不断扩大，服务器可能已失去对模型的访问权限。如果会话过大或检查达到了限额，这些会话也会被排除在外。

## 电子邮件

### 被标记的会话没有收到电子邮件

只有当每日检查发现新的高风险会话时，风险检测才会针对被标记的会话发送电子邮件。失败或达到支出限额的检查不会发送电子邮件。对于每日检查在服务器没有 `mail` 设置时发现的会话，风险检测永远不会发送电子邮件。对于您已忽略的会话，仅当后续审查再次标记它时，风险检测才会发送电子邮件。如果重启导致每日检查失败，电子邮件将等到下一次每日检查时发送。如果本应发送电子邮件，请[发送一封测试电子邮件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/email#check-the-result)，并在服务器日志中搜索 `risk detection email` 和 `refused some addresses`。

### 电子邮件中没有指向控制台的链接

设置 `console.url`，然后[应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。请参阅[电子邮件设置](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/email#email-settings)。

## 已暂停的智能体

### 智能体在您恢复后再次被暂停

该智能体仍然符合[自动暂停智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection#pause-agents-automatically)中的规则，因此下一次检查可能会再次暂停它。

### 您无法恢复智能体

请联系管理员。只有管理员才能恢复被风险检测或管理员暂停的智能体。如果智能体页面上没有 **Resume**，则服务器上的风险检测可能处于关闭状态。请参阅[控制台中没有风险检测](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/troubleshooting#risk-detection-isnt-in-the-console)。

## 设置错误

服务器日志会显示包含以下文本的消息。`check-mail` 命令也会显示与邮件相关的消息。修复后，请按照[设置电子邮件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/email#set-up-email)中的说明重启服务器。

| 消息 | 修复方法 |
| ----- | ----- |
| `mail.port: 465 is a port for TLS from the first byte` | 使用端口 `587`。 |
| `mail.username is set and the mail password is not` | 设置 `CMA_MAIL__PASSWORD`，或删除 `mail.username`。 |
| `the CMA_MAIL__PASSWORD environment variable is set and mail.username is not` | 设置 `mail.username`，或删除该变量。 |
| `must be one plain email address` | 写成 `local@domain`，不带显示名称。 |
| `the server does not offer the upgrade` | 使用支持 STARTTLS 的邮件服务器或端口。 |
| `the certificate is signed by an authority this host does not trust` | 使用由您的服务器信任的证书颁发机构签发的证书。若要信任您自己的证书颁发机构，请参阅[信任您自己的证书颁发机构](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/email#trust-your-own-certificate-authority)。 |
| `the certificate is not valid for the configured host` | 将 `mail.host` 设置为证书上的名称。 |
| `the server offers no sign-in form this sender can use` | 在邮件服务器上启用 `PLAIN` 或 `LOGIN` 登录方式。 |
| `the server answered 535` | 修正 `mail.username` 或密码。 |
| `i/o timeout`、`connection refused` 或 `lookup` | 检查 `mail.host` 和 `mail.port`，并确认您的服务器可以直接访问它们。 |
| `a key is written twice` | 合并设置文件中两个同名的部分。 |
| `console.url is not an https URL` | 使用 `https` 地址。 |
| `console.url carries a path` | 仅提供协议、主机和端口。 |
