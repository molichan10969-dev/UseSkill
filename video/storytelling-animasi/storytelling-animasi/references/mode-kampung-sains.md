# Mode kampung-sains dan buku-jadi-video

Dua format yang terbukti dibuat lokal pada 2026-12-18 sampai 2026-12-19. Keduanya tetap di bawah skill storytelling-animasi, jangan dibuat skill terpisah supaya tidak bentrok.

## Mode kampung-sains (cerita kampung panjang berkonsep sains)

Format vertikal 75 sampai 110 detik. Pelajaran dari koreksi pengguna 2026-12-19: gambar 3D diam yang hanya di-zoom ditolak ("jelek tidak bergerak"), dan stickman polos tanpa latar juga kurang. Kombinasi yang ia minta: **tokoh yang benar-benar bergerak per frame** (tangan mengayun menyiram, badan bergoyang, ekspresi berubah, bayangan tanah untuk kedalaman) **di atas latar berefek 3D dengan sudut kamera berganti-ganti per adegan** (wide, low angle close-up pagar, aerial tampak atas, senja, diagram tanah), latar digerakkan push-in dan pan perlahan, ditambah efek animasi per frame (air menetes, buah berjatuhan, hujan, koin, papan tanda muncul). Gaya tokoh yang ia tunjuk dari reel GarisPustaka pada 2026-12-19: chibi kepala besar, outline hitam tebal, mata titik, rambut besar, badan kecil berbaju lengkap, gaya potongan kertas datar di atas latar 3D. Desain tokohnya dibuat orisinal mengikuti gaya itu, bukan menyalin tokoh channel tersebut. Jangan menukar satu sumbu dengan sumbu lain diam-diam: gerak tokoh dan tampilan 3D harus sama-sama ada, atau sampaikan batasnya sebelum render penuh. Bila pengguna meminta tokoh benar-benar berakting bergerak, jelaskan jalur generator video eksternal (Google Flow, Kling, Runway) karena generasi video Muse tidak tersedia untuk akunnya.

Alur baku, isi selalu karangan orisinal:

1. Hook aksi aneh 0 sampai 7 detik: tokoh melakukan hal yang tampak merugikan dirinya untuk tetangga.
2. Aturan kampung yang membuat aksi itu masuk akal, ditampilkan sebagai papan tanda.
3. Tetangga senang dan membantu, perubahan perlahan terlihat.
4. Konflik dan duel eskalasi angka yang jelas, misalnya 2 lawan 10 lawan 1.000, ditampilkan sebagai papan angka.
5. Payoff pertama, lalu nama konsep sainsnya disebut dan dijelaskan dengan diagram satu adegan.
6. Keuntungan tokoh utama, serangan balik tetangga yang lebih besar.
7. Twist kedua: serangan balik itu justru memperbesar keuntungan tokoh utama.
8. Punchline tetangga jadi pemasok gratis, ditutup ajakan memilih tim di komentar dan kalimat yang menyambung ke hook.

Produksi: narasi orang ketiga Bahasa Indonesia 130 sampai 150 kata per menit, caption satu kata putih tebal outline hitam di sekitar 65 sampai 75 persen tinggi frame, musik latar pelan orisinal atau berlisensi, empat gambar 3D utama dipakai ulang dengan crop dan zoom berbeda per beat bila gambar per adegan belum dibuat, dan sampaikan keterbatasan itu apa adanya. Format dan alur boleh dipelajari dari video contoh, naskah, judul persis, dan tokoh khasnya tidak boleh disalin; ganti benda, tanaman, atau usaha dan tulis ulang dengan kata sendiri.

Contoh terverifikasi: tes 05 bunga untuk lebah tetangga (polinasi, gambar diam zoom, ditolak karena tidak bergerak), tes 06 rambutan tetangga stickman (animasi per frame, latar datar), tes 07 rambutan tetangga 3D (gambar 3D plus efek, ditolak karena tokoh diam), tes 08 rambutan stickman di latar 3D multi-angle (kombinasi yang diminta). Berkas di ~/workspace/your_files/cerita-kampung-tes-05 sampai tes-08.

## Format buku-jadi-video (whiteboard explainer)

Satu gagasan buku per video vertikal 30 sampai 40 detik. Naskah 60 sampai 75 kata ditulis ulang dengan kata sendiri, hook pertanyaan pilihan, pembalikan di tengah, rumus penutup, judul dan penulis buku disebut di deskripsi, tidak menyalin kalimat atau kutipan panjang.

Gerakan tangan yang sudah dikoreksi pengguna berurutan dan menjadi baku:

- Tangan fotorealistik memegang spidol benar-benar bergerak menggambar, bukan menempel diam.
- Sapuan mengikuti objek dan hurufnya, objek demi objek dari atas ke bawah, bukan menyapu seluruh papan.
- Di dalam objek ada coretan naik turun kecil dan cepat seperti orang menggambar, sambil maju mengikuti objek.
- Gambar selesai cepat di awal papan, sekitar 2 sampai 3 detik, lalu tangan keluar dan papan diam selama narasi berjalan. Jangan menggambar terus sambil narasi bicara.
- Pergelangan tangan masuk dari bawah, tangan di bawah objek, ujung spidol menyentuh objek dari bawah.
- Arah kanan ke kiri pernah diminta untuk dicoba dan belum dikonfirmasi sebagai standar final; tanyakan atau ikuti permintaan terakhir pengguna.
- Caption kuning frasa 5 sampai 8 kata di seperempat bawah, tanpa karaoke.

Strategi platform yang disepakati: mulai YouTube Shorts 3 sampai 5 kali seminggu sebagai pintu masuk, episode terbaik dikembangkan jadi video biasa 5 sampai 8 menit seminggu sekali. Bila pengguna mengirim buku, buat daftar episode dari gagasan kuat per bab untuk persetujuannya sebelum produksi.

Contoh terverifikasi: tes 03 motivasi besar atau kebiasaan kecil dan tes 04 cepat sama dengan pintar, berkas di ~/workspace/your_files/buku-jadi-video-tes-03 dan tes-04.

## Pelajaran tes 10-26 rambutan (2026-12-19)

- Skill directing-stickman-videos terpasang text-only dari doorlessai/stickman-video-director (MIT, 104 references) atas persetujuan pengguna setelah checkpoint keamanan; script dan asetnya tidak disalin.
- Generasi video Muse tetap 403 wilayah untuk akun pengguna, dicoba berkali-kali 2026-12-19 termasuk dengan file asli sebagai referensi. Akting cair hanya lewat model video eksternal; paket klip 16 panel plus prompt ada di cerita-kampung-tes-17.
- Cara yang akhirnya diterima pengguna: dunia 3D low-poly dirender lokal (moderngl + Xvfb), tokoh billboard berlapis bersendi berkaki, gembor dan selang, akting ekspresi besar dengan close-up reaksi dan jeda tahan, slide kamera easing 30 fps, pembuka terbuka penuh. Contoh 10 detik untuk persetujuan dulu sebelum render utuh, koreksi satu per satu: hijau menutupi, kaki, wajah, mata, alat penyiram, gerakan, akting, ekspresi besar.
- Hasil akhir diterima: cerita-kampung-tes-26/tes-26-rambutan-3d-final.mp4, 99,2 detik.
