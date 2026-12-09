# Graphify (Muse)

## Source, scope, and what is kept

- This skill is a Muse adaptation of the public Apache-2.0 project at https://github.com/Graphify-Labs/graphify (branch `v8`, checked 2026-12-09). The repo license is kept in this folder as `LICENSE`. All metadata lives in `skill.yaml`; this file intentionally has no frontmatter.
- Kept from upstream `skills/graphify/`: the full workflow (Steps 0–9 below), the CLI command surface, the output format, and all 8 reference files in `references/`, copied unchanged: `add-watch.md`, `exports.md`, `extraction-spec.md`, `github-and-merge.md`, `hooks.md`, `query.md`, `transcribe.md`, `update.md`. **This file wins wherever it differs from a reference file** — in particular, `references/hooks.md` describes Claude Code hooks and CLAUDE.md integration that do not exist in Muse; use the Muse environment section below instead.
- What graphify does: it turns a folder of code, docs, SQL schemas, configs, and PDFs into a persistent knowledge graph — nodes, typed edges tagged `EXTRACTED` (explicit in the source) or `INFERRED` (resolved by graphify), Leiden communities, and god nodes (the most-connected concepts). The point for the user is token savings: questions about a codebase are answered by traversing `graph.json` instead of re-reading the raw files every session.
- There are no slash commands in Muse. Requests arrive as plain chat words, for example "graphify proyek ini", "buatkan knowledge graph folder X", "tanya graph: bagaimana alur login bekerja", "jalur antara A dan B", "jelaskan node X", or "update graph-nya".

## Muse environment — read this first

- **Muse runs in the cloud, not on the user's computer.** Everything in this skill happens inside Muse's own workspace on its VM.
- **There is no SessionStart hook and no PreToolUse hook in Muse**, and there is no CLAUDE.md integration. Upstream uses those hooks to force "always check the graph first" and to reset guard budgets after context compaction. In Muse the replacement is this skill itself: it is marked `include_in_prompt: true`, so the graph-first rule below is part of Muse's standing instructions — Muse checks for `graphify-out/` itself whenever a codebase question arrives, in every session, without any hook.
- **Only files that are in the workspace can be graphed.** Code on the user's laptop or local drives cannot be read or graphed directly. To graph a local project it must first get into the workspace: the user uploads it, or pushes it to GitHub and Muse clones it into `~/workspace/` with `muse.exec` (public repos freely; private repos only through the user's connected GitHub access). A web page or repo can be inspected first with `browser.browse`, but building a graph always works on files in the workspace.
- **Automatic updates use cron, not watchers or hooks.** Upstream's `--watch` (a background process polling every 2 seconds) and its git post-commit hook do not fit a cloud VM whose processes do not persist. In Muse: when the user asks for automatic updates, create a cron job (with the cron tools, on the schedule the user chooses) that runs `graphify --update` in the project folder via `muse.exec`, and verify it with a run listing before saying it is set. Until the user asks, do not create any cron job — offer a manual `graphify --update` after large changes instead. A git post-commit hook inside a workspace clone is possible but only with the user's explicit approval, and it is never a substitute for the cron route.
- **The graphify CLI is external software and is not installed by this skill.** Before a first build, check with `muse.exec` (`which graphify`, `graphify --version`). If it is missing, stop and ask the user before installing anything; never install silently. Note a naming discrepancy to resolve at install time: the upstream README says the official PyPI package is `graphifyy` (double y) while the upstream SKILL.md pins `uvx --from graphify==0.9.129 graphify` — prefer the README's official package name and report which one was installed. Interpreter problems are handled with `graphify doctor` / `graphify doctor --fix`, and subcommands can be re-run through the interpreter recorded in `graphify-out/.graphify_python`.
- **API keys are never asked for in chat and never stored by this skill.** Code graphing is local AST parsing (tree-sitter) and needs no key. The optional semantic pass over docs/media uses `GEMINI_API_KEY` (or `GOOGLE_API_KEY`) if the user has configured one in the environment; without it, run AST-only and say the semantic pass was skipped. Whisper transcription keys (`WHISPER_API_KEY`, `GRAPHIFY_WHISPER_MODEL`) and Graphify Cloud (`GRAPHIFY_CLOUD_TOKEN`, `GRAPHIFY_API_KEY`) are likewise optional, user-configured, and out of scope unless the user asks. Credentials for exports (for example `NEO4J_PASSWORD`) go through secure setup, never as a password typed in chat or visible in a command line.

## The graph-first rule (the token-saving core)

- When a project in the workspace has `graphify-out/graph.json`, answer codebase questions **from the graph first** — `graphify query`, `graphify path`, `graphify explain` via `muse.exec`, or by reading `graph.json` / `GRAPH_REPORT.md` with `muse.read`. Do not grep or read raw source files first; that is exactly the token spend the graph exists to avoid.
- Every answer states its graph evidence: node IDs, edge types with their `EXTRACTED` / `INFERRED` tags, and community IDs where relevant.
- Source-read guard, Muse form: after answering from the graph, Muse may verify a cited claim by reading the exact cited file lines with `muse.read` only when the file is newer than `graph.json` (check with `muse.exec`) or the user asks for the source. Label clearly what came from the graph and what came from a source read. Never present raw-file content as if it were graph content.
- If the graph is stale (files changed since the build), say so and run `graphify --update` before answering, instead of quietly answering from an old graph.

## Workflow

### Step 0 — Does a graph already exist?
Run `test -f <project>/graphify-out/graph.json` with `muse.exec`. If it exists, use it (graph-first rule). If `graphify-out/` exists without `graph.json`, the build was interrupted — rebuild. If neither exists and the user wants a graph, build (Step 3).

### Step 1 — Detect the input
A folder in the workspace (the user names the project; never silently assume a directory), a single file, a GitHub URL (clone it into the workspace first, or ingest per `references/github-and-merge.md`), a document or PDF, an image (vision description), an audio/video file (transcribe first, per `references/transcribe.md`), a web URL (fetch it with `browser.browse` / `browser.open` and save it into the workspace corpus), or pasted text (save it as a workspace file first with `muse.write`).

### Step 2 — Route the request
Map the user's words to the operation: build, `--update`, `--cluster-only`, `--add <file>`, query, path, explain, export, or cloud. Useful build flags from upstream: `--mode deep` (richer INFERRED edges), `--directed`, `--force` (full rebuild allowing shrink), `--no-viz`, `--svg`, `--graphml`, `--neo4j`, `--wiki`, `--obsidian`. State the chosen operation and target path before running a build.

### Step 3 — Build the graph
1. Check the CLI is installed (see the environment section; ask before installing).
2. Run the build with `muse.exec` from this skill's folder context, in the project directory: `graphify --interactive <path>` (a bare `graphify` with no path must stop and prompt the user, never assume). Long builds may be delegated to a subagent with `subagent.spawn` so the chat stays responsive; the subagent gets the exact path, flags, and completion criteria.
3. A build is complete only when both `graphify-out/graph.json` and `graphify-out/GRAPH_REPORT.md` exist. Do not interrupt a fresh build.

### Step 4 — Answer from the graph
Use `graphify query "<question>"` (add `--dfs` to trace a specific chain, `--budget <n>` to cap answer tokens, `--json` for machine-readable output), `graphify path <A> <B>`, and `graphify explain <node>` / `--node <id>` / `--edge <edge_id>`, all via `muse.exec`. Full semantics are in `references/query.md` — read it before the first query session on a project.

### Steps 5–6 — Present and report evidence
Present the answer in plain language first, then the graph evidence behind it (nodes, edges, confidence tags, communities). Mention the god nodes and any surprising connections from `GRAPH_REPORT.md` when they are relevant to the question.

### Steps 6b–8 — Update, add, re-cluster
- `graphify --update` — incremental: re-extract only changed files (details in `references/update.md`).
- `graphify --add <file>` — add one file to the corpus and graph (details in `references/add-watch.md`; the `--watch` mode itself is not used in Muse — see the cron note).
- `graphify --cluster-only` — re-run community detection on the existing graph.

### Step 9 — Verify outputs
After any build or update: `ls -la graphify-out/` with `muse.exec`, read `GRAPH_REPORT.md` with `muse.read`, and confirm `graph.json` is valid, non-empty JSON (for example `python3 -m json.tool graphify-out/graph.json > /dev/null`). Report the counts (nodes, edges, communities) to the user from the report, not from memory.

## Outputs

Each build writes a `graphify-out/` folder inside the project: `graph.json` (the full graph), `GRAPH_REPORT.md` (highlights: key concepts, god nodes, surprising connections, suggested questions), `graph.html` (interactive visualization), and `graphify.sqlite` (cache), plus internal state files (`.graphify_python`, `.graphify_root`, `.graphify_manifest`, and the last `.graphify_query` / `.graphify_path` / `.graphify_explain` results).

## Exports and extras — only when the user asks

- Exports per `references/exports.md`: GraphML, GEXF, Cypher, JSONL, CSV, HTML, Markdown, Neptune JSON, TTL (`graphify export --format <format> --out <path>`), Neo4j push, and `graphify sync --repo <owner/repo>` to a GitHub repo. Anything that pushes data out (Neo4j, sync, Graphify Cloud upload/share) needs the user's explicit go-ahead for that destination first.
- GitHub ingestion and multi-repo merging: `references/github-and-merge.md`. A `GRAPHIFY_GITHUB_TOKEN` / `GITHUB_TOKEN` is used only if the user has configured one; public repos need none.
- Extraction details — what becomes a node or an edge from code, docs, SQL, configs, and PDFs: `references/extraction-spec.md`.
- Graphify Cloud (hosted, `graphify cloud auth|upload|status|sync|share`) is not part of the default Muse flow; use it only if the user explicitly asks and has their own token.

## Honesty rules

- Never invent a node, edge, path, or count. If the graph does not contain something, say the graph does not contain it.
- Keep `EXTRACTED` and `INFERRED` distinct in every answer; a path is only as confident as its weakest hop, and `graphify path` reports that — pass it on.
- Do not claim a graph is current without checking; do not claim the CLI is installed without checking; do not claim an install, cron job, or export happened without its tool result.
- This skill ships no scripts of its own, and none of upstream's code was executed while creating it. Any command this skill later runs goes through `muse.exec` and is shown for what it is; inline-Python invocations from upstream (driving `graphify.detect`, `.extract`, `.build`, and similar modules through the recorded interpreter) are used only after reading what the specific invocation does.
