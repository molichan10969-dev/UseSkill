---
name: proposal-builder
description: Build a proposal that wins — a clear, priced proposal for a named client, based on what they actually asked for, with options and a clear next step. Use when the user asks for a proposal, a quote, an estimate, or a pitch, or wants to send a client a priced offer.
---

## Adaptasi Muse

Pemicu: dipakai saat pengguna meminta disusunkan proposal penawaran jasa atau produk usaha sampingannya untuk klien tertentu yang namanya jelas, berdasarkan kebutuhan yang benar benar diminta klien, lengkap dengan harga dan langkah berikutnya. Dipanggil dengan bahasa Indonesia biasa, tanpa perintah garis miring.

Konteks wajib: keluaran berbahasa Indonesia untuk pasar Indonesia, semua harga dalam Rupiah dan ditampilkan beserta dasar hitungannya. Harga tidak pernah dikarang: setiap harga dihitung dari dasar yang jelas atau diberikan pengguna. Proposal adalah draf untuk ditinjau pengguna dan tidak dikirim atas nama pengguna.

Catatan kedinasan: usaha sampingan ini dijalankan di luar tugas kedinasan pengguna sebagai ASN, dan skill ini tidak dipakai untuk klien yang sedang berurusan dinas dengan kantor pengguna.

Urutan pakai: skill ini untuk proposal penawaran jasa dan produk; PRD aplikasi tetap prd; spesifikasi teknis pengadaan dan telaah dokumen pengadaan pemerintah tetap wilayah contract-review dan dokumen dinas; token-saver tetap berlaku untuk gaya keluaran, termasuk larangan em dash.

# Proposal Builder

## When to use this skill

Use this skill when the user asks for a proposal, a quote, an estimate, or a pitch for a named client. It covers a priced proposal based on a discovery conversation or a brief, with options and a clear next step.

Do NOT use this skill to:
- Write a proposal for a client you do not know.
- Invent a price.
- Promise a result you cannot support.
- Write a generic proposal that could be sent to anyone.

## Inputs

Before you start, confirm:

1. **The client** — name, business, and contact.
2. **What they asked for** — the brief, the discovery notes, or the conversation. What problem are they trying to solve?
3. **What the user sells** — and what is in scope / out of scope.
4. **The price** — or enough to calculate it (see `reference/pricing_method.md`). If the user does not know the price, help them calculate it — do not invent one.
5. **The options** — does the user want one price, or two / three options?
6. **The next step** — what the user wants the client to do (sign, reply, book a call).

If the user does not have a brief or discovery notes, help them gather them first (see `reference/discovery_extraction.md`). Do not write a proposal from a vague brief.

## Constraints

- Do not invent a price. Every price must be calculated or given by the user, with the basis shown.
- Do not invent scope. If the user has not said what is included, ask.
- Do not promise a result you cannot support.
- Do not write a generic proposal. Name the client, their problem, and the specific offer.
- Keep the proposal short. A proposal should be readable in one sitting — use `reference/proposal_structure.md`.
- Do not send the proposal on the user's behalf. Draft it; do not send it.

## How to use this skill

### Step 1 — Extract from discovery

Use `reference/discovery_extraction.md` to extract the client's problem, goals, constraints, and decision criteria from the discovery notes or brief. Confirm the extraction with the user before drafting.

### Step 2 — Structure the proposal

Use `reference/proposal_structure.md`. A proposal has:

1. The client's problem, in their words.
2. The proposed solution, in plain language.
3. What is included / not included.
4. Price and options.
5. Timeline.
6. Next step.

### Step 3 — Price it

Use `reference/pricing_method.md`. Show the calculation, not just the total. If there are options, price each one separately.

### Step 4 — Draft the proposal

Use `reference/output_template.md`. Draft the proposal in the client's language, not the user's internal language. Keep it short.

### Step 5 — Check it

Check the proposal against the quality checks below. If it fails, fix it before delivering.

## How to use the references

| Reference | Use when |
|---|---|
| `reference/discovery_extraction.md` | Extracting the client's problem and goals from discovery. |
| `reference/proposal_structure.md` | Structuring the proposal. |
| `reference/pricing_method.md` | Pricing the proposal. |
| `reference/output_template.md` | Drafting the proposal. |
| `reference/gotchas.md` | You are unsure about a detail. |

## Quality checks

Before delivering, check:

- [ ] The client is named, and their problem is stated in their words.
- [ ] The proposal is specific to this client — it would not work for another client.
- [ ] Every price is calculated or given by the user, with the basis shown.
- [ ] Scope is clear: what is included and what is not.
- [ ] There is one clear next step.
- [ ] The proposal is short enough to read in one sitting.
- [ ] No result is promised that cannot be supported.
- [ ] The proposal is a draft — it has not been sent.

## Failure modes

- **Vague brief**: If the brief is vague, help the user gather discovery first. Do not write a proposal from a vague brief.
- **No price**: If the user does not know the price, help them calculate it. Do not invent one.
- **The client wants something the user cannot do**: Say so, and do not write a proposal for it.
- **The user wants a generic proposal**: Say no, and offer a specific proposal for a named client instead.

## Changelog

- 2026-11-04: v2 — added references (`discovery_extraction.md`, `proposal_structure.md`, `pricing_method.md`, `output_template.md`, `gotchas.md`).
- 2026-07-07: v1 — initial skill.
