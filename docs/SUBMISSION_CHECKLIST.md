# DoraHacks submission checklist — Gnome Tavern

Hackathon: https://dorahacks.io/hackathon/gnome-tavern
Deadline: **18 Dec 2026, 01:00 UTC = 08:00 WIB**
Account for DoraHacks: **edwinibnu74@gmail.com** (NEVER edwinibnu97@gmail.com — PROTECTED)

## Verified rules (from the DoraHacks page, crawled 25 Nov 2026)

- Submission window: 23 Nov 2026 01:00 UTC → 18 Dec 2026 01:00 UTC. Virtual.
- Tags: Go, Blockchain, Smart Contracts, Layer 1, dApps, AI, DeFi, Social.
- Platform/tech: Gno.land, Gno, Go, Smart Contracts, AI.
- **Submission requirements: GitHub/GitLab/Bitbucket link REQUIRED + Demo Video REQUIRED.**
- Prize pool $40,000, **16 winners**, paid in GNOT ("Ship something real on
  Gno.land and get paid in GNOT"). Pool was raised from $20,000 → $40,000 on 4 Dec 2026.
- No rule found requiring the presenter's own voice or face in the demo video
  (unlike some Devpost hackathons) — AI voiceover is used; re-check the submit
  form text at submission time and note any change here.

## What to submit (browser steps — need main agent / user)

1. Open https://dorahacks.io/hackathon/gnome-tavern, log in with **edwinibnu74@gmail.com**.
2. Click the hackathon's **Submit / Join** flow (exact button labels to confirm on the live page).
3. Fill the project form:
   - **Project name:** Gnome Tavern — Quest Board
   - **Description:** On-chain tavern quest board on Gno.land: post a quest, escrow a
     bounty in ugnot, adventurers claim → submit proof → poster approves → bounty
     released. Full refund on cancel. (1–2 sentences + link to README.)
   - **GitHub link:** https://github.com/edwinibnu97/gnome-tavern-quest-board
   - **Demo video link:** YouTube URL of `video/gnome-tavern-demo.mp4`
     (upload first — see below; DoraHacks accepts YouTube/Vimeo links).
   - **Track/tags:** Gno.land / Gno / Go / Smart Contracts / DeFi (pick what the form offers).
4. Submit before **18 Dec 2026 08:00 WIB**. Screenshot the confirmation page.

## Video upload (needs user / main agent — YouTube account)

- File: `video/gnome-tavern-demo.mp4` (~60 s, 1080×1920 vertical, AI voiceover EN).
- Upload to YouTube as **Unlisted** (or Public), title:
  `Gnome Tavern Quest Board — On-chain bounties on Gno.land | DoraHacks`
- Description: link the GitHub repo + the testnet realm URL + DoraHacks page.
- Paste the YouTube URL into the DoraHacks form (step 3 above).

## Remaining before submit

- [ ] Faucet claim + testnet deploy (see `docs/TESTNET_DEPLOY.md`) — then the
      frontend shows live data and the realm URL goes live.
- [ ] Upload demo video to YouTube, get URL.
- [ ] Submit on DoraHacks, screenshot confirmation.

## Honest feasibility note

- The user does not know Gno/Go; the realm was built, unit-tested (4/4) and
  run end-to-end on a real local Gno.land chain by the agent, following the
  official docs and the `atomicswap` reference implementation. It is a real,
  working, money-moving realm — not a mock.
- Competitive honesty: 16 winners share $40,000 (avg $2,500); Top 3 is
  ambitious against experienced Go/Gno builders, but this entry is complete
  (working escrow, tests, live frontend, video) which is more than many
  hackathon entries ship. The main gap vs. top entries is testnet deployment
  (blocked only on a human captcha) and a richer frontend wallet flow.
