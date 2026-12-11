---
name: security-threat-model
description: Create a repo-specific, evidence-backed security threat model for a codebase. Use when asked to assess security risks, enumerate threats, prioritize risks, or identify focus areas for manual security review of a repository. Prefer this skill for architecture-level security analysis rather than fixing a single bug.
license: See LICENSE.txt
---

## Adaptasi Muse

Pemicu: dipakai saat pengguna meminta pemodelan ancaman pada tahap desain untuk sebuah codebase atau layanan: memetakan komponen, aliran data, dan batas kepercayaan, menyusun daftar ancaman beserta prioritas risikonya, dan menentukan jalur fokus untuk review keamanan manual. Isi skill ini dibekukan apa adanya dari sumbernya (repo openai/skills sudah dinyatakan usang oleh OpenAI); satu-satunya penyesuaian adalah posisi pemakaiannya di bawah ini.

Urutan pakai: pemodelan ancaman pada tahap desain memakai skill ini; audit keamanan sistem berjalan tetap cyber_security; audit kode sumber tetap security-audit; pengujian aplikasi web fungsional tetap webapp-testing. Aturan izin pemilik dari cyber_security berlaku penuh: hanya untuk codebase milik pengguna sendiri atau yang pemiliknya memberi izin. Berkas laporan threat model disimpan sebagai file di ~/workspace/your_files/ dan dilampirkan di chat.

Catatan berkas: baris agents/openai.yaml pada tabel Resources di bawah merujuk konfigurasi platform asal yang TIDAK disalin ke Muse; abaikan baris itu. Dua file references/ adalah rujukan kerjanya.

token-saver tetap berlaku penuh, termasuk aturan gaya output tanpa em dash.

# Security Threat Model

Create a security threat model for a codebase that is concrete, evidence-backed, and actionable for application security (AppSec) engineers.

## When to use this skill

Use this skill when you are asked to:
- Threat model a repository or a specific service/component.
- Assess security risks and prioritize them by likelihood and impact.
- Identify security-critical entry points, trust boundaries, and assets.
- Produce a list of focused paths for manual security review.

## When NOT to use this skill

Do not use this skill when you are asked to:
- Fix a specific vulnerability or write code (use code-editing workflows instead).
- Run an automated scanner or produce a raw vulnerability list without a threat model.
- Review a PR diff only (use code review workflows instead).

## Workflow

1. **Gather context**: Follow the intake checklist in the `references/prompt-template.md` to determine in-scope paths, intended usage, deployment model, internet exposure, authentication/authorization expectations, and data sensitivity.
2. **Summarize the repo**: Produce a security-oriented repository summary to help a follow-on security engineer understand the system quickly. See `references/prompt-template.md`.
3. **Build the threat model**:
   - Identify components, data flows, and trust boundaries.
   - Enumerate assets and security objectives.
   - Define the attacker model (capabilities and non-capabilities).
   - Enumerate concrete threats with prerequisites, impact, existing controls, gaps, recommended mitigations, and detection ideas.
   - Prioritize risks with explicit likelihood and impact reasoning.
4. **Validate assumptions**: Surface key assumptions and ask 1 to 3 targeted questions before finalizing the report.
5. **Produce the final report**: Follow the exact output format in `references/prompt-template.md`.
6. **Recommend focus paths**: List 2 to 30 repo-relative paths for deeper manual review, each with a one-sentence reason tied to the threat model.

## Output rules

- Anchor every major claim to repo evidence (paths, symbols, config keys, or short quoted snippets).
- Separate production/runtime behavior from CI/build/dev tooling and tests/examples.
- Separate attacker-controlled, operator-controlled, and developer-controlled inputs.
- Never output secrets. If you encounter tokens, keys, or passwords, redact them and only describe their presence and location.
- Use `references/security-controls-and-assets.md` as a checklist for consistent asset and control categories.

## Resources

| File | Purpose |
| ---- | ------- |
| `references/prompt-template.md` | Prompt template, workflow, and required report format |
| `references/security-controls-and-assets.md` | Asset and control categories, mitigation phrasing |
| `agents/openai.yaml` | Agent configuration for this skill |
