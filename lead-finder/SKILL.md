---
name: lead-finder
description: Find new leads that actually fit — define the ideal customer, source candidates from public information, score them, and return a ranked list with evidence. Use when the user asks for leads, prospects, new customers, or a target list, or wants to find businesses / people who might buy.
---

## Adaptasi Muse

Pemicu: dipakai saat pengguna meminta dicarikan prospek atau calon pelanggan untuk usaha sampingan atau produknya. Dipanggil dengan bahasa Indonesia biasa, tanpa perintah garis miring.

Konteks wajib: keluaran berbahasa Indonesia untuk pasar Indonesia. Sumber prospek adalah informasi publik yang dibaca lewat browser dan pencarian web Muse, misalnya Google Maps dan Profil Bisnis Google, direktori usaha, situs resmi usaha, Instagram dan TikTok usaha, serta toko di Shopee dan Tokopedia.

ATURAN DATA: pencarian prospek hanya dari sumber publik, tanpa scraping massal dan tanpa membeli data pribadi. Hormati UU Pelindungan Data Pribadi: yang dikumpulkan hanya data kontak bisnis yang memang dipublikasikan pemiliknya untuk keperluan bisnis. Kontak pribadi (nomor pribadi, email pribadi) tidak dicari dan tidak ditebak. Skill ini hanya menemukan prospek; ia tidak menghubungi prospek.

Catatan kedinasan: usaha sampingan ini dijalankan di luar tugas kedinasan pengguna sebagai ASN, dan skill ini tidak dipakai untuk klien yang sedang berurusan dinas dengan kantor pengguna. Prospek yang sedang berurusan dinas dengan kantor pengguna dikeluarkan dari daftar.

Urutan pakai: penyusunan pesan untuk prospek yang sudah ditemukan memakai outreach-composer; riset pesaing tetap competitive-analysis; token-saver tetap berlaku untuk gaya keluaran, termasuk larangan em dash.

# Lead Finder

## When to use this skill

Use this skill when the user asks for new leads, prospects, or a target list — businesses or people who might buy what they sell. It covers finding candidates, checking fit, scoring them, and returning a ranked list with evidence for each lead.

Do NOT use this skill to:
- Find personal contact details (private phone numbers, personal emails) — use public business information only.
- Scrape a website or a database in bulk.
- Contact leads on the user's behalf.
- Promise that a lead will buy.

## Inputs

Before you start, confirm:

1. **What the user sells** — product / service, in one or two sentences.
2. **Who it is for** — the ideal customer, or enough to define one (see `reference/icp_method.md`).
3. **How many leads** — a number, or a range (e.g. 10, 20–30).
4. **Where** — geography, if it matters.
5. **What counts as evidence** — what the user wants to see for each lead (e.g. website, size, recent activity).

If the user cannot define the ideal customer, help them define it first. Do not start searching with a vague brief.

## Constraints

- Use public information only. Do not use private data, purchased lists, or data obtained by scraping in bulk.
- Do not invent a lead. Every lead must be a real business / person you found, with a source.
- Do not invent contact details. If you cannot find a public business contact, say so — do not guess an email address.
- Do not contact leads.
- Keep the list focused. A short list of good fits is better than a long list of maybes.
- Score every lead the same way. Do not promote a lead because it looks interesting.
- If you cannot find enough leads that fit, say so. Do not pad the list.

## How to use this skill

### Step 1 — Define the ideal customer profile (ICP)

Use `reference/icp_method.md` to define the ICP with the user. Confirm:

- Firmographics: size, industry, location.
- Situation: what problem they have, what trigger shows they have it.
- Fit: why the user's product / service fits them.

Do not proceed to sourcing until the ICP is agreed.

### Step 2 — Source candidates

Use `reference/sourcing.md`. Source candidates from public information: business directories, search, industry lists, job postings, news, and similar. Record where each candidate came from.

Do not use a single source for the whole list. Use at least two different kinds of source.

### Step 3 — Score each candidate

Use `reference/scoring.md`. Score each candidate on fit, intent, and reachability. Show the score and the reason for it. Do not include candidates that score below the threshold the user agreed.

### Step 4 — Produce the ranked list

Use `reference/output_template.md`. Return a ranked list, highest score first, with for each lead:

- Name (business / person)
- What they do / size / location
- Why they fit (one or two sentences, with evidence)
- Score
- Public contact / website (if found)
- Source

Include the ICP and the scoring method at the top, so the user can see how the list was built.

### Step 5 — Offer the next step

After the list, offer: "Want me to draft outreach for the top 3?" or "Want me to find more in a different area?" Do not draft outreach unless asked — that is the outreach-composer skill.

## How to use the references

| Reference | Use when |
|---|---|
| `reference/icp_method.md` | Defining the ideal customer profile. |
| `reference/sourcing.md` | Sourcing candidates. |
| `reference/scoring.md` | Scoring candidates. |
| `reference/output_template.md` | Producing the ranked list. |
| `reference/gotchas.md` | You are unsure about a detail (e.g. contact details, scraping, fit). |

## Quality checks

Before delivering, check:

- [ ] The ICP is defined and agreed with the user.
- [ ] Every lead is real, with a public source.
- [ ] Every lead is scored the same way, with the reason shown.
- [ ] No contact details are invented.
- [ ] No lead is contacted.
- [ ] The list is ranked, highest score first.
- [ ] If fewer leads fit than requested, that is stated, not padded.

## Failure modes

- **Vague brief**: If the user cannot say what they sell or who it is for, help them define it. Do not search with a vague brief.
- **Too few leads**: If you cannot find enough fits, say so and suggest a wider geography, a broader ICP, or a different source.
- **A lead looks good but has no evidence**: Do not include it on the strength of a hunch. Either find evidence or leave it out.
- **The user wants personal data**: Say no, and offer public business information instead.

## Changelog

- 2026-11-04: v2 — added references (`icp_method.md`, `sourcing.md`, `scoring.md`, `output_template.md`, `gotchas.md`).
- 2026-07-07: v1 — initial skill.
