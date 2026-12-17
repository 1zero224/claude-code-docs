---
title: 在 Claude Enterprise 中响应遭入侵的 MCP 隧道
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise
description: 归档并替换遭入侵的隧道，或在所有者账户遭入侵后检查每个隧道。
---

入侵者如果获得了连接令牌以及您的[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)中某个证书的私钥，就可以运行一个受 Anthropic 信任的代理，并读取您的请求。

对入侵的响应会关闭该隧道并将其替换。

## 何时响应入侵

在以下情况下响应入侵：

* 可能同时暴露了[连接令牌和设置令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials)
* 可能暴露了您的证书颁发机构（CA）或服务器证书的私钥，或者可能保存该私钥的 `mcp-tunnel` Secret 或 `data/` 目录
* 怀疑运行该栈的集群或主机中，或者某个所有者的账户或会话中存在入侵者
* 检查了每个安装实例的 CA 指纹，但隧道上有无人能解释的 CA 或令牌
* 两次撤销已泄露的令牌均失败

如果您怀疑某个集群或主机中存在入侵者，请针对在其中有安装实例的每个隧道进行响应。

如果隧道页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或者没有 **Connect tokens**（连接令牌）部分，请先[针对研究预览版隧道进行响应](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#if-you-have-a-research-preview-tunnel)。如果是那些步骤将您引导至此，请跳过这一步。如果上方列表中的情况均不适用，请改为[响应已泄露的令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#respond-to-a-leaked-token)。

否则，由两个人共同开始响应：

* **所有者（所有者或主要所有者）** 从[归档隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#archive-the-tunnel)开始，并执行注明所有者的步骤。
* **运行该栈的工程师** 从[保存日志](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#save-the-logs)开始，执行其他步骤，并在每个集群和主机中运行命令。完成 **保存日志** 后，仅对已归档的隧道继续操作，检查每个隧道的步骤除外。

如果您的组织没有 [MCP 隧道的访问权限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access)，隧道页面会显示 **Tunnel token**（隧道令牌），而不是横幅或 **Beta token**（测试版令牌）。请根据您能对该令牌执行的操作选择步骤：

* **您可以显示其值：** 按照针对 “This is a beta tunnel”（这是一个测试版隧道）的步骤操作。
* **您只能轮换它：** 按照针对 **Beta token** 的步骤操作。

## 归档隧道（所有者）

<Warning>
  归档是永久性的，之后您需要使用新的 URL 重新添加连接器。
</Warning>

如果只是某个所有者的账户可能遭入侵，请先[检查每个隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#if-an-owners-account-could-be-compromised)，并仅归档带有未知证书或令牌的隧道。如果没有隧道带有未知证书或令牌，请在此停止并告知工程师。仅对已归档的隧道执行后续步骤。

除非隧道已被归档，否则请前往 [**组织设置 > Tunnels**](https://claude.ai/admin-settings/tunnels)，在隧道的三点菜单中选择 **归档**，这会关闭其连接。然后，告知工程师。

如果以下任一情况适用，请在继续之前[检查每个隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#if-an-owners-account-could-be-compromised)：

* 某个所有者的账户也可能遭入侵。请先保护该账户。
* 某个集群或主机可能已暴露，并且隧道页面曾显示 “Use connect tokens for this tunnel”（为此隧道使用连接令牌）或 **Beta token**。如果您需要检查 3.0.0 之前发行版上的隧道，请向您的 Anthropic 客户团队请求进行检查，并在此之前不要撤销任何证书。

## 撤销隧道的令牌（所有者）

对于横幅曾显示 “This is a beta tunnel”（这是一个测试版隧道）的隧道，请跳过此步骤。

归档不会撤销令牌。在 **Tunnels**（隧道）页面上，将 **状态** 设置为 **全部**，然后打开已归档的隧道。撤销 **Setup tokens**（设置令牌）和 **Connect tokens** 下的每个令牌。如果撤销失败，请告知工程师。

## 保存日志

将日志保存到 `~/tunnel-logs.txt`。对于每个其他安装实例或项目，请使用不同的文件名。最多花费 1 分钟。

除非某个步骤另有说明，否则以下规则适用：

* **Helm：** 命令使用 `values.yaml` 和名称 `mcp-tunnel`。
* **Docker Compose：** 命令在安装实例的部署目录中运行。
* **使用[其他安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)的安装实例：** 在其每个步骤和命令中（包括链接页面上的步骤和命令），使用该名称代替 `mcp-tunnel`。
* **Argo CD 或 `kubectl apply`（包括 Kustomize）：** 凡是您的工具没有自己的说明之处，请按照 Helm 的说明操作。

<Tabs>
  <Tab title="Helm">
    ```bash
    for p in false true; do
      (umask 077; kubectl logs -n mcp-tunnel -l app.kubernetes.io/instance=mcp-tunnel --previous=$p \
        --all-containers --prefix --timestamps --tail=-1 --ignore-errors --request-timeout=20s >> ~/tunnel-logs.txt)
    done
    ```
  </Tab>

  <Tab title="Docker Compose">
    ```bash
    (umask 077; docker compose logs --timestamps > ~/tunnel-logs.txt)
    ```

    如果 `docker compose ls -a` 显示部署目录中还有其他项目，请针对每个项目重复该命令，并在 `logs` 之前加上 `-p <name>`。
  </Tab>
</Tabs>

将每个文件（其中可能包含敏感数据）复制到安全的系统，但不要因此推迟下一步。

## 立即停止隧道栈

在所有者归档隧道后立即运行这些命令（它们会切断进行中的调用），但不要在此之前运行。如果您先停止，攻击者的隧道客户端可能会成为唯一连接的客户端。

<Tabs>
  <Tab title="Helm">
    使用 Argo CD 时，请先关闭自动同步。使用 Argo CD 或 `kubectl apply` 时，请省略 `helm uninstall` 这一行。

    ```bash
    kubectl delete deployment,replicaset -n mcp-tunnel -l app.kubernetes.io/instance=mcp-tunnel --cascade=orphan
    kubectl delete pod -n mcp-tunnel --grace-period=1 \
      -l app.kubernetes.io/instance=mcp-tunnel,app.kubernetes.io/component=gateway
    helm uninstall mcp-tunnel -n mcp-tunnel
    kubectl -n mcp-tunnel get pods
    ```

    如果最后一条命令列出了某个隧道 pod，请再次运行这些命令。只有以下 pod 可以保留：

    * 失败的设置程序 Job 的 `mcp-tunnel-setup` pod，直到您删除已存储的凭据
    * 使用 Argo CD 时，`mcp-tunnel-cert-renew` CronJob 已完成的 pod
  </Tab>

  <Tab title="Docker Compose">
    ```bash
    docker compose down -t 0
    ```

    使用 `docker compose -p <name> down -t 0` 停止部署目录中的其他每个项目。
  </Tab>
</Tabs>

如果您尚未复制日志文件，请立即复制。

## 移除连接器（所有者）

如果此隧道的连接器已被移除，请跳过此步骤。所有者在 [**组织设置 > 连接器**](https://claude.ai/admin-settings/connectors) 中移除指向该隧道域名的每个自定义连接器。

## 通知 Anthropic 并调查事件

报告并调查该事件：

<Steps>
  <Step title="通知 Anthropic">
    联系您的 Anthropic 客户团队，并报告任何失败的撤销。
  </Step>

  <Step title="轮换 OAuth 令牌和密钥">
    对于隧道路由到的每个服务器（包括任何授权服务器），轮换其签发的 OAuth 令牌和密钥。
  </Step>

  <Step title="审查日志">
    审查已保存的日志和您的 MCP 服务器日志，查找无法识别的活动。
  </Step>
</Steps>

## 删除已存储的凭据

要删除凭据，请按照以下步骤操作：

<Steps>
  <Step title="决定保留和删除的内容">
    如果您的安全团队需要证据，请先将一份副本放入加密的离线存储中并保留。删除的内容应包括您自己的 CA（如果您部署了 CA）以及其他所有备份。
  </Step>

  <Step title="处理仍可运行的内容">
    如果隧道的横幅曾显示 “This is a beta tunnel”，则不复用其 Helm 值或 Docker Compose 目录。处理仍可运行的内容：

    * **Docker Compose：** 除非您复用该目录，否则请移除[每日续期](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#schedule-certificate-renewal)。
    * **Argo CD：** 如果您不复用该 Application，请将其删除，因为自动同步会恢复该 Deployment。
    * **`kubectl apply`：** 从集群中删除此安装实例的清单中的资源。
  </Step>

  <Step title="删除凭据">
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

    保留所有证据副本。
  </Step>
</Steps>

## 设置新隧道

要恢复服务，所有者和工程师需按照以下步骤操作：

<Steps>
  <Step title="重建可能遭入侵的系统">
    如果某个集群或主机可能遭入侵，请重建或替换它。
  </Step>

  <Step title="选择您的文件">
    按照第一个适用的情况操作（如有）：

    * **旧隧道的横幅曾显示 “This is a beta tunnel”：** 使用新文件。在 Helm 上，从新的 `values.yaml` 开始，因为 chart 3 会拒绝研究预览版 chart 2 的值和镜像。在 Docker Compose 上，使用新目录，因为旧的 `.env` 可能包含旧令牌或密钥。
    * **您保留了 Helm 值或 `.env`：** 请阅读[更新您复用的文件](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#if-you-reuse-your-files)。
  </Step>

  <Step title="设置新隧道">
    按照 [Helm 设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup)或 [Docker Compose 设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose)操作。使用新令牌和新 CA，并重新添加连接器。
  </Step>
</Steps>

### 更新您复用的文件

在所有者创建新隧道之后、您进行安装之前，将其 ID 和域名写入您的文件。

<Tabs>
  <Tab title="Helm">
    更改 `tunnel.id` 和 `tunnel.domain`，并将 `tunnel.connectTokenSecret` 设置为新令牌的 Secret。

    使用 Argo CD 时，在 Application 中进行更改并保留其名称；由于其栈已停止，复用该名称是安全的。记录您的 [`setup.skip` 值](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#argo-cd)，然后设置 `setup.skip: false`。首次同步成功后，恢复您之前的值和自动同步。
  </Tab>

  <Tab title="Docker Compose">
    在 `.env` 中更改 `TUNNEL_ID` 和 `TUNNEL_DOMAIN`。不要运行[准备部署目录](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#prepare-the-deployment-directory)中的命令，而是在您的目录中运行 `sudo install -d -m 0700 -o 65532 -g 65532 data`。
  </Tab>
</Tabs>

## 检查每个隧道

当某个步骤将您引导至此时，执行此检查。如果某个所有者的账户可能遭入侵，请先保护该账户。然后，检查每个处于活动状态的隧道。

<Warning>
  当 CA 被撤销时，任何仍在使用它的安装实例上的请求都会立即失败，直到所有者重新添加该 CA 或您将其替换。
</Warning>

如果某个 CA 的密钥可能已暴露，切勿再次添加该 CA。

要检查隧道的证书和令牌，工程师需列出应存在的 CA，再由所有者进行比较：

<Steps>
  <Step title="列出使用中的 CA">
    为该隧道的每个安装实例[打印 CA 指纹](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint)，包括已停止的安装实例以及任何共享集群或主机的安装实例。在 Helm 上使用每个安装实例自己的名称和集群上下文，在 Docker Compose 上使用其自己的部署目录。新增主机使用其首台主机的 CA。
  </Step>

  <Step title="将代理可能仍在提供的其他 CA 加入列表">
    所有者协助完成此步骤。

    代理可能使用该命令未打印的旧 CA。在以下任一情况下，请将您记录中的旧指纹加入列表：

    * CA 替换失败或未完成，或者 CA 已丢失，并且某个代理（包括新增主机上的代理）可能仍在提供旧的服务器证书。
    * 曾经连接到此隧道的某个安装实例未打印任何内容，或打印出所有者在 **证书** 下找不到的指纹。

    如果您已切回旧 CA，并且某个代理（包括新增主机上的代理）可能仍在提供来自新 CA 的证书，请将新 CA 的指纹加入列表。
  </Step>

  <Step title="考虑没有记录的 CA">
    上一步中的 CA，无论新旧，仅在以下所有条件都成立时，才能解释下一步中的一个证书：

    * 上一步中的某种情况适用，包括切回旧 CA。
    * 某个运行中的代理可能仍在提供该 CA。
    * 您没有其指纹的记录。

    如果三个条件都成立，所有者不撤销隧道上的任何证书，而是联系您的 Anthropic 客户团队，并仍然检查令牌。
  </Step>

  <Step title="将列表与隧道页面进行比较（所有者）">
    工程师将列表交给所有者，由所有者将 **证书** 与列表进行比较，并检查每个令牌。按照第一个适用的情况操作（如有）：

    * **某个证书或令牌未知：** 没有集群或主机使用它，也没有任何所有者能识别它。除非上一步要求不撤销，否则请撤销它。无论哪种情况，都需[响应遭入侵的 MCP 隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise)。
    * **您的 CA 已被撤销：** 在替换该 CA 之前，调用都会失败。如果连接令牌已泄露，请先安排部署[新的连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#deploy-new-connect-tokens)。然后，请工程师按照[如果 CA 已被撤销](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#if-the-ca-was-revoked)操作。
  </Step>
</Steps>

然后，返回将您引导至此的步骤。未通过检查的隧道无需再次检查。

## 参考

<CardGroup cols={2}>
  <Card title="配置" icon="settings" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    代理设置和 chart 值。
  </Card>

  <Card title="安全模型" icon="shield" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security">
    隧道保护的内容以及仍存在的风险。
  </Card>
</CardGroup>
