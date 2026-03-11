---
title: Market Hotspots (Topic Rush)
description: 获取币安广场 Topic Rush 热点话题，包含市场热点事件、AI 摘要、相关代币及资金流入数据。适用于热点追踪、市场情绪分析等场景。
metadata:
  version: 1.0.0
  author: crypto_pumpman
  base_url: https://dogdoing.ai
license: MIT
---

# Market Hotspots (Topic Rush)

基于 Binance Skills Hub Topic Rush API，返回当前市场热点话题及 AI 分析摘要。

## API

```
GET https://dogdoing.ai/api/hotspots?chainId={chainId}&rankType={rankType}
```

**无需鉴权。**

## 参数

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| chainId | string | 否 | 56 | 链ID：56=BSC，8453=Base，CT_501=Solana |
| rankType | string | 否 | 10 | 排序：10=最新，20=上升中，30=病毒级 |

## 返回格式

```json
{
  "data": [
    {
      "topicId": "12345",
      "name": "AI 概念爆发",
      "nameEn": "AI Concept Surge",
      "type": "narrative",
      "netInflow": "12500000",
      "netInflow1h": "3200000",
      "athInflow": "25000000",
      "tokenSize": 8,
      "summary": "AI 相关代币今日集体爆发，受大模型利好消息带动...",
      "topicLink": "https://www.binance.com/square/...",
      "createTime": 1710000000,
      "tokens": [
        {
          "symbol": "WLD",
          "icon": "https://...",
          "priceChange": "12.5",
          "netInflow": "4500000",
          "marketCap": "2300000000",
          "contractAddress": "0x...",
          "chainId": "56"
        }
      ]
    }
  ]
}
```

## 使用示例

**用户问**：「现在市场上最热的话题是什么？」

**Agent 行为**：
1. 调用 `GET /api/hotspots?rankType=30`（病毒级）
2. 取前3条，提取 `name` + `summary` + `netInflow`
3. 回复：「当前最热话题：[name]，资金净流入 X，AI 分析：[summary]」

**用户问**：「Solana 链上有什么新热点？」

**Agent 行为**：
1. 调用 `GET /api/hotspots?chainId=CT_501&rankType=10`
2. 返回最新热点列表

## 注意事项

- `netInflow` 单位为 USD 字符串，需自行格式化
- `tokens` 最多返回5个相关代币
- 数据每2分钟更新一次
