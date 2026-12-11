# Templat Spesifikasi Teknis Barang dan Jasa TI

Kerangka spesifikasi teknis berbasis kinerja dan fungsi. Prinsip utama: sebutkan apa yang harus dicapai, bukan produk siapa yang mencapainya. Nama barang/jasa, volume, dan satuan harus sama persis dengan KAK dan rincian HPS.

## Struktur spesifikasi

Untuk setiap barang atau jasa, susun dengan urutan berikut:

1. **Nama barang/jasa dan volume**: nama generik, jumlah, dan satuan.
2. **Fungsi**: kegunaan yang harus dipenuhi dalam konteks pekerjaan instansi.
3. **Kinerja minimum**: parameter terukur yang menjadi syarat lulus, misalnya kapasitas, kecepatan, ketersediaan layanan, jumlah pengguna bersamaan, atau waktu tanggap. Setiap parameter harus dapat diuji saat serah terima.
4. **Standar**: SNI atau standar internasional yang setara bila ada, misalnya standar keamanan informasi, interoperabilitas, atau format data. Tulis "atau yang setara" bila standar disebut sebagai acuan mutu.
5. **Kelengkapan**: aksesori, lisensi, dokumentasi, dan perlengkapan yang wajib menyertai.
6. **Garansi dan pemeliharaan**: masa garansi, cakupan, waktu tanggap, dan ketersediaan suku cadang atau dukungan.
7. **Ketentuan produk dalam negeri dan TKDN**: kewajiban penggunaan produk dalam negeri dan nilai TKDN minimum sesuai ketentuan yang berlaku, bila syaratnya terpenuhi.
8. **Klausul TI yang relevan**: keamanan informasi, perlindungan data pribadi, hak kekayaan intelektual dan kode sumber, interoperabilitas dan API, SLA, serta uji fungsi dan serah terima, sesuai jenis pengadaannya.

## Contoh penulisan berbasis kinerja (yang benar)

- "Perangkat harus mampu melayani sekurang-kurangnya 200 pengguna bersamaan dengan waktu respons rata-rata tidak lebih dari 2 detik pada jaringan instansi, dibuktikan melalui uji beban saat serah terima."
- "Aplikasi harus menyediakan antarmuka pemrograman (API) terdokumentasi untuk pertukaran data dengan sistem lain sesuai standar interoperabilitas yang berlaku, dan data harus dapat diekspor dalam format terbuka."
- "Layanan berlangganan harus menjamin ketersediaan sekurang-kurangnya 99,5 persen per bulan, dengan waktu tanggap gangguan kritis paling lama 1 jam."

Ciri penulisan yang benar: terukur, dapat diuji, dapat dipenuhi lebih dari satu produk atau penyedia, dan dikaitkan dengan kebutuhan pekerjaan.

## Contoh penulisan mengarah (yang harus dihindari)

- Menyebut merek dan tipe tertentu sebagai syarat, misalnya mensyaratkan satu model produk tertentu tanpa dasar peraturan dan alasan tertulis.
- Menyalin brosur satu produk menjadi syarat, termasuk ciri khas yang tidak berkaitan dengan kebutuhan, misalnya warna, bentuk, atau fitur eksklusif satu merek.
- Mensyaratkan surat dukungan dari satu distributor atau prinsipal tertentu padahal pekerjaan dapat dipenuhi penyedia lain yang setara.
- Menetapkan parameter yang persis sama dengan katalog satu produk sehingga hanya produk itu yang lulus, tanpa kaitan dengan kebutuhan terukur.

Bila penyebutan merek memang diperlukan, pastikan peraturan mengizinkannya dan tuliskan alasannya secara terang di dokumen, misalnya karena kompatibilitas dengan sistem yang sudah terpasang dan tidak ada pengganti yang setara.

## Pemeriksaan sebelum selesai

- Setiap syarat dapat diuji atau dibuktikan dengan dokumen.
- Tidak ada syarat yang hanya dapat dipenuhi satu merek atau satu penyedia tanpa alasan tertulis yang sah.
- Kebutuhan TKDN dan produk dalam negeri sudah dicantumkan sesuai ketentuan.
- Nama, volume, dan satuan cocok dengan KAK dan HPS.

## Varian per jenis pengadaan

- Barang: kinerja minimum, standar (SNI atau setara), kelengkapan, TKDN, garansi, tanpa mengarah ke merek.
- Pekerjaan konstruksi: spesifikasi per item pekerjaan mengikuti gambar dan RAB, mutu bahan, metode pelaksanaan, pengujian mutu, keselamatan konstruksi.
- Jasa lainnya: standar layanan yang terukur, kualifikasi personel, peralatan minimum, waktu tanggap.
- Jasa konsultansi: kualifikasi dan pengalaman personel ahli, keluaran dan format laporan, alih pengetahuan.
- TI: lihat bab klausul khusus pengadaan TI di SKILL.md (keamanan, UU PDP, kode sumber, interoperabilitas, SLA).
