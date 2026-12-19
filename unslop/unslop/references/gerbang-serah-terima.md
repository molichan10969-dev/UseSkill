# Gerbang Serah Terima (Delivery Gate)

Diserap dengan kata-kata sendiri dari metode anti-slop (miqdadbadjuber/anti-slop, MIT), dibaca 19 Desember 2026. Dipakai di akhir setiap perbaikan UI, sebelum hasil diserahkan.

## Tiga tingkat aturan

- **Gerbang keras**: mutlak, tanpa pengecualian. Melanggar satu saja berarti GAGAL, apa pun alasannya. Isinya kejujuran, fungsi, dan aksesibilitas: tidak ada kontrol mati yang hanya terlihat bisa diklik, tidak ada klaim tanpa bukti, kontras teks lulus di seluruh area yang dilewati teks.
- **Gerbang tujuan**: teknik boleh dipakai, tapi wajib ada alasan tertulis. Gagal hanya bila teknik muncul sebagai bawaan tanpa tujuan yang dinyatakan.
- **Kunci kualitas**: syarat konsistensi, misalnya skala spasi, satu set ikon, format angka seragam.

## Laporan PASS/FAIL

Sebelum serah terima, laporkan tiap butir gerbang sebagai LULUS atau GAGAL beserta buktinya, bukan sekadar klaim.

- Uji klik dicatat unsur demi unsur: tautan membuka tujuan yang ada, formulir menunjukkan validasi atau keberhasilan, tombol mengubah keadaan, menu mobile membuka dan menutup.
- LULUS tanpa daftar bukti tercatat bukan LULUS.
- Butir GAGAL diperbaiki dulu, atau dinyatakan apa adanya sebagai batas, bukan disembunyikan.

## Mode audit sesudah jadi

Untuk proyek yang sudah selesai: buat daftar temuan bernomor, tiap temuan menyebut aturan yang dilanggar dan alasan satu baris, prioritas mengikuti tingkat aturan. Jangan mengubah apa pun sebelum pengguna menyetujui nomor tertentu; nomor yang tidak disebut tidak disentuh.

## Bukan steril

Menghilangkan slop tidak otomatis menghasilkan desain bagus, yang tersisa bisa kosong dan mati. Kehidupan harus ditambahkan dengan sengaja: arah yang dinyatakan, ritme, dan detail khas. Hasil steril adalah kegagalan yang diperbaiki dengan menyatakan tujuan dan menaikkan standar kehidupan, bukan dengan menambah larangan.
