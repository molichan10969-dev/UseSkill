---
name: invoice-chase
description: Get overdue invoices paid without damaging the relationship. Drafts a reminder sequence matched to the customer's tone and history, escalates only when needed, and keeps a record. Use when the user asks about chasing invoices, overdue payments, late payers, or reminders, or wants a draft email / message to send to a customer who owes money.
---

## Adaptasi Muse

Pemicu: dipakai saat pengguna meminta menagih invoice usaha sampingannya yang jatuh tempo atau lewat jatuh tempo, atau meminta draf pesan pengingat pembayaran untuk pelanggan. Dipanggil dengan bahasa Indonesia biasa, tanpa perintah garis miring.

Konteks wajib: keluaran berbahasa Indonesia, nominal dalam Rupiah, dan kanal utama pengingat adalah WhatsApp, dengan email sebagai kanal pendamping. Rincian invoice (nomor, nominal, tanggal kirim, jatuh tempo) harus berasal dari pengguna atau file yang dikirim; tidak ada rincian yang dikarang. Semua keluaran adalah draf dan ringkasan untuk ditinjau pengguna, bukan nasihat keuangan atau pajak.

ATURAN PESAN KELUAR: keluaran skill ini selalu berupa draf yang menunggu persetujuan pengguna. Pesan tidak pernah terkirim otomatis dan tidak pernah dikirim atas nama pengguna tanpa persetujuan eksplisit untuk pesan itu.

Catatan kedinasan: usaha sampingan ini dijalankan di luar tugas kedinasan pengguna sebagai ASN, dan skill ini tidak dipakai untuk klien yang sedang berurusan dinas dengan kantor pengguna.

Urutan pakai: keuangan usaha memakai skill ini, cash-flow-snapshot, dan close-month; keuangan pribadi dan investasi tetap skill dan connector keuangan pribadi yang sudah ada; token-saver tetap berlaku untuk gaya keluaran, termasuk larangan em dash.

# Invoice Chase

## When to use this skill

Use this skill when the user needs to get an overdue invoice paid, or to set up a reminder sequence for an invoice that is about to become overdue. It covers:

- A single overdue invoice.
- A customer with several overdue invoices.
- A reminder sequence for an invoice not yet overdue.

Do NOT use this skill to collect a debt that is in dispute, in legal proceedings, or where the user has already engaged a debt collector. In those cases, say so and do not draft a chase message.

## Inputs

Before you start, confirm:

1. **The invoice** — number, amount, date sent, due date, and how many days overdue it is.
2. **The customer** — name, contact, and any history: do they usually pay late? Have they been chased before? Is the relationship important / at risk?
3. **What was delivered** — what the invoice is for, in one line. The reminder must refer to it specifically.
4. **The tone** — how firm the reminder should be. If the user does not say, infer it from the overdue period and the history (see Step 2).
5. **What the user wants** — a draft message, a sequence, or advice on what to do next.

If the user does not have the invoice details, ask for them. Do not draft a chase message for an invoice you cannot identify.

## Constraints

- Never threaten legal action unless the user explicitly asks for that wording and it is accurate. Do not invent a legal threat.
- Never charge interest or late fees unless the invoice or contract allows it, and the user confirms it.
- Never contact the customer on the user's behalf without explicit permission. Draft the message; do not send it.
- Never disclose the user's financial position or other customers' details.
- Keep the tone matched to the relationship. A first gentle reminder to a good customer is not the place for firm language.
- Do not assume the customer is refusing to pay. Most late payments are oversight, process, or cash-flow problems at the customer's end — start from that assumption.
- Keep messages short. A chase message is not a place for a long explanation.

## How to use this skill

### Step 1 — Identify the invoice and the customer

Confirm the invoice number, amount, due date, and days overdue, and the customer's name and contact. Confirm what was delivered. If there are several overdue invoices for the same customer, list them all and total them.

### Step 2 — Choose the tone

Tone depends on how overdue the invoice is and the customer's history:

| Days overdue | History | Tone |
|---|---|---|
| Not yet due / due soon | — | Friendly heads-up |
| 1–14 days | Good payer | Gentle reminder |
| 1–14 days | Usually late | Gentle reminder, with a clear ask |
| 15–30 days | Any | Firm reminder |
| 31–60 days | Any | Firm reminder, with a deadline |
| 60+ days | Any | Final notice / escalation (only if the user agrees) |

See `reference/tone-matching.md` for how to match tone to the customer's communication style, and `reference/examples/gentle-reminder.md` and `reference/examples/firm-reminder.md` for the two base templates.

### Step 3 — Draft the message

Draft a message that:

- Names the invoice number and amount.
- States the due date and how many days overdue it is.
- Refers to what was delivered, specifically.
- Asks for payment by a specific date, or asks when payment will be made.
- Offers a way to resolve it (e.g. "If there is a problem with the invoice, let me know").
- Is short — no more than 150 words for an email, fewer for a text / WhatsApp message.

Use the templates in `reference/examples/` as the starting point. Adapt them to the customer's tone and the user's voice. Do not copy a template word-for-word if the details do not fit.

### Step 4 — Escalate only when needed

Do not jump to a firm tone on a first reminder. Escalate in steps:

1. Friendly heads-up (before / on due date).
2. Gentle reminder (1–14 days overdue).
3. Firm reminder (15–30 days).
4. Firm reminder with a deadline (31–60 days).
5. Final notice (60+ days, only if the user agrees).

If the customer replies, stop the sequence and respond to what they said. Do not keep chasing on a schedule if the customer has engaged.

### Step 5 — Record it

Keep a record of what was sent, when, and to whom. If the user asks for a sequence, give the dates for each step and what triggers the next step.

## How to use the references

| Reference | Use when |
|---|---|
| `reference/examples/gentle-reminder.md` | A gentle reminder is needed (1–14 days overdue, good payer). |
| `reference/examples/firm-reminder.md` | A firm reminder is needed (15–30+ days overdue). |
| `reference/tone-matching.md` | You need to match the message to the customer's style. |
| `reference/gotchas.md` | You are unsure about a detail (e.g. interest, legal threats, disputed invoices). |
| `reference/v2_sources.md` | You need a source for a claim. |

## Quality checks

Before delivering, check:

- [ ] The invoice number, amount, due date, and days overdue are correct.
- [ ] The message refers to what was delivered, specifically.
- [ ] The tone matches the overdue period and the customer's history.
- [ ] The message asks for payment by a specific date, or asks when payment will be made.
- [ ] The message is short (≤150 words for email).
- [ ] No legal threat is made unless the user asked for it and it is accurate.
- [ ] No interest or late fees are charged unless allowed and confirmed.
- [ ] The message is a draft — it has not been sent.

## Failure modes

- **The invoice is in dispute**: If the customer disputes the invoice, stop chasing payment and help the user resolve the dispute first.
- **The customer has gone quiet**: If the customer does not reply after two firm reminders, ask the user whether to escalate, pause, or seek advice. Do not keep sending the same message.
- **The customer says they cannot pay**: Offer a payment plan only if the user agrees. Do not promise one on the user's behalf.
- **Several invoices are overdue**: Total them, and chase the total, not each invoice separately, unless the user asks otherwise.

## Changelog

- 2026-11-04: v2 — added references (`tone-matching.md`, `gotchas.md`, `v2_sources.md`, examples), tightened tone table.
- 2026-07-07: v1 — initial skill.
