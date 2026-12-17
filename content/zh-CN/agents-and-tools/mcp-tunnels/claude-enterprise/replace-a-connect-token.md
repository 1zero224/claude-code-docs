---
title: 在 Claude Enterprise 中替换 MCP 隧道连接令牌
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token
description: 在所有者撤销旧连接令牌之前，将隧道的每个安装实例切换到新的连接令牌。
---

您的[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)中的 “tunnel client”（隧道客户端）在启动时读取[连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials)，并在令牌过期后不久断开连接。

如果令牌已泄露，请改为[响应已泄露的凭据](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak)，即使是研究预览版隧道也是如此。

如果您在 claude.ai 中已有研究预览版隧道，请先阅读[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)。此类隧道的页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或没有 **Connect tokens**（连接令牌）部分。

## 将每个安装实例切换到新令牌

所有者（所有者或主要所有者）在 claude.ai 中从 [**组织设置 > Tunnels**](https://claude.ai/admin-settings/tunnels) 打开隧道的页面。要获取新令牌，请让所有者在该页面执行以下操作：

<Steps>
  <Step title="创建新令牌">
    在 **Connect tokens**（连接令牌）下创建一个令牌。每个令牌都需要一个唯一的名称，因此请加上日期。
  </Step>

  <Step title="移交令牌">
    通过您的密钥管理器发送该令牌，令牌只显示一次。
  </Step>

  <Step title="保持旧令牌有效">
    保留旧令牌，因为当栈的某个安装实例的令牌被撤销时，该安装实例会断开连接。
  </Step>
</Steps>

然后，记录新令牌的过期时间，并切换每个使用旧令牌的安装实例。

除非某个步骤另有说明，否则以下规则适用：

* **Helm：** 命令使用 `values.yaml` 和名称 `mcp-tunnel`。
* **Docker Compose：** 命令在安装实例的部署目录中运行。
* **使用[其他安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)的安装实例：** 在其每个步骤和命令中（包括链接页面上的步骤和命令），使用该名称代替 `mcp-tunnel`。
* **Argo CD 或 `kubectl apply`（包括 Kustomize）：** 凡是您的工具没有自己的说明之处，请按照 Helm 的说明操作。

<Tabs>
  <Tab title="Helm">
    如果令牌的 Secret 是您自己创建的，请使用一个新的 Secret：

    <Steps>
      <Step title="将令牌存储在新 Secret 中">
        将新的连接令牌存储在新 Secret 中。

        ```bash
        (
          printf 'Connect token: '; read -rs TOKEN; echo
          [ -n "$TOKEN" ] && printf %s "$TOKEN" |
            kubectl -n mcp-tunnel create secret generic "tunnel-connect-$(date +%Y%m%d%H%M)" \
              --from-file=connect-token=/dev/stdin
        )
        ```

        `kubectl` 会打印新 Secret 的名称。
      </Step>

      <Step title="切换到新 Secret">
        记录您的值中 `tunnel.connectTokenSecret` 所指定的旧名称。在该处设置新名称。

        [应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)，然后等到没有旧 pod 残留，且每个新 pod 都处于 Ready 状态（已连接到 Anthropic）。

        如果新 pod 未变为 Ready，请保留旧令牌，重新设置旧名称，并应用该更改。
      </Step>

      <Step title="检查正在使用的 Secret">
        打印每个 pod 读取的连接令牌 Secret。

        ```bash
        kubectl -n mcp-tunnel get pods -l app.kubernetes.io/instance=mcp-tunnel,app.kubernetes.io/component=gateway \
          -o jsonpath='{..env[?(@.name=="TUNNEL_TOKEN")].valueFrom.secretKeyRef.name}'
        ```

        仅当输出包含新名称且不包含其他名称时才继续。
      </Step>
    </Steps>
  </Tab>

  <Tab title="使用密钥工具的 Helm">
    如果由密钥工具将令牌写入 Secret，请保留该 Secret 并重启 pod：

    <Steps>
      <Step title="写入新令牌">
        让该工具写入新令牌，并确认 Secret 中保存的是新令牌。
      </Step>

      <Step title="重启 pod">
        将 `tunnel.tokenVersion` 更改为任意新值，然后[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。等待直到没有旧 pod 剩余，且每个新 pod 都处于 Ready 状态。
      </Step>
    </Steps>
  </Tab>

  <Tab title="Docker Compose">
    您需要短暂运行第二个隧道客户端，因此隧道必须低于其[隧道客户端上限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits)。要将主机切换到新令牌，请在同一个 shell 中运行所有步骤。

    <Steps>
      <Step title="存储新令牌">
        此步骤会替换已存储的令牌，因此请先确保您的密钥管理器中保存有旧令牌。在旧令牌被撤销之前，请一直将其保留在那里。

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
      </Step>

      <Step title="启动第二个隧道客户端">
        第二个隧道客户端会读取新令牌。

        ```bash
        OLD=$(docker compose ps -aq tunnel-client)
        docker compose up -d --no-deps --no-recreate --scale tunnel-client=2 tunnel-client
        NEW=$(docker compose ps -aq tunnel-client | grep -v "$OLD")
        ```
      </Step>

      <Step title="停止旧隧道客户端">
        仅当新隧道客户端已通过身份验证时，此命令才会移除旧隧道客户端。

        ```bash
        sleep 5; docker logs "${NEW:?}" 2>&1 | grep "at capacity" ||
          { docker logs "$NEW" 2>&1 | grep "relay authenticated" && docker stop "$OLD" && docker rm "$OLD"; }
        ```

        根据输出进行操作：

        * **`relay authenticated`：** 继续。
        * **无输出：** 再次运行该命令。
        * **第二次仍无输出或出现 `at capacity`：** [移除第二个隧道客户端](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token#if-the-second-tunnel-client-fails)。
      </Step>
    </Steps>
  </Tab>
</Tabs>

## 撤销旧令牌

等到没有任何安装实例使用旧令牌。所有者撤销旧令牌后，请勿回滚到引用旧 Secret 的修订版本。要撤销令牌并删除旧 Secret，请按照以下步骤操作：

<Steps>
  <Step title="让所有者撤销令牌">
    请所有者通过部分 **令牌** 值找到该令牌，并在其三点菜单中选择 **撤销**。
  </Step>

  <Step title="删除旧 Secret">
    在每个使用了新 Secret 的集群中，删除您记录了名称的那个旧 Secret。
  </Step>
</Steps>

## 如果第二个隧道客户端失败

在 Docker Compose 上，旧隧道客户端会继续提供服务，但如果它重启，就会读取已存储的令牌。请在同一个 shell 中进行恢复：

<Steps>
  <Step title="移除第二个隧道客户端">
    使用 `docker logs "$NEW"` 查看原因，然后运行 `docker rm -f "$NEW"`。
  </Step>

  <Step title="如有需要，恢复旧令牌">
    如果您无法立即排除故障原因，请使用 **存储新令牌** 中的命令重新存储旧令牌。
  </Step>

  <Step title="修复导致失败的问题">
    排除故障原因。对于 `at capacity`，请按照[隧道容量已满](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-is-at-capacity)操作。
  </Step>

  <Step title="重复切换">
    从 **存储新令牌** 重新开始。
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
