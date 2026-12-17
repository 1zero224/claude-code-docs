---
title: 在 Claude Enterprise 中检查 MCP 隧道
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel
description: 检查隧道的连接，通过工具调用对其进行测试，查找请求失败的位置，并打印其 CA 指纹。
---

在[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)的每个安装实例上运行几条命令，即可判断故障是来自连接、证书还是您的 MCP 服务器。

对于 claude.ai 中的研究预览版隧道（其页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或者没有 **Connect tokens**（连接令牌）部分），这些说明仅适用于发行版 3.0.0 或更高版本。在更早的发行版上，请按照[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)操作，或联系您的 Anthropic 客户团队。

除非某个步骤另有说明，否则以下规则适用：

* **Helm：** 命令使用 `values.yaml` 和名称 `mcp-tunnel`。
* **Docker Compose：** 命令在安装实例的部署目录中运行。
* **使用[其他安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)的安装实例：** 在其每个步骤和命令中（包括链接页面上的步骤和命令），使用该名称代替 `mcp-tunnel`。
* **Argo CD 或 `kubectl apply`（包括 Kustomize）：** 凡是您的工具没有自己的说明之处，请按照 Helm 的说明操作。

## 检查连接

在隧道客户端的日志中搜索 `relay authenticated`，该日志行表明 Anthropic 已接受[连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials)。

<Tabs>
  <Tab title="Helm">
    ```bash
    kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway
    kubectl -n mcp-tunnel logs -l app.kubernetes.io/component=gateway -c tunnel-client --prefix --tail=-1 |
      grep -E "relay authenticated|at capacity"
    ```

    每个 pod 在 `READY` 下显示 `2/2`，`relay authenticated` 行列出您的路由名称，并且没有出现 `at capacity` 行。
  </Tab>

  <Tab title="Docker Compose">
    ```bash
    docker compose logs tunnel-client | grep -E "relay authenticated|at capacity"
    ```

    `relay authenticated` 行列出了您的路由名称，并且没有出现 `at capacity` 行。
  </Tab>
</Tabs>

如果您的输出不同，请查找您的情况：

* **最初几秒内没有日志行：**&#x518D;次运行搜索。
* **仍然没有 `relay authenticated` 行：**&#x6309;照[隧道客户端始终无法连接](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-never-connects)操作。
* **出现 `at capacity` 行：**&#x6309;照[隧道容量已满](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-is-at-capacity)操作，除非该行是来自显示 `2/2` 的 Helm pod 的较早日志行。
* **某个 pod 一直低于 `2/2`：**&#x6309;照[滚动发布未完成](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#a-rollout-does-not-finish)操作。
* **缺少路由名称：**[添加路由](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/add-a-server#add-the-route)。

这些日志行并不能证明当前存在连接，也不能证明域名和证书正确。当某个服务器有连接器时，请[通过工具调用测试隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call)。

## 通过工具调用测试隧道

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

## 查找请求失败的位置

读取隧道客户端和代理最近 15 分钟的日志。

<Tabs>
  <Tab title="Helm">
    ```bash
    kubectl -n mcp-tunnel logs -l app.kubernetes.io/component=gateway -c tunnel-client --prefix --tail=-1 --since=15m
    kubectl -n mcp-tunnel logs -l app.kubernetes.io/component=gateway -c mcp-proxy --prefix --tail=-1 --since=15m
    ```
  </Tab>

  <Tab title="Docker Compose">
    ```bash
    docker compose logs --since 15m tunnel-client
    docker compose logs --since 15m mcp-proxy
    ```
  </Tab>
</Tabs>

要查找请求失败的位置，请按顺序检查每个故障点：

<Steps>
  <Step title="检查隧道客户端到 Anthropic 的连接">
    * **Helm：**[检查每个 pod 是否处于 Ready 状态](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#check-the-connection)，这至少需要一个连接。
    * **Docker Compose：**&#x8FD0;行[隧道客户端始终无法连接](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-never-connects)中的 `doctor` 命令，并按照其结果对应的情况操作，即使结果为通过也是如此。
  </Step>

  <Step title="检查 Anthropic 与代理之间的 TLS 握手">
    握手失败时，代理会记录 [`tls handshake failed`](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#proxy-logs-tls-handshake-failed) 或 [`refused inner TLS handshake`](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#proxy-logs-refused-inner-tls-handshake)。
  </Step>

  <Step title="检查代理到您的 MCP 服务器的路由">
    代理会记录带有您的服务器所返回状态的 `request completed`，或者记录某个[代理错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#routes-and-certificates)，其中涵盖 `421` 和重定向。`404` 可能表示连接器 URL 中的路径有误。
  </Step>
</Steps>

如果日志中没有显示该请求的任何内容，请执行[添加连接器失败，或未显示任何工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#connector-fails)中的组织、证书和路由检查。

## 打印 CA 指纹

在 3.0.0 之前的发行版上，请向您的 Anthropic 客户团队索取证书颁发机构（CA）的指纹，在此之前不要撤销任何证书。

<Warning>
  当 CA 被撤销时，任何仍在使用它的安装实例上的请求都会立即失败，直到所有者重新添加该 CA 或您将其替换。
</Warning>

在请所有者（所有者或主要所有者）撤销 CA 之前，请为每个安装实例打印指纹。这 64 个十六进制字符可以表明隧道页面上 **证书** 下的哪个 CA 属于该安装实例。如果使用您自己的服务器证书，则无论采用哪种部署方式，都请使用 **您自己的服务器证书** 选项卡。

<Tabs>
  <Tab title="Helm">
    ```bash
    kubectl -n mcp-tunnel get secret mcp-tunnel -o jsonpath='{.data.ca\.crt}' | base64 -d |
      openssl x509 -noout -fingerprint -sha256 | cut -d= -f2 | tr -d : | tr A-F a-f
    ```
  </Tab>

  <Tab title="Docker Compose">
    在部署目录中运行此命令（如果您添加了主机，则在[首台主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host)上运行）。

    ```bash
    sudo cat data/ca.crt | openssl x509 -noout -fingerprint -sha256 | cut -d= -f2 | tr -d : | tr A-F a-f
    ```
  </Tab>

  <Tab title="您自己的服务器证书">
    使用为此安装实例所部署的 `tls.crt` 签名的 CA 的 `ca.crt`，该 CA 可能不是您最新的 CA。

    在存放 `ca.crt` 的目录中，打印其 SHA-256 指纹。

    ```bash
    openssl x509 -in ca.crt -noout -fingerprint -sha256 | cut -d= -f2 | tr -d : | tr A-F a-f
    ```
  </Tab>
</Tabs>

## 参考

<CardGroup cols={2}>
  <Card title="配置" icon="settings" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    代理设置和 chart 值。
  </Card>

  <Card title="设置程序修复" icon="tool" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs">
    重新运行设置程序，或撤销未使用的 CA。
  </Card>
</CardGroup>
