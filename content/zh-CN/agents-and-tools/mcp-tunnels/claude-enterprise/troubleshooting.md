---
title: Claude Enterprise 中的 MCP 隧道故障排除
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting
description: 修复 MCP 隧道问题：令牌和设置程序错误、无法连接的隧道客户端、停滞的滚动发布、路由和证书故障，以及 OAuth 错误。
---

找到您遇到的症状，或在 [claude.ai 中的错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#claude-ai-errors)、[设置程序错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-errors)、[隧道客户端错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#tunnel-client-connection)或[代理错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#routes-and-certificates)中查找消息。所有者（所有者或主要所有者）可在 claude.ai 中从 [**组织设置 > Tunnels**](https://claude.ai/admin-settings/tunnels) 打开隧道页面。

对于 claude.ai 中的研究预览版隧道（其页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或者没有 **Connect tokens**（连接令牌）部分），这些说明仅适用于发行版 3.0.0 或更高版本。在更早的发行版上，请按照[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)操作，或联系您的 Anthropic 客户团队。

除非某个步骤另有说明，否则以下规则适用：

* **Helm：** 命令使用 `values.yaml` 和名称 `mcp-tunnel`。
* **Docker Compose：** 命令在安装实例的部署目录中运行。
* **使用[其他安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)的安装实例：** 在其每个步骤和命令中（包括链接页面上的步骤和命令），使用该名称代替 `mcp-tunnel`。
* **Argo CD 或 `kubectl apply`（包括 Kustomize）：** 凡是您的工具没有自己的说明之处，请按照 Helm 的说明操作。

## 添加连接器失败，或未显示任何工具

要找出连接器的请求在何处停止，请按顺序检查其路径上的每个点：

<Steps>
  <Step title="隧道栈已连接">
    检查隧道客户端的连接，即[查找请求失败的位置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#find-where-a-request-failed)中的第一个检查点。隧道页面上的 **就绪** 并不能说明这一点。
  </Step>

  <Step title="隧道位于连接器所在的组织中">
    检查该组织是否在 **Tunnels**（隧道）下列出了该隧道。
  </Step>

  <Step title="隧道拥有证书">
    当隧道页面显示 **需要证书** 时，Claude 不会向该隧道发送任何请求。
  </Step>

  <Step title="连接器 URL 的子域名与每个安装实例中的路由匹配">
    在 Docker Compose 上，它还必须位于 `config/tunnel-client.yaml` 中的 `servers` 下。如果不匹配，请更正 URL 或[添加路由](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/add-a-server#add-the-route)。针对未知名称的请求不会到达代理。
  </Step>

  <Step title="连接器 URL 的路径正确">
    检查连接器 URL 是否包含您的 MCP 服务器的路径，例如 `/mcp`。
  </Step>
</Steps>

## 隧道客户端始终无法连接

运行隧道客户端的 `doctor` 命令，并修复失败的检查项。

<Tabs>
  <Tab title="Helm">
    将 `<pod>` 替换为未处于 Ready 状态的 pod。如果其状态不是 `Running`，请按照[滚动发布未完成](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#a-rollout-does-not-finish)操作。

    ```bash
    kubectl -n mcp-tunnel exec <pod> -c tunnel-client -- \
      /tunnel-client doctor --config /etc/tunnel-client/config/tunnel-client-config.yaml
    ```
  </Tab>

  <Tab title="Docker Compose">
    如果容器未运行，请在[隧道客户端错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#tunnel-client-connection)中查找 `docker compose logs tunnel-client` 输出的错误。

    ```bash
    docker compose exec tunnel-client /tunnel-client doctor --config /etc/tunnel-client/config.yaml
    ```
  </Tab>
</Tabs>

对照结果：

| 结果 | 修复方法 |
| ----- | ----- |
| DNS 或 TCP 失败 | 将您的防火墙规则与栈的[出站连接](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#outbound-connections)进行比较。 |
| TLS 失败 | 如果正向代理拦截 TLS，请使用 [`certificate signed by unknown authority`](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-logs-certificate-signed-by-unknown-authority) 的修复方法。否则，请检查防火墙。 |
| `local proxy` 失败 | 在[代理错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#routes-and-certificates)中查找代理日志中的错误。在 Docker Compose 上，还需检查 `config/tunnel-client.yaml` 中的 `proxy.url` 是否为 `http://mcp-proxy:8080`。 |
| 输出或隧道客户端日志中包含错误消息 | 在[隧道客户端错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#tunnel-client-connection)中查找该消息。 |
| 每项检查均通过 | 检查[隧道容量是否已满](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-is-at-capacity)，或日志是否显示 [`exceeds limit 100`](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-logs-exceeds-limit-100)，因为这两种情况下 `doctor` 都会通过。 |

## Helm 安装因钩子错误而失败

不要删除 `mcp-tunnel` Secret 或其命名空间，因为该 Secret 可能包含已添加到隧道上的证书颁发机构（CA）。

<Steps>
  <Step title="更正错误">
    在[设置程序错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-errors)中查找 `kubectl -n mcp-tunnel logs job/mcp-tunnel-setup` 输出的错误并进行更正。如果该 Job 的 pod 从未启动，请更正 `kubectl -n mcp-tunnel describe pod <pod>` 指出的问题。
  </Step>

  <Step title="重试">
    [重新运行设置程序](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-again)，该页面说明了何时使用 `helm uninstall`。
  </Step>
</Steps>

## 滚动发布未完成

在 Helm 上，请立即更正停滞的 “rollout”（滚动发布），因为旧 pod 只会在重启前继续提供服务。对照新 pod 的状态：

| 状态 | 修复方法 |
| ----- | ----- |
| `Init:Error` 或 `Init:CrashLoopBackOff` | 运行 `kubectl -n mcp-tunnel logs <pod> -c check`。对于证书错误，请检查 [`tls handshake failed`](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#proxy-logs-tls-handshake-failed) 的原因。对于其他错误，请更正其指出的值，然后[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。 |
| `CreateContainerConfigError` | 检查 `tunnel.connectTokenSecret` 是否指向包含 `connect-token` 键的 Secret。 |
| `Init:0/1` | 如果服务器证书的 Secret 或其中某个键缺失，请[重新运行设置程序](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-again)或[重新创建 `tunnel-tls`](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup#set-up-the-certificates)。 |
| `Pending` | 检查集群是否有空间容纳滚动发布所添加的 pod。 |
| `CrashLoopBackOff` | 运行 `kubectl -n mcp-tunnel logs <pod> -c tunnel-client --previous`，并使用 `-c mcp-proxy` 运行相同命令。更正错误指出的值，然后[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。 |
| `Running` 但未 Ready | 同时检查[隧道客户端始终无法连接](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-never-connects)和[隧道容量已满](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-is-at-capacity)。 |
| 其他任何状态 | 更正 `kubectl -n mcp-tunnel describe pod <pod>` 指出的问题。然后，[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。 |

## Argo CD 同步在运行设置程序时失败

如果您尚未处理，请使用[设置程序错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-errors)中的修复方法更正 `kubectl -n mcp-tunnel logs job/mcp-tunnel-setup` 显示的错误。如果该修复方法会重新运行设置程序，请按其操作，它会引导您返回此处。然后，清除失败的同步：

<Steps>
  <Step title="删除同步遗留的对象">
    删除设置程序 Job（连同其日志）以及同步遗留的其他对象。

    ```bash
    kubectl delete job,sa,role,rolebinding,netpol -n mcp-tunnel \
      --field-selector metadata.name=mcp-tunnel-setup
    ```

    使用 Argo CD 时，如果某个对象仍然存在，请移除其 `argocd.argoproj.io/hook-finalizer` finalizer，例如使用 `kubectl edit`。
  </Step>

  <Step title="开始新的同步">
    再次同步。如果新的同步立即失败并显示与第一次同步相同的消息，请再同步一次。
  </Step>
</Steps>

## 验证失败

如果 chart 或镜像在您[验证发行版](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup#verify-the-release)时失败，请不要安装或运行它。对照 cosign 输出的错误：

| 错误 | 修复方法 |
| ----- | ----- |
| `tuf refresh failed` | 允许到 `tuf-repo-cdn.sigstore.dev` 的连接，或从另一台计算机进行验证。 |
| `no signatures found` | 检查 cosign 是否为版本 3 或更高版本、地址是否为 `us-docker.pkg.dev` 上的公共地址，以及摘要是否与 [MCP 隧道发行版](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/releases)一致。然后，重新验证。 |
| 其他错误，或完成上述检查后仍出现 `no signatures found` | 联系您的 Anthropic 客户团队。 |

## 隧道容量已满

在达到上限时被拒绝的隧道客户端会等待，并重复记录 `relay authenticated`。

<Steps>
  <Step title="查找容量日志行">
    不带 `--since` [读取隧道客户端日志](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#find-where-a-request-failed)，并查找 `relay reports this tunnel at capacity`。该行仅在等待开始后大约第一分钟内出现。在 Helm 上，来自 `READY` 下显示 `2/2` 的 pod 的较早日志行无需处理。
  </Step>

  <Step title="如果找到该行，腾出空间">
    如果找到该行，请停止一个您不需要的隧道客户端，并保持在[隧道上限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits)中的上限以下。在 Helm 上，您可以降低 `gateway.replicaCount` 并[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。
  </Step>
</Steps>

如果您必须在 Helm 上以上限运行，请更改[滚动发布策略](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#rollout-strategy)。

## 服务器证书已过期或未续期

如果在 Docker Compose 上整个 `data/` 都已丢失（Docker 可能会报告 `bind source path does not exist`），请先[重新创建数据目录](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#if-data-was-lost)。

如果证书由设置组件签发，请在集群中或[首台主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#first-host)上按以下步骤续期。以下两类安装实例跳过这些步骤：

* **由您签发证书：** [续期您的服务器证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate)。
* **新增的 Docker Compose 主机从首台主机复制证书：** 不要在新增主机上续期。如果首台主机的证书也需要续期，请在首台主机上续期。然后，[复制新证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate)。

<Steps>
  <Step title="完成设置程序的运行">
    如果上次设置程序运行失败，请[重新运行设置程序](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-again)。
  </Step>

  <Step title="运行续期">
    <Tabs>
      <Tab title="Helm">
        ```bash
        kubectl -n mcp-tunnel create job renew-now --from=cronjob/mcp-tunnel-cert-renew
        kubectl -n mcp-tunnel wait --for=condition=complete job/renew-now --timeout=120s
        kubectl -n mcp-tunnel logs job/renew-now
        kubectl -n mcp-tunnel delete job renew-now
        ```
      </Tab>

      <Tab title="Docker Compose">
        ```bash
        docker compose run --rm -T setup renew-cert --output=dir:/data --renew-before=720h
        ```
      </Tab>
    </Tabs>

    成功时，日志显示 `certificate renewal completed successfully`。如果剩余时间超过 30 天，则显示 `not yet due for renewal; skipping`。
  </Step>

  <Step title="如果续期要求，运行设置程序">
    如果日志显示 `setup did not finish the change to a new CA` 或 `run init first`，修复方法取决于 CA 的创建者：

    * **设置组件：** [使用新令牌运行设置程序](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-with-a-new-token)。
    * **您：** [重新运行设置程序](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-again)，无需令牌。

    然后，再次运行续期。如果设置程序已签发新证书，续期会跳过。
  </Step>

  <Step title="启用新证书">
    * **Helm：** 删除每个仍处于 `Init` 状态的 pod，使其重启。
    * **Docker Compose：** [复制新证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate)到所有新增主机。
  </Step>

  <Step title="修复每日续期">
    排除导致每日续期或本次运行停止的原因：

    * **Helm：** 读取 CronJob 中失败 Job 的日志，并检查[出站策略](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#egress-policy)中的 `cert-renew` 规则。
    * **Docker Compose：** 检查[续期计划](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#schedule-certificate-renewal)。
  </Step>
</Steps>

## 登录重定向到无法加载的隧道地址

为成员的浏览器提供一个他们可以访问的登录 URL。[选择 Claude 查找端点的方式](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#choose-a-method)，并使用该方式。使用 Tunnel OAuth configuration（隧道 OAuth 配置）时，将 **Authorization endpoint**（授权端点）设置为登录 URL。

## 浏览器中登录成功，但连接器始终未连接

通过隧道发送令牌交换，因为常见原因是 Claude 无法访问令牌端点。完成以下步骤后，成员需要重新连接：

<Steps>
  <Step title="添加路由">
    [通过隧道路由授权服务器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#route-the-authorization-server-through-the-tunnel)。
  </Step>

  <Step title="将端点指向隧道">
    与所有者一起[设置 Tunnel OAuth configuration](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#set-the-tunnel-oauth-configuration)，在 **Token endpoint**（令牌端点）中填写该路由的隧道主机名；如果有 **Registration endpoint**（注册端点），也在其中填写该主机名。
  </Step>

  <Step title="确认令牌交换">
    在登录过程中，确认代理日志中显示令牌请求已到达，且授权服务器已作出响应。
  </Step>
</Steps>

## OAuth 元数据的更改未生效

请等待 Claude 在某次登录时重新读取元数据，因为您无法清除其已保存的副本。该副本不影响 Tunnel OAuth configuration 中的颁发者和端点。使用该方式或拆分元数据时，Claude 会将 MCP 服务器和授权服务器的元数据一起保存：

* **两次读取均成功：** 登录时，如果已保存的副本超过 5 分钟，Claude 会重新读取两者。
* **任一读取失败：** Claude 可能会在最多 24 小时内继续使用已保存的副本，因此对任一文档的更正（例如对 `resource` 的更正）需要等待。

## claude.ai 中的错误

所有者会看到以下消息和状态。

| 您看到的内容 | 修复方法 |
| ----- | ----- |
| **Creating tunnel tokens is turned off for this organization**（此组织已关闭创建隧道令牌的功能） | 询问您的 Anthropic 客户团队如何允许新的 API 密钥，因为连接令牌和设置令牌遵循该设置。现有令牌在过期前仍可正常使用，因此请在连接令牌过期前询问。 |
| **Token endpoint** 字段拒绝该 URL | 使用 `tunnel.anthropic.com` 下的 URL 或与 **Authorization endpoint** 同源的 URL，因为该字段不接受其他 URL。 |
| **组织设置** 中缺少 **Tunnels** 页面，或其链接打开了其他设置页面 | 确认您是使用 Enterprise 计划的组织中的所有者，并且没有合规配置[排除隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#availability)。如果两项均满足，请向您的 Anthropic 客户团队申请 [MCP 隧道的访问权限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access)。 |
| 隧道页面没有 **Connect tokens**（连接令牌）部分 | 按照[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)操作，因为该隧道来自研究预览版。 |
| **Tunnels** 页面仅允许归档和撤销 | 当您的组织已失去隧道的使用权限时，这是预期行为。 |

### 已达到 10 个隧道的上限

移除隧道会将其归档，而归档是永久性的。请选择一个您不使用的隧道，与运行其隧道栈的人员一起[移除隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/remove-a-tunnel)，或向您的 Anthropic 客户团队咨询该上限。消息 **This organization already has the maximum number of tunnels it may create**（此组织的隧道数量已达到可创建的上限）的修复方法相同。

### 已达到 2 个证书的上限

CA 被撤销后，仍在使用它的任何安装实例上的请求都会立即失败，直到所有者重新添加该 CA 或您替换它为止。请与运行隧道栈的人员一起[撤销未使用的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate)。

## 设置程序错误

设置组件失败时，会记录 `init failed` 及其原因。如果 `registering certificate` 后跟有 401 等状态，请使用该状态对应的行。排除故障原因后，除非该条目给出了其他步骤，否则请[重新运行设置程序](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-again)。

* **Helm：** 使用 `kubectl -n mcp-tunnel logs job/mcp-tunnel-setup` 读取日志。
* **Docker Compose：** 日志使用 Helm chart 的名称。`tunnel.id` 和 `tunnel.domain` 对应 `.env` 中的 `TUNNEL_ID` 和 `TUNNEL_DOMAIN`，`mcp-tunnel` Secret 的每个键对应 `data/` 中的一个文件。

| 状态或消息 | 修复方法 |
| ----- | ----- |
| 400，附带 `maximum of 2 non-archived certificates` | [为新 CA 腾出空间](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-fails-with-a-maximum-of-2-certificates)。 |
| 针对已归档隧道的 400 | 归档是永久性的，因此请设置新隧道。 |
| 针对已禁用或已撤销的客户管理加密密钥的 400 | 请让相关人员重新启用该密钥。 |
| 针对您组织配置的 400，或附带 `Tunnel management API is not enabled` 的 403 | 联系您的 Anthropic 客户团队。 |
| 401 | 检查正向代理是否移除了 `anthropic-beta` 标头。如果是，请让其传递该标头。否则，请[使用新令牌运行设置程序](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-with-a-new-token)。该设置令牌已失效，或是其他凭据，例如连接令牌或开发者 API 密钥。 |
| 附带 `Permission denied` 的 403 | [使用新令牌运行设置程序](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-with-a-new-token)。您存储了其他 API 密钥，或者您的计划或合规配置排除了隧道。 |
| 附带其他消息的 403 | 检查您的组织使用的每项限制，因为新令牌无济于事。对于 IP 允许列表和 Tenant Restrictions，请使用 [`HTTP 403 Forbidden`](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-logs-http-403-forbidden) 的修复方法。 |
| 附带 `Tunnel not found` 的 404 | 将您的隧道 ID 与隧道页面进行比较。如果 ID 不同，请更正您的 ID。如果一致，请[使用新令牌运行设置程序](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-with-a-new-token)。该设置令牌属于另一个隧道。 |
| 附带其他消息的 404 | 使用已通过[验证发行版](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup#verify-the-release)检查的镜像，并检查正向代理（如有）是否传递 `anthropic-beta` 标头。 |
| 503 | 稍后使用同一令牌重新运行设置程序。 |
| `certificate signed by unknown authority` | 从[选择正向代理检查的内容](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#choose-what-it-inspects)开始按照正向代理页面操作。在 **继续部署** 部分，使用设置程序失败对应的情况。 |
| `it has no credential` | [使用新令牌运行设置程序](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-with-a-new-token)。 |
| `Each tunnel has its own domain` | 将您的隧道 ID 和域名与隧道页面进行比较，并更正错误的那一项。如果两者都一致，说明设置程序存储了错误的值，因此请[更正错误的隧道域名或 ID](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#correct-a-wrong-tunnel-domain-or-id)。 |
| `this release runs chart 2.x, and this is chart 3.x` | 对于 chart 3（chart 地址中为 `tunnel`），请使用新的 `values.yaml` 按照[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)操作。若要继续使用 chart 2，无论您的安装实例名称是什么，都请使用带 `mcp-tunnel` 的地址，并在您的值中省略 `tunnel.connectTokenSecret`。 |

### Helm 因 `chart reference digest mismatch` 而停止

不要采用错误消息中给出的镜像仓库摘要，因为它可能属于已被替换的 chart。将命令中的 chart 版本和摘要与您的记录或 [MCP 隧道发行版](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/releases)进行比较。如果两者都正确，请联系您的 Anthropic 客户团队。如果在此期间需要紧急更改，请从 chart 地址中移除 `:<chart-version>`，并保留您已验证的摘要。

### 设置程序因 `the CA that you supply is not usable` 而失败

满足消息其余部分指出的要求。如果这需要新的 CA，且没有安装实例使用设置程序拒绝的 CA，请让所有者撤销被拒绝的 CA。请在添加新 CA 之前执行此操作，因为一个隧道最多持有两个 CA。

对于新 CA，请对照您的情况：

* **您的 CA 无法签发完整 90 天有效期的服务器证书：** 如果它是正在使用的 CA，请不要在此处撤销任何内容。[替换您自己的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-your-own-ca)。
* **其他任何情况：** 在提供 CA 之前，先[将 CA 添加到隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-a-ca-to-the-tunnel)。

在首次安装时，使用新 CA 重复 [Helm 证书设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup#set-up-the-certificates)或 [Docker Compose 证书设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#set-up-the-certificates)中的 **您自己的 CA** 步骤。

### 设置程序因最多 2 个证书的上限而失败

CA 被撤销后，仍在使用它的任何安装实例上的请求都会立即失败，直到所有者重新添加该 CA 或您替换它为止。当日志显示 `maximum of 2 non-archived certificates` 时，请为新 CA 腾出空间：

<Steps>
  <Step title="腾出空间">
    与所有者一起[撤销未使用的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate)。
  </Step>

  <Step title="继续设置">
    如果您移除了设置程序失败的安装实例，请重新[添加集群](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-cluster)或[添加主机](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#add-a-host)。否则，请[重新运行设置程序](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#run-setup-again)。
  </Step>

  <Step title="确认修复">
    [通过工具调用测试隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call)。
  </Step>
</Steps>

## 隧道客户端错误

这些错误出现在[隧道客户端日志](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#find-where-a-request-failed)中，该日志将 Anthropic 的隧道端点称为 `relay`。

| 消息 | 修复方法 |
| ----- | ----- |
| `certificate signed by unknown authority` | 从[选择正向代理检查的内容](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#choose-what-it-inspects)开始按照正向代理页面操作。在 **继续部署** 部分，使用运行中的栈对应的情况。 |
| `HTTP 403 Forbidden` | 检查您的组织使用的每项限制，因为新令牌无济于事。请所有者将缺失的出站地址添加到 [IP 允许列表](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#ip-allowlist)。在正向代理上，允许 WebSocket 升级，并将隧道所在组织加入 [Tenant Restrictions](https://support.claude.com/en/articles/13198485-enforce-network-level-access-control-with-tenant-restrictions) 列表（如有）。 |
| `HTTP 503 Service Unavailable` 或 `authentication service unavailable` | 等待隧道客户端重试。新令牌无济于事。 |
| `exceeds limit 100` | 移除路由、将部分路由迁移到另一个隧道，或向您的 Anthropic 客户团队咨询[路由上限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits)。 |
| `is below minimum supported version` | 对于使用 3.0.0 之前发行版的研究预览版隧道，请按照[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)操作。否则，请[升级到最新发行版](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrade-to-a-new-release)。 |
| `relay disconnected, reconnecting` | 此日志行属于预期情况，因为 Anthropic 可能随时关闭连接，例如在其自身部署期间。隧道客户端会自行重新连接，新请求会使用另一个打开的连接。如果 `attempt` 值持续上升、所有连接中断超过 1 分钟，或某个 pod 不再处于 Ready 状态，请按照[隧道客户端始终无法连接](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-never-connects)操作。 |

### 隧道客户端记录 `HTTP 401 Unauthorized`

在隧道页面上检查令牌的状态，然后[替换连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token)。如果您存储的是设置令牌或其他类型的密钥，它仍然有效。撤销它会切断其他任何使用它的内容，因此请先检查其他用途，再将其撤销。

### 隧道客户端记录 `invalid credential`

排除适用于您的故障原因：

* **连接令牌属于另一个隧道：** [替换连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token)。旧令牌位于另一个隧道的页面上；仅当那里没有安装实例使用它时才撤销它。
* **您的隧道 ID 与隧道页面不同：** [更正错误的隧道域名或 ID](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#correct-a-wrong-tunnel-domain-or-id)。
* **隧道已归档：**&#x5F52;档是永久性的，因此请按照 [Helm 设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup)或 [Docker Compose 设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose)创建新隧道。
* **这是适用于 chart 2 或更早版本、标记为 “This is a beta tunnel”（这是一个测试版隧道）的研究预览版隧道：** 按照[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)操作。
* **您的计划或合规配置排除了隧道：** 联系您的 Anthropic 客户团队。

## 代理错误

这些错误出现在[代理日志](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#find-where-a-request-failed)中。在 Helm 上，新 pod 会在其 `check` 容器中记录启动错误。编辑设置后，请[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。

| 消息 | 修复方法 |
| ----- | ----- |
| `no route for host` | 在 Docker Compose 上，为 `config/tunnel-client.yaml` 中 `servers` 下的每个名称向 `config/mcp-proxy.yaml` 添加路由。 |
| `refused inner TLS handshake` | 将日志行中的 `tunnel_domain` 与隧道页面进行比较。如果不同，请[更正错误的隧道域名或 ID](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#correct-a-wrong-tunnel-domain-or-id)。 |
| `connection from a non-loopback address` | 在 Helm 上，检查 `networkPolicy.ingress.enabled` 是否为 `true`，以及您集群的网络插件是否强制执行 NetworkPolicy。有 pod 自身隧道客户端以外的对象连接到了代理。在 Docker Compose 上，每个请求都会出现此警告。当 `peer_addr` 是 `tunnel-client` 容器的地址时，这属于预期情况。 |

### 代理记录 `upstream connection failed` 或 `DNS lookup failed`

从代理的 pod 或容器中，检查路由的主机和端口、DNS，以及任何防火墙或网络策略。

开启 Helm chart 的[出站策略](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#egress-policy)后，顶层值 `networkPolicy.egress.mcpServers` 也需要包含该服务器。第一个条目会终止允许访问 Helm release 所在命名空间中所有 pod 的默认规则，因此如果该列表为空，请同时添加您的其他服务器。

### 代理记录 `IP validation failed`

在代理所在主机上，或在 Helm 上从集群中的某个 pod，检查 MCP 服务器的主机名解析到的地址。

```bash
dig +short docs-mcp.example.corp
```

保持 IP 验证开启。仅当该地址合法时，才[允许其他地址范围](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#allowed-ips)。

### 代理记录状态为 421 或重定向的 `request completed`

更正服务器的设置或连接器 URL，因为代理会原样返回服务器的响应：

* **服务器返回 421：** 将路由内部 URL 的主机和端口（例如 `docs-mcp.example.corp:8080`）添加到服务器允许的主机中。服务器拒绝了包含它们的 `Host` 标头。
* **服务器返回 301、302、307 或 308：** 将最终路径（如有末尾斜杠，也包括在内）放入连接器 URL 中。

如果服务器根据 `Host` 或转发标头构建其公共 URL，请在服务器配置中设置隧道主机名。代理会移除 `Cookie`、`Forwarded`、`X-Forwarded-*`、`X-Real-IP` 及类似的请求标头，并且不会添加任何转发标头。

### 代理记录 `tls handshake failed`

重新连接期间出现单行此日志属于预期情况。当每个请求都重复出现该行时，说明 Anthropic 拒绝了代理的证书，因此请检查以下每个原因：

| 原因 | 修复方法 |
| ----- | ----- |
| CA 在隧道上未处于有效状态 | [打印 CA 指纹](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint)，并将其与隧道页面上的 **证书** 进行比较。如果您自己的 CA 从未被添加，请让所有者[将 CA 添加到隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#add-a-ca-to-the-tunnel)。如果 CA 已被撤销或已过期，请[替换隧道的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca)。 |
| 路由名称包含下划线 | 连接器 URL 会随名称而变化。请使用连字符重命名路由，因为通配符证书不涵盖下划线。然后，[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)，并使用新 URL [添加连接器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/add-a-server#add-the-connector)。 |
| 服务器证书已过期 | 按照[服务器证书已过期或未续期](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-server-certificate-expired)操作。 |
| 您自己的证书未满足某项要求 | [检查服务器证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#check-a-server-certificate)，并使用通过检查的证书[续期您的服务器证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate)。 |

## 调试提示

如果某个修复方法无效，请先审查您的日志行，因为日志可能包含敏感数据。然后，将隧道 ID 和域名、失败时间、[`doctor` 输出](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-never-connects)以及日志行发送给您的 Anthropic 客户团队。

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

  <Card title="迁移" icon="code" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration">
    升级发行版或退出研究预览版。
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
