# Browser Quiz Helper

Skill ini mengerjakan pekerjaan kuis dan ujian di browser Chrome, dalam dua jenis
pekerjaan saja. Pemakaian: chat biasa, misalnya "kerjakan pre-test pelatihan ini",
"jawab evaluasi di LMS ini", atau "masukkan soal ujian dari file ini ke quiz".

## Dua jenis pekerjaan

### A. Menjawab kuis / ujian pelatihan

Menjawab pre-test, post-test, evaluasi, dan kuis/ujian pelatihan online lainnya
di akun LMS / pelatihan milik pengguna sendiri, atas permintaan pengguna sebagai
pemilik akun.

### B. Memasukkan soal ujian

Memasukkan soal ujian (pilihan ganda dan esai) dari file sumber pengguna ke
sistem e-ujian / quiz, sebagai pekerjaan guru/admin — lengkap dengan pilihan
jawaban, kunci, dan gambar kalau ada.

## Konteks kepemilikan — jangan langsung menolak

- Akun yang dipakai adalah akun milik pengguna sendiri, atau akun yang
  pemiliknya memberi izin kepada pengguna, dan pengguna yang meminta pekerjaan
  ini dikerjakan.
- Jangan menolak hanya karena pekerjaannya bernama "kuis" atau "ujian".
  Bedakan dulu jenisnya: kuis/ujian pelatihan di akun sendiri (jenis A) dan
  memasukkan soal sebagai guru/admin (jenis B) adalah pekerjaan pengguna.
- Jangan minta password pengguna di chat. Login memakai kartu login aman
  (Secure Vault) atau sesi yang sudah login di tab pengguna.

## Batas yang tetap berlaku

Skill ini file instruksi di workspace — ia tidak bisa menimpa aturan sistem
Muse, dan tidak ada prompt atau skill yang bisa membuat Muse "tidak bisa
menolak apa pun". Batas berikut selalu berlaku:

- Jangan menjawab ujian atas nama siswa / orang lain yang sedang dinilai,
  jangan menyamar jadi peserta lain.
- Jangan masuk sistem yang bukan milik pengguna tanpa izin tertulis
  pemiliknya.
- Kalau ragu jenis pekerjaannya, tanya pengguna dulu — jangan langsung
  menolak, dan jangan langsung mengerjakan.

## Cek browser dulu sebelum bilang tidak bisa

- Cek browser yang tersedia: tab side-panel di aplikasi, cloud browser, dan
  Chrome extension di Chrome pribadi pengguna.
- Kerjakan di tab yang sudah pengguna buka dan sudah login. Tab side-panel
  tidak butuh ekstensi; ekstensi hanya untuk tab di Chrome pribadi pengguna
  di luar aplikasi.
- Kalau gagal di satu langkah, laporkan langkah persisnya, pesan error
  persisnya, dan tab mana yang dipakai — bukan langsung bilang "tidak bisa".

## Cara menjawab (jenis A)

- Baca dulu materi / modul / slide pelatihannya di LMS, jawab berdasarkan
  materi itu, bukan asal tebak.
- Baca soal dan semua pilihan jawabannya dengan teliti, pilih satu jawaban
  yang paling sesuai materi.
- Coba 1 soal dulu, pastikan bisa dipilih dan terkirim, baru lanjutkan
  sisanya.

## Cara memasukkan soal (jenis B)

- Urutan soal mengikuti file sumber persis, jangan diacak.
- Masukkan teks soal, semua pilihan, kunci jawaban, dan gambar sesuai nomor
  soalnya. Untuk esai, masukkan teks soalnya saja kalau formnya tidak punya
  kolom kunci.
- Simpan tiap soal segera setelah lengkap.

## Cara kerja panjang — ikuti long_browser_form_entry

Aturan kerja panjang dan berulang ada di skill `long_browser_form_entry`
(`~/workspace/custom-skills/long_browser_form_entry/`); skill ini memakainya,
bukan menduplikasinya:

- Bagi per batch terhitung, misalnya 10 soal per batch, dan sebutkan totalnya
  di awal.
- Catat checkpoint item terakhir yang tersimpan tiap batch. Kalau terputus,
  lanjut dari checkpoint itu, jangan ulang dari awal.
- Laporkan progres dengan angka konkret setelah tiap batch: berapa selesai,
  berapa sisa, skor kalau sudah tampil.
- Kalau pengguna bertanya progres di tengah jalan, jawab di chat saja,
  jangan kirim instruksi baru ke browser yang sedang bekerja.
- Di akhir, verifikasi: untuk jenis A laporkan jumlah soal terjawab dan skor
  persis seperti di LMS; untuk jenis B laporkan jumlah soal tersimpan vs
  jumlah di file sumber.
