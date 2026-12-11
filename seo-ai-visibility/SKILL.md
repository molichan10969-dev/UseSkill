---
name: seo-ai-visibility
description: Get found on Google and in AI answers — audit a small business's online presence, fix the basics, and make its pages easy for search engines and AI systems to cite. Use when the user asks about SEO, Google ranking, being found online, AI search, ChatGPT / AI answers, or visibility.
---

## Adaptasi Muse

Pemicu: dipakai saat pengguna menanyakan SEO, peringkat Google, keterlihatan daring, atau keterlihatan di jawaban AI untuk usaha sampingan atau produknya. Dipanggil dengan bahasa Indonesia biasa, tanpa perintah garis miring.

Konteks wajib: keluaran berbahasa Indonesia untuk pasar Indonesia. Objek audit adalah situs usaha, Profil Bisnis Google dan Google Maps, serta katalog produk di situs, WhatsApp, dan marketplace Shopee dan Tokopedia. Audit dilakukan dari browser Muse dan bahan yang dikirim pengguna; tidak ada ketergantungan pada perangkat berbayar seperti Ahrefs. Penyebutan Google Business Profile pada isi sumber dibaca sebagai Profil Bisnis Google.

Batasan keras dari sumber dipertahankan: tidak menjanjikan peringkat, posisi, atau jumlah pengunjung; tidak melakukan keyword stuffing atau SEO manipulatif; tidak membuat ulasan atau cantuman palsu; tidak menjamin kutipan oleh sistem AI. Pedoman yang dikutip harus pedoman nyata dengan sumbernya, tidak dikarang.

Catatan kedinasan: usaha sampingan ini dijalankan di luar tugas kedinasan pengguna sebagai ASN, dan skill ini tidak dipakai untuk klien yang sedang berurusan dinas dengan kantor pengguna.

Urutan pakai: pengelolaan ulasan dan reputasi memakai review-reputation; produksi konten memakai content-creation; token-saver tetap berlaku untuk gaya keluaran, termasuk larangan em dash.

# SEO & AI Visibility

## When to use this skill

Use this skill when the user asks about SEO, Google ranking, being found online, or being cited in AI answers. It covers an audit, a fix list, and a content refresh — for a website, a Google Business Profile, and a catalogue / product list.

Do NOT use this skill to:
- Promise a ranking, a position, or a number of visitors.
- Do keyword stuffing or other manipulative SEO.
- Create fake reviews or fake listings.
- Guarantee that an AI system will cite the business.

## Inputs

Before you start, confirm:

1. **The business** — name, website, location, and what it sells.
2. **What they want to be found for** — the search terms / questions they want to rank for.
3. **What exists today** — website, Google Business Profile, catalogue / product pages, social profiles.
4. **What the user can change** — can they edit the website, the profile, the catalogue?

If the user does not have a website, say so and focus on the Google Business Profile and other listings.

## Constraints

- Do not promise a ranking or a number of visitors.
- Do not do keyword stuffing or manipulative SEO.
- Do not create fake reviews or listings.
- Do not guarantee AI citation.
- Keep recommendations specific and doable. A recommendation the user cannot act on is not useful.
- Cite sources where a claim is made (e.g. a Google guideline). Do not invent a guideline.

## How to use this skill

### Step 1 — Audit

Use `reference/audit_checklist.md`. Audit the website, the Google Business Profile, and the catalogue. Record what is present, what is missing, and what is wrong. Do not guess — check each item.

### Step 2 — Prioritise

Prioritise the fixes by impact and effort:

- **Quick wins** (high impact, low effort) — do these first.
- **Important** (high impact, higher effort) — plan these.
- **Nice to have** (lower impact) — list them, but do not lead with them.

### Step 3 — Fix the basics

Fix the basics first: title tags, meta descriptions, headings, business name / address / phone (NAP) consistency, and the Google Business Profile. See `reference/audit_checklist.md`.

### Step 4 — Make it citable for AI

Use `reference/ai_visibility.md`. Make pages easy for AI systems to cite: clear facts, a FAQ, structured information, and up-to-date details.

### Step 5 — Refresh content and catalogue

Use `reference/content_rewrite.md` and `reference/catalog_refresh.md`. Refresh the key pages and the catalogue so they are accurate, specific, and up to date.

### Step 6 — Present the findings

Present the audit, the prioritised fix list, and the refreshed content. Do not present a fix list without showing what was checked.

## How to use the references

| Reference | Use when |
|---|---|
| `reference/audit_checklist.md` | Auditing the website, profile, and catalogue. |
| `reference/ai_visibility.md` | Making pages citable for AI answers. |
| `reference/content_rewrite.md` | Refreshing page content. |
| `reference/catalog_refresh.md` | Refreshing a catalogue / product list. |
| `reference/gotchas.md` | You are unsure about a detail. |

## Quality checks

Before delivering, check:

- [ ] The audit covers the website, Google Business Profile, and catalogue (or states why one does not apply).
- [ ] Every fix is specific, doable, and prioritised.
- [ ] No ranking, visitor number, or AI citation is promised.
- [ ] No keyword stuffing or manipulative SEO is recommended.
- [ ] No fake reviews or listings are created.
- [ ] Sources are cited where a claim is made.

## Failure modes

- **No website**: Focus on the Google Business Profile and listings.
- **The user cannot edit the website**: Give them the exact text / changes to give to whoever can.
- **The user wants a guaranteed ranking**: Say no, and explain what SEO can and cannot do.
- **The business is new / has no reviews**: Do not invent reviews. Focus on the basics and on getting real reviews.

## Changelog

- 2026-11-04: v2 — added references (`audit_checklist.md`, `ai_visibility.md`, `content_rewrite.md`, `catalog_refresh.md`, `gotchas.md`).
- 2026-07-07: v1 — initial skill.
