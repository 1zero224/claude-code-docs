---
title: Claude Enterprise 中的 MCP 隧道过期和续期
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/maintain
description: 跟踪隧道的令牌和证书何时过期，并检查服务器证书是否续期。
---

当[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)的连接令牌、服务器证书或证书颁发机构（CA）过期时，通过隧道的请求会失败。

如果凭据已泄露，请先[响应泄露](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak)，再进行其他任何操作，即使是研究预览版隧道也是如此。

如果您在 claude.ai 中已有研究预览版隧道，请先阅读[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)。此类隧道的页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或没有 **Connect tokens**（连接令牌）部分。

## 跟踪过期日期

为以下每项[隧道凭据](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials)设置提醒。适用于您的行取决于您的[证书选项](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificates#choose-who-creates-the-certificates)。

所有者（所有者或主要所有者）在 claude.ai 中从 [**组织设置 > Tunnels**](https://claude.ai/admin-settings/tunnels) 打开隧道页面。**撤销**位于每个令牌和 CA 的三点菜单中。一个隧道可以拥有多个连接令牌和 CA，因此请先部署新凭据，再由所有者撤销旧凭据。

| 凭据 | 选项 | 过期日期 | 在此之前需执行的操作 |
| ----- | ----- | ----- | ----- |
| 连接令牌 | 全部 | 在隧道页面上 | [替换连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token) |
| 服务器证书 | 设置令牌或您自己的 CA | 在您的安装实例中 | [检查续期是否运行](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#renew-the-server-certificate) |
| CA | 设置令牌 | 在隧道页面上 | [替换设置程序创建的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-the-ca-that-setup-created) |
| CA | 您自己的 CA | 在隧道页面上 | 提前 90 天以上[替换您自己的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-your-own-ca) |
| 服务器证书 | 您自己的服务器证书 | 由您设置 | [续期您的服务器证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate) |
| CA | 您自己的服务器证书 | 由您设置 | [替换您的服务器证书的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-the-ca-of-your-server-certificate) |

隧道页面会在最后一个有效的连接令牌或 CA 过期前 30 天发出警告，但该警告存在不足：

* 它从不涵盖服务器证书。
* 当另一个安装实例的令牌或 CA 有效期更长时，它不会发出警告。
* 对于 **您自己的 CA** 选项来说，它来得太晚，如[替换您自己的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-your-own-ca) 中所述。

## 检查服务器证书是否续期

检查[栈的每个安装实例](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)。当剩余 30 天或更少时，每日续期会使用该安装实例的 CA 为新证书签名。它不需要令牌或 API 调用，该安装实例的代理也无需重启。

如果使用您自己的服务器证书（每个 `kubectl apply` 安装实例都使用这种方式），请跳过本节，自行[续期您的服务器证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate)。

除非某个步骤另有说明，否则以下规则适用：

* **Helm：** 命令使用 `values.yaml` 和名称 `mcp-tunnel`。
* **Docker Compose：** 命令在安装实例的部署目录中运行。
* **使用[其他安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)的安装实例：** 在其每个步骤和命令中（包括链接页面上的步骤和命令），使用该名称代替 `mcp-tunnel`。
* **Argo CD 或 `kubectl apply`（包括 Kustomize）：** 凡是您的工具没有自己的说明之处，请按照 Helm 的说明操作。

<Tabs>
  <Tab title="Helm">
    `mcp-tunnel-cert-renew` CronJob 负责运行续期，因此请针对其失败的 Job 设置告警。读取过期日期：

    ```bash
    kubectl -n mcp-tunnel get secret mcp-tunnel -o jsonpath='{.data.tls\.crt}' | base64 -d |
      openssl x509 -noout -enddate
    ```
  </Tab>

  <Tab title="Docker Compose">
    只有首台主机会续期。它使用设置隧道时安排的[每日计划](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#schedule-certificate-renewal)。[复制每个新证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs#copy-a-new-certificate)到所有新增主机。在每台主机上读取过期日期：

    ```bash
    sudo openssl x509 -in data/tls.crt -noout -enddate
    ```
  </Tab>
</Tabs>

续期正常运行时，该日期会保持在约 30 天或更久之后。如果日期更近或已过，请参阅[服务器证书已过期或未续期](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-server-certificate-expired)。日期较晚并不能证明续期正常运行，因此请在该日期距今不足 30 天时再次检查。

续期不会检查 CA 的过期日期，因此还需在隧道页面上检查该日期。

## 注意事项

* **更改：** 要部署新的路由或设置，请[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change)。如果您必须在 Helm 上以隧道客户端上限运行，请更改[滚动发布策略](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#rollout-strategy)。
* **移除：** 对于您停用的隧道，请[移除隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/remove-a-tunnel)。

## 参考

<CardGroup cols={2}>
  <Card title="配置" icon="settings" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    代理设置和 chart 值。
  </Card>

  <Card title="限制和凭据" icon="list" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits">
    凭据有效期和上限。
  </Card>
</CardGroup>
