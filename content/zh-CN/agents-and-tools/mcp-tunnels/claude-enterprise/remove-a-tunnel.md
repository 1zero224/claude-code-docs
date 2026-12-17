---
title: 在 Claude Enterprise 中移除 MCP 隧道
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/remove-a-tunnel
description: 移除隧道的连接器，停止其栈，归档隧道，并删除其凭据。
---

在您移除隧道之前，其[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)会持续运行，其令牌和证书颁发机构（CA）也会保留在您的集群或主机上。

移除是永久性的。所有者（所有者或主要所有者）在 claude.ai 中操作，您则在栈的每个安装实例上运行命令。请完成每个步骤后再进行下一步。

如果您怀疑发生了入侵，请改为[响应遭入侵的 MCP 隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise)。如果另一个集群或主机要继续为该隧道提供服务，请[移除一个集群或主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#remove-one-cluster-or-host)。

如果您在 claude.ai 中已有研究预览版隧道，请先阅读[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)。此类隧道的页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或没有 **Connect tokens**（连接令牌）部分。

## 移除隧道

除非某个步骤另有说明，否则以下规则适用：

* **Helm：** 命令使用 `values.yaml` 和名称 `mcp-tunnel`。
* **Docker Compose：** 命令在安装实例的部署目录中运行。
* **使用[其他安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)的安装实例：** 在其每个步骤和命令中（包括链接页面上的步骤和命令），使用该名称代替 `mcp-tunnel`。
* **Argo CD 或 `kubectl apply`（包括 Kustomize）：** 凡是您的工具没有自己的说明之处，请按照 Helm 的说明操作。

<Steps>
  <Step title="移除连接器">
    在 [**组织设置 > 连接器**](https://claude.ai/admin-settings/connectors) 中，所有者移除指向该隧道域名的每个自定义连接器。
  </Step>

  <Step title="停止隧道栈">
    停止每个安装实例。使用该安装实例自己的集群上下文、名称和目录。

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

  <Step title="归档隧道">
    <Warning>
      归档是永久性的，并会断开该隧道的集群和主机的连接。
    </Warning>

    所有者（所有者或主要所有者）在 claude.ai 中从 [**组织设置 > Tunnels**](https://claude.ai/admin-settings/tunnels) 打开该隧道的页面。要撤销令牌并归档隧道，请让所有者在该页面执行以下操作：

    1. 在 **Connect tokens**（连接令牌）和 **Setup tokens**（设置令牌）下，在每个令牌的三点菜单中选择 **撤销**，因为归档不会撤销令牌。
    2. 在页面顶部的三点菜单中选择 **归档**。
  </Step>

  <Step title="删除已存储的凭据">
    在每个安装实例上执行此操作。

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

## 参考

<CardGroup cols={2}>
  <Card title="配置" icon="settings" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    代理设置和 chart 值。
  </Card>

  <Card title="限制和凭据" icon="list" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits">
    凭据有效期和上限。
  </Card>
</CardGroup>
