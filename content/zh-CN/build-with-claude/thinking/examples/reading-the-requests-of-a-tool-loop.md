---
title: 解读 Messages API 工具循环中的请求
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/reading-the-requests-of-a-tool-loop
description: 逐个字段地跟踪一次工具调用背后的两个请求和响应。
featureMetadata:
  status: stable
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-mythos-preview
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-haiku-4-5-20251001
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

[Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) 接收一段对话并返回 Claude 的下一条消息。当 Claude 调用工具时，一个回答需要两个请求，并且您的代码会根据第一个响应构建第二个请求。当您在不使用 SDK 的情况下调用 API，或调试您的代码所发送的内容时，请阅读这些请求体。

## 第一个请求和工具调用

该请求定义工具并提出问题。

```json Request
{
  "model": "claude-opus-5-6",
  "max_tokens": 4096,
  "tools": [
    {
      "name": "get_weather",
      "description": "Get the weather forecast for a city.",
      "input_schema": {
        "type": "object",
        "properties": { "city": { "type": "string" } },
        "required": ["city"]
      }
    }
  ],
  "messages": [{ "role": "user", "content": "What should I pack for Lands End today?" }]
}
```

Claude 进行思考，调用工具，然后停止。

```json Response
{
  "id": "msg_014p7gG3wDgGV9EUtLvnow3U",
  "role": "assistant",
  "content": [
    { "type": "thinking", "thinking": "", "signature": "EosnCkYICxIMMb3L" },
    {
      "type": "tool_use",
      "id": "toolu_01T1x1fJ34qAmk2tNTrN7Up6",
      "name": "get_weather",
      "input": { "city": "San Francisco" }
    }
  ],
  "model": "claude-opus-5-6",
  "stop_reason": "tool_use",
  "usage": { "input_tokens": 610, "output_tokens": 74 }
}
```

## 第二个请求和回答

该请求重复所有内容，然后添加响应的内容和工具的结果。

```json Request
{
  "model": "claude-opus-5-6",
  "max_tokens": 4096,
  "tools": [
    {
      "name": "get_weather",
      "description": "Get the weather forecast for a city.",
      "input_schema": {
        "type": "object",
        "properties": { "city": { "type": "string" } },
        "required": ["city"]
      }
    }
  ],
  "messages": [
    { "role": "user", "content": "What should I pack for Lands End today?" },
    {
      "role": "assistant",
      "content": [
        { "type": "thinking", "thinking": "", "signature": "EosnCkYICxIMMb3L" },
        {
          "type": "tool_use",
          "id": "toolu_01T1x1fJ34qAmk2tNTrN7Up6",
          "name": "get_weather",
          "input": { "city": "San Francisco" }
        }
      ]
    },
    {
      "role": "user",
      "content": [
        {
          "type": "tool_result",
          "tool_use_id": "toolu_01T1x1fJ34qAmk2tNTrN7Up6",
          "content": "Morning fog, then sun. High of 64°F, wind 15 mph."
        }
      ]
    }
  ]
}
```

```json Response
{
  "id": "msg_018gCsTGsXkYJVqYPxTgDHBU",
  "role": "assistant",
  "content": [{ "type": "text", "text": "Bring a windbreaker, sunglasses, and water." }],
  "model": "claude-opus-5-6",
  "stop_reason": "end_turn",
  "usage": { "input_tokens": 720, "output_tokens": 41 }
}
```

## 您会注意到的情况

* **“Stop reason”（停止原因）驱动循环：**`tool_use` 要求发起另一个请求，而 `end_turn` 则结束循环。[停止原因](https://platform.claude.com/docs/zh-CN/build-with-claude/handling-stop-reasons)列出了其余的停止原因。
* **思考块会被传回：**&#x5B83;的文本为空，但在"tool use"（工具使用）期间仍然是必需的。[思考与工具使用](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/tool-use)介绍了相关规则。
* **ID 相互匹配：**`tool_use_id` 重复调用的 `id`，并且结果位于一条 `user` 消息中。[处理工具调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/handle-tool-calls)介绍了相关字段。
* **输入不断增长：**&#x7B2C;二个请求会针对工具、问题、调用和结果计费。
