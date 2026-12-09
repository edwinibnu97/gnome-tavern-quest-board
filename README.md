# 🍺 Gnome Tavern — Quest Board

**An on-chain tavern notice-board on [Gno.land](https://gno.land), built for the
[Gnome Tavern Hackathon](https://dorahacks.io/hackathon/gnome-tavern) (DoraHacks,
23 Nov – 18 Dec 2026, $40,000 prize pool, 16 winners).**

Post a quest, escrow a bounty in ugnot, and adventurers do the work. The bounty
is released only when the poster approves the proof — cancel an open quest any
time for a full refund.

| | |
|---|---|
| Realm (testnet, after deploy) | `gno.land/r/g1jlmwatfq25lnxgnuu009zts4mtzg3mtntgm3uq/tavern` |
| Network | Onyx testnet (`onyx-1`), RPC `https://rpc.latest.testnets.gno.land:443` |
| Frontend | [`frontend/index.html`](frontend/index.html) — live board, reads chain state via public RPC |
| Demo video | [`video/`](video/) (MP4, link on the DoraHacks submission) |
| Language | Gno (deterministic Go), toolchain v1.8.1 |

## How it works

```
1. PostQuest(title, description)  + -send <reward>ugnot   -> quest OPEN, reward escrowed
2. AddBounty(id)                  + -send <amount>ugnot   -> anyone tops up the reward
3. ClaimQuest(id)                                          -> quest CLAIMED (one adventurer)
4. SubmitProof(id, proof)                                  -> claimer attaches proof
5. ApproveQuest(id)                 (poster only)          -> bounty paid, quest DONE, reputation +1
6. AbandonQuest(id)                 (claimer only)         -> quest back to OPEN
7. CancelQuest(id)                  (poster, OPEN only)    -> full escrow refund, CANCELLED
```

Read-only getters (no transaction needed): `GetQuest(id)`, `QuestCount()`,
`Reputation(address)`, `TotalEscrowed()`, `TotalPaidOut()`, `TotalDone()`.
`Render(path)` serves the board as Markdown on gnoweb.

## Verified status (9 Dec 2026)

- ✅ `gno fmt`, `gno lint` clean; **4/4 `gno test` pass** (full lifecycle,
  cancel-refund, abandon-reopen, render) — `realm/tavern_test.gno`.
- ✅ **End-to-end on a real local Gno.land chain** (`gnodev`, chain `dev`):
  PostQuest → AddBounty → ClaimQuest → SubmitProof → ApproveQuest → PostQuest #2,
  tx heights 3–13. Final state verified via gnoweb `Render` and `qeval`:
  2 quests posted, 1 completed, **3000ugnot escrowed, 6000ugnot paid out**,
  adventurer reputation 1, realm balance exactly **3000ugnot** (escrow accounting exact).
- ⏳ **Testnet deploy pending a faucet claim** — the faucet
  (`faucet.gno.land`) requires a Google reCAPTCHA solve in a browser, so it
  cannot be claimed from this VM. Deploy command is ready in
  [`docs/TESTNET_DEPLOY.md`](docs/TESTNET_DEPLOY.md) (one `gnokey maketx addpkg`).
  The frontend already reads live testnet state and falls back to the verified
  demo board until the realm is deployed.

## Money safety

Follows the official `atomicswap` example pattern (`gnolang/gno`,
`examples/gno.land/r/demo/defi/atomicswap`):

- Payable functions only accept a **direct user call** (`cur.Previous().IsUserCall()`)
  with **exactly one coin of ugnot** — a foreign realm or `maketx run` cannot
  attach a phantom `-send` envelope.
- Payouts only ever move coins **from the realm's own address**, via
  `banker.NewBanker(banker.BankerTypeRealmSend, cur)`.
- Rewards are capped (`maxRewardUgnot = 1e15`) so additions cannot overflow int64.
- Poster cannot claim their own quest; only the poster can approve/cancel;
  only the claimer can submit proof/abandon.

## Run it yourself

```bash
# 1. Toolchain (gno v1.8.1)
curl -fsSL https://raw.githubusercontent.com/gnolang/gno/master/misc/install.sh | sh
export PATH="$HOME/.gno/bin:$PATH"
export GNOROOT=/path/to/gnolang/gno   # clone of github.com/gnolang/gno (stdlibs)

# 2. Tests (fully offline, no on-chain deps)
cd realm && gno test -v ./...

# 3. Local devnet + web UI
gnodev .                                # serves gnoweb on http://localhost:8888
gnokey add tavern-dev                   # dev-only key (auto-funded by gnodev)
gnokey maketx call -pkgpath "gno.land/r/<your-g1>/tavern" -func "PostQuest" \
  -args "Slay the cave rats" -args "Clear the cellar, bring back 3 tails." \
  -send 5000ugnot -gas-fee 10000ugnot -gas-wanted 10000000 \
  -chainid dev -remote http://localhost:26657 tavern-dev
```

Notes from the build: `gnokey maketx call` needs `-args` **repeated per argument**,
and real calls need `-gas-wanted 10000000` (the 2,000,000 in the docs runs out of
gas for this realm). In proxied VMs the stock `gnokey` cannot reach testnet RPC
(its HTTP client dials directly, bypassing `HTTPS_PROXY`) — see
[`docs/TESTNET_DEPLOY.md`](docs/TESTNET_DEPLOY.md) for the one-function patch and
the prebuilt workaround.

## Repo layout

```
realm/            Gno realm: tavern.gno, tavern_test.gno, gnomod.toml
frontend/         Single-file live board (index.html, no build step)
video/            Demo video (MP4) + narration script
docs/             Testnet deploy runbook, DoraHacks submission checklist
```

## License

MIT — see [LICENSE](LICENSE).
