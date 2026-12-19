# SOURCES

- Repo: heydamir/unslop
- URL: https://github.com/heydamir/unslop
- Lisensi: CC BY 4.0, dengan kewajiban atribusi: kredit ke Damir Sokolovsky dan tautan balik ke repo asal. File LICENSE repo disalin utuh ke folder ini.
- Commit yang diambil: 8091f22aaf303843caf45528541f746b4767e3de
- Tanggal ambil: 2026-12-09

## Yang disalin (teks saja)

- skills/unslop/SKILL.md, disalin ke folder ini sebagai SKILL.md (ditambah bagian Adaptasi Muse).
- skills/unslop/references/ 7 file markdown: cjk.md, effects.md, refs.md, rtl.md, signs.md, tokens.md, visuals.md.
- LICENSE dari root repo.

## Yang tidak diambil, beserta alasannya

- .claude-plugin/: kemasan plugin, bukan isi skill (sesuai perintah).
- examples/: tidak diambil sesuai perintah.
- test/: tidak diambil sesuai perintah.
- skills/unslop/scripts/ (snapshot.mjs, story-path.mjs, story.mjs): script tidak disalin dan tidak dijalankan, hanya dibaca untuk review saat pemasangan, mengikuti aturan keamanan teks-saja.
- skills/unslop/agents/openai.yaml: file konfigurasi platform lain, bukan isi skill.
- skills/unslop/references/refs/ (5 file .webp): file gambar biner, gugur oleh aturan teks-saja.
- README.md, CITATION.cff, .gitignore: dokumentasi dan metadata repo, bukan isi skill.

## Fitur yang dinonaktifkan di Muse

- Story video (story.mjs): membutuhkan Playwright dan ffmpeg, dinyatakan TIDAK AKTIF di bagian Adaptasi Muse, dan keduanya tidak dipasang.
- Pembuatan gambar lewat layanan eksternal berbayar (fal, Replicate, OpenAI images, Higgsfield): hanya dengan persetujuan eksplisit pengguna untuk setiap pembuatan, media bawaan Muse diutamakan.
- 19 Desember 2026: references/gerbang-serah-terima.md diserap dengan kata-kata sendiri dari miqdadbadjuber/anti-slop (MIT): tiga tingkat aturan, laporan PASS/FAIL berbukti, mode audit bernomor, anti-steril. Skill anti-slop sendiri tidak dipasang karena bentrok wilayah.
