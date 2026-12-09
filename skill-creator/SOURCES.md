# Sumber skill

- Repo: anthropics/skills - https://github.com/anthropics/skills
- Folder asal: `skills/skill-creator/`
- Lisensi: Apache License 2.0 - file LICENSE.txt dari folder skill asal disertakan di folder ini.
- Diambil pada 2026-12-09. Yang disalin hanya file teks: SKILL.md, references/schemas.md, agents/grader.md, agents/comparator.md, agents/analyzer.md (prompt teks untuk peran penilai), eval-viewer/viewer.html dan assets/eval_review.html (template HTML teks), dan LICENSE.txt.
- Yang dibuang: seluruh folder `scripts/` dan `eval-viewer/generate_review.py` karena berisi script Python executable. Konsekuensinya dicatat sebagai keterbatasan di bagian adaptasi SKILL.md: langkah eval, benchmark, optimasi deskripsi, dan packaging dikerjakan manual mengikuti instruksi SKILL.md.
- Script yang dibaca untuk review (tidak disalin, tidak dijalankan): scripts/__init__.py, scripts/utils.py, scripts/quick_validate.py, scripts/package_skill.py, scripts/run_eval.py, scripts/run_loop.py, scripts/aggregate_benchmark.py, scripts/generate_report.py, scripts/improve_description.py, dan eval-viewer/generate_review.py. Semuanya Python pustaka standar; run_eval dan run_loop memakai subprocess untuk menjalankan kasus uji eval, generate_review menjalankan server HTTP lokal untuk penampil review, package_skill membuat arsip zip skill. Tidak ada akses jaringan keluar dan tidak ada pengambilan kredensial.
- Adaptasi Muse ada di bagian "Adaptasi Muse" pada SKILL.md.
