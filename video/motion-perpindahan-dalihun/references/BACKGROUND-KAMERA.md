# Background & kamera
- Dunia: satu scene Three.js kontinu (`background/scene-bg3d.html`), 4 zona lokasi,
  objek 3D sungguhan (rak, gentong, pompa, lapak, crane), tanah/jalan/bukit/pohon/pagar
  low-poly halus terstilisasi serasi chibi — jangan fotorealistik, jangan vektor berlapis.
- Langit gradasi shader biru + glow matahari; cahaya satu arah + shadow map 2048–4096;
  gradasi halus bersih, tanpa bintik semut/noise; rumput diam.
- Tanaman hero (selada): helai daun parametrik 24×30 segmen smooth normals, tepi bergelombang
  membulat, ujung tidak runcing, gradasi hijau + tulang daun; layu kekuningan terkulai tepi kering.
- Sheet background: 8 panel = 4 lokasi × (zoom out lebar, zoom in dekat), kamera beda nyata:
  rendah, tinggi, 3/4 samping, diagonal. Zoom in tokoh 50–64% frame kepala utuh;
  zoom out tokoh ±30% tidak tenggelam. Label pill kecil di pojok panel.
- Plang: papan 3D + canvas texture teks 900 Arial, auto-fit ≤88% lebar papan, utuh safe-area,
  tidak tertutup kepala/objek di panel mana pun; hierarki ukuran baris sesuai permintaan.
- Kamera video: hook zoom-out reveal 0–3,95 dtk (contoh tes: pos lerp smooth
  (−33,6,3,2,11,8)→(−30,6,4,2,15,8), lookAt mengikuti tokoh), lalu pindah 0,55 dtk ke
  framing dialog dan STABIL selama dialog; tracking parallax saat tokoh jalan.
- Transisi antar adegan: cut pada akhir baris narator, atau kamera geser menyusuri dunia
  kontinu; angle/lokasi berganti tiap adegan, shot dekat-jauh bergantian.
- Background hidup: air/tetesan selang bergerak, ikan berenang, awan geser sangat pelan.
