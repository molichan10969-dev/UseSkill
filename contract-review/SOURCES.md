# SOURCES

- Repo: anthropics/knowledge-work-plugins
- URL: https://github.com/anthropics/knowledge-work-plugins/tree/main/data (plugin legal berada di folder legal/ repo yang sama)
- Folder sumber: legal/skills/review-contract (nama skill sumber: review-contract), dengan legal/skills/legal-risk-assessment/SKILL.md disalin sebagai references/risk-framework.md
- Lisensi: Apache 2.0 (lisensi repo; folder-folder skill ini berisi SKILL.md, tidak ada file LICENSE tersendiri di dalamnya)
- Commit yang dipasang: ac1fedc80c3113d3e2dee55b7c5a17ff887d0c25, sesuai ketetapan pengguna (isi dibaca dari tampilan Raw pada commit itu, 2026-12-10, lewat rute fetch)
- Tanggal ambil: 2026-12-10
- Metode: rute fetch (isi file dibaca lewat browser, ditulis dengan perangkat file), sesuai aturan pemasangan yang disepakati.

## Yang disalin

- references/risk-framework.md: isi legal/skills/legal-risk-assessment/SKILL.md pada commit ac1fedc, utuh.
- SKILL.md: dibangun dari kerangka review-contract pada commit ac1fedc (alur telaah empat langkah, pola klasifikasi hijau-kuning-merah sumbernya, format keluaran, pedoman analisis, dan disiplin verifikasi), dengan adaptasi besar sesuai instruksi pengguna: posisi hukum Amerika Serikat pada naskah sumber dibuang dan kerangkanya diganti telaah kontrak dan dokumen pengadaan pemerintah Indonesia (KAK, spesifikasi teknis, draft kontrak atau SPK, dokumen vendor), lengkap dengan penanda tegas bahwa ini alat bantu telaah awal, bukan nasihat hukum.

## Catatan versi

Di branch main repo saat ini, review-contract sudah berkembang menjadi versi berbasis playbook negosiasi yang jauh lebih panjang. Yang menjadi dasar pemasangan ini adalah versi pada commit ac1fedc yang ditetapkan pengguna, sesuai ketetapan kurasi.

## Yang tidak diambil

- Skill lain dari plugin legal (nda-triage yang di folder sumber bernama triage-nda, canned-responses, meeting-briefing) sengaja tidak dipasang atas instruksi pengguna.
- legal-risk-assessment tidak dipasang sebagai skill tersendiri; isinya masuk sebagai references/risk-framework.md sesuai instruksi.
- Folder .claude-plugin dan struktur plugin tidak disalin.

## Script

Folder sumber tidak berisi script apa pun. Tidak ada yang ditinjau, disalin, atau dijalankan.
