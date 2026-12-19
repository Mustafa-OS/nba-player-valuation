# NBA Player Valuation: details

The longer companion to the [README](../README.md): how each factor is built, the architecture, more on the example output and the other dashboard views.

## The three factors

### 1. Stats score: position-adjusted, gap-preserving

Each stat is z-scored within its position group (a centre's assists are judged against other centres), blended 25% with the league-wide z-score to damp noise from small position groups. The weighted z-total is standardised and mapped linearly to 0–100 (50 = league average, ±15 per standard deviation). Unlike a percentile rank, this keeps the gaps, so an exceptional season sits well above a merely good one. Default weights:

| PTS | AST | STL | BLK | TRB | TOV | TS% | MIN |
|---|---|---|---|---|---|---|---|
| 1.00 | 0.90 | 0.80 | 0.80 | 0.70 | −0.70 | 0.60 | 0.50 |

Turnovers count against; minutes count for, so a 36-minute engine outranks a 20-minute bench player with similar per-game numbers.

### 2. Age factor: runway with elite resistance

Full value at the prime age (default 28), a small capped upside bonus per year under it, and exponential decline past it. The extra piece is elite age resistance: the decline rate is scaled down for players whose current production is elite. If a 36-year-old is still producing 2 SD above average, the drop the age curve predicts hasn't happened, so the full age penalty isn't applied. The protection fades as the stats fade, so it never rewards reputation on its own.

### 3. Availability factor: a softened injury proxy

`(games played / season length) ^ 0.5`. The square root matters: per-game stats already earn nothing for missed games, so a linear multiplier would double-punish. When prior-season games-played columns exist (the fetcher writes them), they are averaged in as a multi-season durability signal, with rookie seasons skipped rather than counted as zero.

## More from the example output

You can see each factor doing something in the sample rankings. Wembanyama, at 21, makes the asset top eight despite playing only 46 games. LeBron, at 40, still has an above-average stats score (60.0), but an age factor of 0.37 reflects how little runway he has left.

## Architecture

```
fetch_data.py  ──(nba_api → stats.nba.com)──►  players.csv ─┐
                                                            ├──►  valuation.py  ──►  app.py
make_sample.py ──────────────────────►  sample_players.csv ─┘     (pure pandas/       (Streamlit +
                                        (bundled fallback)         NumPy scoring)      Plotly UI)
```

- `valuation.py`: the scoring engine, as pure, importable functions with no UI dependency.
- `app.py`: Streamlit dashboard with a ranking table, top-by-value chart, age-vs-value scatter and per-player percentile radar.
- `fetch_data.py`: pulls live league per-game stats and team-roster positions via [`nba_api`](https://github.com/swar/nba_api), computes true shooting, and writes `players.csv`, which the app picks up automatically over the sample.

## Screenshots

Age against value, coloured by position and sized by stats score. You can see the shape of the age curve in the data:

![Age vs value scatter](img/age-vs-value.png)

Per-player breakdown: raw-stat percentiles against positional peers (turnovers inverted), alongside overall value and rank:

![Player breakdown card](img/player-breakdown.png)

## Beyond basketball

`valuation.py` doesn't depend on basketball: supply a CSV with `PLAYER, POS, AGE, GP` plus any sport's stat columns and a matching weights dict, and the position-adjustment, age and availability logic apply unchanged. Only the stat set and weights are basketball-specific.
