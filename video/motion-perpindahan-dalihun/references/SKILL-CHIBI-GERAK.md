# Skill Dalihun Chibi Gerak (2.5D Cerita Kampung)

Pakai skill ini setiap membuat video animasi vertikal Dalihun: character chibi outline hitam tebal
(sprite PNG transparan di folder `character/`) berakting di dunia 3D halus terstilisasi (Three.js),
narator laki-laki membuka, dialog antar tokoh, caption 2 kata, render 720×1280 60 fps.

## Cara memanggil (satu frasa per gerbang, jangan digabung)
1. "Buatkan character sheet-nya dulu" → kirim sheet, TUNGGU persetujuan.
2. "Character oke, lanjut background-nya" → background 3D 8 panel zoom out/in, TUNGGU.
3. "Background oke, buat tes geraknya" → tes 15 detik gerak+berbicara+berinteraksi, TUNGGU.
4. "Tes gerak oke, lanjut video penuhnya" → video penuh + master + ringan + thumbnail + paket unggah.
Persetujuan satu tahap BUKAN persetujuan tahap berikut. "Stop dulu" = berhenti saat itu juga.
Character yang bergerak harus sama persis sprite yang disetujui — jangan digambar ulang.

## Urutan kerja
1. Referensi: bila ada video contoh, tonton sungguhan (frame tiap 2 dtk + transkrip audio),
   tulis recount beat-by-beat + detail kecil (angka, istilah, harga, ending payoff) sebelum naskah.
   Samakan alur/urutan/sebab-akibat/ending; dialog kata sendiri; tokoh diganti cast Dalihun.
2. Cast: hanya tokoh yang menggerakkan konflik. Dalihun pemeran utama jangan ditenggelamkan.
   Jangan menambah tokoh/hewan hanya agar ramai.
3. Naskah: hook+setting narator 3 detik pertama ("Di sebuah kampung..."), dialog antar tokoh
   (bukan narasi satu arah), narator penghubung+penutup pertanyaan komentar.
   Greget: akal cerdik Dalihun terlihat, persaingan lawan sepanjang cerita, ending termotivasi
   (mis. ada pembeli lain dulu baru lawan antre membeli). Dalihun tidak harus menang terus.
4. Audio dulu (make_audio.py): voice per tokoh, catat start/durasi tiap baris ke JSON —
   timing animasi, lip-sync, dan caption semua mengacu angka itu.
5. Scene Three.js dari background yang disetujui; sprite billboard anchor kaki (lihat RIG-GERAK.md).
6. Capture frame headless (capture-tes3d.mjs), encode ffmpeg, audit frame, perbaiki, baru kirim.
7. Kirim: file video saja (HTML hanya mesin render), master + ringan (resolusi/fps/durasi sama,
   ±separuh ukuran, jernih), YouTube 1080×1920 ukuran wajar, thumbnail bersih, paket unggah
   YouTube/Instagram/TikTok/Facebook judul "Kenapa ...?" tanpa spoiler. Sebut file mana untuk platform mana.

## Aturan tidak boleh dilanggar (Standar Dira)
- Tanpa watermark/bekas hapusan; warna tajam hidup; plang menyatu seperti asli, tulisan utuh
  safe-area tidak terpotong/tertutup kepala; label istilah terbaca huruf demi huruf.
- Tokoh rapi: wajah smooth, pipi polos tanpa blush, hidung mungil bukan titik/mancung,
  mulut bibir sungguhan bukan garis smile, mata rata tidak melotot dari samping,
  perut rata, tangan mungil terpisah badan berhenti pinggul/paha atas, kaki lengkap menyatu badan.
- Outline hitam tebal di pinggir semua tokoh, terlihat juga di shot lebar. Warna flat bersih.
- Gerak logis tempo normal: jalan langkah bergantian bukan loncat, muka menghadap arah jalan
  (tampak samping saat menyusuri, berbalik saat dialog), lengan berayun berlawanan kaki,
  sol menapak permukaan bayangan kontak rapat — tidak mengapung, tidak tembus tanah.
  Tanpa gerakan lambat berbayang/blend; satu tokoh = satu sosok solid, tidak ada bayangan ganda.
- Objek tidak bertabrakan (tokoh-motor, tokoh-papan, lapak-pohon): beri celah jelas, audit tiap shot.
  Props digenggam benar tidak tembus tangan. Pintu dibuka dulu, tokoh minggir dari objek.
- Suara natural multi-tokoh tidak robot; hanya pembicara mulutnya bergerak (termasuk laki-laki);
  suara-gambar-caption sinkron. Tanpa backsound/suara ganda menutupi narator, tanpa piano berisik.
  Suara hewan natural lembut atau hilangkan.
- Kamera: hook zoom-out reveal lalu stabil saat dialog; jangan zoom tiba-tiba tengah percakapan;
  zoom in benar-benar dekat (tokoh dialog 45–70% tinggi frame, kepala utuh); angle bervariasi
  rendah/tinggi/3-4 samping/diagonal; shot dekat-jauh bergantian.
- Background 3D sungguhan berlapis tajam, gradasi halus bersih tanpa bintik seperti semut,
  rumput diam/bergoyang sangat halus searah angin, background HIDUP (parallax/air/ikan bergerak),
  jangan plate diam demi cepat. Sebab-akibat terlihat bertahap di layar.
- Caping = kerucut landai lebar anyaman, tali lewat belakang rahang bertemu longgar bawah dagu,
  pipi bersih. Topi Juragan tinggi hitam ±0,6× tinggi kepala, brim melingkar, pita emas.
- Audit dan perbaiki SEMUA kekurangan sendiri sebelum kirim; jangan kirim daftar kekurangan
  untuk diperintahkan satu-satu. Jangan sebut final/siap unggah sebelum pengguna menilai.
- Render lama: beri angka konkret (frame selesai/total, menit) dan kabar tahap sebelum ditanya;
  bila jam unggah mendesak kirim dulu versi cepat utuh rapi teraudit, detail menyusul.
