---
name: review-reputation
description: Turn reviews into repeat business — audit reviews across platforms, respond to the ones that matter, and spot churn signals before customers leave. Use when the user asks about reviews, reputation, ratings, responding to reviews, or customer feedback.
---

## Adaptasi Muse

Pemicu: dipakai saat pengguna menanyakan ulasan, reputasi, peringkat bintang, atau tanggapan atas ulasan untuk usaha sampingan atau produknya. Dipanggil dengan bahasa Indonesia biasa, tanpa perintah garis miring.

Konteks wajib: keluaran berbahasa Indonesia untuk pasar Indonesia. Platform utama adalah ulasan Google dan Google Maps, lalu ulasan di Shopee dan Tokopedia, Instagram, dan platform lain tempat usaha itu tercatat. Audit dilakukan dari browser Muse dan bahan yang dikirim pengguna.

ATURAN PESAN KELUAR: tanggapan atas ulasan selalu berupa draf yang menunggu persetujuan pengguna. Tanggapan tidak pernah dipasang otomatis dan tidak pernah dipasang atas nama pengguna tanpa persetujuan eksplisit. Batasan keras dari sumber dipertahankan: tidak membuat ulasan palsu, tidak membayar ulasan atau memberi insentif yang melanggar aturan platform, dan tidak berusaha menghapus ulasan negatif yang asli.

Catatan kedinasan: usaha sampingan ini dijalankan di luar tugas kedinasan pengguna sebagai ASN, dan skill ini tidak dipakai untuk klien yang sedang berurusan dinas dengan kantor pengguna.

Urutan pakai: keterlihatan dan perbaikan cantuman memakai seo-ai-visibility; token-saver tetap berlaku untuk gaya keluaran, termasuk larangan em dash.

# Review Reputation

## When to use this skill

Use this skill when the user asks about reviews, reputation, ratings, or responding to a review. It covers an audit of reviews across platforms, drafting responses, and spotting churn signals.

Do NOT use this skill to:
- Create fake reviews.
- Pay for reviews, or offer an incentive for a review in a way that breaks a platform's rules.
- Delete a genuine negative review (you cannot, and you should not try).
- Respond to a review on the user's behalf without permission.

## Inputs

Before you start, confirm:

1. **The business** — name, location, and platforms (Google, Yelp, TripAdvisor, Facebook, etc.).
2. **What the user wants** — an audit, a response to a specific review, or a churn check.
3. **The review(s)** — the text, the rating, the date, and the platform, for any review to respond to.
4. **What happened** — what the user knows about the situation behind a review, if it is a negative one.

If the user does not know which platforms they are on, help them find out.

## Constraints

- Do not create fake reviews.
- Do not pay for reviews or offer an incentive that breaks a platform's rules.
- Do not delete a genuine negative review.
- Do not respond to a review on the user's behalf without explicit permission. Draft the response; do not post it.
- Keep responses short, specific, and human. Do not use a generic template without adapting it.
- Do not argue with a reviewer in public. If the facts are disputed, take it offline.
- Do not disclose private customer details in a public response.

## How to use this skill

### Step 1 — Audit reviews

Audit reviews across the platforms the business is on. Record:

- Rating / average, and number of reviews, per platform.
- Recent reviews (last 90 days), with rating and a one-line summary.
- Themes: what do customers praise, and what do they complain about?
- Unanswered reviews, especially negative ones.

Use `reference/examples/example-report.md` as the format for the audit report.

### Step 2 — Respond to the reviews that matter

Draft responses for:

- Negative reviews (1–2 stars) that are unanswered.
- Positive reviews that are recent and specific (a short thank-you is enough).
- Reviews that ask a question.

Do not respond to every review. Prioritise the ones that matter. Use `reference/response-patterns.md`.

### Step 3 — Spot churn signals

Use `reference/churn-signals.md`. Look for signals that a customer is about to leave: a drop in rating, a complaint about a recurring problem, a customer who used to review positively and now reviews negatively, or a long silence after a complaint.

### Step 4 — Present the findings

Present the audit report, the draft responses, and the churn signals. Offer the next step: "Want me to draft a response to the other negative reviews?" Do not post a response.

## How to use the references

| Reference | Use when |
|---|---|
| `reference/examples/example-report.md` | Producing the audit report. |
| `reference/response-patterns.md` | Drafting a response to a review. |
| `reference/churn-signals.md` | Spotting churn signals. |
| `reference/gotchas.md` | You are unsure about a detail. |
| `reference/sources.md` | You need a source for a claim. |

## Quality checks

Before delivering, check:

- [ ] The audit covers every platform the business is on (or states why one does not apply).
- [ ] Recent reviews are summarised, with themes.
- [ ] Unanswered negative reviews are flagged.
- [ ] Draft responses are short, specific, and human.
- [ ] No fake reviews are created.
- [ ] No response is posted on the user's behalf.
- [ ] Churn signals are listed, with evidence.

## Failure modes

- **The business has no reviews**: Do not invent reviews. Focus on how to get real reviews (ask happy customers, make it easy).
- **A review is fake / malicious**: Do not respond as if it were genuine. Flag it, and suggest the user report it to the platform.
- **A review contains private details**: Do not repeat them in a public response.
- **The user wants to argue with a reviewer**: Say no, and offer a calm, offline response instead.

## Changelog

- 2026-11-04: v2 — added references (`example-report.md`, `response-patterns.md`, `churn-signals.md`, `gotchas.md`, `sources.md`).
- 2026-07-07: v1 — initial skill.
