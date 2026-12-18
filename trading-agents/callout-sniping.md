---
description: >-
  Agents that buy a Solana token the moment a caller you follow calls it, at
  Supersonic speed.
---

# Callout sniping

Callout sniping is a signal type for trading agents. You list the callers to follow. When one of them calls a Solana token, the agent buys it once, at Supersonic speed, then sells by your selling rules. The agent follows no wallet: it buys the tokens your callers call, as soon as the call lands.

Callers are the people who post pump.fun callouts, the same calls you see on the chart in [Callouts](../trading/overview.md#callouts).

{% embed url="https://x.com/CieloFinance/status/2133867892311547906" %}

## Set up a Callout sniping agent

1. Go to [**Agents**](https://app.cielo.finance/agents) and click **New agent**.
2. Under **Start from preset**, pick **Callout sniping**. The chain is set to Solana. In **Advanced** view, you can instead set **Signal type** to **Callout sniping**.
3. Click **Edit callers** and add the callers you want: search any caller by name or X handle, or paste their address.
4. Under **Buys**, set your amount per buy. There's no default, so the agent can't be created without one.
5. Check your selling rules and other settings.
6. Click **Create and start with Supersonic**.

## Callers

Search for a caller by name or X handle, or paste one or more addresses. With the search box empty, the list shows **Top callers** (callers with 100+ calls), with each caller's **median peak** and number of calls. Click **+** to add a caller, or **Edit as a list** to edit them all at once. An agent needs at least one caller.

| Setting               | What it does                                                                                                                                                                                                                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Max lag**           | Skips a call that reaches the agent later than this. Default 120 ms. Very low values skip most calls.                                                                                                                                                                                            |
| **First call only**   | On by default. Buys a token on its first call only; later calls of it are skipped.                                                                                                                                                                                                               |
| **First call window** | A call counts as the first one when the token had no call in this many hours before it. Default 168 h (7 days).                                                                                                                                                                                  |
| **Repeat calls**      | Off by default: every later call of a token is skipped. Set a bonding curve size to buy some of them. **Up to** 50 SOL also buys a later call while the curve holds 50 SOL or less. **Above** 50 SOL also buys a later call once the curve holds more than 50 SOL. A new curve starts at 30 SOL. |
| **Where to buy**      | **Curve** buys only tokens still on the bonding curve. **Migrated** buys only tokens that left the curve. **Any** (default) buys both.                                                                                                                                                           |

**Calls in the last 24h** shows how many calls passed your settings and the market cap filter over the last day. They're calls, not buys, because route and wallet checks come later. Open **Breakdown** to see where calls drop out: from followed callers, caller verified, lag within your max, and first call (or repeat within your curve size).

## Token filters

| Setting        | What it does                                      |
| -------------- | ------------------------------------------------- |
| **Market cap** | Only buys tokens with a market cap in this range. |
| **Token age**  | Only buys tokens within this age range.           |

## Buying and selling

* **Amount per buy**: what each buy spends, in SOL. Required.
* **Selling**: the same exits as other agents (stop loss, take profit, trailing stop, break even, break even from loss, and Individual TP/SL per buy), all off by default. **Time limit** is on by default and sells 100% after 30 seconds. See [Agent settings](agent-settings.md#sell).

## Execution

Callout sniping agents run on [Supersonic](supersonic.md): each buy is sent several ways at once, and the one that lands pays up to your fee per buy.

| Setting              | What it does                                                                                                                         |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **Fee per buy**      | Priority fee plus tip per buy. Each buy goes out several ways at once, and the one that lands pays at most this. Default 0.0011 SOL. |
| **Max priority fee** | Caps the priority fee of each way a buy is sent. A failed buy costs at most this. Default 0.0001 SOL.                                |
| **Buy slippage**     | Default 30%.                                                                                                                         |
| **Sell slippage**    | **Auto**: Cielo sets sell slippage for you on every sell.                                                                            |

{% hint style="info" %}
The defaults are built for a fast in and out on fresh calls: 120 ms max lag, first call only and a 30 second time limit. Change the exits if you want to hold longer.
{% endhint %}
