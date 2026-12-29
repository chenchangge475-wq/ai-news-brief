# ai-news-brief · Daily Global News & Bullish Read

Every morning at 8:00 it delivers a brief automatically: **15–20 major global news items + 3–5 company / policy leads + 5–8 bullish takeaways + 2–3 headwinds**. No need to ask — installing the skill sets up the daily 08:00 scheduled task for you.

## How to use

### 1. Install (once)

- Send the repo link to your AI assistant: "Install this skill: https://github.com/chenchangge475-wq/ai-news-brief"
- Or click `Code → Download ZIP` on this page and hand the zip to your AI assistant with "install this skill"
- It takes effect on the next turn; nothing else to configure

### 2. After install: the 08:00 daily task is created for you

In the first conversation your AI assistant **proactively** brings up a scheduled-task confirmation card (daily 08:00, task name "每日八点全球要闻与利好"). Confirm it once and you get a fresh brief every morning at 8 — no need to ask.

If no card shows up, say "开启每天八点的全球要闻" to trigger it.

### 3. Or just ask (no commands to remember)

| You say | It does |
|---|---|
| "What's bullish today?" | Scans the last 24 hours on the spot, returns news + bullish read |
| "Which stocks benefit from today's news?" | Same |
| "Semiconductors only — anything bullish this week?" | Narrows to that sector, grouped by date |
| "Give me 30 items" / "just 10" | Uses the count you asked for |
| "Check US stocks" / "Check Hong Kong stocks" | Switches to that market |
| "Save me a copy" | The daily full issue is auto-saved to `out/全球要闻-YYYY-MM-DD.md`; follow-ups stay in chat, and "save a copy" writes `out/全球要闻-YYYY-MM-DD-<topic>.md` |
| "More related stocks" / "what else benefits?" | Asks how wide you want (core leaders 10–15 / supply chain 16–30 / broad theme 31–50), then lists within that; if you gave a number, uses it — at least 1 per takeaway, max 50 tickers |

### First-time notes

- Defaults: **China A-shares**; window **24 hours** (the 08:00 edition covers 08:00 yesterday to 08:00 today, Beijing time)
- Four blocks per issue: **first line** + **15–20 global news items** (numbered, tagged by field, one sentence each, ending with (source MM-DD); where a takeaway applies it is attached right under that item: main ticker + why + window + 2–3 related stocks; headwinds attach the same way) + **3–5 company / policy leads** (numbered L1 onward — contract wins, orders, earnings pre-announcements, price hikes that are material but not big enough for the global list; takeaways attached the same way) + **tail**
- 15–20 news items: if genuinely fewer, list fewer and say why in the tail; may extend up to **25** when warranted
- Besides takeaways it flags 2–3 clear headwinds (fewer when there are none); every takeaway / headwind carries a verifiable anchor (filing number, contract value, customer, capacity, policy document)
- The daily full issue is auto-saved to `out/全球要闻-YYYY-MM-DD.md` (an existing file is read first and merged, never overwritten blind); follow-ups stay in chat unless you say "save a copy", which writes `out/全球要闻-YYYY-MM-DD-<topic>.md`; the next day reads the last 3 days for cross-day dedupe
- Whole issue stays under 3,000 Chinese characters, ideally ≤2,200
- Want more related stocks? Just say so — the assistant asks how wide you want (core leaders 10–15 / supply chain 16–30 / broad theme 31–50), gives at least 1 per takeaway, and caps the total at 50 tickers
- Saturdays and Sundays run as usual, as a pre-Monday-open read
- A story that stays in the news for days is only listed again when there is a new development, with the source tag written as "(source MM-DD · 续)"
- On a quiet day it says so instead of padding the list
- No stock picking, no buy/sell calls, no price targets; a roundup of public news only, not investment advice

## What it does

1. Searches globally by field (geopolitics, macro, global markets, tech/AI, semiconductors, energy, pharma, consumer, defence, global bellwethers, filings, breaking events; both Chinese and English queries)
2. Picks the 15–20 most important global news items (up to 25), numbered by importance, then adds 3–5 company / policy leads (numbered L1 onward)
3. Screens those items and leads for clear bullish implications for listed stocks (each with a verifiable anchor) and attaches them right under the relevant item, with a 1–2 sentence reason; also flags 2–3 clear headwinds
4. Assigns a "bullish window": one of four time buckets plus a verifiable catalyst date
5. Pairs each takeaway with 2–3 related stocks; when asked for more, asks how wide you want and caps the total at 50
6. Keeps the whole issue under 3,000 Chinese characters, ideally ≤2,200

## When to use it

| The user says | What they get |
|---|---|
| Every morning at 08:00 (automatic) | 15–20 global news items + bullish takeaways + related stocks |
| "What's bullish today?" | An on-demand news + bullish brief + related stocks |
| "Semiconductors only — anything bullish this week?" | Narrowed to that sector, grouped by date |
| "More related stocks for these takeaways?" | Asks how wide you want, then lists within that — up to 50 tickers |
| "Which stock should I buy tomorrow?" | No stock picking, no trade instructions — only news-based facts and time windows |

**Does not trigger for**: intraday watching / chart reading / entry and exit points, deep industry research, valuation work, plain news summaries with no stock mapping, crypto or fund markets.

## What the output looks like

The block below is a format illustration — tickers and numbers are placeholders, not real recommendations:

```
2026-12-29 08:00 · 12-28 08:00 – 12-29 08:00 · 18 news items · 6 takeaways · 2 headwinds

**Global news**
1. [Macro] Fed announces a 25 bp rate cut (Reuters 12-28)
2. [Tech] Nvidia unveils its next-generation AI chip (Bloomberg 12-27)
   - Takeaway: **Example Tech (000000) · Computing equipment** — the company supplies cooling modules for the new chip, about 30% of its cooling-module spend
     Window: short-term (1–2 weeks) · Catalyst: product launch on 12-30
     Related stocks: Example Materials (000010) · Example Equipment (000011) · Example Electronics (000012)
3. [Energy] OPEC+ extends production cuts (Reuters 12-28)
   - Takeaway: **Example Energy (000001) · Oil & gas** — higher oil price supports upstream earnings
     Window: medium-term (1–3 months) · Catalyst: Q4 earnings pre-announcement
     Related stocks: Example Oil & Gas (000013) · Example Oilfield Services (000014)
   - Headwind: **Example Fibre (000002) · Polyester filament** — costlier oil raises feedstock cost, squeezing the processing spread
     Headwind window: short-term (1–2 weeks) · Catalyst: PX quotes on 12-31
     Related stocks: Example Fibre (000015) · Example New Materials (000016)
… (18 items in total)

**Company / policy leads**
L1. [Company] Example Heavy Industry wins a RMB 7.66bn rail contract (Example Finance 12-28)
   - Takeaway: **Example Heavy Industry (000003) · Infrastructure** — the contract is about 12% of last year's revenue
     Window: medium-term (1–3 months) · Catalyst: formal contract signing
     Related stocks: Example Construction (000017) · Example Rail (000018)

⚠️ Compiled from public news only; not investment advice. Covered: macro / geopolitics / markets / tech / semiconductors / energy / pharma / consumer / defence / companies / breaking news; Hong Kong and crypto not covered.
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
├── SKILL.md                Main file: when to use / scheduled task / input / output / 9-step flow / failure handling / examples / FAQ
├── references/
│   └── sources.md          Global query templates, newsworthiness criteria, source priority, noise checklist
├── README.md               Chinese version
├── README.en.md            This file (English)
└── .meta.json              Platform metadata (name / id / version)
```

## Defaults (all can be overridden in the conversation)

- **Scheduled task**: your AI assistant proactively creates the daily 08:00 task on the first conversation after install (one brief every morning)
- **Market**: China A-shares by default (SSE, SZSE main board, ChiNext, STAR Market); switches to US / Hong Kong on request
- **Time window**: the 08:00 edition covers 08:00 yesterday to 08:00 today (runs on weekends too, as a pre-Monday-open read); on-demand asks cover the last 24 hours (Beijing time)
- **Item count**: 15–20 news items (up to 25), 3–5 leads, 5–8 takeaways, 2–3 headwinds (fewer when genuinely fewer, with a note in the tail)
- **Length**: under 3,000 Chinese characters, ideally ≤2,200
- **Related stocks**: 2–3 per takeaway and 1–2 per headwind by default (never repeats that item's main ticker; the same ticker may appear under different takeaways); when asked for more, the assistant first asks how wide (core leaders 10–15 / supply chain 16–30 / broad theme 31–50), at least 1 per takeaway, and caps the total at 50 (headwinds included)
- **Output**: Markdown in the chat; the daily full issue is auto-saved to `out/全球要闻-YYYY-MM-DD.md` (read and merged if it already exists), follow-ups stay in chat unless you say "save a copy" (then `-<topic>.md`); next day reads the last 3 days' files for cross-day dedupe

## Boundaries

- No stock picking, no buy/sell instructions, no price targets
- Rumours are always marked "unconfirmed"
- Never invents news, ticker codes, dates or numbers
- Compiles public news only; not investment advice

## Versions

- `20261229-0920-010` — Split the save rule into daily full issue vs. follow-ups (follow-ups stay in chat; an existing file is read and merged); hard cap of 25 news items; continuation tag now "(source MM-DD · 续)"; non-overlapping stock widths (10–15 / 16–30 / 31–50); scheduled-task prompt slimmed to window + read out/ + follow SKILL.md; added 3–5 company / policy leads (L1 onward) and 2–3 headwinds; every takeaway / headwind needs a verifiable anchor
- `20261229-0902-009` — Saves every issue to `out/全球要闻-YYYY-MM-DD.md` and reads the last 3 days for dedupe; takeaways now hang directly under their news item (no separate "Takeaway #N"); fewer items allowed with a note in the tail, may extend past 20; narrow width 10–20, at least 1 per takeaway when asked for more; dropped the old "at most 2 tickers per news item" rule; prompt carries the minimal inline (window / structure / counts / length)
- `20261228-1724-008` — News items now end with (source MM-DD); length raised to ≤3,000 chars (ideally ≤2,200); related-stock widths re-based on total count (8–15 / 15–30 / 30–50); runs on weekends; cross-day dedupe (only re-listed with a new development, marked "续"); added the "开启每天八点的全球要闻" trigger line
- `20261228-1702-007` — Each takeaway now gets related stocks (2–3 by default; asks how wide when asked for more, max 50); "How to use" now says "your AI assistant"
- `20261228-1654-006` — Added the daily 08:00 scheduled task; output changed to "15–20 global news items + bullish takeaways"
- `20261228-1644-005` — README: added the "How to use" quick-start steps (Chinese and English)
- `20261228-1626-004` — Added Chinese and English READMEs
- `20261228-1630-003` — Rebuilt as "Daily Bullish-News Brief" (cross-sector news → bullish stocks)
- `20261228-1625-002` — Review pass (AI news brief version)
- `20261222-1756-001` — Original: AI industry news brief
