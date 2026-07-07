# Lighterboard — Lighter Position & Liquidation Tracker

An unofficial, read-only, Coinglass-style tracker for the Lighter DEX. Single HTML file, no build step, no API keys. Unofficial community dashboard — not affiliated with the Lighter team.

## Branding
Matches Lighter's confirmed identity (their app ships theme-color #000000, monochrome black/white, candle motif):
- Default light theme: white surfaces, near-black ink, Lighter-blue accent, green/red for long/short — bright, per the brief.
- One-click "Lighter black" mode: true-black theme mirroring app.lighter.xyz.

## What it shows
- Live liquidations (WebSocket trade channels: liquidation_trades + trades typed liquidation/deleverage) — tape, table, filter, long/short split.
- Liquidation levels — per-market price ladder built from tracked positions' liquidation_price, stacked by notional around mark price.
- Positions — live via public account_all_positions/{account} channel.
- Top PnL scoreboard — ranks tracked accounts (Lighter has no public global leaderboard API; whales are auto-discovered from large fills, plus anything you add).
- Wallet search — paste an 0x address (resolves sub-accounts via /api/v1/accountsByL1Address) or an account index; shows collateral, open positions, live uPnL, and a PnL history chart from /api/v1/pnl with 24h/7d/30d/90d ranges.
- Markets — mark, 24h change, volume, OI, funding from market_stats/all.

## Data sources (all official, public, keyless)
- WS: wss://mainnet.zklighter.elliot.ai/stream
- REST: https://mainnet.zklighter.elliot.ai/api/v1/* with automatic fallback to same-origin /lighter-api/* (proxied by vercel.json or _redirects — the CORS fix). WebSockets aren't subject to CORS, so live data flows either way.

## Deploy — step by step

### Option A: Vercel (recommended, ~3 minutes)
1. Create a free account at vercel.com (GitHub sign-in is easiest).
2. Make a GitHub repo and upload `index.html`, `vercel.json`, `README.md` to its root (drag-and-drop on github.com works).
3. In Vercel: Add New → Project → Import your repo. Framework preset: Other. Leave build command/output empty. Deploy.
4. Open the URL — the header dot turns green ("live · Lighter mainnet") within seconds.
5. Optional: custom domain under Project → Settings → Domains (e.g. lighterboard.com once you register it).

CLI alternative: `npm i -g vercel`, then run `vercel` in this folder.

### Option B: Netlify
Keep `index.html` + `_redirects` together → app.netlify.com → Add new site → Deploy manually → drag the folder in.

### Option C: Open locally
Double-clicking `index.html` usually works (WebSocket carries all live data); only the 0x lookup and PnL chart need the proxy, so deployment is the reliable path.

## Name availability (checked July 2026 — reverify before buying)
- Lumen: NOT available. lumen.com is Lumen Technologies (major telecom); @lumen on X is taken; heavily trademarked.
- Lighterboard (chosen): no product, website, or X account found in searches — lighterboard.com and @lighterboard appear unclaimed. Confirm on a registrar (Namecheap/GoDaddy) and x.com/lighterboard before committing. The name contains "Lighter", so keep the unofficial disclaimer visible (it's in the footer). Also taken during checks: wickscan (wickscan.net), litglass (litglass.com), wicklens was available but dropped.

## Knobs (top of the script in index.html)
MAX_TRADE_SUBS (default 20 top-volume markets), MAX_TRACKED (40 live position subscriptions), whale threshold selector in the Positions tab. Demo mode is clearly labeled simulated and only offered when the live feed is unreachable.

Not affiliated with Lighter. Not financial advice.
