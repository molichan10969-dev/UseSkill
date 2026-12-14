---
name: gh-address-comments
description: Help address review/issue comments on the open GitHub PR for the current branch using gh CLI; verify gh auth first and prompt the user to authenticate if not logged in.
metadata:
  short-description: Address comments in a GitHub PR review
---

## Adaptasi Muse

Skill ini dari repo openai/skills yang dinyatakan deprecated oleh OpenAI, dibekukan apa adanya. Penjelasan kepada pengguna dalam Bahasa Indonesia; teks asli di bawah dipertahankan dalam Bahasa Inggris.

- Alur dipertahankan: mengelompokkan komentar review pull request, mengerjakan perbaikan satu per satu, dan menyiapkan balasan per komentar sebagai draf persetujuan pengguna sebelum diposting.
- Skrip pembantu upstream tidak terpasang; komentar diambil dengan perintah gh atau konektor GitHub Muse secara manual.
- Hanya repo milik pengguna atau yang ia beri akses. Balasan tidak pernah diposting tanpa persetujuan pengguna.
- Presedensi: gh-address-comments untuk komentar PR; code-review untuk memberi telaah.
- Keluaran mengikuti aturan gaya token-saver, termasuk larangan em dash dalam teks ke pengguna.

---


# PR Comment Handler

Guide to find the open PR for the current branch and address its comments with gh CLI. Run all `gh` commands with elevated network access.

Prereq: ensure `gh` is authenticated (for example, run `gh auth login` once), then run `gh auth status` with escalated permissions (include workflow/repo scopes) so `gh` commands succeed. If sandboxing blocks `gh auth status`, rerun it with `sandbox_permissions=require_escalated`.

## 1) Inspect comments needing attention
- Run scripts/fetch_comments.py which will print out all the comments and review threads on the PR

## 2) Ask the user for clarification
- Number all the review threads and comments and provide a short summary of what would be required to apply a fix for it
- Ask the user which numbered comments should be addressed

## 3) If user chooses comments
- Apply fixes for the selected comments

Notes:
- If gh hits auth/rate issues mid-run, prompt the user to re-authenticate with `gh auth login`, then retry.
