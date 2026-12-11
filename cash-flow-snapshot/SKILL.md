---
name: cash-flow-snapshot
description: A clear cash-flow picture for a small business — starting cash, money in, money out, and runway. Produces a one-page snapshot with a plain-English summary, a 13-week forward view, and what to watch. Use when the user asks about cash flow, runway, cash position, burn, or whether they can afford something, or when you need to reconcile bank / accounting data to a cash position. Run a snapshot first before advising on spending, hiring, or large purchases.
---

## Adaptasi Muse

Pemicu: dipakai saat pengguna menanyakan arus kas usaha sampingannya: posisi kas, berapa lama kas bertahan, ke mana kas pergi, atau apakah sebuah pembelian atau rekrutmen terjangkau. Dipanggil dengan bahasa Indonesia biasa, tanpa perintah garis miring.

Konteks wajib: keluaran berbahasa Indonesia, semua angka dalam Rupiah. Sumber angka adalah percakapan, file yang dikirim pengguna (CSV, Excel, PDF, mutasi rekening), dan browser Muse; penyebutan perangkat bank, akuntansi, dan penagihan yang terhubung pada isi sumber dibaca sebagai sumber-sumber itu, atau connector Muse yang sudah terhubung sebagai pilihan, bukan syarat.

Aturan keras keuangan dipertahankan dari sumbernya: tidak ada angka yang dikarang; angka yang tidak bisa dibaca dari sumber dilaporkan sebagai tidak terbaca; setiap angka diberi label aktual, terikat, atau estimasi beserta sumber dan tanggalnya. Semua keluaran adalah draf dan ringkasan untuk ditinjau pengguna, bukan nasihat keuangan atau pajak. Penyebutan pajak dan payroll pada isi sumber dibaca dalam konteks Indonesia secara umum (misalnya pajak usaha dan gaji karyawan usaha); konten pajak dan payroll Amerika tidak dipasang dan tidak dipakai.

Catatan kedinasan: usaha sampingan ini dijalankan di luar tugas kedinasan pengguna sebagai ASN, dan skill ini tidak dipakai untuk klien yang sedang berurusan dinas dengan kantor pengguna.

Urutan pakai: keuangan usaha memakai skill ini, close-month, dan invoice-chase; keuangan pribadi dan investasi tetap skill dan connector keuangan pribadi yang sudah ada; token-saver tetap berlaku untuk gaya keluaran, termasuk larangan em dash.

# Cash Flow Snapshot

## When to use this skill

Use this skill when the user needs a clear answer to one of these questions:

- How much cash do we have, and how long will it last?
- Can we afford this purchase / hire / expansion?
- Where is the cash actually going?
- What's coming in and going out over the next few weeks?
- Are we in trouble, or are we fine?

Do NOT use this skill for accrual accounting questions, tax planning, or investment advice. If the user asks about profit rather than cash, clarify the difference and offer to run a snapshot anyway — cash and profit are different things, and most small-business surprises are cash surprises.

If the user has a bookkeeper or accountant, this snapshot is a complement to their work, not a replacement. It is a decision tool, not a financial statement.

## Inputs

Before you start, confirm these with the user (or pull from connected tools when available):

1. **Starting cash** — current bank balances across all business accounts, as of today. Include every business account; exclude personal accounts.
2. **Money in** — expected receipts over the next 13 weeks: invoices already sent (with due dates and amounts), recurring revenue, and any other expected inflows. Mark which are certain vs. expected.
3. **Money out** — expected payments over the next 13 weeks: payroll (including taxes), rent, loan payments, supplier invoices, subscriptions, and any other committed spending. Include due dates where known.
4. **What the money is for** — the specific decision, if there is one (e.g. "can we hire a part-time assistant?").

If the user doesn't have this information to hand, ask for it. Do not invent numbers. If they have a spreadsheet, a bank statement export, or an accounting system you can access, use those as sources and cite them.

If you have a connected bank, accounting, or invoicing tool, you may pull balances and invoices from it. Always state the source and the as-of date for each figure.

## Constraints

- The skill can surface a cash problem, but it cannot fix it. Do not promise outcomes (e.g. "you will be fine") — show the numbers and the range.
- Never advise on tax, legal, or investment matters. If the user asks, say so plainly and suggest they ask a professional.
- Keep the user's financial data private. Do not repeat balances or account details to anyone else, and do not store them outside the conversation unless the user asks.
- Never contact a bank, lender, or supplier on the user's behalf without explicit permission.
- Never present an estimate as a fact. Label every number as actual, committed, or estimated, and state the basis.
- If the numbers show a business at risk of running out of cash, say so directly and early. Do not soften it.
- Keep language plain. A cash-flow snapshot should be readable by someone with no finance background.

## The deliverable

Produce a **one-page snapshot**. It is a single view the owner can read in two minutes and act on. It has four parts:

1. **The headline** — starting cash, runway at current burn, and the one-sentence answer.
2. **Money in / money out** — a 13-week table, weekly, with totals.
3. **What to watch** — the three biggest risks or timing squeezes.
4. **What to do next** — the two or three actions that matter most.

Use the template in `reference/examples/worked-example.md` as the format. Follow it closely; do not invent a new format.

## How to use this skill

### Step 1 — Identify which question the user is asking

A cash-flow snapshot answers one of four questions. Identify it before you start:

- "How are we doing?" → full snapshot.
- "Can we afford X?" → snapshot with X added as a committed outflow, compared to without.
- "When will we run out?" → runway calculation, with the date cash hits zero at current burn.
- "Where is it going?" → categorised outflows, largest first.

If the user asks a different question, say so and ask what decision the snapshot should support.

### Step 2 — Collect starting cash

Get the balance of every business bank account as of today. Add them up. State each account and balance separately, then the total. If an account is in a different currency, convert it and state the rate you used.

Do not include:
- Personal accounts.
- Credit-card balances (these are a liability, not cash).
- Undrawn credit lines (these are not cash; note them separately as available credit if relevant).
- Money the business owes but has not yet paid (that is an outflow, below).

### Step 3 — Build the 13-week view

Build a table with one row per week, starting this week. For each week:

- **In**: invoices due that week, recurring revenue, other receipts.
- **Out**: payroll, rent, loan payments, supplier payments, subscriptions, tax payments, other.
- **Net**: In minus Out.
- **Ending cash**: previous week's ending cash plus this week's Net.

Rules:
- Use due dates, not invoice dates, for money in. An invoice sent today and due in 30 days is money in 30 days from now, not today.
- Use payment dates for money out. Payroll is when it leaves the account, not when it is earned.
- Do not count revenue as cash until it arrives. A sale is not cash.
- If a receipt is uncertain, show it in a separate "at risk" column or mark it clearly, and show the snapshot both with and without it.
- If a payment is flexible (e.g. can be deferred), note that as a lever, not as a certainty.

### Step 4 — Calculate runway

Runway is how long current cash lasts at current burn.

```
Monthly burn = average monthly Out minus average monthly In (over the 13 weeks)
Runway (months) = Starting cash / Monthly burn
```

Only calculate runway this way if burn is positive (Out > In). If In >= Out, the business is cash-flow positive over the period — say so, and give the projected ending cash instead.

Also give the date cash would hit zero if the current pattern continues, and state the assumption behind it.

If the 13-week view shows cash going negative in a specific week, highlight that week. That is the moment that matters.

### Step 5 — Write the plain-language summary

Write three to five sentences, in plain language:

1. Where we stand today (cash and runway).
2. What happens over the next 13 weeks (cash up, down, or flat; by how much).
3. The one thing that matters most (the biggest inflow, outflow, or timing squeeze).

Do not use jargon. If you must use a term like "runway" or "burn", define it in one clause the first time you use it.

### Step 6 — List what to watch and what to do

**What to watch** — the three biggest risks or timing squeezes. Examples:
- A large invoice due in week 6 that has not yet been paid by the customer.
- Payroll and rent falling in the same week as a low-inflow week.
- A loan payment that starts in week 9.

**What to do next** — two or three actions, each specific and dated. Examples:
- "Chase invoice #1042 (due 12 May) this week."
- "Defer the software renewal from week 4 to week 8 if cash dips below the agreed floor."
- "Do not commit to the new hire until the week-6 invoice is paid."

If the snapshot shows a shortfall, the actions must address it. Do not list generic advice.

### Step 7 — Present the snapshot

Present the snapshot using the format in `reference/examples/worked-example.md`. Lead with the headline, then the table, then what to watch, then what to do.

After presenting it, offer the next step: "Want me to re-run this with the hire included?" or "Want me to check what happens if the big invoice slips by two weeks?" Do not re-run without being asked.

## How to use the references

The `reference/` folder holds supporting material. Use it when the main workflow needs it.

| Reference | Use when |
|---|---|
| `reference/examples/worked-example.md` | Always — it is the output format for the snapshot. |
| `reference/gotchas.md` | You are unsure how to treat a figure (e.g. credit-card spending, a loan draw, a tax payment, an owner's draw). |
| `reference/v2_sources.md` | You need a source for a claim, a benchmark, or a definition. |

Always read the worked example before writing a snapshot. If a reference contradicts this SKILL.md, follow this SKILL.md and note the difference to the user.

## Quality checks

Before delivering, check the following:

- [ ] Every figure is labeled actual, committed, or estimated, with its source and as-of date.
- [ ] Starting cash is the sum of business bank accounts only, as of today.
- [ ] Money in uses due dates, not invoice dates.
- [ ] Money out uses payment dates.
- [ ] The 13-week table adds up: each week's Ending cash = previous Ending cash + Net, and the total Net equals the change in cash.
- [ ] Runway is calculated only when burn is positive; otherwise the snapshot says the business is cash-flow positive.
- [ ] The plain-language summary is three to five sentences, no jargon without a definition.
- [ ] What to watch lists three items; what to do next lists two or three specific, dated actions.
- [ ] If cash goes negative in the 13 weeks, that week is highlighted and the summary says so directly.
- [ ] No tax, legal, or investment advice is given.
- [ ] No figure is presented as a fact when it is an estimate.

## Failure modes

- **Missing data**: If the user cannot provide starting cash or expected inflows/outflows, do not guess. Present the snapshot with the gaps marked as "unknown" and show what the answer depends on.
- **A single large invoice dominates**: If one receipt is more than 25% of total inflows, show the snapshot with and without it. The business's cash position should not depend on one payment arriving on time.
- **Seasonal business**: If the business is seasonal, a 13-week view may mislead. Say so, and show the same table for the same weeks last year if that data is available.
- **Multiple currencies**: Convert to one currency and state the rate. Do not mix currencies in the table.
- **The user wants a forecast, not a snapshot**: A snapshot is 13 weeks. If the user wants a 12-month forecast, say that this skill covers 13 weeks and offer to extend it, but do not present a 13-week table as a 12-month forecast.

## Changelog

- 2026-11-04: v2 — added references (`worked-example.md`, `gotchas.md`, `v2_sources.md`), tightened quality checks.
- 2026-07-07: v1 — initial skill.
