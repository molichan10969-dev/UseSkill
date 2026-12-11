# SOURCES

- Repo: anthropics/knowledge-work-plugins
- URL: https://github.com/anthropics/knowledge-work-plugins/tree/main/data
- Folder yang diambil: data/skills/sql-queries
- Lisensi: Apache 2.0 (lisensi repo; folder skill ini berisi SKILL.md, tidak ada file LICENSE tersendiri di dalamnya)
- Commit yang dipasang: ac1fedc80c3113d3e2dee55b7c5a17ff887d0c25, sesuai ketetapan pengguna (isi dibaca dari tampilan Raw pada commit itu, 2026-12-10, lewat rute fetch)
- Tanggal ambil: 2026-12-10
- Metode: rute fetch (isi file dibaca lewat browser, ditulis dengan perangkat file), sesuai aturan pemasangan yang disepakati.

## Yang disalin

- SKILL.md pada commit ac1fedc (ditambah bagian Adaptasi Muse: dialek utama PostgreSQL dan SQLite, konteks data OPD dan CSV atau Excel, aturan kredensial dan izin database produksi, tabel presedensi).

## Catatan versi

Isi sql-queries berbeda antar commit. Versi yang beredar di katalog skill pihak ketiga (diambil dari commit lain, 6e2cf60) adalah referensi dialek warehouse yang jauh lebih panjang (Snowflake, BigQuery, Redshift, Databricks, pola window function dan cohort). Versi pada commit ac1fedc yang ditetapkan pengguna lebih ringkas dan berorientasi prinsip (read-only secara bawaan, query berparameter, sadar dialek) dengan cakupan PostgreSQL, MySQL, SQLite, dan SQL Server. Yang dipasang adalah versi commit ac1fedc sesuai ketetapan; perbedaan ini dicatat agar tidak membingungkan di kemudian hari.

## Yang tidak diambil

- Skill lain dari plugin data (data-exploration, data-visualization, statistical-analysis, interactive-dashboard-builder) sengaja tidak dipasang atas instruksi pengguna karena tumpang tindih dengan data-analytics dan kemampuan artifact Muse.
- Folder .claude-plugin dan struktur plugin tidak disalin.

## Script

Folder sumber tidak berisi script apa pun. Tidak ada yang ditinjau, disalin, atau dijalankan.
