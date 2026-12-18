---
description: >-
  Cielo's fastest execution mode for copy trading on Solana: what it does, how
  to set it up, and what it costs.
---

# Supersonic

Supersonic is the execution mode we built for the fastest copy trading on Solana. It's how your trading agent wins copy trades against other copy traders.

* **Global servers.** Your buys go out from performance-tuned servers around the world, covering 95%+ of Solana stake.
* **Smart fees.** Supersonic learns what other copy traders pay, then either outbids them or lowers your fee when a high fee isn't needed.
* **Every provider at once.** Each buy goes to the best providers all at once, with different tip and priority fee combinations.

Supersonic applies to copy buys on Solana trading agents. Cielo sets the fees on sells for you.

[Callout sniping](callout-sniping.md) agents run on Supersonic too, with their own **Fee per buy** and **Max priority fee**.

{% embed url="https://x.com/CieloFinance/status/2129281312142053671" %}

## Set up a Supersonic agent

Watch the step-by-step video, or follow the steps below.

{% embed url="https://x.com/CieloFinance/status/2129976209429676128" %}

1. Go to [**Agents**](https://app.cielo.finance/agents) and click **New agent**.
2. Under **Trades from**, pick **Solana** and the wallet your agent trades from.
3. Pick a preset, or keep **Starter agent**.
4. Under **Buys**, set how much each buy spends.
5. Add the wallets you'd like to copy: paste an address, or search a name or KOL. The **Simulation** panel shows how copying them would have gone over the last 7 days, and **Ask AI** can find the settings a wallet responded best to.
6. Under **Execution**, **Supersonic** is already selected. For more settings, open **Advanced** (see [Supersonic fees](supersonic.md#supersonic-fees)).
7. Click **Create and start with Supersonic**. If you haven't added wallets yet, the button reads **Create agent with Supersonic**.

Not sure who to copy? Find wallets in [Wallet Discovery](../wallet-tracking/discovery/wallet-discovery.md), or open a wallet's [Copy Traders tab](../wallet-tracking/my-wallets/wallet-profiles.md#copy-traders) to see who else copies it, how fast they land and what they pay per buy.

## Enable Supersonic on a wallet (first time only)

The first time you use Supersonic on a trading wallet, Cielo asks you to enable it. Click **Enable Supersonic** to pay a one-time wallet setup fee from that wallet (0.0106 SOL on Dec 7 2026), or **Not now** to skip.

{% hint style="info" %}
**This fee doesn't go to Cielo.** It pays for creating the onchain accounts Supersonic needs on Solana for your wallet.
{% endhint %}

* It turns Supersonic on for that agent right away.
* You only do this once per wallet. Any other agent on that wallet can turn Supersonic on with a single toggle, with no second setup.

## Supersonic fees

Supersonic picks your fees for you. To fine-tune them, open **Advanced view > Execution > Supersonic fees**. These settings apply to buys only. Leave a field empty to use the default.

| Setting                      | What it does                                                                                                                                       |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Max priority fee (SOL)**   | The most a copy buy will pay in priority fee. This also caps what you can pay on a buy that fails.                                                 |
| **Outbid top copier by (%)** | How far above the top copier's fee Supersonic bids. Default 10%.                                                                                   |
| **Speed fee between**        | The range Supersonic stays inside when it picks the best priority fee and tip combination, in SOL and as a % of the buy. Default 0.001 SOL to 20%. |

Buy slippage (default 30%) and sell slippage (Auto) are set in the same section.

## Fees on failed transactions

{% hint style="info" %}
On Solana, a transaction that fails still pays its priority fee, so a Supersonic buy can sometimes fail and still cost you something. This is expected. **The tip isn't paid on failed transactions.** You control how much you can pay on failed buys with **Max priority fee**.
{% endhint %}

Failed buys show in the agent's **Trades** tab with the reason.

## Questions

<details>

<summary>Which chains does Supersonic work on?</summary>

Solana only. On Base, Robinhood, Elysium and Arc, agents use [Gas](agent-settings.md#execution) settings instead.

</details>

<details>

<summary>Does the setup fee go to Cielo?</summary>

No. The one-time setup fee pays for creating the onchain accounts Supersonic needs on Solana for your wallet. None of it goes to Cielo.

</details>

<details>

<summary>Why did I pay fees on a Supersonic buy that failed?</summary>

That's expected on Solana: a failed transaction still pays its priority fee. The tip isn't paid on failed transactions. Set a **Max priority fee** to limit what you can pay this way.

</details>

<details>

<summary>Can I still use Standard, Turbo or Godly?</summary>

Yes. Under **Execution**, pick another speed instead of Supersonic. See [Agent settings](agent-settings.md#execution).

</details>

{% embed url="https://x.com/CieloFinance/status/2128968603466924099" %}
