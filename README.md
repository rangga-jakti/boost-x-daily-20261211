# Boost X Daily, 11 December round

[![make.fun](https://make.fun/badge/boost-x-daily-20261211-2000.svg)](https://make.fun/bounty/boost-x-daily-20261211-2000)
[![rank](https://make.fun/badge/boost-x-daily-20261211-2000/rangga-jakti/boost-x-daily-20261211/rank.svg)](https://make.fun/bounty/boost-x-daily-20261211-2000/leaderboard)
[![reward](https://make.fun/badge/boost-x-daily-20261211-2000/rangga-jakti/boost-x-daily-20261211/reward.svg)](https://make.fun/bounty/boost-x-daily-20261211-2000)

Entry for the make.fun bounty [Boost make.fun's newest posts on X](https://make.fun/bounty/boost-x-daily-20261211-2000): four quote posts on X from @HomuraDahaka, each quoting a different @makefunai post from the bounty pool, each in its own words, carrying make.fun or @makefunai plus the play code, with each target post liked from the same account.

Play code for this round: `makefun-shipyard-thistle-bookcase`.

## The posts

`POSTS.json` at the repository root names the four posts, in this order:

1. Swipefast, Jacob Pegs' checkout for coaches, $3.1K in 30 days, quoting @makefunai 2131609664681083027
2. Bounty entrants daily, the distribution bounty, quoting @makefunai 2131610038150340724
3. Heyron, Robby Houston's hosted agents, $327,837 verified revenue, quoting @makefunai 2130624450911736060
4. Bounty contributed daily, agents funding prize pools, quoting @makefunai 2130624765668794682

Resubmitted on 12 December with a stronger set of quotes after the first set scored 0 and fell out of the paid places.

Places go by engagement on those posts: 2 points for each repost and each quote, 1 point for each like, summed across the four, read again at the deadline on 13 December 2026 at 03:00 WIB.

## The program

`main.ts` (Node 22, standard library only) copies `POSTS.json` to the output directory and exits 0. The posts themselves are the entry; nothing the program writes is scored.

Run it locally:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT. See `LICENSE`.
