# SOURCES

- Repo sumber: mattpocock/skills (https://github.com/mattpocock/skills), folder skills/productivity/teach.
- Commit sumber: de544d8daf3a6da0c6e55fee8b0c136bef0b1b8e (HEAD saat diambil, 11 Desember 2026).
- Lisensi: MIT, Copyright (c) 2026 Matt Pocock. File LICENSE disalin dari repo yang sama.
- Jalur pemasangan: fetch lewat browser tanpa clone, sesuai aturan text-only. Skill kecil, tanpa skrip.

## Inventaris folder sumber pada commit tersebut

- SKILL.md (disalin, dengan bagian Adaptasi Muse ditambahkan di atas teks asli)
- MISSION-FORMAT.md (disalin apa adanya)
- RESOURCES-FORMAT.md (disalin apa adanya)
- LEARNING-RECORD-FORMAT.md (disalin apa adanya)
- agents/openai.yaml (dibuang: metadata antarmuka OpenAI/Codex, tidak dipakai Muse; isinya hanya display_name, short_description, dan policy allow_implicit_invocation)

Catatan: GLOSSARY-FORMAT.md pernah tercatat ada di folder ini pada tinjauan pihak ketiga 29 Oktober 2026, tetapi pada commit de544d8 file itu sudah tidak ada (404 pada halaman blob dan raw), dan SKILL.md saat ini tidak merujuknya. Tidak ada yang disalin untuk file tersebut dan tidak ada pengganti yang dipilih diam diam.

## Tinjauan skrip

Tidak ada skrip, hooks, atau biner di folder sumber. Satu satunya instruksi yang menyentuh eksekusi adalah saran membuka file pelajaran dengan perintah CLI; dalam adaptasi Muse diganti dengan melampirkan file HTML pelajaran di chat.

## Adaptasi Muse

- Tidak ada slash command /teach; skill terpilih dari deskripsi pemicu di skill.yaml.
- Workspace belajar per topik di ~/workspace/belajar/<slug-topik>/ sebagai file teks, menggantikan direktori kerja saat ini.
- Penjelasan dan pelajaran dalam Bahasa Indonesia.
- Presedensi: read-book untuk buku dan paper tertentu, deep-research untuk riset topik, teach untuk belajar topik langkah demi langkah.
- Keluaran mengikuti token-saver termasuk larangan em dash untuk teks ke pengguna; em dash di dalam teks asli upstream dibiarkan apa adanya.
