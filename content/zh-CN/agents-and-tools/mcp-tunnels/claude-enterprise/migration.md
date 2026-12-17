---
title: Claude Enterprise 中的 MCP 隧道迁移
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration
description: 将隧道升级到新发行版，或从 claude.ai 中的研究预览版隧道迁移。
---

将隧道迁移到当前发行版的步骤取决于它现在运行的内容，而错误的步骤可能会使隧道断开连接。

## 谁需要迁移

如果隧道运行的不是[支持的发行版](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/releases#supported-releases)之一，或者需要更高的发行版，请进行迁移。[**组织设置 > Tunnels**](https://claude.ai/admin-settings/tunnels) 中的隧道页面会显示您的起点。

| 隧道页面显示的内容 | 起点 | 要执行的操作 |
| ----- | ----- | ----- |
| 有 **Connect tokens**（连接令牌）部分，没有 **测试版** 徽章，也没有 **Beta token**（测试版令牌） | 发行版 3.0.0 或更高版本 | [升级到新发行版](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrade-to-a-new-release) |
| 没有 **Connect tokens** 部分，也没有横幅 | 研究预览版，且所在组织没有访问权限 | 请向您的客户团队申请 [MCP 隧道的访问权限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access)，然后再次检查该页面 |
| 横幅 “This is a beta tunnel”（这是一个测试版隧道） | Helm chart 2（或更早版本）或研究预览版的 Docker Compose 文件 | [替换隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#replace-a-research-preview-tunnel) |
| “Use connect tokens for this tunnel”（为此隧道使用连接令牌）或 **Beta token** | chart 的 `3.0.0-alpha` 发行版 | [升级 alpha 发行版](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrade-an-alpha-release) |
| 同上 | 从 alpha 升级而来的发行版 3.0.0 或更高版本 | [升级到新发行版](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrade-to-a-new-release) |

对于最后三行，请根据横幅或令牌而不是徽章进行选择，并先阅读[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)。

## 升级到新发行版

要进行升级，请对[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)的每个安装实例执行以下步骤，并且在发行版通过验证之前不要更改任何文件。

如果您在 claude.ai 中已有研究预览版隧道，请先阅读[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)。此类隧道的页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或没有 **Connect tokens**（连接令牌）部分。

除非某个步骤另有说明，否则以下规则适用：

* **Helm：** 命令使用 `values.yaml` 和名称 `mcp-tunnel`。
* **Docker Compose：** 命令在安装实例的部署目录中运行。
* **使用[其他安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)的安装实例：** 在其每个步骤和命令中（包括链接页面上的步骤和命令），使用该名称代替 `mcp-tunnel`。
* **Argo CD 或 `kubectl apply`（包括 Kustomize）：** 凡是您的工具没有自己的说明之处，请按照 Helm 的说明操作。

<Steps>
  <Step title="验证发行版">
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

  <Step title="重新构建您构建的镜像">
    如果您将 “forward proxy”（正向代理）的 CA 添加到了镜像中，请基于新发行版[重新构建这些镜像](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#keep-your-images-current)，并固定新的 “digest”（摘要）。
  </Step>

  <Step title="准备新发行版">
    <Tabs>
      <Tab title="Helm">
        <Warning>
          不要在 chart 2 的研究预览版安装实例之上部署 chart 3。使用 Argo CD 或应用 `helm template` 的输出时，没有任何机制能阻止它替换该安装实例，因此请对照[早期版本](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#earlier-versions)检查您指定的安装实例。
        </Warning>

        在存放 `values.yaml` 的目录中，使用您已验证的 chart 版本和摘要将 chart 渲染到 `rendered.yaml`。

        ```bash
        helm template mcp-tunnel \
          oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
          -n mcp-tunnel \
          -f values.yaml > rendered.yaml
        ```

        仅当 `rendered.yaml` 中的每个 `image` 都具有您已为此发行版验证或构建的摘要时，才继续操作。
      </Tab>

      <Tab title="Docker Compose">
        仅使用您已验证或构建的摘要，因为每日续期也会运行 `PROXY_IMAGE` 中的镜像。对于 `.env` 中的 `PROXY_IMAGE` 和 `TUNNEL_CLIENT_IMAGE`，请确定每个镜像所属的情况：

        * **您在上一步中固定的镜像：** 保留它。
        * **任何其他镜像：** 设置新的摘要。
      </Tab>
    </Tabs>
  </Step>

  <Step title="应用更改">
    在 Kubernetes 上，使用并记录新发行版的 chart 版本和摘要，后续更改需要用到它们。

    要让单台 Docker Compose 主机持续提供服务，请[无中断地应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change-with-no-gap)。否则，请[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。
  </Step>

  <Step title="测试隧道">
    [通过工具调用测试隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call)。
  </Step>
</Steps>

## 从研究预览版升级

claude.ai 中的 “research preview”（研究预览版）隧道会继续工作。在按照[谁需要迁移](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#who-needs-to-migrate)中对应的行操作之前，请检查以下几点：

<Steps>
  <Step title="检查您的访问权限">
    如果您的组织拥有访问权限，隧道页面会显示 **测试版** 徽章或 **Beta token**。如果两者都看不到，请向您的 Anthropic 客户团队申请 [MCP 隧道的访问权限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access)。研究预览版的访问权限不会沿用。
  </Step>

  <Step title="检查是否有 Tunnels API 密钥">
    如果您使用此密钥进行了安装，请在开始之前，以及此后每次使用此类密钥之后，让所有者（所有者或主要所有者）撤销该密钥。所有者在 **组织设置 > Tunnels** 中的 **Tunnels API** 下点击 **Manage keys**（管理密钥）。

    Helm 会将该密钥记录在 Helm release 历史记录 Secret 中，因此在撤销之前，该密钥始终可以从集群中恢复。
  </Step>

  <Step title="检查 IP 允许列表">
    您组织的 [IP 允许列表](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#ip-allowlist)适用于连接令牌，因此使用连接令牌的安装实例需要一个条目。它不会限制研究预览版隧道的令牌在何处可用。
  </Step>

  <Step title="检查是否有 Beta token">
    在发行版 3.0.0 或更高版本上，不要为了升级而轮换它，因为这会断开使用它的隧道客户端。
  </Step>
</Steps>

### 替换标记为 “This is a beta tunnel” 的隧道

您无法就地升级此隧道，因此请替换它，并在此之前[保持旧隧道正常工作](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#until-you-replace-the-tunnel)。切勿更改旧安装实例的 chart，因为使用 Argo CD 或 `helm template` 时，没有任何机制能阻止 chart 3 替换它。

<Steps>
  <Step title="设置新隧道">
    仅对于新安装实例，在每个步骤和命令中使用[名称 `mcp-tunnel-3`](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name) 代替 `mcp-tunnel`，并将其文件保存在单独的目录中。在保留旧安装实例的同时，按照 [Helm 设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup)或 [Docker Compose 设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose)操作，直到完成测试工具调用。
  </Step>

  <Step title="添加新连接器">
    新域名会为每个连接器提供新的 URL，因此此步骤和接下来的两个步骤会将成员迁移到新连接器。对于您在设置隧道期间未添加的连接器，请让所有者[添加每个连接器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/add-a-server#add-the-connector)。在第 4 步之前保留旧连接器。
  </Step>

  <Step title="将成员迁移到新连接器">
    请成员重新连接。
  </Step>

  <Step title="移除旧连接器">
    等待成员完成连接，然后安排移除旧连接器。在 [**组织设置 > 连接器**](https://claude.ai/admin-settings/connectors) 中，所有者移除每个指向旧域名的自定义连接器。
  </Step>

  <Step title="停止旧安装实例">
    <Warning>
      指定 `mcp-tunnel-3` 的移除命令，或在新安装实例的目录中运行的移除命令，都会作用于新安装实例。
    </Warning>

    对旧隧道的每个安装实例执行此操作，并使用该安装实例自己的名称（默认为 `mcp-tunnel`）。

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
        在旧安装实例的目录中运行 `docker compose down`。然后，从主机的计划任务中移除其续期作业。
      </Tab>
    </Tabs>
  </Step>

  <Step title="归档旧隧道">
    <Warning>
      归档是永久性的。
    </Warning>

    请所有者打开使用旧域名的隧道，并在其三点菜单中选择 **归档**。该隧道没有需要事先撤销的连接令牌或设置令牌。
  </Step>

  <Step title="删除旧凭据">
    对于旧隧道的每个安装实例，使用不指定 `mcp-tunnel-3` 的命令删除凭据：

    * **Helm：** 删除旧安装实例的 Secret，默认为 `mcp-tunnel` 命名空间中的 `mcp-tunnel`。
    * **Docker Compose：** 通过完整路径删除旧安装实例的 `data/` 目录。
  </Step>
</Steps>

#### 在替换隧道之前

旧隧道的服务器证书会在 90 天后过期，因此请检查 [Helm 上的续期](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/deploy-helm#certificate-renewal)或 [Docker Compose 上的续期](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/deploy-compose#certificate-renewal)是否运行。如果令牌或密钥泄露，请[针对研究预览版隧道进行响应](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#if-you-have-a-research-preview-tunnel)。

### 升级 alpha 发行版

`3.0.0-alpha` 发行版使用不同的值和镜像名称，因此请在创建令牌或升级之前联系您的 Anthropic 客户团队获取相关步骤。隧道会保留其 ID、域名和连接器，但升级可能会中断长时间运行的调用。

## 早期版本

研究预览版的 chart 2 名为 `mcp-tunnel`，其代理镜像为 `mcp-proxy`，并且没有隧道客户端镜像。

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
