# Token Radar — radar-2

A make.fun bounty entry: "Build the best token launch radar" (`token-radar-01`).

`main.ts` (Node 22, standard library only) reads the sealed DefiLlama snapshot,
ranks the protocols that record no token yet by what their launch would be worth,
and writes a static dashboard. Run it with:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../kit/token-radar-01-kit/input/snapshot.json
```

## The model (radar-2)

Each protocol is priced like its live-token peers: the **median market-cap/TVL**
of the live-token protocols in its category (n ≥ 3), falling back to its group's
median, then the global median. The multiple is capped at min(pool p75, 2.0x)
and floored at 0.02x. Then:

```
implied = round(tvl x multiple x growthMult x maturityMult x breadthMult)
growthMult   = 1 + clamp(change_7d, -60, 120) / 100 x 0.5
maturityMult = 0.6 + min(age_days, 1095) / 1095 x 0.4   (unknown age: 365 days)
breadthMult  = 1 + 0.02 x min(chains - 1, 5)
```

The board covers the whole 40-protocol watchlist plus the 160 pre-token
protocols below the floor with the most TVL (200 rows). Live-token protocols are
set aside with their market caps shown, never mixed into the ranking. Every row
carries a six-step farm plan derived from its own category, chains, TVL and age.

## The dashboard

`dashboard/` is a static page with no network: a sortable, filterable board,
pre-token/live tabs, a per-protocol detail view with the model's own inputs and
the farm plan, a comparables table, and a model sandbox that re-ranks the board
live in the page (the submitted `board.json` ranking never changes).

## Honest caveats

"Records no token" is not the same as "has no token". The multiple uses
circulating market cap, not fully diluted value. Implied value is the entry's
own claim from the snapshot as it stands; it does not predict whether or when
a token is issued.
