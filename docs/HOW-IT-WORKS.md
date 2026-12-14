# How it works

## 1. Reading the chain

Whale Watch connects to public BNB Smart Chain nodes (with automatic failover between nodes) and reads:

- trade events from the Stoxes.fun Portal contract (tokens still on the bonding curve)
- swap events from PancakeSwap pools (graduated tokens)
- token transfers, burns and vault balances

It never writes to the chain.

## 2. Turning events into trades

Each event is decoded into a trade: token, wallet, side (buy or sell), size in USD and market cap at that moment. Trades made through trading apps with smart wallets are credited to the user's own wallet, not to the app.

Every Stoxes.fun trade from $20 is stored, so weekly figures come from the full history.

## 3. Adding context

- **Prices and market data**: DexScreener and GeckoTerminal
- **Contract safety**: GoPlus Security (honeypot, taxes, owner permissions, LP holders)
- **Wallet behaviour**: labels and trader stats are computed from the stored trades

## 4. Alerts

A trade becomes an alert when it passes a size threshold: a fixed one for the public channel, and the size each user picks for personal alerts. Alerts are grouped so one busy token does not flood the chat.

## 5. Where you see it

- Telegram channel: public alerts and reports
- Telegram bot: personal alerts and commands
- Website and Mini App: the same data with charts and token pages

Data can be delayed or wrong when nodes or third-party services are slow. Always check important numbers on BscScan.
