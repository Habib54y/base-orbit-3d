# Base Orbit 3D 🟦

**Based On Base 🟦** — built by [@Novelp99](https://x.com/Novelp99)

A read-only, 3D, music-driven **Base mainnet (chain 8453) wallet activity tracker**.
One self-contained `index.html`: no libraries, no CDN, no build step, no sign-up,
**no wallet connection, ever**. Drop it on GitHub Pages (or open the file) and it works.

> **Honest first:** Base has **no official points or airdrop programme**. Anyone showing
> you "Base points" invented them. The 0–100 score here is our own, fully documented
> activity score. It earns nothing and predicts nothing.

## What it does

Paste any of these and Orbital — the blue DJ astronaut mascot — scans it live:

- a Base address (`0x…`)
- an ENS name (demo button: `vitalik.eth`)
- a Basescan / Blockscout explorer link
- a transaction hash (fetched by RPC, then the sender wallet is scanned)
- deep links: `?address=0x…` or `?address=name.eth` auto-check after you tap to enter

You get:

- **0–100 Base Activity Score** with animated ring, tier (New Orb → Blue Explorer →
  Orbit Rider → Onchain Star → Base Voyager → Base Legend) and a full breakdown
- ETH balance, total transactions, outgoing transactions (nonce), token transfers
- Active days / weeks / months, wallet age, first & last transaction
- Unique contracts used, most-used contracts, gas used
- Swaps, bridges, liquidity actions and mints detected (heuristics, see below)
- Top token balances (amounts only — no prices fetched, no dollar values guessed)
- Copy address, copy share link, re-check, Basescan link
- **Downloadable share-card PNG** painted on canvas: score, tier, key stats, @Novelp99

## The experience

- **Intro splash:** rotating 3D blue coin, Orbital DJing, big **TAP TO ENTER BASE**,
  "Built by @Novelp99" right under the button, and the X-post card.
- **X-post bar at the very top of the site:** Novelp99 · @Novelp99 — *Based On Base 🟦*
  (clicks through to X).
- **Deep-space Base-blue 3D world:** canvas starfield galaxy with depth, floating orbs
  and wireframe cubes, mouse/touch parallax, glassmorphism cards with 3D tilt.
- **No click sounds at all.** Clicks only make things move: ripple waves, particle
  bursts, 3D flips, glow pulses, card bounces, confetti, coin spin-bursts, mascot jumps.
- Confetti on high scores, count-ups, staggered reveals, `prefers-reduced-motion` respected.

## The DJ set (phataphati, instrumental)

An original festival DJ track **synthesized live with WebAudio** — no external or
copyrighted audio, no text-to-speech, and **no lyrics on screen anywhere**: the song is
only heard. Orbital dances, the equalizer reacts to the real audio, and the screen
pulses on the kick during drops.

- 128 BPM, Am–F–C–G, seamless 32-bar loop with a lookahead scheduler
- **Short intro: 2 bars intro + 2 bars build, so the first drop lands about 7.5 seconds in**
- Heavy punchy four-on-the-floor kick, deep offbeat bass with sub, driving hats and claps
- Big risers and accelerating snare rolls, sub impact boom + crash when the drop lands
- Sidechain-style pumping pads, bright 7-oscillator supersaw lead and chord wall,
  arpeggio, formant-filtered synth hooks, dotted-eighth echo
- Master compressor + limiter: loud, but no clipping. Play/pause and mute toggles,
  mute remembered for the session. Autoplay is attempted; if the browser blocks it,
  the splash tap starts the set instantly.

## Data sources & fallback (verified 2026-12-18)

| Data | Source |
| --- | --- |
| ETH balance, outgoing tx count (nonce), latest block, tx-hash lookup, verified-token balances | Public Base RPC: `mainnet.base.org`, falling back to `base-rpc.publicnode.com` (batched JSON-RPC) |
| Total txs, token transfers, gas used, token balances, transaction history | Public Blockscout indexer: `base.blockscout.com/api/v2` (no key) |
| ENS names | `api.ensideas.com` |
| Viewing addresses/transactions | [Basescan](https://basescan.org) links (not used as a data API) |

**If the indexer is unreachable** (Blockscout sometimes blocks or rate-limits), the site
does **not** invent history. It falls back to live RPC-only data — balance, outgoing
transactions, and three tokens whose addresses, symbols and decimals were verified
onchain (USDC, WETH, DAI; nothing else is hard-coded from memory) — says so on screen,
marks history as *unknown, not zero*, and labels the score **partial**.

## Method & limits

- History is sampled at the **most recent 1,000 transactions** (cursor pagination).
  For busy wallets, active days, age, contracts and action counts describe that sample,
  and the page says when the cap was hit.
- Swaps / bridges / liquidity / mints are **method-name and transaction-type heuristics**
  on outgoing transactions — good estimates, not a perfect protocol decode.
- **Full score:** Transactions 25 (log, full ≈1,000) · Active days 20 (full ≈180) ·
  Wallet age 15 (full ≈2 years) · Unique contracts 15 (full ≈100) ·
  Action diversity 15 · Balance & tokens 10.
- **RPC-only partial score:** Outgoing transactions 60 · ETH balance 20 ·
  Verified tokens held 20. Labelled partial, not comparable with a full score.

## Links

- Base explorer: https://basescan.org
- Base on X: https://x.com/base
- Base official site: https://www.base.org
- Builder: https://x.com/Novelp99

## Disclaimer

Unofficial, independent, fan-made tool. Not affiliated with, endorsed by, or connected
to Base or Coinbase. Read-only public data only — no wallet connection, no sign-up, no
donation ask. Not financial advice. Never paste a private key or seed phrase anywhere.
