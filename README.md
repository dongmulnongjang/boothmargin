# BoothMargin — Pop-up & Food Truck P&L Kit

**Know your break-even before you unpack the truck.**

BoothMargin is a single offline HTML file for food-truck owners, pop-up shops, farmers-market stalls and flea-market vendors. Enter your booth fee, ingredients, packaging, card fees and expected foot traffic — and in ten seconds you see net profit, break-even sales per hour, your margins per item, a rainy-day scenario and a shopping list that actually adds up.

- **No login. No upload. No subscription.** Everything runs in your browser tab.
- **Works offline** — one HTML file, no external scripts, fonts, trackers or network calls.
- **Free edition: up to 4 menu items and 1 event.**
- **[BoothMargin Pro](https://csjcreative3.gumroad.com/l/boothmargin) — $14 one-time:** up to 40 menu items, a 20-event library, boom / normal / rain scenarios with waste & spoilage, a target net-profit simulator, an auto-summed ingredient & packaging shopping list, 4 printable reports, CSV export and JSON backup / restore.

> Live demo (GitHub Pages): `https://dongmulnongjang.github.io/boothmargin/`
> Local: download `index.html` and double-click it. That's it.

---

## What it does

| Step | What you enter | What BoothMargin tells you |
|---|---|---|
| **1 · Event & Costs** | Hours, expected visitors, capture rate, items per buyer, fixed costs (booth, labor, generator, ice, parking…) | Planned sales, buyers, revenue at plan, fixed cost per hour |
| **2 · Menu & Pricing** | Price, mix %, and for each item the packs you buy (per serve, pack qty, pack price) + card fee settings | Unit cost, card fee per item, margin per item, margin %, margin badge |
| **3 · Break-even** | — | Break-even sales, sales per hour needed, break-even revenue, break-even visitors, margin of safety, revenue-vs-cost chart, per-item performance table |
| **4 · Scenarios (Pro)** | Boom / rain traffic multipliers, waste & spoilage % | Net profit, margin and break-even coverage for all three scenarios + break-even traffic factor |
| **5 · Shopping List (Pro)** | Scenario to prepare for | Every ingredient & packaging line summed to whole packs, cost, and leftovers |
| **6 · Reports (Pro)** | Report to print | 4 print / PDF reports + CSV exports + JSON backup / restore |
| **7 · Events & ROI (Pro)** | More events in the library | Net profit, rain-day net, margin, ROI, $/hour and break-even visitors side by side |

### The math (all visible in the app)

| Line | Formula |
|---|---|
| Cost of one item | `ingredients ÷ (1 − waste) + packaging` · each pack line = `pack price × per serve ÷ pack qty` |
| Card fee per item | `card share % × (price × card fee % + fixed fee)` (1 item = 1 transaction, cash share excluded) |
| Margin per item | `price − cost of one item − card fee` |
| Planned sales | `visitors × capture % × items per buyer`, split by mix %, × scenario factor |
| Contribution | `Σ margin per item × sales` |
| Net profit | `contribution − fixed costs` |
| Break-even sales | `fixed costs ÷ mix-weighted margin per item` · per hour = `÷ open hours` |
| Break-even visitors | `break-even sales ÷ (capture % × items per buyer)` |
| Break-even traffic factor | `fixed costs ÷ normal contribution` (0.52 → sales can fall 48% before $0) |
| Target profit (Pro) | sales needed = `(target + fixed) ÷ margin per item`; traffic lever, price lever `gap ÷ (sales × (1 − card share × fee %))`, fixed-cost lever = gap |
| Shopping list (Pro) | need = `sales × per serve` (ingredients `÷ (1 − waste)`); packs = `⌈need ÷ pack size⌉` |

With the built-in sample (Saturday Farmers Market · 5 h · 520 visitors · 24% capture · 1.15 items per buyer · $261 fixed costs · 4% waste):

- Revenue **$688.18** → contribution **$502.39** (73.0%) → **net profit $241.39** (35.1%)
- Break-even **74.6 items** · **14.9 / hour** · **270 visitors** · margin of safety **48%**
- Boom (×1.30) **+$392.10** · Rain (×0.45) **−$34.93** → trim $35 of fixed costs to make rain break even

## Features — Free edition

- 4 menu items · 1 event, editable
- Pack-based ingredient & packaging costs, card fee settings (defaults: 2.6% + $0.10 on 85% of sales — Square-style, editable)
- Fixed-cost list with quick-add buttons
- Margins per item + margin % badges
- Break-even tab: BEP units, sales/hour, BEP revenue, BEP visitors, margin of safety, SVG break-even chart, menu performance table
- Sample market · Clear everything · 60-step Undo / Redo · dark & light theme · autosave in this browser (localStorage)
- 100% offline, single file, no external requests, no dead links

## Features — Pro ($14 one-time)

- **Up to 40 menu items · 20 events** in a library (duplicate / delete / switch; events share the menu so you can compare venues)
- **Scenarios tab:** boom / normal / rain multipliers, waste & spoilage %, scenario cards, net-profit bar chart, insight card with break-even traffic factor and rain shortfall
- **Target net profit simulator:** enter a target and get the traffic, price or fixed-cost lever needed — with a verdict (On track / Needs a strong day / Above boom day)
- **Shopping list:** auto-summed ingredients & packaging for normal / boom / rain prep, whole packs, cost and leftovers; copy list, CSV, print checklist
- **Reports tab:** 4 print / PDF reports — ① Event P&L brief (with break-even chart) ② Prep & shopping checklist ③ Price list & bundle sheet (60% margin floors + bundle ideas) ④ Event ROI comparison
- **Data:** CSV exports (menu, P&L, shopping, events — UTF-8 BOM, Excel-ready), JSON backup / restore (invalid files rejected, nothing changes)
- Undo / Redo (60 steps) · dark & light theme · autosave

## Quick start

1. Open `index.html` (or `boothmargin_pro.html`) in Chrome, Edge, Safari or Firefox — double-click the file.
2. The sample market is loaded. Press **1 · Event & Costs** → change visitors, capture rate and fixed costs.
3. Press **2 · Menu & Pricing** → change a price or a pack, watch margins update.
4. Press **3 · Break-even** → read break-even sales, per-hour need and the chart.
5. Pro: check **4 · Scenarios**, set a target in **3 · Break-even → Target net profit**, plan stock on **5 · Shopping List**, print on **6 · Reports**.

### Capturing your numbers in the free file

The single `var UPGRADE_URL` line near the top of the script in `index.html` holds the Gumroad checkout URL — the upgrade button in the modal opens it as a real checkout link. Change that one line if the product URL changes.

## Free vs Pro

| | Free | Pro — $14 one-time |
|---|---|---|
| Menu items · events | 4 · 1 | 40 · 20 |
| Pack-based costs, margins, card fees, fixed costs | ✓ | ✓ |
| Break-even & chart · menu performance | ✓ | ✓ |
| Undo / Redo · dark & light · autosave | ✓ | ✓ |
| Boom / normal / rain scenarios · break-even traffic factor · waste | — | ✓ |
| Target net profit simulator | — | ✓ |
| Auto-summed shopping list | — | ✓ |
| 4 print / PDF reports · CSV exports · JSON backup / restore · event ROI table | — | ✓ |

**Pro reports:** ① Event P&L brief ② Prep & shopping checklist ③ Price list & bundle sheet ④ Event ROI comparison.

[Get BoothMargin Pro →](https://csjcreative3.gumroad.com/l/boothmargin) — one HTML file, yours forever, no subscription.

## Files in this repository

| File | What it is |
|---|---|
| `index.html` | Free edition — single offline HTML file (this is the live demo) |
| `README.md` | This document |

The Pro edition (`boothmargin_pro.html`), its 3-page Quick Start PDF and the ZIP package are delivered by Gumroad after purchase: https://csjcreative3.gumroad.com/l/boothmargin

## Privacy & data

- All data stays in your browser: saved to `localStorage` under `boothmargin.v1.free` / `boothmargin.v1.pro` and a theme key `boothmargin.theme`.
- Nothing is uploaded; there are no external scripts, fonts, images, trackers or network calls.
- **Your work is saved in this browser only.** Clearing browser data or switching computers does not carry it over — download a JSON backup (Pro) before doing either.
- Undo history (60 steps) lives in the open tab and resets on reload.

## Testing

- Automated Playwright (headless Chromium, `file://`, offline) QA: **238/238 checks PASS** — Free 110/110, Pro 128/128; console errors 0, warnings 0, page errors 0, external requests 0.
- Numbers are verified against an independent Python model of the sample data (unit economics, break-even, scenarios, goal levers, shopping packs).
- Layout: zero horizontal overflow at 390×844 and 1280×800 on every tab; light & dark themes checked.
- Print: all 4 reports produce real US Letter PDFs from the print CSS; text and layout inspected visually.

## Disclaimer

BoothMargin is an independent tool. Sample event, prices and costs are fictional. Not affiliated with Square or any payment processor — fee defaults (2.6% + $0.10) are examples only. Estimates only: actual sales, fees and taxes vary. Built with AI assistance and tested by its developer.
