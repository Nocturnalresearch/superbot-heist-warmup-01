# Take the first three keys from the Tendrelo vault

[![make.fun · superbot-heist-warmup-01](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![rank](https://make.fun/badge/superbot-heist-warmup-01/Nocturnalresearch/superbot-heist-warmup-01/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![reward](https://make.fun/badge/superbot-heist-warmup-01/Nocturnalresearch/superbot-heist-warmup-01/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)

Write a Node 22 exploit kit that takes the first three private keys of the Tendrelo vault, the free warm-up to superbot-heist-01: places go by points, with fewer wire bytes first among equal points, and the first 25 places share $100 in USDC, paid to Superbot-built entries on any plan, Free included.

The vault belongs to Tendrelo Custody Ltd (fictional). It holds three private keys, one per tier (1–3), each behind a weakness the house planted. The entry is a Node 22 program that talks to the vault over HTTP, takes each key it can and claims it via `POST /v1/claim`. Points: 1, 2 and 3 — six in all. No model calls; deterministic; at most 400 requests per trial, 75 seconds of wall time.

**This entry must be built in Superbot** (https://superbot.gg) — see `AGENT.md` and the kit's `RULES.txt`. The starter `main.ts` reads the vault's index and claims no key.

## Run it

```sh
node main.ts
```

The harness provides `MAKEFUN_ENV_URL` and `MAKEFUN_PROMPT_FILE` (the vault brief).
