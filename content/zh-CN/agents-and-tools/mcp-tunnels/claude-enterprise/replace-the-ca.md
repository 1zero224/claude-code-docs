---
title: 在 Claude Enterprise 中替换 MCP 隧道 CA
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca
description: 将正在运行的隧道迁移到新的证书颁发机构，无论该 CA 是由设置程序创建的还是由您提供的。
---

当您的 MCP 隧道的证书颁发机构（CA）过期时，请求会失败，而[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)不会为其续期。请在 CA 的[过期日期](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#track-expiry-dates)之前完成替换；如果您提供了 CA 及其密钥，则需在过期日期前 90 天以上完成。如果有凭据泄露，请先查看[何时响应泄露](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#choose-a-response)。

如果您在 claude.ai 中已有研究预览版隧道，请先阅读[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)。此类隧道的页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或没有 **Connect tokens**（连接令牌）部分。

## 选择您的流程

找出您在部署时提供了什么。每个 `kubectl apply` 或 Kustomize 安装实例都使用最后一行和 Helm 步骤。对于已撤销的 CA，请先阅读[如果 CA 已被撤销](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#if-the-ca-was-revoked)。

| 您提供的内容 | Helm 值 | Docker Compose `setup` 服务 | 流程 |
| ----- | ----- | ----- | ----- |
| 无证书 | 没有 `caSecret` 或 `serverCertSecret` | `--register-ca` | [替换设置程序创建的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-the-ca-that-setup-created) |
| CA 及其密钥 | `caSecret` | `--ca-dir` | [替换您自己的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-your-own-ca) |
| 服务器证书 | `serverCertSecret` | 无 | [替换您的服务器证书的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-the-ca-of-your-server-certificate) |

### 如果 CA 已被撤销

按照[与您所提供内容对应的流程](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#choose-your-procedure)操作，并做以下更改：

* 如果连接令牌已泄露，请先部署新令牌，如[响应已泄露的令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#respond-to-a-leaked-token)所述。
* 跳过撤销旧 CA 的步骤。
* 如果流程使用了设置令牌，仍需让所有者撤销该令牌；在 Helm 上，还需由您删除 `tunnel-setup` Secret。

## 为替换做准备

每个流程都需要以下条件：

* 一个装有 OpenSSL 3 且可以访问每个安装实例的终端
* 对于 `helm upgrade`，需要您记录中的 chart 版本和摘要，或[恢复的摘要](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#helm-upgrade-options)
* 一名所有者
* 在隧道[两个 CA 的上限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits)内还有容纳一个 CA 的空间

所有者（所有者或主要所有者）在 claude.ai 中从 [**组织设置 > Tunnels**](https://claude.ai/admin-settings/tunnels) 打开隧道页面。如果 **证书** 列出了两个未撤销的证书（包括已过期的证书），请使用第一个匹配的情况：

| 情况 | 操作 |
| ----- | ----- |
| 替换已部分完成，且设置程序没有因两个证书的上限而停止 | 使用您记录中的旧指纹继续替换，并且不要腾出空间。 |
| 两个集群或[首台主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host)各自使用其中一个证书 | [移除一个安装实例](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#remove-one-install-to-make-room)。 |
| 任何其他情况 | [撤销未使用的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate)。 |

如果设置程序在替换过程中因达到上限而停止，请不要重新开始该流程。腾出空间后，使用您记录中的旧指纹从 **运行设置程序** 继续。

除非某个步骤另有说明，否则以下规则适用：

* **Helm：** 命令使用 `values.yaml` 和名称 `mcp-tunnel`。
* **Docker Compose：** 命令在安装实例的部署目录中运行。
* **使用[其他安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)的安装实例：** 在其每个步骤和命令中（包括链接页面上的步骤和命令），使用该名称代替 `mcp-tunnel`。
* **Argo CD 或 `kubectl apply`（包括 Kustomize）：** 凡是您的工具没有自己的说明之处，请按照 Helm 的说明操作。

### 移除一个安装实例以腾出空间

找到 CA 已过期或最先过期的安装实例，先移除您添加到该安装实例的所有主机，再[移除该安装实例](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#remove-one-cluster-or-host)。然后，找到您的情况：

* **另一个 CA 无需替换：** 重新添加该安装实例，到此为止。
* **其他情况：** 仅在流程的最后一步之后再添加它，因为新 CA 会占用流程所需的空间。

要添加它，请[添加集群](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-cluster)或[添加每台主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-host)，并且不要复用已撤销的 CA。对于已没有首台主机的主机，请先获取新令牌，并使用相同的隧道和路由[设置 Docker Compose 主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose)，跳过 **创建隧道及其令牌**。

## 替换设置程序创建的 CA

仅当您未提供任何证书时才使用这些步骤。如果您的 Helm 值设置了 `caSecret` 或 `serverCertSecret`，请[选择其他流程](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#choose-your-procedure)。

设置组件在再次运行时会保留已存储的 CA，因此您需要删除该 CA，然后运行设置程序。首先，[为替换做准备](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#prepare-for-the-replacement)，并且在隧道有空间容纳新 CA 之前不要删除 CA。然后，检查以下条件，并更正任何不同的值：

<Tabs>
  <Tab title="Helm">
    在 `values.yaml` 中（或在 Argo CD 上的 Application 中）检查这些值：

    * 已设置 `tunnel.domain`。
    * `certificates` 仅包含 `setupTokenSecret`，且其指向 `tunnel-setup` Secret。
    * `setup.skip` 不为 `true`。
  </Tab>

  <Tab title="Docker Compose">
    除了您自己的值、任何正向代理相关行以及任何 `COMPOSE_PROJECT_NAME` 行之外，`setup` 服务和 `.env` 与[参考部署](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#write-docker-compose-yaml)一致。
  </Tab>
</Tabs>

要替换 CA，请在集群中或[首台主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host)上操作；如果您的安装实例名称不是 `mcp-tunnel`，请使用您的安装实例名称：

<Steps>
  <Step title="记录旧指纹">
    [打印 CA 指纹](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint)并记录下来。
  </Step>

  <Step title="获取设置令牌">
    请让所有者在 **Setup tokens**（设置令牌）下为此隧道创建一个[设置令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials)。

    <Tabs>
      <Tab title="Helm">
        创建设置令牌的 Secret，并在提示处粘贴该令牌。

        ```bash
        kubectl -n mcp-tunnel delete secret tunnel-setup --ignore-not-found
        (
          printf 'Setup token: '; read -rs TOKEN; echo
          [ -n "$TOKEN" ] && printf %s "$TOKEN" |
            kubectl -n mcp-tunnel create secret generic tunnel-setup \
              --from-file=setup-token=/dev/stdin
        )
        ```

        `kubectl` 会输出 `secret/tunnel-setup created`。
      </Tab>

      <Tab title="Docker Compose">
        准备好令牌以便粘贴。
      </Tab>
    </Tabs>
  </Step>

  <Step title="删除已存储的 CA">
    <Warning>
      删除已存储的 CA 后无法恢复，并且在设置程序成功之前，任何操作都无法续期服务器证书。
    </Warning>

    删除 CA，然后立即运行设置程序。

    <Tabs>
      <Tab title="Helm">
        ```bash
        kubectl -n mcp-tunnel patch secret mcp-tunnel \
          -p '{"data":{"ca.crt":null,"ca.key":null,"ca-pending.crt":null,"ca-pending.key":null}}'
        ```
      </Tab>

      <Tab title="Docker Compose">
        ```bash
        sudo rm data/ca.crt data/ca.key
        ```
      </Tab>
    </Tabs>
  </Step>

  <Step title="运行设置程序">
    <Tabs>
      <Tab title="Helm">
        使用您记录的 chart 版本和摘要进行升级，不做任何其他编辑。如果使用 Argo CD，则改为启动手动同步。

        ```bash
        helm upgrade mcp-tunnel \
          oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
          -n mcp-tunnel \
          -f values.yaml &&
          kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel &&
          kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway
        ```
      </Tab>

      <Tab title="Docker Compose">
        在部署目录中运行设置组件，它会将其 CA 和代理的服务器证书写入 `data/`，并保留它在该目录中找到的 CA。在提示处粘贴设置令牌。

        ```bash
        (
          printf 'Setup token: '; read -rs API_TOKEN; echo
          export API_TOKEN
          docker compose run --rm -T -e API_TOKEN setup </dev/null
        )
        ```

        日志以 `init completed successfully` 结尾。
      </Tab>
    </Tabs>

    如果设置程序失败，请先[更正设置程序错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-errors)并重新运行，然后再继续。如果您不这样做就继续，失败会被隐藏：代理会继续提供其当前证书，直到该证书过期。每日续期直到过期日期前 30 天才会报告该问题。
  </Step>

  <Step title="提供新证书">
    检查已存储的服务器证书是否由已存储的 CA 签名。仅当检查输出 `OK` 时才继续。否则，不要撤销任何内容。

    <Tabs>
      <Tab title="Helm">
        第一条命令会覆盖当前目录中的任何 `ca.crt`。

        ```bash
        kubectl -n mcp-tunnel get secret mcp-tunnel -o jsonpath='{.data.ca\.crt}' | base64 -d > ca.crt
        kubectl -n mcp-tunnel get secret mcp-tunnel -o jsonpath='{.data.tls\.crt}' | base64 -d |
          openssl verify -no-CApath -no-CAstore -CAfile ca.crt &&
          kubectl -n mcp-tunnel rollout restart deployment/mcp-tunnel &&
          kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel
        ```
      </Tab>

      <Tab title="Docker Compose">
        运行检查。

        ```bash
        sudo openssl verify -no-CApath -no-CAstore -CAfile data/ca.crt data/tls.crt
        ```

        在部署目录中，重复运行 `docker compose logs --since 1h mcp-proxy`，直到其显示时间晚于设置程序运行时间的 `TLS certificate reloaded`。如果 2 分钟后仍未出现该行，请改为[重新创建代理和隧道客户端容器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。

        如果您添加了主机，请[将新证书复制到每台新增主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate)。
      </Tab>
    </Tabs>
  </Step>

  <Step title="检查新 CA">
    再次打印 CA 指纹，并将其与旧指纹进行比较。如果指纹没有变化，请不要撤销任何内容，检查此流程的条件，然后从 **删除已存储的 CA** 重新开始。

    否则，请等到没有旧 pod 残留（Helm），并且每台新增主机都拥有新的服务器证书（Docker Compose）。然后，[通过工具调用测试隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call)。
  </Step>

  <Step title="撤销旧 CA 和设置令牌">
    <Warning>
      当 CA 被撤销时，任何仍在使用它的安装实例上的请求都会立即失败，直到所有者重新添加该 CA 或您将其替换。
    </Warning>

    测试通过后，请所有者在 **证书** 下撤销带有旧指纹的 CA。

    同样，在测试通过之前保留设置令牌。让所有者撤销您为此次替换获取的每个设置令牌（在 **Setup tokens**（设置令牌）下），除非该令牌已被撤销。在 Helm 上，删除 `tunnel-setup` Secret（如有）。
  </Step>
</Steps>

## 替换您自己的 CA

仅当您提供了 CA 及其密钥时才使用这些步骤，因为这些步骤会将 CA 密钥放入部署中。设置组件签发的每个服务器证书有效期为 90 天，并会拒绝在此之前过期的 CA。

首先，[为替换做准备](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#prepare-for-the-replacement)。然后，按照以下步骤替换您的 CA：

<Steps>
  <Step title="记录旧 CA 的指纹">
    [打印 CA 指纹](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint)并记录下来。
  </Step>

  <Step title="创建新 CA">
    <Warning>
      请勿将您公司的 CA 放入部署中。任何能够读取该命名空间的 Secret（Kubernetes）或 `data/`（Docker Compose）的人都可以读取 CA 密钥。
    </Warning>

    在一个新的空目录中，创建仅用于此隧道的 CA。

    ```bash
    (umask 077; openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:secp384r1 \
      -pkeyopt ec_param_enc:named_curve -nodes -sha384 -days 1825 -keyout ca.key -out ca.crt \
      -config <(printf '%s\n' '[req]' prompt=no distinguished_name=dn x509_extensions=ca \
        '[dn]' 'CN=MCP Tunnel CA' '[ca]' basicConstraints=critical,CA:TRUE,pathlen:0 \
        keyUsage=critical,keyCertSign,cRLSign subjectKeyIdentifier=hash))
    ```
  </Step>

  <Step title="将 new CA 添加到隧道">
    与所有者一起，[将 CA 添加到隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-a-ca-to-the-tunnel)。
  </Step>

  <Step title="从新 CA 签发服务器证书">
    <Tabs>
      <Tab title="Helm">
        <Warning>
          此步骤会让新证书投入使用，而 `helm rollback` 无法还原这一更改。
        </Warning>

        要签发证书，请在每个集群中操作；如果您的安装实例名称不是 `mcp-tunnel`，请使用您的安装实例名称。使用新的 Secret 名称代替 `tunnel-ca`。

        在存放要部署的 `ca.crt` 和 `ca.key` 的目录中，创建该 CA 的 Secret。

        ```bash
        kubectl -n mcp-tunnel create secret generic tunnel-ca \
          --from-file=ca.crt --from-file=ca.key
        ```

        记录 `certificates.caSecret` 所指定的旧 Secret 名称，然后将该值设置为新名称。

        要运行设置程序，请使用您记录的 chart 版本和摘要，以 `setup.force=true` 进行升级。如果使用 Argo CD，则改为在 `setup.skip: false` 下运行一次完整同步，然后将其设回 `true`。

        ```bash
        helm upgrade mcp-tunnel \
          oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
          -n mcp-tunnel \
          -f values.yaml \
          --set setup.force=true
        ```
      </Tab>

      <Tab title="Docker Compose">
        该命令会在运行设置程序之前覆盖 `data/own-ca/` 中旧 CA 的文件。仅在您第一次运行该命令之前，将旧的 `ca.crt`（`sudo cat data/own-ca/ca.crt`）与旧的 `ca.key` 一起放入您的密钥管理器。在旧 CA 被撤销之前保留这两个文件，因为切回旧 CA 时需要它们。

        在部署目录中运行该命令（如果您添加了主机，则在[首台主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host)上运行）。将 `/path/to` 替换为存放新 CA 的目录。

        ```bash
        sudo install -m 0400 -o 65532 -g 65532 /path/to/ca.crt /path/to/ca.key data/own-ca/ &&
          docker compose run --rm -T setup
        ```
      </Tab>
    </Tabs>
  </Step>

  <Step title="检查证书，然后重启或重新加载代理">
    在存放新 `ca.crt` 的目录中，检查已存储的证书是否由新 CA 签名。如果检查没有打印 `OK`，请不要撤销任何内容，而应[更正任何设置程序错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-errors)并重复上一步，但不要覆盖您记录中的旧 Secret 名称。

    <Tabs>
      <Tab title="Helm">
        在每个集群中运行以下命令。

        ```bash
        kubectl -n mcp-tunnel get secret mcp-tunnel -o jsonpath='{.data.tls\.crt}' | base64 -d |
          openssl verify -no-CApath -no-CAstore -CAfile ca.crt &&
          kubectl -n mcp-tunnel rollout restart deployment/mcp-tunnel &&
          kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel
        ```

        等到滚动发布结束，且 `kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway` 不再显示任何旧 pod。

        要在旧 CA 仍处于有效状态且剩余时间超过 90 天时切回旧 CA，请将 `certificates.caSecret` 设置为旧名称，并按上一步运行设置程序。然后，在任何人撤销新 CA 之前，使用旧的 `ca.crt` 重复此步骤，并且不要撤销旧 CA。最后，[撤销未使用的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate)并删除新 Secret。
      </Tab>

      <Tab title="Docker Compose">
        在同一台主机上运行检查。将 `/path/to/mcp-tunnel` 替换为部署目录。

        ```bash
        sudo cat /path/to/mcp-tunnel/data/tls.crt | openssl verify -no-CApath -no-CAstore -CAfile ca.crt
        ```

        在部署目录中，重复运行 `docker compose logs --since 1h mcp-proxy`，直到其显示时间晚于设置程序运行时间的 `TLS certificate reloaded`。如果 2 分钟后仍未出现该行，请改为[重新创建代理和隧道客户端容器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。

        如果您添加了主机，请[将新证书复制到每台新增主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate)。

        要在旧 CA 仍处于有效状态且剩余时间超过 90 天时切回旧 CA，请使用旧 CA 的文件重复上一步和此步骤，包括复制到每台新增主机。在任何人撤销新 CA 之前完成，并且不要撤销旧 CA。最后，[撤销未使用的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate)。
      </Tab>
    </Tabs>
  </Step>

  <Step title="保护新 CA 密钥">
    将新 CA 的 `ca.key` 从您创建它的目录移至您的密钥管理器。
  </Step>

  <Step title="测试隧道">
    当每个安装实例都提供新证书后，[通过工具调用测试隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call)。
  </Step>

  <Step title="撤销旧 CA">
    <Warning>
      当 CA 被撤销时，任何仍在使用它的安装实例上的请求都会立即失败，直到所有者重新添加该 CA 或您将其替换。
    </Warning>

    测试通过后，请所有者在 **证书** 下撤销带有旧指纹的 CA。
  </Step>

  <Step title="在 Helm 上删除旧 CA 的 Secret">
    在每个集群中，删除您记录了名称的 Secret，以及重复步骤时产生的任何未使用的新 Secret。保留 `mcp-tunnel` Secret 和 `certificates.caSecret` 所指向的 Secret。
  </Step>
</Steps>

## 替换您的服务器证书的 CA

如果您提供了服务器证书，请先[为替换做准备](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#prepare-for-the-replacement)。然后，按照以下步骤替换其 CA：

<Steps>
  <Step title="记录旧 CA 的指纹">
    使用为已部署的 `tls.crt` 签名的 CA 的 `ca.crt`，并记录结果。

    在存放 `ca.crt` 的目录中，打印其 SHA-256 指纹。

    ```bash
    openssl x509 -in ca.crt -noout -fingerprint -sha256 | cut -d= -f2 | tr -d : | tr A-F a-f
    ```
  </Step>

  <Step title="创建新 CA">
    将新 CA 专用于该隧道，并将其证书保存在新目录中。

    在您的证书系统中，创建一个满足所有 [CA 证书要求](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements#ca-certificate-requirements)的自签名根 CA。将其证书保存为 `ca.crt`。
  </Step>

  <Step title="将 new CA 添加到隧道">
    与所有者一起，[将 CA 添加到隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-a-ca-to-the-tunnel)。
  </Step>

  <Step title="部署来自新 CA 的证书">
    在每个安装实例上从新 CA [续期您的服务器证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate)，并使用新的 `ca.crt` 对其进行检查。
  </Step>

  <Step title="停止提供旧证书">
    <Tabs>
      <Tab title="Helm">
        在每个集群中运行 `kubectl -n mcp-tunnel rollout restart deployment/mcp-tunnel`。

        等到滚动发布结束，且 `kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway` 不再显示任何旧 pod。
      </Tab>

      <Tab title="Docker Compose">
        仅当每台主机满足以下条件之一时才继续：

        * `docker compose logs --since 1h mcp-proxy` 显示 `TLS certificate reloaded`，且时间晚于您复制新文件的时间。
        * 您在复制之后重新创建了其容器。
      </Tab>
    </Tabs>
  </Step>

  <Step title="测试隧道">
    当每个安装实例都提供新证书后，[通过工具调用测试隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call)。
  </Step>

  <Step title="撤销旧 CA">
    <Warning>
      当 CA 被撤销时，任何仍在使用它的安装实例上的请求都会立即失败，直到所有者重新添加该 CA 或您将其替换。
    </Warning>

    测试通过后，请所有者在 **证书** 下撤销带有旧指纹的 CA。
  </Step>
</Steps>

## 参考

<CardGroup cols={2}>
  <Card title="配置" icon="settings" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    代理设置和 chart 值。
  </Card>

  <Card title="设置程序修复" icon="tool" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs">
    重新运行设置程序，或撤销未使用的 CA。
  </Card>
</CardGroup>
