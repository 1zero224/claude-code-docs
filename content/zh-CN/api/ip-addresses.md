---
title: IP 地址
url: https://platform.claude.com/docs/zh-CN/api/ip-addresses
description: Anthropic 服务对出站和入站连接均使用固定 IP 地址。这些地址不会在未通知的情况下更改。部分流量使用其他地址。
---

本页从 Anthropic 的角度，按流量方向对 Anthropic 的 IP 地址进行分组：

* **[出站 IP 地址](https://platform.claude.com/docs/zh-CN/api/ip-addresses#outbound-ip-addresses)：** Anthropic 从这些地址连接到您的系统，例如 MCP 服务器。
* **[入站 IP 地址](https://platform.claude.com/docs/zh-CN/api/ip-addresses#inbound-ip-addresses)：** 您的网络连接到这些地址，以访问 Claude API、Claude Console 和 claude.ai（包括 Team 和 Enterprise 计划）。

如果您使用 Claude Models on Google Cloud (Anthropic managed) 或 Claude Platform on AWS，您的 API 请求会发送到云提供商的端点。请参阅[云平台](https://platform.claude.com/docs/zh-CN/api/ip-addresses#cloud-platforms)部分。

本页还列出了您应从防火墙或 IP 允许列表中移除的[已停用的出站地址](https://platform.claude.com/docs/zh-CN/api/ip-addresses#phased-out-ip-addresses)。

## 出站 IP 地址

Anthropic 从这些固定 IP 地址向您的系统发送请求（例如，向您的 MCP 服务器发起工具调用）。对于您的网络而言，这些请求属于传入流量。仅当您的防火墙或 IP 允许列表限制来自 Anthropic 服务（例如 MCP 连接器）的连接时，才需要允许这些地址。否则，您无需进行任何更改。

如需允许从您的网络连接到 Claude API、Claude Console 或 claude.ai，请改为参阅[入站 IP 地址](https://platform.claude.com/docs/zh-CN/api/ip-addresses#inbound-ip-addresses)。

所有 Anthropic 客户共享这些出站地址。来自这些地址的请求仅表明它经由 Anthropic 发出，而不能表明是哪个客户发送的，因此请勿将它们用作您唯一的访问控制手段。

在 Claude Platform on AWS 上，[OpenTelemetry 追踪数据投递](https://platform.claude.com/docs/zh-CN/manage-claude/opentelemetry/api#delivery-and-health)来自其他地址，这些地址可能会发生变化。

### IPv4

```text wrap
160.79.104.0/21
153.61.208.0/20
```

请勿通过 TLS 指纹（例如 JA3 或 JA4）来识别这些请求。Anthropic 一方的软件更新可能随时改变该指纹。

### 各类流量使用的范围

`160.79.104.0/21` 承载多种流量。`153.61.208.0/20` 包含两个较小的范围：`153.61.208.0/21` 和 `153.61.216.0/21`。针对 `/20` 的规则同时涵盖这两个范围。仅针对 `160.79.104.0/21` 的规则不涵盖它们。

每种流量都可能来自为其列出的任一范围。

* **来自 `160.79.104.0/21` 或 `153.61.216.0/21`：**

  * Git 托管服务
  * 连接器
  * Webhook
  * 推理钩子
  * 加密密钥服务
  * 身份联合
  * OpenTelemetry 追踪数据投递
  * Claude Tag 的已连接服务

* **文件下载：** `160.79.104.0/21` 或 `153.61.208.0/21`。

此列表并未涵盖所有类型的流量。

Claude 的托管浏览器使用 [claude.com/.well-known/sail](https://claude.com/.well-known/sail) 中 `Claude-Agent` 下列出的地址，这些地址可能会随时间变化。有关详细信息，请参阅 [Anthropic 托管的浏览器如何表明自身身份](https://support.claude.com/en/articles/18234133-how-do-anthropic-hosted-browsers-identify-themselves-when-they-browse-the-web-on-a-user-s-behalf)。

在 Claude Platform on AWS 以及其他一些云和区域上，部分调用来自未列出的地址，这些地址可能会发生变化。

## 入站 IP 地址

为访问 Claude API、Claude Console 和 claude.ai（包括 Team 和 Enterprise 计划），您的网络会连接到这些 IP 地址。如果您的网络限制传出流量，请允许连接到这些地址。

Claude Console 和 claude.ai 还会从这些地址未涵盖的其他主机加载资源。例如，登录时会从 hCaptcha 加载浏览器检查，如果该检查被阻止，登录可能会失败。为使该检查能够加载，还需允许 `hcaptcha.com` 和 `*.hcaptcha.com`。

如果您使用 Claude Models on Google Cloud (Anthropic managed) 或 Claude Platform on AWS，这些地址不适用于您的 API 请求。请参阅[云平台](https://platform.claude.com/docs/zh-CN/api/ip-addresses#cloud-platforms)部分。

### IPv4

```text wrap
160.79.104.0/23
153.61.224.0/22
```

入站范围 160.79.104.0/23 是出站范围 160.79.104.0/21 的一部分。这是有意为之的，针对一个方向的防火墙规则并不涵盖另一个方向。

### IPv6

```text wrap
2607:6bc0::/48
```

## 云平台

在以下平台上，您的 API 请求会发送到云提供商的端点，而不是 Anthropic 的入站 IP 地址：

* **[Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)：** 该端点（`aws-external-anthropic.{region}.api.aws`）解析到 [AWS IP 地址范围](https://docs.aws.amazon.com/vpc/latest/userguide/aws-ip-ranges.html)。请将 `{region}` 替换为您工作区的 AWS 区域（请参阅[工作区作用范围](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#workspace-scoping)）。
* **[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)：** 请求会发送到 Google Cloud 位于 `claude.googleapis.com` 的网关，由该网关将其转发给 Anthropic。

## 已停用的 IP 地址

Anthropic 已不再使用以下出站 IP 地址。如果您之前已将这些地址加入允许列表，请将它们从防火墙规则或 IP 允许列表中移除。

```text wrap
34.162.46.92/32
34.162.102.82/32
34.162.136.91/32
34.162.142.92/32
34.162.183.95/32
```
