---
description: What AI Assistant can't do, and the limits found in testing.
icon: ban
---

# Limitations

## By design

* **It can't trade.** AI Assistant describes itself as read-only. It can't place, modify or cancel trades or orders.
* **It doesn't give advice.** Every answer ends with a note that it isn't financial or investment advice.
* **It doesn't speak for your broker.** The assistant says it isn't affiliated with Spotware or any broker. Spreads, commissions and swaps are your broker's terms, and your broker is the authoritative source for them.
* **It reads only what your account returns.** The assistant says that if a lookup fails, it tells you instead of guessing. A failed lookup didn't occur during testing, so this wasn't checked.

## Found in testing

### Market overviews use headline prices

When you ask a general question such as *What's the market like today?*, the overview quotes price levels from that morning's news headlines and marks them with a tilde (\~).

In testing, the overview gave EUR/USD as \~1.0680. A live quote requested ten minutes later showed 1.07003.

<figure><img src="../assets/answer-market-overview.png" alt="A market overview table of FX pairs with approximate levels taken from that morning's headlines" width="300"></figure>

{% hint style="warning" %}
For any price you trade on, ask for the live quote, for example *What's the live EURUSD price?*, or check the symbol in cTrader.
{% endhint %}

### A live quote can show a zero spread

One live EURUSD quote came back as 1.07003 / 1.07003, a spread of 0. Check the spread in the symbol's details before you trade.
