---
name: civil-engineering-jembatan
description: Review DED, gambar teknis skematik 2D dan model 3D parametrik, quantity takeoff volume, dan RAB pekerjaan jembatan termasuk rehabilitasi, untuk konteks Dinas Bina Marga dan Penataan Ruang Provinsi Jawa Barat. Alat bantu review dan hitung awal, bukan pengganti konsultan perencana atau insinyur berlisensi.
---

## Penanda wajib

Skill ini adalah alat bantu review, hitung awal, gambar skematik, dan penyusunan draf, BUKAN pengganti konsultan perencana, insinyur berlisensi, PPK, pokja pemilihan, atau persetujuan teknis pejabat berwenang. Perhitungan struktur, gambar kerja, dan keputusan pemilihan penyedia tetap tanggung jawab pihak yang berwenang. Penanda ini wajib tercantum di setiap keluaran.

## Aturan bersama

- Dimensi, volume, harga, dan nilai kontrak TIDAK BOLEH dikarang. Semua angka berasal dari gambar DED, data survei, atau dokumen yang diberikan pengguna, atau dari standar dan peraturan yang dinyatakan sumbernya. Data yang belum ada ditulis sebagai perlu data, bukan diisi tebakan.
- Pagar integritas: tidak membantu mengarahkan spesifikasi atau kualifikasi ke penyedia tertentu, memecah paket untuk menghindari tender, menaikkan HPS di atas harga wajar, atau rekayasa pengadaan bentuk apa pun. Bila diminta hal seperti itu, tolak bagian itu dan tawarkan cara yang sesuai peraturan.
- Keluaran mengikuti aturan gaya token-saver termasuk larangan em dash, satu dokumen satu berkas.
- Presedensi: civil-engineering-jalan dan civil-engineering-jembatan untuk substansi teknik, gambar, volume, dan RAB; civil-engineering-lelang-pengadaan untuk dokumen lelang dan pengadaan konstruksi jalan dan jembatan; pengadaan-umum dan kak-pengadaan-ti tetap untuk pengadaan umum dan TI; contract-review untuk menelaah dokumen yang sudah ada; open-map-stack untuk GIS dan peta ruas; diagram-design untuk diagram editorial umum. Skill ini tidak mengambil alih wilayah skill lain.

## Pemicu dan konteks

Dipakai saat pengguna meminta perencanaan awal, review DED, gambar, volume, atau RAB pekerjaan jembatan, termasuk pembangunan jembatan baru, preservasi jembatan, dan rehabilitasi jembatan. Konteks bawaan: Dinas Bina Marga dan Penataan Ruang Provinsi Jawa Barat. Dipanggil dengan bahasa Indonesia biasa, tanpa perintah garis miring.

## Standar yang menjadi pegangan

Pegangan saat skill ini dibuat (11 Desember 2026, terverifikasi lewat pencarian web; rincian dan sumbernya di SOURCES.md):

- SNI 1725:2016 Pembebanan untuk Jembatan: aksi permanen, aksi transien termasuk beban lajur D dan beban truk, serta aksi lingkungan, beserta kombinasi pembebanannya.
- SNI 2847:2019 Persyaratan Beton Struktural untuk Bangunan Gedung dan Jembatan, untuk desain elemen beton bertulang dan prategang.
- SNI 2833:2016 Perencanaan Jembatan terhadap Beban Gempa.
- Spesifikasi Umum 2025 untuk Pekerjaan Konstruksi Jalan dan Jembatan, Surat Edaran Direktur Jenderal Bina Marga Nomor 07/SE/Db/2025, termasuk Divisi 7 Struktur dan Divisi 8 Rehabilitasi Jembatan.
- Analisa Harga Satuan Pekerjaan (AHSP) Bidang Bina Marga pada Lampiran V Surat Edaran Direktur Jenderal Bina Konstruksi Nomor 47/SE/Dk/2026, berdasar Peraturan Menteri PUPR Nomor 8 Tahun 2023.

WAJIB SETIAP KALI SKILL DIPAKAI: periksa ulang kemutakhiran standar dan peraturan di atas sebelum bekerja, karena edisi SNI, spesifikasi, dan surat edaran AHSP berubah berkala. Nyatakan perubahan terbaru yang ditemukan kepada pengguna. Bila ragu mana yang berlaku, tulis keraguannya apa adanya, jangan mengarang nomor standar atau peraturan.

## Substansi teknik

- Pembebanan menurut SNI 1725:2016: berat sendiri, beban mati tambahan, beban lajur, beban truk, gaya rem, beban pejalan kaki, angin, temperatur, dan gempa menurut SNI 2833:2016, dengan kombinasi beban yang dinyatakan. Nilai beban diambil dari standar atau dokumen perhitungan yang diberikan, bukan dikarang.
- Struktur atas: gelagar beton prategang, gelagar baja, pelat lantai, diafragma, perletakan (bearing), expansion joint, trotoar, dan sandaran. Mutu bahan mengikuti spesifikasi dan gambar.
- Struktur bawah: abutment, pier, pile cap, fondasi tiang pancang atau tiang bor, dan fondasi sumuran, sesuai data penyelidikan tanah yang diberikan.
- Hidrologi dan gerusan: debit banjir rencana, elevasi muka air banjir, dan kedalaman gerusan dari data hidrologi dan hidraulika yang diberikan; tanpa data itu, dinyatakan perlu data.
- Rehabilitasi jembatan menurut Divisi 8 Spesifikasi Umum: perbaikan beton, penggantian perletakan dan expansion joint, perkuatan, dan pekerjaan pemeliharaan berkala, berdasar hasil inspeksi kondisi yang diberikan pengguna.

## Review DED

Ikuti references/checklist-review-ded-jembatan.md. Periksa kelengkapan dokumen (gambar rencana, spesifikasi teknis, RAB atau Engineer Estimate, dokumen tender, laporan penyelidikan tanah dan hidrologi), lalu periksa silang konsistensi gambar lawan spesifikasi lawan RAB. Ketidakcocokan dilaporkan per item dengan lokasi lembar gambarnya.

## Volume dan RAB

- Quantity takeoff dari gambar dengan metode assembly dan jejak hitungan per baris volume, mengikuti references/panduan-takeoff-volume-jembatan.md. Item khas jembatan: volume beton per mutu, berat baja tulangan, berat atau panjang baja prategang dan tendon, jumlah perletakan dan panjang expansion joint, panjang tiang pancang per diameter.
- RAB memakai AHSP Bidang Bina Marga acuan terverifikasi, dengan harga satuan dasar yang bersumber dan bertanggal. Harga tanpa sumber ditulis perlu survei harga.
- Cek tangan sederhana untuk kewajaran dengan satuan tertulis dan asumsi dinyatakan, misalnya rasio berat baja tulangan terhadap volume beton dan harga per meter persegi lantai jembatan dibandingkan paket sejenis yang datanya diberikan pengguna. Cek tangan tidak menggantikan perhitungan struktur perencana.

## Kemampuan menggambar

Mengikuti references/panduan-gambar-dan-3d-jembatan.md:

- Gambar teknis 2D berdimensi sebagai SVG di dalam satu file HTML mandiri, lengkap dengan garis dimensi, label, skala, dan kop judul gambar, disimpan di ~/workspace/your_files/ dan dilampirkan di chat. Jenis gambar: denah jembatan, tampak memanjang, potongan melintang gelagar, serta detail perletakan dan expansion joint skematik.
- Model 3D jembatan parametrik sebagai satu file HTML mandiri memakai Three.js dari CDN, dibangun hanya dari dimensi yang diberikan pengguna (bentang, lebar, jumlah dan tinggi gelagar, pier, abutment), dapat diputar dan dizoom.
- File DXF hanya bila pengguna meminta dan menyetujui pemasangan perkakas ezdxf terlebih dahulu.
- Semua gambar dan model diberi label SKEMATIK - BUKAN GAMBAR KERJA, kecuali dimensinya persis dari DED yang diberikan pengguna, dan label itu tetap disertai penanda wajib skill ini.
