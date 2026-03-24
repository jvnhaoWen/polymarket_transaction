---
name: polymarket-minimal-buy-python
description: Use Python to run a minimal authenticated Polymarket trading client with private key loaded from private.env. Supports initialize/signing auth, market buy/sell, limit buy/sell, open orders, single-order lookup, and order cancellation.
---

# Polymarket Minimal Trading Python

提供一个最小可运行的 Python 交易客户端，私钥从 `private.env` 读取并完成签名授权。

## Features

- initialize with private key
- market buy / sell
- limit order buy / sell
- auto allowance authorization (USDC for BUY, conditional token for SELL)
- get open orders / get single order
- cancel single / cancel all

## Setup

```bash
pip install py-clob-client eth-account
cp private.env.example private.env
# 编辑 private.env，填入真实私钥
```

## Env

优先读取技能目录下 `private.env`，也支持系统环境变量。

- `POLYMARKET_PRIVATE_KEY` (required)

## Usage

```bash
# 市价买
python3 scripts/min_buy.py market-buy --token-id <TOKEN_ID> --amount 10

# 市价卖
python3 scripts/min_buy.py market-sell --token-id <TOKEN_ID> --amount 10

# 限价买
python3 scripts/min_buy.py limit-buy --token-id <TOKEN_ID> --price 0.45 --size 20

# 限价卖
python3 scripts/min_buy.py limit-sell --token-id <TOKEN_ID> --price 0.55 --size 20

# 查询订单
python3 scripts/min_buy.py open-orders
python3 scripts/min_buy.py get-order --order-id <ORDER_ID>

# 撤单
python3 scripts/min_buy.py cancel-order --order-id <ORDER_ID>
python3 scripts/min_buy.py cancel-all
```
