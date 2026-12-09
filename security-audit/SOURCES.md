# Sumber skill

- Repo: cloudflare/security-audit-skill - https://github.com/cloudflare/security-audit-skill
- Folder asal: `skills/security-audit/`
- Lisensi: MIT (Copyright (c) 2025-2026 Cloudflare, Inc.) - file LICENSE repo disertakan di folder ini.
- Diambil pada 2026-12-09. Yang disalin hanya file teks: SKILL.md dan 14 file .md pendamping (RECONNAISSANCE.md, HUNTING.md, VALIDATION-AND-REPORTING.md, ATTACK-CLASSES.md, WEB-PROTOCOL-AND-AUTH.md, CLIENT-SIDE.md, CLOUD-AND-DEPLOYMENT.md, DATA-ISOLATION-AND-LIFECYCLE.md, DESKTOP-MOBILE-AND-LOCAL-IPC.md, MEMORY-SAFETY-AND-BINARY.md, PROTOCOLS-RPC-AND-MESSAGING.md, RESOURCE-EXHAUSTION-AND-AVAILABILITY.md, SUPPLY-CHAIN-AND-RELEASE.md, AI-AND-LLM.md), plus LICENSE repo.
- Yang dibuang: `report-schema.json` (file data skema) dan 4 file script `.cjs` (validator dan file testnya). Konsekuensinya dicatat sebagai keterbatasan di bagian adaptasi SKILL.md: validasi findings.json dan coverage ledger dikerjakan manual mengikuti VALIDATION-AND-REPORTING.md dan struktur skema yang dijelaskan di SKILL.md.
- Script yang dibaca untuk review (tidak disalin, tidak dijalankan): validate-findings.cjs (773 baris), validate-coverage-ledger.cjs (872 baris), validate-findings.test.cjs (652 baris), validate-coverage-ledger.test.cjs (740 baris). Keempatnya hanya memakai modul Node bawaan (fs, path, util) untuk membaca dan memvalidasi file JSON lokal; tidak ada akses jaringan, tidak ada pengambilan kredensial, tidak ada eksekusi kode target.
- Adaptasi Muse ada di bagian "Adaptasi Muse" pada SKILL.md, termasuk tabel urutan pakai skill keamanan dan catatan izin pemilik.
