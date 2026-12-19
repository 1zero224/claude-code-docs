---
title: Promptable 与 non-promptable 服务的示例
url: https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/examples
description: 典型的 promptable 与 non-promptable 服务，以及获得不同分类的相似产品。
---

此处的每个示例都是其产品的典型版本，使用 [Promptable 与 non-promptable 服务](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings)中的判断标准进行分类。您的产品的工作方式可能有所不同，因此请根据您的终端客户能够执行的操作对其进行分类。

## Promptable 服务

| 服务 | 终端客户可以做什么 | 他们得到什么 |
| ----- | ----- | ----- |
| 编程助手 | 描述任何功能、修复或脚本 | 代码和解释 |
| 通用助手 | 询问任何问题，包括在为某一职业构建的助手中 | Claude 原样输出的回答 |
| 模型网关或转售的 API 访问 | 发送他们自己的提示 | Claude 的响应，直接透传 |
| 智能体或应用构建器 | 为他们自己的智能体编写指令 | 这些智能体产生的任何内容 |
| 开放式起草工具 | 请求一份文档，然后指示对其任何部分进行编辑 | 他们引导至任何主题的文本 |
| 视频生成器 | 描述任何场景 | 他们所描述内容的视频 |

## Non-promptable 服务

| 服务 | 终端客户可以做什么 | 他们得到什么 | 原因 |
| ----- | ----- | ----- | ----- |
| 产品描述 | 浏览目录 | 根据您的产品数据编写的描述 | 固定输出 |
| 费用分类 | 提交一笔交易 | 来自您列表中的一个类别 | 固定输出 |
| 会议摘要 | 召开会议 | 会议摘要 | 受限的指令 |
| 零售购物助手 | 用自己的话描述他们想要什么 | 来自您目录的匹配商品列表 | 受限的输出 |
| 旅行搜索 | 用自己的话描述一次旅行 | 来自您库存的酒店或航班 | 受限的输出 |
| 航空公司支持助手 | 用自己的话提出问题 | 仅从您的航班数据、政策以及他们的预订中提取的回答 | 受限的输出，每个回答在显示前都会根据这些来源进行检查，并拒绝其他请求 |
| 欺诈检查 | 进行购买 | "已批准"或"已拒绝" | 受限的指令和输出 |

## 相似的产品，不同的分类

微小的产品决策可能会改变答案。

| 产品 | Non-promptable | Promptable |
| ----- | ----- | ----- |
| 支持助手 | 如果它仅根据您的帮助内容作答并拒绝其他一切 | 如果终端客户还可以让它编写代码或文章 |
| 领域或公司数据助手 | 仅当它只根据您控制的来源作答、根据这些来源检查每条回复并拒绝其他一切时 | 如果终端客户可以用自己的话提问并获得 Claude 原样输出的回答，即使该助手只涵盖一个领域或仅涵盖他们公司的文档 |
| 会议摘要 | 如果只有您编写指令，且终端客户无法添加或更改这些指令 | 如果终端客户可以通过用自己的话定制指令、提示对摘要进行编辑或打开聊天来获得开放式输出 |
| 购物助手 | 如果它返回目录商品列表 | 如果它在返回目录商品列表的同时返回 Claude 不受限制的回复 |
| 文档或播客摘要工具 | 如果它只对终端客户链接的内容进行摘要，而不做其他任何事 | 如果终端客户可以在文件或节目中放入指令，并且 Claude 会遵循这些指令 |

## 更多参考

<CardGroup cols={2}>
  <Card title="使服务成为 non-promptable 的防护措施" icon="shield" href="https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/guardrails">
    强制执行 non-promptable 服务的限制。
  </Card>
</CardGroup>

## 相关主题

<CardGroup cols={2}>
  <Card title="Promptable 与 non-promptable 服务的要求" icon="list" href="https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/requirements">
    每种分类的要求。
  </Card>
</CardGroup>
