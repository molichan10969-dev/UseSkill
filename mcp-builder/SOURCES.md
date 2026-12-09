# SOURCES

- Repo: anthropics/skills
- URL: https://github.com/anthropics/skills
- Folder yang diambil: skills/mcp-builder (clone sparse, hanya folder ini yang diunduh)
- Lisensi: Apache 2.0. File LICENSE.txt dari folder skill disalin utuh ke folder ini.
- Commit yang diambil: c82f95bc9d46711013adb11f692bcd915f559ce0
- Tanggal ambil: 2026-12-09

## Yang disalin (teks saja)

- SKILL.md (ditambah bagian Adaptasi Muse).
- reference/ 5 file markdown: evaluation.md, mcp_best_practices.md, node_mcp_server.md, node_mcp_server_v2.md, python_mcp_server.md.
- LICENSE.txt.

## Script yang hanya dibaca untuk review (tidak disalin, tidak dijalankan)

- scripts/connections.py: dibaca utuh. Helper koneksi MCP server lewat stdio, SSE, dan streamable HTTP memakai SDK resmi mcp.
- scripts/evaluation.py: dibaca bagian awal dan struktur prompt evaluasinya. Harness evaluasi Fase 4 yang menjalankan pertanyaan XML ke MCP server memakai API Anthropic, jadi script ini sendiri membutuhkan API key Anthropic untuk berjalan.
- scripts/example_evaluation.xml dan scripts/requirements.txt: terlihat dari inventarisasi, tidak disalin karena berada di folder scripts. Format XML evaluasi didokumentasikan di reference/evaluation.md yang ikut tersalin.

## Yang tidak diambil, beserta alasannya

- Seluruh isi repo anthropics/skills di luar skills/mcp-builder: di luar permintaan, hanya folder ini yang dipasang.
- Folder .git dan .claude-plugin: tidak disalin, mengikuti aturan pemasangan (clone sparse ini bahkan tidak mengunduh .claude-plugin).

## Keterbatasan

Fase 4 (evaluasi) tidak memakai harness script aslinya. Evaluasi dikerjakan manual mengikuti reference/evaluation.md: 10 pertanyaan evaluasi disusun, dijawab, dan diverifikasi dengan tools yang tersedia dan subagent, hasilnya dalam format XML yang sama. Pengujian server memakai MCP Inspector atau uji koneksi langsung.
