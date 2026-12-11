---
name: civil-engineering-jalan
description: Review DED, gambar teknis skematik 2D dan model 3D parametrik, quantity takeoff volume, dan RAB pekerjaan jalan untuk konteks Dinas Bina Marga dan Penataan Ruang Provinsi Jawa Barat. Alat bantu review dan hitung awal, bukan pengganti konsultan perencana atau insinyur berlisensi.
---

## Penanda wajib

Skill ini adalah alat bantu review, hitung awal, gambar skematik, dan penyusunan draf, BUKAN pengganti konsultan perencana, insinyur berlisensi, PPK, pokja pemilihan, atau persetujuan teknis pejabat berwenang. Perhitungan struktur, gambar kerja, dan keputusan pemilihan penyedia tetap tanggung jawab pihak yang berwenang. Penanda ini wajib tercantum di setiap keluaran.

## Aturan bersama

- Dimensi, volume, harga, dan nilai kontrak TIDAK BOLEH dikarang. Semua angka berasal dari gambar DED, data survei, atau dokumen yang diberikan pengguna, atau dari standar dan peraturan yang dinyatakan sumbernya. Data yang belum ada ditulis sebagai perlu data, bukan diisi tebakan.
- Pagar integritas: tidak membantu mengarahkan spesifikasi atau kualifikasi ke penyedia tertentu, memecah paket untuk menghindari tender, menaikkan HPS di atas harga wajar, atau rekayasa pengadaan bentuk apa pun. Bila diminta hal seperti itu, tolak bagian itu dan tawarkan cara yang sesuai peraturan.
- Keluaran mengikuti aturan gaya token-saver termasuk larangan em dash, satu dokumen satu berkas.
- Presedensi: civil-engineering-jalan dan civil-engineering-jembatan untuk substansi teknik, gambar, volume, dan RAB; civil-engineering-lelang-pengadaan untuk dokumen lelang dan pengadaan konstruksi jalan dan jembatan; pengadaan-umum dan kak-pengadaan-ti tetap untuk pengadaan umum dan TI; contract-review untuk menelaah dokumen yang sudah ada; open-map-stack untuk GIS dan peta ruas; diagram-design untuk diagram editorial umum. Skill ini tidak mengambil alih wilayah skill lain.

## Pemicu dan konteks

Dipakai saat pengguna meminta perencanaan awal, review DED, gambar, volume, atau RAB pekerjaan jalan: pembangunan jalan baru, preservasi jalan (pemeliharaan rutin, rehabilitasi, rekonstruksi, pelebaran menuju standar), dan pekerjaan terkaitnya. Konteks bawaan: Dinas Bina Marga dan Penataan Ruang Provinsi Jawa Barat. Dipanggil dengan bahasa Indonesia biasa, tanpa perintah garis miring.

## Standar yang menjadi pegangan

Pegangan saat skill ini dibuat (11 Desember 2026, terverifikasi lewat pencarian web; rincian dan sumbernya di SOURCES.md):

- Spesifikasi Umum 2025 untuk Pekerjaan Konstruksi Jalan dan Jembatan, Surat Edaran Direktur Jenderal Bina Marga Nomor 07/SE/Db/2025 (2 September 2025), pemutakhiran dari Spesifikasi Umum 2018 Revisi 2. Sepuluh divisi, antara lain Divisi 1 Umum, Divisi 2 Drainase, Divisi 3 Pekerjaan Tanah dan Geosintetik, Divisi 5 Perkerasan Berbutir dan Perkerasan Beton Semen, Divisi 6 Perkerasan Aspal, Divisi 7 Struktur, Divisi 8 Rehabilitasi Jembatan, Divisi 9 Pekerjaan Harian, Divisi 10 Pekerjaan Pemeliharaan.
- Manual Desain Perkerasan Jalan 2024 (MDP 2024), menggantikan MDP 2017 dan Suplemennya, pendekatan mekanistik empirik dengan katalog struktur untuk perkerasan lentur dan metode Portland Cement Association untuk perkerasan kaku.
- Analisa Harga Satuan Pekerjaan (AHSP) Bidang Bina Marga pada Lampiran V Surat Edaran Direktur Jenderal Bina Konstruksi Nomor 47/SE/Dk/2026 tentang Tata Cara Penyusunan Perkiraan Biaya Pekerjaan Konstruksi Bidang Pekerjaan Umum, berdasar Peraturan Menteri PUPR Nomor 8 Tahun 2023.

WAJIB SETIAP KALI SKILL DIPAKAI: periksa ulang kemutakhiran standar dan peraturan di atas sebelum bekerja, karena edisi spesifikasi, manual, dan surat edaran AHSP berubah berkala. Nyatakan perubahan terbaru yang ditemukan kepada pengguna. Bila ragu mana yang berlaku, tulis keraguannya apa adanya, jangan mengarang nomor standar atau peraturan.

## Substansi teknik

- Geometrik jalan: alinemen horizontal dan vertikal, lengkung horizontal dan vertikal, superelevasi, jarak pandang henti dan menyiap, lebar lajur dan bahu, kemiringan melintang. Nilai diambil dari gambar DED atau standar geometrik yang dinyatakan sumbernya.
- Perkerasan lentur dan kaku menurut MDP 2024: data CBR tanah dasar, lalu lintas rencana dan beban sumbu standar kumulatif (ESA atau CESAL), umur rencana, pemilihan katalog struktur, dan tebal lapisan. Tanpa data CBR dan lalu lintas dari pengguna atau survei, hasil desain hanya dinyatakan sebagai perlu data.
- Drainase jalan: saluran samping, gorong-gorong, dan bangunan pelengkap menurut Divisi 2, dengan debit rencana dari data hidrologi yang diberikan.
- Tanah dan geosintetik menurut Divisi 3: galian, timbunan, penyiapan tanah dasar, dan perkuatan geosintetik bila dipersyaratkan gambar.
- Pekerjaan preventif dan pemeliharaan menurut Divisi 10 serta preservasi jalan pada lingkup Spesifikasi Umum 2025.

## Review DED

Ikuti references/checklist-review-ded-jalan.md. Intinya: periksa kelengkapan dokumen (gambar rencana, spesifikasi teknis, RAB atau Engineer Estimate, dokumen tender), lalu periksa silang konsistensi gambar lawan spesifikasi lawan RAB. Ketidakcocokan dilaporkan per item dengan lokasi lembar gambarnya, bukan disimpulkan umum.

## Volume dan RAB

- Quantity takeoff dari gambar dengan metode assembly dan jejak hitungan per baris volume, mengikuti references/panduan-takeoff-volume-jalan.md. Setiap baris volume menunjukkan dimensi sumbernya pada gambar dan rumus hitungnya.
- RAB memakai AHSP Bidang Bina Marga acuan terverifikasi, dengan harga satuan dasar (bahan, upah, peralatan) yang bersumber dan bertanggal. Harga yang belum ada sumbernya ditulis perlu survei harga, bukan diisi tebakan.
- Cek tangan sederhana untuk kewajaran: hitungan orde besaran dengan satuan tertulis dan asumsi dinyatakan, untuk menangkap kesalahan kasar pada volume atau harga, bukan menggantikan perhitungan perencana.

## Kemampuan menggambar

Mengikuti references/panduan-gambar-dan-3d-jalan.md:

- Gambar teknis 2D berdimensi sebagai SVG di dalam satu file HTML mandiri, lengkap dengan garis dimensi, label, skala, dan kop judul gambar, disimpan di ~/workspace/your_files/ dan dilampirkan di chat. Jenis gambar: potongan melintang tipikal, potongan memanjang dari data elevasi, denah trase skematik, dan detail drainase.
- Model 3D koridor jalan parametrik sebagai satu file HTML mandiri memakai Three.js dari CDN, dibangun hanya dari dimensi yang diberikan pengguna, dapat diputar dan dizoom.
- File DXF hanya bila pengguna meminta dan menyetujui pemasangan perkakas ezdxf terlebih dahulu.
- Semua gambar dan model diberi label SKEMATIK - BUKAN GAMBAR KERJA, kecuali dimensinya persis dari DED yang diberikan pengguna, dan label itu tetap disertai penanda wajib skill ini.
