# Panduan Gambar Teknis 2D dan Model 3D Jembatan

Cara membuat gambar skematik pekerjaan jembatan di Muse. Semua gambar dibangun hanya dari dimensi yang diberikan pengguna atau tertera pada DED yang diserahkan. Dimensi yang belum ada diminta dulu, tidak dikarang.

## Gambar teknis 2D berdimensi (SVG dalam HTML mandiri)

- Satu file HTML mandiri dengan SVG inline, tanpa gambar eksternal. Simpan di ~/workspace/your_files/ dan lampirkan di chat.
- Setiap gambar memuat: kop judul gambar (nama jembatan atau pekerjaan, judul gambar, skala, tanggal, dan label SKEMATIK - BUKAN GAMBAR KERJA), garis dimensi dengan angka dan satuan, label bagian, dan elevasi acuan bila relevan.
- Skala gambar dinyatakan dan konsisten. Bila gambar tidak berskala karena skematik, tulis tidak berskala pada kop.
- Jenis gambar yang didukung:
  - Denah jembatan: garis sumbu, lebar lantai, posisi abutment dan pier, serta arah aliran sungai bila datanya diberikan.
  - Tampak memanjang: bentang, tinggi gelagar, elevasi lantai, elevasi muka air banjir dan dasar sungai dari data yang diberikan, serta posisi perletakan.
  - Potongan melintang gelagar: jumlah dan jarak gelagar, tebal pelat lantai, trotoar, dan sandaran.
  - Detail perletakan dan expansion joint skematik: susunan komponen dan dimensi utama yang diberikan.

## Model 3D jembatan parametrik (Three.js)

- Satu file HTML mandiri memakai Three.js dari CDN, dapat diputar dan dizoom di browser.
- Parameter yang diminta dari pengguna: panjang bentang total dan jumlah bentang, lebar lantai, jumlah dan tinggi gelagar, tinggi dan bentuk pier, serta dimensi abutment. Model dibangun hanya dari parameter itu.
- Tampilkan label dimensi utama dan label SKEMATIK - BUKAN GAMBAR KERJA pada halaman model.
- Model 3D adalah alat visualisasi dan review kewajaran, bukan model BIM dan bukan dasar pengukuran volume. Volume tetap dihitung dari gambar dan dimensi tertulis.

## File DXF

Hanya dibuat bila pengguna meminta dan menyetujui pemasangan perkakas ezdxf terlebih dahulu. Tanpa persetujuan itu, keluaran gambar berhenti pada HTML dan SVG.

## Label dan penanda

- Semua gambar dan model diberi label SKEMATIK - BUKAN GAMBAR KERJA, kecuali dimensinya persis dari DED yang diberikan pengguna. Walaupun persis dari DED, gambar tetap disertai penanda wajib skill: alat bantu review dan gambar skematik, bukan pengganti konsultan perencana, insinyur berlisensi, atau persetujuan teknis pejabat berwenang.
- Sumber dimensi dicantumkan pada kop atau catatan gambar, misalnya nomor lembar DED atau data yang diberikan pengguna beserta tanggalnya.
