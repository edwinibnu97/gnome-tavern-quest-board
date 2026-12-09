# SUBMISSION PACKAGE — Gnome Tavern Hackathon (DoraHacks × gno.land)

> Disusun 9 Des 2026 ~15:45 WIB oleh subagent penyiap submission (tanpa live browser).
> Deadline: **18 Des 2026 01:00 UTC = 08:00 WIB** (sisa ~9 hari).
> Hackathon: https://dorahacks.io/hackathon/gnome-tavern
> Akun DoraHacks: **edwinibnu74@gmail.com** (JANGAN edwinibnu97@gmail.com — PROTECTED)

## 1. Status kesiapan

| Item | Status | Bukti |
|---|---|---|
| Repo GitHub publik | ✅ | https://github.com/edwinibnu97/gnome-tavern-quest-board — Public, branch `master`, 2 commit, commit terbaru `f7d2535`, lisensi MIT, dibuat 2026-12-09T07:48:20Z. Isi: `README.md`, `LICENSE`, `realm/`, `frontend/`, `video/`, `docs/`. Repo lokal sinkron (git log sama, working tree bersih). |
| README | ✅ | Lengkap: cara kerja 7 langkah, status verifikasi, money safety, run-it-yourself. |
| Realm Gno (`realm/tavern.gno`, 333 baris) | ✅ | `gno fmt`/`lint` bersih, **4/4 `gno test` lolos**; end-to-end di chain lokal `gnodev` (tx height 3–13): 2 quest, 1 selesai, 3000ugnot escrowed, 6000ugnot paid out, reputasi adventurer 1, saldo realm tepat 3000ugnot. |
| Frontend (`frontend/index.html`, 182 baris) | ✅ | Single-file live board, baca state chain via RPC publik (CORS `*`), fallback ke demo board sampai realm ter-deploy. |
| Video demo | ✅ | `video/gnome-tavern-demo.mp4` — **61,75 dtk**, 1080×1920 vertikal, H.264 + AAC, 6.781.319 byte (~6,5 MiB). Narasi EN (AI voiceover) di `video/narration.txt` + `narration.mp3`. |
| Deploy testnet Onyx (`onyx-1`) | ⛔ BLOKIR — lihat §2 | Realm path: `gno.land/r/g1knznxf5nsz3fh4j3fer0wq3vt8ul4h2uu7hw2q/tavern`. Deploy TIDAK bisa jalan dari VM tanpa (a) faucet claim manusia + (b) password kunci lokal `tavern-deploy2`. |
| Upload video ke YouTube | ⏳ BELUM — butuh browser/user | File siap; URL YouTube belum ada. |
| Submit di DoraHacks | ⏳ BELUM — butuh browser | Form hanya bisa diisi setelah login; butuh URL YouTube. |

**Kesimpulan:** proyek SUBMITTABLE hari ini tanpa testnet (syarat DoraHacks hanya link GitHub + video demo — keduanya siap; testnet deploy adalah nilai tambah, bukan syarat). Yang masih kurang: (1) faucet + deploy testnet, (2) upload YouTube, (3) isi + kirim form DoraHacks.

## 2. Hasil percobaan deploy testnet (9 Des 2026 ~15:40 WIB)

Perintah persis dari `docs/TESTNET_DEPLOY.md` langkah 3:

```bash
cd ~/workspace/hackathon-gnome-tavern/realm
~/workspace/gnokey-proxy maketx addpkg \
  -pkgpath "gno.land/r/g1knznxf5nsz3fh4j3fer0wq3vt8ul4h2uu7hw2q/tavern" \
  -pkgdir . \
  -gas-fee 10000ugnot -gas-wanted 10000000 \
  -chainid onyx-1 -remote https://rpc.latest.testnets.gno.land:443 \
  tavern-deploy2
```

**Hasil: GAGAL — berhenti di prompt password kunci (STOP sesuai instruksi tugas).**

Output persis:

```
Enter password.
inappropriate ioctl for device
EXIT:1
```

Artinya: kunci lokal `tavern-deploy2` (alamat `g1knznxf5nsz3fh4j3fer0wq3vt8ul4h2uu7hw2q`) terproteksi password; `gnokey` meminta password lewat TTY dan gagal karena stdin bukan terminal. Subagent TIDAK memasukkan/menebak password apa pun dan TIDAK meminta seed/private key (dilarang). Deploy tidak bisa dilanjutkan dari VM tanpa password kunci ini — password hanya diketahui pembuat kunci (sesi build 9 Des pagi).

**Pemeriksaan pendukung (read-only, tanpa kunci):**

- `gnokey-proxy list` ✅ — kunci `tavern-deploy2` ada (alamat `g1knznxf5nsz3fh4j3fer0wq3vt8ul4h2uu7hw2q`), plus `tavern-hero` (`g1rvccs54qh2xjzkvvny7gy2qjajc7lggwgau64v`).
- RPC testnet terjangkau via proxy ✅ — `https://rpc.latest.testnets.gno.land:443/status`: chain `onyx-1`, `latest_block_height: 1731005`, `catching_up: false`.
- Cek saldo: **TIDAK KONKLUSIF.** `gnokey-proxy query bank/balances/<addr>` mengembalikan `height: 0, data: ""`; `query auth/accounts/<addr>` mengembalikan `height: 0, data: null`. Query ABCI langsung ke `bank/balances/<addr>` mengembalikan `Value: null` (dan dengan path ber-quote: `std.UnknownRequestError` — "unknown bank query endpoint"). Pola ini konsisten dengan saldo 0 / akun belum ada (faucet belum diklaim), TAPI bisa juga mismatch format query antara gnokey v1.8.1 dan node testnet — jadi jangan jadikan bukti mutlak. **Faucet tetap harus diklaim lewat browser (langkah §3) sebelum deploy diulang; kalau saldo ternyata sudah ada, deploy langsung jalan setelah password dimasukkan.**

## 3. Langkah faucet (MANUSIA / BROWSER — untuk main agent / user)

> JANGAN coba via script — faucet butuh Google reCAPTCHA.

1. Buka https://faucet.gno.land/ di browser.
2. Tempel alamat: `g1knznxf5nsz3fh4j3fer0wq3vt8ul4h2uu7hw2q`
3. Pilih network **Onyx** (testnet).
4. Selesaikan Google reCAPTCHA, submit.
5. Verifikasi (read-only, dari VM, tanpa kunci):
   `~/workspace/gnokey-proxy query bank/balances/g1knznxf5nsz3fh4j3fer0wq3vt8ul4h2uu7hw2q -remote https://rpc.latest.testnets.gno.land:443`
   (Catatan: hasil query ini saat ini kosong/inkonklusif — lihat §2; kalau setelah klaim tetap kosong, pakai gnoweb/explorer sebagai pembanding.)

## 4. Isian form DoraHacks (siap copy-paste)

Halaman hackathon (dibaca via fetch teks 9 Des; crawl terakhir 25 Nov 2026):

- Timeline (UTC): Submission 2026/11/23 01:00 → Deadline **2026/12/18 01:00**, Virtual.
- Tags: Go, Blockchain, Smart Contracts, Layer 1, dApps, AI, DeFi, Social.
- Platform/tech: Gno.land, Gno, Go, Smart Contracts, AI.
- **Submission Requirements: GitHub/GitLab/Bitbucket Link Required + Demo Video Required.**
- Prize pool $40,000, 16 winners, dibayar dalam GNOT (pool naik $20.000 → $40.000 pada 4 Des 2026 — sesuai `docs/SUBMISSION_CHECKLIST.md`).

| Field form | Isi |
|---|---|
| **Project name / Title** | Gnome Tavern — Quest Board |
| **Description** | On-chain tavern quest board on Gno.land: post a quest, escrow a bounty in ugnot, adventurers claim → submit proof → poster approves → bounty released. Full refund on cancel. Realm Gno terverifikasi (4/4 unit test + end-to-end di local chain: 6000ugnot paid out, escrow accounting exact), frontend live board, kode open source. |
| **GitHub link** | https://github.com/edwinibnu97/gnome-tavern-quest-board |
| **Demo video link** | ⏳ URL YouTube (Unlisted) dari `video/gnome-tavern-demo.mp4` — BELUM ADA, isi setelah upload (§5) |
| **Track / Tags** | Gno.land / Gno / Go / Smart Contracts / DeFi (pilih yang ditawarkan form) |
| **Testnet realm (info tambahan, kalau form ada kolom link/demo)** | https://latest.testnets.gno.land/r/g1knznxf5nsz3fh4j3fer0wq3vt8ul4h2uu7hw2q/tavern — HANYA AKTIF SETELAH DEPLOY (§2/§3); jangan cantumkan sebagai live sebelum deploy berhasil |
| **Team / submitter** | edwinibnu74@gmail.com |

**Catatan form:** label tombol persis (Submit/Join) dan field tambahan (mis. kolom "Live demo URL", "Track", "Team members") TIDAK bisa dibaca dari fetch teks — harus dikonfirmasi di halaman live saat submit. Tidak ada aturan suara/wajah sendiri di video yang ditemukan (AI voiceover dipakai; cek ulang teks form saat submit).

## 5. Upload video YouTube (MANUSIA / BROWSER)

- File persis: `video/gnome-tavern-demo.mp4` (61,75 dtk, 1080×1920, ~6,5 MiB) — path lokal: `~/workspace/hackathon-gnome-tavern/video/gnome-tavern-demo.mp4`
- Visibilitas: **Unlisted** (atau Public).
- Judul: `Gnome Tavern Quest Board — On-chain bounties on Gno.land | DoraHacks`
- Deskripsi (copy-paste):
  ```
  Gnome Tavern — Quest Board: an on-chain tavern notice-board on Gno.land.
  Post a quest, escrow a bounty in ugnot, adventurers claim it, submit proof,
  and the poster releases the bounty. Full refund on cancel.

  GitHub: https://github.com/edwinibnu97/gnome-tavern-quest-board
  Testnet realm: https://latest.testnets.gno.land/r/g1knznxf5nsz3fh4j3fer0wq3vt8ul4h2uu7hw2q/tavern
  Hackathon: https://dorahacks.io/hackathon/gnome-tavern
  ```
  (Hapus baris realm testnet dari deskripsi kalau deploy belum berhasil saat upload.)
- Setelah upload, salin URL YouTube → isi ke field Demo video di §4.

## 6. Urutan langkah browser/human (untuk main agent / user)

1. **Faucet** — §3 (browser, reCAPTCHA): alamat `g1knznxf5nsz3fh4j3fer0wq3vt8ul4h2uu7hw2q`, network Onyx.
2. **Deploy testnet** — butuh password kunci lokal `tavern-deploy2`. Opsi:
   a. Jalankan deploy dari terminal yang sama dengan sesi build 9 Des pagi (tempat kunci dibuat — password diketahui di sana), ATAU
   b. Buat kunci deployer baru + klaim faucet ke alamat baru + ubah `gnomod.toml`/realm path (butuh rebuild + update README/repo — jangan dilakukan mepet deadline tanpa koordinasi).
   Perintah deploy: lihat §2 (satu `gnokey-proxy maketx addpkg`). Sukses = `OK!` + `TX HASH` + baris `PKGPATH`.
3. **Verifikasi deploy** — buka https://latest.testnets.gno.land/r/g1knznxf5nsz3fh4j3fer0wq3vt8ul4h2uu7hw2q/tavern ; lalu smoke test PostQuest → ClaimQuest → SubmitProof → ApproveQuest (perintah di `docs/TESTNET_DEPLOY.md` langkah 4). Update README (hapus baris "⏳ Testnet deploy pending") + push ke GitHub bila deploy sukses.
4. **Upload video ke YouTube** — §5 (Unlisted), salin URL.
5. **Submit di DoraHacks** — login https://dorahacks.io/hackathon/gnome-tavern dengan **edwinibnu74@gmail.com**, isi form dengan §4 (tempel URL YouTube), submit sebelum **18 Des 2026 08:00 WIB**, screenshot halaman konfirmasi.
6. **(Opsional, kalau deploy tetap gagal)** — submit tetap jalan tanpa testnet: syarat resmi hanya GitHub + video. Cantumkan di deskripsi bahwa realm terverifikasi di local chain + link repo; JANGAN klaim realm testnet sudah live.

## 7. File & referensi lokal

- Proyek: `~/workspace/hackathon-gnome-tavern/` (README, `realm/tavern.gno`, `realm/tavern_test.gno`, `realm/gnomod.toml`, `frontend/index.html`, `video/gnome-tavern-demo.mp4`, `docs/TESTNET_DEPLOY.md`, `docs/SUBMISSION_CHECKLIST.md`)
- Binary gnokey ter-patch (proxy-aware): `~/workspace/gnokey-proxy`
- Repo: https://github.com/edwinibnu97/gnome-tavern-quest-board
- Aturan keras yang dipatuhi: email 97 PROTECTED tidak dipakai; free-only; tidak posting ke X; tidak ada seed/private key yang diminta/dipaste.
