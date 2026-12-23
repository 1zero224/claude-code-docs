---
title: 在 Kubernetes 上部署
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes
description: 使用发布归档中的两个 Helm chart 在 Kubernetes 集群上安装自托管 Claude Managed Agents 服务器及其沙箱，然后在沙箱 pod 中运行第一个会话。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

本页面将引导您从一个空的 Google Kubernetes Engine (GKE) 集群开始，直到运行一个在沙箱 pod 中执行工具的会话。它使用 “release archive”（发布归档）中的两个 Helm chart，这两个 chart 会在集群上运行整个 “stack”（栈）：

* **`cma-server`：** 应用数据库 schema，并在命名空间 `cma-server` 中的一个 Service 后面运行两个服务器。
* **`cma-sandboxes`：** 在命名空间 `cma` 中运行一个 dispatcher 和沙箱 pod。dispatcher 会轮询服务器以获取工作，并为每个会话分配其专属的沙箱 pod，worker 在其中运行智能体的 shell 和文件工具。

您的 PostgreSQL 数据库位于两者之外。在其他类型的集群上，步骤相同，但集群前提条件和少量 chart 值有所不同。请参阅[其他集群](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#other-clusters)。

## 前提条件

* **一个集群：** Kubernetes 1.30 或更高版本，并具备：

  * Agent Sandbox 控制器（在 GKE 上，即 [Agent Sandbox 插件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#set-up-the-add-on-on-gke)）
  * 运行 gVisor 的节点（在 GKE 上，即 [GKE Sandbox 节点池](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/sandbox-pods)）
  * 强制执行 NetworkPolicy 的网络插件（在 GKE 上，即 Dataplane V2 或 Calico）

* **一个数据库：** 集群可以访问的 PostgreSQL 16 或更高版本。

* **一个镜像仓库：** 集群可以从中拉取镜像的仓库。镜像需要您自行构建。

* **一个 Claude API 密钥：** 服务器使用它进行模型调用。如需使用其他提供商，请参阅[推理提供商](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/inference-provider)。

* **权限：** cluster-admin 权限或同等权限。安装过程会创建命名空间、Role 和一个 ClusterRoleBinding。

* **您机器上的工具：** `helm`、`kubectl`、`docker buildx`、`openssl`，以及 [`ant` CLI](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart#installation)。

* **发布归档：** 如需申请下载访问权限，请联系您的 Anthropic 客户团队。如果您的组织已拥有访问权限，请按照本页面顶部的说明操作。下载归档后，将其解压。本页面上的所有命令都应在其顶层目录中运行。

## 安装栈

<Steps>
  <Step title="构建并推送镜像">
    将这些变量设置为您自己的值。`PLATFORM` 是您节点的架构。`TAG` 是发布版本号，位于归档名称中 `v` 之后。两个 chart 都要求镜像以该版本号作为标签。

    ```bash
    REGISTRY=us-docker.pkg.dev/my-project/cma
    TAG=1.2.3
    PLATFORM=linux/amd64
    ```

    然后构建并推送这三个镜像：

    ```bash
    docker buildx build --platform "$PLATFORM" -f kubernetes/server/Dockerfile -t "$REGISTRY/cma-server-image:$TAG" --push .
    docker buildx build --platform "$PLATFORM" -f kubernetes/dispatcher/Dockerfile -t "$REGISTRY/cma-dispatcher:$TAG" --push .
    docker buildx build --platform "$PLATFORM" -t "$REGISTRY/cma-sandbox:$TAG" --push kubernetes/sandbox
    ```
  </Step>

  <Step title="创建机密文件和数据库">
    创建一个文件，其中包含生成的数据库密码，以及您的 Claude API 密钥的占位符：

    ```bash
    cat > secrets.env <<EOF
    PG_PASSWORD=$(openssl rand -hex 32)
    UPSTREAM_KEY=sk-ant-...
    EOF
    chmod 600 secrets.env
    ```

    在编辑器中打开 `secrets.env`，并将 `sk-ant-...` 替换为您的 Claude API 密钥。然后以管理员身份连接到您的数据库服务器，例如使用 `psql`。运行以下 SQL，使用 `PG_PASSWORD` 的值替换 `...`：

    ```sql
    CREATE ROLE cma_server LOGIN PASSWORD '...';
    GRANT cma_server TO CURRENT_USER;
    CREATE DATABASE cma_server OWNER cma_server;
    ```
  </Step>

  <Step title="创建服务器的命名空间和 Secret">
    创建服务器的命名空间及其 Secret：

    ```bash
    source secrets.env
    ENCRYPTION_KEY=$(openssl rand -base64 32)
    kubectl create namespace cma-server
    kubectl label namespace cma-server pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/enforce-version=latest
    kubectl -n cma-server create secret generic cma-server-db --from-env-file=/dev/stdin <<EOF
    PGPASSWORD=$PG_PASSWORD
    EOF
    kubectl -n cma-server create secret generic cma-server-keys --from-env-file=/dev/stdin <<EOF
    CMA_SERVER__API_KEY=$(openssl rand -hex 32)
    CMA_STORE__CREDENTIALS_ENCRYPTION_KEY=$ENCRYPTION_KEY
    EOF
    kubectl -n cma-server create secret generic cma-server-upstream --from-env-file=/dev/stdin <<EOF
    ANTHROPIC_API_KEY=$UPSTREAM_KEY
    EOF
    ```

    使用 `echo "$ENCRYPTION_KEY"` 打印加密密钥，并在集群之外保留一份副本。服务器使用此密钥来加密其存储的凭据，而恢复的数据库需要它。然后删除 `secrets.env`。`cma-server-db` Secret 会保存数据库密码。
  </Step>

  <Step title="创建沙箱的命名空间和证书">
    创建沙箱的命名空间，以及一个由 dispatcher 提供、沙箱信任的证书：

    ```bash
    kubectl create namespace cma
    kubectl label namespace cma pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/enforce-version=latest
    (umask 077 && openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-384 -pkeyopt ec_param_enc:named_curve -nodes -days 825 \
      -subj "/CN=cma-dispatcher.cma.svc" \
      -addext "subjectAltName=DNS:cma-dispatcher.cma.svc,DNS:cma-dispatcher.cma.svc.cluster.local" \
      -keyout tls.key -out tls.crt)
    kubectl -n cma create secret tls cma-dispatcher-tls --cert=tls.crt --key=tls.key --dry-run=client -o yaml | kubectl apply -f - &&
    kubectl -n cma create configmap cma-dispatcher-ca --from-file=ca.crt=tls.crt --dry-run=client -o yaml | kubectl apply -f - && rm -f tls.key
    ```
  </Step>

  <Step title="安装服务器">
    将以下内容保存为 `cma-server-values.yaml`，填入您的镜像仓库和数据库地址：

    ```yaml
    earlierNames: false   # a new install
    image:
      registry: us-docker.pkg.dev/my-project/cma   # REGISTRY in the build commands
    database:
      # If the database doesn't store passwords as SCRAM, leave out require_auth.
      url: host=10.20.0.5 port=5432 user=cma_server dbname=cma_server sslmode=require require_auth=scram-sha-256   # your database's address
    environments:
      - name: default
        namespace: cma
    ```

    将此行添加到该文件的顶层。将 `1.2.3` 替换为您在第一步中设置为 `TAG` 的版本：

    ```yaml
    release: 1.2.3
    ```

    如果没有 `release`，安装仍可正常进行，但 chart 会拒绝之后的任何 `helm upgrade`，即使该升级只更改某项设置。

    然后安装该 chart：

    ```bash
    helm install cma-server kubernetes/server/chart --namespace cma-server -f cma-server-values.yaml --wait
    kubectl -n cma-server logs job/cma-server-environment-default
    ```

    安装过程会创建环境 `default`，并将其密钥存储在命名空间 `cma` 中的 Secret `cma-environment` 里。第二条命令会打印一行以 `filled Secret cma/cma-environment` 开头的输出。如果首次 `helm install` 失败，请先对该 release 运行 `helm uninstall`，然后再重新安装。
  </Step>

  <Step title="查找要阻止的集群地址">
    此安装允许沙箱访问公共互联网。集群的 API 端点通常具有公共地址，因此沙箱也可能访问到它。要阻止它，您需要在下一步中将其地址列在 `egress.clusterCIDRs` 下。

    要打印该地址，请使用您的集群名称运行 `gcloud container clusters describe my-cluster --format 'value(endpoint)'`。

    chart 本身会阻止私有地址范围 `10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16` 和 `100.64.0.0/10`。如果您的集群有位于这四个范围之外的 pod、service 或节点地址范围，也请将该范围列出。
  </Step>

  <Step title="安装沙箱">
    <Warning>
      使用 `egress.mode: publicInternet` 时，沙箱中的代码可以将其能够读取的任何数据发送到公共互联网。如果您的智能体处理敏感数据或不受信任的内容，请在安装之前[选择更严格的模式](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#what-sandboxes-can-reach)。
    </Warning>

    将以下内容保存为 `cma-values.yaml`，填入您的镜像仓库和上一步中找到的地址：

    ```yaml
    platform: gke
    image:
      registry: us-docker.pkg.dev/my-project/cma   # REGISTRY in the build commands
    egress:
      mode: publicInternet
      clusterCIDRs:
        - 203.0.113.10/32                          # the cluster's API endpoint
      cmaServer:
        pods:
          namespace: cma-server
          matchLabels:
            anthropic.com/role: server
        port: 8400
    ```

    将 `cma-server-values.yaml` 中的 `release` 行复制到此文件中，因为此 chart 在缺少该行时同样会拒绝 `helm upgrade`。

    `egress.cmaServer` 会打开通往您服务器的路径。

    如果您的集群使用以下 DNS 设置之一，请在该文件中添加一行：

    * **Cloud DNS for GKE（Autopilot 集群即使用它）：** `gke: {dns: cloudDns}`
    * **NodeLocal DNSCache：** `gke: {dns: nodeLocalCache, kubeDnsUpstreamIP: <address>}`。要打印该地址，请运行 `kubectl -n kube-system get svc kube-dns-upstream -o jsonpath='{.spec.clusterIP}'`。

    默认情况下，当您的镜像仓库不可用时，沙箱无法启动。要使用节点上已有的镜像，请将 `image.pullPolicy` 设置为 `IfNotPresent`。使用该策略时，切勿重复使用标签，否则节点会继续运行旧镜像。

    然后安装该 chart：

    ```bash
    helm install cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
    ```
  </Step>
</Steps>

## 运行会话

这些步骤使用的是新安装的名称。如果您的服务器 values 文件中包含 `earlierNames: true`，请在[早期的对象和命令名称](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#object-names)中查找应改用的名称。

<Steps>
  <Step title="转发服务器的端口">
    在一个终端中，将服务器的端口转发到您的机器：

    ```bash
    kubectl -n cma-server port-forward --address 127.0.0.1 svc/cma-server 8400:8400
    ```

    使用 `--address 127.0.0.1` 时，如果另一个程序已占用该端口，该命令会失败。在这种情况下，请先释放该端口并再次运行该命令，然后再继续，因为该程序可能会读取您发送到该端口的密钥。请使用 `127.0.0.1`（而不是 `localhost`）访问服务器。
  </Step>

  <Step title="将 CLI 指向您的服务器">
    在第二个终端中，将 `ant` CLI 指向转发的端口，并从 `cma-server-keys` Secret 中读取服务器 API 密钥：

    ```bash
    export ANTHROPIC_BASE_URL=http://127.0.0.1:8400
    export ANTHROPIC_API_KEY=$(kubectl -n cma-server get secret cma-server-keys -o jsonpath='{.data.CMA_SERVER__API_KEY}' | base64 -d)
    ```
  </Step>

  <Step title="创建智能体并让其运行命令">
    按照快速入门中[运行您的第一个会话](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/quickstart#run-your-first-session)的三个步骤操作：创建智能体、启动会话，以及让智能体运行命令。在启动会话步骤中，请将 `compose-sandbox` 替换为 `default`，即 chart 所创建的环境的名称。
  </Step>

  <Step title="查找沙箱 pod">
    智能体会回复运行该命令的 pod 的主机名。在第三个终端中，`kubectl -n cma get pods` 会在 dispatcher 的 pod 旁边列出一个同名的 pod。默认情况下，智能体的轮次结束约 5 分钟后，该 pod 就会消失。如果它不在列表中，请让智能体再次运行 `hostname`。

    要退出聊天，请按 Ctrl+C。
  </Step>
</Steps>

## 在服务器前部署 TLS

服务器在端口 8400 上使用纯 HTTP 通信，而来自您应用程序的请求会携带服务器 API 密钥。在集群外部的客户端连接之前，请在 `cma-server` Service 前面放置一个终止 TLS 的负载均衡器或 ingress。它必须：

* 原样传递请求路径和请求头。
* 接受最大 32 MiB 的请求体。如果您使用 Files API，请设置[更高的上传限制](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/files#considerations)。
* 以非缓冲方式传递响应。
* 将默认读取超时设置为 2 分钟。对于 Git 请求，为匹配 `^/cma-[a-z]+/git/` 的路径将读取超时设置为 10 分钟。
* 仅将流量发送到已就绪的服务器。`cma-server` Service 已经会这样做。直接访问 pod 的负载均衡器必须在每个 pod 上探测 `/cma-server/readyz`，并跳过返回 `503` 的 pod。
* 绝不重新发送服务器已经接受的 `POST`。
* 绝不缓存响应。

要从集群外部进行检查，请运行 `curl -s https://<host>/cma-server/healthz`。响应为 `{"status":"ok"}`。

## 沙箱可以访问的内容

在 `cma-values.yaml` 中，`egress.mode` 决定沙箱可以访问的内容：

| `egress.mode` | 沙箱可以访问的内容 |
| ----- | ----- |
| `closed`（默认值） | 您的服务器和 dispatcher，且无法访问任何 DNS 服务器 |
| `publicInternet` | 您的服务器、dispatcher、DNS 服务器以及公共互联网 |
| `gateway` | 您的服务器、dispatcher，以及通过出口网关访问您列出的主机。请参阅[在 Kubernetes 上启用网关](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#turn-on-the-gateway-on-kubernetes)。 |

“Prompt injection”（提示注入）可能会让智能体将数据发送到其沙箱能够访问的任何地址。请使用能让您的智能体命令正常工作的最严格模式：

* **`closed`，如果命令不需要网络：** 在此模式下，`pip install` 以及对网站的 `curl` 等命令会失败。请参阅[阻止互联网访问](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#closed-mode)。
* **`gateway`，如果命令只需要某些主机：** 仅列出这些主机。沙箱中的代码可以将数据发送到列表中任何接受上传的主机，例如 Git 主机。请不要列出 `api.anthropic.com`。这些沙箱不需要它，而自带开发者 API 密钥的代码可以通过它向外发送数据。如果您尚未安装沙箱，请在[网关步骤](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#install-the-gateway)的最后一条 `helm` 命令中将 `upgrade` 替换为 `install`。
* **`publicInternet`，如果命令需要整个互联网：** 仅将其用于既不处理敏感数据也不处理不受信任内容的智能体。

请在运行实际会话之前选择模式。在切换到 `closed` 或 `gateway`，或从这两种模式切换出来之后，现有沙箱会停止工作，而替换它们会删除其 `/workspace` 文件。

该模式仅限制沙箱自身的流量。模型调用和与 MCP 服务器的连接由您的服务器完成，因此它们在每种模式下都能正常工作。智能体仍可以通过它们发送数据。

### 阻止互联网访问

在 AKS 上，请先满足 [`closed` 模式的要求](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#other-clusters)。在任何集群上，如果沙箱能够访问其节点上的 DNS 服务器（例如 NodeLocal DNSCache），它就不会在此模式下启动。请参阅[启动检查](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#startup-checks)。

`closed` 沙箱没有 DNS，因此它需要您服务器的 IP 地址。安装服务器后，打印该地址：

```bash
kubectl -n cma-server get svc cma-server -o jsonpath='{.spec.clusterIP}'
```

如果您的服务器 values 文件中包含 `earlierNames: true`，则该 Service 名为 `cma-onprem`。请在此命令以及下一个代码块的 `name` 值中使用该名称。

在 `cma-values.yaml` 中，将整个 `egress` 块替换为以下内容，并设置您服务器的地址：

```yaml
egress:
  mode: closed
  closed:
    hosts:
      - name: cma-server.cma-server.svc
        address: 10.96.0.20   # your server's address
  cmaServer:
    pods:
      namespace: cma-server
      matchLabels:
        anthropic.com/role: server
    port: 8400
```

然后应用该文件：

* **首次安装时：** 按照[安装栈](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#install-the-stack)的最后一步安装沙箱。
* **现有安装：** 这会永久删除每个会话的 `/workspace` 文件，即使会话已经结束。请先让正在运行的会话结束，并[复制您需要的文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/restore-a-backup#copy-files)。按照[安装出口网关](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#install-the-gateway)中的"移除早期会话的沙箱"步骤操作。然后运行 `helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait`。

数据仍然可能离开 `closed` 沙箱。例如，自带用于您服务器的密钥或令牌的代码可以将数据存储在那里。在智能体执行实际工作之前，请[检查 ping 是否被阻止](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#check-pings)并[使沙箱无法访问集群 DNS](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#cluster-dns)。然后，查阅[发布归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)中该模式的其他限制。

### 检查 ping 是否被阻止

某些网络插件（例如 k3s 中的 kube-router）允许 ping 绕过网络策略。这样一来，无论您设置了哪种 `egress.mode`，沙箱中的代码都可以通过 ping 将数据发送到任何地址。

要测试您的集群并阻止 ping，请按照以下步骤操作：

1. 使用 `kubectl -n cma get pods -l anthropic.com/role=sandbox -o wide` 列出沙箱 pod 及其地址。

2. 选择两个正在运行、且尚无会话在其中运行过命令的 pod。如果没有两个这样的 pod，请为一个没有工具的智能体启动两个会话，并向每个会话发送一条消息。

3. 从第一个 pod ping 第二个 pod：

   ```bash
   kubectl -n cma exec <first-pod-name> -c worker -- ping -c 2 -W 2 <second-pod-address>
   ```

   如果该命令报告 `100% packet loss`，则 ping 已被阻止，您无需再做任何操作。任何其他错误都无法证明任何结论，因此请修复该错误并重复测试。

4. 如果 ping 得到了应答，请在每个沙箱节点上运行以下命令，并让节点在每次启动时都运行它们。

   将 `veth` 替换为 pod 接口的前缀，该前缀可通过 `ip link` 查看。如果这些接口有 `master`（例如 k3s 上的 `cni0`），请用该名称替换 `veth+`：

   ```bash
   iptables -w -t mangle -I PREROUTING 1 -i veth+ -p icmp --icmp-type echo-request -j DROP
   ip6tables -w -t mangle -I PREROUTING 1 -i veth+ -p ipv6-icmp --icmpv6-type echo-request -j DROP
   ```

5. 重复 ping，并检查其是否报告 `100% packet loss`。

### 使沙箱无法访问集群 DNS

为所有 pod 提供集群 DNS 访问的网络策略，也会让沙箱能够通过 DNS 查询向外发送数据。在 `closed` 和 `gateway` 模式下，请将带有 `anthropic.com/role: sandbox` 标签的 pod 从任何此类策略中排除。

[启动检查](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#startup-checks)可能无法发现这种访问。请在安装时以及每次策略发生更改时，运行[发布归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)里的 DNS 检查。

### 启动检查

如果沙箱能够连接到本应被阻止的地址，它就不会启动。在每种模式下，它都会测试集群的 API Service 和云元数据服务。在 `closed` 和 `gateway` 模式下，它还会测试以下地址：

| 目标 | 地址 | TCP 端口 |
| ----- | ----- | ----- |
| 互联网 | `1.1.1.1`、`2606:4700:4700::1111` | 53、80、443 |
| 集群 DNS（仅 `closed`） | pod 的 `/etc/resolv.conf` 中的服务器 | 53 |
| NodeLocal DNSCache | `169.254.20.10` | 53 |
| Google Cloud 的 DNS | `169.254.169.254` | 53 |
| Amazon VPC 的 DNS | `169.254.169.253`、`fd00:ec2::253` | 53 |
| Azure Kubernetes Service (AKS) 上的 LocalDNS | `169.254.10.10`、`169.254.10.11` | 53 |
| Azure 的 DNS | `168.63.129.16` | 53 |

当检查失败时，沙箱的 `worker` 容器会记录 `refusing to start: this pod can still reach`，后跟一个地址。常见原因包括：

* **策略未被强制执行：** 您的网络插件必须针对该地址的 IP 版本（包括 IPv6）强制执行策略。
* **您自己的规则放行了该地址：** 将沙箱从该网络策略或主机防火墙规则中排除。
* **该地址是节点的 DNS 服务器：** 关闭 [AKS 上的 LocalDNS](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#aks-localdns) 或 [NodeLocal DNSCache](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/nodelocal-dns-cache)，后者也可能在集群 DNS 地址上应答。请相应更新 `cma-values.yaml` 中的任何 `gke.dns` 值。

#### 自行运行检查

在 `closed` 或 `gateway` 模式下升级之前，请测试表中适用于您的模式的地址。按照 [ping 检查](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#check-pings)的第 1 步和第 2 步选择一个沙箱 pod。在该 pod 运行期间，对每个地址和端口使用以下命令：

```bash
kubectl -n cma exec <pod-name> -c worker -- nc -z -w 3 <address> <port> && echo reachable
```

如果该命令打印 `reachable`，则启动检查会失败。对于被阻止的地址，`kubectl` 只会报告退出码。关于 pod 或 `nc` 本身的错误意味着测试未运行。

## 在 GKE 上设置插件

Agent Sandbox 插件至少需要 GKE 1.35.2-gke.1269000。在 1.36.3-gke.1767000 之前，安装会使用该插件的 `v1alpha1` API，而 GKE 的自动升级可能会破坏您的沙箱。

如果您要安装版本 0.16.0，请保持在 GKE 1.35 上并[暂停自动升级](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#hold-upgrades)，因为 GKE 无法将集群退回到更早的次要版本。

要为最新版本的全新安装设置该插件，请按照以下步骤操作：

1. 如果可以，请将集群升级到 1.36.3-gke.1767000 或更高版本。
2. 使用 `gcloud beta container clusters update <cluster> --enable-agent-sandbox` 启用该插件。如果它此前已经启用，即使您没有任何沙箱，也请[检查您是否需要迁移](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#choose-your-path)。
3. 如果集群仍运行较早的版本，请[暂停自动升级](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#hold-upgrades)。安装后，请在暂停结束之前[迁移您的沙箱](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#upgrade-gke)。

在 GKE 1.36.3-gke.1767000 或更高版本上，请避免使用 Helm 4.0.0 至 4.1.0。使用这些版本时，沙箱 chart 可以安装，但可能会拒绝之后的 `helm upgrade`。

## 其他集群

在 `cma-values.yaml` 中，将 `platform` 设置为 `eks`（用于 Amazon EKS）、`aks`（用于 Azure Kubernetes Service (AKS)）或 `generic`（用于任何其他集群）。这三者都需要上游 Agent Sandbox 控制器及其扩展，以及强制执行 NetworkPolicy 的网络插件。此外还需要：

* **Amazon EKS：** 一个节点组，其中 gVisor 的 `runsc` 已注册为名为 `runsc` 的 containerd 处理程序。为这些节点添加标签 `cma.anthropic.com/sandbox-node=true`，并添加污点 `cma.anthropic.com/sandbox-node=true:NoSchedule`。chart 会针对该处理程序注册 `gvisor` RuntimeClass。
* **AKS：** 一个启用了 Pod Sandboxing 的节点池，其标签和污点与 Amazon EKS 上的相同。将集群网络策略引擎的名称（`cilium`、`calico` 或 `azure`）填入 `aks.networkPolicy`。在智能体于其上执行实际工作之前，请先在您的集群上测试该 chart。
* **任何其他集群：** 一个用于 gVisor 或其他沙箱化运行时的 RuntimeClass。将其名称填入 `runtimeClass.name`。

在 AKS 上，`closed` 和 `gateway` 模式需要 `cilium` 引擎、[关闭 LocalDNS](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#aks-localdns)，以及[发布归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)里的额外设置。使用其他引擎时，请保持 `egress.mode: publicInternet`。

如果其中某种集群的节点无法运行 gVisor 或 Kata，您可以[在 `runc` 下运行沙箱](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes/runc)。这样沙箱会共享其节点的内核，隔离程度较低。

归档中的 `kubernetes/chart/examples/` 文件夹为每种类型的集群提供了完整的 values 文件。Amazon EKS 示例会[在会话空闲 7 天后删除其文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#free-a-sessions-volume)。

### 关闭 AKS 上的 LocalDNS

LocalDNS 是每个节点上的 DNS 代理，AKS 可能会自动启用它。在 `closed` 和 `gateway` [出口模式](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#what-sandboxes-can-reach)下，能够访问它的沙箱不会启动。对于这些模式，请在每个可以运行沙箱或出口网关的节点池中关闭它。

将 Microsoft 的 [LocalDNS 配置模板](https://learn.microsoft.com/azure/aks/localdns-custom)保存为 `localdns.json`，并将其顶层 `mode` 设置为 `Disabled`。对于新节点池，请将 `--localdns-config ./localdns.json` 传给 `az aks nodepool add`。

更新现有节点池会重新映像其节点，这会停止正在运行的命令，但会保留 `/workspace` 文件。如果[发布归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)中的测试显示 LocalDNS 已启用，请更新该节点池：

```bash
az aks nodepool update --resource-group my-group --cluster-name my-cluster --name mypool \
  --localdns-config ./localdns.json
```

## 释放会话的卷

按照 chart 的默认设置，每个会话都有一个用于 `/workspace` 的 10 GiB 卷。会话的 pod 消失后，该卷仍会保留，因此会话的下一条消息可以找到其文件。如果某个错误结束了会话，dispatcher 通常会在约 5 分钟内删除该会话的卷。

设置了 `dispatcher.retentionDays` 后，当会话的沙箱停止达到该天数时，dispatcher 可以删除其卷。之后，该会话的下一个沙箱启动时，`/workspace` 中将没有该会话的文件，只有其仓库的新克隆。请选择大于会话等待消息的最长时间与您最长停机时间之和的天数。dispatcher 可能会将卷保留更长时间，因此对于文件必须删除的会话，请将其归档。

| 要释放的内容 | 操作方法 |
| ----- | ----- |
| 单个会话的卷 | 在会话的轮次结束后将其归档。dispatcher 通常会在约 5 分钟内删除该卷。 |
| 无人归档的会话的卷 | 在 `cma-values.yaml` 中设置 `dispatcher.retentionDays`。在您设置该值之前沙箱已停止的天数也会计入，因此删除可能会在您应用该值后约 5 分钟内开始。chart 的默认值 `0` 会关闭此功能。 |

删除会话也会释放其卷，通常在 20 分钟内完成。当 dispatcher 无法访问您的服务器，或服务器拒绝其环境密钥时，dispatcher 不会释放任何卷。

如果您的存储类的回收策略为 `Retain`，卷的磁盘及其文件在任何删除操作（甚至卸载）之后都会保留。

某些早期版本会保留[已删除会话的卷](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#deleted-sessions-volumes)。从这些版本之一升级会永久删除这些卷，因此请先复制出您需要的所有文件。

本节中的命令适用于 GKE。在其他集群上，请使用 `sandboxclaims` 代替 `sandboxes`。

如果您删除了会话但未将其归档，且其卷仍然存在，请自行释放该卷：

1. 在 dispatcher 的日志中查找会话的 ID。此命令可能会为每个看起来已被删除但仍有卷的会话打印一行，ID 位于 `session_id` 之后：

   ```bash
   kubectl -n cma logs deployment/cma-dispatcher --since=6m \
     | grep "could not check the claim's session" | grep "403 Forbidden"
   ```

   dispatcher 每 5 分钟写入一次这些行。如果该会话未列出，请等待 5 分钟后再次运行该命令。如果它仍未列出，请运行 `kubectl -n cma get sandboxes -l anthropic.com/session-id=<session-id>`。如果没有列出任何内容，则该卷已消失。如果列出了一个沙箱，请使用该 ID 继续执行第 2 步。

2. 确认该会话已被删除。在按照[运行会话](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#run-a-session)中的方式转发端口并设置 `ANTHROPIC_API_KEY` 后，运行 `ant --base-url http://127.0.0.1:8400 beta:sessions retrieve --session-id <session-id>`。仅当响应为带有 `Session not found` 的 `404 Not Found` 时才继续。如果该命令打印出一个会话，请停止：该会话并未被删除。

3. 删除拥有该卷的 Kubernetes 对象。除非回收策略为 `Retain`，否则会话的文件会随之一起删除：

   ```bash
   kubectl -n cma delete sandboxes -l anthropic.com/session-id=<session-id>
   ```

## 续期密钥和证书

环境密钥的有效期为 365 天，dispatcher 的证书有效期为 825 天。请在它们到期之前分别续期。

在环境密钥有效期的最后 30 天内，服务器会在每个使用该密钥的请求上记录一条警告。该警告以 `environment key is within 30 days of expiry` 开头。

### 续期 chart 创建的环境密钥

要查看密钥的到期时间，请运行 `kubectl -n cma describe secret cma-environment`。

请在密钥有效期的最后 60 天内，从已安装的发布版本的归档顶层目录中至少运行一次以下两条命令：

```bash
helm upgrade cma-server kubernetes/server/chart --namespace cma-server -f cma-server-values.yaml --wait
kubectl -n cma rollout restart deployment/cma-dispatcher
```

每次运行服务器 chart 的 `helm upgrade` 命令时，如果密钥将在 60 天内到期，它都会在 Secret 中存储一个新密钥。除此之外，没有任何操作会续期该密钥。第二条命令会重启 dispatcher，使其读取新密钥。

### 续期 dispatcher 的证书

返回"创建沙箱的命名空间和证书"步骤。重新运行其中的 `openssl` 命令及其后的两条 `kubectl` 命令。然后使用 `kubectl -n cma rollout restart deployment/cma-dispatcher` 重启 dispatcher。

### 为您自己的 worker 替换环境密钥

chart 只会续期它们自己的密钥。如果您自行创建了密钥（如[创建环境及其密钥](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#create-an-environment-and-its-key)中所述），请使用管理 CLI 替换它。该 CLI 位于发布归档的顶层。

请在[运行会话](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#run-a-session)中的第二个终端中运行这些命令，其中 `ANTHROPIC_API_KEY` 保存着服务器 API 密钥。请在第一个终端中保持端口转发运行。如果您通过其他地址访问服务器，请将该地址作为 `-base-url` 传入，此时无需端口转发。

<Steps>
  <Step title="为同一环境创建新密钥">
    对于 `-env`，请传入该环境的 ID：

    ```bash
    echo "$ANTHROPIC_API_KEY" | ./cma-server-admin mint-key \
      -base-url http://127.0.0.1:8400 -env env_01595EKxaaTTGwwY3kyXdtbs -key-file -
    ```

    该命令会打印新密钥，并在标准错误输出中打印该密钥的 ID 和到期时间。
  </Step>

  <Step title="将您的 worker 迁移到新密钥">
    为每个轮询的进程将新密钥设置为 `ANTHROPIC_ENVIRONMENT_KEY`，然后重启该进程。
  </Step>

  <Step title="吊销旧密钥">
    仍在使用已吊销密钥的 worker 会收到 `401` 错误，并放弃其正在服务的会话。要查找旧密钥的 ID，请使用相同的 `-base-url`、`-env` 和 `-key-file` 标志运行 `list-keys`。当不再有 worker 使用旧密钥时，按该 ID 将其吊销：

    ```bash
    echo "$ANTHROPIC_API_KEY" | ./cma-server-admin revoke-key \
      -base-url http://127.0.0.1:8400 -env env_01595EKxaaTTGwwY3kyXdtbs \
      -key-id etok_01AbCdEfGhIjKlMnOpQrStUv -key-file -
    ```
  </Step>
</Steps>

## 为 GKE 升级迁移沙箱

GKE 的自动升级会将 Agent Sandbox 插件的 `v1alpha1` API 替换为 `v1beta1`，因此您的沙箱也需要随之迁移。

### 谁需要迁移

如果您的集群或沙箱 chart 的任何安装仍在使用 `v1alpha1`，请进行迁移。要检查集群，请打印其存储版本：

```bash
kubectl get crd sandboxes.agents.x-k8s.io -o jsonpath='{.status.storedVersions}'
```

对 `sandboxclaims`、`sandboxtemplates` 和 `sandboxwarmpools` 重复此操作，每个后面都加上 `.extensions.agents.x-k8s.io`。

要检查每个环境的安装，请使用其自己的 Helm release 和命名空间运行 `helm get manifest cma --namespace cma`。然后，读取 `SandboxTemplate` 对象的 API 版本。

如果任一检查显示 `v1alpha1`，您的操作路径取决于您的 GKE 版本：

| GKE 版本 | API | 操作方法 |
| ----- | ----- | ----- |
| 早于 1.36.3-gke.1767000 | GKE 提供 `v1alpha1`。 | [暂停升级](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#hold-upgrades)，然后[迁移到 `v1beta1`](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#move-to-v1beta1)。 |
| 1.36.3-gke.1767000 或更高版本，但早于 1.37.2-gke.1325000 | GKE 同时提供两者，且[未迁移的沙箱可能会出现故障](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/known-issues#agentsandbox-v1alpha1-workload-failures)。 | 暂停升级并立即迁移。 |
| 1.37.2-gke.1325000 或更高版本 | GKE 会移除 `v1alpha1`。如果不迁移，任何沙箱都无法启动。 | [恢复集群](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#recover)。不要从迁移开始。 |

如果之前的迁移中途停止，且两项检查都未显示 `v1alpha1`，请运行[迁移的第 6 步](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#move-to-v1beta1)，该步骤可以安全地重复执行。

### 暂停自动升级

为您的版本[配置维护排除项](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/maintenance-windows-and-exclusions#configuring_a_maintenance_exclusion)，并在其结束之前完成迁移：

| GKE 版本 | 排除项 |
| ----- | ----- |
| 1.35，或从 1.36.3-gke.1767000 起的 1.36 补丁版本 | `no_minor_upgrades` |
| 更早的 1.36 补丁版本，或 1.37 | `no_upgrades`，GKE 会限制其时长 |

### 迁移到 `v1beta1`

您需要以下条件：

* 已运行[最新版本](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade)的服务器
* 该版本的归档，且其镜像已推送
* Helm 3，或 Helm 4.1.1 及更高版本
* 集群管理员权限
* 关闭任何自动同步（例如 Argo CD 的同步），直到其源与您的更改一致

如果您同时也在升级自托管 Claude Managed Agents，顺序取决于您的 GKE 版本：

* **早于 1.36.3-gke.1767000：** 先完成该升级，并在确定会保留新版本后再进行迁移。
* **1.36.3-gke.1767000 或更高版本：** 升级服务器 chart，然后对于沙箱 chart，按照[您的 GKE 版本的路径](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#choose-your-path)操作，而不是使用升级指南中的 `helm upgrade`。

从集群升级开始直到迁移结束，沙箱可能会停止工作。请先在预发布集群上演练，然后在运行中的会话较少时进行迁移。

<Steps>
  <Step title="让 GKE 同时提供两种 API">
    <Warning>
      GKE 无法返回到 1.35，而回滚到版本 0.16.0 或更早版本需要 1.35。
    </Warning>

    如果您的集群早于 1.36.3-gke.1767000，请将其升级到该版本或更高的 1.36 版本。一旦此命令不再返回错误，请立即继续：

    ```bash
    kubectl -n cma get sandboxes.v1beta1.agents.x-k8s.io,sandboxclaims.v1beta1.extensions.agents.x-k8s.io,sandboxtemplates.v1beta1.extensions.agents.x-k8s.io,sandboxwarmpools.v1beta1.extensions.agents.x-k8s.io
    ```

    如果在最初几分钟内出现 `conversion webhook` 错误，请重试。
  </Step>

  <Step title="编辑每个沙箱 values 文件">
    在每个环境的沙箱 values 文件（`cma-values.yaml`）中，如果您设置了 `gke.sandboxAPIVersion`，请将其移除。检查任何 `image.tag` 或 `image.references` 是否与您服务器的版本一致。
  </Step>

  <Step title="切换每个环境">
    在您服务器发布归档的顶层目录中，删除预热池，升级 chart，然后重启 dispatcher 和任何出口网关。请使用每个环境自己的命名空间、Helm release、values 文件和 `--set` 选项：

    ```bash
    kubectl -n cma delete sandboxwarmpools --all
    helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
    kubectl -n cma rollout restart deployment
    ```

    仅在升级成功后再继续。如果升级失败且仅出现 [`.spec.replicas` 上的冲突](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#replicas-conflict)，请在 `helm upgrade` 中添加 `--force-conflicts` 后重复此步骤。
  </Step>

  <Step title="将每个对象存储为 v1beta1">
    如果其他应用程序使用 Agent Sandbox，请先[迁移其对象](https://agent-sandbox.sigs.k8s.io/docs/getting_started/api-migration-guide/)。然后运行以下循环，它涵盖整个集群：

    ```bash
    for type in sandboxes.agents.x-k8s.io sandboxclaims.extensions.agents.x-k8s.io \
      sandboxtemplates.extensions.agents.x-k8s.io \
      sandboxwarmpools.extensions.agents.x-k8s.io; do
      kubectl get "$type" -A \
        -o jsonpath='{range .items[*]}{.metadata.namespace} {.metadata.name}{"\n"}{end}' |
        while read -r namespace name; do
          kubectl -n "$namespace" patch "$type" "$name" --type=merge -p '{}'
        done
    done
    ```

    修复任何被拒绝的补丁的原因，并重复该循环，直到每一行都以 `patched (no change)` 结尾。
  </Step>

  <Step title="将 v1beta1 记录为唯一的存储版本">
    <Warning>
      请先完成第 4 步，因为 Kubernetes 不会检查您是否已完成。`v1alpha1` 移除后，您将无法读取或删除遗漏的对象。
    </Warning>

    对集群运行一次以下命令，否则更高的 GKE 版本会拒绝新沙箱：

    ```bash
    kubectl patch crd sandboxes.agents.x-k8s.io --subresource=status \
      --type=merge -p '{"status":{"storedVersions":["v1beta1"]}}'
    kubectl patch crd sandboxclaims.extensions.agents.x-k8s.io --subresource=status \
      --type=merge -p '{"status":{"storedVersions":["v1beta1"]}}'
    kubectl patch crd sandboxtemplates.extensions.agents.x-k8s.io --subresource=status \
      --type=merge -p '{"status":{"storedVersions":["v1beta1"]}}'
    kubectl patch crd sandboxwarmpools.extensions.agents.x-k8s.io --subresource=status \
      --type=merge -p '{"status":{"storedVersions":["v1beta1"]}}'
    ```
  </Step>

  <Step title="更新所有者引用">
    对每个环境的命名空间运行以下循环，以免被删除的沙箱遗留卷和 Secret：

    ```bash
    for object in $(kubectl -n cma get pvc,secrets,pods,services -o jsonpath='{range .items[?(@.metadata.ownerReferences[0].apiVersion=="agents.x-k8s.io/v1alpha1")]}{.kind}/{.metadata.name} {end}'); do
      kubectl -n cma patch "$object" --type=json -p '[{"op":"replace","path":"/metadata/ownerReferences/0/apiVersion","value":"agents.x-k8s.io/v1beta1"}]'
    done
    ```

    如果准入策略拒绝编辑 Secret，请[从循环中排除 Secret](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#secrets-refused)。
  </Step>
</Steps>

然后，[检查迁移](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#check-the-result)。

#### 如果准入策略拒绝编辑 Secret

从第 6 步的循环中省略 `secrets,`。然后，每当迁移之前创建的沙箱被删除时，请删除名称以 `<sandbox-name>-nonce` 开头的 Secret。否则，其会话将无法获得新的沙箱。

### 恢复先完成升级的集群

如果您的集群在您完成迁移之前就已升级到 1.37.2-gke.1325000，请列出其 API 版本：

```bash
kubectl api-versions | grep agents.x-k8s.io
```

修复方法取决于出现的版本：

* **两个版本都出现：** [修复存储版本](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#failed-to-convert)。
* **仅出现 `v1beta1`：** 对于每个[安装仍使用 `v1alpha1`](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#choose-your-path) 的环境，[重新安装沙箱 chart](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#no-matches-for-kind)。对于其他环境，运行[迁移的第 6 步](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#move-to-v1beta1)。

然后，[检查迁移](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#check-the-result)。

#### 修复存储版本

当某种资源类型仍记录着 `v1alpha1` 时，任何沙箱都无法启动或恢复，dispatcher 会记录 `failed to convert object version`。

<Warning>
  此修复可能会导致某一类型的所有对象都无法读取。请先咨询 Google Cloud 支持，除非迁移的第 4 步已在 1.36.3-gke.1767000 或更高的 1.36 版本上修补了每个对象。
</Warning>

要修复该记录，请按照以下步骤操作：

1. 运行[迁移的第 5 步](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#move-to-v1beta1)。
2. [列出 API 版本](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#recover)，直到仅出现 `v1beta1`。
3. 按照该结果对应的修复方法操作。

#### 重新安装沙箱 chart

如果 GKE 在您切换某个环境之前就移除了 `v1alpha1`，`helm upgrade` 会失败并显示 `no matches for kind "SandboxTemplate"`。请仅在集群不再列出 `v1alpha1` 之后再重新安装。请满足[迁移的要求](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#move-to-v1beta1)，并且如果可以，请先在预发布集群上演练。

重新安装会清除 Helm 的历史记录，但会保留沙箱、卷和网络策略。在完成之前，任何会话都无法获得沙箱。

<Steps>
  <Step title="编辑沙箱 values 文件">
    如果您设置了 `gke.sandboxAPIVersion`，请将其移除。检查任何 `image.tag` 或 `image.references` 是否与您服务器的版本一致。不要更改任何其他 `egress` 或 `gke` 值，因为重新安装不会移除旧策略。
  </Step>

  <Step title="重新安装 chart">
    如果您使用 Helm 4，并且最初是从归档的 Kustomize overlay 安装的，请在此步骤中为 `helm install` 添加 `--server-side=false`。

    这些命令会删除 Helm 的历史记录以及 Helm 无法更新的对象。然后，它们会重新安装 chart。请从您服务器发布归档的顶层目录中运行它们。请使用该环境自己的命名空间、Helm release（也用于 `name=cma` 中）、values 文件和 `--set` 选项：

    ```bash
    kubectl -n cma delete sandboxtemplates,sandboxwarmpools --all
    kubectl -n cma delete secret -l owner=helm,name=cma
    helm install cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
    kubectl -n cma rollout restart deployment
    ```

    如果安装失败，请不要运行 `helm uninstall`，因为它会删除沙箱的网络策略。修复原因后重复此步骤；如果仅 `.spec.replicas` 存在冲突，请为 `helm install` 添加 `--force-conflicts`。
  </Step>

  <Step title="更新所有者引用">
    运行[迁移的第 6 步](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#move-to-v1beta1)。
  </Step>

  <Step title="删除遗留的卷">
    <Warning>
      删除卷会永久删除其文件。
    </Warning>

    在第 3 步之前被删除的沙箱会遗留其卷。将 `kubectl -n cma get pvc` 与 `kubectl -n cma get sandboxes` 进行比较。仅删除其沙箱未被列出的 `workspace-<sandbox-name>` 卷。
  </Step>
</Steps>

### 检查迁移

如果您正在升级自托管 Managed Agents 的过程中，请先完成[启动新发布版本](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#start-the-new-release)。对您既未切换也未重新安装的任何沙箱 chart 运行其中的 `helm upgrade`。

检查[新会话](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#run-a-session)和较早的会话是否都能运行命令。如果不能，请使用 `kubectl -n cma logs deployment/cma-dispatcher` 读取 dispatcher 的日志。仅当两者都能正常工作且[两项版本检查](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#choose-your-path)都未显示 `v1alpha1` 时，才移除维护排除项。

## 卸载栈

这些步骤会删除 `cma` 和 `cma-server` 命名空间及其中的所有内容，包括 Secret、会话的 `/workspace` 卷以及任何数据库。它们不会影响这些命名空间之外的数据库。开始之前，请保存您需要的内容：

* [复制您需要的文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/restore-a-backup#copy-files)，然后返回本页面。无论会话多旧，每个会话都会丢失其文件。
* 要再次使用外部数据库，请复制其密码、加密密钥以及 `CMA_STORE__CREDENTIALS_ENCRYPTION_KEYS_RETIRING` 中的任何早期密钥。它们位于 `cma-server-db` 和 `cma-server-keys` Secret 中。如果您的服务器 values 文件中包含 `earlierNames: true`，请在[早期的对象和命令名称](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#object-names)中查找这些 Secret 的名称。

如果 Argo CD 等工具管理您的部署，请永久关闭其自动同步。

请在卸载 chart 之前删除沙箱。`helm uninstall` 不会停止 dispatcher 为会话创建的沙箱，而这些沙箱会失去其网络访问。

如果您的存储类的回收策略为 `Retain`，已删除卷背后的磁盘会一直保留，直到您将其删除。

<Steps>
  <Step title="停止 dispatcher 并删除沙箱">
    ```bash
    kubectl -n cma scale deployment/cma-dispatcher --replicas=0
    kubectl -n cma delete sandboxwarmpools --all
    kubectl -n cma delete sandboxclaims --all
    ```

    在 GKE 上，还需运行以下命令：

    ```bash
    kubectl -n cma delete sandboxes --all
    ```
  </Step>

  <Step title="等待沙箱消失">
    重复运行此命令，直到沙箱、其 pod 及其卷都已消失：

    ```bash
    kubectl -n cma get sandboxes,pods,pvc
    ```

    任何 `cma-egress` pod 都会保留到下一步。
  </Step>

  <Step title="卸载 chart 并删除命名空间">
    ```bash
    helm uninstall cma --namespace cma
    helm uninstall cma-server --namespace cma-server
    kubectl delete namespace cma cma-server
    ```
  </Step>
</Steps>

## 后续步骤

* **升级：** [升级自托管 Claude Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade)中提供了 `helm upgrade` 命令。
* **更改其他 chart 值：** 请参阅服务器的 `kubernetes/server/chart/values.yaml` 和沙箱的 `kubernetes/chart/values.yaml` 中的注释。
* **从代码中调用 API：** 请参阅[在自托管服务器上调用 API](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api)。
* **在浏览器中工作：** 请参阅[在您的服务器上使用控制台](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/console)。
