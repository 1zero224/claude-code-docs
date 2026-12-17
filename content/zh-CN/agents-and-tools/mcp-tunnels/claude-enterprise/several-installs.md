---
title: Claude Enterprise 中多个集群或主机上的 MCP 隧道
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs
description: 从多个集群或主机提供同一个隧道，并添加或移除安装实例。
---

一个隧道可以在多个集群或主机上运行，每个集群或主机都有自己的[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)安装实例。

## 何时使用多个集群或主机

在以下情况下使用多个集群或主机：

* 希望隧道在某个集群或主机停止时继续提供服务
* 需要通过添加一个安装实例然后移除旧安装实例来迁移隧道

如果您在 claude.ai 中已有研究预览版隧道，请先阅读[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)。此类隧道的页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或没有 **Connect tokens**（连接令牌）部分。

## 多个安装实例的工作原理

当有两个安装实例时，请求可能到达其中任意一个，因为任何已连接的隧道客户端都可以接收请求。每个安装实例都需要相同的路由，并且每个 MCP 服务器都必须接受针对通过另一个安装实例启动的会话的请求。

在 Docker Compose 上，首台主机是您最先设置的主机。除非您使用自己的服务器证书，否则它运行了设置组件。新增主机使用首台主机的服务器证书和证书颁发机构（CA）。

## 添加集群

阅读[多个安装实例的最佳实践](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#best-practices)，然后部署 Helm chart：

<Steps>
  <Step title="满足前提条件">
    满足 [Helm 前提条件](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup#prerequisites)，包括新集群的 IP 允许列表条目和出站连接。
  </Step>

  <Step title="选择副本数">
    为每个集群选择 `gateway.replicaCount`（默认为 2），使所有安装实例合计最多有三个隧道客户端，每个 pod 或主机一个。在副本数发生变化的每个现有集群中[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。
  </Step>

  <Step title="按照 Helm 设置操作">
    在一个新目录中，使用第 2 步中的副本数，从头到尾按照 [Helm 设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup)操作。该页面标出了对于现有隧道的另一个安装实例有所不同的每个步骤。
  </Step>
</Steps>

## 添加主机

新增的 Docker Compose 主机运行一个隧道客户端。如[隧道限制](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits)所述，所有安装实例合计最多运行三个。满足 [Docker Compose 前提条件](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#prerequisites)，包括该主机的 IP 允许列表条目和出站连接。

然后，要添加该主机，请在其上执行以下步骤，并且不要在该主机上运行设置程序或安排续期：

<Steps>
  <Step title="准备部署目录">
    从首台主机的文件中获取 `.env` 值。

    <Warning>
      如果该主机已经从名为 `mcp-tunnel` 的目录运行隧道栈，请使用其他[安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)。相同的名称会替换该栈的容器，并可能覆盖其文件。
    </Warning>

    创建该目录及其 `.env` 文件，其中包含您的隧道 ID、隧道域名和镜像摘要。

    ```bash
    mkdir -p mcp-tunnel/config && cd mcp-tunnel
    cat > .env <<'EOF'
    TUNNEL_ID=tnl_01...
    TUNNEL_DOMAIN=abc123.tunnel.anthropic.com
    PROXY_IMAGE=us-docker.pkg.dev/anthropic-public-registry/images/tunnel-gateway@<gateway-digest>
    TUNNEL_CLIENT_IMAGE=us-docker.pkg.dev/anthropic-public-registry/images/tunnel-client@<client-digest>
    EOF
    sudo install -d -m 0700 -o 65532 -g 65532 data
    ```
  </Step>

  <Step title="复制首台主机的文件">
    从首台主机复制 `docker-compose.yaml`、`config/`、`data/tls.crt` 和 `data/tls.key`。
  </Step>

  <Step title="保护 TLS 文件">
    将两个 TLS 文件的属主设为 `65532`，权限模式设为 `0600`。删除所有传输副本。
  </Step>

  <Step title="存储连接令牌">
    请所有者（所有者或主要所有者）创建一个以此主机命名的连接令牌。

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
  </Step>

  <Step title="启动栈">
    运行 `docker compose up -d` 并[检查连接](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#check-the-connection)。

    [通过工具调用测试隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call)，直到此主机的 `mcp-proxy` 日志显示状态为 `200` 或 `202` 的 `request completed`。
  </Step>
</Steps>

从现在起，请[复制每个新证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate)到此主机。

## 将新证书复制到新增主机

当由设置程序签发服务器证书时，只有首台主机会续期该证书（大约每 60 天一次）。证书副本过期时请求会失败，因此请针对每台主机的[证书过期日期](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#renew-the-server-certificate)设置告警。每次续期或更换新 CA 后，一次更新一台新增主机：

<Steps>
  <Step title="复制 TLS 文件">
    从首台主机复制 `data/tls.crt` 和 `data/tls.key`。
  </Step>

  <Step title="保护 TLS 文件">
    将两个 TLS 文件的属主设为 `65532`，权限模式设为 `0600`。删除所有传输副本。
  </Step>

  <Step title="加载新文件">
    [重新创建两个容器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)，因为正在运行的代理看不到被 `mv` 或 `install` 替换的文件。
  </Step>
</Steps>

如果由您签发证书，请在每台主机上[续期您的服务器证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate)。

## 移除一个集群或主机

对于最后一个安装实例，请改为[移除隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/remove-a-tunnel)。否则，请按照以下步骤移除一个安装实例，并保留隧道及其连接器。

除非某个步骤另有说明，否则以下规则适用：

* **Helm：** 命令使用 `values.yaml` 和名称 `mcp-tunnel`。
* **Docker Compose：** 命令在安装实例的部署目录中运行。
* **使用[其他安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)的安装实例：** 在其每个步骤和命令中（包括链接页面上的步骤和命令），使用该名称代替 `mcp-tunnel`。
* **Argo CD 或 `kubectl apply`（包括 Kustomize）：** 凡是您的工具没有自己的说明之处，请按照 Helm 的说明操作。

<Steps>
  <Step title="找出共享 CA 的安装实例">
    为该隧道的每个安装实例[打印 CA 指纹](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint)，包括已停止的安装实例以及任何共享集群或主机的安装实例。在 Helm 上使用每个安装实例自己的名称和集群上下文，在 Docker Compose 上使用其自己的部署目录。新增主机使用其首台主机的 CA。

    记录每个安装实例的指纹。有两种情况不同：

    * **新增主机：**&#x8BB0;录向其提供证书的首台主机的每个指纹。
    * **正在进行 CA 替换的安装实例：**&#x4F7F;用您记录中的旧 CA 指纹，以及命令打印出的任何新指纹。

    还要记录在切回旧 CA 后仍在提供的 CA，或由不打印任何内容的安装实例提供的 CA。[撤销未使用的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate)中的 **将仍在提供的旧 CA 加入列表** 描述了这两种情况。
  </Step>

  <Step title="如果保留新增主机，迁移 CA">
    除非您要移除首台主机并保留使用其证书的新增主机，否则请跳过此步骤。

    要使某台新增主机成为首台主机，请从首台主机将 `data/` 中除 `connect-token` 之外的所有内容复制到该主机，并保持相同的属主和权限模式。删除所有传输副本，但保留您的 [`data/` 备份](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#protect-the-data-directory)。

    然后，将[每日续期](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#schedule-certificate-renewal)迁移到该主机。最后，在该主机上[重新创建两个容器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。
  </Step>

  <Step title="测试剩余的安装实例">
    仅当所有安装实例上的调用都已失败时才跳过此测试。重复测试，直到某个剩余安装实例的 `mcp-proxy` 日志显示状态为 `200` 或 `202` 的 `request completed`。使用该安装实例自己的集群上下文、名称和目录运行命令。

    请与您组织中的一名成员一起测试隧道。该成员在 claude.ai 的连接器设置中找到该连接器，然后点击 **连接** 进行登录，具体如[通过 URL 添加连接器](https://claude.com/docs/connectors/custom/add-unlisted#add-a-connector-by-url)所述。然后，该成员请 Claude 使用该连接器的某个工具。

    在调用后的 2 分钟内，运行以下命令。

    <Tabs>
      <Tab title="Helm">
        ```bash
        kubectl -n mcp-tunnel logs -l app.kubernetes.io/component=gateway \
          -c mcp-proxy --prefix --tail=-1 --since=2m | grep "request completed"
        ```
      </Tab>

      <Tab title="Docker Compose">
        ```bash
        docker compose logs --since 2m mcp-proxy | grep "request completed"
        ```
      </Tab>
    </Tabs>

    找到 `request_host` 中包含连接器主机名的行。您的 MCP 服务器的响应位于 `status` 中：

    * **请求时为 `200` 或 `202`：** 隧道正常工作。
    * **登录前为 `401`：** 这是正常现象。
    * **该调用没有对应的行或为其他状态：** [查找请求失败的位置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#find-where-a-request-failed)。

    如果有多个集群或主机，请读取每个集群或主机上的日志，并重复调用，直到每个集群或主机都显示新的一行，除非您的流程指定了要测试的安装实例。
  </Step>

  <Step title="停止要移除的安装实例">
    使用该安装实例自己的集群上下文、名称和目录。

    <Tabs>
      <Tab title="Helm">
        在 Argo CD 上，请先关闭自动同步。在 Argo CD 或 `kubectl apply` 上，请省略 `helm uninstall` 及其前面的 `&&`。

        ```bash
        kubectl -n mcp-tunnel scale deployment/mcp-tunnel --replicas=0
        kubectl -n mcp-tunnel wait --for=delete pod --timeout=330s \
          -l app.kubernetes.io/instance=mcp-tunnel,app.kubernetes.io/component=gateway &&
          helm uninstall mcp-tunnel -n mcp-tunnel
        ```

        如果等待超时，请先通过 `kubectl -n mcp-tunnel get pods` 检查是否有卡住的 pod，然后再重新运行这些命令。

        如果不使用 `helm uninstall`，请在 pod 消失后完成移除：

        * **Argo CD：** 删除此安装实例的 Application。
        * **`kubectl apply`：** 从集群中删除此安装实例的清单中的资源。
      </Tab>

      <Tab title="Docker Compose">
        停止隧道客户端并移除容器。

        ```bash
        docker compose stop tunnel-client && docker compose down
        ```

        从主机的计划任务中移除此安装实例的[每日续期](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#schedule-certificate-renewal)（如有）。

        如果 `docker compose ls -a` 显示此目录中还有其他项目，请对每个项目重复执行停止命令，并在两处 `docker compose` 之后都加上 `-p <name>`。
      </Tab>
    </Tabs>
  </Step>

  <Step title="撤销其令牌">
    如果另一个安装实例共享该连接令牌，请保留该令牌，直到在最后一步之后将其替换。

    请所有者在隧道页面上按名称找到以下令牌并撤销它们：此安装实例自己的连接令牌，以及它获取的任何设置令牌。
  </Step>

  <Step title="如果没有其他安装实例使用其 CA，撤销该 CA">
    <Warning>
      当 CA 被撤销时，任何仍在使用它的安装实例上的请求都会立即失败，直到所有者重新添加该 CA 或您将其替换。
    </Warning>

    保留您为剩余安装实例或新增主机记录了指纹的每个 CA。还要保留它们中任何一个仍需迁移到的新 CA。将此安装实例的其他指纹提供给所有者，以便在 **证书** 下匹配并撤销。
  </Step>

  <Step title="删除其凭据">
    仅在要移除的安装实例上操作。如果您迁移了 CA，请在删除 `data/` 之前检查它是否已位于新的首台主机上。

    删除凭据，以免新的安装实例再次使用该 CA。请使用该安装实例自己的集群上下文、名称和目录。

    <Tabs>
      <Tab title="Helm">
        使用 `kubectl -n mcp-tunnel get secrets`，找到 `mcp-tunnel` Secret 以及您为令牌、CA 或证书创建的每个 Secret。

        | Secret | 存储的内容 |
        | ----- | ----- |
        | `mcp-tunnel` | CA 和服务器证书，由设置程序存储 |
        | `tunnel-connect` | 连接令牌 |
        | `tunnel-setup` | 设置令牌 |
        | `tunnel-ca` | 您自己的 CA |
        | `tunnel-tls` | 您自己的服务器证书 |

        修改 `delete secret` 命令，使其列出您找到的每个 Secret 的名称。当您替换连接令牌或您自己的 CA 时，名称会发生变化。

        ```bash
        kubectl -n mcp-tunnel delete secret mcp-tunnel tunnel-connect
        kubectl -n mcp-tunnel get pods,secrets
        ```

        检查列表中是否没有显示此安装实例的任何内容，但使用 Argo CD 时残留的续期 pod 除外。如果仍有失败的设置程序 Job 或其 pod，请移除该 Job 及其对象。

        ```bash
        kubectl delete job,sa,role,rolebinding,netpol -n mcp-tunnel \
          --field-selector metadata.name=mcp-tunnel-setup
        ```

        使用 Argo CD 时，如果某个对象仍然存在，请移除其 `argocd.argoproj.io/hook-finalizer` finalizer，例如使用 `kubectl edit`。
      </Tab>

      <Tab title="Docker Compose">
        通过完整路径删除 `data/`，以保护同名的其他目录。

        ```bash
        sudo rm -r /path/to/mcp-tunnel/data
        ```
      </Tab>
    </Tabs>

    当没有安装实例使用该 CA 时，删除这些凭据的所有备份。
  </Step>
</Steps>

如果另一个安装实例共享该连接令牌，最后请在共享该令牌的安装实例上[替换连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token)。

## 最佳实践

* **连接令牌：**&#x4E3A;每个安装实例提供各自的连接令牌，这样撤销其中一个时其他安装实例仍保持连接。
* **CA：**&#x6BCF;个使用设置令牌的安装实例都会添加一个 CA，而一个隧道最多容纳两个 CA。为了给 CA 替换留出空间，请在集群之间共享[您自己的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificates#choose-who-creates-the-certificates)。

## 参考

<CardGroup cols={2}>
  <Card title="配置" icon="settings" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    代理设置和 chart 值。
  </Card>

  <Card title="限制和凭据" icon="list" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits">
    凭据有效期和上限。
  </Card>
</CardGroup>
