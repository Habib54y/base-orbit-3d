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
- **Readable first, 3D second:** dark near-solid background, the galaxy only a faint whisper behind the hero (never behind text), opaque cards, white/near-white text, big clear numbers, slow parallax, barely-there card tilt. Cards stay stable to read on a phone.
  and wireframe cubes, mouse/touch parallax, glassmorphism cards with 3D tilt.
- **No click sounds at all.** Clicks only make things move: ripple waves, particle
  bursts, 3D flips, glow pulses, card bounces, confetti, coin spin-bursts, mascot jumps.
- Confetti on high scores, count-ups, staggered reveals, `prefers-reduced-motion` respected.

## The song (Bollywood DJ, with voice)

`song.mp3` — an original 75-second English Bollywood-DJ song about Base at 128 BPM:
dhol-style percussion, tumbi-style riff, kick, bass, builds and drops, with a voice
chanting the hook over the beat. **No lyrics on screen anywhere**: the song is only
heard. It starts on the TAP TO ENTER tap, loops, and the equalizer reacts to the real
audio; Orbital dances gently. **The screen never shakes or pulses.** If the song file
cannot load, a synthesized WebAudio DJ set takes over as fallback. No copyrighted
audio, no click sounds. Play/pause and mute toggles included.

## Data sources & fallback (re-verified live 2026-12-19)

| Data | Source |
| --- | --- |
| ETH balance, outgoing tx count (nonce), latest block, tx-hash lookup, verified-token balances | Public Base RPC: `mainnet.base.org`, falling back to `base-rpc.publicnode.com` (batched JSON-RPC) |
| Full transaction history, internal ETH transfers, NFT transfers | Blockscout legacy `base.blockscout.com/api` (big pages, CORS *, no key); `api/v2` transactions as fallback |
| ERC-20 transfers with decoded method names, token balances, contract names | Blockscout `base.blockscout.com/api/v2` (`items_count=100`, cursor pagination) |
| ENS names | `api.ensideas.com` |
| Viewing addresses/transactions | [Basescan](https://basescan.org) links (not used as a data API) |

**If the indexer is unreachable** (Blockscout sometimes blocks or rate-limits), the site
does **not** invent history. It falls back to live RPC-only data — balance, outgoing
transactions, and three tokens whose addresses, symbols and decimals were verified
onchain (USDC, WETH, DAI; nothing else is hard-coded from memory) — says so on screen,
marks history as *unknown, not zero*, and labels the score **partial**.

## Method & limits

- **Full history, every page**, in parallel streams with a live progress count
  ("loading X transactions · Y token transfers"). One disclosed safety cap:
  wallets past **10,000 transactions** are analysed on their most recent 10,000.
  Every count is derived from fetched rows — Blockscout's own counters endpoint
  returned **0 transactions for a real 3,146-tx wallet** when tested, its legacy
  `tokentx` 500s on some wallets (hence api/v2 for ERC-20), and no other free
  no-key CORS Base indexer verified (`api.blockscout.com` 402 key/payment,
  Routescan: Base unsupported). If a stream is refused part-way, the page says
  "at least" instead of pretending.
- **Swaps are detected three ways, each tx counted once:** (1) the method itself
  says swap (`swap*`, `exactInput/Output`, aggregator methods, keccak-computed
  selectors — no hard-coded router addresses); (2) **flow evidence** — token out +
  different token in, token out + internal ETH in, or ETH out + token in, whatever
  the router is called; (3) router/smart-account bundled calls (`execute`,
  `multicall`, `handleOps`) the wallet initiated with token movement. Approvals,
  plain transfers, airdrops, claims, WETH wrap/unwrap, deposits, staking, bridges,
  liquidity, NFT marketplace orders and failed txs never count. Bridges/liquidity
  by decoded names + selectors; NFT mints = NFTs born (zero address) to the wallet
  in a tx it sent or authorised. A detected floor, not a perfect protocol decode:
  swaps whose other leg went elsewhere or that the indexer never surfaced can be
  missed. On the builder's own wallet this went **19 → 400 detected swaps**
  (3,146 txs, 784 active days, 640 contracts), verified against live data.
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
