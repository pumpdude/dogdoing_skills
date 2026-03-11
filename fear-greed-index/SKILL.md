---
title: Fear & Greed Index
description: 获取加密市场恐惧与贪婪指数（0-100），反映当前市场整体情绪。0 为极度恐惧，100 为极度贪婪。适用于市场情绪判断、交易决策辅助等场景。
metadata:
  version: 1.0.0
  author: crypto_pumpman
  base_url: https://dogdoing.ai
license: MIT
---

# Fear & Greed Index（恐惧与贪婪指数）

数据来源于 alternative.me，每小时缓存一次（指数本身每日更新）。

## API

```
GET https://dogdoing.ai/api/fear-greed
```

**无需鉴权，无需参数。**

## 返回格式

```json
{
  "value": 25,
  "label": "Fear"
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| value | number | 指数值（0-100）|
| label | string | 英文分级 |

## 指数分级

| 范围 | 英文 | 中文 | 含义 |
|------|------|------|------|
| 0–24 | Extreme Fear | 极度恐惧 | 市场极度悲观，可能是抄底机会 |
| 25–49 | Fear | 恐惧 | 市场偏悲观 |
| 50 | Neutral | 中性 | 情绪平衡 |
| 51–74 | Greed | 贪婪 | 市场偏乐观，注意风险 |
| 75–100 | Extreme Greed | 极度贪婪 | 市场过热，谨慎追高 |

## 使用示例

**用户问**：「现在市场情绪如何？」

**Agent 行为**：
1. 调用 `GET /api/fear-greed`
2. 根据 `value` 判断等级，回复中文描述
3. 例如：「当前恐惧贪婪指数为 25（恐惧），市场整体偏悲观」

**用户问**：「现在适合买入吗？」

**Agent 行为**：
1. 调用 `GET /api/fear-greed`
2. value < 25 时提示「极度恐惧，历史上往往是较好的买入时机，但需结合其他指标」
3. value > 75 时提示「极度贪婪，市场过热，追高需谨慎」
4. 最后声明「不构成投资建议」

## 注意事项

- 该指数每日更新一次，实时性有限
- 仅反映整体市场情绪，不针对单一币种
- 使用时请附上「不构成投资建议」声明
