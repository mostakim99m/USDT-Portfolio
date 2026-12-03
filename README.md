# USDT Portfolio

A dashboard that tracks USDT across Ethereum, BNB Chain, Polygon and Tron (TRC20), plus manual / off-chain balances, in one place.

**Live:** https://mostakim99m.github.io/USDT-Portfolio/

## Features

- **Multi-chain:** Ethereum, BNB Chain, Polygon and Tron. `0x…` and `T…` addresses are detected automatically.
- **Fast:** EVM balances come through **Multicall3**, one request per chain however many wallets you track, with several public RPCs as fallbacks.
- **Profiles:** separate portfolios (personal, family, office), each with its own wallets, history and settings.
- **Balance chart:** 1D / 7D / 30D; click or drag to see the balance at any time.
- **Wallet menu:** right-click or long-press to copy, open in Etherscan / BscScan / PolygonScan / Tronscan, rename or remove.
- **Manual balances** for exchanges or offline wallets, edited inline.
- **Gist sync** of manual balances, **backup & restore** to a `.json` file, **network filter** and **auto-refresh** (30 s / 1 m / 5 m).
- **Installable** as a desktop app from Chrome or Edge; fonts are built in.

## How to use

1. Open the live link (or `index.html` directly).
2. Paste your wallet addresses (`0x…` or `T…`) and open the portfolio.
3. **⚙️ Settings & Accounts:** manual balances, networks, refresh interval, Gist sync.
4. **Profile button** (top right): create or switch profiles, back up or restore.

To install as a desktop app, open the live link in Chrome or Edge and click the **Install** icon in the address bar.

## Privacy

- Everything is stored **only in your browser** (localStorage). No server, no account.
- Only **public wallet addresses** are sent to public blockchain RPCs and TronGrid.
- The GitHub token for Gist sync stays in your browser and is left out of backups unless you choose otherwise. Give the token only the **gist** permission and an expiry date.

## Related

Android app with a home-screen widget: `usdt-portfolio-apk` (private). It shows this same page: every app build takes the latest `index.html` from this repo.

## বাংলায় সংক্ষেপে

Ethereum, BNB Chain, Polygon আর Tron-এ থাকা USDT এক জায়গায় দেখার ওয়েব অ্যাপ। wallet address দিলেই ব্যালান্স আর চার্ট দেখায়; সব তথ্য শুধু আপনার ব্রাউজারে থাকে। এখানে পাতা বদলালে Android অ্যাপেও পরের বিল্ডে একই বদল চলে যায়।

---

Made by **Mostakim Alam**
