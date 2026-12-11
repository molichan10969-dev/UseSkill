# Panduan Gambar Teknis 2D dan Model 3D Jalan

Cara membuat gambar skematik pekerjaan jalan di Muse. Semua gambar dibangun hanya dari dimensi yang diberikan pengguna atau tertera pada DED yang diserahkan. Dimensi yang belum ada diminta dulu, tidak dikarang.

## Gambar teknis 2D berdimensi (SVG dalam HTML mandiri)

- Satu file HTML mandiri dengan SVG inline, tanpa gambar eksternal. Simpan di ~/workspace/your_files/ dan lampirkan di chat.
- Setiap gambar memuat: kop judul gambar (nama pekerjaan, judul gambar, skala, tanggal, dan label SKEMATIK - BUKAN GAMBAR KERJA), garis dimensi dengan angka dan satuan, label bagian, dan arah atau STA bila relevan.
- Skala gambar dinyatakan dan konsisten: dimensi pada gambar sebanding dengan dimensi sebenarnya menurut skala yang tertulis. Bila gambar tidak berskala karena skematik, tulis tidak berskala pada kop.
- Jenis gambar yang didukung:
  - Potongan melintang tipikal: lajur, bahu, median, saluran, dan lapisan perkerasan dengan tebal tiap lapisan.
  - Potongan memanjang: profil elevasi tanah asli dan elevasi rencana dari data elevasi per STA yang diberikan, dengan skala vertikal dan horizontal dinyatakan terpisah bila berbeda.
  - Denah trase skematik: garis sumbu jalan, lengkung, dan bangunan pelengkap dari data koordinat atau sketsa yang diberikan.
  - Detail drainase: penampang saluran atau gorong-gorong dengan dimensi dan elevasi dasar.

## Model 3D koridor jalan parametrik (Three.js)

- Satu file HTML mandiri memakai Three.js dari CDN, dapat diputar dan dizoom di browser.
- Parameter yang diminta dari pengguna: panjang segmen, lebar perkerasan dan bahu, jumlah lajur, tebal dan jenis lapisan yang ingin ditampilkan, kemiringan melintang, serta dimensi saluran bila ditampilkan. Model dibangun hanya dari parameter itu.
- Tampilkan label dimensi utama dan label SKEMATIK - BUKAN GAMBAR KERJA pada halaman model.
- Model 3D adalah alat visualisasi dan review kewajaran, bukan model BIM dan bukan dasar pengukuran volume. Volume tetap dihitung dari gambar dan dimensi tertulis.

## File DXF

Hanya dibuat bila pengguna meminta dan menyetujui pemasangan perkakas ezdxf terlebih dahulu. Tanpa persetujuan itu, keluaran gambar berhenti pada HTML dan SVG.

## Label dan penanda

- Semua gambar dan model diberi label SKEMATIK - BUKAN GAMBAR KERJA, kecuali dimensinya persis dari DED yang diberikan pengguna. Walaupun persis dari DED, gambar tetap disertai penanda wajib skill: alat bantu review dan gambar skematik, bukan pengganti konsultan perencana, insinyur berlisensi, atau persetujuan teknis pejabat berwenang.
- Sumber dimensi dicantumkan pada kop atau catatan gambar, misalnya nomor lembar DED atau data yang diberikan pengguna beserta tanggalnya.
