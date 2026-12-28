# ai-news-brief · Daily Bullish-News Brief

Scan the news across sectors every day, filter for items that are clearly positive for listed stocks, and write a short summary you can read in three minutes — each item answers just three things: **which stock, why it benefits, and how long the window is**.

## How to use

Install once, then just ask in plain language.

### 1. Install (once)

- Send the repo link to your Onto Mate assistant: "Install this skill: https://github.com/chenchangge475-wq/ai-news-brief"
- Or click `Code → Download ZIP` on this page and hand the zip to the assistant with "install this skill"
- It takes effect on the next turn; nothing else to configure

### 2. Just ask

| You say | It does |
|---|---|
| "What's bullish today?" | Scans the last 24 hours, returns 5–8 items |
| "Which stocks benefit from today's news?" | Same full-day scan |
| "Semiconductors only — anything bullish this week?" | Narrows to that sector, grouped by date |
| "Just 3 items" / "give me more" | Adjusts the count; gives fewer when there is little news |
| "Check US stocks" / "Check Hong Kong stocks" | Switches to that market |
| "Save me a copy" | Writes `out/利好速览-YYYY-MM-DD.md` |

### 3. Make it a daily habit (optional)

Say "Every morning at 8:30, send me today's bullish brief" and the assistant sets up a daily scheduled task.

### First-time notes

- Defaults: **China A-shares**, **last 24 hours** (18:00 previous day to now, Beijing time)
- Each item is two lines: which stock and why it benefits, then the window and a catalyst date
- On a quiet day it says so instead of padding the list
- No stock picking, no buy/sell calls, no price targets; a roundup of public news only, not investment advice

## What it does

1. Searches by sector (policy & macro, company filings, semiconductors, new energy, pharma, consumer, defence, pricing & supply, overseas read-through, breaking events; both Chinese and English queries)
2. Filters on its own: keeps only in-window, substantive news with a clear transmission path
3. Maps each item to a specific listed company (or a sector direction) with a 1–2 sentence reason
4. Assigns a "bullish window": one of four time buckets plus a verifiable catalyst date
5. Outputs a summary of 5–8 items, at most 700 Chinese characters, ordered by certainty

## When to use it

| The user says | What they get |
|---|---|
| "What's bullish today?" | A bullish-news brief for the last 24 hours |
| "Semiconductors only — anything bullish this week?" | Narrowed to that sector, grouped by date |
| "Which stocks benefit from today's news?" | A full-day scan brief |
| "Which stock should I buy tomorrow?" | No stock picking, no trade instructions — only news-based facts and time windows |

**Does not trigger for**: intraday watching / chart reading / entry and exit points, deep industry research, valuation work, plain news summaries with no stock mapping, crypto or fund markets.

## What the output looks like

The block below is a format illustration — tickers and numbers are placeholders, not real recommendations:

```
2026-12-28 · 12-27 18:00 – 12-28 16:00 · 6 items
Main thread today: computing-infrastructure and grid-investment news dominate.

- Example Tech (000000) · Computing equipment — a ministry issued a computing-infrastructure notice; the company is a direct equipment supplier
  Window: short-term (1–2 weeks) · Catalyst: tender opening on 12-30
- Example Energy (000001) · Energy storage — a province published storage tender results; the company ranked near the top
  Window: medium-term (1–3 months) · Catalyst: Q4 earnings pre-announcement

⚠️ Compiled from public news only; not investment advice. Covered: policy / filings / semiconductors / new energy / pharma / consumer / defence / pricing / overseas read-through; Hong Kong and crypto not covered.
```

The four "bullish window" buckets:

| Bucket | Fits |
|---|---|
| Ultra-short, 1–3 trading days | Pure event-driven spike, no follow-up catalyst |
| Short, 1–2 weeks | Orders, policy implementation |
| Medium, 1–3 months | Earnings, price-hike cycles, capacity ramp-up |
| Long, 6 months+ | Industry trends, technology-route shifts |

## Layout

```
ai-news-brief/
├── SKILL.md                Main file: when to use / input / output / 7-step flow / failure handling / examples / FAQ
├── references/
│   └── sources.md          Sector query templates, source priority, noise checklist, certainty ordering
├── README.md               Chinese version
├── README.en.md            This file (English)
└── .meta.json              Platform metadata (name / id / version)
```

## Defaults (all can be overridden in the conversation)

- **Market**: China A-shares by default (SSE, SZSE main board, ChiNext, STAR Market); switches to US / Hong Kong on request
- **Time window**: last 24 hours by default (18:00 previous day to now, Beijing time)
- **Output**: Markdown in the chat, no file written; saved to `out/利好速览-YYYY-MM-DD.md` when a file is requested or when run as a daily scheduled task
- **Item count**: 5–8 items, ordered by certainty; fewer when there is little to report

## Boundaries

- No stock picking, no buy/sell instructions, no price targets
- Rumours are always marked "unconfirmed"
- Never invents news, ticker codes, dates or numbers
- Compiles public news only; not investment advice

## Versions

- `20261228-1644-005` — README: added the "How to use" quick-start steps (Chinese and English)
- `20261228-1626-004` — Added Chinese and English READMEs
- `20261228-1630-003` — Rebuilt as "Daily Bullish-News Brief" (cross-sector news → bullish stocks)
- `20261228-1625-002` — Review pass (AI news brief version)
- `20261222-1756-001` — Original: AI industry news brief
