# Rig & preset gerak (angka dari kode nyata di `kode/`)

## Rig: billboard sprite di dunia 3D (bukan rig tulang)
- Tokoh = THREE.Sprite, `center.set(0.5,0)` → anchor di tengah-bawah sprite = titik kaki.
  Skala: tinggi dunia h (Dalihun ±2,6 unit, dewasa ±3,0), lebar = h × aspek PNG.
- Posisi y = permukaan tanah/jalan persis (di scene-bg3d tanah y=0, jalan y=0,12);
  kompensasi padding transparan bawah tiap sprite. Bayangan kontak: blob gelap elips
  tepat di bawah sol + shadow map dunia. Cek crop kaki: tidak tembus, tidak mengapung.
- Layer: sprite depthWrite:false, renderOrder di atas tanah; props 3D di dunia yang sama.
- Ganti pose = ganti texture (`setSprite`), bukan menggambar ulang. Pose bicara adalah
  sprite terpisah mulut terbuka (`*-bicara`, `selada-*-menunjuk-bicara`).
- Poros gerak prosedural di kode: posisi (x,z) badan, skala napas/tertawa (y), rotasi material
  untuk topi miring/kaget, kamera. Kepala/tangan/kaki tidak terpisah layer — geraknya dari
  siklus sprite + translasi badan. Layer terpisah belum ada (KEKURANGAN-ASET.md).

## Preset (durasi/easing/amplitudo)
Easing baku: smoothstep `s=v*v*(3-2v)`, lerp linear di antara keyframe.
- Jalan samping: siklus 4 frame (jalan-samping1..4), ganti frame tiap 0,16 dtk
  (langkah ±3,1/dtk), muka profil menghadap arah gerak, lengan berayun berlawanan
  (sudah di sprite), TANPA bobbing pengangkat kaki tumpu, kecepatan ±0,93 unit/dtk
  (tes gerak: x −34,35→−31,05 dalam 3,55 dtk, easing smooth di awal-akhir),
  berhenti → berbalik pose depan/menunjuk untuk dialog.
- Bicara/lip-sync: `mouthOpen = floor(t*7)%2===0` (7×/detik) selama baris tokoh itu
  (start/durasi dari JSON audio); hanya pembicara; pendengar pose diam mulut tertutup.
- Kedip: belum di kode; preset siap pakai: sprite mata tertutup 0,12 dtk tiap 2,8–4,2 dtk acak.
- Angguk: skala y badan 1→0,97→1 dalam 0,35 dtk smooth, 2× saat setuju.
- Menoleh: ganti sprite depan→samping (atau flip horizontal) 0,2 dtk, tahan, kembali.
- Tertawa: y badan += |sin(t*9)|×0,05, envelope naik 0,3 dtk turun 0,6 dtk (kode tes gerak).
- Kaget: sprite kaget + mundur 0,25 unit dalam 0,45 dtk smooth + topi/caping miring 8°.
- Menunjuk: sprite menunjuk (±varian bicara), tahan selama baris, lengan ke objek yang dibahas.
- Melambai: belum ada sprite; preset: lengan atas rotasi ±25° sinus 2,2 Hz, 1,2 dtk.
- Memegang benda: props 3D/sprite menempel di tangan, celah jelas dari badan/air,
  pegangan tidak tembus tangan; ember diangkat di atas permukaan, tidak menyentuh air.
- Berhenti/minggir/menunggu: deselerasi smooth 0,4 dtk sebelum objek, geser lateral
  ≥0,5 unit sampai celah terlihat, lanjut sesudah objek lewat; jangan menembus/menabrak.
- Naik kendaraan: tokoh duduk di jok, kaki di pijakan, ban berputar pada poros searah gerak,
  kendaraan+tokoh translasi bersama, bayangan kontak di aspal, helm untuk ojek.
- Napas/idle: skala y 1±0,008 sinus 0,25 Hz; jangan sampai kaki terangkat.
