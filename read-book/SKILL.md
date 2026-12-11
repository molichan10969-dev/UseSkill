---
name: read-book
description: Read a book end-to-end (or a defined slice) and turn it into durable understanding. Use when the user names a specific book, asks to read a book, or says they have read or are reading a book and wants to extract, discuss, or apply it. Do not use for articles, papers, or videos. Do not extract text from a book to circumvent its copyright protections — do not fetch or extract full texts of copyrighted books.
---

## Adaptasi Muse

Pemicu: dipakai saat pengguna meminta membaca buku, melanjutkan bacaan, membuat catatan buku, mendiskusikan buku, atau membaca paper ilmiah tertentu, dalam Bahasa Indonesia maupun Inggris. Dipanggil dengan bahasa Indonesia biasa, tanpa perintah garis miring.

Sumber teks, urut prioritas:
1. URL karya domain publik (Project Gutenberg, Wikisource termasuk Wikisource Bahasa Indonesia, Internet Archive) yang diambil lewat browser.
2. File milik pengguna yang sudah ada di Google Drive atau Google Docs lewat connector.
3. File yang dikirim pengguna di chat (PDF, EPUB, dan format lain yang didukung perangkat dokumen Muse) hanya bila dua sumber pertama tidak tersedia.

Urutan ini yang berlaku di Muse; tangga sumber pada references/sources.md tetap dipakai untuk penanganan format dan DRM. Untuk buku berhak cipta, satu-satunya sumber sah adalah salinan milik pengguna sendiri, sesuai batas hak cipta di bawah.

DISIPLIN TOKEN, aturan keras: jangan pernah memuat satu buku utuh ke konteks. Baca per bab mengikuti daftar isi; bila tidak ada daftar isi, per blok sekitar 30.000 karakter. Satu langkah sesi hanya memuat satu bab atau satu blok. Ringkasan bab yang sudah dibuat tidak pernah diambil ulang dari sumber, selalu dibaca dari berkas catatan tersimpan.

Berkas kerja per buku di ~/workspace/books/<slug-buku>/:
- progress.md: judul, pengarang, sumber dan tautannya, daftar isi, posisi bab terakhir, tanggal sesi terakhir.
- notes.md: catatan per bab yang terus ditambah.
Di awal setiap sesi, baca progress.md dan tampilkan rekap maksimal tiga baris dari notes.md sebelum melanjutkan.

Empat mode per sesi, pengguna memilih, bawaan adalah catatan:
1. baca santai: sajikan teks bab per segmen pendek (sekitar 800 sampai 1.200 kata per segmen) dengan komentar penghubung ringan; berhenti di akhir setiap segmen dan tunggu kata lanjut.
2. catatan: mode bawaan sumbernya. Per bab hasilkan TL;DR, konsep kunci, kutipan penting (singkat, seperlunya), butir tindakan atau pelajaran praktis, dan kerangka berpikir penulis; simpan ke notes.md. Struktur catatan panjang sumber pada references/output-modes.md menjadi bahan pelengkap mode ini.
3. diskusi: ajukan pertanyaan pemantik dan pertanyaan uji pemahaman berdasarkan bab yang baru dibaca, tanggapi jawaban pengguna, dan catat kesimpulan diskusi ke notes.md.
4. dengarkan: buat rekap audio bab terakhir memakai kemampuan audio Muse (catatan suara untuk rekap singkat, podcast untuk rekap panjang), naskahnya diambil dari notes.md, bukan dari teks sumber.

Mode paper: di luar empat mode buku di atas, paper ilmiah dibaca mengikuti references/paper-mode.md dan berkas kerjanya di ~/workspace/papers/, sedangkan buku tetap di ~/workspace/books/.

Buku berbahasa Inggris: beri glosarium mini per bab (istilah sulit beserta padanan dan penjelasan singkat Bahasa Indonesia) di notes.md; jangan menerjemahkan seluruh bab kecuali diminta.

Batas hak cipta: hanya domain publik, karya berlisensi terbuka, atau salinan milik pengguna sendiri. Jangan mengambil teks lengkap dari situs bajakan. Untuk buku berhak cipta tanpa salinan milik pengguna, tawarkan mode diskusi dan ringkasan berdasarkan catatan atau cuplikan sah yang ia berikan. Kutipan dari teks selalu singkat dan seperlunya.

Penutup buku: bila bab terakhir selesai, gabungkan notes.md menjadi rangkuman utuh satu berkas, tandai buku selesai di progress.md, dan tawarkan langkah lanjutan (dibuatkan podcast rangkuman, atau dipilihkan buku berikutnya).

Urutan pakai: skill ini untuk membaca buku dan terbitan panjang; dokumen kerja dan dokumen dinas tetap skill documents; riset topik umum tetap deep-research; gaya keluaran mengikuti token-saver termasuk larangan em dash.

# Read Book

Read a book end-to-end and turn it into durable understanding — a mental model, not a summary. The default output is a long-form reading notes document: summary, key ideas, mental models, concrete applications, and questions.

## What this skill does

The skill reads a book in full (or a user-defined slice), tracks what it learns, and produces structured reading notes. It:

1. Locates a lawful source for the book (user-owned copy preferred)
2. Reads the whole book (or the slice) at the right fidelity for the output
3. Extracts the book's argument, key ideas, and mental models
4. Produces reading notes in the requested format

## When to use

Use when the user:

- Names a specific book and asks to read it
- Says they have read or are reading a book and wants to extract, discuss, or apply it
- Wants to understand a book's ideas deeply enough to use them

Do not use for articles, papers, or videos — use `deep-research` or `watch-video` instead.

## How to use

### 1. Identify the book and source

Ask the user for the book (title and author if ambiguous) and the source. See `references/sources.md` for the source ladder, format handling, and how to handle DRM.

**Do not fetch or extract full texts of copyrighted books.** The only lawful sources are: a copy the user owns, a public-domain text, or a short excerpt the user pastes. See `references/sources.md`.

### 2. Define the scope

Confirm with the user, or infer from the request:

- **Whole book** (default) or a slice (a part, chapter range, or theme)
- **Purpose:** understand, apply, decide, discuss, write about
- **Output:** reading notes (default), or one of the other modes in `references/output-modes.md`

If the user gave a purpose or output, use it. Otherwise use the defaults and confirm only if the scope is genuinely unclear.

### 3. Read the book

Read the book in full at the fidelity the output needs:

- **For reading notes:** read the whole book (or slice) carefully. Do not skim a 300-page book and call it read.
- **For a quick answer:** read the relevant chapters and say which parts you read.
- **For a decision:** read the chapters bearing on the decision and say what you did not read.

As you read, keep a running note of:

- The book's central argument in one or two sentences
- Each key idea, with the evidence or example the book gives for it
- Mental models: reusable ways of seeing or deciding the book offers
- Concrete applications: what a reader could do differently because of this book
- Points of disagreement or open questions

Read in the order the book presents ideas. Do not jump to the conclusion first — the argument builds.

### 4. Track progress

For books longer than a few chapters, tell the user what you have read so far and what remains. A short progress note after each major section keeps the work visible and lets the user redirect you.

### 5. Produce the output

Default output is reading notes. See `references/output-modes.md` for the reading-notes structure and the other output modes.

**Reading notes structure (default):**

- Book, author, edition if known
- One-paragraph summary of the central argument
- Key ideas, each with the book's evidence or example
- Mental models the book offers
- Concrete applications
- Questions the book raises or leaves open
- What you did not read, if the scope was a slice

Write for the user's purpose. If they want to apply the book, weight applications. If they want to discuss it, weight the argument and its weaknesses.

## Quality notes

- Quote briefly and attribute. Do not reproduce long passages.
- Distinguish the book's claims from your own assessment. Mark your additions as yours.
- Say what you did not read. A note that claims the whole book but read two chapters is worse than useless.
- If the book contradicts something the user believes, say so plainly and show the book's reasoning.
