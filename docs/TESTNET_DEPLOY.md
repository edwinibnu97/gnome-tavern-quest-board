# Gnome Tavern — Testnet deploy runbook (Onyx, `onyx-1`)

Realm: `gno.land/r/g1knznxf5nsz3fh4j3fer0wq3vt8ul4h2uu7hw2q/tavern`
Deployer key: `tavern-deploy2` → `g1knznxf5nsz3fh4j3fer0wq3vt8ul4h2uu7hw2q`
(Local dev-only key in `~/.config/gno`. Never reuse for real funds.)

## Step 1 — Get test ugnot (BROWSER, human step)

1. Open https://faucet.gno.land/ in a browser.
2. Paste address `g1knznxf5nsz3fh4j3fer0wq3vt8ul4h2uu7hw2q`, pick network
   **Onyx** (testnet), solve the Google reCAPTCHA, submit.
3. Verify arrival (no key needed):
   `gnokey query bank/balances/g1knznxf5nsz3fh4j3fer0wq3vt8ul4h2uu7hw2q -remote https://rpc.latest.testnets.gno.land:443`
   (or via curl — see below; the stock `gnokey` cannot reach testnet from a
   proxied VM, see Step 2.)

## Step 2 — gnokey that can reach testnet (VM egress proxy)

**Problem (verified 9 Dec 2026):** the stock `gnokey` v1.8.1 builds its RPC
HTTP client with a custom `DialContext` (`tm2/pkg/bft/rpc/lib/client/http/client.go`,
`defaultHTTPClient` → `makeHTTPDialer` → raw `net.Dial`) and **no `Proxy`
field**, so it dials `rpc.*.gno.land:443` directly, bypassing `HTTPS_PROXY`.
Direct egress TCP is intercepted → `tls: first record does not look like a
TLS handshake`. Plain Go programs and curl work fine through the proxy.

**Fix (one function, in the `gnolang/gno` source tree):** in
`defaultHTTPClient`, return a standard proxy-aware transport for plain
http/https remotes and keep the custom dialer only for tcp/unix remotes:

```go
protocol, _ := parseRemoteAddr(remoteAddr)
if protocol == protoHTTP || protocol == protoHTTPS {
    return &http.Client{Transport: &http.Transport{
        DisableCompression: true,
        Proxy:              http.ProxyFromEnvironment,
    }}
}
// ... original custom-dialer transport below
```

Then build: `go build -o gnokey-proxy ./gno.land/cmd/gnokey`
(go 1.25.9 toolchain; set `GOTMPDIR=$HOME/go-tmp`).
**A prebuilt patched binary is saved at `~/workspace/gnokey-proxy`**
(built 9 Dec 2026 from `~/workspace/gno-src` with the patch above applied;
verify with `/tmp/client.go.orig` diff if needed).
Use `gnokey-proxy` in place of `gnokey` for all `-remote https://...` calls.
Local devnet calls (`http://localhost:26657`) work with either binary
(`NO_PROXY` covers localhost).

## Step 3 — Deploy

```bash
cd realm
gnokey-proxy maketx addpkg \
  -pkgpath "gno.land/r/g1knznxf5nsz3fh4j3fer0wq3vt8ul4h2uu7hw2q/tavern" \
  -pkgdir . \
  -gas-fee 10000ugnot -gas-wanted 10000000 \
  -chainid onyx-1 -remote https://rpc.latest.testnets.gno.land:443 \
  tavern-deploy2
```

Expected: `OK!`, a `TX HASH`, and a `PKGPATH` line. Storage deposit is
~100ugnot per byte of code+state (a few hundred thousand ugnot for this realm)
— the faucet grant covers it.

## Step 4 — Verify

- Browse: https://latest.testnets.gno.land/r/g1knznxf5nsz3fh4j3fer0wq3vt8ul4h2uu7hw2q/tavern
- `gnokey-proxy query vm/qeval -remote https://rpc.latest.testnets.gno.land:443 -data "gno.land/r/g1knznxf5nsz3fh4j3fer0wq3vt8ul4h2uu7hw2q/tavern.Render()"`
- Smoke test on testnet (same commands as the local run, `-chainid onyx-1`):
  PostQuest → ClaimQuest → SubmitProof → ApproveQuest.
- The frontend (`frontend/index.html`) picks up live state automatically
  (it queries `abci_query` — the testnet RPC sends `Access-Control-Allow-Origin: *`).

## If the faucet is dry / captcha fails

The realm is already fully verified on a local chain (tests + real txs,
see README). A submission with the local-devnet demo video + repo is still a
complete, working entry; testnet deployment is a plus for judging, not a
DoraHacks submission requirement (requirements: GitHub link + demo video).
