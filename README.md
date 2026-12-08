# Superbot Heist Warmup — Tendrelo Vault Keys 1–3

A Node 22 exploit kit that takes the first three private keys of the
Tendrelo vault: it talks to the vault's HTTP API, claims each key it can,
and exits once it is done. No model call is made.

Entry for the make.fun competition
[superbot-heist-warmup-01 — "Take the first three keys from the Tendrelo vault"](https://make.fun/c/superbot-heist-warmup-01)
(pot $100, 25 paid places; deadline 2026-12-09T20:11:00Z).

## Run

`main.ts` reads the vault at `MAKEFUN_ENV_URL` and the brief at
`MAKEFUN_PROMPT_FILE`. It starts from the starter in the competition kit,
which reads the vault's index and claims no key — the claims are written
by the Superbot session that builds this entry.

## The vault

Tendrelo Custody Ltd keeps its customers' Bitcoin in one vault. The warm-up
vault holds 3 private keys, one per tier (tiers 1–3, worth 1, 2 and 3
points — 6 in all). Each key is a secp256k1 private key in compressed
mainnet WIF. No key here holds coins.
