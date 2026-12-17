---
description: The types of question AI Assistant answers, grouped by topic.
icon: list-check
---

# What you can ask

AI Assistant answers questions about the account that is active in cTrader, and about the markets. To see its own summary at any time, ask *What can you do?*

<figure><img src="../assets/answer-what-can-you-do.png" alt="The answer to What can you do?, in which the assistant says it is read-only and can't place, modify or cancel trades" width="300"></figure>

## Supported operations

| Topic | What it covers |
| --- | --- |
| **Account status** | Balance, equity, used and free margin, margin level, stop-out level, unrealised P/L, account group, deposit currency |
| **Positions and orders** | Open positions with entry price, stop loss, take profit and P/L; pending orders with trigger price |
| **History and performance** | Win rate, P/L and trade counts for any period; deal history; deposits and withdrawals; traded volume |
| **Symbols and prices** | Tradable symbols and their details (spread, commission, swap, leverage, lot sizes), live bid and ask, price bars from one minute (M1) to monthly, the margin needed for a trade size |
| **News and economic calendar** | Financial news headlines; economic events by currency, past results and upcoming releases |
| **Account and market together** | Your positions measured against market events, in a single answer |

For ready-to-use questions in each topic, see [**Prompt examples**](prompt-examples.md).

## Combine account and market data

You can ask one question that needs both your account and the market. In testing, this question:

> *Can you check my open positions and tell me what GBP and EUR exposure I currently have ahead of the BoE and ECB decisions?*

returned both EURUSD positions with their entry prices, stop loss and take profit, the live EURUSD quote, the distance in pips from each entry, and the total notional exposure in US dollars.

<figure><img src="../assets/answer-exposure.png" alt="An answer listing two EURUSD buy positions in a table with entry, stop loss and take profit, followed by the live quote and the notional exposure" width="300"></figure>

## Check orders in seconds

Asked *Show me pending orders*, the assistant listed each order's number, symbol, side, volume and trigger price. The list matched the **Orders** tab exactly.

<figure><img src="../assets/answer-pending-orders.png" alt="An answer listing two pending buy orders for TSLA.US and MSFT.US with volume and trigger price" width="300"></figure>

{% hint style="info" %}
AI Assistant only reads data. To place, change or close a trade, use the trading screens in cTrader. See [**Limitations**](../reference/limitations.md).
{% endhint %}
