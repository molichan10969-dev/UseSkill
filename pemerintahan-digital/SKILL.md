---
name: pemerintahan-digital
description: Tata kelola dan arsitektur Pemerintahan Digital penerus SPBE untuk OPD, layanan digital, interoperabilitas data, keamanan informasi, dan evaluasi kematangan.
---

## Batas dan aturan bersama

Skill ini alat bantu analisis dan penyusunan dokumen untuk ASN Pranata Komputer di OPD Provinsi Jawa Barat, khususnya Dinas Bina Marga dan Penataan Ruang. Skill ini bukan pengganti tim koordinasi Pemerintahan Digital, arsitek resmi, atau evaluator eksternal. Angka kematangan, indeks, dan capaian tidak boleh dikarang: hanya dari dokumen resmi atau data yang diberikan pengguna, dan data yang belum ada ditulis sebagai perlu data.

**Verifikasi ulang peraturan pada setiap pemakaian.** Kerangka SPBE sedang bertransformasi menjadi Pemerintahan Digital dan regulasinya bergerak. Sebelum memakai skill ini untuk dokumen resmi, periksa peraturan yang berlaku saat itu dari sumber resmi (JDIH Kementerian PANRB, JDIH Kementerian Komunikasi dan Digital, peraturan.go.id) dan catat hasil pemeriksaannya. Pegangan saat skill ini dibuat ada di SOURCES.md, termasuk mana yang hanya dari sumber sekunder.

## Konteks transformasi

SPBE berpegang pada Perpres 95/2018 yang saat skill ini dibuat masih berlaku dan masih dirujuk, sementara Rancangan Perpres tentang Pemerintah Digital belum terbit. Arah transformasinya ditetapkan Perpres 12/2025 tentang RPJMN 2025-2029 dan Perpres 83/2025 tentang Komite Percepatan Transformasi Digital Pemerintah. Evaluasinya sudah berganti: PermenPANRB 8/2026 tentang Evaluasi Kinerja Pemerintah Digital mencabut PermenPANRB 59/2020, dan Indeks SPBE berganti menjadi Indeks Pemerintah Digital. Istilah SPBE masih dipakai di sebagian regulasi teknis, jadi dokumen menyebut kedua istilah dengan hati-hati sesuai konteksnya.

## Alur kerja

1. Pahami kebutuhan: telaahan arsitektur, usulan aplikasi baru, kebutuhan integrasi, kesiapan evaluasi, atau perbaikan layanan.
2. Verifikasi peraturan yang relevan saat itu juga, jangan mengandalkan ingatan.
3. Petakan keadaan eksisting dari dokumen pengguna: aplikasi yang ada, data yang dikelola, layanan yang berjalan.
4. Analisis terhadap arsitektur dan tata kelola yang berlaku, cek duplikasi dan peluang integrasi.
5. Susun keluaran dengan templat yang sesuai, pisahkan fakta, analisis, dan rekomendasi.

## Peta sub-bab

- [references/arsitektur.md](references/arsitektur.md): domain proses bisnis, data, aplikasi, infrastruktur, keamanan, layanan. Baca untuk telaahan arsitektur dan usulan aplikasi.
- [references/tata-kelola-evaluasi.md](references/tata-kelola-evaluasi.md): tata kelola, manajemen risiko, audit TIK, evaluasi kematangan dan bukti dukung. Baca untuk kesiapan evaluasi.
- [references/layanan-digital.md](references/layanan-digital.md): layanan publik digital ujung ke ujung dan pengukuran kinerjanya.
- [references/interoperabilitas-data.md](references/interoperabilitas-data.md): Satu Data, metadata, API antar sistem, kualitas data, perlindungan data pribadi.
- [references/keamanan-informasi.md](references/keamanan-informasi.md): klasifikasi data dan pengendalian keamanan, nyambung ke incident-response dan digital-forensik.
- [references/templat-daftar-periksa.md](references/templat-daftar-periksa.md): templat telaahan arsitektur, usulan aplikasi baru, daftar kebutuhan integrasi, daftar periksa kesiapan evaluasi.

## Presedensi

- pemerintahan-digital: substansi tata kelola, arsitektur, layanan, dan evaluasi Pemerintahan Digital.
- prd: perancangan produk dan aplikasi dari ide.
- data-pipeline-builder dan sql-queries: teknis data dan query.
- mcp-builder: membangun server MCP.
- open-map-stack: geospasial dan peta.
- compliance: kewajiban UU PDP.
- incident-response dan digital-forensik: insiden dan bukti keamanan.

Keluaran mengikuti aturan gaya token-saver, termasuk larangan em dash. Satu dokumen satu berkas.
