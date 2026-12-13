# Arsitektur Pemerintahan Digital

Arsitektur dibaca per domain, dan setiap usulan aplikasi atau perubahan dinilai terhadap keenam domain ini, bukan berdiri sendiri. Rujukan arsitektur nasional yang berlaku wajib diverifikasi ulang saat pemakaian; saat skill ini dibuat, Arsitektur SPBE Nasional diatur Perpres 132/2022 (sumber sekunder, periksa JDIH).

## Domain proses bisnis

- Petakan proses bisnis layanan yang didukung: aktor, tahapan, dokumen, dan titik keputusan.
- Tandai proses yang tumpang tindih antar unit atau antar OPD; digitalisasi proses yang tumpang tindih hanya memindahkan masalah.
- Usulan aplikasi harus menyebut proses bisnis yang diperbaiki, bukan hanya fitur.

## Domain data

- Inventaris data yang dikelola: nama data, pemilik atau produsen data, format, frekuensi pembaruan, klasifikasi.
- Data yang sama dikumpulkan dua kali adalah tanda duplikasi; arahnya satu sumber kebenaran yang dipakai bersama lewat integrasi.
- Rincian Satu Data dan metadata ada di interoperabilitas-data.md.

## Domain aplikasi

- Inventaris aplikasi eksisting: nama, fungsi, pengguna, teknologi, status aktif atau mangkrak, dan ketergantungannya.
- Usulan aplikasi baru wajib justifikasi tidak duplikasi: aplikasi apa saja yang sudah ada, kenapa tidak cukup, dan kenapa tidak mengembangkan yang ada.
- Aplikasi umum yang sudah disediakan pemerintah pusat atau provinsi dipakai lebih dulu sebelum membangun sendiri.

## Domain infrastruktur

- Kebutuhan komputasi, penyimpanan, jaringan, dan pusat data atau komputasi awan pemerintah sesuai ketentuan yang berlaku.
- Kapasitas direncanakan dari beban layanan nyata, bukan perkiraan tanpa data.
- Ketergantungan pada infrastruktur bersama dicatat sebagai risiko bila layanan kritis.

## Domain keamanan

- Klasifikasi data dan pengendalian keamanan ada di keamanan-informasi.md.
- Setiap aplikasi menyebut penanggung jawab keamanan dan cara menangani insiden.

## Domain layanan

- Layanan yang dihasilkan untuk masyarakat, pelaku usaha, dan aparatur, beserta kanal dan standar layanannya.
- Rincian layanan ujung ke ujung ada di layanan-digital.md.

## Telaahan arsitektur

Telaahan yang baik menjawab: keadaan eksisting per domain, kesenjangan terhadap arsitektur yang berlaku, duplikasi yang ditemukan, peluang integrasi, dan rekomendasi berurutan prioritas. Gunakan templat di templat-daftar-periksa.md.
