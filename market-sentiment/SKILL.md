---
title: Market Sentiment (Social Hype)
description: 获取链上社交热度排行榜，分析各代币的市场情绪和社交讨论热度。支持 BSC、Base、Solana 多链。适用于情绪分析、热门代币发现等场景。
metadata:
  version: 1.0.0
  author: crypto_pumpman
  base_url: https://dogdoing.ai
license: MIT
---

# Market Sentiment (Social Hype)

基于 Binance Skills Hub Social Hype Leaderboard API，返回各链代币的社交热度排名和 AI 情绪分析。

## API

```
GET https://dogdoing.ai/api/sentiment?chainId={chainId}
```

**无需鉴权。**

## 参数

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| chainId | string | 否 | 56 | 链ID：56=BSC，8453=Base，CT_501=Solana |

## 返回格式

```json
{
  "data": {
    "summary": "市场整体情绪偏乐观，AI 板块领涨...",
    "detail": "Detailed English analysis of current market sentiment...",
    "items": [
      {
        "rank": 1,
        "symbol": "WLD",
        "name": "Worldcoin",
        "icon": "https://...",
        "contractAddress": "0x...",
        "chainId": "56",
        "priceChange24h": "15.3",
        "hypeScore": 98.5,
        "hypeChange": 12.3,
        "volume24h": "45000000",
        "marketCap": "2300000000"
      }
    ]
  }
}
```

| 字段 | 说明 |
|------|------|
| summary | AI 中文情绪摘要 |
| detail | AI 英文详细分析 |
| items[].hypeScore | 社交热度分（0-100）|
| items[].hypeChange | 热度变化（%）|

## 使用示例

**用户问**：「现在市场情绪怎么样？」

**Agent 行为**：
1. 调用 `GET /api/sentiment`
2. 返回 `data.summary` 字段内容
3. 补充热度前3名代币

**用户问**：「Base 链上哪个币最热？」

**Agent 行为**：
1. 调用 `GET /api/sentiment?chainId=8453`
2. 返回 `items[0]`（rank=1 的代币）

## 注意事项

- 数据约5分钟更新一次
- `hypeScore` 越高表示社交热度越大
- `detail` 字段包含更完整的英文分析报告
