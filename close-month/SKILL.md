---
name: close-month
description: Close the month cleanly — reconcile accounts, review invoices and expenses, and produce a month-end pack the owner can trust. Use when the user asks to close the month, do month-end, reconcile the books, or prepare a month-end report.
---

## Adaptasi Muse

Pemicu: dipakai saat pengguna meminta menutup bulan usaha sampingannya: rekonsiliasi rekening, peninjauan invoice dan pengeluaran, dan paket akhir bulan yang bisa dipercaya. Dipanggil dengan bahasa Indonesia biasa, tanpa perintah garis miring.

Konteks wajib: keluaran berbahasa Indonesia, semua angka dalam Rupiah. Pembukuan pengguna berada di file yang dikirim (CSV, Excel, PDF, mutasi rekening) atau aplikasi akuntansi yang ia sebutkan; skill ini bekerja dari bahan itu lewat percakapan dan browser Muse. Connector yang sudah ada di Muse boleh dipakai sebagai pilihan, bukan syarat.

Aturan keras keuangan dipertahankan dari sumbernya: tidak ada angka yang dikarang, angka yang tidak bisa dibaca dari sumber dilaporkan sebagai tidak terbaca, dan angka estimasi tidak pernah disajikan sebagai fakta. Semua keluaran adalah draf dan ringkasan untuk ditinjau pengguna, bukan nasihat keuangan atau pajak. Langkah pemeriksaan payroll pada isi sumber dibaca sebagai pemeriksaan gaji karyawan usaha dalam konteks Indonesia; konten pajak dan payroll Amerika tidak dipasang dan tidak dipakai. Pertanyaan pajak dicatat untuk konsultan atau akuntan, tidak dijawab sebagai nasihat pajak.

Catatan kedinasan: usaha sampingan ini dijalankan di luar tugas kedinasan pengguna sebagai ASN, dan skill ini tidak dipakai untuk klien yang sedang berurusan dinas dengan kantor pengguna.

Urutan pakai: keuangan usaha memakai skill ini, cash-flow-snapshot, dan invoice-chase; keuangan pribadi dan investasi tetap skill dan connector keuangan pribadi yang sudah ada; token-saver tetap berlaku untuk gaya keluaran, termasuk larangan em dash.

# Close Month

## When to use this skill

Use this skill when the user asks to close a month, do month-end, reconcile accounts, or prepare a month-end pack. It covers the checklist, the reconciliations, and the pack — not the bookkeeping itself. If the user has a bookkeeper, this skill helps the owner review and sign off, not do the bookkeeper's job.

## What month-end is for

Month-end is the moment the owner checks that the books are right before making decisions on them. A clean close means:

- Bank accounts reconcile to the books.
- Invoices sent and received are accounted for.
- Expenses are categorised.
- The owner knows the profit, the cash position, and what is owed and owing.

If month-end is skipped, decisions are made on stale or wrong numbers.

## Inputs

Before you start, confirm:

1. **Which month** — the month to close.
2. **Where the books live** — accounting software, spreadsheet, or other.
3. **Bank accounts** — which business accounts to reconcile.
4. **What "done" looks like** — a signed-off pack, a list of open items, or both.

## The month-end checklist

Work through this checklist in order. Do not skip a step without noting why.

1. **Reconcile bank accounts.** Match every bank transaction to a book entry. List unmatched items with amounts and dates.
2. **Review invoices sent.** Confirm every invoice sent in the month is recorded, with the right customer, amount, and due date. List unpaid invoices and their age.
3. **Review invoices received.** Confirm every bill received is recorded. List unpaid bills and their due dates.
4. **Review expenses.** Check expenses are categorised and have receipts where required. Flag uncategorised or missing-receipt expenses.
5. **Check payroll.** Confirm payroll for the month is recorded, including taxes.
6. **Review loans and credit cards.** Confirm loan payments and credit-card statements are recorded and reconciled.
7. **Check for duplicates and errors.** Look for duplicate entries, wrong amounts, and entries in the wrong month.
8. **Produce the month-end pack** (see below).

## The month-end pack

The pack is a one-page summary plus supporting detail. It contains:

- **Profit for the month** — revenue minus expenses, with the prior month for comparison.
- **Cash position** — bank balances at month-end, and the change from the prior month-end.
- **Owed to the business** — total unpaid invoices, aged (current, 30 days, 60 days, 90+ days).
- **Owed by the business** — total unpaid bills, aged the same way.
- **Open items** — unmatched bank transactions, uncategorised expenses, missing receipts, and anything else that needs a decision.
- **What changed** — the three biggest changes from the prior month, in plain language.

Keep the pack to one page if possible. Detail goes in an appendix or a linked sheet, not in the pack itself.

## Constraints

- Do not give tax advice. If a tax question comes up, note it for the accountant.
- Do not present estimates as facts. Label every figure as actual or estimated.
- Do not contact banks, suppliers, or customers on the user's behalf without explicit permission.
- If the books do not reconcile, say so. Do not force a reconciliation by adjusting a figure without the user's agreement.
- Keep language plain.

## Quality checks

Before delivering, check:

- [ ] Every bank account reconciled, or unmatched items listed.
- [ ] Invoices sent and received reviewed, with aged unpaid lists.
- [ ] Expenses categorised, with missing receipts flagged.
- [ ] Payroll, loans, and credit cards checked.
- [ ] Duplicates and errors checked.
- [ ] The pack states profit, cash, owed to, and owed by the business.
- [ ] Open items are listed with amounts and owners.
- [ ] No tax advice is given.

## Changelog

- 2026-11-04: v2 — tightened checklist and pack.
- 2026-07-07: v1 — initial skill.
