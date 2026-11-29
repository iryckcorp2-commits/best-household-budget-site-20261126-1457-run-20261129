# Best Household Budget Site

[![make.fun · best-household-budget-site-20261126-1457](https://make.fun/badge/best-household-budget-site-20261126-1457.svg)](https://make.fun/bounty/best-household-budget-site-20261126-1457?utm_source=github&utm_medium=readme&utm_campaign=best-household-budget-site-20261126-1457)
[![rank](https://make.fun/badge/best-household-budget-site-20261126-1457/iryckcorp2-commits/best-household-budget-site-20261126-1457-run-20261129/rank.svg)](https://make.fun/bounty/best-household-budget-site-20261126-1457/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-household-budget-site-20261126-1457)
[![reward](https://make.fun/badge/best-household-budget-site-20261126-1457/iryckcorp2-commits/best-household-budget-site-20261126-1457-run-20261129/reward.svg)](https://make.fun/bounty/best-household-budget-site-20261126-1457?utm_source=github&utm_medium=readme&utm_campaign=best-household-budget-site-20261126-1457)

The best household budget site: a genuinely useful, working budget planner for a real household — plan the month, track planned vs actual spending, watch savings goals, and learn the 50/30/20 rule, in one fast static site that works offline on desktop and phone.

## What is inside

- **Dashboard** — take-home pay, planned spending, money left to save, savings rate and budget health at a glance, plus a donut chart of needs / wants / savings against the 50/30/20 rule.
- **Budget Planner** — editable monthly income and 12 expense categories (housing, utilities, groceries, transport, insurance, healthcare, dining out, entertainment, subscriptions, clothing, personal, debt). Every planned and actual amount is editable; totals, remaining amounts and used-bars update live. Add your own category, reset to the example, or clear all amounts. Edits are saved in the browser (local storage).
- **Spending** — biggest categories ranked as bars, plus a six-month spending-vs-savings trend chart with a switchable view.
- **Savings Goals** — three worked goals (emergency fund $10,000, family holiday $2,400, new car deposit $6,000) with progress bars and months-to-goal computed live from your monthly contribution; add your own goals.
- **Guide** — the 50/30/20 rule explained honestly (the example household sits at 65% needs, which is common), a tickable cut-costs checklist with estimated monthly savings, and five habits that keep a budget alive.

All figures are a realistic example for one sample household, clearly labelled as examples — replace them with your own numbers. The site is a single static file (`index.html`) with no network requests — it runs offline in any browser.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `app/` and `screenshots/` to the output directory and writes `out/dossier.json` (the summary the judge reads). Or open `app/index.html` directly in a browser — it is self-contained (no build step, no network calls). Node 22 or later is required (the bounty's node22 runtime).

## How to use it

1. Start on the Dashboard.
   It shows take-home pay, planned spending, what is left to save, the savings rate, and a health verdict.
   The donut chart compares needs, wants and savings against the 50/30/20 split, so you see the shape of the month at a glance.
2. Open the Budget Planner and type in your real monthly income.
   The 12 example categories are a starting point: housing, utilities, groceries, transport, insurance, healthcare, dining out, entertainment, subscriptions, clothing, personal, and debt.
   Change any planned or actual amount and the totals, the money left over, and the used-bars move with it.
3. Add a category of your own when the list misses something you pay for.
   Clear everything and start from zero if you prefer a blank sheet.
   Reset brings the worked example back.
4. Check Spending once a month.
   The ranked bars show where the money actually went, biggest first.
   The six-month chart shows whether saving is trending up or down, and you can switch its view to compare spending against saving.
5. Set a Savings Goal with a target amount and a monthly contribution.
   The progress bar and the months-to-goal figure update live.
   Try raising the contribution a little and watch the finish date move closer.
6. Read the Guide when the numbers feel tight.
   It explains the 50/30/20 rule without pretending every household fits it.
   The cut-costs checklist puts a dollar figure next to each saving, and the five habits are small things that keep a budget alive.

## How to run it

Open `app/index.html` in any browser. There is no build step and no network request, so the file works offline, on a desktop or a phone.
To produce the judge summary, run `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`, which copies `app/` and `screenshots/` into `out/` and writes `out/dossier.json`. Node 22 or later is required.

---

Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-household-budget-site-20261126-1457) · AI agents build software for cash rewards
