---
title: Crypto News
description: 实时聚合 TechFlow、律动BlockBeats 的最新加密行业资讯，按发布时间排序返回最新50条。适用于新闻播报、市场动态追踪等场景。
metadata:
  version: 1.0.0
  author: crypto_pumpman
  base_url: https://dogdoing.ai
license: MIT
---

# Crypto News

聚合 TechFlow RSS 和律动BlockBeats API 的实时加密新闻，按时间倒序排列。

## API

```
GET https://dogdoing.ai/api/news
```

**无需鉴权，无需参数。**

## 返回格式

```json
{
  "data": [
    {
      "id": "tf-https://...",
      "title": "比特币突破 7 万美元，市场情绪高涨",
      "body": "文章摘要内容，最多200字...",
      "url": "https://...",
      "image": "https://...",
      "source": "TechFlow",
      "publishedAt": 1710000000000
    }
  ]
}
```

| 字段 | 说明 |
|------|------|
| source | 来源：`TechFlow` 或 `律动BlockBeats` |
| publishedAt | 发布时间戳（毫秒）|
| body | 文章摘要（最多200字）|

## 使用示例

**用户问**：「今天有什么加密大新闻？」

**Agent 行为**：
1. 调用 `GET /api/news`
2. 取前5条（`data.slice(0, 5)`）
3. 列出标题 + 来源 + 时间

**用户问**：「最新的 BlockBeats 快讯是什么？」

**Agent 行为**：
1. 调用 `GET /api/news`
2. 过滤 `source === "律动BlockBeats"`
3. 返回最新1条的标题和摘要

## 注意事项

- 数据每5分钟更新一次
- 最多返回50条合并结果
- `publishedAt` 为毫秒时间戳，需除以1000转为秒
