# Wallet Profiles

Click on the label or address of any wallet that appears in the Cielo web app and it will open the wallet profile in a new tab like this:

<figure><img src="https://1250667054-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FgZTvWhkjLJ8uCLtiUaPq%2Fuploads%2Fn6aCPTiUSyvFuUJgKABo%2FScreenshot%202025-08-14%20at%2015.59.55.png?alt=media&#x26;token=31b77aa9-273e-4f87-9366-3c9c589917f0" alt=""><figcaption></figcaption></figure>

The URL for the wallet profile is [https://app.cielo.finance/profile/](https://app.cielo.finance/profile/) followed by the wallet address. In this example, it's [https://app.cielo.finance/profile/3tc4BVAdzjr1JpeZu6NAjLHyp4kK3iic7TexMBYGJ4Xk](https://app.cielo.finance/profile/3tc4BVAdzjr1JpeZu6NAjLHyp4kK3iic7TexMBYGJ4Xk)

You can load the wallet profile for any of the networks Cielo supports by entering its address after /profile/ in the same manner or by clicking on the wallet address in the web app.

The header shows metadata for the wallet in question including the label, address, list, and balance. For EVM wallets, clicking the dropdown tab alongside the balance will display ETH held on all EVM networks Cielo supports (or BNB for BNB Chain). The header may also display various tags that help to categorize its trading behavior.

It also shows how many Cielo users track the wallet and a **Copy score** (0 to 100) rating how well the wallet suits copy trading. Click **Copy Trade** to add the wallet to a trading agent, or **Add to Bundle** to group it with other wallets.

* To edit the wallet, including its label, list, and alerts, click the pencil icon in the right of the header.
* If you believe the wallet's transaction data is inaccurate or has failed to load correctly, click **Restore** to reload its historical data.
* If you are the wallet owner and wish to publicly prove that you own the wallet, click **Link X**. You will then be asked to sign a message with your web wallet to prove ownership and then to connect your X (Twitter). Your wallet profile will then display your X handle. You can edit this name if desired and can later unverify your wallet profile if you wish to renounce ownership.

### Wallet Tabs

In the wallet header, the wallet profile displays the following tabs:

<figure><img src="https://1250667054-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FgZTvWhkjLJ8uCLtiUaPq%2Fuploads%2FiGfrYhTO3AJYcswgJAOv%2FScreenshot%202025-08-14%20at%2016.07.46.png?alt=media&#x26;token=f38f6e1e-fab8-4956-a123-791d78d9fc9d" alt=""><figcaption></figcaption></figure>

* **PnL**: Shows realized profit made by this wallet and for Pro + Whale users also shows unrealized profit.
* **Feed**: Shows the latest transactions made by this wallet. You can filter results using the tabs at the top of the page (_Chains/Transaction types_ etc)
* **Portfolio:** Shows current tokens held by this wallet and aggregate balance.
* **Stats**: Available to Pro + Whale users. Provides a detailed breakdown of trading activity and behavior for this wallet.
* **Hyperliquid**: This tab is displayed for EVM wallets and is available to Pro + Whale users. Displays Hyperliquid activity including PnL and current positions.
* **Copy Traders**: Available on all paid plans, for Solana wallets. Shows the wallets that copy this one and how their copies did. See [Copy Traders](wallet-profiles.md#copy-traders) below.
* **Related Wallets**: Shows wallets that have most frequently interacted with this user. These wallets may be controlled by the same user or they may be exchange addresses. Whale users can switch between a **Table** of counterparties (net flow, received, sent, volume, balance and tokens) and a **Map** that shows how the wallets connect, for 1d, 7d, 30d or All. Click a counterparty to see every transfer between the two wallets, or **All Transfers** to see everything the wallet moved.

{% embed url="https://x.com/CieloFinance/status/2120563980955439546" %}

### Copy Traders

The **Copy Traders** tab shows who is copying a wallet and whether it's working for them. **Copied by** lists the wallets that buy right after this wallet, with each copier's results on the tokens it copied from it, for the last 1d, 7d or 30d.

| Column            | What it shows                                                                                                                                                        |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tokens copied** | Tokens where the copier's first buy matched this wallet's, and the share of the copier's first buys that is.                                                         |
| **Delay**         | Typical gap between this wallet's buy and the copy. A Solana slot is about 0.4 seconds. Three bars: same slot. Two bars: about one slot. One bar: two slots or more. |
| **Fees / buy**    | Typical (median) fees the copier paid on one copy buy: base fee, priority fee and tip together. Pay more than this to land ahead of it.                              |
| **Sells copied**  | Share of the copied tokens where the copier also sold after this wallet sold.                                                                                        |
| **Bought / Sold** | Spent and received on the copied tokens. The second line is the average size.                                                                                        |
| **PnL / ROI**     | Realized plus unrealized profit on the copied tokens, and that profit as a share of the amount bought.                                                               |
| **Win rate**      | Share of closed copied positions that ended in profit.                                                                                                               |
| **Last copy**     | Most recent matched buy.                                                                                                                                             |

Sort or filter by any column. Use it to see whether a wallet is still worth copying, how fast you need to be to beat its other copiers, and what fees to set on your [trading agent](../../trading-agents/copy-trading.md).

{% hint style="info" %}
Cielo users who copy this wallet aren't shown. Who you copy on Cielo stays private.
{% endhint %}

{% embed url="https://x.com/CieloFinance/status/2128864546265976947" %}

### Tags

Tags are added automatically from the wallet's onchain behavior, for example Human-Operated, Gem Finder (30%+ of tokens bought went 2x or more), High Win Rate (above 75%), New Wallet (first transaction 14 days ago or less), Sniper (average hold under 2 minutes) and Popular Wallet (tracked by more than 30 Cielo users). A wallet can have several.
