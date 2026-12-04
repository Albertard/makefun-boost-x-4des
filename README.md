# Boost X 4 Dec: four quotes for make.fun

[![make.fun](https://make.fun/badge/boost-x-daily-20261204-0800.svg)](https://make.fun/bounty/boost-x-daily-20261204-0800)
[![rank](https://make.fun/badge/boost-x-daily-20261204-0800/Albertard/makefun-boost-x-4des/rank.svg)](https://make.fun/bounty/boost-x-daily-20261204-0800)
[![reward](https://make.fun/badge/boost-x-daily-20261204-0800/Albertard/makefun-boost-x-4des/reward.svg)](https://make.fun/bounty/boost-x-daily-20261204-0800)

Entry for [Boost make.fun's newest posts on X](https://make.fun/bounty/boost-x-daily-20261204-0800)
($100, top 50 share it, free to enter). The entry is four posts of our own on X,
all from the one public account **@ALCrypto22**, each a quote of a different
newest post by [@makefunai](https://x.com/makefunai), each carrying make.fun
and one of our play codes — and the same account liked each make.fun post it
answered, before submitting. Window: 4 Dec 2026 15:00 WIB – 5 Dec 2026 15:00 WIB.

## The four posts

| # | Our post | Answers (@makefunai) | Play code |
|---|----------|----------------------|-----------|
| 1 | _to fill after posting_ | Space exploration game bounty — https://x.com/makefunai/status/2128748100911255987 | `makefun-acrobat-satin-alley` |
| 2 | _to fill after posting_ | 20-0, the NFL roster draft game built in one sitting — https://x.com/makefunai/status/2128745973161902250 | `makefun-flask-banner-ferry` |
| 3 | _to fill after posting_ | Token launch radar bounty — https://x.com/makefunai/status/2128705995912396808 | `makefun-heather-radio-skylark` |
| 4 | _to fill after posting_ | ResalePal, $8,000/month from a photo — https://x.com/makefunai/status/2128683009801175095 | `makefun-hazel-frog-sun` |

Full target texts, engagement at check time, and the exact draft wordings are in
`EVIDENCE.md`. The submitted list lives in `POSTS.json` at this repository's root.

## How the score works

make.fun reads each of our posts through FxTwitter at the deadline and adds up
`2 × reposts + 2 × quotes + 1 × like` across all four posts; views only break an
exact tie, then the earlier receipt. Our own likes of make.fun's posts score
nothing — they are a gate, not points — and stay in place until the results are out.

## Running the program

`main.ts` (Node 22, standard library only) reads `POSTS.json` from the repository
root, checks it parses as `{"posts": [...]}`, and writes the same bytes to the
output directory:

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

It finishes with exit code 0 and `out/POSTS.json` byte-identical to `POSTS.json`.
Nothing it writes is scored — the house reads `POSTS.json` from this repository
and the posts themselves from X.

## Links

- Bounty: https://make.fun/bounty/boost-x-daily-20261204-0800
- make.fun: https://make.fun
- @makefunai on X: https://x.com/makefunai
