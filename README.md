# DogDoing Skills

基于 [DogDoing](https://dogdoing.ai) 平台封装的加密市场 AI Skills，可供 OpenClaw 等 AI Agent 框架调用。

**Base URL**: `https://dogdoing.ai`

---

## Skills 列表

| Skill | 说明 | 鉴权 |
|-------|------|------|
| [crypto-gainers-losers](./crypto-gainers-losers/SKILL.md) | Binance 实时涨跌幅榜（前20名）| 无需 |
| [market-hotspots](./market-hotspots/SKILL.md) | 币安广场 Topic Rush 热点话题 + AI 摘要 | 无需 |
| [market-sentiment](./market-sentiment/SKILL.md) | 链上社交热度排行 + 情绪分析 | 无需 |
| [crypto-news](./crypto-news/SKILL.md) | TechFlow + 律动BlockBeats 实时新闻聚合 | 无需 |
| [fear-greed-index](./fear-greed-index/SKILL.md) | 加密市场恐惧与贪婪指数（0-100）| 无需 |
| [market-tickers](./market-tickers/SKILL.md) | BTC/ETH 等10个主流币实时价格 | 无需 |
| [token-info](./token-info/SKILL.md) | 链上代币市场数据 + 安全审计报告 | 无需 |

---

## 快速接入（OpenClaw）

在 OpenClaw 中配置 skill 时，将对应 `SKILL.md` 的内容作为 skill 描述加载，Agent 即可自动调用以上接口。

所有 GET 接口均为公开接口，无需任何鉴权，直接调用即可。

---

## 支持链

| chainId | 链 |
|---------|----|
| `56` | BNB Smart Chain (BSC) |
| `8453` | Base |
| `CT_501` | Solana |

---

Powered by [Binance Skills Hub](https://github.com/binance/binance-skills-hub) · Built by [@泵泵超人](https://x.com/crypto_pumpman)
