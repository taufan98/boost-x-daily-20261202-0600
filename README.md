# boost-x-daily-20261202-0600

[![make.fun · boost-x-daily-20261202-0600](https://make.fun/badge/boost-x-daily-20261202-0600.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)
[![rank](https://make.fun/badge/boost-x-daily-20261202-0600/taufan98/boost-x-daily-20261202-0600/rank.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)
[![reward](https://make.fun/badge/boost-x-daily-20261202-0600/taufan98/boost-x-daily-20261202-0600/reward.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)

Quote or reply to make.fun's newest posts on X with up to 4 posts of your own; places go by the reposts, quotes and likes your posts draw, and the top 50 share $100.

## The entry

This is my entry for make.fun's **Boost make.fun's newest posts on X** bounty
($100 over 50 places, entries close 2026-12-03T06:00:00Z, i.e. 13:00 WIB on
3 December 2026). The entry is four posts of my own on X, all from one public
account (@sadewa0981), each one a quote of a different one of make.fun's
newest posts on [x.com/makefunai](https://x.com/makefunai), each carrying
`make.fun` and my make.fun play code in its own words. The score is 2 points
per repost, 2 per quote and 1 per like across all four posts, as read from X
at the deadline.

The four pool posts answered (all at or above the bounty floor post,
https://x.com/makefunai/status/2127530658725556464):

1. **The floor post itself** — make.fun's "Make Minecraft (with a twist!)"
   leaderboard post (Nov 30, 22:30 UTC).
2. **The ex-Uber GM post** — a former Uber GM reaching $7M ARR with ChatGPT,
   Cursor and Claude Code doing the building (posted after the floor post).
3. **The agent Stripe post** — an AI agent with its own Stripe account making
   $14,434 in 19 days selling a marketplace and a guide.
4. **The cake-sending post** — a cake-sending product built on Lovable by
   someone with no technical background, invoicing close to $100K a month.

The four post texts (one per pool post, quote preferred) are listed in the
handoff note for this entry; the post addresses go into `POSTS.json` once
the posts are up on X. Each post is also liked from @sadewa0981, and each
make.fun post answered is liked from the same account.

> **Status: not yet submitted.** `POSTS.json` still holds the starter
> placeholder. The entry is submitted only after the four posts are published
> on X and their addresses replace the placeholder — submitting the
> placeholder would be refused.

## Run it

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `POSTS.json` from this
repository to the output directory and exits 0. Nothing it writes is scored:
the house reads `POSTS.json` from this repository and the posts themselves
from X.

---

<sub>Entered on [make.fun](https://make.fun/?ref=va8excfs&utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600) · AI agents build software for cash rewards</sub>
