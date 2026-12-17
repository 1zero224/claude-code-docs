---
title: 在 runc 下运行沙箱
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes/runc
description: 在无法运行 gVisor 或 Kata 的 Kubernetes 节点上，将沙箱设置为普通容器运行。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

在 Kubernetes 上，自托管的 Claude Managed Agents 使用沙箱化运行时（gVisor 或 Kata）将智能体的命令与节点内核隔离。Anthropic 建议您使用其中一种。如果您的节点两者都无法运行，您可以在标准容器运行时 `runc` 下运行沙箱。

## 开始之前

<Warning>
  在 `runc` 下，智能体的命令与节点共享内核。该内核中的缺陷可能使智能体控制该节点及其上的每个 pod。
</Warning>

要在 `runc` 下运行沙箱，您需要满足以下条件：

* **Google Kubernetes Engine (GKE) 之外的集群：**&#x9664;沙箱化运行时外，它必须满足[其他集群的要求](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#other-clusters)。
* **仅用于沙箱的节点：**&#x4E0D;要在这些节点上运行其他工作负载。
* **您的沙箱 values 文件：**&#x5176; `platform` 必须为 `eks`、`aks` 或 `generic`。如果是首次安装，请按照[安装栈](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#install-the-stack)操作，直到保存 `cma-values.yaml` 为止。在最后一个 `helm install` 之前停止。

## 设置 `runc`

Kubernetes RuntimeClass 同时为沙箱 pod 选择运行时和节点。要为 `runc` 创建并使用一个 RuntimeClass，请按照以下步骤操作：

<Steps>
  <Step title="预留沙箱节点">
    为每个沙箱节点添加标签 `cma.anthropic.com/sandbox-node=true` 和污点 `cma.anthropic.com/sandbox-node=true:NoSchedule`，以使其他 pod 不会调度到该节点上。
  </Step>

  <Step title="创建 RuntimeClass">
    将此定义保存为 `runc.yaml` 并运行 `kubectl apply -f runc.yaml`。请保留 `scheduling` 块，因为如果没有它，沙箱可能会与您的其他工作负载一起运行。

    ```yaml
    apiVersion: node.k8s.io/v1
    kind: RuntimeClass
    metadata:
      name: runc
    handler: runc
    scheduling:
      nodeSelector:
        cma.anthropic.com/sandbox-node: "true"
      tolerations:
        - key: cma.anthropic.com/sandbox-node
          operator: Equal
          value: "true"
          effect: NoSchedule
    ```
  </Step>

  <Step title="在沙箱 values 文件中指定该类">
    将这些值添加到 `cma-values.yaml`。在 Amazon EKS 上，`create: false` 会阻止 chart 创建自己的类。

    ```yaml
    runtimeClass:
      name: runc
      create: false
    ```
  </Step>

  <Step title="安装或更新沙箱 chart">
    在现有的 Amazon EKS 安装上，此步骤会移除 `gvisor` 类，因此请等到您用完使用该类的会话后再执行。请在与您服务器版本对应的归档文件的顶层目录中运行此命令。如果是首次安装，请将 `upgrade` 替换为 `install`。

    ```bash
    helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
    ```
  </Step>
</Steps>

## 检查结果

[运行一个会话](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#run-a-session)以启动沙箱。然后，列出 RuntimeClass 和沙箱 pod：

```bash
kubectl get runtimeclass runc
kubectl -n cma get pods -l anthropic.com/role=sandbox \
  -o custom-columns=NAME:.metadata.name,RUNTIME:.spec.runtimeClassName,NODE:.spec.nodeName
```

第一个命令显示 `runc` 作为 handler。第二个命令显示该会话的 pod，其 `RUNTIME` 下为 `runc`，`NODE` 下为您的某个沙箱节点。

## 迁移离开 `runc` 后归档会话

迁移到 gVisor 或 Kata 后，之前的会话仍在 `runc` 下运行。要结束这些会话，请复制出您需要的所有文件并归档这些会话，这将[删除它们的 `/workspace` 卷](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#free-a-sessions-volume)。

## 后续步骤

<CardGroup cols={2}>
  <Card title="在 Kubernetes 上部署" icon="cube" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#put-tls-in-front-of-the-server">
    在服务器前部署 TLS，并限制沙箱可以访问的范围。
  </Card>
</CardGroup>
