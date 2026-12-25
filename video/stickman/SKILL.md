# Stickman Viral — 20 Repo Gratis

Pakai otomatis untuk video stickman / stick figure / faceless Shorts, TikTok, Reels, explainer, whiteboard Dira. Render code-engine di sandbox: Python/PIL atau HTML/GSAP/Remotion → FFmpeg → MP4 vertikal 9:16, dengan VO TTS Bahasa Indonesia, caption besar per frasa, SFX/music bed, hook 2 detik pertama, dan CTA di akhir. Tidak butuh GPU.

## Registry 20 repo

### Stickman dan video AI
1. `doorlessai/stickman-video-director` (MIT) — skill direktur stickman, 20 gaya, Model Engine + Code Engine, VO/caption/SFX.
2. `i-amraj/free_stick_man_video_skill` (tanpa LICENSE) — FK rig SVG, ~35 props, GSAP, harness produksi. Pelajari pola; cek hak sebelum reuse komersial.
3. `atharv01h/Stickman-Studio` (MIT) — studio offline Windows, Kokoro TTS. Referensi workflow, tidak jalan di sandbox Linux.
4. `krishnagoswami52/stickman-skill` (MIT) — film stickman 2D/3D dari kode + VO Kokoro gratis.
5. `white-shadow-hash/Stickmen` (tanpa LICENSE) — pola workflow saja.
6. `tahiep2012/Stickman-Video` (MIT) — fork Stickman Video Director.
7. `XQMecho/huocairen-skill` (MIT) — fork Stickman Video Director.

Repo skill yang ter-clone ada di `repos/` folder skill ini; baca `SKILL.md` sub-repo yang relevan sebelum memakai engine-nya.

### Alat animasi stickman
8. `blixvip/stick` (GPLv3) — pose & keyframe animator.
9. `filippocalippo/StykAnimate-App` (GPLv3) — IK joints, Pivot .piv/.stk, WebM transparan.
10. `MvRicciutelli/SAM-Stickman-Animation-Maker` (proprietary) — referensi saja, jangan salin kode/aset.

### Motion dan animasi
11. `motion-canvas/motion-canvas` (MIT) — TypeScript procedural canvas.
12. `remotion-dev/remotion` (Remotion License) — React programmatic video; cek lisensi untuk komersial.
13. `greensock/GSAP` (custom free) — timeline motion web.
14. `juliangarnier/anime` (MIT) — anime.js ringan JS/SVG.
15. `ManimCommunity/manim` (MIT) — explainer gaya 3Blue1Brown.

### Animasi 2D
16. `pencil2d/pencil` (GPLv2) — hand-drawn bitmap+vector.
17. `opentoonz/opentoonz` (Modified BSD) — studio 2D kelas Ghibli.
18. `synfig/synfig` (GPLv3) — vector tweening & bone rig.

### Produksi video
19. `MvRicciutelli/frameweaver` (404 saat audit) — jangan andalkan; verifikasi dulu.
20. `FFmpeg/FFmpeg` (LGPL/GPL) — muxing, overlay, loudness, ekspor. Sudah terpasang di sandbox.

## Aturan produksi viral

- Hook visual + teks besar di 0–2 detik; satu ide per video; durasi Shorts 25–45 detik.
- Karakter FK: sendi menyatu (bahu/siku, pinggul/lutut), kaki menapak, pose berubah tiap beat, ekspresi jelas.
- Caption per frasa mengikuti VO, kontras tinggi, aman dari UI TikTok/Reels (tengah-bawah).
- Gerakan tidak linear: ease out/back, squash kecil, antisipasi, follow-through; kamera punch-in di punchline.
- Render → ekstrak frame → lihat → perbaiki → render ulang (aturan video_motion_craft).
- Lisensi: utamakan MIT/BSD untuk komersial; repo tanpa LICENSE dan proprietary hanya pola/referensi.
