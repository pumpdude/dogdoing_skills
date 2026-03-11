---
title: Token Info & Security Audit
description: 查询链上代币的市场数据（价格、市值、流动性）和安全审计报告（合约风险、持仓集中度、流动性锁仓）。支持 BSC、Base、Solana。适用于代币研究、风险评估等场景。
metadata:
  version: 1.0.0
  author: crypto_pumpman
  base_url: https://dogdoing.ai
license: MIT
---

# Token Info & Security Audit

基于 Binance Web3 API，并行获取代币市场数据和安全审计结果。

## API

### 代币市场数据

```
GET https://dogdoing.ai/api/token-info?chainId={chainId}&contractAddress={address}
```

### 安全审计

```
GET https://dogdoing.ai/api/token-audit?chainId={chainId}&contractAddress={address}
```

**无需鉴权。**

## 参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| chainId | string | 是 | 56=BSC，8453=Base，CT_501=Solana |
| contractAddress | string | 是 | 合约地址 |

## 返回格式 — token-info

```json
{
  "data": {
    "symbol": "WLD",
    "name": "Worldcoin",
    "price": "2.35",
    "priceChange24h": "12.5",
    "marketCap": "2300000000",
    "volume24h": "45000000",
    "liquidity": "8500000",
    "holders": 125000,
    "logo": "https://..."
  }
}
```

## 返回格式 — token-audit

```json
{
  "data": {
    "riskLevel": "LOW",
    "isHoneypot": false,
    "isMintable": false,
    "isProxyContract": false,
    "liquidityLocked": true,
    "topHoldersPercent": "15.3",
    "auditItems": [
      { "name": "合约开源", "status": "PASS" },
      { "name": "无铸币权限", "status": "PASS" },
      { "name": "流动性已锁仓", "status": "PASS" }
    ]
  }
}
```

## 使用示例

**用户问**：「帮我查一下 BSC 上 0xabc... 这个合约安不安全」

**Agent 行为**：
1. 调用 `GET /api/token-audit?chainId=56&contractAddress=0xabc...`
2. 检查 `isHoneypot`、`riskLevel`、`liquidityLocked`
3. 回复风险摘要，高风险时明确警告

**用户问**：「这个代币市值多少？」

**Agent 行为**：
1. 调用 `GET /api/token-info?chainId=56&contractAddress=0xabc...`
2. 返回 `marketCap`、`price`、`volume24h`

## 风险等级说明

| riskLevel | 含义 |
|-----------|------|
| LOW | 低风险 |
| MEDIUM | 中等风险，需注意 |
| HIGH | 高风险，谨慎操作 |

## 注意事项

- 安全审计结果仅供参考，不构成投资建议
- Honeypot 代币无法卖出，务必提示用户
- 流动性未锁仓的代币存在跑路风险
