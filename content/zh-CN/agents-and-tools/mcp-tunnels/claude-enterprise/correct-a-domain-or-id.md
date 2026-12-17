---
title: Claude Enterprise 中错误的 MCP 隧道域名或 ID
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id
description: 更正设置程序所存储的隧道域名或 ID 的步骤。
---

设置组件在首次运行时存储隧道域名和 ID，并且无法检查该域名。当某个故障排除修复将您引导至此处时，请按顺序执行以下步骤。

对于 claude.ai 中的研究预览版隧道（其页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或者没有 **Connect tokens**（连接令牌）部分），这些说明仅适用于发行版 3.0.0 或更高版本。在更早的发行版上，请按照[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)操作，或联系您的 Anthropic 客户团队。

所有者（所有者或主要所有者）在 claude.ai 中从 [**组织设置 > Tunnels**](https://claude.ai/admin-settings/tunnels) 打开隧道的页面。

除非某个步骤另有说明，否则以下规则适用：

* **Helm：** 命令使用 `values.yaml` 和名称 `mcp-tunnel`。
* **Docker Compose：** 命令在安装实例的部署目录中运行。
* **使用[其他安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)的安装实例：** 在其每个步骤和命令中（包括链接页面上的步骤和命令），使用该名称代替 `mcp-tunnel`。
* **Argo CD 或 `kubectl apply`（包括 Kustomize）：** 凡是您的工具没有自己的说明之处，请按照 Helm 的说明操作。

## 编辑该值

使用 Argo CD 时，请先关闭自动同步，因为它会立即部署每次编辑。使用 Argo CD 时，还要记录 `setup.skip`，并将其设置为 `false`。

然后，让所有者读取正确隧道页面上的值。编辑每个错误的值，但暂不部署：

* **Helm：** 您的值中的 `tunnel.domain` 或 `tunnel.id`
* **Docker Compose：** [首台主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host)的 `.env` 中的 `TUNNEL_DOMAIN` 或 `TUNNEL_ID`

## 获取正确隧道的凭据

如果只有域名错误，请跳至[部署正确的值](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#deploy-the-correct-value)。如果以下所有条件均成立，也请跳至该部分：

* 此安装实例的连接令牌位于正确隧道的页面上。
* 其[证书颁发机构（CA）指纹](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint)也在该页面上，且未被撤销。
* 设置程序从未使用其他隧道的设置令牌成功运行过。

### 存储连接令牌

如果连接令牌位于正确隧道的页面上，请跳过此部分。否则，请向所有者索取一个属于正确隧道的连接令牌。在新增主机上，请等到后续步骤链接到此处时再执行。

<Tabs>
  <Tab title="Helm">
    <Steps>
      <Step title="记录旧 Secret 的名称">
        记录 `tunnel.connectTokenSecret` 所指定的旧 Secret 名称。
      </Step>

      <Step title="创建新 Secret">
        将新的连接令牌存储在新 Secret 中。

        ```bash
        (
          printf 'Connect token: '; read -rs TOKEN; echo
          [ -n "$TOKEN" ] && printf %s "$TOKEN" |
            kubectl -n mcp-tunnel create secret generic "tunnel-connect-$(date +%Y%m%d%H%M)" \
              --from-file=connect-token=/dev/stdin
        )
        ```

        `kubectl` 会打印新 Secret 的名称。
      </Step>

      <Step title="切换到新 Secret">
        将 `tunnel.connectTokenSecret` 设置为新名称。
      </Step>
    </Steps>
  </Tab>

  <Tab title="Docker Compose">
    在部署目录中，将连接令牌存储在 `data/connect-token` 中。

    ```bash
    (
      sudo -v && printf 'Connect token: ' && read -rs TOKEN; echo
      [ -n "$TOKEN" ] && printf %s "$TOKEN" |
        sudo install -m 0400 -o 65532 -g 65532 /dev/stdin data/connect-token &&
        sudo ls -l data/connect-token
    )
    ```

    列表中显示当前时间，且大小大于零。
  </Tab>
</Tabs>

### 让正确的隧道信任您的 CA

仅执行适用于您的 CA 的步骤。

#### 使用您自己的 CA 或服务器证书时

如果您[提供了 CA 或服务器证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificates)，请让所有者在正确隧道的页面上查找该 CA：

* **该 CA 在那里已被撤销：** 不要添加它。[替换已撤销的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#if-the-ca-was-revoked)，并在[撤销未使用的凭据](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#revoke-the-unused-credentials)的第 2 步和第 3 步中使用旧指纹。
* **该 CA 不在那里：** 请所有者[添加该 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-a-ca-to-the-tunnel)。

然后，[部署正确的值](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#deploy-the-correct-value)。

#### 使用设置程序创建的 CA 时

如果 CA 由设置程序创建，则它需要在[隧道上限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits)内有空间，并且需要正确隧道上的设置令牌。要获取这两者，请按照以下步骤操作：

<Steps>
  <Step title="如有需要，为 CA 腾出空间">
    如果所有者在 **证书** 下发现另外两个未被撤销的 CA，请在该隧道上[撤销一个未使用的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate)。
  </Step>

  <Step title="获取设置令牌">
    向所有者索取设置令牌。
  </Step>

  <Step title="在 Helm 上存储设置令牌">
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
  </Step>
</Steps>

## 部署正确的值

仅执行适用于您的服务器证书的步骤，然后[通过工具调用测试隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call)。

### 使用您自己的服务器证书时

使用此选项时，设置程序不会运行。通过 `kubectl apply` 创建的安装实例始终使用此选项。要部署正确的值，请按照以下步骤操作：

<Steps>
  <Step title="检查证书中的域名">
    根据正确的域名[检查证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#check-a-server-certificate)。

    在 Docker Compose 上，还要使用 `sudo openssl x509 -in data/tls.crt -noout -ext subjectAltName` 打印每台主机的名称，并将其与该域名进行比较。
  </Step>

  <Step title="如果检查失败，续期证书">
    如果检查失败，请为该域名[续期您的服务器证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate)。
  </Step>

  <Step title="更正新增主机（如有）">
    在 Docker Compose 上，更正每台值错误的新增主机上的 `.env`，因为它仍会接收调用并使其失败。对于新 ID，还要在该主机上[存储连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#store-a-connect-token)。
  </Step>

  <Step title="应用更改">
    在集群中[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)；在 Docker Compose 上，则在 `.env` 或令牌已更改的每台主机上逐一应用。
  </Step>
</Steps>

### 使用设置程序签发的服务器证书时

即使只有 ID 错误，也要移除已存储的域名并运行设置程序。除非您已为正确的隧道获取了设置令牌，否则设置程序无需有效的设置令牌。如果设置程序失败，请[更正设置程序错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-errors)，然后重复执行命令或同步。

<Tabs>
  <Tab title="Helm">
    <Warning>
      移除已存储的域名后，在设置程序成功运行之前，新 pod 无法启动。
    </Warning>

    要移除已存储的域名并运行设置程序，请按顺序执行以下步骤：

    <Steps>
      <Step title="准备命令">
        除非您使用 Argo CD，否则请准备此命令但不要运行。使用您记录的 [chart 版本和摘要](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#helm-upgrade-options)，并在 `-f values.yaml` 之后添加 `--set setup.force=true`。

        ```bash
        helm upgrade mcp-tunnel \
          oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
          -n mcp-tunnel \
          -f values.yaml &&
          kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel &&
          kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway
        ```
      </Step>

      <Step title="移除已存储的域名">
        ```bash
        kubectl -n mcp-tunnel patch secret mcp-tunnel -p '{"data":{"tunnel-domain":null}}'
        ```
      </Step>

      <Step title="立即运行设置程序">
        立即运行准备好的命令。使用 Argo CD 时，请改为启动一次不带 `setup.force` 的完整同步。
      </Step>

      <Step title="等待滚动发布完成">
        设置程序成功运行后，等待所有滚动发布结束，并且 `kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway` 不再列出任何 `Terminating` pod。
      </Step>

      <Step title="重启 pod">
        运行 `kubectl -n mcp-tunnel rollout restart deployment/mcp-tunnel`，因为升级并不总是会替换 pod。
      </Step>
    </Steps>
  </Tab>

  <Tab title="Docker Compose">
    如果只有某台新增主机的值错误，请跳过这些步骤。在该主机上，更正 `.env`，对于新 ID，还要[存储连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#store-a-connect-token)。然后，仅向该主机[复制首台主机的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate)，这将应用更改。

    否则，要移除已存储的域名并运行设置程序，请按顺序执行以下步骤：

    <Steps>
      <Step title="移除已存储的域名">
        在首台主机上，移除已存储的域名。

        ```bash
        sudo rm data/tunnel-domain
        ```
      </Step>

      <Step title="立即运行设置程序">
        立即运行设置程序。如果没有正确隧道的设置令牌，请仅运行 `docker compose run --rm -T setup`。否则，请使用以下命令。

        在部署目录中运行设置组件，它会将其 CA 和代理的服务器证书写入 `data/`，并保留它在该目录中找到的 CA。在提示处粘贴设置令牌。

        ```bash
        (
          printf 'Setup token: '; read -rs API_TOKEN; echo
          export API_TOKEN
          docker compose run --rm -T -e API_TOKEN setup </dev/null
        )
        ```

        日志以 `init completed successfully` 结尾。
      </Step>

      <Step title="更新首台主机">
        [应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。
      </Step>

      <Step title="更正每台新增主机">
        在您基于此主机添加的每台主机上，更正 `.env`，对于新 ID，还要[存储连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#store-a-connect-token)。
      </Step>

      <Step title="复制新证书">
        向这些主机[复制新证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate)，这将应用更改。
      </Step>
    </Steps>
  </Tab>
</Tabs>

如果所有者在正确隧道的 **证书** 下发现此安装实例的 [CA 指纹](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint)已被撤销，请立即[替换设置程序创建的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-the-ca-that-setup-created)。记录旧指纹，并在[撤销未使用的凭据](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#revoke-the-unused-credentials)的第 2 步和第 3 步中使用它。

## 撤销未使用的凭据

始终执行第 1 步。除非涉及另一个隧道（错误的隧道），否则跳过第 2 步和第 3 步：涉及的情况包括此安装实例或某台新增主机使用过其 ID 或令牌、设置程序曾为其运行，或它列出了该 CA。

<Warning>
  当 CA 被撤销时，任何仍在使用它的安装实例上的请求都会立即失败，直到所有者重新添加该 CA 或您将其替换。
</Warning>

仅在错误的隧道上撤销 CA，并保留其某个安装实例仍在使用的每个令牌或 CA。

<Steps>
  <Step title="撤销您获取的设置令牌">
    让所有者撤销您为正确隧道获取的每个设置令牌（位于 **Setup tokens**（设置令牌）下），除非它已被撤销。在 Helm 上，删除 `tunnel-setup` Secret（如有）。
  </Step>

  <Step title="比较 CA 指纹">
    打印此安装实例以及错误隧道的各安装实例（包括已停止的安装实例）的 CA 指纹，打印时分别使用各安装实例自己的名称。如果错误隧道上的另一个安装实例打印出相同的指纹，请在错误隧道上保留此安装实例的 CA。
  </Step>

  <Step title="撤销错误隧道上的凭据">
    在错误隧道的页面上，让所有者撤销此安装实例及其新增主机在该处使用过的令牌，以及（除非您保留它）指纹与此安装实例相同的 CA。
  </Step>

  <Step title="如果替换了旧 Secret，则将其删除">
    如果您在 Helm 上存储了新的连接令牌，请删除您记录的旧 Secret。保留 `mcp-tunnel` Secret。
  </Step>

  <Step title="恢复您的 Argo CD 设置">
    使用 Argo CD 时，恢复 `setup.skip` 和自动同步。
  </Step>
</Steps>

## MCP 隧道的更多内容

<CardGroup cols={2}>
  <Card title="MCP 隧道的工作原理" icon="link" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview">
    获取访问权限并跟踪请求的路径。
  </Card>

  <Card title="使用 Helm 设置" icon="rocket" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup">
    在 Kubernetes 上部署并测试工具调用。
  </Card>

  <Card title="使用 Docker Compose 设置" icon="rocket" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose">
    在 Linux 主机上部署并测试工具调用。
  </Card>

  <Card title="过期和续期" icon="clock" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/maintain">
    跟踪令牌和证书的过期时间。
  </Card>

  <Card title="迁移" icon="code" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration">
    升级发行版或退出研究预览版。
  </Card>

  <Card title="故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting">
    将症状或错误与其修复方法相匹配。
  </Card>
</CardGroup>

## 更多参考

<CardGroup cols={2}>
  <Card title="配置" icon="settings" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    代理设置和 chart 值。
  </Card>

  <Card title="网络要求" icon="link" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements">
    主机名、端口和正向代理设置。
  </Card>

  <Card title="限制和凭据" icon="list" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits">
    凭据有效期和上限。
  </Card>

  <Card title="安全模型" icon="shield" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security">
    隧道保护的内容以及仍存在的风险。
  </Card>

  <Card title="设置程序修复" icon="tool" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs">
    重新运行设置程序，或撤销未使用的 CA。
  </Card>

  <Card title="发行版" icon="list" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/releases">
    版本和摘要。
  </Card>
</CardGroup>
