---
title: 在 Claude Enterprise 中使用 Docker Compose 设置 MCP 隧道
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose
description: 在 claude.ai 中创建隧道，使用 Docker Compose 在 Linux 主机上部署隧道栈，并将您的 MCP 服务器添加为连接器。
---

由您（工程师）在 Linux 主机上部署[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)。由一位所有者（所有者或主要所有者）执行 claude.ai 中的步骤。请在 bash 或 zsh 中运行这些命令。如果使用 Kubernetes，请改为[使用 Helm 设置隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup)。

如果您在 claude.ai 中已有研究预览版隧道，请先阅读[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)。此类隧道的页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或没有 **Connect tokens**（连接令牌）部分。

## 前提条件

部署需要以下条件：

* 一台装有 Docker Compose 2.24 或更高版本的 Linux 主机或虚拟机
* 一个有权访问 Docker 和 `sudo` 的用户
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

选择第一个适用的选项，并告知所有者您是否需要设置令牌。

| 选项 | 适用场景 | 权衡 |
| ----- | ----- | ----- |
| 您自己的服务器证书 | CA 密钥必须保留在部署之外 | 您需要创建专用 CA，并自行签发和续期证书 |
| 您自己的 CA | 部署不能拥有设置令牌，或不能访问 `api.anthropic.com` | 您需要创建 CA，且其密钥位于部署中 |
| 设置令牌 | 其他两个选项都不适用 | CA 密钥位于部署中 |

前两个选项即[您自己的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificates)。

## 创建隧道及其令牌

如果您只需要在一个运行中的 Docker Compose 安装实例之外再增加一台主机，请改为[添加主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-host)，而不是按照本页操作。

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

## 编写部署文件

这些步骤为您提供了一个参考部署，您有责任根据您组织的安全要求对其进行调整。

如需更多主机，请先在此处设置第一台，然后[添加主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-host)。

### 准备部署目录

对于现有隧道的另一个安装实例，请使用相同的隧道 ID 和域名。对于任何安装实例，如果您已将发行版复制到私有镜像仓库，请在 `PROXY_IMAGE` 和 `TUNNEL_CLIENT_IMAGE` 中使用复制后镜像的地址。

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

在此目录中运行其余命令。

请让所有者将 `values.yaml`（Helm）或 `.env`（Docker Compose）中的隧道 ID 和域名与隧道页面进行比较，因为设置组件无法检测到错误的域名。

### 编写 docker-compose.yaml

<Warning>
  代理不会对其调用方进行身份验证，因此任何能够访问代理的进程都可以访问您的 MCP 服务器。
</Warning>

让其他进程远离代理：

* 确保 Compose 文件中没有 `ports` 条目。
* 不要让其他容器接入 Compose 创建的 Docker 网络。
* 限制可以在主机上运行进程的人员。

创建 Compose 文件。

```bash
cat > docker-compose.yaml <<'EOF'
x-hardening: &hardening
  user: "65532:65532"
  read_only: true
  security_opt:
    - no-new-privileges:true
  cap_drop:
    - ALL
  logging:
    options:
      max-size: "10m"
      max-file: "3"

services:
  setup:
    <<: *hardening
    image: ${PROXY_IMAGE:?}
    entrypoint: ["/setup"]
    command:
      - init
      - --api-url=https://api.anthropic.com
      - --output=dir:/data
      - --transport=relay
      - --tunnel-id=${TUNNEL_ID:?}
      - --tunnel-domain=${TUNNEL_DOMAIN:?}
      - --skip-token
      - --register-ca
    volumes:
      - ./data:/data
    profiles: ["setup"]

  mcp-proxy:
    <<: *hardening
    image: ${PROXY_IMAGE:?}
    command: ["-config=/etc/mcp-gateway/config.yaml", "-tunnel-domain=${TUNNEL_DOMAIN:?}"]
    # 仅限这些文件：代理不得读取 CA 密钥或连接令牌。
    volumes:
      - {type: bind, source: ./config/mcp-proxy.yaml, target: /etc/mcp-gateway/config.yaml, read_only: true, bind: {create_host_path: false}}
      - {type: bind, source: ./data/tls.crt, target: /data/tls.crt, read_only: true, bind: {create_host_path: false}}
      - {type: bind, source: ./data/tls.key, target: /data/tls.key, read_only: true, bind: {create_host_path: false}}
    restart: unless-stopped
    # 长于代理配置中的 shutdown_timeout
    stop_grace_period: 35s

  tunnel-client:
    <<: *hardening
    image: ${TUNNEL_CLIENT_IMAGE:?}
    command: ["connect", "--config=/etc/tunnel-client/config.yaml"]
    environment:
      TUNNEL_ID: ${TUNNEL_ID:?}
    # Compose 会先停止客户端再停止代理，并随代理一起重启客户端。
    depends_on:
      mcp-proxy: {condition: service_started, restart: true}
    volumes:
      - {type: bind, source: ./config/tunnel-client.yaml, target: /etc/tunnel-client/config.yaml, read_only: true, bind: {create_host_path: false}}
      - {type: bind, source: ./data/connect-token, target: /etc/tunnel-client/connect-token, read_only: true, bind: {create_host_path: false}}
    restart: unless-stopped
    # 长于客户端配置中的 drain_timeout
    stop_grace_period: 70s
EOF
```

### 添加正向代理值

除非您的网络有正向代理，否则请跳过本节。

<Steps>
  <Step title="准备正向代理的地址">
    通过 `HTTPS_PROXY` 环境变量向设置组件和隧道客户端提供正向代理的地址：

    * 地址以 `http://` 开头。
    * 不要设置 `HTTP_PROXY`。您无需设置 `NO_PROXY`，因为只有到 Anthropic 的连接才会使用正向代理。
    * 如果正向代理要求凭据，最好使用一条让栈无需凭据即可通过的规则。
  </Step>

  <Step title="将地址添加到 Compose 文件">
    在 `docker-compose.yaml` 中，为以下每个服务在 `environment` 下添加一行，例如 `HTTPS_PROXY: http://proxy.example.corp:3128`：

    * **`tunnel-client`：** 使用其现有的 `environment` 键。
    * **`setup`：** 添加一个 `environment` 键。如果您为了使用自己的服务器证书而删除了此服务，请仅跳过此服务。
  </Step>

  <Step title="使用您构建的镜像">
    如果您为正向代理构建了镜像，请将部署指向您构建的每个镜像。

    在 `.env` 中，为 `tunnel-gateway` 设置 `PROXY_IMAGE`，为 `tunnel-client` 设置 `TUNNEL_CLIENT_IMAGE`，每项均采用 `<repository>@<digest>` 格式。在每台主机上登录您的镜像仓库。
  </Step>
</Steps>

### 编写代理和客户端配置

隧道栈至少需要一条[到服务器的路由](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)。每条路由遵循以下规则：

* **名称：** 使用小写字母、数字和连字符。
* **内部 URL：** 使用 `scheme://host:port` 形式，不带路径。`https://` URL 还需要[代理设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#proxy-settings)中的 `include_system_cas` 或已挂载的 `ca_file`。
* **服务器：** 仅路由到[要求 OAuth](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security#require-authentication) 的 MCP 服务器，以及在登录需要时路由到其授权服务器。如果该授权服务器位于您的网络内部，或其源 IP 允许列表阻止了 Anthropic，则该服务器需要一条用于[通过隧道进行 OAuth 登录](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth)的路由。

对于现有隧道的另一个安装实例，请使用相同的路由。

在部署目录中创建配置文件，并进行以下编辑：

* 将 `docs` 和 `search` 替换为您的路由。每个路由列出两次：一次在代理配置的 `routes` 下，一次按名称在隧道客户端配置的 `servers` 下。
* 为防范 “server-side request forgery”（服务器端请求伪造），请将 `upstream.allowed_ips` 设置为覆盖您所路由到的服务器的最窄范围。
* 保持 `${TUNNEL_ID}` 原样不变。

```bash
cat > config/mcp-proxy.yaml <<'EOF'
listen_addr: ":8080"
log_level: info
shutdown_timeout: 30s
# 设置此项后，代理会拒绝此文件中的未知键。
local_tunnel_client: true
tls:
  cert_file: /data/tls.crt
  key_file: /data/tls.key
routes:
  docs: http://docs-mcp.example.corp:8080
  search: http://10.0.12.7:9000
upstream:
  allowed_ips:
    - 10.0.0.0/8
EOF

cat > config/tunnel-client.yaml <<'EOF'
relay:
  tunnel_id: ${TUNNEL_ID}
  token_file: /etc/tunnel-client/connect-token
proxy:
  url: http://mcp-proxy:8080
  allow_non_loopback: true
drain_timeout: 60s
servers:
  - name: docs
  - name: search
EOF

chmod 644 config/*.yaml
```

## 设置证书

如果您使用自己的证书，且隧道已有设置令牌，请先[撤销设置令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#revoke-the-setup-token)并检查隧道的 CA。然后返回此处，到达该步骤时跳过它。

<Tabs>
  <Tab title="设置令牌">
    在部署目录中运行设置组件，它会将其 CA 和代理的服务器证书写入 `data/`，并保留它在该目录中找到的 CA。在提示处粘贴设置令牌。

    ```bash
    (
      printf 'Setup token: '; read -rs API_TOKEN; echo
      export API_TOKEN
      docker compose run --rm -T -e API_TOKEN setup </dev/null
    )
    ```

    日志以 `init completed successfully` 结尾。

    如果设置程序失败，请保留 `data/`，更正[设置程序错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-errors)，然后再次运行该命令。
  </Tab>

  <Tab title="您自己的 CA">
    CA 的有效期为 5 年，您需要在其过期前 90 天以上[替换您自己的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-your-own-ca)。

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

      <Step title="将设置组件指向 CA">
        在 `docker-compose.yaml` 中，将 `--register-ca` 行替换为以下这一行。

        ```yaml docker-compose.yaml
              - --ca-dir=/data/own-ca
        ```
      </Step>

      <Step title="复制 CA 并运行设置程序">
        在部署目录中，将 CA 复制到 `data/` 中，然后运行设置程序。

        ```bash
        sudo install -d -m 0700 -o 65532 -g 65532 data/own-ca &&
          sudo install -m 0400 -o 65532 -g 65532 /path/to/ca.crt /path/to/ca.key data/own-ca/ &&
          docker compose run --rm -T setup
        ```

        日志以 `init completed successfully` 结尾。如果不是，请更正[设置程序错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-errors)。
      </Step>

      <Step title="保护 CA 密钥">
        将 CA 的 `ca.key` 从您创建它的目录移动到您的密钥管理器。如果您复用了某个 CA，请删除您的 `ca.key` 工作副本。

        保留 `data/own-ca` 中的副本，设置程序会读取它。
      </Step>
    </Steps>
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

      <Step title="移除设置组件">
        从 `docker-compose.yaml` 中删除 `setup` 服务。
      </Step>

      <Step title="将证书提供给代理">
        在部署目录中，将证书及其密钥复制到 `data/` 中。

        ```bash
        sudo install -m 0600 -o 65532 -g 65532 /path/to/tls.crt /path/to/tls.key data/
        ```
      </Step>
    </Steps>
  </Tab>
</Tabs>

### 撤销设置令牌

使用 **设置令牌** 选项时，请在设置程序成功后立即撤销该令牌。运行中的安装实例及其续期都不需要它。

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

## 启动栈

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

然后，启动栈。

```bash
docker compose up -d
```

### 安排证书续期

只有在您使用自己的服务器证书时才可跳过本节。

一条每日运行的命令会在有效期为 90 天的服务器证书剩余 30 天或更少时[续期服务器证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#renew-the-server-certificate)。要测试并安排该命令，请按照以下步骤操作：

<Steps>
  <Step title="测试命令">
    将部署目录的路径填入此命令并运行一次。

    ```bash
    cd /path/to/mcp-tunnel && docker compose run --rm -T setup renew-cert --output=dir:/data --renew-before=720h
    ```

    在新的安装实例上，日志显示 `server certificate not yet due for renewal; skipping`。
  </Step>

  <Step title="安排命令">
    以有权访问 Docker 的用户身份安排该命令每日运行（例如使用 cron），并在其失败时发出告警。
  </Step>
</Steps>

### 保护数据目录

`data/` 目录存放 TLS 密钥、连接令牌，以及（除非您使用自己的服务器证书）CA 密钥。请使用您的文件权限和静态加密控制措施来保护它。将对 Docker 的访问权限视为 root 访问权限，并保留一份加密备份。每次有新的 CA 或令牌后，请更新备份。

### 检查连接

在隧道客户端的日志中搜索 `relay authenticated`，该日志行表明 Anthropic 已接受[连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials)。

```bash
docker compose logs tunnel-client | grep -E "relay authenticated|at capacity"
```

`relay authenticated` 行列出了您的路由名称，并且没有出现 `at capacity` 行。

如果您的输出不同，请在[检查 MCP 隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#check-the-connection)中找到您的情况。只有[验证隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#verify)中的工具调用才能证明域名和证书是正确的。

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
docker compose logs --since 2m mcp-proxy | grep "request completed"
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

  <Card title="使用 Helm 设置" icon="rocket" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup">
    在 Kubernetes 上部署并测试工具调用。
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
