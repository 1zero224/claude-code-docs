---
title: 思考示例
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples
description: 查看思考的实际应用，包含示例及其结果。
---

<CardGroup cols={2}>
  <Card title="流式传输思考摘要" icon="lightbulb" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/streaming-thinking-summaries">
    在 Claude 的思考内容到达时显示其摘要，然后显示答案。
  </Card>

  <Card title="构建跨工具调用进行思考的智能体" icon="graduation-cap" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/think-with-tools-across-turns">
    构建一个小型库存智能体，它在工具调用之间进行推理，并将推理从一个轮次延续到下一个轮次。
  </Card>

  <Card title="提醒沉默的智能体发送进度更新" icon="message" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/reminding-a-quiet-agent-to-send-progress-updates">
    统计无输出的工具调用步骤，并发送一条仅作用于当前轮次的系统消息，请 Claude 提供进度更新。
  </Card>

  <Card title="比较 effort 级别" icon="chart" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/comparing-effort-levels">
    在每个 effort 级别下发送同一个提示，并比较令牌用量和耗时。
  </Card>

  <Card title="解读 Messages API 工具循环中的请求" icon="code" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/reading-the-requests-of-a-tool-loop">
    逐字段跟踪一次工具调用背后的两个请求和响应。
  </Card>

  <Card title="使用思考块" icon="book" href="https://platform.claude.com/cookbook/extended-thinking-extended-thinking">
    使用自适应思考，读取并流式传输 Claude 的推理过程，并统计其消耗的令牌数。
  </Card>

  <Card title="将思考与工具结合使用" icon="book" href="https://platform.claude.com/cookbook/extended-thinking-extended-thinking-with-tool-use">
    将自适应思考与一个或多个工具调用结合使用，并正确回传思考块。
  </Card>
</CardGroup>
