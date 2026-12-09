# Snap the Bounty! 📸

A fast, touch-friendly mobile browser game about **photographic proof** — built for the
poidh bounty **“Make the best poidh mobile game”** on Base
(bounty page: https://poidh.xyz/base/bounty/1584 — contract bounty #598).

> *Pics or it didn't happen.* You're a bounty hunter with a proof-cam. Snap every
> target before it vanishes, build your proof album, and win the contributors' vote.

## How to play (60 seconds)

Targets pop up in your camera viewfinder for a split second. **Tap (or click) them to snap proof.**

| Target | Effect |
|---|---|
| 🎯 WANTED poster | +10 points |
| 📷 Golden camera | +20 points and **+2 seconds** |
| ⭐ Rare star claim | +50 points — grab it fast |
| 🚫 NO PIC fake | Snapping it costs **−15 points and −3 seconds**. Let fakes expire! |

- Chain snaps to build a **combo multiplier** (up to ×3). A missed shot resets it.
- Every 150 points you **level up**: targets arrive faster and vanish sooner.
- Every snap lands in your **proof album** — your claim evidence.
- When time runs out, the bounty **contributors vote** on your album, just like a real
  poidh open bounty. Get ≥50% YES to have your claim accepted.
- Touch and mouse both work; sound is synthesized in-browser (toggleable); best score
  is stored locally. No account, no downloads.

## Run it locally

The game is a single self-contained `index.html` (no dependencies, no external
requests — it works offline).

- **Simplest:** open `index.html` in any modern mobile or desktop browser.
- **Or serve it:**
  ```bash
  cd poidh-598-game
  python3 -m http.server 8000
  # then open http://localhost:8000 on your phone or desktop
  ```

Files:

| File | What it is |
|---|---|
| `index.html` | The whole game (HTML/CSS/JS, canvas-rendered, synthesized audio) |
| `og.png` | 1200×630 Open Graph share image referencing the poidh bounty |
| `screenshot.png` | Gameplay screenshot (for the poidh claim image) |
| `LICENSE` | MIT license |
| `README.md` | This file |

## Deploy it (free static hosting)

The game is plain static files, so any static host works. Two free options:

### Option A — GitHub Pages (also gives you the open-source repo the bounty asks for)

1. Create a **public** GitHub repository (e.g. `snap-the-bounty`).
2. Add `index.html`, `og.png`, `screenshot.png`, `LICENSE`, and `README.md`; commit and push.
3. In the repo: **Settings → Pages → Build and deployment → Source: “Deploy from a branch”**,
   branch `main`, folder `/ (root)`. Save.
4. After a minute the game is live at `https://<username>.github.io/snap-the-bounty/`.
5. *(Optional, recommended)* In `index.html`, change the `og:image` meta from the relative
   `og.png` to the absolute URL `https://<username>.github.io/snap-the-bounty/og.png`
   so social previews always resolve.

### Option B — Netlify / Vercel / Cloudflare Pages

Drag-and-drop the folder (Netlify Drop) or connect the GitHub repo; no build command,
publish directory = the folder root. You still need a public repo for the claim, so
Option A covers both in one step.

## Submitting the poidh claim

Per the bounty’s “How to Submit”:

1. **Claim image:** upload `screenshot.png` as the claim image.
2. **Claim description must include:**
   - the **live game link** (your GitHub Pages / host URL), and
   - the **open-source repository link** (the public GitHub repo, MIT licensed).
3. Submit the claim from your wallet on the bounty page before the deadline
   (**Saturday, December 12, 2026, 11:59 pm PST** = Dec 13, 15:59 CST).
   Submitting a claim is an on-chain transaction and requires a small amount of
   **Base ETH for gas** plus a wallet signature.

Suggested claim text:

> Snap the Bounty! — a 60-second poidh bounty-hunting arcade game. Snap photographic
> proof of WANTED posters, golden cameras and rare star claims, dodge the NO PIC fakes,
> build combos, level up, and win the contributors' vote. Touch-first, works offline,
> zero dependencies.
> Play: <LIVE GAME URL>
> Source (MIT): <REPO URL>

## License & bounty terms

This project is released under the **MIT License** (see `LICENSE`). All code and
artwork are original and generated in code — there are no third-party assets.

Note the bounty’s own term: *by submitting a claim, you agree that poidh is free to
use, modify, host, and redistribute the game, including its code and assets,
indefinitely and without additional payment, including for commercial purposes.*
The MIT license is compatible with that term.
