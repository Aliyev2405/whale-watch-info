# Whale Watch

![Whale Watch](assets/overview.jpg)

A whale-alert and holder-check service for Stoxes.fun tokens, built on **BNB Smart Chain (BSC)**.

Whale Watch reads public on-chain data and turns it into simple alerts: large buys and sells, holder concentration, liquidity status, burns and buybacks. It runs as a Telegram bot, a Telegram Mini App and a website. It is read-only: it never connects to a wallet and never sends a transaction.

- Website: https://stxwhales.com
- Telegram bot: https://t.me/BurnMuradBot
- Telegram channel: https://t.me/burn_stx_whales
- X: https://x.com/WhaleWatchSTX
- Guide: https://stxwhales.com/guide

Current version: **v10.56** (14 Dec 2026)

## Documentation

| Page | What it covers |
|------|----------------|
| [Features](docs/FEATURES.md) | Alerts, holder check, trader stats, website and Mini App |
| [Commands](docs/COMMANDS.md) | Every public bot command |
| [How it works](docs/HOW-IT-WORKS.md) | Where the data comes from and how a trade becomes an alert |
| [Safety and privacy](docs/SAFETY.md) | What the bot can and cannot do, what it stores |
| [Changelog](CHANGELOG.md) | Public release history |

## Technology Stack

- **Blockchain**: BNB Smart Chain (read-only access via JSON-RPC)
- **Smart Contracts**: none. Whale Watch does not deploy any contracts.
- **Backend**: Python 3.11, SQLite
- **Frontend**: server-rendered website + Telegram Mini App (installable as a web app)
- **Data sources**: BNB Chain on-chain events, DexScreener, GeckoTerminal, GoPlus Security

## Supported Networks

- **BNB Smart Chain Mainnet** (Chain ID: 56)

## Contract Addresses

Whale Watch has **no contracts and no token of its own**.

It only reads events from public, third-party contracts, for example the Stoxes.fun Portal contract listed in the Stoxes.fun documentation:

| Network | Contract (third-party, read-only) | Address |
|---------|-----------------------------------|---------|
| BNB Mainnet | Stoxes.fun Portal | 0x7e22b0f25712ca3a7993bf137aa9b506ff40410b |

## Features

- Whale buy and sell alerts for Stoxes.fun tokens on BNB Chain
- Holder check: top-holder concentration, linked wallets, snipers and liquidity (LP) lock status
- Burn and STX buyback tracking
- Weekly on-chain reports (volume, whale activity, trading hours)
- Telegram Mini App and website with live token pages

![Whale trades](assets/whales.jpg)

## Pricing

The core service is free: alerts, the channel, holder checks, the website and the Mini App. An optional Premium plan, paid in Telegram Stars, raises personal limits (for example more followed wallets and more DM alerts).

## Safety

- Read-only: no wallet connection, no transactions, no approvals.
- Never asks for or stores private keys or seed phrases.
- Never trades for users. Buy buttons only open PancakeSwap or the user's own wallet app.
- Information only, not financial advice.

## Source code

The bot source code is kept in a private repository. This repository holds the public project information.
