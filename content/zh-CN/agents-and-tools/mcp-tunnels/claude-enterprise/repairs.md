---
title: Claude Enterprise 中的 MCP 隧道设置程序修复
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs
description: 重新运行设置程序或使用新令牌运行设置程序、撤销未使用的 CA，以及切换到设置程序添加的 CA 的步骤。
---

仅当某个步骤或修复方法将您引导至此处时，才运行设置程序或撤销证书颁发机构（CA）。所有者（所有者或主要所有者）可在 claude.ai 中从 [**组织设置 > Tunnels**](https://claude.ai/admin-settings/tunnels) 打开隧道的页面。

对于 claude.ai 中的研究预览版隧道（其页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或者没有 **Connect tokens**（连接令牌）部分），这些说明仅适用于发行版 3.0.0 或更高版本。在更早的发行版上，请按照[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)操作，或联系您的 Anthropic 客户团队。

除非某个步骤另有说明，否则以下规则适用：

* **Helm：** 命令使用 `values.yaml` 和名称 `mcp-tunnel`。
* **Docker Compose：** 命令在安装实例的部署目录中运行。
* **使用[其他安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)的安装实例：** 在其每个步骤和命令中（包括链接页面上的步骤和命令），使用该名称代替 `mcp-tunnel`。
* **Argo CD 或 `kubectl apply`（包括 Kustomize）：** 凡是您的工具没有自己的说明之处，请按照 Helm 的说明操作。

## 重新创建丢失的 Docker Compose 数据目录

如果整个 `data/` 都已丢失，恢复方式取决于您是否有最新的备份。

### 恢复备份

如果在 Docker Compose 上整个 `data/` 都已丢失，且您有最新的 [`data/` 备份](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#protect-the-data-directory)，请按照以下步骤操作：

<Steps>
  <Step title="恢复目录">
    以相同的属主和权限模式恢复 `data/`。
  </Step>

  <Step title="更新服务器证书">
    恢复的服务器证书可能已过期，因此请使用第一个匹配的情况：

    * **您自己的服务器证书：** 使用[设置证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#set-up-the-certificates)中的复制命令复制当前证书。
    * **新增主机：** 从首台主机[复制证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate)。
    * **首台主机：** 在部署目录中运行[续期命令](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#schedule-certificate-renewal)，即 `docker compose run --rm -T setup renew-cert --output=dir:/data --renew-before=720h`。
  </Step>

  <Step title="重新创建容器">
    [重新创建两个容器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。
  </Step>
</Steps>

### 在没有备份的情况下重建

如果没有最新的备份，请按照以下步骤重建 `data/`：

<Steps>
  <Step title="创建目录">
    运行 `sudo install -d -m 0700 -o 65532 -g 65532 data`。
  </Step>

  <Step title="存储连接令牌">
    [再次存储您的连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#start-the-stack)，但不要启动栈。
  </Step>

  <Step title="放回证书">
    使用适合的情况：

    * 在首台主机上，使用[设置证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#set-up-the-certificates)中的命令复制您自己的 CA。
    * 使用您自己的服务器证书时，无论在哪台主机上，都使用[设置证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#set-up-the-certificates)中的复制命令。
    * 使用设置程序创建的 CA 时，在首台主机上[使用新令牌运行设置程序](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-with-a-new-token)。
    * 在新增主机上，除非您使用自己的服务器证书，否则改为从首台主机[复制证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate)。
  </Step>

  <Step title="重新创建容器">
    如果[切换到设置程序添加的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#switch-to-a-new-ca) 已经完成了此操作，请跳过此步骤。否则，在设置程序成功后或复制完成后，[重新创建两个容器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。
  </Step>

  <Step title="撤销被替换的连接令牌">
    如果令牌是新的，请让所有者[撤销旧令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token#revoke-the-old-token)。
  </Step>
</Steps>

## 重新运行设置程序

如果您的[证书选项](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificates#choose-who-creates-the-certificates)是您自己的服务器证书（`kubectl apply` 要求使用此选项），则设置程序不会运行。如果设置程序需要令牌（例如将其 CA 添加到隧道），但没有有效的令牌，请改为[使用新令牌运行设置程序](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-with-a-new-token)。

<Warning>
  在 Helm 和 Argo CD 上保留 `mcp-tunnel` Secret，在 Docker Compose 上保留 `data/`。它们可能包含已在隧道上的 CA，设置程序会保留该 CA。
</Warning>

要重新运行设置程序，请按照您的部署工具对应的选项卡操作。

<Tabs>
  <Tab title="Helm">
    * **首次安装失败：** 如果 `helm history mcp-tunnel -n mcp-tunnel` 仅显示一个失败的修订版本 1，请运行 `helm uninstall mcp-tunnel -n mcp-tunnel`，该命令会保留该 Secret。然后，重新[安装 chart](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup#install-the-chart)。
    * **升级失败：** 保持 Helm release 处于已安装状态，并再次运行相同的 `helm upgrade`。
    * **其他任何情况：** 保持 Helm release 处于已安装状态，并[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。使用您自己的 CA 时，在 `-f values.yaml` 之后添加 `--set setup.force=true` 以运行设置程序。
  </Tab>

  <Tab title="Argo CD">
    1. 设置 `setup.skip: false`。
    2. 开始完整同步。同步失败后，请按照 [Argo CD 同步在运行设置程序时失败](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#an-argo-cd-sync-fails-at-setup)中的方式开始同步。
    3. 使用您自己的 CA 时，将 `setup.skip` 改回 `true`。
  </Tab>

  <Tab title="Docker Compose">
    仅在[首台主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host)上运行设置程序。在新增主机上，它可能会向隧道添加第二个 CA，并替换该主机的证书。

    如果设置程序不需要令牌（例如使用您自己的 CA 时），请仅运行 `docker compose run --rm -T setup`。否则，或者如果您获取了新的设置令牌，请使用以下命令。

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

设置程序成功后，完成它中断的任何安装或流程。如果设置程序成功且未中断任何操作，请检查是否需要[切换到设置程序添加的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#switch-to-a-new-ca)。

## 使用新令牌运行设置程序

要替换缺失的设置令牌或导致设置程序失败的设置令牌，请按照以下步骤操作：

<Steps>
  <Step title="获取设置令牌">
    请让所有者在 **Setup tokens**（设置令牌）下为此隧道创建一个[设置令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials)。
  </Step>

  <Step title="在 Helm 上存储令牌">
    在 Docker Compose 上请跳过此步骤，因为设置程序会提示输入令牌。如果旧 Secret 中存储的是错误的凭据，请先记录是哪一个。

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

  <Step title="运行设置程序">
    如果您的[证书选项](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificates#choose-who-creates-the-certificates)是您自己的服务器证书（`kubectl apply` 要求使用此选项），则设置程序不会运行。如果新令牌以同样的方式失败，请联系您的 Anthropic 客户团队。

    <Warning>
      在 Helm 和 Argo CD 上保留 `mcp-tunnel` Secret，在 Docker Compose 上保留 `data/`。它们可能包含已在隧道上的 CA，设置程序会保留该 CA。
    </Warning>

    要重新运行设置程序，请按照您的部署工具对应的选项卡操作。

    <Tabs>
      <Tab title="Helm">
        * **首次安装失败：** 如果 `helm history mcp-tunnel -n mcp-tunnel` 仅显示一个失败的修订版本 1，请运行 `helm uninstall mcp-tunnel -n mcp-tunnel`，该命令会保留该 Secret。然后，重新[安装 chart](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup#install-the-chart)。
        * **升级失败：** 保持 Helm release 处于已安装状态，并再次运行相同的 `helm upgrade`。
        * **其他任何情况：** 保持 Helm release 处于已安装状态，并[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。使用您自己的 CA 时，在 `-f values.yaml` 之后添加 `--set setup.force=true` 以运行设置程序。
      </Tab>

      <Tab title="Argo CD">
        1. 设置 `setup.skip: false`。
        2. 开始完整同步。同步失败后，请按照 [Argo CD 同步在运行设置程序时失败](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#an-argo-cd-sync-fails-at-setup)中的方式开始同步。
        3. 使用您自己的 CA 时，将 `setup.skip` 改回 `true`。
      </Tab>

      <Tab title="Docker Compose">
        仅在[首台主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host)上运行设置程序。在新增主机上，它可能会向隧道添加第二个 CA，并替换该主机的证书。

        如果设置程序不需要令牌（例如使用您自己的 CA 时），请仅运行 `docker compose run --rm -T setup`。否则，或者如果您获取了新的设置令牌，请使用以下命令。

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

    设置程序成功后，完成它中断的任何安装或流程。然后，执行下一步。
  </Step>

  <Step title="撤销令牌">
    在设置程序成功后执行此步骤。

    让所有者撤销您为此安装实例获取的每个设置令牌（在 **Setup tokens**（设置令牌）下），除非该令牌已被撤销。在 Helm 上，删除 `tunnel-setup` Secret（如有）。

    如果设置程序添加了 CA，或者将您引导至此处的流程接下来会提供新证书，请在该证书开始提供后[检查隧道的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security#monitor-changes)。否则，请立即检查。
  </Step>
</Steps>

您误存储的 API 密钥或令牌仍然有效。如果它是某个安装实例正在使用的连接令牌，请[替换连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token)，而不是撤销它。否则，撤销它会切断其其他用途，因此请先检查这些用途，然后再让人撤销它。属于其他隧道的设置令牌位于该隧道的页面上。

然后，除非设置程序中断了 CA 替换，否则请检查是否需要[切换到设置程序添加的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#switch-to-a-new-ca)。

## 撤销未使用的证书

仅在确认没有安装实例使用某个 CA 后才撤销它：

<Steps>
  <Step title="列出使用中的 CA">
    为该隧道的每个安装实例[打印 CA 指纹](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint)，包括已停止的安装实例以及任何共享集群或主机的安装实例。在 Helm 上使用每个安装实例自己的名称和集群上下文，在 Docker Compose 上使用其自己的部署目录。新增主机使用其首台主机的 CA。
  </Step>

  <Step title="将仍在提供的旧 CA 加入列表">
    代理可能使用该命令未打印的旧 CA。在以下任一情况下，请将您记录中的旧指纹加入列表：

    * CA 替换失败或未完成，或者 CA 已丢失，并且某个代理（包括新增主机上的代理）可能仍在提供旧的服务器证书。
    * 曾经连接到此隧道的某个安装实例未打印任何内容，或打印出所有者在 **证书** 下找不到的指纹。

    如果您已切回旧 CA，并且某个代理（包括新增主机上的代理）可能仍在提供来自新 CA 的证书，请将新 CA 的指纹加入列表。

    您可以先在每台主机上完成切回旧 CA 的操作，而不是将新 CA 的指纹加入列表。

    如果某种情况适用而您没有记录，请不要撤销任何内容，并联系您的 Anthropic 客户团队。
  </Step>

  <Step title="比较并撤销">
    <Warning>
      当 CA 被撤销时，任何仍在使用它的安装实例上的请求都会立即失败，直到所有者重新添加该 CA 或您将其替换。
    </Warning>

    仅当没有正在进行的替换，且每个安装实例都使用保留的 CA 通过了[工具调用测试](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call)时，才撤销 CA。如果某个安装实例的 CA 已被撤销或已过期，或者该安装实例不处理任何请求，则无需测试，但其 CA 仍保留在您的列表中。在[两个 CA 的上限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits)处停止的替换不算正在进行。

    让所有者将您的列表与 **证书** 下未被撤销的 CA 进行比较：

    * **某个 CA 不在您的列表中：** 所有者撤销它。
    * **每个 CA 都在您的列表中：** 不撤销任何内容。

    当每个 CA 都在您的列表中时，要腾出空间，请[移除一个集群或主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#remove-one-cluster-or-host)，前提是其 CA 未与任何其他安装实例共享。如果没有符合条件的，或者隧道只有一个安装实例，请联系您的 Anthropic 客户团队。
  </Step>
</Steps>

如果 **证书** 下有无人能解释的 CA，还请[响应遭入侵的隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise)，即使所有者已撤销它。对于某个安装实例丢失的 CA，其对应的一个条目视为可解释，除非其密钥可能已暴露。

## 切换到设置程序添加的 CA

如果安装实例之前正常工作，而所有者发现设置程序在 **证书** 下添加了新 CA，则说明已存储的 CA 已丢失。使用 OpenSSL 3，在集群中或在[首台主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host)上切换到新 CA：

<Steps>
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
    [打印 CA 指纹](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint)，并让所有者将其与设置程序添加的 CA 进行比较。如果不匹配，请不要撤销任何内容，并[替换设置程序创建的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-the-ca-that-setup-created)。

    否则，请等到没有旧 pod 残留（Helm），并且每台新增主机都拥有新的服务器证书（Docker Compose）。然后，[通过工具调用测试隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call)。
  </Step>

  <Step title="撤销旧 CA 和设置令牌">
    测试通过后，按照[撤销未使用的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate)操作，其中旧 CA 是您列表中缺失的那个。

    让所有者撤销您为此安装实例获取的每个设置令牌（在 **Setup tokens**（设置令牌）下），除非该令牌已被撤销。在 Helm 上，删除 `tunnel-setup` Secret（如有）。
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

  <Card title="发行版" icon="list" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/releases">
    版本和摘要。
  </Card>

  <Card title="错误的域名或 ID" icon="tool" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id">
    更正设置程序存储的值。
  </Card>
</CardGroup>
