# SOURCES

- Repo: anthropics/knowledge-work-plugins
- URL: https://github.com/anthropics/knowledge-work-plugins/tree/main/data (plugin legal berada di folder legal/ repo yang sama)
- Folder sumber: legal/skills/compliance-check (nama skill sumber: compliance-check)
- Lisensi: Apache 2.0 (lisensi repo; folder skill ini hanya berisi SKILL.md, tidak ada file LICENSE tersendiri di dalamnya)
- Commit yang dipasang: ac1fedc80c3113d3e2dee55b7c5a17ff887d0c25 (isi dibaca dari tampilan Raw pada commit itu, 2026-12-10, lewat rute fetch)
- Tanggal ambil: 2026-12-10
- Metode: rute fetch (isi file dibaca lewat browser, ditulis dengan perangkat file), sesuai aturan pemasangan yang disepakati.

## Pemetaan nama

Instruksi pemasangan menyebut folder legal/skills/compliance. Folder itu tidak ada di repo, baik pada commit ac1fedc maupun di branch main; skill yang dimaksud adalah legal/skills/compliance-check. Pengguna menyetujui pemasangan dari compliance-check pada 2026-12-10, dan di Muse skill ini bernama compliance sesuai nama target pada instruksi.

## Yang disalin dan diadaptasi

- references/gdpr-ccpa-reference.md: materi regulasi dari SKILL.md sumber (ikhtisar GDPR dan CCPA/CPRA, daftar regulasi lain, checklist DPA, penanganan permintaan subjek data, dan dasar pemantauan regulasi), dipindahkan utuh ke references dan diberi penanda tegas bahwa berkas ini hanya referensi pembanding, bukan kerangka utama.
- SKILL.md: alur pemeriksaan sumber dipertahankan (permintaan konteks, tabel ketentuan yang berlaku, persyaratan, area risiko, tindakan, persetujuan, telaah lanjutan), dengan adaptasi wajib sesuai instruksi pengguna: kerangka utama diganti UU Pelindungan Data Pribadi Indonesia (UU No. 27 Tahun 2022) untuk konteks instansi pemerintah dan data warga, dengan fokus praktis inventarisasi data pribadi, dasar pemrosesan, hak subjek data, kewajiban pengendali dan prosesor, dan pemberitahuan kebocoran paling lambat 3 x 24 jam.

## Yang tidak diambil

- Skill lain dari plugin legal (nda-triage yang di folder sumber bernama triage-nda, canned-responses, meeting-briefing) sengaja tidak dipasang atas instruksi pengguna.
- Folder .claude-plugin dan struktur plugin tidak disalin.

## Script

Folder sumber tidak berisi script apa pun. Tidak ada yang ditinjau, disalin, atau dijalankan.
