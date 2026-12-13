# SOURCES

- Repo sumber: anthropics/knowledge-work-plugins (https://github.com/anthropics/knowledge-work-plugins), folder engineering/skills/incident-response.
- Commit sumber: ac1fedc80c3113d3e2dee55b7c5a17ff887d0c25 (8 Desember 2026), sama dengan commit pemasangan 12 skill marketing dan small-business pada 10 Desember 2026.
- Lisensi: Apache-2.0.
- Jalur pemasangan: fetch lewat browser tanpa clone, sesuai aturan text-only untuk skill kecil.

## Inventaris folder sumber

Satu file saja: SKILL.md. Tidak ada references, skrip, hooks, atau biner.

## Yang disalin dan diadaptasi

- Substansi SKILL.md: empat fase triase, komunikasi, mitigasi, postmortem; klasifikasi SEV1 sampai SEV4 beserta waktu respons; templat update status; templat postmortem dengan 5 Whys dan tindak lanjut; tiga kiat aslinya (mulai menulis sejak awal, update faktual tanpa spekulasi, postmortem tanpa menyalahkan).
- Ditulis ulang dalam Bahasa Indonesia untuk konteks OPD Pemprov Jabar, dengan waktu ditampilkan dalam WIB.

## Yang dibuang

- Bagian konektor PagerDuty, Opsgenie, war room, dan pemantauan terhubung: tidak dipakai. Jalur komunikasi diganti laporan ke pimpinan dan grup koordinasi, selalu sebagai draf yang disetujui pengguna sebelum dikirim.
- Perintah slash /incident-response dan argumen modenya: di Muse skill terpanggil dari permintaan bahasa natural, fase ditanyakan bila belum jelas.
- Penunjuk CONNECTORS.md di teks asli.

## Tinjauan skrip

Tidak ada skrip di folder sumber. Tidak ada yang dijalankan.

## Adaptasi Muse

- SKILL.md dan skill.yaml dibuat dalam Bahasa Indonesia dengan presedensi terhadap digital-forensik, itsm-itil-standards, dan cyber_security.
- Aturan draf-dulu ditegaskan: tidak ada pesan insiden yang terkirim otomatis atas nama pengguna.
