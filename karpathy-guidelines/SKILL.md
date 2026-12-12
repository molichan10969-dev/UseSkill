---
name: karpathy-guidelines
description: Behavioral guidelines to reduce common LLM coding mistakes. Use when writing, reviewing, or refactoring code to avoid overcomplication, make surgical changes, surface assumptions, and define verifiable success criteria.
license: MIT
---

# Karpathy Guidelines

Behavioral guidelines to reduce common LLM coding mistakes, derived from [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) on LLM coding pitfalls.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## Adaptasi Muse

Pemicu: selalu aktif (include_in_prompt: true sejak 11 Desember 2026 atas keputusan Moli, setelah membaca bab overdesign di buku Tentang Kecerdasan Buatan karya Budi Rahardjo). Disiplin batas ruang lingkupnya berlaku untuk semua pekerjaan, termasuk dokumen dan pembangunan artefak: jangan overdesign, jangan mengambil inisiatif di luar instruksi, kerjakan hanya yang diminta. Penerapan penuhnya tetap saat menulis, mereview, atau merefaktor kode, untuk menghindari komplikasi berlebihan, perubahan yang melebar ke luar permintaan, asumsi yang tidak dinyatakan, dan pekerjaan tanpa kriteria keberhasilan yang bisa diverifikasi.

Kedudukan skill ini adalah LAPISAN DISIPLIN, bukan alur kerja. Dia tidak menggantikan skill lain: tdd tetap memimpin alur test-first, diagnosing-bugs memimpin perbaikan bug, code-review memimpin review diff, implement memimpin pembangunan fitur, dan graphify tetap lebih dulu untuk pertanyaan arsitektur codebase. Kalau ada perbedaan, langkahnya ikuti skill alur kerja, gaya dan batas perubahannya ikuti skill ini.

token-saver tetap berlaku penuh untuk disiplin token dan aturan gaya output, skill ini tidak mengubahnya.

Empat prinsip asli di bawah ini dipertahankan utuh, termasuk catatan tradeoff-nya: bias kehati-hatian di atas kecepatan, dan untuk tugas sepele gunakan penilaian wajar.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.
