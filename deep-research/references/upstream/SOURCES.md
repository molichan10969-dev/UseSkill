# Upstream sources for this skill

This Muse skill is a combination built from three GitHub sources, adapted — not a verbatim copy of any one of them. Checked 2026-12-09.

1. **GPT Researcher** — https://github.com/assafelovic/gpt-researcher (Apache-2.0, ~31.1k stars)
   - The planner–executor–publisher research method, deep-research breadth/depth model, and report types come from its README and developer docs. Its own `skills/gpt-researcher/SKILL.md` is only a 12-line MCP stub, so no workflow was taken from that file.
   - Copied into this folder for reference: `.claude/references/deep-research.md` → `gpt-researcher-deep-research.md`, and `.claude/references/multi-agents.md` → `gpt-researcher-multi-agents.md`.

2. **Perplexity skill** — https://github.com/davila7/claude-code-templates (MIT, ~34.9k stars), at `cli-tool/components/skills/ai-research/perplexity/`
   - The mode routing (search vs ask vs researcher agent), the tight default search parameters, and the prohibition on one-shot deep-research calls come from this skill.
   - Copied into this folder: its `SKILL.md` → `perplexity-skill-davila7.md`.

3. **Perplexity Deep Research skill** — https://github.com/CraftOS-dev/craftbot-agent-bundles, at `agents/research-analyst/skills/perplexity-deep-research/SKILL.md`
   - The Sonar model tiers (sonar / sonar-pro / sonar-reasoning / sonar-deep-research) and the citation/number verification warnings are summarized in the main SKILL.md from this file; the file itself is not copied because its repo license was not verified.

The Muse adaptation layer (Indonesian chat triggers, no-API-key default path on Muse's own tools, subagent fan-out, workspace report storage, Secure Vault rule for an optional Perplexity API key) was written for this skill.
