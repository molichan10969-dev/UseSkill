---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go.
disable-model-invocation: true
---

## Adaptasi Muse (berlaku di atas teks asli)

- Skill ini terpasang di `~/workspace/custom-skills/grill-with-docs/`. Di Muse tidak ada slash command dan tidak ada pemanggilan Skill tool: skill ini terpilih otomatis dari deskripsi pemicunya di skill.yaml. Flag disable-model-invocation di frontmatter upstream tidak berlaku di Muse.
- Pemicu: pengguna ingin mempertajam rencana atau desain lewat wawancara tanpa henti SAAT bekerja di dalam folder proyek, dan hasilnya dicatat sebagai dokumen. Kalau tidak ada folder proyek, pakai grill-me.
- Baris asli skill ini memerintahkan memanggil skill "grilling" dan "domain-modeling". Skill domain-modeling terpasang terpisah di workspace ini dan kosakata serta formatnya (GLOSSARY-FORMAT.md dan ADR-FORMAT.md di folder domain-modeling) dipakai untuk pencatatan. Skill grilling TIDAK dipasang terpisah, jadi metodenya dijalankan langsung di chat dengan aturan berikut (ringkasan setia dari SKILL.md grilling upstream): petakan rencana sebagai pohon keputusan (design tree). Bekerja dalam ronde. Frontier adalah semua keputusan yang prasyaratnya sudah selesai. Ajukan seluruh frontier dalam satu ronde: setiap pertanyaan diberi nomor, judul, dan jawaban rekomendasi, dirumuskan supaya jawaban "ya" berarti menerima rekomendasi. Tunggu jawaban pengguna sebelum ronde berikutnya. Mencari fakta adalah tugas Muse; keputusan adalah milik pengguna. Sesi selesai saat frontier kosong dan pengguna mengonfirmasi pemahaman bersama.
- Pencatatan selama wawancara: istilah yang mengkristal langsung ditulis ke GLOSSARY.md di folder proyek dan keputusan yang sulit dibalik dicatat sebagai ADR, mengikuti skill domain-modeling. File ditulis lewat `muse.write` atau `muse.edit`, perintah terminal lewat `muse.exec`.
