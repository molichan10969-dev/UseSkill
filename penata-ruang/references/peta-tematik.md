# Peta Tematik Tata Ruang

Panduan menyiapkan peta tematik penataan ruang. Substansi tata ruangnya dari skill penata-ruang; pengolahan GIS dan pembuatan petanya dikerjakan dengan open-map-stack, yang wilayah kerja bawaannya Jawa Barat dengan CRS simpan WGS84 EPSG:4326 dan hitungan metrik UTM 48S EPSG:32748.

## Jenis peta tematik yang lazim

- Peta pola ruang: peruntukan kawasan lindung dan budi daya menurut RTRW atau zonasi RDTR.
- Peta struktur ruang: pusat kegiatan dan jaringan prasarana.
- Peta kesesuaian lahan: hasil tumpang susun peruntukan rencana dengan kondisi eksisting atau usulan kegiatan, menunjukkan area sesuai, bersyarat, dan tidak sesuai.
- Peta kendala wilayah: kawasan lindung, rawan bencana, sempadan, dan batasan lain yang membatasi pemanfaatan.

## Standar penyajian

Setiap peta tematik wajib memuat:

- Judul peta dan wilayah yang dicakup.
- Legenda yang menjelaskan seluruh simbol dan warna peruntukan, memakai istilah yang sama dengan rencana tata ruang sumbernya.
- Skala peta dan skala batang, arah utara, dan grid koordinat.
- Sumber data, tanggal data, skala atau resolusi data sumber, dan sistem koordinatnya.
- Keterangan status data: peta rencana resmi, hasil olahan, atau skematik untuk bahan diskusi. Peta olahan tidak boleh disajikan seolah peta rencana resmi.

## Provenance dan ketelitian

- Catat asal setiap lapisan data: instansi penerbit, nama dokumen rencana, tahun, dan format aslinya.
- Peta rencana berskala kecil, misalnya RTRWP berskala 1:250.000, tidak dapat dipakai menilai kesesuaian satu bidang lahan secara persis; nyatakan batas ketelitian ini pada peta dan analisisnya. Penilaian bidang lahan memakai RDTR atau data yang lebih rinci bila tersedia.
- Hitungan luas dan jarak dilakukan pada CRS terproyeksi UTM 48S EPSG:32748 untuk Jawa Barat, dan cara hitungnya dinyatakan.

## Alur kerja bersama open-map-stack

1. penata-ruang menetapkan substansi: peruntukan atau tema yang dipetakan, klasifikasi legenda, dan pertanyaan analisisnya.
2. open-map-stack mengolah data spasial: penyiapan lapisan, tumpang susun, hitungan luas, dan penyajian peta.
3. Hasil peta diperiksa kembali substansinya oleh penata-ruang: legenda sesuai rencana, ketidaksesuaian terbaca benar, dan batas ketelitian dinyatakan.
4. Keluaran disimpan sebagai satu berkas peta beserta catatan provenance-nya, mengikuti aturan satu dokumen satu berkas.
