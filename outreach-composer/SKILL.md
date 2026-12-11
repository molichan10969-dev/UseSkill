---
name: outreach-composer
description: Write outreach that sounds like a person, not a template — short, specific emails and messages for a named lead, with a clear ask and a follow-up sequence. Use when the user asks for a cold email, outreach, a follow-up, or a message to a prospect, or wants to contact a lead.
---

## Adaptasi Muse

Pemicu: dipakai saat pengguna meminta disusunkan pesan pendekatan untuk prospek tertentu dari usaha sampingan atau produknya: pesan pertama, pesan tindak lanjut, atau urutan pendek sampai tiga sentuhan. Dipanggil dengan bahasa Indonesia biasa, tanpa perintah garis miring.

Konteks wajib: keluaran berbahasa Indonesia untuk pasar Indonesia. Kanal utama adalah WhatsApp, lalu Instagram dan email. Batas panjang dari sumber berlaku: pesan WhatsApp di bawah 60 kata, email di bawah 125 kata. Kaitan (hook) harus fakta nyata yang bisa diamati tentang prospek itu; bila tidak ada, katakan terus terang dan jangan mengarang.

ATURAN PESAN KELUAR: keluaran skill ini selalu berupa draf yang menunggu persetujuan pengguna. Pesan tidak pernah terkirim otomatis dan tidak pernah dikirim atas nama pengguna tanpa persetujuan eksplisit untuk pesan itu. Skill ini bukan untuk pesan massal.

Catatan kedinasan: usaha sampingan ini dijalankan di luar tugas kedinasan pengguna sebagai ASN, dan skill ini tidak dipakai untuk klien yang sedang berurusan dinas dengan kantor pengguna.

Urutan pakai: pencarian prospek memakai lead-finder; perapihan gaya bahasa umum tetap humanizer; token-saver tetap berlaku untuk gaya keluaran, termasuk larangan em dash.

# Outreach Composer

## When to use this skill

Use this skill when the user asks for outreach — a cold email, a follow-up, or a message to a prospect. It covers a single message and a short sequence (up to 3 touches). It does not cover bulk email, mass campaigns, or contacting a list.

Do NOT use this skill to:
- Send bulk / mass email.
- Write outreach for a lead you have not verified.
- Contact someone on the user's behalf.
- Write misleading or deceptive outreach.

## Inputs

Before you start, confirm:

1. **The lead** — who it is for, what they do, and why they are a fit (from lead-finder, or from the user).
2. **What the user sells** — in one or two sentences.
3. **The specific hook** — the one specific thing about this lead that makes the message personal (a recent post, a hiring move, a review, a new location). If there is no hook, say so — do not invent one.
4. **The ask** — what the user wants the lead to do (a call, a reply, a visit).
5. **The channel** — email, LinkedIn, WhatsApp / text, or other. If the user does not say, ask.
6. **The user's voice** — how they normally write. If you do not know it, ask for an example or keep it neutral and plain.

## Constraints

- Keep it short. A cold email should be under 125 words. A LinkedIn message should be under 100 words. A text / WhatsApp message should be under 60 words.
- Be specific. Name the lead, their business, and the hook. Generic outreach is ignored.
- Do not invent a hook. If you cannot find a specific hook, say so and write a message without one, or ask the user for one.
- Do not make claims the user cannot support (e.g. "we are the best", "guaranteed results").
- Do not use clickbait subject lines, all caps, or excessive punctuation.
- Do not contact the lead on the user's behalf. Draft the message; do not send it.
- Use the slop test (see `reference/slop_test.md`) before delivering.

## How to use this skill

### Step 1 — Confirm the lead and the hook

Confirm the lead, what they do, and why they fit. Find a specific hook — one observable fact about this lead. If there is no hook, say so.

### Step 2 — Choose the sequence

Use `reference/sequence_patterns.md`. A typical sequence is 3 touches:

1. First message — the hook, the offer, the ask.
2. Follow-up (3–5 days later) — a short bump, with one new piece of value or a different angle.
3. Break-up / close (7–10 days later) — a short close, with a clear way to say no.

Do not write more than 3 touches unless the user asks.

### Step 3 — Draft the message

Use `reference/output_template.md`. Draft a message that:

- Opens with the hook, in the first line.
- Says what the user sells, in one sentence.
- Makes one clear ask.
- Is short (see Constraints).
- Sounds like the user, not like a template.

### Step 4 — Run the slop test

Use `reference/slop_test.md`. Check the draft against the slop test before delivering. If it fails, rewrite it.

### Step 5 — Present the message

Present the draft with the subject line (if email), the message, and the follow-up sequence if requested. Offer to adjust the tone or the ask. Do not send it.

## How to use the references

| Reference | Use when |
|---|---|
| `reference/output_template.md` | Drafting the message. |
| `reference/sequence_patterns.md` | Choosing a sequence. |
| `reference/slop_test.md` | Checking the draft before delivering. |
| `reference/gotchas.md` | You are unsure about a detail. |

## Quality checks

Before delivering, check:

- [ ] The message is short (email <125 words, LinkedIn <100, text <60).
- [ ] The hook is specific and real — not invented.
- [ ] The message names the lead and their business.
- [ ] There is one clear ask.
- [ ] No unsupported claims are made.
- [ ] The slop test passes.
- [ ] The message is a draft — it has not been sent.

## Failure modes

- **No hook**: If there is no specific hook, say so. Do not invent one.
- **The user wants bulk outreach**: Say no, and offer a single message or a short sequence for a named lead instead.
- **The lead is not verified**: If the lead has not been verified, say so and do not write outreach for them.
- **The user wants a deceptive message**: Say no.

## Changelog

- 2026-11-04: v2 — added references (`output_template.md`, `sequence_patterns.md`, `slop_test.md`, `gotchas.md`).
- 2026-07-07: v1 — initial skill.
