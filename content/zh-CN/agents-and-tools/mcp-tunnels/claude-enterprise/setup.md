---
title: 在 Claude Enterprise 中使用 Helm 设置 MCP 隧道
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup
description: 在 claude.ai 中创建隧道，使用 Helm、Argo CD 或 kubectl 将隧道栈部署到 Kubernetes，并将您的 MCP 服务器添加为连接器。
---

您作为工程师，使用 Helm、Argo CD、`kubectl apply` 或 Kustomize 部署[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)。所有者（所有者或主要所有者）负责在 claude.ai 中完成相关步骤。请在 bash 或 zsh 中运行命令。如果是 Linux 主机，请改为[使用 Docker Compose 设置隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose)。

如果您在 claude.ai 中已有研究预览版隧道，请先阅读[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)。此类隧道的页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或没有 **Connect tokens**（连接令牌）部分。

## 前提条件

部署需要满足以下条件：

* 一个 Kubernetes 集群，有足够空间容纳三个 pod，每个 pod 请求 1 个 CPU 和 1 GiB 内存（两个 pod 运行，滚动发布时再增加一个）
* `kubectl` 和 Helm 3.19 或更高版本
* [cosign 3 或更高版本](https://docs.sigstore.dev/cosign/system_config/installation/)
* OpenSSL 3

您的组织及其网络还需要满足以下条件：

* [MCP 隧道的访问权限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access)，需向您的 Anthropic 客户团队申请
* Enterprise 计划、一位所有者，以及位于某个[支持的地区](https://platform.claude.com/docs/zh-CN/api/supported-regions)内的所在地
* 已开启 API 密钥创建功能，因为如果未开启，所有者[无法创建隧道的令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#creating-tunnel-tokens-is-turned-off-for-this-organization)
* 如果您有 [IP 允许列表](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#ip-allowlist)，则需由所有者添加部署或其正向代理的出站地址
* 允许 DNS 以及通过 TCP 443 到所需主机名的[出站连接](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#outbound-connections)的防火墙

您的 MCP 服务器必须使用 Streamable HTTP 传输，[要求 OAuth](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security#require-authentication)，并符合 [MCP 服务器的限制](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#limits-to-design-for)。

如果您的网络有正向代理，请先[设置正向代理](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy)。如果您已为此安装实例完成该操作，或者您正在按照[添加主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-host)操作（该流程会复制首台主机的文件），请跳过正向代理的设置。

## 选择由谁创建证书

栈的代理（`mcp-proxy`）需要一个由隧道信任的证书颁发机构（CA）签发的服务器证书。栈的设置组件可以创建这两者，并通过[隧道证书 API](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-certificate-api)（目前处于测试阶段）使用所有者的设置令牌添加该 CA。

`kubectl apply` 和 Kustomize 需要使用 **您自己的服务器证书**。如果多个集群共享一个 CA，您需要选择前两个选项之一。

选择第一个适用的选项，并告知所有者您是否需要设置令牌。

| 选项 | 适用场景 | 权衡 |
| ----- | ----- | ----- |
| 您自己的服务器证书 | CA 密钥必须保留在部署之外 | 您需要创建专用 CA，并自行签发和续期证书 |
| 您自己的 CA | 部署不能拥有设置令牌，或不能访问 `api.anthropic.com` | 您需要创建 CA，且其密钥位于部署中 |
| 设置令牌 | 其他两个选项都不适用 | CA 密钥位于部署中 |

前两个选项即[您自己的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificates)。

## 创建隧道及其令牌

对于现有隧道的另一个安装实例，所有者打开该隧道的页面来代替步骤 1，并以此安装实例为新的连接令牌命名。

在您的组织获得 [MCP 隧道的访问权限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access)后，所有者按照以下步骤创建隧道及其令牌：

<Steps>
  <Step title="创建隧道">
    在 claude.ai 中，前往 [**组织设置 > Tunnels**](https://claude.ai/admin-settings/tunnels) 并点击 **Create tunnel**（创建隧道）。输入一个名称，该名称以后无法更改。
  </Step>

  <Step title="创建连接令牌">
    <Warning>
      任何使用此令牌连接的隧道客户端都可以接收该隧道的任何请求。
    </Warning>

    在隧道页面的 **Connect tokens**（连接令牌）下，点击 **Create connect token**（创建连接令牌）。输入一个名称，并在 **有效期** 下选择有效期限。复制该令牌（仅显示一次），并记录其过期时间，以便[跟踪过期日期](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#track-expiry-dates)。
  </Step>

  <Step title="复制 ID 和域名">
    复制以 `tnl_` 开头的 **Tunnel ID**（隧道 ID），以及形如 `abc123.tunnel.anthropic.com` 的 **域名**。
  </Step>

  <Step title="创建设置令牌">
    <Warning>
      设置令牌的持有者可以在隧道上添加或撤销 CA。
    </Warning>

    如果工程师使用自己的证书，请跳过此步骤。

    在 **Setup tokens**（设置令牌）下，点击 **Create setup token**（创建设置令牌）并输入一个名称。除非您在 **有效期** 下选择 7 天，否则该令牌在 1 天后过期。复制该令牌（仅显示一次）。
  </Step>

  <Step title="移交这些值">
    将 ID 和域名提供给工程师，并通过您组织的密钥管理器发送令牌。
  </Step>
</Steps>

## 验证发行版

如果您为正向代理构建的镜像所基于的发行版与您在此处验证的发行版不同，请在此发行版上[重新构建镜像](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#add-the-ca-to-the-images)。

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

## 准备安装实例

对于[多个集群或主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs)，请在此处设置第一个，之后的每一个都从该页面开始。每个 pod 都运行隧道客户端和代理，chart 将 pod 和代理都称为 `gateway`。

### 编写 values.yaml

<Warning>
  代理不会对其调用方进行身份验证，因此任何能够访问代理的进程都可以访问您的 MCP 服务器。

  只有当您集群的网络插件强制执行 NetworkPolicy 时，chart 的 NetworkPolicy 才会阻止所有到 pod 的入站流量，因此请检查您的网络插件是否会强制执行。
</Warning>

隧道栈至少需要一条[到服务器的路由](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)。每条路由遵循以下规则：

* **名称：** 使用小写字母、数字和连字符。
* **内部 URL：** 使用 `scheme://host:port` 形式，不带路径。`https://` URL 还需要[代理设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#proxy-settings)中的 `include_system_cas` 或已挂载的 `ca_file`。
* **服务器：** 仅路由到[要求 OAuth](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security#require-authentication) 的 MCP 服务器，以及在登录需要时路由到其授权服务器。如果该授权服务器位于您的网络内部，或其源 IP 允许列表阻止了 Anthropic，则该服务器需要一条用于[通过隧道进行 OAuth 登录](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth)的路由。

要编写 `values.yaml`，请按照以下步骤操作：

<Steps>
  <Step title="选择目录">
    如果您保留现有的安装实例，请在新目录中操作，以便保留其文件。
  </Step>

  <Step title="创建文件">
    使用您的隧道 ID、隧道域名和路由创建 `values.yaml`。该文件不包含任何令牌。

    对于现有隧道的另一个安装实例，请使用相同的 ID、域名和路由，并添加 `gateway.replicaCount`（默认为 2），使所有安装实例的隧道客户端总数最多为三个。

    ```yaml values.yaml
    tunnel:
      id: tnl_01...
      domain: abc123.tunnel.anthropic.com
      connectTokenSecret: tunnel-connect
    certificates:
      setupTokenSecret: tunnel-setup
    gateway:
      config:
        routes:
          docs: http://docs-mcp.example.corp:8080
          search: http://10.0.12.7:9000
    ```
  </Step>

  <Step title="限制代理可访问的地址">
    在与 `routes` 同级的位置添加一个 `upstream` 键，并在其下添加 `allowed_ips` 列表，该列表将替换[默认私有范围](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#proxy-settings)。为防范 “server-side request forgery”（服务器端请求伪造），请列出能覆盖您所路由到的服务器的最窄 IPv4 范围。
  </Step>

  <Step title="检查 ID 和域名">
    请让所有者将 `values.yaml`（Helm）或 `.env`（Docker Compose）中的隧道 ID 和域名与隧道页面进行比较，因为设置组件无法检测到错误的域名。
  </Step>

  <Step title="添加其他 chart 值">
    添加您在污点节点、受限出站流量或私有镜像仓库场景下所需的任何 [Helm chart 值](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#helm-chart-values)。
  </Step>
</Steps>

### 添加正向代理值

除非您的网络有正向代理，否则请跳过本节。

<Steps>
  <Step title="准备正向代理的地址">
    通过 `HTTPS_PROXY` 环境变量向设置组件和隧道客户端提供正向代理的地址：

    * 地址以 `http://` 开头。
    * 不要设置 `HTTP_PROXY`。您无需设置 `NO_PROXY`，因为只有到 Anthropic 的连接才会使用正向代理。
    * 如果正向代理要求凭据，最好使用一条让栈无需凭据即可通过的规则。
  </Step>

  <Step title="合并值">
    将以下值合并到 `values.yaml` 中，并复用现有的键，例如 `tunnel`。请勿将凭据放入地址中，因为 pod 规范和 Helm 历史记录会存储该地址。

    除非您使用 [chart 的出站策略](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#egress-policy)，否则请省略 `networkPolicy`。如果您使用该策略，请列出您自己的 MCP 服务器，包括 Helm release 所在命名空间中的服务器，因为第一个 `mcpServers` 条目会终止允许访问该命名空间中 pod 的默认规则。

    使用该策略时，还要像示例中那样为 `anthropic` 提供正向代理的 IP 范围和端口。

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
  </Step>

  <Step title="使用您构建的镜像">
    如果您为正向代理构建了镜像，请将部署指向您构建的每个镜像。

    在 `values.yaml` 中，复用现有的 `gateway` 和 `tunnel` 键。在每个镜像的键下设置 `repository` 和 `digest`：`tunnel-gateway` 对应 `gateway.image`，`tunnel-client` 对应 `tunnel.client.image`。

    在 `imagePullSecrets` 下列出一个拉取 Secret，并在部署之前创建它。渲染 chart 时，请检查镜像是否使用了您的摘要。
  </Step>
</Steps>

### 存储连接令牌

这些步骤将安装实例命名为 `mcp-tunnel`。请保持任何现有安装实例不变，因为复用其名称可能会替换正在运行的栈。在以下情况下，请选择另一个包含 `mcp-tunnel` 的[安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)：

* `mcp-tunnel` 命名空间中已有隧道栈在运行。
* 使用 Argo CD 时，已有 Application 或先前安装实例的命名空间使用了该名称，除非您[在入侵后复用您的文件](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#if-you-reuse-your-files)。
* 您想使用不同的 Helm release 名称。

仅针对此安装实例，请在每个步骤和命令中使用该名称，包括用作命名空间以及在链接页面中使用。

创建专用命名空间和连接令牌的 Secret，并在提示时粘贴令牌。

```bash
kubectl create namespace mcp-tunnel
(
  printf 'Connect token: '; read -rs TOKEN; echo
  [ -n "$TOKEN" ] && printf %s "$TOKEN" |
    kubectl -n mcp-tunnel create secret generic tunnel-connect \
      --from-file=connect-token=/dev/stdin
)
```

`kubectl` 会输出 `secret/tunnel-connect created`。

如果您复用已移除安装实例的命名空间，`kubectl` 会针对该命名空间报告 `AlreadyExists` 错误。只有当 `kubectl -n mcp-tunnel get secrets` 未显示该安装实例在此步骤之前遗留的任何 Secret 时，该错误才是无害的。设置程序会保留它在那里找到的 CA。如果列表中显示了这样的 Secret，请使用另一个[安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)并重复此步骤。如果此步骤在旧命名空间中创建了 `tunnel-connect`，请删除该 Secret。

### 设置证书

如果您使用自己的证书，且隧道已有设置令牌，请先[撤销设置令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup#revoke-the-setup-token)并检查隧道的 CA。然后返回此处，到达该步骤时跳过它。

<Tabs>
  <Tab title="设置令牌">
    安装过程会首先运行设置组件，设置组件会将其 CA 和服务器证书存储在 `mcp-tunnel` Secret 中。任何能够读取该命名空间 Secret 的人都可以读取 CA 密钥。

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

  <Tab title="您自己的 CA">
    如果您已为此选项创建的 CA 在隧道上处于有效状态，且设置程序未拒绝它，请复用该 CA（例如多个集群共享该 CA 时）。在这种情况下，使用其文件（`ca.crt` 和 `ca.key`）并跳过前两个步骤。

    <Steps>
      <Step title="创建 CA">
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

      <Step title="将 CA 添加到隧道">
        与所有者一起，[将 CA 添加到隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-a-ca-to-the-tunnel)。
      </Step>

      <Step title="将 CA 提供给设置组件">
        在 `values.yaml` 中，将 `certificates` 块替换为以下内容。

        ```yaml values.yaml
        certificates:
          caSecret: tunnel-ca
        ```

        在存放要部署的 `ca.crt` 和 `ca.key` 的目录中，创建该 CA 的 Secret。

        ```bash
        kubectl -n mcp-tunnel create secret generic tunnel-ca \
          --from-file=ca.crt --from-file=ca.key
        ```
      </Step>

      <Step title="保护 CA 密钥">
        将 CA 的 `ca.key` 从您创建它的目录移动到您的密钥管理器。如果您复用了某个 CA，请删除您的 `ca.key` 工作副本。
      </Step>
    </Steps>

    CA 的有效期为 5 年，您需要在其过期前 90 天以上[替换您自己的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-your-own-ca)。
  </Tab>

  <Tab title="您自己的服务器证书">
    该部署不运行设置组件，也不运行续期作业，因此请在服务器证书过期之前[续期您的服务器证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate)。

    <Warning>
      请将该 CA 专用于此隧道。任何持有连接令牌的人，只要能从您的 CA 获取您隧道域名的证书，就可以冒充您的代理。
    </Warning>

    如果您已为此选项创建了 CA 且该 CA 在隧道上处于有效状态，请使用其 `ca.crt` 并跳过步骤 1 和 3，因为新的 CA 会占用隧道两个名额中的一个。

    在部署之前创建并检查证书：

    <Steps>
      <Step title="创建 CA">
        在您的证书系统中，创建一个满足所有 [CA 证书要求](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements#ca-certificate-requirements)的自签名根 CA。将其证书保存为 `ca.crt`。
      </Step>

      <Step title="签发服务器证书">
        直接从该 CA 签发满足所有[服务器证书要求](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements#server-certificate-requirements)的 `tls.crt` 和 `tls.key`。使用隧道页面上的域名，在证书中指定以下其中一项：

        * 通配符 `*.<your-tunnel-domain>`
        * 每个路由的主机名，例如 `docs.abc123.tunnel.anthropic.com`
      </Step>

      <Step title="将 CA 添加到隧道">
        与所有者一起，[将 CA 添加到隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-a-ca-to-the-tunnel)。
      </Step>

      <Step title="检查服务器证书">
        [检查服务器证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#check-a-server-certificate)，仅在检查通过后才继续。
      </Step>

      <Step title="将证书提供给代理">
        在 `values.yaml` 中，将 `certificates` 块替换为以下内容。

        ```yaml values.yaml
        certificates:
          serverCertSecret: tunnel-tls
        ```

        在存放证书及其密钥的目录中，创建该 Secret。

        ```bash
        kubectl -n mcp-tunnel create secret generic tunnel-tls \
          --from-file=tls.crt --from-file=tls.key
        ```
      </Step>
    </Steps>
  </Tab>
</Tabs>

## 部署 chart

这些步骤为您提供了一个参考部署，您有责任根据您组织的安全要求对其进行调整。

### 审查渲染后的清单

在存放 `values.yaml` 的目录中，使用您已验证的 chart 版本和摘要将 chart 渲染到 `rendered.yaml`。

```bash
helm template mcp-tunnel \
  oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
  -n mcp-tunnel \
  -f values.yaml > rendered.yaml
```

审查 `rendered.yaml`，并检查每个 `image` 是否都带有您已验证的摘要。您基于已验证镜像为正向代理构建的镜像具有您自己的摘要。

### 安装 chart

<Tabs>
  <Tab title="Helm">
    请在 Helm release 名称中保留 `mcp-tunnel`。如果由脚本提供摘要，请让脚本在值为空时停止，否则 Helm 会安装镜像仓库提供的任意 chart。

    ```bash
    helm install mcp-tunnel \
      oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
      -n mcp-tunnel \
      -f values.yaml &&
      kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel
    ```

    如果安装失败，请在 [Helm 安装因钩子错误而失败](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#helm-install-fails-with-a-hook-error)中查找修复方法。
  </Tab>

  <Tab title="Argo CD">
    <Steps>
      <Step title="创建 Application">
        <Warning>
          复用正在运行的隧道栈的 Application 会替换该栈。
        </Warning>

        为 Application 指定[存储连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup#store-the-connect-token)中的安装实例名称，并将其目标设置为同名的命名空间。

        请勿将设置令牌的 Secret 放入 Application 的清单中，因为设置组件会在 Argo CD 应用这些清单之前运行。使用您自己的 CA 时，也请勿放入 `tunnel-ca`，以免被清理（prune）操作移除。
      </Step>

      <Step title="固定您已验证的 chart">
        **Argo CD 3.1 或更高版本：** 使用此 `oci://` 源，并在 `targetRevision` 中保留 chart 摘要。如果其中填写的是版本号，Argo CD 会部署镜像仓库提供的任意 chart。

        ```yaml
        source:
          repoURL: oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel
          path: .
          targetRevision: <chart-digest>
        ```

        **Argo CD 3.1 之前的版本：** 使用带有 `chart` 字段的源，该字段只接受版本号。将已验证的 chart 复制到您控制且具有不可变标签的镜像仓库，并设置确切的版本。
      </Step>

      <Step title="添加您的值并同步">
        在 `source` 块的 `helm.valuesObject` 下添加您的值。如果您复用了设置 `setup.skip: true` 的值，请在本次同步中将其设置为 `false`。然后进行同步。

        如果同步失败，请在 [Argo CD 同步在运行设置程序时失败](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#an-argo-cd-sync-fails-at-setup)中查找修复方法。
      </Step>

      <Step title="完成部署">
        使用您自己的 CA 时，请在第一次同步后设置 `setup.skip: true`，然后再次同步。如果没有该值，后续的 [Argo CD 上的设置程序运行](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#argo-cd)可能会为正在运行的 pod 提供隧道不信任的证书。当 pod 处于 Ready 状态时继续。
      </Step>
    </Steps>
  </Tab>

  <Tab title="kubectl apply">
    使用 `kubectl apply -f rendered.yaml` 或 Kustomize 应用 `rendered.yaml`。然后运行 `kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel`。
  </Tab>
</Tabs>

如果 pod 未进入 Ready 状态，请在[滚动发布未完成](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#a-rollout-does-not-finish)中查找修复方法。

请将 chart 版本和摘要记录在 `values.yaml` 旁边，因为之后的每次更改都需要它们。请勿删除以下 Secret：

* `tunnel-connect`
* `tunnel-ca` 或 `tunnel-tls`（当 `values.yaml` 引用它时）
* 使用设置令牌或您自己的 CA 时的 `mcp-tunnel`，它保存着用于[续期服务器证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#renew-the-server-certificate)的 CA 密钥

### 撤销设置令牌

使用 **设置令牌** 选项时，请在设置程序成功后立即撤销该令牌。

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

### 检查连接

在隧道客户端的日志中搜索 `relay authenticated`，该日志行表明 Anthropic 已接受[连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials)。

```bash
kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway
kubectl -n mcp-tunnel logs -l app.kubernetes.io/component=gateway -c tunnel-client --prefix --tail=-1 |
  grep -E "relay authenticated|at capacity"
```

每个 pod 在 `READY` 下显示 `2/2`，`relay authenticated` 行列出您的路由名称，并且没有出现 `at capacity` 行。

如果您的输出不同，请在[检查 MCP 隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#check-the-connection)中找到您的情况。只有[验证隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup#verify)中的工具调用才能证明域名和证书是正确的。

## 将您的服务器添加为连接器

对于现有隧道的另一个安装实例，请跳过每个已有连接器的服务器。

每个 MCP 服务器需要一个自定义连接器。其 URL 由路由名称、隧道页面上的隧道域名以及服务器的路径组成，例如 `https://docs.abc123.tunnel.anthropic.com/mcp`。

如果 OAuth 授权服务器位于您的网络内部，或其源 IP 允许列表阻止了 Anthropic，请先确定其属于哪种情况：

* **隧道上没有路由：** 请[设置 OAuth 登录](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth)，以代替以下步骤。
* **有路由但没有[拆分元数据](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#publish-split-metadata)：** 请[设置 Tunnel OAuth configuration](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#set-the-tunnel-oauth-configuration)，以代替以下步骤。
* **有路由且有拆分元数据：** 请检查此 MCP 服务器的 `/.well-known/oauth-protected-resource` 中的 `authorization_servers` 是否列出了该路由的主机名，否则登录可能会失败。如果已列出，请继续。如果未列出，请按照[发布拆分元数据](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#publish-split-metadata)的第 4 步所示编辑该文档。

将连接器 URL、要选择的[身份验证设置](https://claude.com/docs/connectors/custom/add-unlisted#choose-authentication-settings)以及 OAuth 客户端 ID（如有）提供给所有者。要添加连接器，所有者随后按照以下步骤操作：

<Steps>
  <Step title="开始添加自定义连接器">
    在 claude.ai 中，前往 **组织设置 > 连接器**，然后点击 **添加** 或 **添加连接器**。选择自定义连接器选项。如果对话框要求选择类型，请选择 **网页版**。
  </Step>

  <Step title="输入 URL、名称和身份验证设置">
    输入连接器 URL，检查或输入名称，然后选择身份验证设置。
  </Step>

  <Step title="添加连接器">
    保持 **Tunnel OAuth configuration**（隧道 OAuth 配置）关闭，然后点击 **添加**。
  </Step>
</Steps>

## 验证

对于现有隧道的另一个安装实例，请重复该测试，直到此安装实例的 `mcp-proxy` 日志显示状态为 `200` 或 `202` 的 `request completed`。

请与您组织中的一名成员一起测试隧道。该成员在 claude.ai 的连接器设置中找到该连接器，然后点击 **连接** 进行登录，具体如[通过 URL 添加连接器](https://claude.com/docs/connectors/custom/add-unlisted#add-a-connector-by-url)所述。然后，该成员请 Claude 使用该连接器的某个工具。

在调用后的 2 分钟内，运行以下命令。

```bash
kubectl -n mcp-tunnel logs -l app.kubernetes.io/component=gateway \
  -c mcp-proxy --prefix --tail=-1 --since=2m | grep "request completed"
```

找到 `request_host` 中包含连接器主机名的行。您的 MCP 服务器的响应位于 `status` 中：

* **请求时为 `200` 或 `202`：** 隧道正常工作。
* **登录前为 `401`：** 这是正常现象。
* **该调用没有对应的行或为其他状态：** [查找请求失败的位置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#find-where-a-request-failed)。

如果有多个集群或主机，请读取每个集群或主机上的日志，并重复调用，直到每个集群或主机都显示新的一行，除非您的流程指定了要测试的安装实例。

## 清理

仅当您不再需要该隧道时，才[移除隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/remove-a-tunnel)。

## MCP 隧道的更多内容

<CardGroup cols={2}>
  <Card title="MCP 隧道的工作原理" icon="link" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview">
    获取访问权限并跟踪请求的路径。
  </Card>

  <Card title="使用 Docker Compose 设置" icon="rocket" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose">
    在 Linux 主机上部署并测试工具调用。
  </Card>

  <Card title="迁移" icon="code" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration">
    升级发行版或退出研究预览版。
  </Card>

  <Card title="故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting">
    将症状或错误与其修复方法相匹配。
  </Card>
</CardGroup>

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

  <Card title="设置程序修复" icon="tool" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs">
    重新运行设置程序，或撤销未使用的 CA。
  </Card>

  <Card title="发行版" icon="list" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/releases">
    版本和摘要。
  </Card>

  <Card title="错误的域名或 ID" icon="tool" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id">
    更正设置程序存储的值。
  </Card>

  <Card title="证书要求" icon="lock" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements">
    您的 CA 和服务器证书的规则。
  </Card>
</CardGroup>
