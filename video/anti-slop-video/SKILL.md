---
name: anti-slop-video
description: Dipakai sebagai gerbang kualitas terakhir setiap video Dalihun sebelum disebut final atau siap upload: menolak gambar bertabrakan, tokoh terpotong/tertutup, subtitle menimpa tokoh, kamera patah-patah, gerakan tidak smooth, dan frame yang tidak jelas fokusnya. Berlaku untuk semua video Dalihun: 2.5D bruce-stickstyle, 3D gaya Yona, stickman, fakta unik, dan cerita singkat. Dipakai OTOMATIS sebelum video apa pun dikirim/disebut final, bersama video-production-handoff. Pengecualian: hook/pacing memakai yt-retention, gaya cerita memakai skill serinya, diagnosis views memakai analisis-content-creator.
---

# Anti-Slop Video — Gerbang Kualitas Dalihun

Dibuat 2026-12-16 setelah pilot Kursi Biru dinilai Dalihun belum smooth dan masih ada gambar bertabrakan.

## Aturan keras: gagal satu = belum final

1. **Satu fokus per adegan.** Penonton harus langsung tahu melihat apa. Benda misteri, tokoh, dan latar tidak berebut perhatian.
2. **Margin aman.** Wajah dan badan tokoh tidak terpotong tepi frame kecuali close-up yang disengaja dan tetap utuh wajahnya. Beri ruang napas kiri-kanan.
3. **Tidak ada tabrakan visual.** Tokoh tidak tertutup gerobak, kursi, pagar, pohon, jemuran, atau tokoh lain. Lapisan depan boleh memberi kedalaman, tetapi tidak boleh menutupi wajah/fokus.
4. **Subtitle bersih.** Subtitle di pita/zona bawah yang kosong, tidak menimpa wajah, badan, benda misteri, atau tulisan penting. Tidak keluar frame.
5. **Gerakan smooth.** Kamera bergerak dengan easing masuk-keluar, arah jelas, tanpa lompat posisi. Hasil akhir 60 fps sesuai standar Dira; bila render di bawah itu terasa patah, render ulang atau interpolasi dengan QA.
6. **Tokoh menempel di dunia.** Ada bayangan/kontak tanah, skala konsisten, tidak melayang, tidak menembus benda.
7. **Teks terbaca.** Judul, papan, stiker, dan label ejaannya benar dan cukup besar; bila tidak terbaca, jangan dipaksakan jadi petunjuk.
8. **Tidak ada frame kosong/aneh.** Periksa transisi, frame pertama, frame twist, dan frame terakhir.
9. **Bersih bukan kosong.** Latar datar berulang tanpa lingkungan yang membuktikan tempat/taruhan adalah kegagalan dunia visual, walaupun tidak ada tabrakan. Video 60–90 detik harus punya 3–5 lingkungan/keadaan yang berubah mengikuti cerita, lapisan foreground/midground/background secukupnya, dan properti taruhan yang terlihat; lingkungan ramai yang bertabrakan tetap gagal.

## Cara QA wajib

- Buat lembar frame tiap 3 detik untuk video di bawah 2 menit.
- Tonton potongan bergerak, bukan hanya still: cek kamera, transisi, dan subtitle.
- Tandai setiap frame gagal dengan detik dan masalahnya, termasuk komposisi/latar yang sama terlalu lama tanpa perubahan lingkungan, properti, kedekatan kamera, atau keadaan.
- Perbaiki shot yang gagal, render ulang, lalu QA lagi. Jangan menaikkan skor anti-bosan untuk menutupi kegagalan visual.
- Laporan final singkat menyebut fps, resolusi, dan bahwa QA frame + potongan bergerak sudah lulus. Kekurangan yang bisa diperbaiki WAJIB diperbaiki dan diaudit ulang sebelum kirim — jangan kirim daftar kekurangan untuk diperintahkan Dira satu per satu (koreksi Dira 2026-12-23). Sisa yang benar-benar tak terhindarkan disampaikan singkat beserta penutupnya, dan video disebut draft, bukan final.

## Keputusan upload

Video hanya boleh disebut **final/siap upload** bila semua aturan keras lulus. Bila belum, sebut **draft/pilot** dan jangan sarankan upload sebagai final.

Sumber: zip `skill-qa-dalihun.zip` kiriman Dira 2026-12-24, dipasang atas permintaannya agar Muse juga jadi QA video. Standar Dira terbaru (60 fps, warna character asli tidak berubah, kaki menapak bayangan kontak, teks utuh safe-area, zoom-out hook sinematik lalu stabil saat dialog, tokoh tidak mundur/muncul tiba-tiba, hewan tajam terbaca) mengikat di atas aturan umum skill ini.
