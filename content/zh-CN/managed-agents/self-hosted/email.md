---
title: 电子邮件
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/email
description: 将您的自托管 Claude Managed Agents 服务器连接到 SMTP 服务器，以便它能够发送风险检测警报，并在暂停智能体时通知您。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

当每日检查发现新的高风险会话，以及风险检测暂停智能体时，[风险检测](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection)会向您发送电子邮件。在开启风险检测之前，请先在服务器上一次性设置好电子邮件。

## 开始之前

* **包含风险检测功能的自托管 Claude Managed Agents 版本：** 请先[升级每台服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade)。
* **一台 SMTP 服务器：** 它必须提供 STARTTLS，并使用您的服务器信任的证书。您可以[信任您自己的证书颁发机构](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/email#trust-your-own-certificate-authority)。除非您设置了[其他端口](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/email#email-settings)，否则您的服务器必须能够通过端口 587 直接访问它。

## 设置电子邮件

1. 将您的 SMTP 服务器添加到[设置文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#where-settings-go)中。每封电子邮件都会发送到 `recipients` 中的所有地址，并且每个收件人都能看到其他收件人。电子邮件中的链接指向 `console.url` 中的地址。

   ```yaml
   mail:
     host: smtp.example.com
     from: cma-server@example.com
     recipients:
       - alerts@example.com
     username: mailer
   console:
     url: https://cma.example.com
   ```

   如果该文件中已有 `console` 部分，请将 `url` 添加到其中。如果文件中有两个 `console` 部分，服务器将无法启动。在 Kubernetes 上，请将这些设置放在现有 `server` 块的 `config` 下。对于两个同名的块，Helm 只保留最后一个，并且不会显示任何错误。使用快速入门中的模拟登录提供商时，该文件为 `compose.config.oidc.yaml`。

2. 在服务器的环境中将密码设置为 `CMA_MAIL__PASSWORD`。如果 SMTP 服务器不需要登录，请删除 `username`，并且不要设置密码。

   <Tabs>
     <Tab title="Docker Compose">
       将密码用单引号括起来添加到 `.env` 中。密码中的单引号请写作 `\'`。密码不能以反斜杠结尾，单引号前也不能紧跟反斜杠。

       ```text wrap
       CMA_MAIL__PASSWORD='your-password'
       ```
     </Tab>

     <Tab title="Kubernetes">
       为避免密码出现在您的 shell 历史记录中，请单独运行此命令，输入密码，然后按 Enter：

       ```bash
       IFS= read -rs SMTP_PASSWORD
       ```

       然后，使用以下命令将其添加到 `cma-server-keys` Secret 中，该命令会保留 Secret 的其他键。如果设置了 `server.secretName`，请改用该名称。如果您的 values 文件中有 `earlierNames: true`，请在[早期的对象和命令名称](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#object-names)中查找本页应使用的名称。

       ```bash
       [ -n "$SMTP_PASSWORD" ] && printf '{"data":{"CMA_MAIL__PASSWORD":"%s"}}' "$(printf %s "$SMTP_PASSWORD" | base64 | tr -d '\n')" \
         | kubectl -n cma-server patch secret cma-server-keys --type merge --patch-file /dev/stdin
       unset SMTP_PASSWORD
       ```

       命令成功时会输出 `patched`。
     </Tab>
   </Tabs>

3. 重启服务器。重启会导致正在运行的检查失败。

   <Tabs>
     <Tab title="Docker Compose">
       使用未设置任何 `ANTHROPIC_`、`CMA_`、`SSL_CERT_` 或代理变量的终端。使用与启动该栈时相同的 `COMPOSE_FILE` 值或 `-f` 选项。

       运行 `docker compose up -d --force-recreate cma-server`，并检查 `docker compose ps cma-server` 是否显示 `healthy`。如果没有，请运行 `docker compose logs migrate cma-server`。
     </Tab>

     <Tab title="Kubernetes">
       按照[使设置文件的更改生效](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)进行操作。
     </Tab>
   </Tabs>

## 检查结果

向每个收件人发送一封测试电子邮件。将 `user@example.com` 替换为相应地址。

<Tabs>
  <Tab title="Docker Compose">
    在 Arm 主机上，请将 `linux_amd64` 替换为 `linux_arm64`。

    ```bash
    docker compose exec cma-server /opt/cma-server/bin/linux_amd64/cma-server check-mail \
      -config /etc/cma-server/config.yaml -to user@example.com
    ```
  </Tab>

  <Tab title="Kubernetes">
    ```bash
    kubectl -n cma-server exec deployment/cma-server -- /usr/local/bin/cma-server check-mail \
      -config /etc/cma-server/config.yaml -to user@example.com
    ```
  </Tab>
</Tabs>

该命令会显示 SMTP 服务器是否接受了该电子邮件。如果失败，请参阅[设置错误](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/troubleshooting#settings-errors)。要确认服务器使用了这些设置，请在启动日志中查找 `risk detection digest email: on`。

然后，[为您的智能体开启风险检测](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/setup)。

## 技术细节

### 信任您自己的证书颁发机构

* **Docker Compose：** 如果 `.env` 已设置 `SSL_CERT_FILE`，请将证书添加到该文件中。否则，请将其保存在 `docker-compose.yml` 旁边，命名为 `ca.pem`，并运行 `chmod go+r ca.pem`。在 `docker-compose.yml` 中取消注释到 `/etc/cma-server/ca.pem` 的挂载，并在 `.env` 中设置 `SSL_CERT_FILE=/etc/cma-server/ca.pem`。如果 `cma-server` 服务有自己的 `volumes:` 列表，也请在其中添加该挂载。每次升级时，请在启动新栈之前复制 `ca.pem` 并重复对 `docker-compose.yml` 的修改。
* **Kubernetes：** 如果设置了 `server.trustedCA.configMapName`，请将证书添加到该 ConfigMap 的 `ca.pem` 中，因为其他连接可以使用它。否则，请运行 `kubectl -n cma-server create configmap cma-trusted-ca --from-file=ca.pem`，并将该值设置为 `cma-trusted-ca`。

然后，按照[设置电子邮件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/email#set-up-email)中的说明重启服务器。

### 电子邮件设置

有关此表中每个标签的含义，请参阅[如何阅读表格](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#how-settings-work)。在 Docker Compose 和 Kubernetes 上，请将除密码以外的所有设置放在设置文件中。如果您设置了除密码以外的任何 `mail` 设置，那么缺少三个必需设置时服务器将无法启动。

| 设置<br />环境变量 | 默认值 | 描述 |
| ----- | ----- | ----- |
| `mail.host`<br />`CMA_MAIL__HOST` | 无 | 必需。SMTP 服务器的主机名或 IP 地址，不含端口。SMTP 服务器的证书必须与之匹配。在 Docker Compose 上，请使用完整主机名。 |
| `mail.port`<br />`CMA_MAIL__PORT` | `587` | SMTP 服务器的端口。您的服务器仅通过 STARTTLS 连接，如果您设置为 `465`，服务器将无法启动。 |
| `mail.from`<br />`CMA_MAIL__FROM` | 无 | 必需。电子邮件的发件地址。不能包含显示名称。 |
| `mail.recipients`<br />`CMA_MAIL__RECIPIENTS` | 无 | 必需。接收每条警报的地址，每个地址都不含显示名称。 |
| `mail.username`<br />`CMA_MAIL__USERNAME` | 无 | 您的服务器登录 SMTP 服务器时使用的名称。请同时设置此项和 `mail.password`，或两者都不设置。如果只设置其中一项，您的服务器将无法发送电子邮件。有关服务器何时还会无法启动，请参阅[风险检测设置](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection/settings-and-limits#settings)。 |
| `mail.password`<br />`CMA_MAIL__PASSWORD`<br />仅限环境变量 | 无 | `mail.username` 的密码。 |
| `console.url`<br />`CMA_CONSOLE__URL` | 无 | 用户打开[您服务器上的控制台](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/console)的地址。它必须使用 `https` 且不含路径。纯 `http` 仅适用于环回地址或 `localhost`。警报中的链接指向该地址，如果未设置，警报中将没有链接。 |
