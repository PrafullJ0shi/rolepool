<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/banner-light.svg">
    <img src="docs/banner-light.svg" alt="Rolepool: crypto hiring, swept daily from official job feeds. A small bar chart shows new roles per week by posting date." width="100%">
  </picture>
</p>

<h1 align="center">Rolepool: a crypto and web3 job board swept daily from official job feeds</h1>
<p align="center">Every open crypto role, every role type, swept once a day from the source. Engineering to legal, support to trading. Official ATS feeds and public job-board feeds, one schema, one formula layer, one static site.</p>

<p align="center">
  <a href="https://prafullj0shi.github.io/rolepool/"><img alt="Live site" src="https://img.shields.io/badge/live-site-B23A1E?style=flat-square&labelColor=111111"></a>
  <a href="#latest-sweep"><img alt="Sweep: daily, 03:17 UTC" src="https://img.shields.io/badge/sweep-daily%2003%3A17%20UTC-4A4A45?style=flat-square&labelColor=111111"></a>
  <a href="#sources"><img alt="Sources: 199 company boards and 5 job boards" src="https://img.shields.io/badge/sources-199%20boards%20%2B%205%20feeds-4A4A45?style=flat-square&labelColor=111111"></a>
  <a href="tests"><img alt="Tests: 103, no network" src="https://img.shields.io/badge/tests-103%2C%20no%20network-4A4A45?style=flat-square&labelColor=111111"></a>
  <a href="LICENSE"><img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-4A4A45?style=flat-square&labelColor=111111"></a>
</p>

<p align="center">
  <a href="https://prafullj0shi.github.io/rolepool/"><b>Open the board</b></a> ·
  <a href="#formulas">Formulas</a> ·
  <a href="#pipeline">Pipeline</a> ·
  <a href="#feeds-and-alerts">Feeds and alerts</a> ·
  <a href="DESIGN.md">Design</a>
</p>

<p align="center">
  <img src="docs/screenshot-board-light.png" alt="The Board view: a figures strip, the list of new roles, filters for family, level, workplace, region, country, salary and source, and the table of open roles with margin notes and facet bars." width="100%">
</p>

## What it is

A daily sweep of crypto and web3 hiring, worldwide and across every role family. It reads each company's own applicant tracking system through the public job-board API that system publishes, adds crypto job boards and remote boards that offer an RSS feed or API, merges duplicates, and keeps a history so it can say who is hiring and who has gone quiet.

- **Board.** Every open role with filters for role family, level, workplace, region, country, published salary (USD a year) and source. New roles carry an accent mark; likely-stale roles can be hidden.
- **Trends.** Each company's Hiring Momentum score, state (hiring, steady, cooling, frozen, check board), open-role count, opens and closes over 7 and 30 days, and a sparkline of weekly opens.
- **Feeds and alerts.** Atom feeds for all roles, each family, each region, remote roles, roles with a salary and company state changes; GitHub issue alerts; a saved filter in the browser.
- **Method.** Every formula on the site, written out, with its limits.

> [!NOTE]
> "First seen" is not "posted". The sweep only knows a role's real start date when the employer's system sends one (Greenhouse, Lever, Ashby, Workable, SmartRecruiters and Recruitee all do). Salary appears only when the employer or board published it.

## Latest sweep

Real run on 25 Nov 2026, 18:16 UTC (baseline plus one follow-up sweep):

| Figure | Value |
| :--- | ---: |
| Open roles after de-duplication | 3,451 |
| From company boards / from job boards | 3,171 / 280 |
| Employers | 316 |
| Company boards read / failed | 199 / 0 (34 read but empty) |
| Roles with a published salary | 942 (27%) |
| Roles with an employer posting date | 3,412 (99%) |
| Duplicates merged | 157 exact on company boards, 160 job-board items folded into the company's own posting |
| Run time | about 70 s, 227 requests |

Role families: Engineering 867, Sales & BD 392, Legal & Compliance 378, Product 336, Marketing 268, Data & Research 244, Security 196, Finance 170, Operations 137, Customer Support 88, Design 83, Trading & Investment 82, People & Recruiting 67, Community & Content 34, Other 108.

Workplace: on-site 1,578, remote 1,441, hybrid 423. Regions: North America 1,347, Asia-Pacific 1,058, Europe 878, Middle East & Africa 332, Latin America 208, Global (remote, no place) 158.

## Sources

**Company boards** (`data/companies.yml`, 199 live boards). 147 board tokens come from the public company list of [crypto-jobs-fyi/crawler](https://github.com/crypto-jobs-fyi/crawler); 44 more were found by `scripts/discover.py`, which probed about 500 extra crypto firms on each ATS and kept a board only when at least a quarter of its postings read as crypto; 8 were added by hand after review (`scripts/manual_boards.yml`). Mixed companies (Robinhood, Block, Stripe, Jump Trading, a16z, Hut 8, Swissquote, NinjaTrader) carry `filter: crypto`, so only their crypto postings count.

| ATS | Public API | Boards | Roles |
| :--- | :--- | ---: | ---: |
| Greenhouse | `boards-api.greenhouse.io/v1/boards/{token}/jobs?content=true` | 63 | 1,669 |
| Ashby | `api.ashbyhq.com/posting-api/job-board/{org}?includeCompensation=true` | 90 | 832 |
| Lever (US and EU) | `api.lever.co/v0/postings/{company}?mode=json` | 34 | 419 |
| Recruitee | `{company}.recruitee.com/api/offers/` | 2 | 202 |
| Workable | `apply.workable.com/api/v1/widget/accounts/{account}` | 9 | 49 |
| SmartRecruiters | `api.smartrecruiters.com/v1/companies/{id}/postings` | 1 | 0 after crypto filter |

**Job boards and hiring feeds** (`app/sources/boards.py`). Terms checked against each site's robots.txt and API notes on 25 Nov 2026.

| Board | Feed | Read | Kept as crypto | New after merge | Terms followed |
| :--- | :--- | ---: | ---: | ---: | :--- |
| Cryptocurrency Jobs | RSS `cryptocurrencyjobs.co/index.xml` | 42 | 42 | 23 | public feed, link back |
| CryptoJobsList | RSS `api.cryptojobslist.com/jobs.rss` | 100 | 100 | 39 | public feed, link back |
| Himalayas | API `himalayas.app/jobs/api/search` | 309 | 289 | 211 | public API, link back, few pages per query |
| Remote OK | API `remoteok.com/api?tags=crypto` | 7 | 6 | 4 | link back and name Remote OK |
| Remotive | API `remotive.com/api/remote-jobs?search=crypto` | 16 | 3 | 3 | at most 4 calls a day, link back, name Remotive |

Recruiting firms show up through these boards (for example King Deux Search, Tokalent, Nextweb Talent on Himalayas). Twelve crypto recruiters were probed for their own public boards; none had one with crypto postings.

**Not used**, by design: LinkedIn, Indeed, Glassdoor, Wellfound and any site whose terms forbid automated collection; web3.career and other boards that need an API key; HTML scraping of careers pages.

**Politeness.** One User-Agent that names the project, at most 2 requests a second per host, retries with back-off on 429 and 5xx (honouring `Retry-After`), an ETag / `If-Modified-Since` cache, and one sweep a day.

## Pipeline

```mermaid
flowchart LR
  Y[data/companies.yml<br/>199 boards] --> A[ATS adapters<br/>Greenhouse · Lever · Ashby<br/>Workable · SmartRecruiters · Recruitee]
  B[Board feeds<br/>RSS and public APIs] --> G[crypto relevance gate]
  A --> N[normalise<br/>salary · workplace · place<br/>level · family]
  G --> N
  N --> D[de-duplicate<br/>identity key, board → ATS merge]
  D --> T[diff vs data/state.json<br/>opened · closed · reposted]
  T --> S[scores<br/>momentum · state · freshness · ghost]
  S --> J[data/*.json<br/>site/data/*.json]
  S --> F[site/feed/*.xml]
  J --> P[GitHub Pages]
  F --> P
  T --> I[GitHub issue alerts]
```

One entry point (`python -m app.sweep`), run by `.github/workflows/sweep.yml` at 03:17 UTC every day. The workflow runs the tests, sweeps, commits `data/`, `site/data/` and `site/feed/`, posts alert digests and deploys `site/` to Pages.

## Formulas

All thresholds live in `app/config.py`; every formula has tests in `tests/test_scoring.py`, `tests/test_dedupe.py` and `tests/test_detect.py`.

### 1. Canonical job and identity key (`app/dedupe.py`)

```text
url'     = https + lower(host) + path without trailing "/", minus utm_*, gh_src, ref, source, lever-source, fbclid, gclid
key      = sha1( company~ | title~ | place )[0:16]
company~ = lower(name) − legal suffix (Inc, Ltd, GmbH, AG …) − TLD (.com, .io, .xyz …), letters and digits only
title~   = lower(title) − (bracketed text) − {remote, hybrid, full-time, contract …}
           with sr→senior, jr→junior, eng→engineer, &→and
place    = sorted country codes (max 3) | "remote" | "any"
```

Exact key matches collapse. A job-board item is folded into a company's own posting when the company names match after also dropping words such as *Labs*, *Foundation* or *Network*, and the normalised titles are equal or have token Jaccard ≥ 0.85. The company posting wins; the board goes to `also_on`.

### 2. Detection (`app/detect.py`, `app/geo.py`)

- **Salary.** Structured fields first (Ashby compensation, Lever `salaryRange`, Recruitee, Remote OK, Himalayas); else the first currency-marked range in the listed salary text or the description (`$120,000 – $150,000`, `€80k–100k`, `CHF 120'000`, `12–18 LPA`, `₹25,00,000`). Period from nearby words; annualised with hour × 2080, day × 260, week × 52, month × 12; converted to USD at the ECB reference rate of the sweep day (Frankfurter API, no key); dropped outside 8k–1.5M USD.
- **Workplace.** The ATS field when present; otherwise *hybrid*, *remote / anywhere / worldwide / distributed* or *on-site* in title or location; a named place without those words is on-site; nothing at all is unknown.
- **Country and region.** Countries, US states and about 220 cities map to ISO codes and then to North America, Latin America, Europe, Middle East & Africa or Asia-Pacific; EMEA, APAC, LATAM and similar add regions; remote with no place is Global.
- **Level.** Title rules in order: Intern, Executive, Director, Staff+, Manager, Senior, Entry, Mid (no marker reads as Mid).
- **Role family.** Fifteen families from ordered title rules (security before engineering, design before product, sales engineer before engineer), then the department name, else Other.
- **Crypto relevance** (general boards and mixed companies only). Distinct strong terms (blockchain, stablecoin, DeFi, on-chain, Solidity …) score 1, weak ones (wallet, token, protocol …) 0.5; keep at ≥ 2.

### 3. Opened, closed, reposted (`app/tracking.py`)

```text
opened     key present now and absent (or closed) in state
closed     key open in state, absent now, AND its source fetched without error this sweep
repost     a key reopens within 90 days of closing → reposts + 1
opened_at  ATS posting date if sent, else first-seen time; unknown for roles already open at a board's first sweep
```

A board that fails never produces closes; its roles stay open and the company shows CHECK-BOARD.

### 4. Hiring Momentum, H (`app/scoring.py`)

```text
r_d   = (O_d − C_d) / max(N_{d−1}, 5)                         daily net-open rate
M     = Σ_{a=0..29} w_a · r_{t−a} / Σ w_a,  w_a = 2^(−a/7)       30-day decayed mean, 7-day half-life
x     = asinh(M / 0.01)                                        tames the long right tail
z_own = (x − mean(x_hist)) / (sd(x_hist) + 0.05)               against the company's own past
z_xs  = (x − median(x_all)) / max(1.4826 · MAD(x_all), 0.5)    against every company today
s     = n / (n + 14)                                           n = days of own history
z     = s · z_own + (1 − s) · z_xs,  clipped to [−6, 6]
H     = 100 · tanh(z / 3)                                      −100 … +100
```

O_d counts roles whose `opened_at` falls on day d, so employer posting dates fill the first weeks; C_d counts closes the sweep saw. On day one H is purely cross-sectional; after 14 daily sweeps the company's own history carries half the weight.

### 5. Freeze detector

```text
CHECK-BOARD  board failed this sweep, or fell to 0 open after > 0 (until 2 zero sweeps in a row)
FROZEN       board read fine and 0 roles open (after the CHECK-BOARD grace)
             or days since a new role ≥ 21 AND open ≤ 70% of its 30-day max
             or days since a new role ≥ 60
HIRING       H ≥ 25 AND new roles in 7 days ≥ 2
COOLING      H ≤ −25, or net 30-day opens < 0 AND days since a new role ≥ 10
STEADY       everything else
```

Checked top to bottom. Every change is written to `data/flips.json` and `site/feed/flips.xml`. First sweep: 35 hiring, 81 steady, 83 frozen (35 boards with no open crypto role and 48 whose newest posting is over 60 days old).

### 6. Freshness and ghost-job score

```text
age  = now − opened_at   (first seen when opened_at is unknown)
F    = 100 · e^(−age / 30)

G    = 100 · (1 − Π (1 − p_i))
p_age       = 0.6 · σ((age − 60) / 15)
p_repost    = min(0.5, 0.25 · reposts)
p_evergreen = 0.5 for "general application", "talent pool", "future opportunities" …
p_thin      = 0.15 for a company posting with under 300 characters of description
p_company   = 0.3 if the company is FROZEN, 0.15 if COOLING
bands: < 25 low · 25–50 watch · ≥ 50 likely stale
```

G is a heuristic, not a verdict.

## Feeds and alerts

- **Atom feeds** in `site/feed/`: `all.xml`, `family/{family}.xml` (15), `region/{region}.xml` (6), `remote.xml`, `salary.xml`, `flips.xml`. Up to 200 entries each, newest first.
- **GitHub issue alerts.** One open issue per role family (`Alerts: Engineering` …, label `alerts`). After each scheduled sweep `python -m app.alerts` posts that day's new roles as a comment using the workflow's built-in token. Subscribe to an issue to get them; no secret or paid service involved.
- **Saved filter.** *Watch this filter* on the board keeps the filter in local storage and, on the next visit, reports how many matching roles are new.

## Data files

| File | What |
| :--- | :--- |
| `data/companies.yml` | boards swept: name, ATS, token, kind, origin, optional `filter: crypto` |
| `data/jobs.json` | every open role with all detected fields and scores |
| `data/companies.json` | per-company metrics, momentum and state |
| `data/history.json` | one row per day: totals, by family, by region, per-company open / opened / closed / M / H |
| `data/state.json` | first seen, last seen, closed, reposts, opened_at per identity key (closed keys kept 120 days) |
| `data/health.json`, `data/meta.json` | per-board fetch status, per-source counts, run stats |
| `site/data/*.json` | compact copies for the browser |

## Run it locally

On Windows (PowerShell), with Python 3.11 or newer:

```powershell
git clone https://github.com/PrafullJ0shi/rolepool
cd rolepool
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt pytest
python -m pytest -q                # 103 tests, no network
python -m app.sweep --limit 20     # quick check on the first 20 boards
python -m http.server -d site 8000 # then open http://localhost:8000
```

On macOS or Linux:

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python -m pytest                 # 103 tests, no network
python -m app.sweep              # full sweep, about a minute
python -m app.sweep --limit 20   # quick check on the first 20 boards
python -m http.server -d site 8000
python -m app.alerts --dry-run   # print the alert digests
```

Test result on 1 Dec 2026: `python -m pytest -q` gave 103 passed, no network used.

Rebuild the board list with `python -m scripts.discover` (plus `python scripts/tidy_companies.py`), the README banner with `python scripts/make_readme_art.py` and the screenshots with `python scripts/screenshots.py`.

## Project structure

```text
app/        sweep, adapters (app/sources), de-duplication, detection, scoring, feeds, alerts
data/       companies.yml (boards swept) and the daily JSON outputs
site/       static board served by GitHub Pages (index.html, js, feeds, data copies)
scripts/    board discovery, banner and screenshot builders
tests/      103 offline tests with fixtures
docs/       banners, screenshots and a copy of the sweep workflow
```

Also: [DESIGN.md](DESIGN.md), [CHANGELOG.md](CHANGELOG.md), [CONTRIBUTING.md](CONTRIBUTING.md).

## Limits

- First seen is not posted; before the first sweep only the employer's posting date is known, and roles that closed before then are invisible (the posting-date backfill reads low for older weeks).
- Firms on custom careers sites, Workday, Rippling or Gem boards (Circle, Base, Gate, dYdX, Dragonfly, Sygnum, LMAX, Bitcoin Suisse, World and others) are covered only when they post on the job boards.
- The crypto filter on mixed companies and general boards is keyword-based; it can miss a role that never names the field and can let a forex or fintech role through.
- Rules are English-first.
- Momentum and freeze states sharpen as daily history accumulates; the first two weeks lean on the cross-section.

## V2 roadmap

Planned for V2, not shipped. Each item names who it is for and, where it fits, how it can pay for the running costs. Two rules carry over from V1: only sources whose terms allow automated reading, and no paid placement that changes a score, a state or the order of the Trends table.

1. **Employer-submitted feeds.** Firms on Workday, Rippling or custom careers sites can opt in by publishing a small JSON feed or schema.org `JobPosting` markup and adding it to `data/companies.yml` through a pull request. *Users:* coverage of employers the sweep cannot read today. *Developers:* a documented feed spec that any careers site can emit.
2. **Verified employer pages.** An employer proves control of its domain with a DNS TXT record and can then add facts the postings leave out: interview steps, typical reply time, payroll currency, token or equity policy. *Users:* fewer surprises before applying. *Revenue:* the claim is free; a clearly labelled featured slot on the Board is paid.
3. **Token and equity detection.** Read token grants, vesting terms, equity and "paid in stablecoins" options from posting text, as new filterable fields next to salary. *Users:* compare total pay, not only base salary. *Developers:* new fields in `jobs.json` with the same tests-first rule.
4. **Skills demand index.** Extract named skills (Solidity, Rust, Move, Cairo, Go, zero-knowledge, MEV, compliance regimes) and track weekly demand and published pay per skill. *Users:* what to learn next, backed by counts. *Developers:* a skills taxonomy file anyone can extend.
5. **Hiring data API and bulk files.** Company-level opens, closes, momentum and state as daily files and a read API, mapped to crypto identifiers (token ticker, CoinGecko id, DefiLlama slug) that general hiring-data vendors do not carry. Includes an MCP server so AI assistants can query roles with their limits attached. *Developers and analysts:* a stable, versioned schema. *Revenue:* the daily snapshot stays free under an open licence; full history, higher rate limits and bulk exports are a paid plan.
6. **Hiring against the market.** Plot each company's momentum next to its token price, protocol TVL and announced funding rounds from public sources, to show who keeps hiring through a drawdown and who freezes first. *Users and investors:* context in one view. *Revenue:* part of the paid data plan when exported.
7. **Personal alerts.** Email, Telegram and webhook delivery for any saved filter, with double opt-in and one-click unsubscribe. GitHub issue alerts stay. *Users:* new matching roles without visiting the site. *Revenue:* a daily digest is free; instant alerts and many filters are a small paid tier.
8. **Private CV match.** Paste a CV and get roles ranked by fit with plain reasons, computed entirely in the browser; nothing is uploaded. *Users:* a shortlist in seconds without handing data to anyone.
9. **Reply-rate signal.** Applicants can anonymously report whether an application got a reply, combined with the ghost score into a per-company response figure, shown only once enough reports exist. *Users:* avoid employers that never answer. *Employers:* a reason to close stale postings.
10. **Ecosystem boards and widgets.** Tag roles by ecosystem (a chain, a DAO, a portfolio) and offer embeddable "jobs in this ecosystem" and "jobs at this company" widgets. *Communities and employers:* a maintained board without running one. *Revenue:* foundations and funds sponsor a white-label ecosystem board; the data behind it stays the same public data.

**Order.** V2.0: items 1, 3, 4, 7 and 8. V2.1: items 2, 5, 6, 9 and 10.

## Credits

- Inspired by [crypto-jobs-fyi/crawler](https://github.com/crypto-jobs-fyi/crawler) (Apache 2.0). Its public company list seeded the board tokens; no code was copied. This project is independent code under MIT.
- Listings belong to their employers and to [Cryptocurrency Jobs](https://cryptocurrencyjobs.co/), [CryptoJobsList](https://cryptojobslist.com/), [Himalayas](https://himalayas.app/), [Remote OK](https://remoteok.com/) and [Remotive](https://remotive.com/); every link goes to the original posting.
- Fonts: [ET Book](https://github.com/edwardtufte/et-book) (MIT) and [IBM Plex Mono](https://github.com/IBM/plex) (OFL). FX: European Central Bank reference rates via [Frankfurter](https://frankfurter.dev/).

Built with AI-assisted coding.

## License

[MIT](LICENSE)
