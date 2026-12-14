---
name: internal-comms
description: A set of resources to help me write all kinds of internal communications, using the formats that my company likes to use. Claude should use this skill whenever asked to write some sort of internal communications (status reports, leadership updates, 3P updates, company newsletters, FAQs, incident reports, project updates, etc.).
license: Complete terms in LICENSE.txt
---

## Adaptasi Muse

Skill ini dari repo anthropics/skills, diadaptasi ke konteks OPD Pemerintah Provinsi Jawa Barat dan Bahasa Indonesia. Penjelasan kepada pengguna dalam Bahasa Indonesia; teks asli dan contoh di bawah dipertahankan dalam Bahasa Inggris sebagai pola struktur.

- Cakupan: memo internal, pengumuman pemeliharaan atau gangguan layanan aplikasi (apa yang terjadi, siapa terdampak, kapan, apa yang harus dilakukan pegawai, kontak), laporan status berkala bidang untuk atasan, dan FAQ sosialisasi.
- Keluaran adalah draf yang disetujui pengguna sebelum dikirim ke grup atau atasan, tidak pernah dikirim otomatis.
- Presedensi: internal-comms untuk komunikasi internal dinas; doc-coauthoring untuk penyusunan dokumen bersama; emails dan copywriting untuk pemasaran usaha sampingan; dokumen resmi bertemplat Dinas Bina Marga mengikuti aturan dokumen resmi yang berlaku.
- Keluaran mengikuti aturan gaya token-saver, termasuk larangan em dash dalam teks ke pengguna.

---


## When to use this skill
To write internal communications, use this skill for:
- 3P updates (Progress, Plans, Problems)
- Company newsletters
- FAQ responses
- Status reports
- Leadership updates
- Project updates
- Incident reports

## How to use this skill

To write any internal communication:

1. **Identify the communication type** from the request
2. **Load the appropriate guideline file** from the `examples/` directory:
    - `examples/3p-updates.md` - For Progress/Plans/Problems team updates
    - `examples/company-newsletter.md` - For company-wide newsletters
    - `examples/faq-answers.md` - For answering frequently asked questions
    - `examples/general-comms.md` - For anything else that doesn't explicitly match one of the above
3. **Follow the specific instructions** in that file for formatting, tone, and content gathering

If the communication type doesn't match any existing guideline, ask for clarification or more context about the desired format.

## Keywords
3P updates, company newsletter, company comms, weekly update, faqs, common questions, updates, internal comms
