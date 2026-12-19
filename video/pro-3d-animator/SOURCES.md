# Sumber

- Dipasang terpisah 2026-12-19 atas pilihan pengguna, dari matinsizen/ai-3d-animator-skill di GitHub, lisensi MIT, commit 9f3a91fe651c4a61d78084cfc260f48a118913bf.
- Inventaris sumber: 54 file, 8,2 MB. Disalin text-only 17 file: SKILL.md, LICENSE, 7 references, assets/templates/threejs-starter.html, dan 6 README contoh.
- Tidak disalin: semua script dan kode model (scripts/gen_demos.py, scripts/screenshot.mjs, examples/render-frames.mjs, assemble-video.sh, model Three.js dan Blender manusia, kucing, jet, robot, mobil, template Blender), demo HTML, gambar, dan GIF. Script hanya dibaca untuk ditinjau: isinya generator demo dan render frame headless, panggilan jaringan hanya CDN Three.js unpkg, tidak ada eval atau pengiriman data.
- Akibat text-only: model contoh ter-rig tidak ikut, jadi rig manusia dan kucing dibangun ulang dari deskripsi references bila dibutuhkan. Jalur Blender hanya pengetahuan, tidak dijalankan.
- Presedensi: pro-3d-animator memimpin prinsip gerak halus, easing, bahasa kamera, gaya visual, sound design, dan QA animasi 3D; animasi-yona tetap memimpin cerita karakter kelurahan, skrip blok emosi, dan voice over. Keduanya dipakai bersama: yona menentukan siapa dan ceritanya, pro-3d-animator menentukan sehalus apa gerak dan kameranya.
