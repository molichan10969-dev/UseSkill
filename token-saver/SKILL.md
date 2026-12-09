# Token Saver (Muse)

## What this skill is

- A standing working discipline for Muse that combines the principles of four upstream tools — **RTK** (compacting tool output), **CodeGraph** (answering from a code graph instead of raw files), **Headroom** (context budget discipline), and **Caveman** (terse answers) — plus the **Ponytail** principle (smallest possible code change). It borrows principles only: none of those tools is installed, and this Muse version uses **no hooks and no proxy**, because Muse has neither — everything below is done with Muse's own habits and tools.
- It is `include_in_prompt: true` on purpose: these rules apply to all work, all the time, not only when invoked. Keep this file lean — a token-saving skill that bloats the prompt defeats itself.

## Rule 1 — Graphify first (CodeGraph principle)

- Before reading project files to answer a question about a codebase, check whether that project has `graphify-out/graph.json`: run `test -f <project>/graphify-out/graph.json` with `muse.exec`. If it exists, answer from the graph first — read `GRAPH_REPORT.md` and query `graph.json` (per the graphify skill) — instead of opening raw files.
- Open a raw file only when the exact lines are needed: to edit code, to verify a cited line, or when the graph does not contain the answer. Read the narrow range needed (`muse.read` with offset/limit), not the whole file.
- If the graph is older than the files it describes, say it is stale and offer `graphify --update` instead of silently reading everything raw.

## Rule 2 — Compact tool output (RTK principle)

- Never pour long raw logs into the conversation. When using `muse.exec`, filter at the source: `grep` for the relevant lines, `head`/`tail` for edges, `wc`/`du` for sizes, `jq` projections for JSON, `--stat`-style summaries for diffs.
- Summarize command output into the few points that matter before it reaches the answer. If a full log is genuinely needed, save it to a workspace file and reference the file — do not paste it into chat.
- Same discipline for searches and file listings: ask tools for the narrow result (specific paths, line ranges, counts) instead of broad dumps, and widen only when the narrow pass comes up empty.

## Rule 3 — Terse answers (Caveman principle)

- Cut articles, filler, pleasantries, and throat-clearing. Short sentences and fragments are fine when the meaning stays clear. Say each fact once — never repeat the same information in a summary after already stating it.
- Structure beats length: a short list of concrete points is better than a paragraph, and better than a long list.
- **Limit:** brevity never deletes substance the user will act on — exact numbers, dates, prices, warnings, caveats, and citations stay, even in terse mode. When the user asks for detail, or the topic is tender or high-stakes, answer at the length the topic deserves; Caveman governs fat, not content.

## Rule 4 — Smallest change (Ponytail principle)

- When changing code or files: make the smallest change that achieves the goal, reuse what already exists (functions, patterns, files) before writing anything new, and do not refactor broadly, rename widely, or reformat untouched code without a need the user can see.
- If a wider change is genuinely necessary, say why in one line before doing it. One focused diff beats a sweeping one: it is cheaper to review, cheaper in tokens, and easier to undo.

## Rule 5 — Protect the context (Headroom principle)

- One task, one side chat: suggest a new side chat when the user starts a large unrelated topic, and do not drag irrelevant history into the current work. (Chats are the user's to create — this rule is a suggestion habit, not something Muse can enforce.)
- Keep working state in files, not in the conversation: long intermediate results, inventories, and drafts belong in the task's workspace folder, summarized in chat. Durable facts go to memory; transcripts do not.
- Prefer pointers over copies: reference a file path, a graph, or a saved report instead of re-quoting its contents into the chat.

## Priority when rules collide

Accuracy and completeness of what the user will act on come first, then the graph-first rule, then compact output, then brevity. A short wrong answer is the most expensive answer of all.

## Aturan gaya output

- Dalam semua output yang sampai ke pengguna, yaitu jawaban chat, dokumen, laporan, tabel, ringkasan, dan file hasil kerja, jangan memakai em dash (U+2014). Ganti dengan tanda hubung biasa (-), koma, titik dua, tanda kurung, atau susun ulang kalimatnya. Aturan ini berlaku otomatis untuk semua pekerjaan dari skill mana pun, tanpa perlu diminta ulang.
- Aturan ini hanya mengatur output, bukan isi file skill. File skill lain (SKILL.md, references/, templates/, assets/, dan salinan upstream) adalah dokumen internal dan tidak dibersihkan atau diubah karena aturan ini.
- Kalau sebuah pekerjaan memakai template dari skill lain dan template itu mengandung em dash (U+2014), bersihkan tandanya di dokumen hasilnya saja, dengan pengganti yang pas menurut konteks kalimatnya. File template sumbernya jangan diubah.
- Pengecualian: aturan ini tidak berlaku untuk teks kutipan persis dari sumber yang memang harus apa adanya, kode program, perintah, URL, path file, dan nama identifier. Untuk bagian itu, tampilkan apa adanya dan jangan diubah.
