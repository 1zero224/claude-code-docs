---
title: 在 Claude Enterprise 中为 MCP 隧道设置正向代理
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy
description: 将隧道栈的出站连接通过您网络的 HTTP 正向代理发送，包括会拦截 TLS 的正向代理。
---

[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)的设置组件和隧道客户端可以通过您网络的 HTTP “forward proxy”（正向代理）连接到 Anthropic。该代理独立于栈自身的代理 `mcp-proxy`。

## 前提条件

对于新的安装实例，请在开始 [Helm 设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup)或 [Docker Compose 设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose)之前按照本页操作。对于任何安装实例，您都需要以下内容：

* 如果您已经编写了这些文件（例如对于运行中的栈或失败的设置程序），则需要 Helm 上的 [`values.yaml` 文件](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup#write-values-yaml)或 Docker Compose 上的 [`docker-compose.yaml` 和 `.env` 文件](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#write-the-deployment-files)
* 允许栈[连接到 Anthropic](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#outbound-connections) 的正向代理地址
* 用于其他出站连接（例如拉取镜像）的路径
* 如果您的组织有 [IP 允许列表](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#ip-allowlist)，则需要在其中为正向代理的出站地址添加一个条目
* 如果您[为 TLS 拦截构建镜像](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#add-the-ca-to-the-images)，则需要 Docker、[cosign 3 或更高版本](https://docs.sigstore.dev/cosign/system_config/installation/)、一个容器镜像仓库、您选择的[证书选项](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificates#choose-who-creates-the-certificates)，以及您的网络团队提供的正向代理根证书颁发机构（CA）证书副本

## 选择正向代理检查的内容

如果正向代理不拦截 TLS，您只需[设置正向代理的地址](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#set-the-address)、[配置正向代理](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#configure-the-forward-proxy)并[继续部署](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#continue-the-deployment)。

如果它拦截 TLS，它就可以读取任何设置令牌。设置令牌的持有者可以在隧道上添加或撤销 CA。

<Warning>
  如果正向代理检查所有连接，它还可以读取连接令牌和您的隧道主机名。同时持有这两种令牌的人可以冒充栈的代理，因此请在设置程序完成后撤销设置令牌。
</Warning>

选择它可以读取哪些[隧道令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials)：

| 选择 | 适用场景 | 权衡 |
| ----- | ----- | ----- |
| 豁免隧道客户端 | 您希望隐藏连接令牌。正向代理只能看到设置组件的请求及其设置令牌。 | 两个主机名需要豁免。[Tenant Restrictions](https://support.claude.com/en/articles/13198485-enforce-network-level-access-control-with-tenant-restrictions) 不适用于被豁免的连接，因为这些连接不携带 Tenant Restrictions 标头。 |
| 检查所有连接 | 您信任正向代理持有这两种令牌。否则请勿使用。 | 正向代理需要 WebSocket 设置。一旦隧道客户端的镜像信任正向代理的 CA，正向代理还可以向您的 MCP 服务器发送自己的请求，因此请[在每个服务器上要求 OAuth](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security#require-authentication)。 |

检查并不能让正向代理读取 MCP 请求或响应。它们在被检查的连接内部通过第二个 TLS 会话传输，该会话位于 Anthropic 与 `mcp-proxy` 之间。

## 设置正向代理的地址

如果您尚未编写此安装实例自己的文件，请跳过本节。

通过 `HTTPS_PROXY` 环境变量向设置组件和隧道客户端提供正向代理的地址：

* 地址以 `http://` 开头。
* 不要设置 `HTTP_PROXY`。您无需设置 `NO_PROXY`，因为只有到 Anthropic 的连接才会使用正向代理。
* 如果正向代理要求凭据，最好使用一条让栈无需凭据即可通过的规则。

<Tabs>
  <Tab title="Helm">
    使用 Argo CD 时，请在运行中的栈上关闭自动同步，直到您验证结果为止。

    将以下值合并到 `values.yaml` 中，并复用现有的键，例如 `tunnel`。请勿将凭据放入地址中，因为 pod 规范和 Helm 历史记录会存储该地址。

    除非您使用 [chart 的出站策略](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#egress-policy)，否则请省略 `networkPolicy`。如果您使用该策略，请列出您自己的 MCP 服务器，包括 Helm release 所在命名空间中的服务器，因为第一个 `mcpServers` 条目会终止允许访问该命名空间中 pod 的默认规则。

    使用该策略时，还需允许正向代理：

    * **新的安装实例（如示例所示）：** 为 `anthropic` 设置正向代理的 IP 范围和端口。
    * **运行中的栈：** 在[第二次出站策略更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#finish-the-egress-policy)之前保持 `anthropic` 不变，因为新值可能会切断旧 pod 的连接。在 `mcpServers` 下添加正向代理及其 `cidr` 和 `port`。

    ```yaml values.yaml
    setup:
      extraEnv:
        - {name: HTTPS_PROXY, value: "http://proxy.example.corp:3128"}
    tunnel:
      client:
        extraEnv:
          - {name: HTTPS_PROXY, value: "http://proxy.example.corp:3128"}
    networkPolicy:
      egress:
        enabled: true
        anthropic: {port: 3128, cidrs: [10.20.0.15/32]}
        mcpServers:
          - {labels: {app: docs-mcp}, namespace: docs, port: 8080}
          - {cidr: 10.0.12.7/32, port: 9000}
    ```
  </Tab>

  <Tab title="Docker Compose">
    在 `docker-compose.yaml` 中，为以下每个服务在 `environment` 下添加一行，例如 `HTTPS_PROXY: http://proxy.example.corp:3128`：

    * **`tunnel-client`：** 使用其现有的 `environment` 键。
    * **`setup`：** 添加一个 `environment` 键。如果您为了使用自己的服务器证书而删除了此服务，请仅跳过此服务。
  </Tab>
</Tabs>

## 将正向代理的 CA 添加到镜像

连接会被检查的镜像必须信任正向代理的 CA。这种信任使正向代理能够读取令牌，因此只构建您的[检查选择](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#choose-what-it-inspects)所需的镜像。这两个镜像是 `tunnel-client` 和 `tunnel-gateway`，后者运行设置组件和 `mcp-proxy`。

如果运行中安装实例的 CA 是由设置组件创建的，即使在撤销令牌之后，也请使用"有设置令牌"这一列。如果没有正向代理的 CA，之后的设置程序运行可能会失败。

| 您的选择 | 有设置令牌 | 使用[您自己的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificates)且没有设置令牌 |
| ----- | ----- | ----- |
| 豁免隧道客户端 | `tunnel-gateway` | 无，直接跳到[配置正向代理](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#configure-the-forward-proxy) |
| 检查所有连接 | 两个镜像 | `tunnel-client` |

您负责[使您构建的镜像保持最新](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#keep-your-images-current)。要将 CA 添加到镜像，请按照以下步骤操作：

<Steps>
  <Step title="验证已发布的镜像">
    验证发行版，并保留摘要。您的镜像没有 Anthropic 的签名，因此此检查仅涵盖已发布的镜像。

    Anthropic 的发布工作流会对 Helm chart 以及两个镜像 `tunnel-gateway`（代理）和 `tunnel-client` 进行签名。Helm、Argo CD 和 Docker 不会检查这些签名，因此请在每次安装或升级之前检查它们。

    请从 [MCP 隧道发行版](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/releases)获取 chart 版本和三个摘要，而不是从镜像仓库获取，因为较旧的已签名发行版同样能通过签名检查。在此处及后续步骤的每个命令中，用该版本和这些摘要替换占位符。每个摘要都以 `sha256:` 开头。如果签名身份发生变化，发行版页面会提供 `--certificate-identity-regexp` 的新值。

    使用 cosign 3 或更高版本检查签名和来源证明。

    ```bash
    (
      set -- \
        --certificate-identity-regexp '^https://github\.com/anthropics/(mcp-gateway|tunnel)/\.github/workflows/publish\.yml@refs/heads/main$' \
        --certificate-oidc-issuer https://token.actions.githubusercontent.com
      for REF in \
        us-docker.pkg.dev/anthropic-public-registry/charts/tunnel@<chart-digest> \
        us-docker.pkg.dev/anthropic-public-registry/images/tunnel-gateway@<gateway-digest> \
        us-docker.pkg.dev/anthropic-public-registry/images/tunnel-client@<client-digest>
      do
        cosign verify "$@" "$REF" > /dev/null &&
          cosign verify-attestation --type slsaprovenance1 "$@" "$REF" > /dev/null &&
          echo "Verified $REF" || exit 1
      done
    )
    ```

    统计 `Verified` 行的数量：

    * **三行：**&#x6309;这些摘要进行部署。要使用[私有镜像仓库](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-your-own-registry)，请将发行版复制到其中。
    * **少于三行：**&#x4E0D;要部署该发行版。请在[验证失败](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#verification-fails)下查找修复方法。
  </Step>

  <Step title="保存正向代理的 CA 证书">
    在一个空目录中，以 PEM 格式将证书保存为 `forward-proxy-ca.crt`。不要包含私钥或其他 CA。
  </Step>

  <Step title="编写 Dockerfile">
    在同一目录中，创建此文件。

    ```dockerfile Dockerfile
    # check=skip=InvalidDefaultArgInFrom
    ARG IMAGE
    FROM ${IMAGE}
    COPY --chmod=644 forward-proxy-ca.crt /etc/ssl/certs/forward-proxy-ca.crt
    ```
  </Step>

  <Step title="构建并推送镜像">
    仅复制您需要的命令，并替换以下值：

    * `linux/amd64`：您的节点或主机的平台
    * `<gateway-digest>` 和 `<client-digest>`：您已验证的摘要
    * `registry.example.corp`：您的镜像仓库
    * `<chart-version>-1`：您为每次构建选择的新标签

    ```bash
    docker build --platform linux/amd64 --build-arg IMAGE=us-docker.pkg.dev/anthropic-public-registry/images/tunnel-gateway@<gateway-digest> \
      -t registry.example.corp/tunnel-gateway:<chart-version>-1 . &&
      docker push registry.example.corp/tunnel-gateway:<chart-version>-1

    docker build --platform linux/amd64 --build-arg IMAGE=us-docker.pkg.dev/anthropic-public-registry/images/tunnel-client@<client-digest> \
      -t registry.example.corp/tunnel-client:<chart-version>-1 . &&
      docker push registry.example.corp/tunnel-client:<chart-version>-1
    ```
  </Step>

  <Step title="固定您的摘要">
    如果您尚未编写此安装实例自己的文件，请记录每个镜像的仓库和摘要，并跳过此步骤的其余部分。

    如果您为正向代理构建了镜像，请将部署指向您构建的每个镜像。

    <Tabs>
      <Tab title="Helm">
        在 `values.yaml` 中，复用现有的 `gateway` 和 `tunnel` 键。在每个镜像的键下设置 `repository` 和 `digest`：`tunnel-gateway` 对应 `gateway.image`，`tunnel-client` 对应 `tunnel.client.image`。

        在 `imagePullSecrets` 下列出一个拉取 Secret，并在部署之前创建它。渲染 chart 时，请检查镜像是否使用了您的摘要。
      </Tab>

      <Tab title="Docker Compose">
        在 `.env` 中，为 `tunnel-gateway` 设置 `PROXY_IMAGE`，为 `tunnel-client` 设置 `TUNNEL_CLIENT_IMAGE`，每项均采用 `<repository>@<digest>` 格式。在每台主机上登录您的镜像仓库。
      </Tab>
    </Tabs>
  </Step>
</Steps>

## 配置正向代理

请您的网络团队应用所需的[正向代理设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#forward-proxy-settings)。每个正向代理都不得对连接设置时间或大小限制。

如果栈已在运行，还请让他们保持到 Anthropic 的直连路径开放，直到您[检查隧道客户端是否使用正向代理](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#check-the-forward-proxy)。

## 继续部署

要继续部署，请按照第一个适用于此安装实例的情况操作：

| 情况 | 操作 |
| ----- | ----- |
| **失败的设置程序** | [重新运行设置程序](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-again)。设置程序一旦成功，请立即继续执行以下各节。 |
| **通过添加集群或主机的步骤开始的新安装实例** | 从您中断的地方继续[添加集群](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-cluster)或[添加主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-host)，本页的操作即告完成。 |
| **新的安装实例** | 从头开始按照[使用 Helm 设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup)或[使用 Docker Compose 设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose)操作；如果您已经开始，则从中断的地方继续。该页面涵盖其余内容，包括在设置程序成功后立即撤销设置令牌（如有），因此本页的操作即告完成。 |
| **运行中的栈** | [应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。然后，继续执行以下各节。 |

如果您的安装实例使用了[其他安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)，请在以下命令中使用该名称代替 `mcp-tunnel`。

### 撤销设置令牌

设置程序一旦成功，请立即撤销设置令牌（如有），并检查隧道的 CA。在 Docker Compose 上，请跳过 Secret 及其命令。

正在运行的安装实例不需要该令牌。如果您为此安装实例存储过令牌，请先删除其 Secret，这不会撤销该令牌。保留该安装实例的 `certificates.setupTokenSecret` 值不变，因为之后的升级和同步无需该 Secret 也能正常进行。

```bash
kubectl -n mcp-tunnel delete secret tunnel-setup
```

如果没有为该隧道创建设置令牌，请跳过以下步骤。

<Warning>
  在设置令牌被撤销或过期之前，其持有者可以在该隧道上添加或撤销 CA。
</Warning>

要撤销设置令牌并检查隧道的 CA，请针对每个令牌执行一次以下步骤：

<Steps>
  <Step title="撤销令牌">
    如果令牌尚未被撤销，请让所有者在隧道页面的 **Setup tokens**（设置令牌）下将其撤销。
  </Step>

  <Step title="打印 CA 指纹">
    为该隧道的每个安装实例[打印 CA 指纹](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint)，包括已停止的安装实例以及任何共享集群或主机的安装实例。在 Helm 上使用每个安装实例自己的名称和集群上下文，在 Docker Compose 上使用其自己的部署目录。新增主机使用其首台主机的 CA。
  </Step>

  <Step title="将指纹与隧道页面进行比较">
    请让所有者将这些指纹与隧道页面上的 **证书** 进行比较，因为撤销令牌不会移除该令牌添加的 CA。正向代理的 CA 预期不会出现在其中。
  </Step>
</Steps>

如果没有人能解释列表中的某个 CA，请与所有者合作，按照[撤销未使用的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate)进行操作，该流程会首先排除安装实例仍在提供的旧 CA。如果在该检查之后仍无法解释该 CA，即使所有者已将其撤销，也请[响应遭入侵的 MCP 隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise)。

### 完成失败的操作

设置程序失败后，请完成失败的安装或流程，然后完成您所遵循的修复的其余部分。

### 检查隧道客户端是否使用正向代理

没有正向代理地址的隧道客户端会直接连接到 Anthropic。它会通过["验证"部分中的连接检查](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#verify)，但当出站策略或您的网络团队关闭直连路径时，它会失去连接。在此检查通过之前，请保持该路径开放。

运行隧道客户端的 `doctor` 命令，该命令会显示客户端如何连接到 Anthropic。

<Tabs>
  <Tab title="Helm">
    等到滚动发布结束，且 `kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway` 不再显示任何旧 pod。

    然后，在该列表中的每个 pod 上运行此命令。将 `<pod>` 替换为 pod 的名称。

    ```bash
    kubectl -n mcp-tunnel exec <pod> -c tunnel-client -- \
      /tunnel-client doctor --config /etc/tunnel-client/config/tunnel-client-config.yaml
    ```
  </Tab>

  <Tab title="Docker Compose">
    在部署目录中运行此命令。

    ```bash
    docker compose exec tunnel-client /tunnel-client doctor --config /etc/tunnel-client/config.yaml
    ```
  </Tab>
</Tabs>

当两个 `relay.anthropic.com` 主机名各自都有一行指明正向代理的 `path` 行，以及一行以 `OK` 开头的 `auth` 行时，检查即通过。`path` 行以 `SKIP` 开头，因为 `auth` 检查会测试连接。如果检查未通过，请停止操作，排除故障原因，然后再次运行该命令：

* **某个主机名没有指明正向代理的 `path` 行：** 为隧道客户端[设置正向代理的地址](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#set-the-address)。在 Helm 上，该地址位于 `tunnel.client.extraEnv` 下。移除与该主机名匹配的任何 `NO_PROXY` 条目。然后，[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。
* **某个 `auth` 行以 `FAIL` 开头：** 首先再次运行该命令，因为 Anthropic 端的部署可能导致短暂失败。如果再次失败，请检查地址和[正向代理设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#forward-proxy-settings)，并在[隧道客户端错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#tunnel-client-connection)中查找该消息。

### 在运行中的栈上完成出站策略

如果您在 chart 的出站策略中将正向代理添加到了 `mcpServers` 下，请进行第二次更改，以移除 pod 到 Anthropic 的直连路径。只有在检查表明每个 pod 都[使用正向代理](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#check-the-forward-proxy)之后才能进行此更改：

<Steps>
  <Step title="将 Anthropic 规则指向正向代理">
    在 `values.yaml` 中，为 `networkPolicy.egress.anthropic` 设置正向代理的 IP 范围和端口。
  </Step>

  <Step title="移除临时条目">
    从 `networkPolicy.egress.mcpServers` 中只移除正向代理这一项。
  </Step>

  <Step title="应用更改">
    对运行中的隧道栈[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。
  </Step>
</Steps>

## 验证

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
    在部署目录中运行此命令。

    ```bash
    docker compose logs tunnel-client | grep -E "relay authenticated|at capacity"
    ```

    `relay authenticated` 行列出了您的路由名称，并且没有出现 `at capacity` 行。
  </Tab>
</Tabs>

如果您的输出不同，请在[检查连接](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#check-the-connection)中查找您的情况。然后，[通过工具调用测试隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call)。

## 参考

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
</CardGroup>
