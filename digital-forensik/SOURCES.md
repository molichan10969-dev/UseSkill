# SOURCES

Skill ciptaan orisinal Muse, ditulis seluruhnya dengan kata sendiri dalam Bahasa Indonesia.

## Sumber metodologi yang dibaca

Dua sumber publik dibaca seluruhnya pada 13 Desember 2026 sebagai bahan metodologi:

- Referensi DFIR di repo vakaobr/claude-code-ai-development-workflow (https://github.com/vakaobr/claude-code-ai-development-workflow), sebuah fork dari DenizOkcu/claude-code-ai-development-workflow.
- Skill incident-response-digital-forensics (masriyan) di repo Hossam77i/security-agent-architecture (https://github.com/Hossam77i/security-agent-architecture).

## Keputusan lisensi

Lisensi kedua repo diperiksa lewat GitHub API pada 13 Desember 2026 dan keduanya tidak memiliki lisensi (license: null), termasuk repo induk fork vakaobr. Karena lisensinya tidak jelas dan tidak mengizinkan penyalinan, tidak ada teks dari kedua sumber itu yang disalin. Seluruh isi skill ini ditulis ulang dengan kata sendiri berdasarkan standar publik yang menjadi dasar keduanya: NIST SP 800-61 (penanganan insiden), NIST SP 800-86 (forensik dalam respons insiden), dan SANS PICERL, ditambah kerangka publik MITRE ATT&CK dan MITRE D3FEND untuk pemetaan deteksi dan rekomendasi.

## Yang tidak disalin

- Tidak ada skrip yang disalin, termasuk timeline_builder.py dari sumber masriyan. Penyusunan linimasa dilakukan Muse dari data yang diberikan pengguna.
- Perintah alat forensik lokal (Volatility, Sleuth Kit, KAPE, Velociraptor, Wireshark) hanya ditulis sebagai panduan langkah untuk dijalankan pengguna di mesinnya sendiri, tidak dieksekusi Muse.

## Adaptasi konteks Indonesia

- Templat chain of custody dan laporan pascainsiden dalam Bahasa Indonesia, waktu ditampilkan UTC dan WIB.
- Bagian pemberitahuan kepatuhan memakai UU PDP, bukan GDPR atau HIPAA dari sumber aslinya, dan keputusannya ditegaskan sebagai keputusan manusia berwenang.
- Batas tegas di paling atas SKILL.md: hanya sistem milik sendiri atau berizin tertulis, fokus bukti, bukan pengganti penyidik atau laboratorium forensik resmi, temuan berpotensi pidana diarahkan ke jalur resmi.
