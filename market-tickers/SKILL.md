---
title: Market Tickers
description: 获取 BTC、ETH、BNB、SOL 等10个主流币种的实时价格和24小时涨跌幅。适用于快速查价、行情播报等场景。
metadata:
  version: 1.0.0
  author: crypto_pumpman
  base_url: https://dogdoing.ai
license: MIT
---

# Market Tickers（主流币实时行情）

固定返回10个主流 USDT 交易对的实时价格，数据来自 Binance API，每30秒缓存。

## API

```
GET https://dogdoing.ai/api/market-tickers
```

**无需鉴权，无需参数。**

## 返回格式

```json
{
  "data": [
    { "symbol": "BTC", "price": 69000.5,  "change": 2.35 },
    { "symbol": "ETH", "price": 3500.2,   "change": -1.2 },
    { "symbol": "BNB", "price": 580.0,    "change": 0.85 },
    { "symbol": "SOL", "price": 165.3,    "change": 4.5  },
    { "symbol": "XRP", "price": 0.52,     "change": 1.1  },
    { "symbol": "DOGE","price": 0.15,     "change": -0.5 },
    { "symbol": "ADA", "price": 0.45,     "change": 2.0  },
    { "symbol": "AVAX","price": 35.2,     "change": 3.3  },
    { "symbol": "DOT", "price": 7.8,      "change": -0.8 },
    { "symbol": "LINK","price": 14.5,     "change": 1.7  }
  ]
}
```

| 字段 | 说明 |
|------|------|
| symbol | 币种符号 |
| price | 当前价格（USD）|
| change | 24h 涨跌幅（%，正数为涨）|

## 使用示例

**用户问**：「BTC 现在多少钱？」

**Agent 行为**：
1. 调用 `GET /api/market-tickers`
2. 找到 `symbol === "BTC"` 的条目
3. 回复：「BTC 当前价格 $69,000，24h 涨幅 +2.35%」

**用户问**：「主流币今天表现怎么样？」

**Agent 行为**：
1. 调用 `GET /api/market-tickers`
2. 统计涨跌情况，回复概览

## 涵盖币种

BTC · ETH · BNB · SOL · XRP · DOGE · ADA · AVAX · DOT · LINK
