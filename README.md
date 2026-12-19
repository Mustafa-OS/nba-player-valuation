# NBA Player Valuation

A model that rates every NBA player on production, age and fitness. Every assumption is a slider, so you can change it and watch the ranking move.

Python · pandas · NumPy · Streamlit · Plotly · `nba_api` · The pricing engine behind [Agora](https://github.com/Mustafa-OS/agora-mvp)

![Dashboard: rankings table and top-by-value chart](docs/img/dashboard.png)

## What it does

- The whole model is one formula, `VALUE = STATS × AGE × AVAILABILITY`, and every weight and curve in it is a control you can change.
- Each stat is compared with players in the same position, so a centre's assists are measured against other centres.
- Value drops after a player's prime unless they're still producing at an elite level, so it follows what a player is doing now rather than their name.
- Missed games lower a player's value, but only gently (a square root), because per-game stats already leave out the games they missed.
- It runs straight away on 38 real players, or can pull live stats for the whole league from stats.nba.com.

## How it works

```
VALUE = STATS_SCORE × AGE_FACTOR × AVAIL_FACTOR      ("asset" view: worth going forward)
VALUE = STATS_SCORE × AVAIL_FACTOR                   ("win-now" view: how good right now)
```

- It multiplies rather than adds on purpose: production you can't count on, because the player is injured or past their prime, shouldn't earn partial credit.
- Stats score: each stat is z-scored within its position group, blended 25% with the league-wide z-score, then mapped to 0–100 (50 = league average). Unlike a percentile rank, this keeps the gaps between players.
- Age factor: full value at the prime age (default 28), then exponential decline, which is slowed for players whose current production is elite.
- Availability factor: `(games played / season length) ^ 0.5`.
- `valuation.py` is the scoring engine, with no UI dependency; `app.py` is the Streamlit dashboard; `fetch_data.py` pulls live stats through `nba_api`.

## Example output

| RANK | PLAYER | POS | AGE | STATS_SCORE | AGE_FACTOR | AVAIL_FACTOR | VALUE |
|---|---|---|---|---|---|---|---|
| 1 | Shai Gilgeous-Alexander | PG | 26 | 81.6 | 1.04 | 0.96 | **81.7** |
| 2 | Nikola Jokic | C | 29 | 92.7 | 0.95 | 0.92 | **81.4** |
| 3 | Jayson Tatum | SF | 27 | 65.0 | 1.02 | 0.94 | **62.2** |
| 4 | Anthony Edwards | SG | 23 | 56.7 | 1.10 | 0.98 | **61.2** |
| 5 | Giannis Antetokounmpo | PF | 30 | 74.4 | 0.89 | 0.90 | **59.7** |

Jokic has the best stat line by a distance (92.7), but Gilgeous-Alexander edges ahead on asset value because he's younger. Switch to win-now and Jokic goes first (85.6 vs 78.5). Embiid's 19-game season drops his availability factor to 0.48 and puts him last.

More on each factor, the default weights, the architecture and two more screenshots in [docs/DETAILS.md](docs/DETAILS.md).

## Run it

```bash
pip install -r requirements.txt
streamlit run app.py
```

Opens at `http://localhost:8501` and runs immediately on the bundled sample. For accurate live numbers:

```bash
python fetch_data.py --season 2024-25 --min-gp 15
```

Note: stats.nba.com sometimes rate-limits or blocks datacentre IPs, so run the fetcher from a home connection and re-run if a call times out (results are only written on success).

## About

Personal project, summer 2026. It's the standalone valuation engine behind [Agora](https://github.com/Mustafa-OS/agora-mvp), a fan-trading platform where athlete prices move on news like draft declarations, injuries and contracts.

---

<sub>Built by <b>Mustafa Suleman</b>, MEng Design Engineering, Imperial College London · <a href="https://github.com/Mustafa-OS">More projects</a> · <a href="https://www.linkedin.com/in/mustafaosuleman/">LinkedIn</a></sub>
