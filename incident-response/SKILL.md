---
name: incident-response
description: Manajemen insiden layanan TI empat fase, triase SEV1 sampai SEV4, komunikasi status, mitigasi, dan postmortem tanpa menyalahkan.
---

## Adaptasi Muse

Skill ini diadaptasi dari skill incident-response di repo anthropics/knowledge-work-plugins (folder engineering/skills/incident-response, lisensi Apache-2.0) untuk konteks OPD Pemerintah Provinsi Jawa Barat, dan seluruh keluarannya dalam Bahasa Indonesia. Tidak ada perintah slash; skill ini terpanggil dari permintaan pengguna, misalnya "layanan kami down", "ada insiden", "buatkan update status insiden", atau "susun postmortem".

Bagian konektor PagerDuty, Opsgenie, dan war room dari aslinya dibuang karena tidak dipakai. Jalur komunikasinya diganti kanal yang realistis untuk dinas: laporan ke pimpinan dan grup koordinasi. Semua pesan keluar adalah draf yang disetujui pengguna sebelum dikirim, tidak pernah terkirim otomatis.

## Empat fase

1. **Triase**: nilai tingkat keparahan SEV1 sampai SEV4, identifikasi sistem dan pengguna yang terdampak, tetapkan peran (penanggung jawab insiden, juru komunikasi, pelaksana teknis).
2. **Komunikasi**: susun draf update status internal, draf pemberitahuan untuk pengguna layanan bila perlu, dan tetapkan irama update berkala.
3. **Mitigasi**: catat langkah mitigasi yang diambil, jaga linimasa kejadian, konfirmasi pemulihan.
4. **Postmortem**: dokumen postmortem tanpa menyalahkan, rekonstruksi linimasa, analisis akar masalah dengan 5 Whys, dan tindak lanjut beserta penanggung jawabnya.

Bila fase insiden belum jelas, tanyakan dulu insidennya sedang di fase mana: baru terjadi, sedang ditangani dan butuh update status, atau sudah pulih dan butuh postmortem.

## Klasifikasi tingkat keparahan

| Tingkat | Kriteria | Waktu respons |
|---|---|---|
| SEV1 | Layanan mati total, semua pengguna terdampak | Segera, semua tangan |
| SEV2 | Fitur utama terganggu berat, banyak pengguna terdampak | Dalam 15 menit |
| SEV3 | Gangguan fitur minor, sebagian pengguna terdampak | Dalam 1 jam |
| SEV4 | Gangguan kosmetik atau berdampak rendah | Hari kerja berikutnya |

## Panduan komunikasi

Sampaikan update yang jelas dan faktual pada irama yang tetap. Setiap update memuat: apa yang terjadi, siapa yang terdampak, apa yang sedang dilakukan, dan kapan update berikutnya. Jangan berspekulasi soal penyebab sebelum terkonfirmasi. Mulai menulis sejak awal, jangan menunggu informasi lengkap; perbarui seiring temuan baru.

## Keluaran: update status

```text
## Update Insiden: [Judul]

**Tingkat keparahan:** SEV[1-4] | **Status:** Investigasi | Teridentifikasi | Pemantauan | Pulih

**Dampak:** [Siapa atau apa yang terdampak]

**Terakhir diperbarui:** [Waktu, WIB]

### Status saat ini

[Yang diketahui saat ini]

### Tindakan yang sudah diambil

- [Tindakan 1]
- [Tindakan 2]

### Langkah berikutnya

- [Yang akan dilakukan berikutnya dan perkiraan waktunya]

### Linimasa

| Waktu (WIB) | Kejadian |
|---|---|
| [JJ:MM] | [Kejadian] |
```

## Keluaran: postmortem

```text
## Postmortem: [Judul insiden]

**Tanggal:** [Tanggal] | **Durasi:** [X jam] | **Tingkat keparahan:** SEV[X]

**Penyusun:** [Nama] | **Status:** Draf

### Ringkasan

[Ringkasan 2 sampai 3 kalimat dalam bahasa sederhana]

### Dampak

- [Pengguna yang terdampak]
- [Durasi dampak]
- [Dampak layanan atau operasional bila bisa diukur]

### Linimasa

| Waktu (WIB) | Kejadian |
|---|---|
| [JJ:MM] | [Kejadian] |

### Akar masalah

[Penjelasan rinci penyebab insiden]

### 5 Whys

1. Mengapa [gejala]? Karena [...]
2. Mengapa [penyebab 1]? Karena [...]
3. Mengapa [penyebab 2]? Karena [...]
4. Mengapa [penyebab 3]? Karena [...]
5. Mengapa [penyebab 4]? Karena [akar masalah]

### Yang berjalan baik

- [Hal yang berhasil]

### Yang berjalan kurang baik

- [Hal yang tidak berhasil]

### Tindak lanjut

| Tindakan | Penanggung jawab | Prioritas | Tenggat |
|---|---|---|---|
| [Tindakan] | [Nama] | P0/P1/P2 | [Tanggal] |

### Pelajaran

[Pelajaran utama untuk tim]
```

Postmortem bersifat tanpa menyalahkan: fokus pada sistem dan proses, bukan individu.

## Presedensi

- incident-response: manajemen dan komunikasi insiden layanan, dari triase sampai postmortem.
- digital-forensik: pengamanan bukti dan investigasi teknis di balik insiden.
- itsm-itil-standards: proses layanan ITIL, misalnya manajemen insiden dan masalah sebagai proses tetap.
- cyber_security: audit keamanan website dan server.

Keluaran mengikuti aturan gaya token-saver, termasuk larangan em dash.
