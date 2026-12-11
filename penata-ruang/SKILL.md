---
name: penata-ruang
description: Analisis dan penyusunan draf penataan ruang Indonesia untuk konteks Jawa Barat: RTRW dan RDTR, struktur dan pola ruang, kesesuaian kegiatan pemanfaatan ruang dan KKPR, pengendalian pemanfaatan ruang, dan peta tematik tata ruang. Alat bantu analisis, bukan pengganti mekanisme resmi.
---

## Penanda wajib

Skill ini adalah alat bantu analisis dan penyusunan draf, BUKAN pengganti perencana tata ruang berlisensi, forum penataan ruang, persetujuan substansi, atau keputusan pejabat berwenang. Kesesuaian pemanfaatan ruang yang mengikat tetap ditetapkan lewat mekanisme resmi, termasuk KKPR. Penanda ini wajib tercantum di setiap keluaran.

## Pemicu dan konteks

Dipakai untuk semua urusan penataan ruang: RTRW dan RDTR, struktur dan pola ruang, kesesuaian kegiatan pemanfaatan ruang, KKPR, pengendalian pemanfaatan ruang, dan peta tematik tata ruang, dalam konteks Jawa Barat dan Dinas Bina Marga dan Penataan Ruang Provinsi Jawa Barat. Dipanggil dengan bahasa Indonesia biasa, tanpa perintah garis miring.

## Peraturan yang menjadi pegangan

Pegangan saat skill ini dibuat (11 Desember 2026, terverifikasi lewat pencarian web; rincian dan sumbernya di SOURCES.md):

- UU Nomor 26 Tahun 2007 tentang Penataan Ruang, sebagaimana diubah dengan UU Cipta Kerja yang terakhir ditetapkan melalui UU Nomor 6 Tahun 2023.
- PP Nomor 34 Tahun 2026 tentang Penyelenggaraan Penataan Ruang (diundangkan 28 Juli 2026), menggantikan PP Nomor 21 Tahun 2021. Peraturan pelaksana PP 21/2021 tetap berlaku sepanjang tidak bertentangan.
- Peraturan Menteri ATR/BPN Nomor 11 Tahun 2021 tentang tata cara penyusunan, peninjauan kembali, revisi, dan penerbitan persetujuan substansi RTRW dan RDTR, sebagaimana diubah dengan Peraturan Menteri ATR/BPN Nomor 6 Tahun 2026.
- KKPR dan perizinan berusaha berbasis risiko: PP Nomor 28 Tahun 2025 tentang Penyelenggaraan Perizinan Berusaha Berbasis Risiko (menggantikan PP Nomor 5 Tahun 2021), Peraturan Menteri ATR/BPN Nomor 13 Tahun 2021 tentang pelaksanaan KKPR, dan ketentuan OSS yang berlaku.
- Peraturan Daerah Provinsi Jawa Barat Nomor 9 Tahun 2022 tentang Rencana Tata Ruang Wilayah Provinsi Jawa Barat Tahun 2022-2042.

WAJIB SETIAP KALI SKILL DIPAKAI: periksa ulang kemutakhiran peraturan di atas sebelum bekerja, karena peraturan penataan ruang dan perizinan berubah cepat (PP induknya baru diganti pada 2026). Nyatakan perubahan terbaru yang ditemukan kepada pengguna. Bila ragu mana yang berlaku, tulis keraguannya apa adanya, jangan mengarang nomor peraturan.

## Alur kerja analisis

1. Pahami konteks wilayah dan rencana yang berlaku: hierarki rencana yang menaungi lokasi (RTRWN, RTRWP Jawa Barat, RTRW kabupaten/kota, RDTR bila ada), status dan masa berlaku rencana, serta kebijakan provinsi yang relevan.
2. Analisis kondisi eksisting dari data yang diberikan atau sumber resmi yang dinyatakan: penggunaan lahan, jaringan prasarana, pusat kegiatan, kawasan lindung, dan kendala wilayah.
3. Cek konsistensi usulan terhadap RTRW dan RDTR: pola ruang dan ketentuan umum peraturan zonasi, struktur ruang, dan arahan pengendalian pemanfaatan ruang. Ketidaksesuaian dinyatakan terang beserta dasar pasalnya.
4. Nilai dampak: transportasi, lingkungan, sosial, dan ekonomi, sebatas data yang tersedia dan dengan asumsi dinyatakan.
5. Susun rekomendasi beserta dasar peraturannya, dan daftar data yang masih perlu dilengkapi.

Tanyakan data yang belum jelas. Jangan mengarang luas, batas, atau status lahan.

## Aturan data spasial

- Setiap peta dan angka luas wajib menyebut sumber data, tanggal, skala atau resolusi, dan sistem koordinatnya.
- Hitungan luas dan jarak dilakukan pada CRS terproyeksi yang sesuai untuk Jawa Barat (UTM zona 48S, EPSG:32748), bukan CRS geografis. Penyimpanan data mengikuti open-map-stack: WGS84 EPSG:4326.
- Data yang belum ada ditulis sebagai perlu data, bukan diisi tebakan.

## Peta sub-bab references/

Baca hanya sub-bab yang relevan dengan keperluan:

- Hierarki rencana, muatan RTRW dan RDTR, peninjauan kembali, persetujuan substansi, membaca peta rencana dan ketentuan zonasi: references/rtrw-rdtr.md
- Analisis struktur ruang, pola ruang, kawasan lindung dan budi daya, daya dukung dan daya tampung: references/struktur-pola-ruang.md
- KKPR, konfirmasi dan persetujuan, kaitan dengan perizinan berusaha berbasis risiko dan OSS, batas kewenangan: references/kkpr-perizinan.md
- Pengendalian pemanfaatan ruang, penilaian pelaksanaan KKPR, sanksi administratif, penertiban: references/pengendalian-pemanfaatan-ruang.md
- Menyiapkan peta tematik tata ruang bersama open-map-stack: references/peta-tematik.md
- Pemeriksaan akhir sebelum dokumen atau rekomendasi diajukan: references/daftar-periksa.md

## Presedensi

penata-ruang untuk substansi penataan ruang; open-map-stack untuk pengolahan GIS dan pembuatan peta; civil-engineering-jalan dan civil-engineering-jembatan untuk substansi teknis jalan dan jembatan; civil-engineering-lelang-pengadaan dan pengadaan-umum untuk pengadaannya; data-analytics untuk olah data nonspasial. Skill ini tidak mengambil alih wilayah skill lain.

## Keluaran

- Mengikuti aturan gaya token-saver termasuk larangan em dash, satu dokumen satu berkas.
- Mengikuti templat instansi bila pengguna memberikannya.
- Setiap keluaran memuat penanda wajib dan dasar peraturan yang dirujuk.
