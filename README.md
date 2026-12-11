# StatLines

Daily sports stat-deduction game: 3 sports × 5 stages, 3 strikes per stage (each miss unlocks a hint, the answer shows after a strikeout), win the day with 12/15.

## Play locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly from disk won't work, because browsers block `fetch()` on `file://` pages.

## Layout

| Path | What it is |
|---|---|
| `index.html`, `app.js` | The game (Tailwind via CDN, vanilla JS) |
| `puzzles/<date>.json` | One published day. Hints and the strikeout answer are obfuscated; the guess check is a fingerprint lock |
| `puzzles/index.json` | List of published dates; the app plays today's, or the latest earlier one |
| `players.json` | Autocomplete names (base list + every mined name, so answers don't stand out) |
| `pipeline/` | Content pipeline (Python 3.9+, standard library only) |
| `pipeline/data/pool.json` | Every candidate puzzle and its review status. **Commit this file**: it's your editorial history |
| `pipeline/data/base_players.json` | Hand-curated autocomplete names |
| `pipeline/.cache/` | Cached API responses (safe to delete) |

## How each day is picked (automatic)

A GitHub Actions job (`.github/workflows/daily.yml`) runs every morning at 07:00 UTC:

1. `python3 -m pipeline daily` refreshes current-season stats, applies the rules and publishes today's and tomorrow's puzzles.
2. It commits the new day to the repo and deploys the site to GitHub Pages.

Use "Run workflow" on the Actions tab to publish by hand.

**Rules** (all in `pipeline/rules.py`):

| Stage | Qualifies when |
|---|---|
| Single game (stages 1-2) | It clears a stat threshold. MLB hitters: 12+ total bases. MLB pitchers: 15+ K, a no-hitter, or a 10+ K Maddux (shutout under 100 pitches). NBA: 50+ pts, 40 with 15 reb or 12 ast, 30-15-15, 25-25 or 20 ast. NFL: 450 pass yds or 6 pass TD, 210 rush yds, 220 rec yds or 17 catches |
| Full season (stages 3-4) | A great year by the stat line alone (e.g. 26+ PPG, 50 HR, 1,500 rush yds), even for an obscure player |
| Wild card (stage 5) | Any of: postseason run, playoff single game, rookie season, career totals. The scheduler rotates the type |

Single games and wild cards (except career totals) skip truly obscure players: outside the top 700 NBA / 3,000 MLB / 1,000 NFL by career volume, with fewer than 2 standout lines in the pool. A player can't repeat in a sport within 14 days, and picks lean toward bigger performances.

### Running it by hand

```bash
python3 -m pipeline mine nba            # full history (also: mlb, nfl)
python3 -m pipeline select              # apply rules.py to every candidate
python3 -m pipeline status              # counts + days of runway
python3 -m pipeline schedule --days 7   # publish ahead (the daily job does 2 days)
python3 -m pipeline review --sport nba  # optional: hand-review; your decisions override the rules
```

The daily job commits to `main`, so run `git pull` before using the pipeline locally.

## How answers stay hidden

- **Puzzle files** never contain a readable answer. Each stage stores a slow PBKDF2 fingerprint of every accepted name, and the browser checks a guess against it. A correct guess also unlocks the date/team line. Peeking means hashing all ~26,000 autocomplete names per stage: this stops casual cheating, not a determined attacker.
- **Struck-out answers** show right after the 3rd strike on a stage. Each stage carries its answer in a lightly obfuscated `out` field for this, so someone digging through dev tools can decode it; the fingerprint lock only matters for casual peeking. Each day's file also lists the previous day's answers under "Yesterday's answers".
- **The candidate pool** is in the repo only as `pipeline/data/pool.json.enc`. The key lives in `pipeline/data/.pool_key` (gitignored, on your Mac) and in the `STATLINES_POOL_KEY` Actions secret. Keep a backup of the key: without it the pool can't be decrypted.

## Data sources

| Sport | Source | Notes |
|---|---|---|
| NBA | ESPN's public JSON API (`site.web.api.espn.com`) | Undocumented. stats.nba.com blocks scripted requests |
| MLB | MLB Stats API (`statsapi.mlb.com`) | Official, free. Its terms allow individual, non-commercial use |
| NFL | [nflverse](https://github.com/nflverse/nflverse-data) weekly player stats | Open data, 1999+ only |

If StatLines ever makes money, switch to a licensed feed (e.g. Sportradar) before launch.

## Known limits

- NFL data starts in 1999, so pre-1999 legends (Rice's prime, Sanders, Marino) only appear in hand-written puzzles. NBA and NFL career totals only cover players who debuted in 1999 or later, so every career shown is complete. MLB careers cover all eras.
- MLB single games are only searched for each season's top hitters/strikeout pitchers, so a random journeyman's no-hitter will be missed.
- The answer obfuscation stops casual peeking, not a determined cheater; real protection needs a server that checks guesses.
