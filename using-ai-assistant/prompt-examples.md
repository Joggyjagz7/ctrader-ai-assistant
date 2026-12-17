---
description: How to word a question for a precise answer, with example prompts for every topic.
icon: message-lines
---

# Prompt examples

## Write a prompt that gets a precise answer

The assistant answers best when your question names exactly what you want: the figure, the symbol and the period.

| Instead of | Ask | Why it works better |
| --- | --- | --- |
| *How am I doing?* | *What's my win rate and total P/L for the last 30 days?* | Names the measures and the period |
| *Tell me about gold.* | *What are the spread and leverage for XAUUSD?* | Uses the symbol name cTrader shows |
| *Any news?* | *Are there any important USD events this week?* | Sets a currency and a time window |
| *Show trades.* | *Show my closed EURUSD trades from last month, largest loss first.* | Says which trades and how to sort them |
| *Should I buy EURUSD?* | *What's my current exposure on EURUSD?* | Asks for facts about your account, not a decision |

Four habits help:

* **Ask one thing at a time.** Then follow up with the buttons under the answer, or with a short question such as *And for GBPUSD?*
* **Use symbol names as cTrader shows them**, such as XAUUSD rather than gold, so the assistant looks up the right instrument.
* **Give a period** for any history or statistics question: today, this week, the last 30 days or exact dates.
* **Ask for facts, not decisions.** The assistant reports figures; it doesn't tell you what to trade.

## Prompts by topic

The **Source** column shows where each prompt comes from:

* **Tested**: asked on a demo account for this guide.
* **Assistant**: suggested by AI Assistant in its answer to *What can you do?*
* **Store**: from the plugin's listing in cTrader Store.
* **Example**: written for this guide in the same pattern.

{% tabs %}
{% tab title="Account" %}
| Prompt | Source |
| --- | --- |
| *What's my current balance, equity and free margin?* | Tested |
| *What's my equity and margin level right now?* | Assistant |
| *What's my stop-out level?* | Example |
| *Which account group am I in, and what's my deposit currency?* | Example |
{% endtab %}

{% tab title="Positions and orders" %}
| Prompt | Source |
| --- | --- |
| *Show my open positions with their current profit or loss.* | Tested |
| *Show me pending orders.* | Tested |
| *Show my open positions and total unrealized PnL.* | Assistant |
| *Show my open positions. Which one is losing the most?* | Store |
| *What are the stop loss and take profit on my EURUSD positions?* | Example |
{% endtab %}

{% tab title="History" %}
| Prompt | Source |
| --- | --- |
| *What's my win rate and total P/L today?* | Tested |
| *How did I do over the last 30 days?* | Assistant |
| *How did I trade EURUSD last month?* | Store |
| *Show my deposits and withdrawals this month.* | Example |
| *What was my traded volume this week?* | Example |
{% endtab %}

{% tab title="Symbols and prices" %}
| Prompt | Source |
| --- | --- |
| *What's the spread on EURUSD at the moment?* | Assistant |
| *What are the spread and leverage for XAUUSD?* | Store |
| *How much margin would 1 lot of XAUUSD need?* | Assistant |
| *Give me EURUSD daily bars for the last 20 days.* | Assistant |
| *What are the commission and swap for GBPUSD?* | Example |
{% endtab %}

{% tab title="News and calendar" %}
| Prompt | Source |
| --- | --- |
| *What's the market like today?* | Tested |
| *Any high-impact USD or EUR events coming up?* | Assistant |
| *Are there any important USD events this week?* | Store |
{% endtab %}

{% tab title="Combined" %}
| Prompt | Source |
| --- | --- |
| *Can you check my open positions and tell me what GBP and EUR exposure I currently have ahead of the BoE and ECB decisions?* | Tested |
| *Which of my open positions are exposed to today's US data releases?* | Example |
{% endtab %}
{% endtabs %}

{% hint style="info" %}
Ask *What can you do?* at any time to see the assistant's current list of abilities. It may change as the developer updates the plugin.
{% endhint %}
