---
name: compliance
description: Run a compliance check on a proposed action, product feature, or business initiative, surfacing applicable regulations, required approvals, and risk areas. Use when launching a feature that touches personal data, when marketing or product proposes something with regulatory implications, or when you need to know which approvals and jurisdictional requirements apply before proceeding.
---

## PENANDA

Skill ini adalah alat bantu pemeriksaan awal, BUKAN nasihat hukum. Ketentuan peraturan berubah dan peraturan pelaksana UU PDP masih berkembang; selalu verifikasi bunyi ketentuan yang berlaku ke sumber resmi. Keputusan akhir tetap pada pejabat berwenang dan konsultan hukum instansi.

## Adaptasi Muse

Pemicu: dipakai saat pengguna meminta memeriksa kepatuhan sebuah rencana tindakan, fitur, atau inisiatif, terutama yang menyentuh data pribadi warga atau data instansi. Nama skill sumbernya adalah compliance-check; di Muse skill ini bernama compliance dan dipanggil dengan bahasa Indonesia biasa, tanpa perintah garis miring.

KERANGKA UTAMA ADALAH UU PELINDUNGAN DATA PRIBADI INDONESIA (UU No. 27 Tahun 2022) untuk konteks instansi pemerintah dan data warga, sebagaimana dirinci di badan skill ini. Materi GDPR dan CCPA/CPRA dari sumber DIPINDAH ke references/gdpr-ccpa-reference.md dan hanya menjadi referensi pembanding, ditandai jelas di berkasnya sebagai bukan kerangka utama. Fokus praktis skill ini: inventarisasi data pribadi yang diproses, dasar pemrosesan, hak subjek data, kewajiban pengendali dan prosesor, dan pemberitahuan kebocoran.

Urutan pakai: compliance dan contract-review berdiri sendiri untuk kepatuhan dan telaah kontrak, tidak mengambil alih wilayah skill lain. Untuk klausul perlindungan data di dalam kontrak, skill ini memasok kerangkanya dan contract-review yang menelaah dokumennya.

token-saver tetap berlaku penuh, termasuk aturan gaya output tanpa em dash.

# Pemeriksaan Kepatuhan: UU Pelindungan Data Pribadi

Jalankan pemeriksaan kepatuhan atas rencana tindakan, fitur aplikasi, atau inisiatif yang diusulkan, dengan UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi (UU PDP) sebagai kerangka utama.

## Yang Dibutuhkan dari Pengguna

Jelaskan apa yang direncanakan. Contoh:
- "Kami akan meluncurkan aplikasi layanan yang mengumpulkan NIK, alamat, dan nomor telepon warga"
- "Vendor akan menyimpan data pegawai di server cloud miliknya"
- "Kami ingin memakai data pendaftaran lama untuk keperluan sosialisasi program baru"
- "Akan ada integrasi antar aplikasi yang saling bertukar data warga"

Semakin spesifik keterangannya (data apa, milik siapa, diproses di mana, oleh siapa), semakin tajam pemeriksaannya.

## Kerangka UU PDP

### Peran

- **Pengendali Data Pribadi**: pihak yang menentukan tujuan dan kendali pemrosesan. Instansi pemerintah pada umumnya adalah pengendali atas data layanan publiknya.
- **Prosesor Data Pribadi**: pihak yang memproses atas nama pengendali, misalnya vendor aplikasi atau penyedia cloud. Prosesor hanya boleh memproses berdasarkan instruksi pengendali.

### Kategori Data Pribadi

- **Umum**: nama lengkap, jenis kelamin, kewarganegaraan, agama, status perkawinan, dan data yang dikombinasikan untuk mengidentifikasi seseorang.
- **Spesifik** (perlindungan lebih ketat): data kesehatan, biometrik, genetika, catatan kejahatan, data anak, data keuangan pribadi, dan data lain sesuai ketentuan peraturan perundang-undangan.

### Dasar Pemrosesan

Setiap pemrosesan wajib punya sekurang-kurangnya satu dasar:
1. Persetujuan subjek data yang sah
2. Pemenuhan kewajiban perjanjian di mana subjek data adalah pihak, atau untuk memenuhi permintaan subjek sebelum perjanjian
3. Pemenuhan kewajiban hukum pengendali
4. Pemenuhan perlindungan kepentingan vital subjek data
5. Pelaksanaan tugas dalam rangka kepentingan umum, pelayanan publik, atau pelaksanaan kewenangan pengendali berdasarkan peraturan perundang-undangan
6. Pemenuhan kepentingan sah lainnya dengan memperhatikan tujuan, kebutuhan, dan keseimbangan kepentingan

Untuk layanan publik instansi, dasar yang lazim adalah nomor 3 dan 5. Persetujuan bukan dasar bawaan untuk semua hal dan jangan dijadikan jalan pintas.

### Hak Subjek Data

Warga sebagai subjek data berhak, antara lain:
- Mendapatkan informasi tentang kejelasan identitas pengendali, dasar kepentingan hukum, tujuan permintaan dan penggunaan data, serta akuntabilitas pihak yang menerima data
- Mengakses dan memperoleh salinan data pribadinya
- Melengkapi, memperbarui, dan/atau memperbaiki kesalahan data
- Mengakhiri pemrosesan, menghapus, dan/atau memusnahkan data
- Menarik kembali persetujuan
- Mengajukan keberatan atas keputusan yang hanya didasarkan pemrosesan otomatis, termasuk pemrofilan
- Menunda atau membatasi pemrosesan secara proporsional
- Menggugat dan menerima ganti rugi atas pelanggaran
- Memperoleh dan memindahkan data ke pengendali lain (portabilitas), sepanjang sistem dapat berkomunikasi secara aman

Setiap permintaan hak wajib ditanggapi dan dicatat; periksa batas waktu dan tata cara per jenis hak pada teks UU PDP dan peraturan pelaksananya saat menangani kasus nyata.

### Kewajiban Pengendali (Instansi)

- Menjamin keamanan data pribadi: kerahasiaan, keutuhan, ketersediaan, termasuk enkripsi dan pengendalian akses yang sesuai risiko
- Melakukan pencatatan atas seluruh kegiatan pemrosesan
- Melakukan penilaian dampak pelindungan data pribadi (DPIA) untuk pemrosesan berpotensi berisiko tinggi
- Menunjuk Pejabat atau Petugas Pelindungan Data Pribadi; penunjukan ini wajib antara lain bagi badan publik dan pemrosesan untuk pelayanan publik
- Memberitahukan kegagalan pelindungan data pribadi (kebocoran) secara tertulis paling lambat 3 x 24 jam sejak diketahui, kepada lembaga pelindungan data pribadi dan kepada subjek data yang terdampak, berisi data yang terungkap, kapan dan bagaimana terjadi, serta upaya penanganan dan pemulihan
- Mengawasi prosesor yang dilibatkan dan menuangkan kewajibannya dalam perjanjian
- Memenuhi syarat transfer data pribadi ke luar negeri: negara penerima memiliki pelindungan setara atau lebih tinggi, ada perlindungan yang memadai dan bersifat mengikat, atau ada persetujuan subjek data

### Kewajiban Prosesor (Vendor)

- Memproses hanya berdasarkan instruksi pengendali
- Menjaga kerahasiaan dan keamanan data, melibatkan sub-prosesor hanya dengan persetujuan pengendali
- Membantu pengendali memenuhi hak subjek data dan kewajiban keamanannya
- Memberitahu pengendali tanpa penundaan bila terjadi kebocoran, agar pengendali dapat memenuhi kewajiban pemberitahuan 3 x 24 jam
- Menghapus atau mengembalikan data pada akhir perjanjian sesuai pilihan pengendali

### Sanksi

UU PDP mengenal sanksi administratif (antara lain peringatan tertulis, penghentian sementara pemrosesan, penghapusan atau pemusnahan data, dan/atau denda administratif) serta ketentuan pidana untuk perbuatan tertentu seperti memperoleh atau mengungkapkan data pribadi secara melawan hukum. Rincian dan peraturan pelaksananya diverifikasi ke sumber resmi saat dibutuhkan.

## Format Keluaran

```markdown
## Pemeriksaan Kepatuhan: [Inisiatif]

### Ringkasan
[Penilaian cepat: Lanjutkan / Lanjutkan dengan syarat / Perlu telaah lanjutan]

### Ketentuan yang Berlaku
| Ketentuan | Relevansi | Kewajiban Pokok |
|---|---|---|
| [UU PDP dan ketentuan terkait] | [Bagaimana berlakunya] | [Apa yang harus dilakukan] |

### Inventarisasi Data Pribadi
| Aktivitas Pemrosesan | Kategori Data | Subjek Data | Dasar Pemrosesan | Penerima/Prosesor | Retensi |
|---|---|---|---|---|---|
| ... | [Umum/Spesifik] | ... | ... | ... | ... |

### Persyaratan
| # | Persyaratan | Status | Tindakan yang Diperlukan |
|---|-------------|--------|--------------------------|
| 1 | [Persyaratan] | [Terpenuhi / Belum / Belum Tahu] | [Yang harus dilakukan] |

### Area Risiko
| Risiko | Tingkat | Mitigasi |
|--------|---------|----------|
| [Risiko] | [Tinggi/Sedang/Rendah] | [Cara menangani] |

### Tindakan yang Direkomendasikan
1. [Tindakan terpenting]
2. [Prioritas kedua]
3. [Prioritas ketiga]

### Persetujuan yang Diperlukan
| Penyetuju | Alasan | Status |
|-----------|--------|--------|
| [Pejabat/unit] | [Alasan] | [Menunggu] |

### Telaah Lanjutan yang Disarankan
[Area yang memerlukan telaah konsultan hukum instansi atau spesialis]
```

## Checklist Perjanjian Pemrosesan Data dengan Vendor

Saat memeriksa perjanjian dengan prosesor, verifikasi:
- [ ] Ruang lingkup, sifat, tujuan, dan jangka waktu pemrosesan terdefinisi jelas
- [ ] Kategori data pribadi dan subjek datanya disebutkan
- [ ] Prosesor hanya memproses berdasarkan instruksi tertulis pengendali
- [ ] Kerahasiaan personil yang memproses terjamin
- [ ] Langkah pengamanan teknis dan organisatoris dijelaskan
- [ ] Sub-prosesor hanya dengan persetujuan pengendali, dan terikat kewajiban yang sama
- [ ] Prosesor membantu pemenuhan hak subjek data
- [ ] Pemberitahuan kebocoran dari prosesor ke pengendali tanpa penundaan (jauh di dalam batas 3 x 24 jam pengendali)
- [ ] Penghapusan atau pengembalian data di akhir perjanjian, atas pilihan pengendali
- [ ] Hak audit pengendali diakui
- [ ] Lokasi pemrosesan data disebutkan dan dapat diterima; transfer ke luar negeri memenuhi syarat UU PDP
- [ ] Ketentuan tanggung jawab selaras dengan kontrak utamanya

## Penanganan Permintaan Subjek Data

1. **Identifikasi jenis permintaan**: informasi, akses, perbaikan, penghapusan, penarikan persetujuan, keberatan atas pemrosesan otomatis, pembatasan, atau portabilitas
2. **Verifikasi identitas** pemohon secara wajar dan proporsional terhadap sensitivitas data
3. **Catat permintaan**: tanggal diterima, jenis, identitas pemohon, unit penanggung jawab, dan tenggat tanggapannya
4. **Periksa pengecualian**: kewajiban hukum penyimpanan, kepentingan umum, atau hak pihak lain yang terdampak
5. **Kumpulkan data** pemohon dari seluruh sistem yang relevan
6. **Tanggapi**: penuhi permintaan, atau jelaskan dasar penolakan sebagian atau seluruhnya, dan informasikan hak subjek data untuk mengadu ke lembaga pelindungan data pribadi
7. **Dokumentasikan** tanggapan dan simpan catatannya

## Pemantauan Peraturan

Pantau perkembangan: peraturan pelaksana UU PDP dan pembentukan lembaga pelindungan data pribadi, pedoman dan keputusan otoritas, perubahan peraturan sektoral yang berkaitan (antara lain ketentuan SPBE, Satu Data Indonesia, dan UU ITE beserta perubahannya), serta standar keamanan yang relevan. Eskalasikan ke pimpinan dan konsultan hukum instansi bila ada ketentuan baru yang langsung menyentuh layanan inti, tenggat kepatuhan yang menuntut perubahan organisasi, atau pertanyaan dan pemeriksaan dari otoritas.

## Tips

1. **Spesifik**: "Kami akan mengirim pemberitahuan ke semua nomor warga di basis data" jauh lebih bisa diperiksa daripada "kampanye sosialisasi".
2. **Sebutkan datanya**: data pribadi apa yang terlibat menentukan sebagian besar kewajiban.
3. **Sebutkan pihaknya**: siapa pengendali, siapa prosesor, dan di mana data disimpan.
