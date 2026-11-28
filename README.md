# USDT Portfolio Tracker

> **Made by Mostakim Alam**

A web-based dashboard that tracks USDT balances across **Ethereum, BNB Chain, Polygon and Tron (TRC20)**, along with manual / off-chain balances, all in one place and refreshed in real time.

---

### 🔑 Key Features
* **Multi-Chain Support:** Tracks USDT on Ethereum (ETH), BNB Chain (BSC), Polygon (POL) and **Tron (TRC20)**. EVM (`0x…`) and Tron (`T…`) addresses are detected automatically.
* **Fast & Reliable (Multicall):** EVM balances are fetched with **Multicall3**, so there is one request per chain no matter how many wallets you track. Several public RPCs are used as automatic fallbacks.
* **Multiple Profiles:** Keep separate portfolios (e.g. personal, family, office). Each has its own wallets, history and settings. Copy a profile's link to bookmark it.
* **Balance Chart:** 1D / 7D / 30D history. **Click or drag** on the chart to see the balance at any point in time. Your chosen range is remembered.
* **Wallet Menu:** **Right-click** (or long-press) a wallet to copy its address, open it in Etherscan / BscScan / PolygonScan / Tronscan, give it a **name**, or remove it.
* **Manual & Off-Chain Tracking:** Add balances for exchanges or offline wallets. Click a value to edit it inline.
* **Gist Sync:** Sync manual balances with a GitHub Gist, including balances pushed by your own userscripts.
* **Backup & Restore:** Export one or all profiles to a `.json` file and restore them on another device or browser.
* **Network Filter & Auto-Refresh:** Show only the chains you want. Refresh every 30s, 1m or 5m, or turn it off.
* **Easy Address Entry:** Paste many addresses at once. Duplicates are highlighted.
* **Works Offline-Ready:** Fonts are built in. When hosted, it can be **installed as a desktop app** from Chrome or Edge.

---

### 🚀 Usage
1. Open `index.html` in your browser (double-click), or open the hosted link.
2. Add your wallet addresses (`0x…` or `T…`) and click **Portfolio দেখুন →**.
3. Open **⚙️ Settings & Accounts** to add manual balances, choose networks, set the refresh interval or set up Gist sync.
4. Use the **profile button** (top right) to create or switch profiles and to back up or restore your data.

#### 💻 Install as a desktop app (optional)
1. Put `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png` and `icon-512.png` in a GitHub repo and enable **Settings → Pages**.
2. Open the Pages link in Chrome or Edge and click the **Install** icon in the address bar.

---

### 🔒 Privacy
* Everything is stored **only in your browser** (localStorage). There is no server and no account.
* Only **public wallet addresses** are sent to public blockchain RPCs and TronGrid to read balances.
* The GitHub token (for Gist sync) stays in your browser and is **not** included in backups unless you choose to include it.

---

### 🛠️ Tech
Plain HTML / CSS / JavaScript · JSON-RPC `eth_call` + Multicall3 · TronGrid API · GitHub Gist API · Canvas chart · PWA (manifest + service worker)
