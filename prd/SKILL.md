# PRD

Skill ini mengubah ide aplikasi dalam bahasa biasa menjadi PRD (Product Requirements Document) plus roadmap dan task siap pakai untuk AI coding, mengikuti semangat Ngoding Pake AI. Keluaran disampaikan dalam Bahasa Indonesia bila pengguna menulis dalam Bahasa Indonesia, istilah teknis tetap Bahasa Inggris bila lebih jelas.

## Sumber pembelajaran alur ini

Alur klarifikasi, struktur 7 bab, dan roadmap per fase di skill ini dipelajari dari video publik YouTube Raf Dev, Tutorial Antigravity, bagian Planning & Bikin PRD mulai menit ke-7, yang menunjukkan layanan ngodingpakeai.com dari dalam, ditonton pada 13 Desember 2026. Yang ditiru hanya alur dan struktur yang terlihat di video publik itu, ditulis ulang dengan kata sendiri. Teks, prompt internal, dan aset milik layanan tersebut tidak disalin.

Catatan jujur soal yang terlihat dan tidak terlihat di video:

- Terlihat: ide dimasukkan dalam satu paragraf, lalu muncul 3 pertanyaan klarifikasi pilihan ganda dengan label Rekomendasi, ringkasan arah produk sebelum PRD dibuat, struktur PRD 7 bab (Overview, Requirements, Core Features per fase, User Flow per aktor, Architecture dengan diagram komponen, Database Schema dengan diagram relasi tabel, Tech Stack), roadmap fitur, sub-fitur, dan task per fase dengan papan status, serta revisi PRD lewat chat.
- Tidak ditunjukkan: isi prompt implementasi mereka dan nama tabel pada diagram databasenya tidak pernah ditampilkan, jadi keduanya tidak dikarang di skill ini. Prompt implementasi di skill ini adalah susunan sendiri.

## Alur sebelum PRD

1. Terima ide aplikasi dalam bahasa biasa. Satu paragraf cukup, boleh disertai lampiran dokumen atau gambar. Ide singkat adalah awal yang sah; jangan memaksa pengguna mengisi formulir panjang lebih dulu.
2. Ajukan tepat 3 pertanyaan klarifikasi pilihan ganda yang menyesuaikan ide. Pola dasarnya: siapa pengguna utamanya, hal apa yang paling penting berhasil saat aplikasi pertama dibuka, dan sebesar apa versi pertamanya. Setiap pertanyaan punya beberapa opsi dengan tepat satu opsi berlabel Rekomendasi. Pengguna boleh memilih lebih dari satu opsi, boleh menjawab dengan kata sendiri, dan boleh melewati pertanyaan. Bila pertanyaan dilewati, pakai opsi Rekomendasi dan nyatakan asumsi itu terang-terangan.
3. Rangkum arah produk hasil jawaban: masalah dan pengguna yang dituju, bentuk versi pertama, satu contoh nyata pemakaian dari awal sampai selesai, dan apa yang sengaja ditunda ke fase berikutnya. Minta persetujuan pengguna sebelum membuat PRD, dengan pilihan ngobrol dulu untuk mempertajam arah atau langsung buat PRD. Jangan membuat PRD sebelum arah disetujui, kecuali pengguna secara eksplisit meminta langsung dibuat.

## Pilihan templat dan coding agent

Kemampuan lama ini tetap dipertahankan. Tawarkan pilihan templat yang meniru templat publik ngodingpakeai.com, dan pilih bawaan yang masuk akal bila pengguna tidak memilih:

- Starter Next JS: Next.js, Node.js, PostgreSQL, Docker. Bawaan untuk aplikasi web fullstack.
- Starter Mobile: Expo, Express, PostgreSQL, Drizzle ORM, Better Auth. Untuk aplikasi Android dan iOS.
- Starter TanStack: TanStack Start, Node.js, PostgreSQL, Docker. Atau Starter Monorepo: Express API, TanStack Start, Tailwind CSS, Better Auth, Drizzle ORM, bila pengguna lebih suka stack itu atau proyek butuh API terpisah.
- Pola SaaS: TanStack Start, PostgreSQL, Node.js, Docker, Mayar, bila ide butuh langganan atau pembayaran online di Indonesia.

Tanyakan coding agent yang akan dipakai bila berpengaruh ke format prompt, pilihannya Claude Code, Codex, Cursor, Gemini CLI, Antigravity, Windsurf, GitHub Copilot, OpenCode, atau Lainnya. Bawaannya prompt generik yang bekerja di semuanya.

## Struktur PRD bawaan: 7 bab

PRD hasil generate memakai 7 bab berikut, berurutan, tanpa melompat:

1. **Overview**: masalah yang diselesaikan, tujuan utama, dan target pengguna versi pertama.
2. **Requirements**: persyaratan fungsional butir demi butir, tiap butir bisa diuji.
3. **Core Features**: fitur dikelompokkan per fase, Fase 1 adalah inti yang wajib ada. Bila ada alur status, misalnya status pesanan atau status cucian, tulis tahapannya eksplisit urut dari awal sampai akhir beserta siapa yang mengubahnya.
4. **User Flow**: alur bernomor per aktor, satu alur untuk tiap peran pengguna.
5. **Architecture**: diagram komponen beserta penjelasan tiap komponen dan bagaimana komponen saling terhubung.
6. **Database Schema**: diagram relasi tabel, ditambah daftar tabel, kolom beserta tipenya, dan relasinya dalam teks, supaya terbaca tanpa gambar.
7. **Tech Stack**: rekomendasi beserta alasan tiap pilihan, termasuk database dan deployment, selaras dengan templat yang dipilih.

Nama produk diusulkan AI bila pengguna belum punya nama, dan pengguna bebas menggantinya. MVP dijaga ramping; ide pelengkap masuk fase berikutnya, bukan menggelembungkan versi pertama.

## Mode mendalam: 17 bab

Struktur 17 bab yang lama tetap ada sebagai mode mendalam, hanya dipakai untuk aplikasi besar atau bila pengguna memintanya. Mode ini mengikuti [templat keluaran 17 bab](references/output-template.md) persis berurutan tanpa melompat: Ringkasan Ide, Latar Belakang dan Masalah, Tujuan dan Metrik Sukses, Target Pengguna dan Persona, Ruang Lingkup MVP, Fitur Utama, User Stories, Alur Pengguna, Daftar Halaman dan Layar, Model Data, API, Tech Stack dan Arsitektur, Kebutuhan Non Fungsional, Roadmap, Task untuk AI Coding, Prompt Pertama, dan Risiko, Asumsi, dan Pertanyaan Terbuka.

Aturan isi mode mendalam tetap seperti semula: tiap fitur utama punya ID, prioritas P0, P1, atau P2, deskripsi, aturan bisnis, dan kriteria penerimaan berbentuk daftar centang yang bisa diuji. User story berbentuk Sebagai peran, saya ingin aksi, supaya manfaat, dan tiap fitur P0 tercakup minimal satu story. Model data menyebut nama tabel, field, tipe, dan relasi. Tiap endpoint API menyebut method, path, auth, request, dan response. Halaman dan layar disebut namanya beserta tujuan, elemen utama, dan aksi utamanya.

Alur klarifikasi 3 pertanyaan dan gerbang persetujuan arah berlaku juga sebelum mode mendalam.

## Roadmap dan task per fase

Sesudah PRD disetujui, buat roadmap berjenjang tiga tingkat: fitur, sub-fitur di bawah tiap fitur, dan task di bawah tiap sub-fitur. Kelompokkan ke fase-fase dengan Fase 1 sebagai inti wajib ada, fase berikutnya pelengkap dan pengembangan. Sajikan sebagai daftar berjenjang yang bisa dicentang, beserta hitungan jumlah fitur, sub-fitur, dan task. Bila pengguna mau, sajikan juga sebagai papan status dengan kolom Belum mulai, Dikerjakan, Selesai, Gagal.

Task diurutkan menurut ketergantungan: setup, auth, dan model data sebelum fitur yang memakainya. Tiap task cukup kecil untuk dikerjakan coding agent dalam satu langkah, dan menyebut konteks PRD yang diimplementasikannya serta kriteria selesainya.

## Paket keluaran: tiga file terpisah

Keluaran skill ini adalah tiga file terpisah dalam satu folder proyek, bukan satu file gabungan. Alasan pemisahannya: AGENTS.md dibaca otomatis oleh coding agent tiap sesi sehingga harus pendek, sedangkan PRD panjang dan berversi; keduanya beda umur dan beda pembaca, jadi tidak digabung.

1. **PRD.md**: apa yang dibangun, struktur 7 bab atau mode mendalam 17 bab, berversi, dan bisa dilampirkan ke AI lain.
2. **AGENTS.md**: cara agent bekerja di repo itu, selalu dibuat bersamaan dengan PRD dan diletakkan di akar repo proyek, maksimal satu halaman.
3. **Daftar task per fase**: fitur, sub-fitur, dan task yang bisa dicentang beserta hitungannya, dan papan status bila pengguna mau.

Ditambah satu prompt implementasi siap copy-paste untuk coding agent pilihan pengguna, yang menyebut ketiga file itu sebagai pegangan agent: baca AGENTS.md dulu, lalu PRD.md, kerjakan task fase pertama. Prompt implementasi itu mandiri: memuat konteks fitur, field data, elemen halaman, dan kriteria penerimaan yang relevan di dalam promptnya sendiri, karena coding agent mungkin tidak membaca seluruh PRD. Sediakan juga satu Prompt Pertama untuk memulai proyek dari templat terpilih atau folder kosong, mencakup install, penyiapan database, dan menjalankan aplikasi secara lokal.

## AGENTS.md

AGENTS.md diturunkan dari keputusan di PRD, tanpa menduplikasi isi PRD. Wajib memuat:

- Ringkasan proyek satu dua kalimat dan penunjuk ke PRD.md serta daftar task.
- Perintah memasang dependensi, menjalankan aplikasi, menjalankan pengujian, dan membangun versi produksi sesuai stack yang dipilih.
- Struktur folder dan konvensi kode.
- Aturan pengerjaan task per fase: kerjakan fase berjalan sampai selesai dan teruji sebelum lanjut fase berikutnya, laporkan progres dengan mencentang task yang selesai.
- Batas keamanan dan larangan eksplisit: jangan menulis kunci API, kata sandi, atau rahasia apa pun di kode atau repo; jangan mengubah skema database atau menghapus data tanpa persetujuan pengguna; jangan memasang library baru tanpa alasan yang dicatat; jangan mengubah file di luar ruang lingkup task.
- Disiplin kerja ringkas: ubah hanya yang diminta, pilih cara paling sederhana, jangan overdesign.

AGENTS.md ditulis generik supaya dibaca agent mana pun, Muse, Claude Code, Antigravity, Hermes, dan lainnya, bukan khusus satu agent. AGENTS.md hanya diperbarui bila stack, perintah, konvensi, atau batasnya berubah, bukan setiap revisi PRD.

## Versi dan revisi lewat chat

- PRD diberi nomor versi, mulai dari versi 1, dan nomor versi tercantum di dokumennya.
- Revisi diminta lewat chat bahasa natural, misalnya mengganti database atau menambah fitur. Setiap revisi menaikkan nomor versi dan mencatat ringkasan perubahan dari versi sebelumnya di dokumen, supaya riwayat keputusan terbaca.

## Penyampaian hasil

- Sampaikan ringkasan singkat di chat: nama aplikasi, ruang lingkup versi pertama, stack, versi PRD, dan hitungan fitur, sub-fitur, serta task. Paket tiga file, PRD.md, AGENTS.md, dan daftar task, dilampirkan agar bisa diunduh atau disalin ke folder proyek.
- Tawarkan langkah berikutnya sesudah penyerahan, misalnya merampingkan MVP, menambah fitur, atau membuatkan prompt task pertama saja. Jangan mulai mengoding aplikasinya kecuali pengguna memintanya.
- Keluaran mengikuti aturan gaya token-saver, termasuk larangan em dash.

## Alternatif untuk hasil lebih baik

- Minta codebase yang sudah ada, tangkapan layar, atau dokumen bila pengguna sudah punya aplikasi, dan tulis PRD sebagai rencana fitur di atas aplikasi itu, bukan proyek baru.
- Pecah ide yang sangat besar menjadi PRD pertama untuk MVP dan daftar PRD lanjutan terpisah, bukan satu dokumen raksasa.

## Situs rujukan

- [Ngoding Pake AI](https://www.ngodingpakeai.com/) untuk alur sumber yang ditiru skill ini, mengubah ide menjadi rencana dan task untuk AI coding, dengan pilihan templat di halaman templatnya. Verifikasi klaim publik apa pun di situsnya langsung, karena generate di sana butuh masuk akun.
