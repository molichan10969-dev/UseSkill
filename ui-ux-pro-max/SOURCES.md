# SOURCES

- Repo: nextlevelbuilder/ui-ux-pro-max-skill
- URL: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- Lisensi: MIT. File LICENSE repo disalin utuh ke folder ini.
- Commit yang diambil: 9ea32acb021f2a8cc1389cc941f9219c75d16e8e
- Tanggal ambil: 2026-12-09
- Folder skill resmi yang dipakai: .claude/skills/ui-ux-pro-max/

## Yang disalin (teks saja, total sekitar 3,2 MB)

- SKILL.md dari folder skill resmi (ditambah bagian Adaptasi Muse).
- references/pro-rules.md dan references/quick-reference.md dari folder skill resmi, disimpan di references/.
- Seluruh data/ dari folder skill resmi (16 file CSV dan JSON: styles, colors, typography, google-fonts, products, ui-reasoning, landing, charts, icons, motion, ux-guidelines, app-interface, react-performance, plus catalog-summary.json, data-provenance.json, google-font-licenses.json, phosphor-icons-upstream.json), disimpan di references/data/.
- 24 file CSV data/stacks/ (angular sampai wpf), disimpan di references/data/stacks/.
- LICENSE dari root repo.

## Script yang hanya dibaca untuk review (tidak disalin, tidak dijalankan)

- scripts/search.py: CLI pencarian BM25 dan generator design system, dibaca bagian kepala dan dokstring penggunaannya.
- scripts/core.py, scripts/design_system.py, scripts/preview.py, scripts/validate_data.py, scripts/reasoning_contract.py: dibaca kepala filenya dan diperiksa pola impornya. Hasil review: murni pustaka standar Python, pemrosesan file lokal, tanpa panggilan jaringan dan tanpa subprocess (satu-satunya pemakaian urllib adalah urllib.parse untuk parsing URL di validate_data.py).
- scripts/tests/: rangkaian uji untuk script di atas, tidak disalin; isinya terlihat dari inventarisasi dan tidak dibaca satu per satu.

## Yang tidak diambil, beserta alasannya

- .claude-plugin/, cli/, gallery/, preview/, projects/, screenshots/: tidak diambil sesuai perintah (kemasan plugin, alat CLI, dan aset tampilan repo).
- scripts/ pada folder skill: hanya untuk review, mengikuti aturan keamanan teks-saja.
- src/ui-ux-pro-max/: pohon sumber skill yang sama dengan folder skill resmi, tidak diduplikasi.
- Skill saudara di .claude/skills/ (ui-styling, slides, design, design-system, brand, banner-design) dan salinannya di cli/assets/skills/: di luar permintaan, hanya ui-ux-pro-max yang dipasang.
- stack/, docs/, .agents/, .github/, skill.json, AGENTS.md, CLAUDE.md, dan semua README terjemahan: dokumentasi dan metadata repo, bukan isi skill.

## Keterbatasan versi data saja

Mesin pencarian BM25 dan generator design system asal tidak berjalan di Muse. Pencarian data dilakukan manual oleh Muse dengan grep dan head atas file di references/data, mengikuti urutan penalaran asli skill ini. Peringkat relevansi hasil manual bisa berbeda dari peringkat BM25 script aslinya, dan fitur script seperti ekspor token otomatis (dtcg/css), dial variance/motion/density numerik, dan pembuatan preview.html diterapkan sebagai pertimbangan manual dalam keluaran, bukan keluaran mesin.
