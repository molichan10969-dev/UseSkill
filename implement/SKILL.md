---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

## Adaptasi Muse (berlaku di atas teks asli di bawah)

- Skill ini terpasang di `~/workspace/custom-skills/implement/`. Di Muse tidak ada slash command: skill ini terpilih otomatis dari deskripsi pemicunya di skill.yaml saat pengguna meminta mengerjakan atau membangun sesuatu berdasarkan spec atau tiket yang sudah ada. Flag disable-model-invocation di frontmatter upstream tidak berlaku di Muse. Perintah terminal dikerjakan lewat `muse.exec`, baca file lewat `muse.read`, tulis file lewat `muse.write`.
- Di dalam prosesnya, skill ini menjalankan tdd untuk pembangunan test-first dan code-review dua sumbu di akhir, sesuai teks asli; kedua skill itu terpasang terpisah di workspace ini. Untuk memecah rencana menjadi tiket pakai to-tickets. Untuk ide yang belum tajam pakai grill-with-docs dulu. Laporan hasil kerja disimpan di `~/workspace/your_files/` dan dilampirkan di chat.

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" to review the work. Commit any fixes on top.
