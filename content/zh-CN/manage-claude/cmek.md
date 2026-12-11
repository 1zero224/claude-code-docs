---
title: 客户管理的加密密钥
url: https://platform.claude.com/docs/zh-CN/manage-claude/cmek
description: 使用您在自己的云中持有的密钥来加密 Claude 存储的数据。
---

向 Claude 询问此功能

```text
阅读 https://platform.claude.com/docs/zh-CN/manage-claude/cmek 并解释客户管理的加密密钥
```

借助 “customer-managed encryption keys”（客户管理的加密密钥），即 CMEK，您可以在自己的 AWS KMS、Google Cloud KMS 或 Azure Key Vault 中创建密钥。Anthropic 使用该密钥对某些静态数据进行加密。您的密钥始终由您控制，因此您可以轮换它、审计其使用情况，以及移除 Anthropic 对您密钥的访问权限。

## 选择您的设置页面

选择存放您密钥的服务。[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed) 使用 Google Cloud KMS 密钥。Claude Platform on AWS 使用 AWS KMS，但它有单独的页面。

<CardGroup cols={2}>
  <Card title="AWS KMS" href="https://platform.claude.com/docs/zh-CN/manage-claude/cmek-aws-kms">
    适用于 Claude Platform 和 Claude Enterprise。
  </Card>

  <Card title="Google Cloud KMS" href="https://platform.claude.com/docs/zh-CN/manage-claude/cmek-google-cloud-kms">
    适用于 Claude Platform、Claude Enterprise 和 Claude Models on Google Cloud (Anthropic managed)。
  </Card>

  <Card title="Azure Key Vault" href="https://platform.claude.com/docs/zh-CN/manage-claude/cmek-azure-key-vault">
    适用于 Claude Platform 和 Claude Enterprise。
  </Card>

  <Card title="Claude Platform on AWS" href="https://platform.claude.com/docs/zh-CN/manage-claude/cmek-claude-platform-on-aws">
    适用于 Claude Console 侧边栏显示**账户管理方 AWS** 的组织。
  </Card>
</CardGroup>

在 Claude Platform 上，您还可以[使用 Admin API 添加并附加加密密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-admin-api)。

## 在设置之前了解 CMEK

您使用的产品决定了您的密钥加密哪些数据、哪些数据仍由 Anthropic 的密钥保护，以及哪些功能会关闭或发生变化。

<CardGroup cols={2}>
  <Card title="CMEK 的工作原理" href="https://platform.claude.com/docs/zh-CN/manage-claude/cmek-how-it-works">
    您的密钥如何保护数据、何时生效，以及您可以看到哪些信息。
  </Card>

  <Card title="CMEK、数据保留和 ZDR" href="https://platform.claude.com/docs/zh-CN/manage-claude/cmek-data-retention">
    将密钥与 “zero data retention”（零数据保留），即 ZDR 一起使用，以及 Anthropic 可以在您的密钥之外保存哪些数据。
  </Card>

  <Card title="CMEK 在 Claude Platform 上涵盖的内容" href="https://platform.claude.com/docs/zh-CN/manage-claude/cmek-coverage-claude-platform">
    查找某项功能或某类数据。
  </Card>

  <Card title="CMEK 在 Claude Enterprise 上涵盖的内容" href="https://platform.claude.com/docs/zh-CN/manage-claude/cmek-coverage-claude-enterprise">
    查找某项功能，并了解您的用户会注意到哪些变化。
  </Card>
</CardGroup>

## 您需要承诺的事项

* 一旦附加密钥，您就[无法移除或替换它](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-key-lifecycle#what-each-action-does)。
* 您的密钥仅保护[在其生效之后](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-how-it-works#when-your-key-takes-effect)写入的数据。
* 如果您的密钥被删除，Anthropic 将无法恢复该密钥保护的数据。在您禁用密钥后约一小时内，Anthropic 将无法再解密这些数据。请参阅[每项操作的作用](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-key-lifecycle#what-each-action-does)。
* 在 Claude Platform 上，附加了密钥的工作区[必须保留数据](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-data-retention#data-retention)。
* 当 Anthropic 批准您的整个组织使用 CMEK 时，也会为该组织启用 [Access Transparency（访问透明度）](https://platform.claude.com/docs/zh-CN/manage-claude/access-transparency#access-transparency-with-customer-managed-keys)。在 Claude Platform 或 Claude Models on Google Cloud (Anthropic managed) 上，如果您是通过 [Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview) 或 Enterprise Data Controls 获得访问权限的，则改为在附加您的第一个密钥时开启访问透明度，除非它已处于开启状态。启用了访问透明度的组织无法直接从浏览器调用 Claude API。
* 在 Claude Platform on AWS 上，如果通过 Enterprise Frontier Safeguards 获得访问权限，则将密钥附加到工作区只会为该工作区开启访问透明度。

## 谁可以使用 CMEK

CMEK 是可选功能。要为符合条件的组织启用它，请联系您的 Anthropic 客户团队。您需要具有以下角色之一才能进行设置：

* Claude Platform：组织管理员
* Claude Platform on AWS：管理员
* Claude Models on Google Cloud (Anthropic managed)：[Claude Admin](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles)（`roles/claude.admin`）
* Claude Enterprise：所有者或主要所有者

## 设置之后

* [轮换、禁用或删除您的加密密钥时会发生什么](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-key-lifecycle)
* [CMEK 故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-troubleshooting)
