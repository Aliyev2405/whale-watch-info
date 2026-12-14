# Whale Watch

A free, read-only whale-alert and holder-check service for Stoxes.fun tokens, built on **BNB Smart Chain (BSC)**.

Whale Watch reads public on-chain data and turns it into simple alerts: large buys and sells, holder concentration, liquidity status, burns and buybacks. It runs as a Telegram bot, a Telegram Mini App and a website.

- Website: https://stxwhales.com
- Telegram bot: https://t.me/BurnMuradBot
- Telegram channel: https://t.me/burn_stx_whales
- X: https://x.com/WhaleWatchSTX
- Guide: https://stxwhales.com/guide

## Technology Stack

- **Blockchain**: BNB Smart Chain (read-only access via JSON-RPC)
- **Smart Contracts**: none. Whale Watch does not deploy any contracts.
- **Backend**: Python 3.11, SQLite
- **Frontend**: server-rendered website + Telegram Mini App
- **Data sources**: BNB Chain on-chain events and public token-security data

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
- Holder check: top-holder concentration and liquidity (LP) lock status
- Burn and STX buyback tracking
- Weekly on-chain reports (volume, whale activity, trading hours)
- Telegram Mini App and website with live token pages

## Safety

- Read-only: no wallet connection, no transactions, no approvals.
- Never asks for or stores user keys or seed phrases.
- No trading or copy-trading features.
- Information only, not financial advice.

## Source code

The bot source code is kept in a private repository. This repository holds the public project information for BNB Chain DappBay.
