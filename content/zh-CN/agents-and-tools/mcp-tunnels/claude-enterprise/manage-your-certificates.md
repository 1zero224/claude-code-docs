---
title: 在 Claude Enterprise 中添加、检查和续期您自己的 MCP 隧道证书
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates
description: 将 CA 添加到 MCP 隧道，检查并续期服务器证书，或更改证书选项。
---

这些任务适用于[您自己的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificates)。没有任何作业会续期您签发的服务器证书，证书过期后请求将会失败。

如果服务器证书由设置组件签发，请改为[检查续期是否运行](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#renew-the-server-certificate)。

## 将 CA 添加到隧道

在部署由您的证书颁发机构（CA）签发的证书之前，请先添加该 CA，因为除非该 CA 在隧道上处于有效状态，否则请求会失败。

您需要 OpenSSL 3、一位所有者，以及来自专用于该隧道并满足 [CA 证书要求](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements#ca-certificate-requirements)的 CA 的 `ca.crt`。要添加 CA，请按照以下步骤操作：

<Steps>
  <Step title="打印指纹">
    在存放 `ca.crt` 的目录中，打印其 SHA-256 指纹。

    ```bash
    openssl x509 -in ca.crt -noout -fingerprint -sha256 | cut -d= -f2 | tr -d : | tr A-F a-f
    ```
  </Step>

  <Step title="让所有者添加证书">
    将 `ca.crt` 发送给所有者，并对 CA 密钥保密。所有者（所有者或主要所有者）在 claude.ai 中从 [**组织设置 > Tunnels**](https://claude.ai/admin-settings/tunnels) 打开隧道页面。在该页面上，所有者通过 **添加证书** 添加该文件。
  </Step>

  <Step title="比较指纹">
    让所有者从刚添加的行中复制完整指纹。撤销正在使用的 CA 会导致请求失败，因此如果指纹不一致，所有者应仅撤销该行，然后重新添加文件。
  </Step>

  <Step title="部署前等待">
    等待 1 分钟，因为新 CA 可能需要一些时间才能生效。然后，继续您的任务。
  </Step>
</Steps>

## 检查服务器证书

在部署您签发的每个服务器证书之前，请先检查它。代理无法检测到隧道不信任的证书，因此隧道栈看起来运行正常，而[每个请求都会失败](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#proxy-logs-tls-handshake-failed)。

<Steps>
  <Step title="确认 CA 处于有效状态">
    仅当您在同一任务中较早前已添加该 CA 时才跳过此步骤，因为下一步只比较本地文件。

    在存放 `ca.crt` 的目录中，打印其 SHA-256 指纹。

    ```bash
    openssl x509 -in ca.crt -noout -fingerprint -sha256 | cut -d= -f2 | tr -d : | tr A-F a-f
    ```

    让所有者在隧道页面的 **证书** 下找到该指纹。如果该 CA 未处于有效状态，请找到您的情况：

    * **从未添加：** [添加 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-a-ca-to-the-tunnel)。
    * **已撤销或已过期：** [替换 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca)。
  </Step>

  <Step title="检查证书及其密钥">
    使用 OpenSSL 3，在存放 `ca.crt`、`tls.crt` 和 `tls.key` 的位置运行以下命令。将 `docs.abc123.tunnel.anthropic.com` 替换为您的某个路由的主机名。

    ```bash
    openssl verify -CAfile ca.crt -no-CApath -no-CAstore -x509_strict -purpose sslserver \
      -auth_level 2 -verify_hostname docs.abc123.tunnel.anthropic.com tls.crt
    openssl x509 -in tls.crt -noout -ext subjectAltName
    [ "$(openssl x509 -in tls.crt -noout -pubkey)" = "$(openssl pkey -in tls.key -pubout)" ] && echo "key matches"
    ```

    只有当您看到以下全部三个结果时，证书才算通过：

    * **信任：** 第一个命令打印 `tls.crt: OK`。
    * **主机名：** 第二个命令以 `DNS:` 条目的形式显示每个路由的主机名或您的隧道域名的通配符。
    * **密钥：** 第三个命令打印 `key matches`，且不提示输入密码短语。
  </Step>
</Steps>

如果缺少某个结果，请将两个证书与[证书要求](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements)进行比较，并签发一个能够通过检查的服务器证书。

## 续期您的服务器证书

在您自己的服务器证书的[过期日期](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#track-expiry-dates)之前，或需要添加主机名时，请续期该证书。代理无需重启即可加载新证书。

除非某个步骤另有说明，否则以下规则适用：

* **Helm：** 命令使用 `values.yaml` 和名称 `mcp-tunnel`。
* **Docker Compose：** 命令在安装实例的部署目录中运行。
* **使用[其他安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)的安装实例：** 在其每个步骤和命令中（包括链接页面上的步骤和命令），使用该名称代替 `mcp-tunnel`。
* **Argo CD 或 `kubectl apply`（包括 Kustomize）：** 凡是您的工具没有自己的说明之处，请按照 Helm 的说明操作。

要续期证书，请按照以下步骤操作：

<Steps>
  <Step title="签发新证书">
    从您的 CA 签发满足[服务器证书要求](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements#server-certificate-requirements)的新 `tls.crt` 和 `tls.key`。
  </Step>

  <Step title="检查新证书">
    [检查服务器证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#check-a-server-certificate)，仅在检查通过后才继续。
  </Step>

  <Step title="将两个文件写入每个安装实例">
    <Tabs>
      <Tab title="Helm">
        在存放新文件的目录中，更新 `serverCertSecret` 所指定的 `tunnel-tls` Secret。

        ```bash
        kubectl -n mcp-tunnel create secret generic tunnel-tls \
          --from-file=tls.crt --from-file=tls.key --dry-run=client -o yaml |
          kubectl -n mcp-tunnel patch secret tunnel-tls --patch-file /dev/stdin
        ```
      </Tab>

      <Tab title="Docker Compose">
        在部署目录中，用新文件覆盖旧文件。将 `/path/to` 替换为存放新文件的目录。请使用 `cp`，因为代理无法识别通过 `mv` 或 `install` 替换的文件。

        ```bash
        sudo cp /path/to/tls.key data/tls.key && sudo cp /path/to/tls.crt data/tls.crt
        ```
      </Tab>
    </Tabs>
  </Step>

  <Step title="检查代理是否已加载证书">
    如果在 Helm 上 pod 处于 `Init` 状态，请删除它们以使其重启，并跳过此检查。

    在每个安装实例上，[读取 `mcp-proxy` 日志](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#find-where-a-request-failed)。在写入文件后 2 分钟内，日志会显示 `TLS certificate reloaded`。
  </Step>
</Steps>

如果缺少该日志行，请查看日志显示的内容：

* **出现 `reload cert failed` 且之后没有重新加载：** 代理仍在提供旧证书，因此请更正文件。
* **没有失败，且您在 Docker Compose 上使用了 `mv` 或 `install`：** [重新创建两个容器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。它们会使用新文件启动。
* **没有失败，且属于其他情况：** 代理没有识别到这些文件，因此请检查您是否已将它们写入此安装实例。

## 更改证书选项

用使用新[证书选项](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificates#choose-who-creates-the-certificates)的第二个安装实例替换正在运行的安装实例。两者都计入[隧道限制](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits)，并且在两者都已连接时，任一安装实例都可能接收任何请求。开始之前，请先完成正在进行的 [CA 替换](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca)（如有）。

### 添加第二个安装实例

要添加使用新选项的安装实例，请按照以下步骤操作：

<Steps>
  <Step title="不超过三个隧道客户端">
    如果有两个[新增主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host)，请先[移除一个新增主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#remove-one-cluster-or-host)。

    在 Helm 上，为第二个安装实例选择 `gateway.replicaCount`，使所有安装实例合计最多有三个隧道客户端（pod 和主机），否则其中一个可能被拒绝。如果与一个默认安装实例（有两个隧道客户端）并存，请使用 `1`。如果已有三个在运行，请先降低某个安装实例的副本数并[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。
  </Step>

  <Step title="选择名称和目录">
    为第二个安装实例选择[另一个安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)，并在该安装实例的每个步骤和命令中使用它。请在新目录中操作，以免覆盖第一个安装实例的文件。
  </Step>

  <Step title="检查是否需要提前移除第一个安装实例">
    除非以下条件全部成立，否则跳过此步骤：

    * 第二个安装实例需要一个尚未添加到隧道的 CA。
    * 另一个安装实例使用隧道的第二个 CA。
    * 除新增主机外，没有其他安装实例共享第一个安装实例的 CA。

    要提前移除第一个安装实例，请先为第一个安装实例[移除所有新增主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#remove-one-cluster-or-host)（如有）。然后，使用其自身的名称和目录[移除第一个安装实例](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#remove-one-cluster-or-host)。在该流程中，如果没有其他安装实例使用其 CA，所有者会撤销该 CA。
  </Step>

  <Step title="设置第二个安装实例">
    使用新选项以及步骤 1 中确定的副本数（如有）设置第二个安装实例。将其作为现有隧道的另一个安装实例，从头到尾按照 [Helm 设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup)或 [Docker Compose 设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose)操作。
  </Step>
</Steps>

### 移除第一个安装实例

仅当第二个安装实例通过设置指南页面中的工具调用测试后才继续。要迁移所有新增主机并移除第一个安装实例，请按照以下步骤操作：

<Steps>
  <Step title="迁移所有新增主机">
    如果您[添加了 Docker Compose 主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host)，它们仍在使用第一个安装实例的 CA。使用每台主机自身的名称和目录，[移除该主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#remove-one-cluster-or-host)，然后以第二个安装实例（即新的首台主机）为基础[重新添加该主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-host)。
  </Step>

  <Step title="如果尚未移除，移除第一个安装实例">
    除非您已提前移除，否则请使用其自身的名称和目录[移除第一个安装实例](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#remove-one-cluster-or-host)。在该流程中，如果没有其他安装实例使用其 CA，所有者会撤销该 CA。
  </Step>

  <Step title="重新添加您移除的主机">
    如果第二个安装实例已通过测试，请[添加主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-host)，即您在[添加第二个安装实例](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-the-second-install)的步骤 1 或步骤 3 中移除的任何主机，并将第二个安装实例用作其首台主机。
  </Step>

  <Step title="可选：在 Helm 上提高副本数">
    在 Helm 上，您可以将第二个安装实例的 `gateway.replicaCount` 提高到第一个安装实例的值，然后[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。
  </Step>
</Steps>

## 参考

<CardGroup cols={2}>
  <Card title="证书要求" icon="lock" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements">
    您的 CA 和服务器证书的规则。
  </Card>

  <Card title="限制和凭据" icon="list" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits">
    凭据有效期和上限。
  </Card>
</CardGroup>
