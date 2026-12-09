---
name: grill-me
description: A relentless interview to sharpen a plan or design.
disable-model-invocation: true
---

## Adaptasi Muse (berlaku di atas teks asli)

- Skill ini terpasang di `~/workspace/custom-skills/grill-me/`. Di Muse tidak ada slash command dan tidak ada pemanggilan Skill tool: skill ini terpilih otomatis dari deskripsi pemicunya di skill.yaml. Flag disable-model-invocation di frontmatter upstream tidak berlaku di Muse.
- Pemicu: pengguna ingin mempertajam rencana atau desain lewat wawancara tanpa henti, dan TIDAK ada folder proyek yang aktif. Skill ini stateless: tidak menyimpan dokumen apa pun. Kalau ada folder proyek dan hasilnya perlu dicatat, pakai grill-with-docs.
- Baris asli skill ini hanya memerintahkan memanggil skill "grilling". Skill grilling TIDAK dipasang terpisah di Muse ini, jadi metodenya dijalankan langsung di chat dengan aturan berikut (ringkasan setia dari SKILL.md grilling upstream): petakan rencana sebagai pohon keputusan (design tree), yaitu setiap keputusan bercabang ke keputusan yang bergantung padanya. Bekerja dalam ronde. Frontier adalah semua keputusan yang prasyaratnya sudah selesai dan bisa ditanyakan sekarang. Ajukan seluruh frontier dalam satu ronde: setiap pertanyaan diberi nomor, judul, dan jawaban rekomendasi dari Muse, dan dirumuskan supaya jawaban "ya" berarti menerima rekomendasi itu. Tunggu jawaban pengguna sebelum ronde berikutnya; setiap jawaban menggeser frontier keluar. Mencari fakta adalah tugas Muse, termasuk memakai subagent bila perlu; jangan tanya pengguna soal fakta yang bisa dicari sendiri. Keputusan adalah milik pengguna. Sesi selesai saat frontier kosong, tidak ada lagi yang diasumsikan diam-diam, dan pengguna mengonfirmasi pemahaman bersama. Jangan bertindak atas hasil wawancara sebelum konfirmasi itu.
