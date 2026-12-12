# SOURCES

- Repo sumber: VoltAgent/awesome-design-md (https://github.com/VoltAgent/awesome-design-md).
- Commit sumber: 69b1e3d195b71f99e6d718c484871cdcc149dd18 (11 Desember 2026, "Update README").
- Lisensi: MIT, Copyright (c) 2026 VoltAgent. Penyalinan diizinkan; file LICENSE disalin.
- Jalur pemasangan: clone ke /tmp karena jumlah file banyak, sesuai aturan text-only. Hasil clone ditandai pemeriksaan keamanan sistem, sehingga penyalinan berhenti di checkpoint inventaris dan baru dilanjutkan setelah persetujuan text-only eksplisit pengguna pada 11 Desember 2026.

## Inventaris repo sumber (di luar .git)

223 file, total 4,5 MB: 219 file markdown, 2 file yml di .github (templat issue dan FUNDING), LICENSE, dan .gitignore. Folder design-md berisi 134 folder brand, masing-masing satu DESIGN.md (total sekitar 4,1 MB) dan sebagian disertai README.md brand.

## Yang disalin

- 134 file design-md/<brand>/DESIGN.md, diletakkan sebagai references/brands/<brand>.md, apa adanya tanpa diubah.
- LICENSE.

## Yang dibuang

- README.md utama dan CONTRIBUTING.md: dokumentasi repo, substansinya diringkas ke SKILL.md adaptasi.
- README.md per brand (83 file): pengantar singkat per brand, tidak dibutuhkan saat memakai token desainnya.
- .github/ (templat issue, FUNDING.yml) dan .gitignore: infrastruktur repo.
- .git: tidak pernah disalin.

## Tinjauan skrip

Tidak ada skrip, hooks, atau biner di seluruh repo. Isinya murni file teks markdown dan dua file yml konfigurasi GitHub yang tidak disalin. Tidak ada yang dijalankan dari hasil clone.

## Adaptasi Muse

- SKILL.md dan skill.yaml dibuat sendiri dalam Bahasa Indonesia: cara memilih dan memakai acuan brand, indeks 134 brand, aturan hanya membaca file brand yang diminta demi hemat token, batas pemakaian merek, dan presedensi terhadap ui-ux-pro-max, unslop, web-design-guidelines, logo-design, dan diagram-design.
- File brand upstream dibiarkan apa adanya, termasuk em dash di dalamnya; larangan em dash token-saver berlaku untuk teks yang ditujukan ke pengguna.
- Catatan isi: file DESIGN.md adalah analisis gaya dari tampilan publik brand dalam format DESIGN.md (token YAML plus bagian Overview sampai Iteration Guide), bukan pedoman brand resmi. Token bisa tertinggal dari tampilan brand saat ini.
