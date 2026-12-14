# Arbitrum Bridge transactions prototype

A clickable **design prototype** of a redesigned Arbitrum Bridge, end to end: pick a token and network on each side, compare routes, send, then follow the transfer in a live view and on a redesigned Transactions page.
It is **not the live bridge**: wallets, balances, quotes and transactions are simulated, and nothing connects to a real wallet or sends anything on-chain.

- Prototype: https://milobooke.github.io/arbitrum-bridge-transactions-prototype/
- Live bridge: https://portal.arbitrum.io/bridge

Prototype last updated 9 December 2026.

## How to try it

The link opens on the Transactions page, with a sample wallet connected.

1. Open any row to see the transaction view. Try Retry, Claim or Resume on the rows under "Needs you".
2. Go to **Bridge** in the navigation. Open either token to pick a token and its network in one step.
3. Enter an amount, compare the routes, then review and confirm. The transaction opens over the card. Follow it there or under Txns.
4. Open **Prototype** in the top bar to switch wallets, open any transaction state, or skip the clock ahead. A 15-minute deposit arrives; a 7-day withdrawal becomes claimable.

Direct links:

- Bridge page: https://milobooke.github.io/arbitrum-bridge-transactions-prototype/?view=bridge
- A new wallet: https://milobooke.github.io/arbitrum-bridge-transactions-prototype/?scenario=new
- A deposit that needs a retry: https://milobooke.github.io/arbitrum-bridge-transactions-prototype/#tx-a-retry
- A withdrawal that is ready to claim: https://milobooke.github.io/arbitrum-bridge-transactions-prototype/#tx-a-claim
- A withdrawal in its waiting period: https://milobooke.github.io/arbitrum-bridge-transactions-prototype/#tx-a-wait

## What the prototype shows

### Bridge

- One token-and-network picker per side replaces the four network and token dropdowns.
- Routes sit beside the card with amount received, network cost and time. A review step comes before sending.
- Core chains are Arbitrum One, Ethereum, Robinhood Chain, Solana and Arbitrum Nova. Solana uses its own wallet.
- Confirming opens the live transaction view over the card. No transaction list sits on the bridge page.

### Transactions page

- One list replaces the Pending and Settled tabs: **Needs you**, **In progress**, then history by date.
- Nine status labels: Retry needed, Ready to claim, Signature needed, In transit, Waiting period, Completed, Refunded, Failed, Expired.
- Only a transaction with a deadline (Retry needed) is tinted. Completed rows carry no label.
- History is ordered by last activity, so a claim made today sits under Today.
- Filters for status, network, token and date apply to the whole list. A notice appears when a filter hides something that needs you.
- Search by wallet address, ENS name or transaction hash, including Solana addresses and signatures.
- Long histories: the sample wallet goes back to 2021. The date menu lists this year's months and one row per earlier year. Rows load 40 at a time.
- Logos: one coin when the token stays the same, with the source network on its left and the destination on its right. Two coins when the token changes.
- Rows show the amounts and the logos, not the network names or the provider. Those are in the transaction view, and on hover.
- When less arrives than was sent, the row shows both amounts, with "~" until delivery.
- A transfer to another address names it in the row and in the view. A transfer within the same wallet shows no recipient.
- A batch deposit (a token plus ETH in one Arbitrum Bridge deposit) is one row, such as "1,500 ARB + 0.01 ETH". Its value is the total, and the view lists both assets as sent and as received.

### Transaction view

- Opens right after sending and from any row, beside the list or the bridge card. Each transaction has its own link.
- A status card with the one fact that matters and the one action (Retry, Claim or Resume).
- A timeline with the real milestones of the route, such as the challenge period of a withdrawal.
- Short of gas for a claim: the action becomes "Get ETH", which fills the bridge card. The claim unlocks when that ETH arrives.
- A transfer that runs late says so, with the time elapsed against the route's usual time.
- Transaction hashes sit on the timeline steps. Details list the costs, including fees and price impact when less arrives than was sent. Hashes and addresses have copy and an explorer link.
- One "Get help" button, linking to the Arbitrum docs.

### Signals and states

- A count on the Txns nav item, a toast when a transfer arrives, and the tab title.
- Loading with saved rows first, one network failing, all networks failing, an empty wallet, no wallet connected.
- Phone layouts for every screen.

## Not final

- Sample transactions, times and fees are invented.
- Route rules are more generous than the live bridge will be. The prototype allows swaps on one network and some routes with no Arbitrum chain on either side.
- This build uses system fonts in place of the bridge's typeface.

## Data

Token lists, prices and logos are a LiFi snapshot from 18 November 2026.
Network names and chain IDs come from the Arbitrum Portal repository.

## Files

This repository holds the built site only: `index.html`, `app.js`, `styles.css`, `tokens.json` and image assets.
