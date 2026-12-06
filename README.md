# Football Scout Index

**Can you predict who will do well next season in Serie A and the Premier League, better than just
looking at last season's numbers?**

In the Premier League, yes. In Serie A, not yet, and the site says so.

**[Open the site](https://raffaeleciccone-analyst.github.io/football-scout-index/)** (Italian and English)

## The question

A scout looking at a player usually starts from last season: non-penalty goals + expected assists (xA) per 90
minutes. That is the **simple statistic**, and it is hard to beat. This project builds a forecast for next season
and tests it against that statistic. The rule is strict: **a forecast is shown only where it beat the simple
statistic on seasons it had never seen.** Where it did not, the site shows the simple statistic instead.

## The results

Rolling-window test: every season is predicted by a model trained only on the seasons before it.
The number is a rank correlation (Spearman, 0 = random order, 1 = perfect order).

| | Forecast | Simple statistic | Verdict |
|---|---|---|---|
| Premier League (3 test seasons, 635 players) | 0.82 | 0.77 | **beats it**: the forecast is shown |
| Serie A (2 test seasons, 429 players) | 0.75 | 0.74 | **not enough**: the site shows the simple statistic |
| Young players with few minutes, Serie A (77 players) | 0.74 | 0.62 | **beats it**: the list is shown |
| Young players with few minutes, Premier League (88 players) | 0.65 | 0.63 | **not enough**: the list is not shown |

"Beats it" means the 90% bootstrap interval of the difference is entirely above zero.
Every forecast also has a range: it promises 80%, and 77% (Premier) and 81% (Serie A) of players
end up inside it.

## What I learned

- **Where the gain comes from.** The forecast is almost entirely xG + xA, pulled towards the role average for
  players with few minutes. xG are more stable than goals, and a small sample deserves less trust. Age,
  minutes and role add very little.
- **My old index did not predict.** The previous version of this project had a "Pro" index meant to predict.
  Measured properly, it ranked next season's players worse than the simple statistic (Premier 0.33 vs a forecast
  of 0.80 on the same players). It was replaced, and the site tells that story.
- **What I tried and threw away:** results against the top teams and home/away splits, injuries
  (0.817 with them, 0.818 without), and a forecast of build-up play (it did not beat its own simple statistic).
  None of them is used, and the method page says so.

## What is on the site

- **TPI**: who is doing well *this season*, compared only with players in the same role. It describes, it does
  not predict.
- **The forecast** for 2026-27, with its range and the reasons that move it most.
- **Young players to follow**: the highest forecasts among players up to 25 with 450 to 1,499 minutes
  (Serie A only, where it passed the test).
- **The method page**, with every test above.
- **"Ask the data"**: a chat that answers only with the site's numbers. Every number in an answer is checked
  against the data (30 out of 30 test questions passed).

## Status

The data source, Understat, has been in maintenance since 5 November 2026, so the site's data stops at
**29 October 2026**. The forecasts do not depend on it: they are tested on past seasons. When Understat is back,
the site updates after every matchday, and it does not publish if a data check fails.

## How it was built

Spec first: [SPEC.md](SPEC.md) says what the program must do and how each rule is checked, and
[PIANO.md](PIANO.md) says how. Every rule has its own test (`tests/`, 72 tests).

```
python -m pytest            # all the tests
python -m fsi.sito          # build the site into uscita/
```

| Part | What it does |
|---|---|
| `fsi/tpi.py` | The TPI, role by role |
| `fsi/previsione.py` | The forecast, its range, its reasons, the rolling-window test |
| `fsi/controlli.py` | Data checks (missing matches, impossible minutes, duplicates…) |
| `fsi/sito.py`, `sito/` | The static site, in Italian and English |
| `fsi/pubblica.py` | Updates after each matchday; never publishes if a check fails |
| `worker/` | "Ask the data", on a Cloudflare Worker |

**Tools:** Python (pandas, scikit-learn), SQLite, Jinja2, HTML/CSS/JavaScript, Cloudflare Workers.
**Data:** Understat (matches), Transfermarkt (injuries and age).

I use AI as a tool to write code; the question, the method and the checking of the numbers are mine.
