---
title: Crypto Gainers & Losers
description: 获取 Binance 实时涨幅榜和跌幅榜，返回过去24小时涨跌幅最大的 USDT 交易对（前20名）。适用于行情分析、选币参考等场景。
metadata:
  version: 1.0.0
  author: crypto_pumpman
  base_url: https://dogdoing.ai
license: MIT
---

# Crypto Gainers & Losers

获取 Binance 实时涨跌幅榜，数据来源于 Binance 公开 API，每30秒缓存一次。

## API

### 涨幅榜

```
GET https://dogdoing.ai/api/gainers
```

### 跌幅榜

```
GET https://dogdoing.ai/api/losers
```

**无需鉴权，无需参数。**

## 返回格式

```json
{
  "data": [
    {
      "symbol": "BTC",
      "price": 69000.5,
      "change": 5.23,
      "volume": 1234567890.0
    }
  ]
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| symbol | string | 币种符号（不含 USDT）|
| price | number | 当前价格（USD）|
| change | number | 24h 涨跌幅（%）|
| volume | number | 24h 成交额（USD）|

## 使用示例

**用户问**：「今天涨得最猛的币是哪些？」

**Agent 行为**：
1. 调用 `GET /api/gainers`
2. 取前5条数据
3. 格式化回复，例如：「当前涨幅榜前5：BTC +5.23%、ETH +3.1%...」

**用户问**：「跌得最惨的是哪个？」

**Agent 行为**：
1. 调用 `GET /api/losers`
2. 取第1条数据回复

## 注意事项

- 数据仅包含 USDT 计价交易对
- 已过滤杠杆代币（UP/DOWN/BULL/BEAR）
- 成交额低于 100 万 USD 的交易对不计入
