# SOURCES

- Repo: anthropics/skills
- URL: https://github.com/anthropics/skills/tree/main/skills/webapp-testing
- Folder yang diambil: skills/webapp-testing
- Lisensi: Apache 2.0. File LICENSE.txt disertakan.
- Commit acuan kurasi: c82f95bc9d46711013adb11f692bcd915f559ce0 (isi dibaca dari halaman repo pada 2026-12-10 lewat rute fetch)
- Tanggal ambil: 2026-12-10
- Metode: rute fetch (isi file dibaca lewat browser, ditulis dengan perangkat file), sesuai aturan pemasangan yang disepakati.

## Yang disalin

- SKILL.md (ditambah bagian Adaptasi Muse yang mengganti Playwright dengan alur browser Muse).
- examples/element_discovery.py, examples/console_logging.py: disalin apa adanya atas keputusan eksplisit pengguna pada 2026-12-10, sebagai referensi pola upstream. Keduanya tidak dijalankan di Muse.
- examples/static_html_automation.py: disalin dari teks halaman file-nya, dengan spasi ekstra artefak ekstraksi halaman dibersihkan ke bentuk Python baku; isi dan urutan langkahnya sama.
- LICENSE.txt: teks Apache 2.0 yang sama dari repo yang sama, diambil dari salinan LICENSE.txt anthropics/skills yang sudah terverifikasi di workspace (folder mcp-builder), karena ekstraksi teks halaman LICENSE di browser kehilangan beberapa baris.

## Script yang hanya dibaca untuk review (tidak disalin, tidak dijalankan)

- scripts/with_server.py: helper siklus hidup server lokal. Menjalankan perintah server yang diberikan pengguna lewat subprocess dengan shell=True, menunggu port siap, menjalankan perintah uji, lalu membersihkan prosesnya. Dirancang untuk mesin pengembang lokal; di Muse perannya digantikan alur browser.

## Catatan

Pola pikir pengujian dipertahankan: skenario didefinisikan dulu, dijalankan per skenario, hasil dicatat lulus atau gagal beserta bukti, dan pekerjaan tidak dinyatakan selesai sebelum semua skenario terverifikasi.
