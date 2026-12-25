---
name: motion-perpindahan-dalihun
description: Dipakai saat membuat atau memperbaiki video Dalihun apa pun yang menyangkut motion, perpindahan, transisi, kamera, dan gerak tokoh: background mengalir dan hidup bukan PPT ganti slide, satu dunia berkesinambungan, kamera zoom out zoom in pan mengikuti adegan, tokoh jalan tampak samping searah gerak lalu berhenti baru berbicara, kaki menapak tidak mengapung, tidak menabrak dan tidak menembus objek, lip-sync hanya pembicara, caption per kata, dan gerbang QA anti-slop sebelum video disebut final. Skill gabungan ini dibaca dulu, lalu skill format proyeknya: bang-motion untuk motion graphic, bruce-stickstyle untuk 2.5D kampung, animasi-yona untuk 3D low-poly chibi, stickman untuk stickman, video-motion-craft untuk Remotion dan FFmpeg, motion-design untuk timing dan easing.
---

# Skill Motion / Perpindahan Dalihun — Gabungan Semua Chat

Paket ini mengeluarkan semua skill motion, transisi, kamera, dan gerak yang
terpasang dan dipakai di semua chat Dalihun, digabung dengan aturan
gerak/perpindahan yang dipelajari dari koreksi Dira di semua proyek.
Aturan di dokumen ini mengalahkan kebiasaan umum skill mana pun bila
bertentangan. Baca dokumen ini dulu, lalu SKILL.md skill yang relevan
di folder `skills/`.

## Peta skill di paket ini

| Skill | Peran motion/perpindahan |
|---|---|
| `skills/video_motion_craft` | Skill UTAMA motion: Remotion, FFmpeg, motion sinematik, caption, sync. Baca sebelum menulis kode video apa pun. |
| `skills/motion_design` | Pendamping utama: timing, easing, koreografi, prinsip Disney untuk UI/animasi. |
| `skills/bang-motion` | Motion graphic sinematik browser (HTML+CSS+GSAP+Three.js), opener/intro/kinetic typography, render MP4. |
| `skills/pro-3d-animator` | Animasi 3D halus tidak kaku: anticipation, squash & stretch, overlapping action, easing, bahasa kamera sinematik, jalur Three.js. |
| `skills/bruce-stickstyle` | Format 2.5D cerita kampung: karakter 2D di dunia 3D, satu kamera terbang kontinu, triple hook, caption per kata, QA motion. |
| `skills/cartoon-3d-short` | Pendamping bruce: short kartun vertikal karakter 2D di dunia 3D (three.js/Remotion). |
| `skills/stickman` | Stickman viral: motion-canvas/Remotion/GSAP/anime.js, render code-engine sandbox + FFmpeg + TTS. |
| `skills/directing-stickman-videos` | Sutradara stickman/whiteboard 20 gaya, storyboard + render MP4 lokal. |
| `skills/animasi_muse_by_yona` | Format 3D low-poly chibi satu file HTML Three.js + VO, Standar Dira tersimpan di dalamnya. |
| `skills/video_reference_match` | Samakan gerak/angle/timing dengan referensi, gerbang bertahap, audit frame. |
| `skills/anti-slop-video` | QA gerak wajib otomatis: tolak tabrakan, melayang, kamera patah, gerakan tidak smooth. Gagal satu = belum final. |
| `skills/video-production-handoff` | Pasangan QA: buktikan gerak nyata dan klaim QA pada file final sebelum kirim. |
| `aturan-dalihun/RIG-GERAK.md` | Preset gerak berangka dari kode nyata (siklus jalan, lip-sync, minggir, dll). |
| `aturan-dalihun/BACKGROUND-KAMERA.md` | Aturan background 3D + kamera zoom out/zoom in. |
| `aturan-dalihun/SKILL-CHIBI-GERAK.md` | Skill character chibi + sistem gerak sprite Dalihun. |

Urutan pakai: dokumen ini → video_motion_craft + motion_design →
skill format proyek (bruce-stickstyle / animasi_muse_by_yona / stickman) →
video_reference_match bila ada referensi → anti-slop-video +
video-production-handoff sebagai gerbang akhir.

## Aturan gerak tokoh (dari koreksi Dira di semua chat)

1. **Jalan tampak samping, muka searah gerak.** Tokoh berjalan profil
   menghadap arah jalan, langkah kaki bergantian (siklus 4 frame, ganti
   frame tiap ±0,16 dtk), dua lengan sama kedalaman di sisi badan
   menyatu bahu berayun berlawanan langkah. Berhenti dulu, baru berbalik
   menghadap kamera/tiga perempat untuk dialog. Muka terus ke depan
   padahal jalan menyusuri/menjauh = salah (koreksi minapadi 2026-12-23).
2. **Kaki menapak, tidak mengapung.** Sol boots/sepatu persis menyentuh
   permukaan (tanah, pematang, jalan, trotoar), bayangan kontak rapat
   tepat di bawah kaki, tanpa bobbing yang mengangkat kaki tumpu.
   Kompensasi padding transparan bawah sprite; anchor sprite di titik
   kaki. Audit crop kaki tiap shot, termasuk saat mencangkul, mengelap,
   berdiri di lapak (koreksi pisang, mobil polkadot).
3. **Ada objek: minggir, jangan ditabrak.** Jalur jalan menghindari
   bibit, papan, pohon, cangkul, gentong, karung, mobil, gerbang,
   pematang dengan geser lateral sampai celah terlihat jelas.
   Tidak menembus, tidak menabrak, tidak menyerobot. Buka pintu dulu
   sebelum lewat, menghindar dari objek bergerak. Objek antar-objek
   juga tidak bertabrakan (perahu–dermaga, lapak–pohon, mobil–gerbang);
   yang bertabrakan digeser ke ruang kosong, audit tiap panel/shot.
4. **Gerakan halus, tempo hidup.** Tidak kaku seperti pose 3D diam,
   tidak lambat dengan jeda diam, tidak berbayang/blend frame kunci.
   Tempo normal, easing smoothstep, deselerasi halus sebelum berhenti.
   Ban berputar pada porosnya searah gerak; kendaraan + tokoh translasi
   bersama, ban menapak aspal.
5. **Props digenggam benar.** Pegangan tidak tembus tangan, props tidak
   bertumpuk berantakan, lap menyentuh bodi mobil, cangkul menyentuh
   tanah dan tanahnya bergerak, ember terangkat di atas air dengan
   celah jelas.
6. **Tangan biasa seperti sprite asli.** Jangan gambar tangan tambahan;
   tangan Dalihun/Pak RT sprite aslinya. Lengan terpisah badan berhenti
   sekitar pinggul/paha atas, garis pemisah lengan–badan jelas.

## Aturan bicara dan gesture

7. **Pembicara menghadap kamera/tiga perempat, mulut terlihat jelas.**
   Jangan miring/samping sampai tidak kelihatan berbicara. Lip-sync
   hanya pembicara yang mulutnya bergerak (termasuk laki-laki),
   pendengar mulut tertutup. Suara–gambar sinkron, suara natural
   multi-tokoh tidak robot, tidak pecah, tempo bicara tidak cepat.
8. **Gesture pas isi dan ritme ucapan**, bukan gesture acak: telapak
   terbuka, tangan di dada, kedua tangan menjelaskan. **Jangan
   menunjuk orang** — terlihat tidak sopan (koreksi 2026-12-24);
   menunjuk hanya menunjukkan arah atau benda.
9. **Narator + dialog, bukan narasi satu arah.** Narator laki-laki
   dewasa nada rendah gaya bercerita membuka hook + setting
   "di suatu kampung..." sebelum dialog, jadi penghubung/penutup.
   Dalihun benar-benar berbicara tersebar awal–akhir, narator tidak
   mendominasi. Tanpa backsound/suara ganda menutupi narator.

## Aturan kamera dan perpindahan (transisi)

10. **Pembuka sinematik: zoom out jauh dulu, baru masuk.** Hook membuka
    zoom out lebar memperlihatkan lokasi luas (jalan kampung, rumah,
    gerbang, kebun), lalu kamera masuk perlahan (push-in) ke adegan
    dialog, kemudian **stabil** saat dialog. Hook awal tidak zoom
    kebesaran, jangan zoom out tiba-tiba di tengah perbincangan
    (koreksi mobil polkadot 2026-12-24).
11. **Transform kamera sama ke background + tokoh.** Zoom/pan diterapkan
    menyatu; zoom hanya background membuat kaki melayang relatif tanah
    dan tokoh terasa mundur. Zoom adegan = push-in perlahan, **tanpa
    zoom mundur** agar tokoh tidak tiba-tiba mundur/mengecil dan kaki
    tidak melayang (akar masalah mobil polkadot). Transisi antar
    adegan crossfade halus singkat (±0,15 dtk) tanpa tokoh hantu dobel.
12. **Zoom out/zoom in tiap lokasi utama** (±8 panel background):
    zoom in benar-benar dekat memenuhi frame, untuk dialog jarak
    menengah tokoh dewasa ±55–70% tinggi frame, Dalihun ±45–60%,
    kepala utuh ruang napas; zoom out lebar tanpa tokoh tenggelam,
    foreground tidak kosong. Angle bervariasi nyata: rendah, tinggi,
    3/4 samping, diagonal — jangan semua panel datar sejajar.
    Angle seperti contoh referensi, bukan angle bebas.
13. **Background hidup bergerak**, bukan plate diam demi cepat:
    parallax, air mengalir, ikan berenang, daun bergoyang halus searah
    angin, hujan jatuh, awan bergerak, langit menggelap saat badai.
    Rumput diam atau bergoyang sangat halus, bukan bergetar acak.
    Background 3D sungguhan berlapis tajam gradasi halus bersih,
    tanpa tekstur bintik seperti semut; render scene 3D asli mesin
    video sprite cutout apa adanya, bukan ilustrasi gambar ulang.
14. **Sebab-akibat terlihat bertahap di layar**: pohon tegak dulu,
    miring sesudah disiram dan dijelaskan; tunas berbelok U tergambar
    bertahap; merpati menyapu turun lalu polkadot muncul. Penjelasan
    istilah (hidrotropisme, minapadi, hidroponik) terlihat + terdengar.

## Warna, character, dan konsistensi perpindahan antar shot

15. **Warna character sama persis sprite asli ketika di video**,
    tidak berubah kena cahaya/tint scene (koreksi selada 2026-12-24,
    ditegaskan lagi mobil polkadot). Sprite material unlit +
    toneMapped dimatikan; buktikan dengan sample warna frame final vs
    sprite. Warna background/props/caption sinkron satu palet.
16. **Character tidak berubah antar shot**: desain, identitas, warna,
    proporsi, outline hitam tebal keliling penuh termasuk kaki/sepatu
    bawah tidak putus (kendaraan motor/drone/mobil juga outline tebal).
    Character yang bergerak sama persis sheet yang disetujui, tidak
    digambar ulang. Sprite kiriman Dira dipakai apa adanya.
17. **Caption/tulisan safe-area**: lurus rapi terbaca, tidak
    offside/terpotong/terputus, ±2 kata, ditahan sampai baris
    berikutnya, tidak menimpa tokoh. Papan/plang utuh terbaca di
    panel zoom out dan shot dialog, menyatu seperti asli.

## Teknis render dan QA gerak

18. **60 fps sungguhan**, semua frame unik — bukan frame unik 30 fps
    dalam kontainer 60 fps (temuan QA mobil polkadot). Master +
    versi upload ringan separuh ukuran resolusi/fps sama + YouTube
    1080×1920 ukuran wajar jernih rapi. Render di sandbox/cloud,
    jangan bebani laptop Dira, jalur gratis/open source.
19. **QA anti-slop otomatis sebelum kirim**: lembar frame tiap 3 detik
    + tonton potongan bergerak; satu fokus per adegan, margin aman,
    tanpa tabrakan/tertutup/terpotong, subtitle zona bawah bersih,
    kamera smooth, bayangan kontak, teks terbaca, tanpa frame kosong,
    latar bersih tidak kosong. Gagal satu = belum final: perbaiki dan
    QA ulang pada file final, jangan kirim daftar kekurangan.
20. **Gerbang bertahap**: character sheet → background → tes gerak →
    video penuh, persetujuan Dira tiap tahap, kecuali Dira sendiri
    memerintahkan full langsung. Frame semua adegan dibuat dan dicek
    dulu sebelum video berbasis frame.

## Preset angka cepat (detail di aturan-dalihun/RIG-GERAK.md)

- Easing baku smoothstep `s=v*v*(3-2v)`.
- Jalan: siklus 4 frame / 0,16 dtk, kecepatan ±0,93 unit/dtk, tanpa bobbing.
- Lip-sync: mulut buka-tutup ±7×/detik selama baris pembicara.
- Angguk: skala y 1→0,97→1 dalam 0,35 dtk. Tertawa: y += |sin(t*9)|×0,05.
- Kaget: sprite kaget + mundur 0,25 unit / 0,45 dtk + topi miring 8°.
- Minggir: deselerasi 0,4 dtk, geser lateral ≥0,5 unit sampai celah jelas.
- Idle/napas: skala y 1±0,008 sinus 0,25 Hz, kaki tidak terangkat.
- Crossfade antar adegan ±0,15 dtk; push-in kamera easing, dialog stabil.

## Sumber aturan

Dikumpulkan dari skill terpasang di `~/workspace/custom-skills/` dan
koreksi Dira di semua chat proyek Dalihun (minapadi, rambutan, parkir,
selada bambu, pisang terbalik + Apoy, melon, mobil polkadot, Natal,
Nara, character chibi) sampai 2026-12-25. Bila aturan proyek berjalan
berbeda (mis. flat vs gradasi), koreksi terbaru proyek itu yang berlaku
untuk proyek tersebut.
