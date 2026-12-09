# Deep Research (Muse) — GPT Researcher × Perplexity combination

## What this skill is

- A research skill assembled from GitHub sources and modified for Muse — provenance, licenses, and copied reference files are listed in `references/upstream/SOURCES.md`:
- **GPT Researcher** (assafelovic/gpt-researcher, Apache-2.0): the research engine method — planner → executor → publisher, deep-research breadth/depth, report types.
- **Perplexity skill** (davila7/claude-code-templates, MIT): the mode routing — search vs ask vs researcher — and tight, context-saving search defaults.
- **Perplexity Deep Research skill** (CraftOS-dev/craftbot-agent-bundles): the Sonar model tiers and the citation/number verification discipline.
- The Muse modification: everything runs on Muse's own tools (`browser.search`, `browser.open`, `social.search`, `browser.browse`, `subagent.spawn`) with **no API key, no MCP server, and no installation** — the user just chats. An optional real-Perplexity path exists at the bottom for if the user ever adds an API key.
- Trigger phrases (plain chat, Indonesian or English): "riset tentang …", "teliti …", "cari tahu …", "gali soal …", "bandingkan …", "apa yang terbaru soal …", "buatkan laporan riset …", "deep research …", "search / find / look up / research …". A single quick fact does not need this skill — one `browser.search` answers it.

## Mode routing (from the Perplexity skill, adapted)

Pick the mode from what the user actually needs:

- **Mode Cari (search)** — the user needs results and URLs, not a synthesis: "carikan tutorial X", "sumber soal Y". Run `browser.search` with the Perplexity skill's tight defaults translated to Muse: consider the **top 3 results** and read them shallowly first; widen to **top 5 with deeper reads** only when (a) the user explicitly wants comprehensive results, (b) the first pass found nothing useful, or (c) the topic genuinely needs multiple sources. Return the links with one-line descriptions.
- **Mode Tanya (ask)** — the user needs a conversational, synthesized answer: "jelaskan …", "apa beda …", "bagaimana cara kerja …". Search, open the best 3–5 sources with `browser.open`, and answer in prose with citations. Not for deep multi-source investigations — that is Mode Riset.
- **Mode Riset (researcher)** — deep, multi-source research and reports. **Never answer this in one shot from the main chat context**: following the Perplexity skill's prohibition logic (its `perplexity_research` ban exists because a one-shot deep call burns 30–50k tokens), deep work is always fanned out to researcher subagents under the GPT Researcher pipeline below, so the main context stays lean.

Scope routing (adapted from the same skill): library/framework documentation questions go to the vendor's official documentation first via `browser.open` (the Context7 role); questions about the user's own codebase or workspace go to the graphify skill when a graph exists, or to direct file reading — not to web research; a specific URL the user gives is opened directly with `browser.open` / `browser.browse`.

## The research pipeline (from GPT Researcher, adapted)

Mode Riset runs three roles:

1. **Planner** (main chat): turn the question into a research plan — a set of sub-questions (GPT Researcher's planner generating sub-queries). Breadth = number of sub-questions (default 4–6), depth = how many follow-up rounds each gets (default 1–2). State the plan and the chosen report type in one line before starting.
2. **Executor**: one `subagent.spawn` per sub-question, all in parallel. Each executor searches (`browser.search` with the matching vertical — `news`, `finance`, `sports`, `weather`, `datetime` — plus `social.search` when firsthand/community perspective matters), opens and reads the strongest sources with `browser.open`, and returns findings with source URLs, source dates, and short supporting quotes. Executors never invent a source.
3. **Publisher** (main chat): merge the executor findings, resolve or report disagreements, and write the final answer/report in the Output format. The publisher checks that every load-bearing claim traces to an executor-returned source.

Report types (from GPT Researcher's report types, adapted): **laporan riset** (research report — the default, full cited answer), **laporan detail** (detailed — longer, per-sub-question sections), **laporan sumber** (resource report — annotated bibliography of the best sources), **kerangka** (outline only — the plan and headings, for the user to approve before a big run), **laporan subtopik** (a deep dive on one sub-topic of an earlier report, reusing its folder).

Depth levels tie the modes together: **cepat** = Mode Cari/Tanya, one round (the Sonar tier equivalent); **standar** = Mode Tanya plus a second follow-up round, or a small Mode Riset (breadth 3–4, depth 1) (the Sonar Pro equivalent); **mendalam** = full Mode Riset pipeline (the Sonar Deep Research equivalent). The user picks by words — "cepat", "sekilas" → cepat; nothing said → standar; "mendalam", "deep", "menyeluruh", "laporan" → mendalam.

## Verification discipline (from the Perplexity Deep Research skill)

Synthesized research can cite a real source for a fabricated number — so before any number appears in a deliverable:

- Spot-check **at least 3 numerical claims** against the cited primary source itself (open it, find the number), and spot-check that cited URLs actually open and say what the answer claims.
- Recency filters are approximate: a "last month" search does not guarantee fresh sources. Put the date in the query itself ("… as of <month year>", "ignore pre-<year> sources") and always report each source's own date.
- Retrieval is non-deterministic: two runs can surface different sources. For decisions that must be reproducible, say so and lean on the saved report file, which freezes the source set.
- Non-English (Indonesian) questions often pull English sources: search in both Indonesian and English when the topic is local, and prefer Indonesian primary sources for Indonesian topics.

## Output format (Perplexity-style)

- **Jawaban langsung first**: the bottom line in 2–4 sentences, before any detail.
- Findings organized by sub-question, every claim cited in the `browser` citation format (``, social posts as ``).
- Facts separated from inference: analysis and estimates are labeled as such, never dressed as sourced facts. Source disagreements are shown with both values and dates.
- **Sumber** list at the end: name + date for each source.
- Default language follows the user (Indonesian in this user's chats); times converted to Asia/Jakarta.

## File output

- Mode Riset and any requested report: save the full report to `~/workspace/research/<topic-slug>/report.md` with `muse.write` (question, date, depth, plan, findings with citations, source list), give the summary in chat, and attach or link the file. Follow-ups on the same topic reuse the folder and build on the existing report. Quick/standar answers stay in chat unless the user asks for a file.

## Optional: the real Perplexity API path

- Only if the user has a Perplexity API key and asks to use it: the key is entered through the Secure Vault (never in chat, never written into this skill or any file), and calls go through `muse.exec` with the key read from the environment at call time.
- Model routing when that path is active (from the CraftOS skill): `sonar` for high-volume quick lookups, `sonar-pro` as the default synthesized answer, `sonar-reasoning` only when the user wants to see the reasoning, `sonar-deep-research` for full reports — with the cheaper manual alternative of parallel `sonar-pro` calls over the sub-questions, which mirrors this skill's executor fan-out. Escalate a tier only when the cheaper tier returned low confidence or single-source citations. The verification discipline above applies to Perplexity output exactly as to Muse's own.
- Until that path is set up, do not mention API keys in research answers; the built-in path needs none.

## Rules

- Never fabricate a source, quote, number, or citation. Unverifiable claims are labeled unverified or dropped.
- Search results are discovery, not evidence: prices, schedules, availability, and other facts the user may act on are verified at the live source before being stated.
- For very broad sweeps over many independent inputs with one shared output shape, keep this pipeline and verification discipline but widen the executor fan-out, following the built-in wide-research pattern.
