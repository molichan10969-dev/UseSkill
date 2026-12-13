---
name: digital-forensik
description: Forensik digital defensif, pengamanan dan analisis bukti insiden keamanan berdasarkan NIST SP 800-61, NIST SP 800-86, dan SANS PICERL.
---

## Batas tegas

Skill ini hanya untuk perangkat, sistem, dan data milik pengguna sendiri, atau yang ada izin tertulis pemiliknya dengan ruang lingkup yang jelas. Fokusnya pengamanan dan analisis bukti sesudah insiden keamanan. Skill ini tidak membobol perangkat, enkripsi, atau kata sandi orang lain, dan tidak membantu mengakses sistem tanpa izin. Skill ini bukan pengganti penyidik, laboratorium forensik resmi, atau proses hukum; temuan yang berpotensi pidana diarahkan ke jalur resmi, dan keputusan hukum apa pun adalah keputusan manusia berwenang.

Perintah alat forensik lokal seperti Volatility, Sleuth Kit, KAPE, dan Velociraptor hanya ditulis sebagai panduan langkah untuk dijalankan pengguna di mesinnya sendiri. Muse tidak mengeksekusinya dan tidak mengakses perangkat pengguna secara langsung.

## Siklus penanganan insiden

Dua kerangka publik dipakai bersama:

- **NIST SP 800-61**: persiapan; deteksi dan analisis; containment, eradikasi, dan pemulihan; aktivitas pascainsiden.
- **SANS PICERL**: Preparation (persiapan), Identification (identifikasi), Containment (pembatasan dampak), Eradication (pemberantasan), Recovery (pemulihan), Lessons Learned (pelajaran).

Keduanya berjalan sebagai siklus: pelajaran dari satu insiden memperkuat persiapan menghadapi insiden berikutnya. Kerja forensik skill ini terutama di identifikasi dan analisis, serta dokumentasi untuk pascainsiden.

## Pohon keputusan triase

1. Apakah ada indikasi insiden keamanan, atau hanya gangguan layanan biasa? Gangguan biasa tanpa indikasi keamanan ditangani sebagai insiden layanan, bukan forensik.
2. Apakah sistem masih aktif diserang atau data masih keluar? Bila ya, pembatasan dampak yang disetujui manusia berwenang didahulukan, sambil mengamankan bukti volatil yang akan hilang.
3. Apakah ada data pribadi atau data rahasia yang mungkin terdampak? Bila ya, catat sejak awal untuk penilaian kewajiban pemberitahuan UU PDP.
4. Seberapa luas dampaknya: satu perangkat, satu layanan, atau banyak sistem? Luas dampak menentukan tingkat keparahan dan siapa yang harus dilibatkan.
5. Apakah bukti cukup untuk analisis, atau perlu akuisisi tambahan sebelum sistem diubah? Jangan memulihkan atau membersihkan sistem sebelum bukti penting diamankan, kecuali pembatasan dampak mendesak memaksa.

## Klasifikasi tingkat keparahan

| Tingkat | Gambaran | Contoh |
|---|---|---|
| Kritis | Serangan aktif, data keluar, atau layanan inti lumpuh | Ransomware menyebar, eksfiltrasi berlangsung |
| Tinggi | Kompromi terkonfirmasi pada sistem penting atau data sensitif | Akun admin diambil alih, kebocoran data pribadi |
| Sedang | Kompromi terbatas atau percobaan yang sebagian berhasil | Satu workstation terinfeksi, phishing mengenai satu akun |
| Rendah | Indikasi lemah atau percobaan gagal | Pindaian port, email phishing yang tidak diklik |

## Penanganan bukti (NIST SP 800-86)

- **Urutan volatilitas**: amankan yang paling cepat hilang lebih dulu, yaitu isi memori dan koneksi jaringan aktif, lalu proses berjalan, lalu disk, lalu log dan arsip. Makin volatil, makin dulu.
- **Akuisisi sebelum analisis**: buat salinan forensik lebih dulu, analisis dilakukan pada salinan. Asli disimpan aman dan tidak diubah.
- **Hash**: hitung SHA-256 saat akuisisi dan verifikasi ulang sebelum analisis serta sesudah pemindahan. Hash yang berubah berarti salinan tidak lagi bisa dipercaya.
- **Chain of custody**: catatan append-only, hanya ditambah tidak pernah diubah, berisi siapa, apa, kapan, dan di mana untuk setiap penguasaan, pemindahan, dan akses bukti. Templatnya di [references/templat-chain-of-custody.md](references/templat-chain-of-custody.md).
- **Pencatatan perintah**: catat setiap perintah dan alat yang dijalankan beserta hasilnya, supaya analisis bisa diulang dan dipertanggungjawabkan.
- **Disiplin waktu**: normalisasi semua waktu ke UTC untuk analisis, catat selisih jam tiap sumber terhadap waktu sebenarnya, dan tampilkan juga dalam WIB untuk laporan dinas.

## Peta artefak dan alat panduan

| Sumber | Artefak utama | Alat panduan di mesin pengguna |
|---|---|---|
| Memori | Proses, koneksi jaringan, kode terinjeksi, kunci enkripsi sesaat | Volatility |
| Disk Windows | Registry, Prefetch, Amcache, Shimcache, event log, MFT, USN journal | KAPE untuk pengumpulan triase, Sleuth Kit untuk citra disk |
| Disk Linux | auth.log, syslog, journal, riwayat shell, cron, unit systemd | Sleuth Kit, perkakas log bawaan |
| Log peristiwa | Log aplikasi, server web, autentikasi, VPN | Penampil log dan pencarian teks |
| Jaringan | Rekaman paket, log DNS, log proxy dan firewall, NetFlow | Wireshark atau tshark |
| Cloud | Log audit penyedia, riwayat masuk, perubahan konfigurasi | Konsol dan ekspor log penyedia |
| Banyak endpoint | Artefak triase dari banyak mesin sekaligus | Velociraptor |

Pilih artefak yang menjawab pertanyaan investigasi, bukan mengumpulkan semuanya tanpa arah.

## Model deteksi dan analisis

- **IOC**: kumpulkan indikator kompromi dari temuan terkonfirmasi, misalnya hash berkas, domain, alamat IP, dan nama berkas, lengkap dengan konteks dan waktu pertama terlihat.
- **MITRE ATT&CK**: petakan aktivitas yang terkonfirmasi ke taktik dan teknik ATT&CK supaya gambaran serangan utuh dan celah deteksi terlihat. Hanya petakan yang terbukti, bukan dugaan.
- **MITRE D3FEND**: turunkan rekomendasi pertahanan dari teknik yang terpetakan.
- **Linimasa gabungan**: susun kejadian dari semua sumber dalam satu linimasa ternormalisasi UTC, tampilkan juga WIB, tandai celah waktu yang belum terjelaskan.

## Playbook ringkas per jenis insiden

Tiap playbook mengikuti fase PICERL. Target waktu adalah sasaran awal yang disesuaikan tingkat keparahan dan keputusan manusia berwenang.

### Ransomware
- Identifikasi: konfirmasi enkripsi, tentukan sistem terdampak, amankan memori dan catatan tebusan sebagai bukti. Target 1 jam.
- Containment: isolasi sistem terdampak dari jaringan atas persetujuan, hentikan penyebaran. Target 2 jam.
- Eradikasi dan pemulihan: bangun ulang dari cadangan bersih yang terverifikasi, jangan membayar tebusan atas keputusan sendiri. Target sesuai kesiapan cadangan.
- Pelajaran: periksa jalur masuk, perkuat cadangan luring dan segmentasi.

### Phishing
- Identifikasi: tentukan penerima, siapa yang mengklik atau memasukkan kredensial. Target 1 jam.
- Containment: blokir domain dan pengirim, tarik email sejenis, paksa ganti kata sandi akun yang memasukkan kredensial. Target 2 jam.
- Eradikasi dan pemulihan: cabut sesi aktif akun terdampak, periksa aturan penerusan email. Target 4 jam.
- Pelajaran: perkuat penyaringan email dan pelatihan pengguna.

### Kebocoran data
- Identifikasi: tentukan data apa, milik siapa, dan jalur keluarnya. Target 2 jam.
- Containment: tutup jalur keluar, cabut akses yang disalahgunakan. Target 4 jam.
- Eradikasi dan pemulihan: perbaiki celah, nilai kewajiban pemberitahuan UU PDP bersama pihak berwenang.
- Pelajaran: perketat pengendalian akses dan pemantauan keluar data.

### Kompromi akun
- Identifikasi: tentukan akun, waktu, dan aktivitas penyerang dari log autentikasi. Target 1 jam.
- Containment: nonaktifkan atau kunci akun, cabut semua sesi dan token. Target 1 jam.
- Eradikasi dan pemulihan: ganti kata sandi, aktifkan MFA, periksa perubahan yang dibuat penyerang. Target 4 jam.
- Pelajaran: terapkan MFA dan peringatan masuk tidak wajar.

### Kompromi email bisnis (BEC)
- Identifikasi: tentukan kotak surat yang dikuasai dan pesan penipuan yang terkirim. Target 1 jam.
- Containment: kunci akun, cabut aturan penerusan dan delegasi tersembunyi, beri tahu penerima pesan penipuan lewat kanal lain. Target 2 jam.
- Eradikasi dan pemulihan: ganti kata sandi, aktifkan MFA, audit transaksi yang terpengaruh. Target 1 hari.
- Pelajaran: verifikasi perubahan rekening lewat kanal terpisah.

## Laporan pascainsiden

Gunakan templat di [references/templat-laporan-pascainsiden.md](references/templat-laporan-pascainsiden.md), dalam Bahasa Indonesia. Bagian pemberitahuan kepatuhan disesuaikan konteks Indonesia, yaitu UU PDP untuk data pribadi, bukan GDPR atau HIPAA. Keputusan memberitahukan atau tidak adalah keputusan manusia berwenang; skill ini hanya menyiapkan bahan faktanya.

## Hal yang tidak dilakukan skill ini

- Containment dan eradikasi otomatis di sistem produksi.
- Respons langsung di produksi tanpa persetujuan manusia berwenang.
- Reverse engineering malware mendalam, itu wilayah rea dengan batasnya sendiri.
- Keputusan pemberitahuan hukum, termasuk pemberitahuan UU PDP.
- Membobol enkripsi atau kata sandi, dan akses tanpa izin dalam bentuk apa pun.

## Presedensi

- digital-forensik: bukti dan investigasi teknis insiden keamanan.
- incident-response: manajemen dan komunikasi insiden layanan.
- cyber_security: audit keamanan website dan server.
- security-audit: audit kode sumber.
- rea: reverse engineering artefak milik sendiri atau berizin.
- compliance: kewajiban UU PDP dan kepatuhan.

Keluaran mengikuti aturan gaya token-saver, termasuk larangan em dash.
