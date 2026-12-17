---
title: 在 Claude Enterprise 中响应已泄露的 MCP 隧道凭据
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak
description: 撤销已泄露的设置令牌或连接令牌，检查隧道是否有变更，并部署新令牌。
---

任何复制了 “connect token”（连接令牌）的人都可能截取发往您的 MCP 服务器的请求。

为切断这种访问，所有者应立即在隧道页面上开始操作。运行[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)的工程师执行未注明所有者的步骤。

所有者（所有者或主要所有者）在 claude.ai 中从 [**组织设置 > Tunnels**](https://claude.ai/admin-settings/tunnels) 打开隧道的页面。

## 何时响应泄露

在以下情况下响应泄露：

* 在他人可读取的位置发现了[连接令牌或设置令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials)
* 怀疑有人复制了其中一个令牌

要选择您的响应方式，请先按顺序检查以下情况：

* 如果隧道页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或没有 **Connect tokens**（连接令牌）部分，请从[针对研究预览版隧道进行响应](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#if-you-have-a-research-preview-tunnel)开始。
* 如果两种令牌都可能已暴露，或者其他任何内容（例如存储的密钥、主机或所有者账户）可能已暴露，请查看[何时响应入侵](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#when-to-respond-to-a-compromise)。

## 响应已泄露的令牌

这些步骤适用于其中一种令牌暴露的情况。最后一步仅适用于连接令牌。

### 撤销令牌（所有者）

<Warning>
  使用已撤销连接令牌的每个集群或主机都会断开连接，直到获得新令牌为止。
</Warning>

在 **Setup tokens**（设置令牌）或 **Connect tokens** 下，通过部分 **令牌** 值找到该令牌，然后在其三点菜单中选择 **撤销**。如果撤销失败两次，请[响应遭入侵的 MCP 隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise)。否则，请继续操作，不要等待连接令牌的[已打开连接结束](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#considerations)。

### 检查证书和令牌

在您撤销设置令牌之前，其持有者可以添加或撤销证书颁发机构（CA）。添加的 CA 在该令牌被撤销后仍保持有效。

除非某个步骤另有说明，否则以下规则适用：

* **Helm：** 命令使用 `values.yaml` 和名称 `mcp-tunnel`。
* **Docker Compose：** 命令在安装实例的部署目录中运行。
* **使用[其他安装实例名称](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-another-name)的安装实例：** 在其每个步骤和命令中（包括链接页面上的步骤和命令），使用该名称代替 `mcp-tunnel`。
* **Argo CD 或 `kubectl apply`（包括 Kustomize）：** 凡是您的工具没有自己的说明之处，请按照 Helm 的说明操作。

<Warning>
  当 CA 被撤销时，任何仍在使用它的安装实例上的请求都会立即失败，直到所有者重新添加该 CA 或您将其替换。
</Warning>

如果某个 CA 的密钥可能已暴露，切勿再次添加该 CA。

要检查隧道的证书和令牌，工程师需列出应存在的 CA，再由所有者进行比较：

<Steps>
  <Step title="列出使用中的 CA">
    为该隧道的每个安装实例[打印 CA 指纹](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint)，包括已停止的安装实例以及任何共享集群或主机的安装实例。在 Helm 上使用每个安装实例自己的名称和集群上下文，在 Docker Compose 上使用其自己的部署目录。新增主机使用其首台主机的 CA。
  </Step>

  <Step title="将代理可能仍在提供的其他 CA 加入列表">
    所有者协助完成此步骤。

    代理可能使用该命令未打印的旧 CA。在以下任一情况下，请将您记录中的旧指纹加入列表：

    * CA 替换失败或未完成，或者 CA 已丢失，并且某个代理（包括新增主机上的代理）可能仍在提供旧的服务器证书。
    * 曾经连接到此隧道的某个安装实例未打印任何内容，或打印出所有者在 **证书** 下找不到的指纹。

    如果您已切回旧 CA，并且某个代理（包括新增主机上的代理）可能仍在提供来自新 CA 的证书，请将新 CA 的指纹加入列表。
  </Step>

  <Step title="考虑没有记录的 CA">
    上一步中的 CA，无论新旧，仅在以下所有条件都成立时，才能解释下一步中的一个证书：

    * 上一步中的某种情况适用，包括切回旧 CA。
    * 某个运行中的代理可能仍在提供该 CA。
    * 您没有其指纹的记录。

    如果三个条件都成立，所有者不撤销隧道上的任何证书，而是联系您的 Anthropic 客户团队，并仍然检查令牌。
  </Step>

  <Step title="将列表与隧道页面进行比较（所有者）">
    工程师将列表交给所有者，由所有者将 **证书** 与列表进行比较，并检查每个令牌。按照第一个适用的情况操作（如有）：

    * **某个证书或令牌未知：** 没有集群或主机使用它，也没有任何所有者能识别它。除非上一步要求不撤销，否则请撤销它。无论哪种情况，都需[响应遭入侵的 MCP 隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise)。
    * **您的 CA 已被撤销：** 在替换该 CA 之前，调用都会失败。如果连接令牌已泄露，请先安排部署[新的连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#deploy-new-connect-tokens)。然后，请工程师按照[如果 CA 已被撤销](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#if-the-ca-was-revoked)操作。
  </Step>
</Steps>

### 部署新的连接令牌

对于使用过已泄露令牌的每个集群或主机，所有者在 **Connect tokens** 下创建一个令牌，并通过您的密钥管理器发送。工程师负责部署每个令牌。在 Helm 上，处于 Ready 状态的 pod 即已连接。

<Tabs>
  <Tab title="Helm">
    如果您自行存储令牌，请切换到新 Secret：

    <Steps>
      <Step title="记录旧 Secret 的名称">
        记录您的值中 `tunnel.connectTokenSecret` 所指定的旧名称。
      </Step>

      <Step title="创建新 Secret">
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
        将 `tunnel.connectTokenSecret` 设置为新名称。不要再次设置旧名称，也不要回滚到引用旧名称的修订版本，因为该 Secret 中保存着已泄露的令牌。

        [应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)，然后等到没有旧 pod 残留，且每个新 pod 都处于 Ready 状态（已连接到 Anthropic）。
      </Step>

      <Step title="检查正在使用的 Secret">
        打印每个 pod 读取的连接令牌 Secret。

        ```bash
        kubectl -n mcp-tunnel get pods -l app.kubernetes.io/instance=mcp-tunnel,app.kubernetes.io/component=gateway \
          -o jsonpath='{..env[?(@.name=="TUNNEL_TOKEN")].valueFrom.secretKeyRef.name}'
        ```

        仅当输出包含新名称且不包含其他名称时才继续。
      </Step>

      <Step title="删除旧 Secret">
        删除您记录的 Secret。保留 `mcp-tunnel` Secret。
      </Step>
    </Steps>
  </Tab>

  <Tab title="使用密钥工具的 Helm">
    如果由密钥工具写入令牌，请保留现有 Secret，并且切勿将已泄露的令牌写回：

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
    <Steps>
      <Step title="存储新令牌">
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

      <Step title="重新创建隧道客户端">
        运行 `docker compose up -d --force-recreate --no-deps tunnel-client`。
      </Step>

      <Step title="检查日志">
        检查 `docker compose logs tunnel-client` 是否显示 `relay authenticated` 且没有 `at capacity` 行。如果不是，请在[隧道客户端错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#tunnel-client-connection)中查找原因。
      </Step>
    </Steps>
  </Tab>
</Tabs>

如果您的 CA 已被撤销，请立即[替换已撤销的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#if-the-ca-was-revoked)。

## 针对研究预览版隧道进行响应

对于 [claude.ai 中的研究预览版隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)，请依据其页面上的横幅或令牌进行判断，而不是依据 **测试版** 徽章。

如果您的组织没有 [MCP 隧道的访问权限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access)，隧道页面会显示 **Tunnel token**（隧道令牌），而不是横幅或 **Beta token**（测试版令牌）。请根据您能对该令牌执行的操作选择步骤：

* **您可以显示其值：** 按照针对 “This is a beta tunnel”（这是一个测试版隧道）的步骤操作。
* **您只能轮换它：** 按照针对 **Beta token** 的步骤操作。

### 如果横幅显示 “This is a beta tunnel”

在发生任何泄露后，要切断该隧道的访问，请按照以下步骤操作，这些步骤会永久归档该隧道：

<Steps>
  <Step title="撤销 Tunnels API 密钥（所有者）">
    在 **Tunnels**（隧道）页面上，所有者通过 **Tunnels API** 下的 **Manage keys**（管理密钥）撤销每个有效的 Tunnels API 密钥。
  </Step>

  <Step title="移除连接器（所有者）">
    在 [**组织设置 > 连接器**](https://claude.ai/admin-settings/connectors) 中，所有者移除指向该隧道域名的每个自定义连接器。
  </Step>

  <Step title="归档隧道（所有者）">
    <Warning>
      归档隧道是永久性操作。
    </Warning>

    所有者归档该隧道。
  </Step>

  <Step title="通知 Anthropic">
    联系您的 Anthropic 客户团队。如果隧道页面此前未显示横幅，还需申请 [MCP 隧道的访问权限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access)。您需要此访问权限才能设置新隧道。
  </Step>
</Steps>

要完成响应，还需遵循适用的第一种情况（如有）：

* **私钥、集群或主机可能已暴露：**[响应遭入侵的 MCP 隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise)。上述每一项都属于该页面中的一种情况，该页面还涵盖了可能已暴露的所有者账户。
* **所有者账户可能已暴露：**&#x4FDD;护该账户并[检查每个隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#if-an-owners-account-could-be-compromised)。

### 如果页面显示 “Use connect tokens for this tunnel” 或 Beta token

如果您必须检查 3.0.0 之前的发行版上的隧道，请向您的 Anthropic 客户团队请求进行该检查，在此之前不要撤销任何证书。

要响应泄露，请遵循每种适用的情况：

<Steps>
  <Step title="如果 Beta token 可能已暴露">
    该令牌没有 **撤销** 选项，因此由所有者轮换它，这会断开使用它的隧道客户端。所有者还需联系您的 Anthropic 客户团队。
  </Step>

  <Step title="如果 Tunnels API 密钥、集群、主机或所有者账户可能已暴露">
    在 **Tunnels** 页面上，所有者通过 **Tunnels API** 下的 **Manage keys** 撤销每个有效的密钥。然后，按顺序遵循每种适用的情况：

    * **集群、主机或所有者账户：**[响应遭入侵的 MCP 隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise)，其中包括对每个隧道的检查。
    * **密钥：**&#x5C06;每个隧道的 Beta token 视为已暴露，如 **如果 Beta token 可能已暴露** 中所述。对于标记为 “This is a beta tunnel”（这是一个测试版隧道）的隧道，请遵循[测试版隧道步骤](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#beta-tunnel)。然后，[检查每个隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#if-an-owners-account-could-be-compromised)。
  </Step>

  <Step title="如果其他任何内容可能已暴露">
    如果适用某种[入侵情况](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise#when-to-respond-to-a-compromise)，请按照该页面操作。否则，请[响应已泄露的令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak#respond-to-a-leaked-token)。
  </Step>
</Steps>

## 注意事项

已撤销的连接令牌无法打开新连接。其已打开的连接会在大约 5 分钟内结束；如果 Anthropic 的令牌检查服务发生中断，则会在 1 小时内结束。在此之前，令牌持有者可以截取您的请求（这些请求可能会失败），但仅凭该令牌无法读取请求内容。

## 参考

<CardGroup cols={2}>
  <Card title="配置" icon="settings" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    代理设置和 chart 值。
  </Card>

  <Card title="安全模型" icon="shield" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security">
    隧道保护的内容以及仍存在的风险。
  </Card>
</CardGroup>
