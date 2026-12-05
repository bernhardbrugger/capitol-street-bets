# Capitol Street Bets

The only league where everyone files late.

### 🏛 [**Open the live scoreboard →**](https://bernhardbrugger.github.io/capitol-street-bets/)

## Current standings

<!-- LEADERBOARD:START -->
**Top 10, last 12 months** (as of 2026-12-05)

| # | | Member | Seat | Return | Alpha vs S&P | Copycat | Trades |
|---:|:---:|---|---|---:|---:|---:|---:|
| 1 | ▬ | [Michael Guest](https://bernhardbrugger.github.io/capitol-street-bets/#/member/G000591) | R-MS · H | +39.1% | **+32.9%** | +39.1% | 7 |
| 2 | ▲1 | [Robert E. Latta](https://bernhardbrugger.github.io/capitol-street-bets/#/member/L000566) | R-OH · H | +29.4% | **+27.0%** | +29.0% | 5 |
| 3 | ▼1 | [Nancy Pelosi](https://bernhardbrugger.github.io/capitol-street-bets/#/member/P000197) | D-CA · H | +25.3% | **+21.6%** | +25.1% | 16 |
| 4 | ▬ | [Ed Case](https://bernhardbrugger.github.io/capitol-street-bets/#/member/C001055) | D-HI · H | +22.9% | **+19.0%** | +28.6% | 3 |
| 5 | ▬ | [Kevin Hern](https://bernhardbrugger.github.io/capitol-street-bets/#/member/H001082) | R-OK · S | +15.3% | **+12.9%** | +23.9% | 162 |
| 6 | ▲5 | [Lloyd Doggett](https://bernhardbrugger.github.io/capitol-street-bets/#/member/D000399) | D-TX · H | +15.3% | **+11.3%** | +14.8% | 23 |
| 7 | ▬ | [Julia Letlow](https://bernhardbrugger.github.io/capitol-street-bets/#/member/L000595) | R-LA · H | +16.2% | **+11.1%** | +8.6% | 44 |
| 8 | ▲1 | [Dan Newhouse](https://bernhardbrugger.github.io/capitol-street-bets/#/member/N000189) | R-WA · H | +13.9% | **+10.8%** | +14.3% | 48 |
| 9 | ▲1 | [John W. Hickenlooper](https://bernhardbrugger.github.io/capitol-street-bets/#/member/H000273) | D-CO · S | +16.7% | **+10.8%** | +14.7% | 7 |
| 10 | ▼4 | [John Fetterman](https://bernhardbrugger.github.io/capitol-street-bets/#/member/F000479) | D-PA · S | +23.5% | **+10.3%** | +17.7% | 8 |

**Most traded stocks, last 12 months**

| # | Ticker | Trades | Members | Buys / sells | Est. volume | Move |
|---:|---|---:|---:|---:|---:|---:|
| 1 | [**MSFT**](https://bernhardbrugger.github.io/capitol-street-bets/#/stocks?s=MSFT) | 65 | 25 | 37 / 28 | ~$1.5M | -6.9% |
| 2 | [**NVDA**](https://bernhardbrugger.github.io/capitol-street-bets/#/stocks?s=NVDA) | 48 | 18 | 20 / 28 | ~$4.5M | -23.9% |
| 3 | [**AAPL**](https://bernhardbrugger.github.io/capitol-street-bets/#/stocks?s=AAPL) | 43 | 24 | 17 / 26 | ~$31.7M | +24.1% |
| 4 | [**HD**](https://bernhardbrugger.github.io/capitol-street-bets/#/stocks?s=HD) | 38 | 14 | 17 / 21 | ~$634K | +0.6% |
| 5 | [**GOOGL**](https://bernhardbrugger.github.io/capitol-street-bets/#/stocks?s=GOOGL) | 33 | 13 | 15 / 18 | ~$4.8M | -11.2% |

Members loaded so far: **539 of 539** seated. Updated 2026-12-05. [Full board →](https://bernhardbrugger.github.io/capitol-street-bets/)
<!-- LEADERBOARD:END -->

A scoreboard of how members of Congress do with their **publicly disclosed** stock trades: rank arrows, badges, a daily ticker tape, and a head-to-head for anyone deciding who they would rather copy. The tone stays on the numbers. Party is a label on the card, not a punchline.

![Capitol Street Bets league table (fictional sample data)](docs/demo.gif)

The repo ships with a **fictional sample league** so the site works before any API key is set. Those names and prices are made up. A real ingestion replaces `web/public/data`.

## What you are looking at

- **Their returns** mark a position from the transaction date.
- **Copycat returns** start on the disclosure date, which is the first day someone outside the filing could have known.
- **Alpha vs S&P** uses SPY over those exact same dates.
- Position size is the **midpoint** of the disclosed dollar range.

The long version is [METHODOLOGY.md](METHODOLOGY.md), and the same note is linked from the site.

**For entertainment. Based on public disclosures via Alpha Vantage. Amounts are estimated from disclosed ranges. Not financial advice.**

**Data: Alpha Vantage.**

Live site: **https://bernhardbrugger.github.io/capitol-street-bets/**

## How it is built

A Python job talks to Alpha Vantage, keeps a SQLite cache, and writes static JSON. The site is a Vite app with no runtime server: it only reads those files. That keeps GitHub Pages enough.

Vite, rather than a server framework, because the page is a scoreboard over one JSON blob. Hash routes cover the member card and the head-to-head. There is nothing to host but the files.

## Run it locally

```bash
pip install -e ".[dev]"   # pytest, plus tzdata on Windows
python -m pytest
cd web && npm install && npm run dev
```

The dev server prints a local URL and shows the board in `web/public/data`: the live data the daily job last committed.

To work on the fictional sample league instead (it overwrites those files, so don't commit them; `git checkout web/public/data && git clean -fd web/public/data` brings the live board back):

```bash
PYTHONPATH=src python -m capitol_street_bets sample
```

## Use a real Alpha Vantage key

```bash
cp .env.example .env
# set ALPHAVANTAGE_API_KEY
PYTHONPATH=src python -m capitol_street_bets run
```

The key is read from the environment and is not written into the repo, the logs, or the JSON.

`docs/av-fields.md` lists the response fields this job actually saw, including the fact that the demo trade payload has no `source_url`. When a row does include one, it is kept and linked. Otherwise the member card points at the House Clerk or Senate EFD search.

### Rate limits and the rotation

Checked against Alpha Vantage's current plan page and the demo metadata call:

| Plan | Requests | Daily cap |
| --- | --- | --- |
| Free | 25 per day. Throttle notes also cite 5 per minute. | 25 |
| Premium | 75, 150, 300, 600, or 1200 per minute | none |

Defaults in `.env.example` match the free plan: `AV_REQUESTS_PER_MINUTE=5`, `AV_REQUESTS_PER_DAY=25`. Set `AV_REQUESTS_PER_DAY=0` and your plan's per-minute number for premium. If a response states a frequency ("5 calls per minute and 25 calls per day"), those numbers are stored and used from then on.

The demo roster on 2026-11-06 had **1,146** people, **537** of them seated (439 House, 98 Senate). A full daily pass is one metadata call, one trade call per member, and one price call per ticker that does not already have the latest weekday. Price history is never re-downloaded while that bar is cached. Member payloads with an unchanged hash are not rewritten. A run that hits the daily cap stops cleanly and continues next time with whoever is stalest.

**Prices from Massive (optional, recommended).** Add a free [Massive](https://massive.com) (formerly Polygon.io) key as the `MASSIVE_API_KEY` repository secret. Then every ticker gets two years of split-adjusted daily closes in one call each (once), and one grouped call per day keeps all of them current. Alpha Vantage then spends its whole daily budget on member filings. The first run with the key takes up to about an hour because of the 5 calls/minute limit; later runs take minutes.

**Who gets fetched first.** A handful of `CONGRESS_TRADES?symbol=` calls (NVDA, MSFT, AAPL, … set by `AV_DISCOVERY_SYMBOLS`, at most four a run, refreshed monthly) show which members actually trade. Those members are pulled first, busiest first. Members with trades are refreshed every 3 days; members whose pull came back empty only every 60 days. Discovery is only a queue hint: every member's record still comes from their own full pull. Prices go to tickers from stock trades only, most-traded first.

While nobody is ranked yet, the site and this README show a preseason view: load progress and the latest disclosures, which need no prices.

On a 25-request day the split is about **1** metadata call (when the roster is older than 7 days), **8** price calls, and **16** member calls. At that pace:

- Seated members each get a turn about every **34** daily runs (537 / 16), roughly five weeks for a full seated pass, then the stalest ones start again. Weekend runs spend nothing on prices, so they go almost entirely to members.
- A planning guess of **1,500** distinct tickers (not measured until a real ingest) would take about **190** trading days to touch once at 8 prices a day. The free plan cannot keep a full book marked to the latest close. Windows are limited to the sessions actually cached. `outputsize=compact` starts with about 100 sessions and then grows by the new days you merge in. `outputsize=full` and `TIME_SERIES_DAILY_ADJUSTED` are premium. Raw closes are not split-adjusted.

On the cheapest premium plan (75/minute, no daily cap) a seated pass plus 1,500 tickers is about **2,040** requests, roughly **half an hour**. Set:

```bash
AV_REQUESTS_PER_MINUTE=75
AV_REQUESTS_PER_DAY=0
AV_PRICE_FUNCTION=TIME_SERIES_DAILY_ADJUSTED
AV_OUTPUTSIZE=full
```

If adjusted prices are rejected, the job switches to `TIME_SERIES_DAILY` and records that.

## Tests

```bash
python -m pytest
cd web && npx playwright install chromium && npm run test:e2e
```

Unit tests cover FIFO returns, the SPY comparison, rank arrows, streaks, every ticker-tape template, a banned-word scan, and a mocked ingestion that hits a rate limit, resumes the next day, and does not re-download a fresh price.

## Docker

```bash
docker compose up --build
```

The scoreboard is on port **8088**. To refresh from Alpha Vantage into `web/public/data`:

```bash
docker compose --profile refresh run --rm refresh
```

## GitHub Actions

- `.github/workflows/test.yml` runs pytest and Playwright on push.
- `.github/workflows/daily.yml` does the refresh and the deploy:
  - **Once a day** (05:17 UTC) or on a manual *Run workflow*, it restores the SQLite cache, ingests what the Alpha Vantage plan allows with the `ALPHAVANTAGE_API_KEY` repository secret, scores, writes the top 10 into the *Current standings* block of this README, commits any change and deploys `web/dist` to GitHub Pages.
  - On a **push to `main`** that touches `web/`, `src/` or the workflow, it only rebuilds and redeploys the site from the JSON already in the repo. No API calls.

The API key lives only in the repository secret. It is never printed, never written to the cache, the JSON, the README or the built site, and the browser never talks to Alpha Vantage: the page only reads static JSON.

Pages setup (already done for this repo): Settings → Pages → Source: **GitHub Actions**. The base path is taken from the repo name, so a rename or fork just works.

Until the secret exists, the daily job leaves the sample JSON in place and still deploys the site.

Regenerate the standings block locally:

```bash
PYTHONPATH=src python -m capitol_street_bets readme
```
