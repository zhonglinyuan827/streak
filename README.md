<p align="center">
  <img src="logo-512.png" alt="Streak logo" width="120">
</p>

<h1 align="center">Streak</h1>

<p align="center"><strong>An on-chain habit streak tracker that lives entirely on Gno.land.</strong></p>

<p align="center">
  <a href="https://onyx.testnets.gno.land/r/g1hlch3c6amthkydsvlm84yk8vpzs2c7puc22wtk/streak">Live realm on gnoweb</a> ·
  <a href="https://raw.githubusercontent.com/zhonglinyuan827/streak/main/demo.mp4">Demo video (75 s)</a> ·
  <a href="https://dorahacks.io/build/52223">DoraHacks build page</a>
</p>

**Streak** is a tiny social game with no frontend, no server and no
database: a Gno.land realm tracks daily check-in streaks for every
user, and a public leaderboard is rendered straight from the chain.
The realm *is* the app, and gnoweb is its UI.

## Why it matters

Habit streaks work because the record is public and the run is at
stake — but in ordinary apps that record lives in someone else's
database, where it can be edited, lost, or switched off. Streak moves
the record on-chain: the streak rules are enforced by the realm
itself, every check-in is a real transaction, and the leaderboard
anyone sees is rendered from chain state, not from a server's say-so.
Miss a day and you lose the run — never the history.

## Facts

| | |
|---|---|
| Chain | Gno.land **Onyx** testnet (chain ID `onyx-1`) |
| Package | `gno.land/p/g1hlch3c6amthkydsvlm84yk8vpzs2c7puc22wtk/streakcalc` |
| Realm | `gno.land/r/g1hlch3c6amthkydsvlm84yk8vpzs2c7puc22wtk/streak` |
| Deployer | `g1hlch3c6amthkydsvlm84yk8vpzs2c7puc22wtk` |
| Tests | 17 passing (7 package + 10 realm), `gno` v1.8.0 |
| Status | Deployed and verified live on 2026-11-28 |

## How it works

Call `CheckIn` once a day. The realm derives the current day from the
block timestamp (UTC day index) and folds the check-in into your
record:

| Situation | Result |
|---|---|
| First ever check-in | current streak 1, best 1, total 1 |
| Same day again | no-op — checking in twice never inflates counters |
| The very next day | current streak +1, total +1 |
| A day (or more) missed | current streak restarts at 1, total +1 |

Your **best streak** and **lifetime check-in count** are kept forever,
even when the current streak resets.

## Pages (Render)

The realm renders markdown, so it is fully usable in gnoweb:

- **Realm root** — the leaderboard: top 10 users by best streak, then
  current streak, then total check-in days.
- **Realm path + `/<your address>`** — your personal streak page:
  current streak, best streak, total check-in days, last check-in day.

## Code layout

```
gnowork.toml            workspace marker (resolves the local import below)
p/streakcalc/           pure package: all streak arithmetic, no state
  streakcalc.gno        State, DayOf (unix -> day index), Apply (one check-in)
  streakcalc_test.gno   unit tests for every rule in the table above
r/streak/               the realm: storage + caller auth + clock + Render
  streak.gno            CheckIn, GetStats, TotalUsers, Render
  streak_test.gno       storage, multi-user, leaderboard and Render tests,
                        plus an end-to-end CheckIn test through a user realm
```

The split is deliberate: every rule lives in the stateless package
`gno.land/p/g1hlch3c6amthkydsvlm84yk8vpzs2c7puc22wtk/streakcalc`,
which is trivial to test, while the realm stays a thin shell — a
per-user map of `streakcalc.State`, the block timestamp, caller
authentication via the realm value (`cur.Previous()`, direct user
calls only), and markdown rendering.

## Running the tests

You need the `gno` CLI (v1.8.0) and a checkout of the gnolang/gno
source tree, which the test runner uses as its root directory:

```sh
export GNOROOT=/path/to/gnolang/gno   # v1.8.0 checkout
gno test ./p/streakcalc/... ./r/streak/...
```

Expected: `ok` for both packages (17 tests).

## Deployment (live)

Deployed on the Gno.land **Onyx** testnet (chain ID `onyx-1`) on
2026-11-28, from deployer address
`g1hlch3c6amthkydsvlm84yk8vpzs2c7puc22wtk`:

- Package: `gno.land/p/g1hlch3c6amthkydsvlm84yk8vpzs2c7puc22wtk/streakcalc`
  — tx `QuGN5GErse9Qm5yl5gCXpf8+NZ976hqNhLhU9vPZrjg=`, block 1465323
- Realm: `gno.land/r/g1hlch3c6amthkydsvlm84yk8vpzs2c7puc22wtk/streak`
  — tx `4D90Xg4JpJ9hCLvss8g9F4a2gNGojY0szOx2AdrkbfM=`, block 1465326
- First live `CheckIn` from the deployer:
  tx `HCyfM/E1+nNasYDACixs7LFa6TYgPPAVlintxFoi2d8=`, block 1465353 —
  `GetStats` reads back current 1 / longest 1 / total 1, and the
  leaderboard renders the deployer at #1.

To redeploy or interact, use `gnokey` against
`https://rpc.onyx.testnets.gno.land:443` with `-chainid onyx-1`.

## License

MIT — see [LICENSE](LICENSE). Built for the Gnome Tavern Hackathon on
DoraHacks (submission deadline Dec 18, 2026).
