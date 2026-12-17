---
title: 在 Claude Enterprise 中将更改应用到 MCP 隧道
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change
description: 将编辑后的值或配置文件部署到正在运行的 MCP 隧道，并在单台 Docker Compose 主机上避免服务中断。
---

应用更改会将一项编辑滚动发布到正在运行的[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)，并尽可能减少被中断的调用。

## 部署更改

如果您在 claude.ai 中已有研究预览版隧道，请先阅读[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)。此类隧道的页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或没有 **Connect tokens**（连接令牌）部分。

对于新发行版，请从[升级到新发行版](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrade-to-a-new-release)开始，该步骤会先验证并准备发行版，然后再将您引导到此处。

<Warning>
  在 Kubernetes 上，对[出站策略](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#egress-policy)或其他 `networkPolicy` 值的更改会立即应用到正在运行的 pod。错误的出站规则会在任何滚动发布检查之前切断它们的连接，因此请先检查更改。
</Warning>

正在停止的隧道客户端不再接收新请求，并为进行中的调用提供最多 60 秒的时间来结束。

除非某个步骤另有说明，否则以下规则适用：

* **Helm：** 命令使用 `values.yaml` 和名称 `mcp-tunnel`。
* **Docker Compose：** 命令在安装实例的部署目录中运行。
* **使用[其他安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)的安装实例：** 在其每个步骤和命令中（包括链接页面上的步骤和命令），使用该名称代替 `mcp-tunnel`。
* **Argo CD 或 `kubectl apply`（包括 Kustomize）：** 凡是您的工具没有自己的说明之处，请按照 Helm 的说明操作。

<Tabs>
  <Tab title="Helm">
    在 `values.yaml` 中进行所有编辑，然后使用您记录的 chart 版本和摘要进行升级。请传入完整文件，因为使用 `--reuse-values` 时，Helm 可能会保留您已删除的路由。

    ```bash
    helm upgrade mcp-tunnel \
      oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
      -n mcp-tunnel \
      -f values.yaml &&
      kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel &&
      kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway
    ```

    [Helm 升级选项](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#helm-upgrade-options)介绍了摘要丢失以及为进行中的调用提供更多时间等情况。
  </Tab>

  <Tab title="Argo CD">
    <Steps>
      <Step title="编辑 Application">
        编辑 Application 中的值。对于新发行版，请仅在升级的检查通过后再设置 chart：

        * **Argo CD 3.1 或更高版本：** 在 `targetRevision` 中设置其摘要。
        * **早期版本：** 将已验证的 chart 复制到您控制的、具有不可变标签的镜像仓库，并设置其确切版本。
      </Step>

      <Step title="同步 Application">
        开始手动同步。
      </Step>

      <Step title="观察滚动发布">
        运行 `kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel`。

        然后，运行 `kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway`。
      </Step>
    </Steps>
  </Tab>

  <Tab title="kubectl apply">
    <Steps>
      <Step title="编辑值">
        在 `values.yaml` 中进行所有编辑。
      </Step>

      <Step title="渲染 chart">
        在存放 `values.yaml` 的目录中，使用您已验证的 chart 版本和摘要将 chart 渲染到 `rendered.yaml`。

        ```bash
        helm template mcp-tunnel \
          oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
          -n mcp-tunnel \
          -f values.yaml > rendered.yaml
        ```
      </Step>

      <Step title="部署输出">
        运行 `kubectl apply -f rendered.yaml`，或使用 Kustomize。
      </Step>

      <Step title="观察滚动发布">
        运行 `kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel`。

        然后，运行 `kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway`。
      </Step>
    </Steps>
  </Tab>

  <Tab title="Docker Compose">
    在进行中的调用结束且新的隧道客户端连接之前，主机不会接收新请求，除非您[无中断地应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change-with-no-gap)。

    <Steps>
      <Step title="重新创建两个容器">
        在 `config/` 中进行所有编辑，然后同时重新创建代理和隧道客户端容器，因为仅重启代理可能会切断进行中的调用。

        ```bash
        docker compose stop tunnel-client &&
          docker compose up -d --force-recreate mcp-proxy tunnel-client &&
          sleep 5 && docker compose logs mcp-proxy
        ```
      </Step>

      <Step title="检查代理日志">
        检查输出中代理的日志是否显示 `mcp-proxy listening`。如果没有，请运行 `docker compose stop tunnel-client`，使此主机不再接收请求。然后，更正错误并重复步骤 1 中的完整命令。
      </Step>

      <Step title="检查隧道客户端日志">
        检查 `docker compose logs tunnel-client` 是否显示 `relay authenticated` 且没有 `at capacity` 行。如果不是，请在[隧道客户端错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#tunnel-client-connection)中查找原因。
      </Step>
    </Steps>
  </Tab>
</Tabs>

在 Kubernetes 上，当没有旧 pod 残留且每个新 pod 都处于 Ready 状态（已连接到 Anthropic）时，更改即完成。如果新 pod 未变为 Ready，请立即[更正导致滚动发布停滞的问题](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#a-rollout-does-not-finish)，因为剩余的旧 pod 只会在重启之前提供服务。

更改完成后，请[通过工具调用测试隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call)，除非是其他页面的步骤将您引导到此处。

## 在 Docker Compose 上无中断地应用更改

要让单台主机持续提供服务，请在停止第一个 Compose 项目之前，从同一目录启动第二个 Compose 项目。必须同时满足以下四个条件：

* 隧道未达到其[隧道客户端上限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits)。
* `docker-compose.yaml` 中除 `setup`、`mcp-proxy` 和 `tunnel-client` 外没有其他服务。
* 该文件中没有 `name`、`networks`、`ports`、`container_name` 或命名卷。
* 您的 MCP 服务器不使用第一个项目的 Docker 网络，因为新项目会获得自己的网络。

否则，请[部署更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)，这会造成服务中断。

如果步骤 2–4 中的某项检查失败，请在重试之前使用 `docker compose -p "${NEW:?}" down` 移除新项目。请立即还原或更正编辑，因为第一个项目在重启时会读取相同的文件。

要在无中断的情况下将主机迁移到第二个 Compose 项目，请在安装实例的部署目录中，于同一个 shell 中运行所有步骤。

<Steps>
  <Step title="进行更改">
    如果尚未编辑，请编辑 `config/` 中的文件。对于新镜像，请从[升级到新发行版](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrade-to-a-new-release)开始，该步骤会先设置镜像，然后再将您引导到此处。
  </Step>

  <Step title="启动新代理">
    将项目名称记录为 `OLD` 和 `NEW`，然后启动代理。

    ```bash
    OLD=$(docker compose config | sed -n 's/^name: //p'); NEW=mcp-tunnel-$(date +%s)
    docker compose -p "$NEW" up -d mcp-proxy && sleep 5 && docker compose -p "$NEW" logs mcp-proxy
    ```

    仅当日志显示 `mcp-proxy listening` 时才继续。
  </Step>

  <Step title="启动新隧道客户端">
    新隧道客户端连接后，任一项目都可以接收成员的调用。

    ```bash
    docker compose -p "${NEW:?}" up -d && sleep 5 && docker compose -p "$NEW" logs tunnel-client
    ```

    仅当日志显示 `relay authenticated` 且没有 `at capacity` 行时才继续。
  </Step>

  <Step title="测试新项目">
    从 Claude 发起工具调用，直到 `docker compose -p "${NEW:?}" logs mcp-proxy` 显示状态为 `200` 或 `202` 的 `request completed`。仅当没有调用失败时才继续。
  </Step>

  <Step title="停止第一个项目">
    此命令还会移除该项目，并将新项目的名称记录到 `.env` 中。

    ```bash
    docker compose -p "${OLD:?}" stop tunnel-client && docker compose -p "${OLD:?}" down &&
      sed -i."${NEW:?}" '/^COMPOSE_PROJECT_NAME=/d' .env && rm ".env.$NEW" &&
      printf '\nCOMPOSE_PROJECT_NAME=%s\n' "$NEW" >> .env && unset OLD NEW
    ```

    之后，`docker compose ps` 会列出新项目的容器。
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

  <Card title="发行版" icon="list" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/releases">
    版本和摘要。
  </Card>

  <Card title="故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting">
    将症状或错误与其修复方法相匹配。
  </Card>
</CardGroup>
